## Extracting and Analyzing a SquashFS Firmware Image
---

I recently completed a hardware CTF challenge that provided a firmware image and asked for hardcoded credentials inside it. I solved it by running linPEAS against the extracted filesystem, but I wanted a deeper understanding of the image format and the tools involved, so I built my own sample firmware image and analyzed it from scratch.

This post covers what firmware is, how to locate and extract the filesystem inside it, and what to look for once you have it. Everything below uses my own sample image, so there are no spoilers for the challenge.


### Background: What Is Inside Firmware?
---

"Firmware" is the software that runs on devices other than general purpose computers: routers, IP cameras, smart plugs, printers, ISP-provided modems. Most of these run **embedded Linux**, and a firmware update file is usually several components combined into one file:

```
+------------------+-----------------+--------------------------+-----------------+
|  vendor header   |   bootloader    |      Linux kernel        |  root filesystem |
| (magic, version, |   (U-Boot)      |  (often LZMA compressed) |   (SquashFS)     |
|  sizes, CRC)     |   sometimes     |                          |                  |
+------------------+-----------------+--------------------------+-----------------+
```

The most valuable part for analysis is almost always the **root filesystem**. It's the `/` of the device, so it has all the config files, startup scripts, web interface code, and binaries.

On cheap devices the root filesystem is usually **SquashFS**. It's a compressed, read-only filesystem, which is perfect for devices with tiny flash chips. The device mounts it read-only as `/`, and anything that needs to change (like your Wi-Fi password) is saved in a separate small writable partition.

**Where does firmware come from?** In order of effort:

1. The vendor's support/downloads page (more often than you might expect)
2. Capturing the device downloading its own update
3. Getting a shell on the device through a serial (UART) port and dumping it
4. Desoldering or clipping onto the flash chip and reading it with a cheap programmer like a CH341A

This post starts with the file already in hand.


### The Sample Image
---

I built a sample image that follows the structure of real ones:

- a 512 byte vendor header with a magic value (`FWUP`), a model string, sizes, and a CRC
- 600KB of random bytes standing in for a kernel
- a SquashFS root filesystem with several realistic security mistakes

Assume `firmware.bin` was just downloaded from a vendor site and nothing is known about it.


### Step 1: Identifying the File
---

```
$ file firmware.bin
firmware.bin: data
```

`file` doesn't recognize it. That is expected, since it only identifies formats it has signatures for, and vendors use their own headers. The next step is to inspect the raw bytes:

```
$ xxd firmware.bin | head -4
00000000: 4657 5550 0000 0001 0009 6000 0000 1000  FWUP......`.....
00000010: 5254 522d 4158 3220 312e 342e 3200 0000  RTR-AX2 1.4.2...
00000020: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000030: 287b 8b7b ffff ffff ffff ffff ffff ffff  ({.{............
```

The header already reveals useful information. There is a magic value `FWUP`, a model name and version (`RTR-AX2 1.4.2`), and a few numbers that look like sizes (`0x00096000` is 614400, which is exactly 600KB). Then a 4 byte value that's probably a checksum, followed by `0xff` padding. Erased flash memory reads as `0xff`, so this padding is common in firmware.


### Step 2: Locating the Filesystem
---

This is what [binwalk](https://github.com/ReFirmLabs/binwalk) is for. It scans the file for known signatures (compression headers, filesystems, archives, certificates) at **every offset**, not just the start.

```
$ binwalk firmware.bin
DECIMAL  HEXADECIMAL  DESCRIPTION
614912  0x96200  SquashFS file system, little endian, version: 4.0, compression: xz, inode count: 23, block size: 131072, image size: 2062 bytes,
  created: 2024-02-29 15:00:00
```

There's a SquashFS filesystem starting at byte 614912. That lines up with the header too: 512 byte header + 614400 byte kernel = 614912.

It is worth understanding what binwalk is looking for. Every SquashFS filesystem starts with a "superblock", and the first 4 bytes of it are the magic string `hsqs` (that's `sqsh` stored little endian). You can find it with plain grep:

```
$ grep -obUa 'hsqs' firmware.bin
614912:hsqs
```

The result is the same. This is useful when binwalk misses something or reports many false positives in a large image.


### Step 3: Carving the Filesystem
---

`binwalk -e` can extract it automatically, but doing it manually once makes the process clear. We copy everything from offset 614912 to the end into a new file:

```
$ dd if=firmware.bin of=carved.sqsh bs=1 skip=614912 status=none
$ file carved.sqsh
carved.sqsh: Squashfs filesystem, little endian, version 4.0, xz compressed, 2062 bytes, 23 inodes, blocksize: 131072 bytes, created: Thu Feb 29 15:00:00 2024
```

Now `file` recognizes it, because the file starts with the magic bytes it knows. `unsquashfs -s` dumps the superblock info if you want more detail:

```
$ unsquashfs -s carved.sqsh
Found a valid SQUASHFS 4:0 superblock on carved.sqsh.
Creation or last append time Thu Feb 29 10:00:00 2024
Filesystem size 2062 bytes (2.01 Kbytes / 0.00 Mbytes)
Compression xz
Block size 131072
...
```


### Step 4: Extracting the Contents
---

Two options. `unsquashfs` extracts everything into a folder:

```
$ unsquashfs -d squashfs-root carved.sqsh
$ find squashfs-root -type f | sort
squashfs-root/bin/busybox
squashfs-root/etc/config/tr069.conf
squashfs-root/etc/default.cfg
squashfs-root/etc/dropbear_rsa_host_key.pem
squashfs-root/etc/init.d/rcS
squashfs-root/etc/passwd
squashfs-root/etc/shadow
squashfs-root/usr/sbin/cwmpd
squashfs-root/usr/sbin/httpd
squashfs-root/usr/sbin/telnetd
squashfs-root/var/www/cgi-bin/diag.cgi
```

Or you can mount it read-only with a loop device, which is what I did during the CTF:

```
$ sudo mount -t squashfs -o loop,ro carved.sqsh /mnt/fw
```

Either way, the device's entire root filesystem is now available for analysis.

Note that some vendors use modified SquashFS formats that the standard `unsquashfs` cannot open. In that case, `sasquatch` is a patched version that supports many vendor variants.


### Step 5: Searching for Secrets
---

This is my usual checklist, in order.


#### Hardcoded passwords

```
$ grep -rniE 'pass|psk|secret' --exclude=shadow .
etc/default.cfg:5:wifi_psk=changeme123
etc/default.cfg:7:web_pass=user
etc/default.cfg:9:support_pass=Sup3rS3cretAdm1n!
etc/config/tr069.conf:3:acs_password=tr069pass
```

There are several findings. `default.cfg` is the factory default configuration (what the device restores after a reset). The `web_pass=user` login is what the customer gets, but there's also a `techsupport` account, a hidden admin login reserved for the vendor or ISP. Because it's baked into the firmware, **every device** running this image ships with the same support password. A default Wi-Fi password shared across every unit is another common issue.

The `tr069.conf` file is for TR-069 (also called CWMP), the protocol ISPs use to remotely manage and push updates to customer devices. Those credentials authenticate to the ISP's management server, which is a significant attack surface in its own right.


#### Password hashes

```
$ cat etc/shadow
root:$1$Dp3Lq9xv$8iSN4VohhjR4DDoLOYRM.1:0:0:99999:7:::
admin:$1$aB3dE5gH$qk6Y9EUzQLMwtQxgz9AmW.:0:0:99999:7:::
```

The `$1$` prefix means **md5crypt**, which is old and fast to crack. The part between the second and third `$` is the salt. It remains common on embedded devices because it is simple. hashcat mode 500 handles it:

```
$ hashcat -m 500 -a 0 hashes.txt tiny.txt --quiet
$1$Dp3Lq9xv$8iSN4VohhjR4DDoLOYRM.1:admin1234
```

Root's password is `admin1234`. As with the config file, every device running this firmware shares the same root password.


#### Private keys

```
$ grep -rl 'PRIVATE KEY' .
etc/dropbear_rsa_host_key.pem
```

Dropbear is a lightweight SSH server common on embedded devices. Normally the device should generate its own host key on first boot. Shipping one in the firmware means every device shares the **same** SSH host key, so anyone with the firmware can impersonate any of these devices in a man in the middle attack. This mistake has appeared in real products from major vendors.


#### Startup scripts

```
$ cat etc/init.d/rcS
#!/bin/sh
mount -t proc proc /proc
/usr/sbin/telnetd -l /bin/login -p 23 &
/usr/sbin/httpd -h /var/www &
/usr/sbin/cwmpd -c /etc/config/tr069.conf &
```

The init scripts show what runs on the device and how it starts. Here, **telnet** starts on port 23 at boot. Combined with the cracked root password, that provides a full shell on the device.


#### The web interface

```
$ cat var/www/cgi-bin/diag.cgi
#!/bin/sh
echo "Content-type: text/plain"
echo
ping -c 1 $QUERY_STRING
```

This is the classic router "diagnostics" page. Whatever you put after the `?` in the URL is passed directly into a shell command with no quoting or filtering, so something like `/cgi-bin/diag.cgi?127.0.0.1|id` would run `id` on the device. This is one of the most common vulnerabilities in router web interfaces, and having the firmware means you can find it by reviewing code rather than testing blind.


### Automation
---

Once the manual process is familiar, several tools can automate much of it:

- **firmwalker**: a script that searches an extracted filesystem for passwords, keys, config files, and interesting binaries
- **linPEAS with `-f`**: `./linpeas.sh -f /mnt/fw` runs linPEAS against a folder instead of the live system. This is what I used in the CTF
- **EMBA**: a much bigger firmware analysis framework if you want to go deeper

The next step after static analysis is dynamic analysis. Real firmware binaries are usually MIPS or ARM, not x86, so you'd use `qemu-mipsel-static` or `qemu-arm-static` to run single binaries, or something like FirmAE to emulate the whole device.


### Summary
---

- Firmware is usually a vendor header + kernel + root filesystem, and the root filesystem contains the most useful information.
- `file` won't recognize vendor images. Use `xxd` to inspect the header and `binwalk` to find what's inside.
- SquashFS starts with the magic bytes `hsqs`, so you can find it with grep and carve it with `dd`.
- Extract with `unsquashfs` or mount it read-only with `-o loop`.
- Look for default configs, hardcoded passwords, `/etc/shadow`, private keys, init scripts, and CGI scripts.
- Anything hardcoded in firmware is the same on **every** device, which is what makes these issues so serious.

When firmware isn't available for download, the next step is reading it directly from the device's flash chip.
