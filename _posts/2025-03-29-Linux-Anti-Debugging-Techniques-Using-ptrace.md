## Linux Anti-Debugging Techniques Using ptrace
---

I recently worked on a reversing challenge where the binary behaved normally when run directly but exited with a warning message when run under gdb. Ghidra showed a small function calling `ptrace` at the start of `main`. I bypassed it using a known gdb technique, but I wanted to understand **why** it worked, so I wrote my own anti-debugging binary and bypassed it three different ways.

This technique appears frequently in reverse engineering challenges and in real malware, so it is worth understanding in detail.


### Background: How Debuggers Work on Linux
---

On Linux, debuggers like gdb are built on top of a single system call: **`ptrace`** (process trace). It lets one process (the tracer) control another one (the tracee). With it, the tracer can:

- stop and resume the tracee
- read and write its memory and registers
- get notified about signals and system calls

Breakpoints are built on top of this too. When you set a breakpoint, gdb uses `ptrace` to overwrite the instruction at that address with `0xCC` (the `int3` instruction). When the CPU hits it, the program traps, the kernel stops it, and gdb gets control.

`strace` (which watches system calls) and `ltrace` (which watches library calls) also rely on `ptrace`.

There are two ways to become a tracer:

- **`PTRACE_ATTACH`**: attach to a process that's already running (`gdb -p <pid>`)
- **`PTRACE_TRACEME`**: a process asks to be traced by its parent. When you run `gdb ./program`, gdb forks, the child calls `PTRACE_TRACEME`, and then runs your program

The rule that makes this anti-debugging technique possible: **a process can only have one tracer at a time.**


### The Technique
---

If a program calls `ptrace(PTRACE_TRACEME)` on itself:

- **not being debugged**: it works and returns `0`
- **already being debugged**: it fails with `-1` because it already has a tracer

A program can therefore call it and check the result. Here is my version, loosely based on the challenge:

```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/ptrace.h>

void anti_debug(void) {
    if (ptrace(PTRACE_TRACEME, 0, 1, 0) == -1) {
        puts("Debugger detected. Bye.");
        exit(1);
    }
}

int main(void) {
    anti_debug();
    puts("The secret is: HTB{not_a_real_flag}");
    return 0;
}
```

```
$ gcc -O0 -o scroll scroll.c

$ ./scroll
The secret is: HTB{not_a_real_flag}

$ gdb -q -batch -ex run ./scroll
Debugger detected. Bye.
[Inferior 1 (process 3166736) exited with code 01]
```

It also detects `strace` and `ltrace`, since both need to be the tracer:

```
$ strace ./scroll 2>&1 | grep -E 'ptrace|exit'
ptrace(PTRACE_TRACEME)                  = -1 EPERM (Operation not permitted)
exit_group(1)                           = ?

$ ltrace ./scroll
ptrace(0, 0, 1, 0)                               = -1
puts("Debugger detected. Bye.")                  = 24
```

The `strace` output shows exactly what happens. The kernel says `EPERM`, "operation not permitted", because the process is already being traced.

Here is the disassembly of `anti_debug`. These lines will be important later:

```
0000000000001159 <anti_debug>:
    ...
    1176:   call   1040 <ptrace@plt>
    117b:   cmp    rax,0xffffffffffffffff
    117f:   jne    119a <anti_debug+0x41>
    1181:   lea    rax,[rip+0xe80]          # "Debugger detected. Bye."
    1188:   mov    rdi,rax
    118b:   call   1030 <puts@plt>
    1190:   mov    edi,0x1
    1195:   call   1050 <exit@plt>
    119a:   nop
    119b:   pop    rbp
    119c:   ret
```

Call `ptrace`, compare the return value (in `rax`) to `-1`, and if it's **not** equal, jump past the exit. There are several points where this check can be bypassed.


### Bypass 1: Modifying the Return Value in gdb
---

This is the technique I used during the challenge. gdb can stop the program every time it makes a specific system call using a **catchpoint**:

```
(gdb) catch syscall ptrace
Catchpoint 1 (syscall 'ptrace' [101])
(gdb) commands 1
>set $rax = 0
>continue
>end
(gdb) run
```

```
Catchpoint 1 (call to syscall ptrace), 0x00007ffff7d1d749 in ptrace () from /usr/lib/libc.so.6
Catchpoint 1 (returned from syscall ptrace), 0x00007ffff7d1d749 in ptrace () from /usr/lib/libc.so.6
The secret is: HTB{not_a_real_flag}
[Inferior 1 (process 3167355) exited normally]
```

Here is why it works. A syscall catchpoint triggers **twice**: once when the program enters the syscall, and once when the kernel returns from it. On x86-64, a syscall's return value comes back in the `rax` register. So when the catchpoint fires on the return, `set $rax = 0` overwrites the `-1` with a `0` before the program ever sees it.

The `ptrace` call still failed in the kernel. We only changed the result the program sees. (The `set` also runs on the entry stop, but it doesn't matter there since the kernel overwrites `rax` with the real result anyway.)


### Bypass 2: Replacing `ptrace` with LD_PRELOAD
---

The program doesn't make the system call directly. It calls the `ptrace()` wrapper function in libc, which makes the syscall for it. And since it's a dynamically linked binary, we get to decide which `ptrace()` function it finds.

`LD_PRELOAD` tells the dynamic linker to load a library of our choosing **before** anything else. If that library has a function called `ptrace`, it wins over libc's version. So we can provide one that always reports success:

```c
long ptrace(int request, int pid, void *addr, void *data) {
    return 0;
}
```

```
$ gcc -shared -fPIC -o fakeptrace.so fakeptrace.c

$ gdb -q -batch -ex 'set environment LD_PRELOAD=./fakeptrace.so' -ex run ./scroll
The secret is: HTB{not_a_real_flag}
[Inferior 1 (process 3167390) exited normally]
```

This approach works with any tool, not just gdb. The limitation is that it only works if the binary is dynamically linked and calls the libc wrapper. A statically linked binary, or one that uses the `syscall` instruction directly, never looks up `ptrace` through the dynamic linker, so the replacement is never called.


### Bypass 3: Patching the Binary
---

Since the check is in the code, we can modify the code. Looking at the disassembly again:

```
    117f:   jne    119a <anti_debug+0x41>
```

In machine code that's two bytes: `75 19`. `75` is the opcode for `jne` (jump if not equal) and `19` is how far to jump. If we change `75` to `eb`, which is the opcode for an unconditional `jmp`, the program **always** skips the exit, no matter what `ptrace` returns.

You can do this in Ghidra or Cutter, but for a single byte Python is quicker:

```python
data = bytearray(open('scroll','rb').read())
off = 0x117f
print('before:', data[off:off+2].hex())
data[off] = 0xeb
open('scroll_patched','wb').write(data)
print('after: ', data[off:off+2].hex())
```

```
before: 7519
after:  eb19

$ objdump -d -M intel scroll_patched | grep ' 117f:'
    117f:   eb 19                   jmp    119a <anti_debug+0x41>

$ gdb -q -batch -ex run ./scroll_patched
The secret is: HTB{not_a_real_flag}
[Inferior 1 (process 3167933) exited normally]
```

(The file offset matches the address here because of how this small binary is laid out. In bigger binaries you'll need to convert a virtual address to a file offset using the section headers, which `readelf -S` shows you.)

Patching is the most reliable option because it works regardless of how the check is implemented, as long as you can locate it.


### Other Detection Techniques
---

`PTRACE_TRACEME` is the most common one, but there are several other ways a program can tell it's being debugged.


#### TracerPid in /proc

Every process can read `/proc/self/status`, which includes a `TracerPid` line. It's `0` normally and the debugger's PID when traced:

```
$ ./tracerpid
TracerPid:	0

$ gdb -q -batch -ex run ./tracerpid
TracerPid:	3167946
```

None of the bypasses above deal with this one except patching. It reads a file instead of calling `ptrace`, so there's no return value to fake.


#### Calling ptrace twice

This technique defeats a simple `LD_PRELOAD` bypass. The program calls `PTRACE_TRACEME` **twice**. If no debugger is attached, the first call succeeds and the second call fails (because now it's being traced by its parent). If both calls succeed, something is faking the results:

```c
long first = ptrace(PTRACE_TRACEME, 0, 0, 0);
long second = ptrace(PTRACE_TRACEME, 0, 0, 0);
if (first != 0 || second != -1) {
    puts("Nice try.");
    exit(1);
}
```

```
$ ./twice
The secret is: HTB{still_not_real}

$ LD_PRELOAD=./fakeptrace.so ./twice
Nice try.
```

The replacement `ptrace` always returns `0`, so it was detected. The workaround is a replacement that counts its calls, returning `0` the first time and `-1` after that.


#### Additional techniques

- **Parent process name**: read `/proc/<parent pid>/cmdline` and check if it says `gdb`, `strace`, etc.
- **Timing checks**: measure the time before and after a block of code. Single stepping makes it take far longer than expected.
- **Breakpoint scanning**: read your own code and look for `0xCC` bytes that shouldn't be there.
- **Environment variables**: gdb sets `LINES` and `COLUMNS` in the program's environment, and some programs check for that.


### Quick Reference
---

| Check | How it detects you | Easiest bypass |
|---|---|---|
| `ptrace(PTRACE_TRACEME)` | Fails if a tracer already exists | gdb catchpoint + `set $rax = 0`, LD_PRELOAD, or patch |
| Double `ptrace` call | Expects exactly one success then one failure | Stateful LD_PRELOAD or patch |
| `TracerPid` in `/proc/self/status` | Non-zero when traced | Patch the check |
| Parent process name | Parent is `gdb` | Attach to the running process instead of launching it |
| Timing | Code runs too slow | Patch, or don't single step through that part |
| `0xCC` scanning | Finds software breakpoints | Use hardware breakpoints (`hbreak` in gdb) |


### Summary
---

- Linux debuggers, strace, and ltrace are all built on the `ptrace` syscall.
- A process can only have one tracer, so `PTRACE_TRACEME` failing means a debugger is already attached.
- In gdb, `catch syscall ptrace` plus `set $rax = 0` fakes a successful return.
- `LD_PRELOAD` can swap out libc's `ptrace` for one that always succeeds (dynamic binaries only).
- Patching `jne` (`0x75`) to `jmp` (`0xEB`) removes the check permanently.
- Be aware of other checks such as `TracerPid` and the double `ptrace` check.

The main lesson for me was to review the binary in Ghidra **before** running it in a debugger. Identifying checks like this one first saves a lot of time.
