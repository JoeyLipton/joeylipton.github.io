## AS-REP Roasting and Kerberoasting Explained
---

I've been working through a number of Active Directory boxes recently (Forest, Sauna, and Active among them), and two attacks appear constantly: **AS-REP roasting** and **Kerberoasting**. Both end with cracking a hash offline, so they are easy to confuse.

They are quite different. They target different Kerberos messages, require different levels of access, and the encryption type of the ticket makes a **major** difference in whether it can be cracked. This post builds up Kerberos from the basics and then shows where each attack fits.


### Background: Kerberos in Plain English
---

Kerberos is the authentication protocol used in Windows domains. You prove your identity **once**, and can then access many services without sending your password to any of them.

An amusement park is a helpful analogy:

- You show your ID at the **front gate** once and get a **wristband**.
- At each **ride**, you show your wristband at a ticket booth and get a **ride ticket** for that specific ride.
- The ride operator only checks the ticket. They never see your ID.

In Kerberos terms:

| Park | Kerberos |
|---|---|
| Front gate | Authentication Service (AS), part of the KDC on the domain controller |
| Wristband | Ticket Granting Ticket (TGT) |
| Ticket booth | Ticket Granting Service (TGS), also on the domain controller |
| Ride ticket | Service ticket |
| Ride | The service (MSSQL, a file share, a web app) |

And here's the message flow:

```
1. AS-REQ   client -> DC       "I'm joey" + a timestamp encrypted with joey's key
2. AS-REP   DC -> client       a TGT + a session key encrypted with joey's key
3. TGS-REQ  client -> DC       "here's my TGT, I want a ticket for MSSQLSvc/sql01.corp.local:1433"
4. TGS-REP  DC -> client       a service ticket encrypted with the SERVICE ACCOUNT's key
5. AP-REQ   client -> service  "here's my ticket"
```

The key point: **every "key" in Kerberos is derived from an account's password.** So anything encrypted with a password-derived key can be attacked offline by guessing passwords until one decrypts it. Offline guessing triggers no lockouts and generates no logs.

AS-REP roasting goes after **message 2**. Kerberoasting goes after **message 4**.


### AS-REP Roasting: Message 2
---

Look at message 1 again. The client encrypts a timestamp with its own key. This is called **pre-authentication**. It proves you know the password **before** the DC sends anything back.

But there's a checkbox on user accounts called **"Do not require Kerberos preauthentication"**. If it's set, the DC skips that check and replies to anyone who asks for that user. And part of that reply (message 2) is encrypted with the user's key. So anyone on the network can request it and crack it offline.

This setting is usually enabled for legacy applications or non-Windows Kerberos clients that didn't support pre-authentication, or left behind after troubleshooting.

**What you need:** no password at all, just a list of valid usernames. (With any valid domain credentials, you can query LDAP for accounts with the flag set.)

**Finding vulnerable accounts:** the flag is `DONT_REQ_PREAUTH`, which is bit `0x400000` (4194304) in `userAccountControl`. The LDAP filter for it looks like this:

```
(userAccountControl:1.2.840.113556.1.4.803:=4194304)
```

The OID specifies a bitwise AND match. PowerView has a shortcut for it:

```
PS C:\> Get-DomainUser -PreauthNotRequired | select samaccountname
```

**Getting the hash:**

```
# from Linux with just a username list
$ GetNPUsers.py corp.local/ -usersfile users.txt -dc-ip 10.10.10.161 -format hashcat -outputfile asrep.txt

# from Linux with creds (finds the accounts for you)
$ GetNPUsers.py corp.local/joey:'Password1' -dc-ip 10.10.10.161 -request -format hashcat

# NetExec
$ nxc ldap 10.10.10.161 -u users.txt -p '' --asreproast asrep.txt

# from a domain joined Windows box
PS C:\> .\Rubeus.exe asreproast /format:hashcat /nowrap
```

The output looks like `$krb5asrep$23$user@CORP.LOCAL:...` and gets cracked with **hashcat mode 18200**. This is the initial foothold on both Forest and Sauna.


### Kerberoasting: Message 4
---

This often surprises people: **any** authenticated domain user can request a service ticket for **any** service in the domain. The DC doesn't check whether you're actually allowed to use that service. That's the service's job when you show up with the ticket.

Services are identified by a **Service Principal Name** (SPN), like `MSSQLSvc/sql01.corp.local:1433`. Each SPN is attached to the account the service runs as, and the service ticket is encrypted with **that account's key**.

If the SPN belongs to a **computer account**, the password is 120 random characters that rotate automatically, which makes cracking impractical. But if the SPN is on a **user account**, such as an `svc_sql` account created years ago with the password `Summer2014!`, it may well be crackable. Service accounts are also frequently over-privileged. On Active, the Administrator account itself had an SPN.

**What you need:** any valid domain account (password, hash, or a shell as a domain user).

**Finding roastable accounts:** user accounts that have an SPN:

```
(&(samAccountType=805306368)(servicePrincipalName=*))
```

Or from Windows with the built-in `setspn -Q */*` (the output includes computer accounts, which can be ignored).

**Getting the hash:**

```
# from Linux
$ GetUserSPNs.py corp.local/joey:'Password1' -dc-ip 10.10.10.100 -request -outputfile tgs.txt

# NetExec
$ nxc ldap 10.10.10.100 -u joey -p 'Password1' --kerberoasting tgs.txt

# from Windows
PS C:\> .\Rubeus.exe kerberoast /outfile:tgs.txt
```

The output looks like `$krb5tgs$23$*svc_sql$CORP.LOCAL$MSSQLSvc/sql01...` and normally gets cracked with **hashcat mode 13100**. The correct mode depends on the encryption type, which is the most important part of this topic.


### Encryption Types
---

The `23` in `$krb5tgs$23$` and `$krb5asrep$23$` is the **encryption type** (etype). Kerberos supports several, and the one used for a ticket determines how difficult it is to crack.

| etype | Name | How the key is made from the password | hashcat (TGS) | hashcat (AS-REP) |
|---|---|---|---|---|
| 23 | RC4-HMAC | MD4 of the password (the NT hash). No salt, one round | 13100 | 18200 |
| 17 | AES128-CTS-HMAC-SHA1 | PBKDF2-HMAC-SHA1, 4096 iterations, salted | 19600 | not supported yet |
| 18 | AES256-CTS-HMAC-SHA1 | Same as above but a 256 bit key | 19700 | not supported yet |

(At the time of writing hashcat only has a mode for RC4 AS-REP hashes.)

To make it concrete, here are both keys for the same example service account, generated with impacket's Kerberos crypto code:

```
$ python3 keys.py
etype 23 (RC4) key    : 72f0eefcc213ea8f350773b831cf2c9c
etype 18 (AES256) key : 9793e2d00da1d2dee819536defe862722029e2d8cd1e47b10837096ae32397eb
AES salt              : CORP.LOCALsvc_sql
```

A few important points follow from this:

- **The RC4 key is the account's NT hash.** That's why you can use an NT hash to request Kerberos tickets (overpass-the-hash). It also means each password guess against an RC4 ticket costs a single MD4 operation, which is extremely cheap.
- **The AES key is salted with the realm and username.** So you can't precompute anything, and every guess has to go through PBKDF2 with 4096 iterations of HMAC-SHA1.

The effect on cracking speed is significant. These are `hashcat -b` benchmarks on my laptop:

| Hash type | Mode | Speed |
|---|---|---|
| TGS-REP, RC4 (etype 23) | 13100 | ~18.2 million guesses/sec |
| AS-REP, RC4 (etype 23) | 18200 | ~19.5 million guesses/sec |
| TGS-REP, AES256 (etype 18) | 19700 | ~32.7 thousand guesses/sec |

That's roughly **550 times slower** for AES. In practical terms, running rockyou (about 14.3 million passwords) against an RC4 ticket takes under a second on this laptop. Against an AES256 ticket it's about 7 minutes. Add the `best64` rule set (77 rules) and that becomes about a minute for RC4 vs over 9 hours for AES. The password is the same in both cases. Only the encryption type changes.


#### Which Encryption Type Will You Get?

The DC decides based on two things: what encryption types the target account supports, and what the client asks for.

The account side is controlled by the `msDS-SupportedEncryptionTypes` attribute. It's a bit field:

| Value | Meaning |
|---|---|
| 0 / not set | Attribute not configured. DCs have historically issued RC4 tickets for these accounts |
| 4 (0x4) | RC4 |
| 8 (0x8) | AES128 |
| 16 (0x10) | AES256 |
| 24 (0x18) | AES128 + AES256 (AES only) |
| 28 (0x1C) | RC4 + both AES |

You can check it with PowerView:

```
PS C:\> Get-DomainUser svc_sql -Properties samaccountname,serviceprincipalname,msds-supportedencryptiontypes
```

On the client side, tools like `GetUserSPNs.py` put RC4 first in the list of encryption types they ask for. So if the account still allows RC4 (or the attribute was never set, which is very common), you receive an RC4 ticket that is fast to crack. If the account is set to AES only (24), you receive an AES ticket, and cracking it depends heavily on the password being in your wordlist.

Rubeus provides options for this. `/rc4opsec` only targets accounts that **don't** have AES enabled (so every request is both crackable and consistent with normal traffic), and `/aes` explicitly requests AES tickets.


### Detection and Defense
---

Both attacks are detectable with the right monitoring:

- **Event 4769** (service ticket requested) with **Ticket Encryption Type 0x17** (RC4) is a strong indicator in a domain where everything else uses AES. One account requesting tickets for many different SPNs within a few seconds is an even stronger one.
- **Event 4768** (TGT requested) with **Pre-Authentication Type 0** means someone asked for a TGT without pre-auth, which is exactly AS-REP roasting.
- A common technique is a **honeypot account**: a decoy user with an SPN and an uncrackable password. No legitimate process should request a ticket for it, so any request is an alert.

And the fixes:

- Use **Group Managed Service Accounts (gMSA)** for services. The password is long, random, and rotated automatically by the DC.
- If you have to use regular user accounts for services, give them **long random passwords** (25+ characters).
- Set `msDS-SupportedEncryptionTypes` to **24** (AES only) on service accounts and work toward disabling RC4 in the domain.
- Audit for `DONT_REQ_PREAUTH` with the LDAP filter above and turn it off wherever possible.


### Side by Side
---

| | AS-REP Roasting | Kerberoasting |
|---|---|---|
| Kerberos message | AS-REP (message 2) | TGS-REP (message 4) |
| Access needed | Just a username | Any valid domain account |
| Targets | Users with pre-auth disabled | User accounts with an SPN |
| Encrypted with | The **user's** key | The **service account's** key |
| hashcat mode (RC4) | 18200 | 13100 |
| Main fix | Turn pre-auth back on | gMSA, long passwords, AES only |


### Summary
---

- Every Kerberos key comes from a password, so anything encrypted with one can be cracked offline.
- AS-REP roasting abuses accounts that don't require pre-authentication. No credentials needed.
- Kerberoasting abuses the fact that any user can request a ticket for any SPN. Target user accounts, not computers.
- The etype matters significantly. RC4 (23) is about 550x faster to crack than AES256 (18) on my hardware.
- Check `msDS-SupportedEncryptionTypes` before spending hours on a hash.
- Defenders: watch 4769 for RC4 and 4768 for pre-auth type 0, and move services to gMSAs.

When I encounter a `$krb5tgs$18$` hash now, I look for other attack paths before committing hours of cracking time to it.
