## Cyclic Patterns and de Bruijn Sequences in Exploit Development
---

While reviewing stack buffer overflows this month, I realized that although I had used `msf-pattern_create -l 200` and `cyclic 200` many times, I had never looked closely at **why** a single crash is enough to find the exact offset to the return address.

The answer comes from a piece of combinatorics that predates modern computing. To understand it properly, I wrote my own pattern generator from scratch.


### Background: The Offset Problem
---

A quick recap for readers new to this topic. In a classic stack overflow, you send too much input into a buffer, and the extra bytes spill over into whatever's stored after it on the stack. Eventually they overwrite the saved **return address**, and when the function returns, the CPU jumps to whatever address you wrote there.

```
 higher   [ return address ]   <- the goal
    ^     [ saved EBP      ]
    |     [ other locals   ]
    |     [ padding        ]
 lower    [ buffer ...     ]   <- your input starts here
```

To exploit it, you need to know **exactly** how many bytes of filler come before the return address. An approximate value isn't enough. If the offset is wrong by even one byte, the overwritten address will be misaligned.

It might seem possible to read it from the source code (`char name[50]`), but the compiler adds padding, reorders variables, and aligns the stack. The offset has to be measured.

**The manual approach:** send 100 `A`s and check for a crash. Then send 50 `A`s and 50 `B`s and see whether EIP is `0x41414141` or `0x42424242`, and keep splitting. It works, but it is slow.

**The better approach:** send one long string where **every 4-byte sequence is unique**. When it crashes, the 4 bytes in EIP identify exactly where in the string they came from. One crash is enough.


### What Makes a Pattern Work
---

Here is the subtle part. A simple pattern like `AAAABBBBCCCCDDDD...` seems like it would work, but the return address won't necessarily line up with the 4-byte groups. If the offset is 66, EIP might end up as `BBBC` or `CCDD`. So it's not enough for the aligned chunks to be unique. **Every window of 4 consecutive bytes, starting at any position, has to be unique.**

There's a name for a string like that. A **de Bruijn sequence** B(k, n) is a sequence over an alphabet of k symbols where every possible string of length n shows up **exactly once** as a substring (if you treat it like it wraps around in a circle). It's named after Nicolaas de Bruijn, who wrote about it in 1946, though similar sequences were described much earlier.

The simplest example is binary (k = 2) with n = 3. There are 2^3 = 8 possible 3-bit strings, and here's a de Bruijn sequence that contains all of them in just 8 characters:

```
00010111
```

Sliding a 3-character window across it (wrapping around at the end):

```
000  001  010  101  011  111  110  100
```

All 8 combinations, each exactly once, no repeats. If you wrote them out one after another, it would take 24 characters. The de Bruijn sequence packs them into 8 by overlapping them as much as possible. You can't loop through every combination any more compactly than that, and the length is always k^n.

For exploit patterns, the usual setup is the 26 lowercase letters (k = 26) with n = 4 (since a 32-bit address is 4 bytes). That gives a sequence 26^4 = **456,976** characters long. We only need the first few hundred, but the property holds for any prefix: **every 4-character window shows up at most once**, so finding a window tells you its exact position.


### Generating the Sequence with Lyndon Words
---

There is a classic algorithm (called FKM after Fredricksen, Kessler, and Maiorana) that builds de Bruijn sequences out of something called **Lyndon words**.

A Lyndon word is a string that comes strictly first alphabetically compared to every rotation of itself. For example, `001` is a Lyndon word because its rotations are `010` and `100`, and `001` comes before both. But `010` isn't, because its rotation `001` comes before it.

The algorithm is: list every Lyndon word whose length divides n, in alphabetical order, and concatenate them. For binary with n = 3, the Lyndon words with length 1 or 3 are:

```
0    001    011    1
```

Concatenating them gives `0 001 011 1` = `00010111`, which is exactly the sequence shown earlier.

Here is my Python implementation. The recursive function walks through all the Lyndon words in order and appends the ones whose length divides n:

```python
import sys
import string


def de_bruijn(alphabet, n):
    """FKM algorithm: concatenate Lyndon words whose length divides n."""
    k = len(alphabet)
    a = [0] * (k * n)
    seq = []

    def db(t, p):
        if t > n:
            if n % p == 0:
                seq.extend(a[1:p + 1])
        else:
            a[t] = a[t - p]
            db(t + 1, p)
            for j in range(a[t - p] + 1, k):
                a[t] = j
                db(t + 1, t)

    db(1, 1)
    return "".join(alphabet[i] for i in seq)


def pattern(length, alphabet=string.ascii_lowercase, n=4):
    return de_bruijn(alphabet, n)[:length]


def offset(value, alphabet=string.ascii_lowercase, n=4):
    if value.startswith("0x"):
        value = bytes.fromhex(value[2:])[::-1].decode()
    return de_bruijn(alphabet, n).find(value)


if __name__ == "__main__":
    if sys.argv[1] == "create":
        print(pattern(int(sys.argv[2])))
    else:
        print(offset(sys.argv[2]))
```

First, some sanity checks:

```
>>> s = de_bruijn('01', 3)
>>> s, len(s)
('00010111', 8)
>>> len(de_bruijn(string.ascii_lowercase, 4))
456976
```

Then a comparison against pwntools:

```
$ python3 debruijn.py create 100
aaaabaaacaaadaaaeaaafaaagaaahaaaiaaajaaakaaalaaamaaanaaaoaaapaaaqaaaraaasaaataaauaaavaaawaaaxaaayaaa

$ python3 -c "from pwn import cyclic; print(cyclic(100).decode())"
aaaabaaacaaadaaaeaaafaaagaaahaaaiaaajaaakaaalaaamaaanaaaoaaapaaaqaaaraaasaaataaauaaavaaawaaaxaaayaaa
```

Identical, character for character. pwntools' `cyclic` uses this exact algorithm. (Metasploit's `pattern_create` uses a different scheme with uppercase, lowercase, and digits, but the idea is the same.)


### Using It on a Real Crash
---

Here is a small vulnerable program. Notice the buffer is 50 bytes, and there is another local variable alongside it:

```c
void copy(char *input) {
    int counter = 0;
    char name[50];
    strcpy(name, input);
    counter++;
    printf("copied %d time(s)\n", counter);
}
```

Compiled as 32-bit with the usual protections turned off:

```
$ gcc -m32 -O0 -fno-pic -no-pie -fno-stack-protector -fcf-protection=none -o vuln vuln.c
```

Running it with a 200 character pattern:

```
$ gdb -q ./vuln
(gdb) run $(python3 debruijn.py create 200)
copied 1634623842 time(s)

Program received signal SIGSEGV, Segmentation fault.
0x61726161 in ?? ()
(gdb) info registers eip ebp
eip            0x61726161          0x61726161
ebp            0x61716161          0x61716161
```

Two things happened. First, `counter` was overwritten as well. It printed `1634623842`, which is `0x616e6162`, part of our pattern plus the `counter++`. Second, EIP is `0x61726161`. Next, we convert that value back into text. x86 is little endian, so the bytes are stored in reverse order:

```
0x61726161  ->  bytes 61 61 72 61  ->  "aara"
```

Looking it up:

```
$ python3 debruijn.py offset 0x61726161
66
$ python3 debruijn.py offset 0x61716161
62

$ python3 -c "from pwn import cyclic_find; print(cyclic_find(0x61726161))"
66
```

The return address starts **66 bytes** into our input, and the saved EBP is right before it at 62. To confirm, send 62 `A`s, then `BBBB` for EBP, then `CCCC` for EIP:

```
(gdb) run $(python3 -c 'print("A"*62 + "BBBB" + "CCCC")')
Program received signal SIGSEGV, Segmentation fault.
0x43434343 in ?? ()
```

EIP is `0x43434343` ("CCCC"), which confirms exact control from a single crash.

The disassembly explains why the offset is 66 rather than something closer to 50:

```
 8049199:   lea    eax,[ebp-0x3e]
 804919c:   push   eax
 804919d:   call   8049050 <strcpy@plt>
```

The buffer starts at `ebp-0x3e`, which is 62 bytes below EBP. Add 4 for the saved EBP itself and you get 66. The compiler put `counter` and some alignment padding in between. This is why the buffer size in the source code shouldn't be relied on.


### Caveats
---

- **64-bit is different.** On x86-64, the CPU won't load a "non-canonical" address like `0x6161616261616161` into RIP. The crash happens on the `ret` instruction **before** the jump, so RIP won't contain your pattern. Instead, look at the top of the stack with `x/gx $rsp`, that's the value it was about to return to. Also use 8-byte windows (`cyclic(200, n=8)` in pwntools) since addresses are 8 bytes.
- **Input filters can break the pattern.** If the program uppercases your input, strips certain characters, or stops at a newline, the pattern is altered and the lookup fails. Pick an alphabet that survives whatever the program does to it.
- **Very long patterns repeat.** Past k^n characters, the windows start repeating. This isn't an issue with 456,976 characters available, but it matters if you use a smaller alphabet.


### Summary
---

- To exploit an overflow you need the exact distance to the return address, and the source code won't tell you.
- A cyclic pattern is a string where every 4-byte window is unique, so the bytes in EIP reveal their own position.
- That's a de Bruijn sequence: every length-n string over k symbols appears exactly once, in k^n characters.
- You can build one by concatenating Lyndon words (the FKM algorithm), which is what pwntools does.
- Remember to reverse the bytes from EIP because x86 is little endian.
- On 64-bit, read the offset from the top of the stack instead of RIP.

Many tools we use daily are built on ideas like this one, and they are often quite approachable once examined closely.
