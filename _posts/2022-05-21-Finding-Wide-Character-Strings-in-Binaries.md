## Finding Wide Character Strings in Binaries
---

During Cyber Apocalypse 2022 there was a reversing challenge called WIDE. My first step was to run `strings` on the binary and search for anything that looked like a password, which returned nothing useful. The challenge name was the hint, and it made sense once I opened the binary in Ghidra and saw a call to `wcscmp`.

This post covers what wide characters are, why the default `strings` command cannot see them, and one other common way strings are hidden inside binaries.


### Background: How `strings` Works
---

If you're new to reverse engineering, `strings` is usually one of the first tools you run against a file. It walks through every byte and prints any run of **printable characters** that's at least 4 characters long (you can change the minimum with `-n`).

It's simple, and it works surprisingly often. People leave passwords, URLs, debug messages, file paths, and API keys in binaries all the time.

The catch is that by default `strings` is looking for **single-byte** characters. Every letter is exactly one byte: `A` is `0x41`, `B` is `0x42`, and so on. That's plain ASCII (which is also what UTF-8 looks like for normal English text).


### What Is a Wide Character?
---

C has a second character type called `wchar_t`, short for "wide character". It was added so programs could handle text outside of ASCII (accents, Cyrillic, Chinese, etc.) by giving every character more room. The important detail is that **the size depends on the platform**.

A quick test on Linux:

```c
#include <stdio.h>
#include <wchar.h>
int main(void){ printf("sizeof(char)=%zu sizeof(wchar_t)=%zu\n", sizeof(char), sizeof(wchar_t)); return 0; }
```

```
$ ./sz
sizeof(char)=1 sizeof(wchar_t)=4
```

So on Linux a `wchar_t` is **4 bytes** and wide strings are stored as UTF-32. On Windows a `wchar_t` is **2 bytes** and wide strings are UTF-16. That's also why so many Windows API functions come in two versions, like `CreateFileA` (ANSI, single byte) and `CreateFileW` (wide).

Here's what the same five letters look like in each encoding:

```
>>> 'sup3r'.encode('utf-16-le')
b's\x00u\x00p\x003\x00r\x00'
>>> 'sup3r'.encode('utf-32-le')
b's\x00\x00\x00u\x00\x00\x00p\x00\x00\x003\x00\x00\x00r\x00\x00\x00'
```

Every letter is followed by null bytes. When `strings` scans this data, it sees `s`, then reaches `0x00`, which isn't printable, so it resets its count. It never finds 4 printable characters in a row and skips the string entirely.


### Building a Test Binary
---

To avoid spoiling the original challenge, I wrote a small program that reproduces the behaviour. It has a normal string, a wide "secret" string, and compares your input using `wcscmp` (the wide version of `strcmp`).

```c
#include <stdio.h>
#include <wchar.h>
#include <locale.h>

const char banner[] = "Welcome to the vault";
const wchar_t secret[] = L"sup3r_s3cr3t_k3y";

int main(void) {
    setlocale(LC_ALL, "");
    wchar_t key[64];

    printf("%s\n", banner);
    printf("Enter the key: ");
    if (fgetws(key, 64, stdin) == NULL) return 1;
    key[wcscspn(key, L"\n")] = L'\0';

    if (wcscmp(key, secret) == 0)
        puts("Correct!");
    else
        puts("Nope.");
    return 0;
}
```

The `L` in front of `L"sup3r_s3cr3t_k3y"` is what tells the compiler to store it as a wide string.

```
$ gcc -O0 -o wide wide.c
```


#### Attempt 1: Default `strings`

```
$ strings wide | grep -i -e vault -e sup3r -e key -e Nope
Welcome to the vault
Enter the key: 
Nope.
```

The banner and prompts appear, but the secret does not. This matches what I saw during the CTF.


#### Attempt 2: Inspecting the Raw Bytes

Constant strings usually live in the `.rodata` (read-only data) section, so let's dump it:

```
$ objdump -s -j .rodata wide

Contents of section .rodata:
 2000 01000200 00000000 00000000 00000000  ................
 2010 00000000 00000000 00000000 00000000  ................
 2020 57656c63 6f6d6520 746f2074 68652076  Welcome to the v
 2030 61756c74 00000000 00000000 00000000  ault............
 2040 73000000 75000000 70000000 33000000  s...u...p...3...
 2050 72000000 5f000000 73000000 33000000  r..._...s...3...
 2060 63000000 72000000 33000000 74000000  c...r...3...t...
 2070 5f000000 6b000000 33000000 79000000  _...k...3...y...
 2080 00000000 00456e74 65722074 6865206b  .....Enter the k
 2090 65793a20 00000000 0a000000 00000000  ey: ............
 20a0 436f7272 65637421 004e6f70 652e00    Correct!.Nope.. 
```

The secret is stored directly after the banner. The pattern `s...u...p...3...` (one letter followed by three null bytes) indicates UTF-32. For UTF-16 on Windows you would see `s.u.p.3.` instead. This pattern is easy to recognize in hex dumps once you know to look for it.


#### Attempt 3: Specifying the Encoding

`strings` supports other encodings through the `-e` option:

| Flag | Meaning | Use it for |
|---|---|---|
| `-e s` | 7-bit single byte (the default) | Normal ASCII |
| `-e S` | 8-bit single byte | Latin-1 and friends |
| `-e l` | 16-bit little endian | **Windows** wide strings |
| `-e b` | 16-bit big endian | Uncommon |
| `-e L` | 32-bit little endian | **Linux** wide strings |
| `-e B` | 32-bit big endian | Rare |

```
$ strings -e L wide
sup3r_s3cr3t_k3y
```

With the correct encoding, the secret appears immediately. A small shell function makes it easy to check the common encodings at once:

```bash
allstrings() { for e in s l L; do strings -a -e $e "$1"; done; }
```


#### Attempt 4: Tracing Library Calls

If the binary is dynamically linked and calls `wcscmp` from libc, there is an even quicker option. `ltrace` hooks library calls and prints their arguments, and it understands wide strings too:

```
$ printf 'test\n' | ltrace ./wide
setlocale(LC_ALL, "")                            = "C.UTF-8"
puts("Welcome to the vault")                     = 21
printf("Enter the key: ")                        = 15
fgetws("test\n", 64, 0xfbad2088)                 = "test\n"
wcscspn("test\n", "\n")                          = 4
wcscmp("test", "sup3r_s3cr3t_k3y")               = 1
puts("Nope.")                                    = 6
```

The comparison reveals the expected value directly. This won't work if the binary is statically linked or implements the comparison itself, but it is worth trying before opening a disassembler.


### Stack Strings
---

While testing this, I came across another way strings can be hidden. If you declare a string as a local array **inside** a function, the compiler doesn't always store it in `.rodata`. Sometimes it builds the string on the stack at runtime using `mov` instructions.

```c
int main(int argc, char **argv) {
    char pw[] = "this_one_is_sneaky";
    if (argc > 1 && strcmp(argv[1], pw) == 0) puts("ok");
    return 0;
}
```

```
$ strings stack | grep -i -e sneak -e this -e _one
this_oneH
```

Only a partial fragment appears. The disassembly shows why:

```
movabs rax,0x656e6f5f73696874
movabs rdx,0x61656e735f73695f
mov    QWORD PTR [rbp-0x20],rax
mov    QWORD PTR [rbp-0x18],rdx
mov    DWORD PTR [rbp-0x11],0x796b61
```

Those large immediate values **are** the string, 8 bytes at a time. They appear reversed because x86 is little endian (the lowest byte is stored first). Decoding them:

```
>>> struct.pack('<Q', 0x656e6f5f73696874)
b'this_one'
>>> struct.pack('<Q', 0x61656e735f73695f)
b'_is_snea'
>>> struct.pack('<I', 0x796b61)
b'aky\x00'
```

Here the compiler did this as an optimization, but malware authors use the same technique deliberately because it defeats `strings` at no cost. Mandiant's [FLOSS](https://github.com/mandiant/flare-floss) is designed for this. It finds normal strings, wide strings, and also emulates code to rebuild stack strings like the one above.


### Summary
---

- `strings` only finds single-byte text by default. Wide strings are invisible to it.
- Windows wide strings are UTF-16, so use `strings -e l`. Linux wide strings are UTF-32, so use `strings -e L`.
- Check the imports. If you see `wcscmp`, `wcslen`, `MultiByteToWideChar`, or any Windows API ending in `W`, there are wide strings in there.
- In a hex dump, `s.u.p.` means UTF-16 and `s...u...p...` means UTF-32.
- Try `ltrace` before opening a disassembler. Library calls often reveal the values being compared.
- Strings built on the stack won't show up either. FLOSS can recover them.

It is worth reading the documentation for tools you use every day. The `-e` option is easy to overlook, but it makes a significant difference.
