## Understanding the x86 Stack Frame
---

I've been studying buffer overflows recently, and most tutorials show the same diagram of the stack, with boxes labelled saved EBP and return address. I wanted to understand **why** the stack is laid out that way, so I compiled a minimal program, opened it in gdb, and watched the stack change one instruction at a time.

This post is that walkthrough. Once this layout is clear, a classic stack buffer overflow is only one additional step, which I demonstrate at the end.


### Background: What Is the Stack?
---

When a program runs, the operating system gives it a chunk of memory that's split into a few regions. Roughly:

```
 high addresses   +------------------+
                  |      stack       |   local variables, function calls
                  |        |         |   (grows DOWN toward lower addresses)
                  |        v         |
                  |                  |
                  |        ^         |
                  |        |         |
                  |       heap       |   malloc() memory (grows UP)
                  +------------------+
                  |   .data / .bss   |   global variables
                  +------------------+
                  |      .text       |   the actual code
 low addresses    +------------------+
```

The **stack** is the scratch space functions use while they run. It holds local variables, arguments passed to functions (on 32-bit x86), and most importantly, the address to jump back to when a function is done.

It works like a stack of plates. You can only put something on top (**push**) or take the top thing off (**pop**). The part that often causes confusion is that on x86 the stack **grows down**. Pushing something makes the top of the stack move to a **lower** address.

There are four registers worth knowing for this post:

| Register | Name | Job |
|---|---|---|
| `ESP` | Stack Pointer | Always points at the top of the stack |
| `EBP` | Base Pointer | A fixed reference point for the current function's chunk of the stack |
| `EIP` | Instruction Pointer | The address of the next instruction the CPU will run |
| `EAX` | Accumulator | General purpose, but return values come back in here |

And the instructions that touch the stack:

| Instruction | What it really does |
|---|---|
| `push X` | ESP = ESP - 4, then write X at ESP |
| `pop X` | read the value at ESP into X, then ESP = ESP + 4 |
| `call F` | push the address of the next instruction, then jump to F |
| `ret` | pop the top of the stack into EIP (jump to it) |
| `leave` | mov esp, ebp then pop ebp (undo the function's setup) |

Keep `call` and `ret` in mind. They are the reason this matters for exploitation.


### The Test Program
---

Here is the program:

```c
#include <stdio.h>

int add(int a, int b) {
    int result = a + b;
    return result;
}

int main(void) {
    int x = add(5, 7);
    printf("%d\n", x);
    return 0;
}
```

I compiled it with several flags that disable modern features which make the disassembly harder to read:

```
$ gcc -m32 -O0 -fno-pic -no-pie -fno-stack-protector -fcf-protection=none \
      -mpreferred-stack-boundary=2 -fno-asynchronous-unwind-tables -o frames frames.c
```

- `-m32` builds a 32-bit binary (EBP/ESP instead of RBP/RSP)
- `-O0` turns off optimization so the output maps closely to the source
- `-fno-pic -no-pie` keeps addresses fixed so they're easier to follow
- `-fno-stack-protector` removes stack canaries (explained near the end)
- `-fcf-protection=none` removes the `endbr32` instructions at the start of functions
- `-mpreferred-stack-boundary=2` stops gcc from padding the stack for alignment


### Reading the Disassembly
---

```
$ objdump -d -M intel frames

08049176 <add>:
 8049176:   push   ebp
 8049177:   mov    ebp,esp
 8049179:   sub    esp,0x4
 804917c:   mov    edx,DWORD PTR [ebp+0x8]
 804917f:   mov    eax,DWORD PTR [ebp+0xc]
 8049182:   add    eax,edx
 8049184:   mov    DWORD PTR [ebp-0x4],eax
 8049187:   mov    eax,DWORD PTR [ebp-0x4]
 804918a:   leave
 804918b:   ret

0804918c <main>:
 804918c:   push   ebp
 804918d:   mov    ebp,esp
 804918f:   sub    esp,0x4
 8049192:   push   0x7
 8049194:   push   0x5
 8049196:   call   8049176 <add>
 804919b:   add    esp,0x8
 804919e:   mov    DWORD PTR [ebp-0x4],eax
 ...
```

Two things to notice in `main` before running it:

- The arguments get pushed **right to left**. `7` goes first, then `5`. That way `a` (the first argument) ends up closest to the top of the stack.
- After `add` returns, `main` does `add esp,0x8` to discard the two arguments it pushed. The caller cleans up. This convention is called **cdecl** and it's the default for 32-bit C on Linux.

Now we can step through it.


### Step 1: Pushing the Arguments
---

I set a breakpoint right on the `call` instruction, after both arguments were pushed:

```
=== before call add (args pushed) ===
esp            0xffffc02c
ebp            0xffffc038
eip            0x8049196 <main+10>
0xffffc02c:	0x00000005	0x00000007	0xffffc104	0xf7ffcca0
```

ESP points at `5`, with `7` directly after it, exactly as pushed.


### Step 2: `call` Pushes the Return Address
---

Now the first instruction of `add`, right after the `call`:

```
=== first instruction of add (return addr on top) ===
esp            0xffffc028
ebp            0xffffc038
eip            0x8049176 <add>
0xffffc028:	0x0804919b	0x00000005	0x00000007	0xffffc104
```

ESP decreased by 4 and there is a new value on top: `0x0804919b`. Look back at the disassembly. That's the address of `add esp,0x8` in `main`, the instruction **right after** the call. This is the **return address**. It's how `add` knows where to go back to when it's done.

This detail is important. The address that controls where execution continues is stored in ordinary writable memory, directly next to the function's local variables.


### Step 3: The Prologue
---

Every function (without optimization) starts with these same three instructions, called the **prologue**:

```
push   ebp          <- save main's base pointer
mov    ebp,esp      <- our frame starts here
sub    esp,0x4      <- make room for 4 bytes of local variables
```

After the first two:

```
=== after push ebp / mov ebp,esp ===
esp            0xffffc024
ebp            0xffffc024
0xffffc024:	0xffffc038	0x0804919b	0x00000005	0x00000007
```

`main`'s old EBP (`0xffffc038`) is now saved on the stack, and EBP points at it. This gives `add` a fixed reference point. ESP moves as values are pushed and popped, but EBP stays constant for the whole function, so the compiler can address everything relative to it.

By the time execution reaches `leave`, the result has been stored as well. Here's the full picture of what's called the **stack frame** for `add`:

```
              address      value
 higher   0xffffc030    0x00000007    b                [ebp+0xc]
    ^     0xffffc02c    0x00000005    a                [ebp+0x8]
    |     0xffffc028    0x0804919b    return address   [ebp+0x4]
    |     0xffffc024    0xffffc038    saved EBP        [ebp]       <- EBP
 lower    0xffffc020    0x0000000c    result (12)      [ebp-0x4]   <- ESP
```

This explains the disassembly. Arguments are **above** EBP (`[ebp+0x8]` is `a`, `[ebp+0xc]` is `b`) and local variables are **below** it (`[ebp-0x4]` is `result`). With this diagram in mind, compiler output becomes much easier to read.


### Step 4: The Epilogue (`leave` and `ret`)
---

The end of the function reverses the setup. This is the **epilogue**.

`leave` is shorthand for `mov esp, ebp` followed by `pop ebp`. It discards the local variables and restores `main`'s base pointer:

```
=== after leave ===
esp            0xffffc028
ebp            0xffffc038
eip            0x804918b <add+21>
0xffffc028:	0x0804919b	0x00000005	0x00000007
```

EBP is back to `main`'s value and the return address is on top again. Then `ret` pops it straight into EIP:

```
=== after ret ===
esp            0xffffc02c
eip            0x804919b <main+15>
```

Execution is back in `main` at the instruction after the call, and the program prints `12`. The CPU keeps no separate record of where to return. It uses whatever value is on the stack.


### Why This Matters for Exploitation
---

The key point is that the stack grows **down**, but when you write into a buffer (like copying a string into a `char` array), the writes go **up** toward higher addresses. And what's above the local variables? The saved EBP and the return address.

Here's a function that copies user input into a 16-byte buffer with no length check:

```c
void greet(char *name) {
    char buf[16];
    strcpy(buf, name);
    printf("Hi %s\n", buf);
}
```

The frame looks like this:

```
 higher   [ebp+0x4]   return address
    ^     [ebp]       saved EBP
    |     [ebp-0x4]   buf[12..15]
    |     [ebp-0x8]   buf[8..11]
    |     [ebp-0xc]   buf[4..7]
 lower    [ebp-0x10]  buf[0..3]      <- strcpy starts writing here
```

I ran it with 16 A's, followed by 4 B's and 4 C's. Here's the memory from `buf` up to the return address, before and after the `strcpy`:

```
=== frame before strcpy (ebp-0x10 .. ebp+4) ===
0xffffc00c:	0x00000000	0xffffffff	0xf7d1d574	0xf7f53380
0xffffc01c:	0xffffc028	0x080491c6

=== same memory right after strcpy ===
0xffffc00c:	0x41414141	0x41414141	0x41414141	0x41414141
0xffffc01c:	0x42424242	0x43434343
```

The A's (`0x41`) filled the buffer, the B's (`0x42`) overwrote the saved EBP, and the C's (`0x43`) overwrote the return address. Then the function hits `ret`:

```
Program received signal SIGSEGV, Segmentation fault.
0x43434343 in ?? ()

eip            0x43434343
ebp            0x42424242
```

EIP is `0x43434343`, the ASCII bytes for "CCCC". The program attempted to jump to an address supplied in our input. It crashed because nothing lives at `0x43434343`, but if we put the address of something useful there instead (like code we injected, or an existing function), the CPU would jump to it.

That's the entire idea behind a classic stack buffer overflow. Everything else (finding the exact offset, avoiding bad characters, handling protections) builds on this layout.


### Modern Protections
---

Modern systems include several protections against this, which is why I disabled them with the compiler flags above:

- **Stack canaries** put a random value between the locals and the saved EBP and check it before `ret`. If it changed, the program aborts.
- **NX / DEP** marks the stack as non-executable so you can't just jump to shellcode you put there.
- **ASLR** randomizes where the stack and libraries live so you don't know what address to jump to.

Each of these has known bypasses, and much of exploit development focuses on them. All of them build on the stack layout above, so it is worth understanding it thoroughly first.


### Quick Reference
---

- The stack grows down, but buffers are written upward. That is the root of the problem.
- `call` pushes the return address. `ret` pops it into EIP without validating it.
- Prologue: `push ebp`, `mov ebp,esp`, `sub esp,N`. Epilogue: `leave`, `ret`.
- Arguments are at `[ebp+0x8]` and up. Locals are at `[ebp-0x4]` and down.
- `[ebp]` is the saved EBP, `[ebp+0x4]` is the return address.
- Overflow a local buffer far enough and you control EIP.

If you want to try this yourself, I recommend stepping through it in gdb rather than only reading along. Running `x/8wx $esp` after each `stepi` and watching the values change is the fastest way to build intuition for it.
