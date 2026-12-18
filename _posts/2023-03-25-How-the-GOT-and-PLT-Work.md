## How the GOT and PLT Work in ELF Binaries
---

I've been working through Linux exploit development material, and two structures come up constantly: the **GOT** and the **PLT**. Techniques such as ret2plt, GOT overwrites, and libc address leaks all depend on them. I knew the GOT was "a table of addresses", but I wanted to understand exactly how it works, so I compiled a small program and observed it in gdb.

It is an elegant design, and seeing it in action makes the related attacks much easier to understand.


### Background: Static vs Dynamic Linking
---

When you call `puts()` in a C program, the code for `puts` isn't something you wrote. It lives in the C standard library (libc). There are two ways your program can get access to it:

- **Static linking** copies the code for `puts` (and everything it depends on) directly into your binary. The file is larger, but it has no external dependencies.
- **Dynamic linking** records a reference in your binary stating "I need `puts` from `libc.so.6`". When the program starts, the **dynamic linker** (`ld.so`) loads libc into memory and resolves the references.

Almost everything on a normal Linux system is dynamically linked. It saves a significant amount of disk space and memory since every program shares one copy of libc, and you can patch libc once instead of recompiling everything.

But there's a problem. With ASLR turned on, libc gets loaded at a **different random address every time** the program runs. So the compiler has no idea where `puts` will be when it builds your binary. It can't simply write `call 0x7ffff7c83ee0`.

The fix is a layer of indirection:

- Your code calls a small stub function in the **PLT** (Procedure Linkage Table).
- That stub jumps to whatever address is stored in the **GOT** (Global Offset Table).
- The GOT is a writable table that the dynamic linker fills in with the real addresses at runtime.

A useful analogy is the contacts list on your phone. You don't memorize a number, you select a contact. If the number changes, you update one entry and every call still works. The code never changes, only the table does.


### The Test Program
---

```c
#include <stdio.h>

int main(void) {
    puts("first call");
    puts("second call");
    return 0;
}
```

Calling `puts` twice is deliberate, for reasons that will become clear below.

```
$ gcc -O0 -no-pie -fno-pie -fcf-protection=none -Wl,-z,lazy -Wl,-z,norelro -o got got.c
```

The flags:

- `-no-pie` keeps the binary at a fixed address so the numbers below are stable
- `-Wl,-z,lazy` forces **lazy binding** (explained below). I added it explicitly because some toolchains now resolve everything at startup by default
- `-Wl,-z,norelro` leaves the GOT fully writable (the vulnerable configuration, covered later)
- `-fcf-protection=none` removes an extra `.plt.sec` section that newer compilers add, which makes the output harder to follow


### The Sections Involved
---

```
$ readelf -S -W got | grep -E '\.plt|\.got'
  [ 9] .rela.plt   RELA      0000000000400560 000560 000018 18  AI  4  24  8
  [11] .plt        PROGBITS  0000000000401020 001020 000020 10  AX  0   0 16
  [23] .got        PROGBITS  00000000004033f0 0023f0 000020 08  WA  0   0  8
  [24] .got.plt    PROGBITS  0000000000403410 002410 000020 08  WA  0   0  8
```

| Section | Flags | What it holds |
|---|---|---|
| `.plt` | AX (alloc, execute) | The little stub functions your code actually calls |
| `.got.plt` | WA (write, alloc) | The table of addresses for functions (this is what people usually mean by "the GOT") |
| `.got` | WA | Addresses for global variables and other non-function symbols |
| `.rela.plt` | A | Instructions for the dynamic linker: "put the address of X here" |

Notice that the PLT is executable but **not** writable, and the GOT is writable but **not** executable. That separation is central to the design. Code stays read-only, and only the data table gets patched.

The relocation entry spells out the job for the dynamic linker:

```
$ readelf -r -W got
Relocation section '.rela.plt' at offset 0x560 contains 1 entry:
    Offset             Info             Type               Symbol's Value  Symbol's Name + Addend
0000000000403428  0000000300000007 R_X86_64_JUMP_SLOT     0000000000000000 puts@GLIBC_2.2.5 + 0
```

In plain English: "Once you locate `puts`, write its address at `0x403428`." Keep `0x403428` in mind. It is the GOT entry for `puts`.


### The PLT Stub
---

Here's what `main` looks like. Both calls go to `puts@plt`, not to libc directly:

```
0000000000401136 <main>:
  401136:   push   rbp
  401137:   mov    rbp,rsp
  40113a:   mov    edi,0x402004
  40113f:   call   401030 <puts@plt>
  401144:   mov    edi,0x40200f
  401149:   call   401030 <puts@plt>
  ...
```

And here's the PLT itself:

```
0000000000401020 <puts@plt-0x10>:
  401020:   push   QWORD PTR [rip+0x23f2]        # 403418 <_GLOBAL_OFFSET_TABLE_+0x8>
  401026:   jmp    QWORD PTR [rip+0x23f4]        # 403420 <_GLOBAL_OFFSET_TABLE_+0x10>

0000000000401030 <puts@plt>:
  401030:   jmp    QWORD PTR [rip+0x23f2]        # 403428 <puts@GLIBC_2.2.5>
  401036:   push   0x0
  40103b:   jmp    401020 <_init+0x20>
```

`puts@plt` is only three instructions:

1. `jmp [0x403428]` jumps to whatever address is stored in the GOT entry for `puts`
2. `push 0x0` pushes the relocation index (`puts` is entry 0 in `.rela.plt`)
3. `jmp 401020` jumps to the very first PLT entry (usually called PLT0)

PLT0 is shared by every function. It pushes `GOT[1]` and jumps to `GOT[2]`. Those first few GOT slots are reserved:

- `GOT[0]` the address of the binary's `.dynamic` section
- `GOT[1]` a pointer to the linker's info about this binary (the `link_map`)
- `GOT[2]` the address of the resolver function inside `ld.so`

Since `jmp` doesn't return, it isn't obvious how execution would ever reach steps 2 and 3. That is the key to the design.


### Watching Lazy Binding Happen
---

I set breakpoints right before each call to `puts` and looked at the GOT entry each time.

**Before the first call:**

```
=== before first puts: GOT entry for puts ===
0x403428 <puts@got.plt>:	0x0000000000401036

=== GOT[1] and GOT[2] (link_map, resolver) ===
0x403418:	0x00007ffff7ffe3c0	0x00007ffff7fd3ea0
```

Look at that value. The GOT entry for `puts` contains `0x401036`, which is the `push 0x0` instruction **inside `puts@plt` itself**. So on the first call, `jmp [GOT]` effectively jumps to the next instruction. The stub pushes the relocation index, jumps to PLT0, and PLT0 calls the resolver in `ld.so` (that `0x7ffff7fd3ea0` address).

The resolver looks up `puts` in libc, **writes the real address into the GOT**, and then jumps to `puts`.

**Before the second call:**

```
=== before second puts: GOT entry for puts ===
0x403428 <puts@got.plt>:	0x00007ffff7c83ee0
puts in section .text of /usr/lib/libc.so.6
$1 = {<text variable, no debug info>} 0x7ffff7c83ee0 <puts>
```

The GOT entry now holds the actual address of `puts` in libc. This time `jmp [GOT]` goes straight there, no resolver involved.

Here's the whole flow:

```
First call:
  main -> puts@plt -> jmp [puts@got] --+
                                       |  (GOT still points back into the stub)
                     push 0  <---------+
                     jmp PLT0 -> resolver in ld.so
                                   - finds puts in libc
                                   - writes its address into puts@got
                                   - jumps to puts

Every call after that:
  main -> puts@plt -> jmp [puts@got] ---------------------------> puts in libc
```

This is what **lazy binding** means. A function's address only gets looked up the first time it's actually called. A big program might import hundreds of functions and only use a few of them on a given run, so this saves a lot of startup time.


### Why This Matters to Attackers
---

Consider this from an attacker's perspective. There is a table of function pointers at a known address (no PIE), the program **jumps through** it every time it calls a library function, and it is writable. That makes it a very attractive target.

**1. GOT overwrites.** If you find a bug that lets you write to an arbitrary address (a format string bug is the classic one), you can replace a GOT entry with the address of something else. Here I used gdb to simulate that write and swap `puts` for `system` right before the second call:

```
(gdb) set {long}0x403428 = (long)&system
(gdb) x/gx 0x403428
0x403428 <puts@got.plt>:	0x00007ffff7c54740
(gdb) info symbol *(long*)0x403428
system in section .text of /usr/lib/libc.so.6
(gdb) continue
sh: line 1: second: command not found
```

The program called what it thought was `puts("second call")`, but it actually ran `system("second call")`, which tried to execute a command called `second`. If the string were attacker controlled, such as a username printed later, this would result in command execution.

**2. Leaking libc.** After a function has been resolved, its GOT entry holds a real libc address. If you can get the program to print that value (for example by calling `puts@plt` with `puts@got` as the argument, which is the classic **ret2plt** trick), you learn exactly where libc is loaded. Subtract the known offset of `puts` inside libc and you have the libc base address, which defeats ASLR.

**3. The PLT is a fixed target.** In a non-PIE binary, PLT addresses never change. If the binary itself uses `system`, you can return directly to `system@plt` without knowing where libc is at all.


### The Fix: RELRO
---

The defense against GOT overwrites is called **RELRO** (RELocation Read-Only). There are two levels:

| | Partial RELRO | Full RELRO |
|---|---|---|
| Linker flags | `-z relro` | `-z relro -z now` |
| When functions are resolved | Lazily, on first call | All of them at startup |
| GOT for functions | Writable | Read-only after startup |
| GOT overwrite possible? | Yes | No |
| Cost | None | Slower startup for big programs |

With Full RELRO, the dynamic linker resolves every imported function before `main` even runs, then uses `mprotect` to make the whole GOT read-only. No lazy binding, no writable table. Here is the same program built with Full RELRO:

```
$ gcc -O0 -no-pie -fcf-protection=none -Wl,-z,now -Wl,-z,relro -o got_now got.c

$ readelf -d got_now | grep FLAGS
 0x000000000000001e (FLAGS)              BIND_NOW
 0x000000006ffffffb (FLAGS_1)            Flags: NOW

$ readelf -l got_now | grep -i relro
  GNU_RELRO      0x0000000000002dc0 0x0000000000403dc0 0x0000000000403dc0

$ readelf -S -W got_now | grep -E '\.got'
  [23] .got        PROGBITS  0000000000403fc0 002fc0 000040 08  WA  0   0  8
```

`BIND_NOW` means everything is resolved at startup, the `GNU_RELRO` segment is made read-only after loading, and the separate `.got.plt` section no longer exists. Everything is placed in `.got`, which lives inside the read-only region.

`checksec` reports this at a glance, and it is one of the first things I check on any binary exploitation challenge:

- **No RELRO / Partial RELRO**: GOT overwrites are possible
- **Full RELRO**: the GOT cannot be overwritten, but it can still be **read** to leak libc addresses


### Summary
---

- Dynamically linked programs don't know where libc functions live until runtime.
- Code calls a stub in the **PLT**, which jumps through an address stored in the **GOT**.
- With lazy binding, the GOT entry starts out pointing back into the PLT stub, which calls the resolver in `ld.so` on the first call. After that it points straight at libc.
- A writable GOT means an arbitrary write can redirect any library call (like `puts` -> `system`).
- A resolved GOT entry is a libc address, so reading it defeats ASLR.
- Full RELRO resolves everything at startup and makes the GOT read-only.

The best way to understand this is to run the gdb steps yourself. Break before and after the first call to any libc function and examine its GOT entry with `x/gx`. Watching the value change from a PLT address to a libc address makes the whole mechanism clear.
