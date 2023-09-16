## How Network Pivoting Works: Port Forwards, SOCKS, and TUN Interfaces
---

Pivoting took me longer to fully understand than most topics. Commands like `ssh -D` and `chisel` from a cheat sheet usually work, but when something fails it is hard to diagnose without knowing what each tool is **doing** with the traffic. Why does nmap behave differently through proxychains? Why does one tool work through a tunnel while another hangs?

This post explains what happens underneath. Once the three basic approaches (port forwards, SOCKS proxies, and TUN interfaces) are clear, choosing the right tool and troubleshooting problems becomes much easier.


### The Scenario
---

This is the standard setup found in most lab networks:

```
   [ Kali ]  10.10.14.5
       |
       |  can reach
       v
   [ WEB01 ]  10.10.10.50  /  172.16.5.10     <- I have a shell here
       |
       |  only WEB01 can reach this network
       v
   [ DB01 ]   172.16.5.20   (MySQL 3306)
   [ DC01 ]   172.16.5.5    (SMB 445, Kerberos 88, LDAP 389)
```

WEB01 has two network cards. One faces me, one faces an internal network that I can't route to. I want to run my tools from Kali against `172.16.5.0/24` using WEB01 as a stepping stone. This is called pivoting.


### Background: Sockets
---

This concept explains most pivoting behaviour, so it is worth covering first.

A TCP connection is always between two **sockets**, and each socket is an IP address plus a port. When a program "makes a connection" it doesn't send packets itself. It asks the kernel for a socket, connects it, and then reads and writes a stream of bytes. The kernel handles the actual packets, the three-way handshake, retransmissions, and so on.

The reason this matters: **most pivoting tools work with byte streams, not packets.** They read bytes from one socket and write them to another. They never see or forward your actual packets. Keep that in mind. It explains most unexpected pivoting behaviour.


### Level 1: Port Forwarding
---

The simplest pivot listens on a port, and when a client connects, it opens a **new** connection to the target and copies bytes in both directions.

I set this up locally with `socat` to show what it looks like from the kernel's point of view. Here, port 9001 represents an internal service and port 8888 is the relay:

```
$ python3 -m http.server 9001 --bind 127.0.0.1 &
$ socat TCP-LISTEN:8888,bind=127.0.0.1,fork,reuseaddr TCP:127.0.0.1:9001 &

$ curl -s http://127.0.0.1:8888/
internal wiki: db creds are in /backup
```

The request succeeds. To see what happened at the socket level, I held a connection open with `nc` and listed the sockets with `ss`:

```
$ ss -tnp | grep -E ':(8888|9001)\b'
ESTAB  127.0.0.1:9001         127.0.0.1:57866        "python3.11"
ESTAB  127.0.0.1:44576        127.0.0.1:8888         "nc"
ESTAB  127.0.0.1:57866        127.0.0.1:9001         "socat"
ESTAB  127.0.0.1:8888         127.0.0.1:44576        "socat"
```

That's **two completely separate TCP connections**:

1. `nc` (port 44576) <-> `socat` (port 8888)
2. `socat` (port 57866) <-> the web server (port 9001)

`socat` sits in the middle copying bytes. The web server never sees `nc`. From its perspective, `socat` is the client. In a real pivot that means **DB01 sees the connection coming from WEB01**, not from Kali. That is the purpose of the pivot (WEB01 can reach DB01 and I can't), and it is also why the target's logs will point to the pivot host.


#### SSH Local Forward (-L)

SSH can do the same thing, except the bytes travel through an encrypted SSH connection and the second connection is made by `sshd` on the pivot:

```
$ ssh -L 3306:172.16.5.20:3306 user@10.10.10.50
```

```
 Kali:3306  ==== SSH tunnel ====>  sshd on WEB01  ----new TCP---->  DB01:3306
 (listener)                         (makes the real connection)
```

Now `mysql -h 127.0.0.1 -P 3306` on Kali actually talks to DB01.


#### SSH Remote Forward (-R)

Often I can't SSH **into** WEB01 (no credentials, no SSH server, or a firewall), but I have a shell on it and it can connect **out** to me. A remote forward flips the direction. This runs on WEB01:

```
www-data@web01:~$ ssh -R 8080:172.16.5.20:80 kali@10.10.14.5
```

The listener opens on **Kali** port 8080, and connections to it get sent back through the tunnel and out of WEB01 to `172.16.5.20:80`. Note that this requires entering credentials for your attack machine on a compromised host, so use a dedicated low-privilege account without a shell.

**The limitation of port forwards** is one listener per destination. That works well for reaching a single service, but not for scanning an entire subnet.


### Level 2: SOCKS Proxies
---

A SOCKS proxy is a port forward where the destination **isn't fixed**. At the start of every connection, the client tells the proxy where it wants to go, and the proxy makes that connection for it. After that it is a simple byte relay, just like `socat`.

To see the handshake, I wrote a minimal SOCKS listener that prints what the client sends, then pointed curl at it:

```
$ curl --socks5-hostname 127.0.0.1:1080 http://intranet.corp.local:8080/

client greeting : 05 02 00 01
connect request : 05 01 00 03 13 69 6e 74 72 61 6e 65 74 2e 63 6f 72 70 2e 6c 6f 63 61 6c 1f 90
  address type  : 3
  host          : intranet.corp.local
  port          : 8080
```

That is most of the protocol. Breaking it down:

| Bytes | Meaning |
|---|---|
| `05 02 00 01` | SOCKS version 5, client supports 2 auth methods: `00` (none) and `01` (GSSAPI) |
| `05 01 00` | version 5, command `01` (CONNECT), reserved byte |
| `03` | address type 3 = a hostname (1 would be an IPv4 address) |
| `13` | hostname length, 0x13 = 19 characters |
| `69 6e 74 ...` | `intranet.corp.local` |
| `1f 90` | port 0x1f90 = 8080 |

Notice that the **hostname** is sent to the proxy, not an IP. That's what `--socks5-hostname` (or `socks5h://`) does. DNS gets resolved on the far side of the pivot, which is what you want when the internal hostnames only exist in the internal DNS.

With SSH, `-D` gives you a SOCKS proxy on Kali where `sshd` on the pivot makes the outbound connections:

```
$ ssh -D 1080 user@10.10.10.50
```

Then you point tools at it, either directly (curl, Burp, Firefox) or by wrapping them with **proxychains**:

```
# /etc/proxychains4.conf
[ProxyList]
socks5 127.0.0.1 1080
```

```
$ proxychains -q nxc smb 172.16.5.0/24
```


#### Why nmap Behaves Differently Through proxychains

The socket model explains this:

- **SOCKS only relays TCP streams.** The proxy can only do what a normal program can do, which is `connect()`. It can't send raw packets for you. So no SYN scan (`-sS`), no ICMP ping, and no UDP (OpenSSH's `-D` doesn't support UDP at all). Use `-sT` (full connect scan) and `-Pn` (skip host discovery).
- **Every port is a full handshake through the tunnel.** Each probe means a SOCKS negotiation plus a real TCP connection made by the pivot. Scanning all 65535 ports this way is very slow, so scan a focused list of relevant ports.
- **proxychains works by hooking `connect()`** using `LD_PRELOAD`. Statically linked programs (which includes a lot of tools written in Go) don't go through the libc `connect()` wrapper, so proxychains has no effect on them and they try to connect directly.

```
$ proxychains -q nmap -sT -Pn -n --top-ports 100 172.16.5.20
```


#### Chisel: When SSH Isn't Available

Windows pivot hosts often don't have SSH available, and many networks only allow web traffic outbound. [Chisel](https://github.com/jpillora/chisel) is a single binary that tunnels over HTTP (WebSockets), so it passes through many firewalls that would block SSH.

```
# Kali
$ chisel server -p 8000 --reverse

# WEB01
PS C:\> .\chisel.exe client 10.10.14.5:8000 R:socks
```

`R:socks` means "open a SOCKS proxy on the **server's** side (Kali, port 1080 by default) and send the traffic out of the client". The concept is the same as `ssh -D`, but reversed and carried over HTTP. You can also do single port forwards like `R:3306:172.16.5.20:3306`.


### Level 3: TUN Interfaces (ligolo-ng)
---

This approach removes the need for proxychains in most cases. Instead of a proxy, [ligolo-ng](https://github.com/nicocha30/ligolo-ng) gives you a **virtual network interface** on Kali.

Here's what happens:

1. You create a TUN interface (a virtual network card) on Kali and route `172.16.5.0/24` into it.
2. When any program on Kali sends traffic to `172.16.5.20`, the kernel hands the **raw IP packets** to the ligolo proxy instead of a real network card.
3. The proxy sends those packets over a TLS tunnel to the agent running on WEB01.
4. The agent uses a userland network stack (gVisor's netstack) to turn those packets back into **real socket connections** coming from WEB01.

From the perspective of your tools, you are directly on the network. There is no proxychains or `LD_PRELOAD` involved, Go tools work normally, and ICMP ping works too. The setup:

```
# Kali: create the interface and start the proxy
$ sudo ip tuntap add user kali mode tun ligolo
$ sudo ip link set ligolo up
$ ./proxy -selfcert

# WEB01: connect back
PS C:\> .\agent.exe -connect 10.10.14.5:11601 -ignore-cert

# back in the ligolo console on Kali
ligolo-ng » session
ligolo-ng » start

# Kali: route the internal network into the tunnel
$ sudo ip route add 172.16.5.0/24 dev ligolo

$ nmap -sT -Pn 172.16.5.20
```

Keep in mind that the agent still makes normal connections on the far side, so I treat scan results like a connect scan and continue to use `-sT`.


### Choosing the Right Tool
---

| Tool | How it works | What the target sees | Good for | Limitations |
|---|---|---|---|---|
| `ssh -L` / `-R` | One fixed port forward | Connection from the pivot | One or two specific services | One forward per destination |
| `ssh -D` | SOCKS proxy | Connection from the pivot | Browsing, Burp, most tools | Requires SSH, TCP only, proxychains limitations |
| Chisel | SOCKS or forwards over HTTP | Connection from the pivot | Windows pivots, strict egress | Same SOCKS limits as above |
| ligolo-ng | TUN interface + userland stack | Connection from the pivot | Whole subnets, Go tools, multiple hops | Requires an agent and more setup |

My general approach:

- For a single service, use `ssh -L` or a chisel port forward.
- For browsing or testing a few hosts with Burp, use a SOCKS proxy.
- For extended work in a network or multiple hops, use ligolo-ng.


### Summary
---

- Programs talk in byte streams over sockets, and most pivot tools relay data between two sockets.
- A port forward is a fixed destination. SOCKS lets the client choose the destination per connection.
- Through a pivot, the target always sees the connection coming from the pivot host.
- SOCKS can't send raw packets, so use `nmap -sT -Pn` and keep port lists short.
- proxychains relies on `LD_PRELOAD`, so it doesn't work for statically linked tools.
- TUN based tools like ligolo-ng make the remote network look local and avoid most of these limitations.

To practice, set up two VMs connected by a host-only network and try each approach. Watching `ss -tnp` on the pivot while using each tool is the clearest way to see what is happening.
