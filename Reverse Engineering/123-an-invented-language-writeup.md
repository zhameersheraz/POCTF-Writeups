# An Invented Language - POCTF Writeup

**Challenge:** An Invented Language  
**Category:** Reverse Engineering  
**Wave:** 4  
**Points:** 132  
**Flag:** `POCTF{123.2109.430d283cb03eba90.SKR2XEU5Z63RLGTH4DZWOD3HE2}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Your team has recovered a small program written for an unfamiliar stack based virtual machine. The archive holds the bytecode, a reference interpreter in C and a README with build and execution instructions. The program runs to the end and prints nothing at all, so the hidden output is not on stdout. It is written into the memory of the machine and left there when the program halts.

## Hints

Read the interpreter before the bytecode. The C source is the whole instruction set, and it also shows you where the output actually goes. The program never calls putchar. That is not a bug, the answer is sitting in the VM memory when the program stops.

## Background Knowledge

- A stack machine keeps one 32 bit stack of 1024 slots, a stack pointer and a 256 byte memory array that starts as all zeros.
- The binary operators pop the top of the stack into b and the next value into a, then push a OP b, so for SUB, XOR and AND the deeper operand is the left hand side.
- STORE is the odd one out. It pops the index first and the value second, so the index is pushed last, on top of the value.
- PRINT is the only opcode that reaches the screen, it calls putchar. A program that never uses PRINT leaves its result in the memory array instead.
- The whole instruction set is 13 opcodes, from 0x01 PUSH up to 0x0D HALT.

## Solution

### Step 1: Unpack the kit and hash it

The page advertises program.iv and ivmi.c, but our per team archive ships the same three things under different names, prog.bin, vm.c and README.txt. The bytecode is per team, so it is the only file that decides the flag. I hashed all three so I could prove later that I was still looking at the originals.

![Terminal session](assets/an-invented-language/session-1.png)

```bash
┌──(zham㉳kali)-[~/an-invented-language]
└─$ sha256sum prog.bin vm.c README.txt
71c809ec458f6aaf3d878cd6747228db6004ce194d69f8dc0e09db9419ab5f31  prog.bin
1f58514ba32db8da1f823b6820efc35aea10aa62f238ef3e66294c9c9cabc934  vm.c
b07aefc58ff758652c1c2d6d6ab98043435c2ce67f5a4e7059a5a72c4193f561  README.txt
```

### Step 2: Build the reference interpreter and get nothing

The C source is a complete reference implementation, so I compiled it and ran the bytecode through it. There is no output at all and the exit code is 0. That is the README talking, running it as is may be unenlightening. So the flag is not printed, it is left in memory, and now I know what to look for.

![Terminal session](assets/an-invented-language/session-2.png)

```bash
┌──(zham㉳kali)-[~/an-invented-language]
└─$ gcc -O2 -o ivmi vm.c && ./ivmi prog.bin; echo "[exit=$?]"
[exit=0]
```

### Step 3: Read the ISA out of vm.c

The whole instruction set is in the 56 line vm.c. The switch statement gives me all 13 opcodes, and the state that matters is the 256 byte memory array m, not the stack. Two operand conventions are worth remembering. The binary operators pop the top into b and the next value into a, and STORE pops the index first, so the index has to be pushed last. Getting that order wrong scrambles the output instead of crashing, so it is worth reading twice.

![Terminal session](assets/an-invented-language/session-3.png)

```bash
┌──(zham㉳kali)-[~/an-invented-language]
└─$ cat vm.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>
#define S 1024
static int32_t s[S];
static int sp = 0;
static uint8_t m[256];
static void ps(int32_t v) { if (sp >= S) exit(2); s[sp++] = v; }
static int32_t pp(void)    { if (sp <= 0) exit(2); return s[--sp]; }
int main(int argc, char **argv) {
    ...
        switch (o) {
            case 0x01: { ... k += 4; ps(v); break; }              /* PUSH imm32 */
            case 0x02: pp(); break;                                /* POP      */
            case 0x03: { int32_t t = pp(); ps(t); ps(t); break; }  /* DUP      */
            case 0x04: { int32_t a = pp(); int32_t b = pp(); ps(a); ps(b); break; }
            case 0x05: { int32_t b = pp(); int32_t a = pp(); ps(a + b); break; }
            case 0x06: { int32_t b = pp(); int32_t a = pp(); ps(a - b); break; }
            case 0x07: { int32_t b = pp(); int32_t a = pp(); ps(a ^ b); break; }
            case 0x08: { int32_t b = pp(); int32_t a = pp(); ps(a & b); break; }
            case 0x09: { int32_t r = pp() & 7; int32_t a = pp();
                         uint8_t v = (uint8_t)(a & 0xff);
                         v = (uint8_t)((v << r) | (v >> (8 - r)));
                         ps((int32_t)v); break; }
            case 0x0A: { int32_t a = pp() & 0xff; ps((int32_t)m[a]); break; }
            case 0x0B: { int32_t a = pp() & 0xff; int32_t v = pp();
                         m[a] = (uint8_t)(v & 0xff); break; }
            case 0x0C: { int32_t v = pp(); putchar((int)(v & 0xff)); break; }
            case 0x0D: goto d;
            default: free(c); return 4;
        }
```

### Step 4: Disassemble it and count the opcodes

Disassembling prog.bin gives 296 instructions and the histogram tells the whole story: 177 PUSH, 59 XOR, 59 STORE and one HALT. There is no PRINT, no LOAD, no branches and no loops. The program is 59 identical blocks of PUSH, PUSH, XOR, PUSH, STORE. That is 17 bytes per flag byte, and 59 times 17 plus one byte for HALT is exactly the 1004 byte file size, so the pattern covers the file completely.

![Terminal session](assets/an-invented-language/session-4.png)

```bash
┌──(zham㉳kali)-[~/an-invented-language]
└─$ python3 ivm.py --dis
prog.bin: 1004 bytes, 296 instructions
opcode histogram: HALT=1, PUSH=177, STORE=59, XOR=59
--- disassembly ---
0000  01  PUSH 11
0005  01  PUSH 91
000a  07  XOR
000b  01  PUSH 0
0010  0b  STORE
0011  01  PUSH 207
0016  01  PUSH 128
001b  07  XOR
001c  01  PUSH 1
0021  0b  STORE
```

### Step 5: Read the buffer at exit

The first block computes 11 XOR 91, which is 0x50, the letter P, and stores it at m[0]. The second one computes 207 XOR 128, which is 0x4f, the letter O, and stores it at m[1]. Every flag byte is the XOR of two constants stored at consecutive indices, and that is the whole invented language of this program, it is a table of obfuscated constants. So I wrote a disassembler and emulator that follow vm.c opcode for opcode, then read the memory array at exit.

![Terminal session](assets/an-invented-language/session-5.png)

```bash
┌──(zham㉳kali)-[~/an-invented-language]
└─$ python3 ivm.py
prog.bin: 1004 bytes, 296 instructions
opcode histogram: HALT=1, PUSH=177, STORE=59, XOR=59
--- result ---
printed output: b'' (the program never calls putchar)
final stack depth: 0
m[0..58] : POCTF{123.2109.430d283cb03eba90.SKR2XEU5Z63RLGTH4DZWOD3HE2}
m[0..64] hex: 50 4f 43 54 46 7b 31 32 33 2e 32 31 30 39 2e 34 33 30 64 32 38 33 63 62 30 33 65 62 61 39 30 2e 53 4b 52 32 58 45 55 35 5a 36 33 52 4c 47 54 48 34 44 5a 57 4f 44 33 48 45 32 7d 00
FLAG: POCTF{123.2109.430d283cb03eba90.SKR2XEU5Z63RLGTH4DZWOD3HE2}
```

### Step 6: Confirm it with the shipped C interpreter

My emulator is a reimplementation, so I also checked the answer with the shipped C code, changed only so it prints the buffer at exit. It printed the same bytes, byte for byte identical to the Python run. Two independent implementations that agree turn a guess into a fact. The flag came out offline and I have not submitted it yet.

![Terminal session](assets/an-invented-language/session-6.png)

```bash
┌──(zham㉳kali)-[~/an-invented-language]
└─$ gcc -O2 -o ivmi_dump vm_dump.c && ./ivmi_dump prog.bin
stack depth at exit: 0
m[0..64] hex: 50 4f 43 54 46 7b 31 32 33 2e 32 31 30 39 2e 34 33 30 64 32 38 33 63 62 30 33 65 62 61 39 30 2e 53 4b 52 32 58 45 55 35 5a 36 33 52 4c 47 54 48 34 44 5a 57 4f 44 33 48 45 32 7d 00
m[0..64] text: POCTF{123.2109.430d283cb03eba90.SKR2XEU5Z63RLGTH4DZWOD3HE2}.....
```

![An Invented Language](assets/an-invented-language/figure-1.png)

![An Invented Language](assets/an-invented-language/figure-2.png)

An Invented Language, VM memory recovery flow

## Alternative Solve Methods

### Method 1: The Script (automated)

One script does the whole thing. It disassembles the bytecode, runs it opcode by opcode with the same stack and memory rules as the C reference, and then reads the memory array at exit, because the program never prints anything.

```bash
"""Disassemble and emulate the IVM bytecode in prog.bin.
Opcodes (from vm.c):
  01 <i32le>  PUSH imm
  02          POP
  03          DUP
  04          SWAP
  05          ADD      (deeper - top for SUB/XOR/AND: a is deeper, b is top)
  06          SUB
  07          XOR
  08          AND
  09          ROL      rotate low byte left by (top & 7)
  0A          LOAD     m[top & 0xff]
  0B          STORE    m[top index & 0xff] = (next & 0xff)
  0C          PRINT    putchar(top & 0xff)
  0D          HALT
"""
import struct
import sys
from pathlib import Path
HERE = Path(__file__).resolve().parent
BLOB = HERE / "prog.bin"
OPS = {
    0x01: ("PUSH", 4),
    0x02: ("POP", 0),
    0x03: ("DUP", 0),
    0x04: ("SWAP", 0),
    0x05: ("ADD", 0),
    0x06: ("SUB", 0),
    0x07: ("XOR", 0),
    0x08: ("AND", 0),
    0x09: ("ROL", 0),
    0x0A: ("LOAD", 0),
    0x0B: ("STORE", 0),
    0x0C: ("PRINT", 0),
    0x0D: ("HALT", 0),
}
def disassemble(code):
    out = []
    k = 0
    while k < len(code):
        off = k
        o = code[k]
        k += 1
        name, size = OPS.get(o, ("???", 0))
        arg = None
        if size:
            arg = int.from_bytes(code[k:k + size], "little", signed=True)
            k += size
        out.append((off, o, name, arg))
    return out
def run(code, trace=False, limit=2_000_000):
    s = []
    m = bytearray(256)
    out = bytearray()
    k = 0
    n = len(code)
    steps = 0
    while k < n:
        steps += 1
        if steps > limit:
            raise RuntimeError("step limit")
        o = code[k]
        k += 1
        if o == 0x01:
            v = int.from_bytes(code[k:k + 4], "little", signed=True)
            k += 4
            s.append(v)
        elif o == 0x02:
            s.pop()
        elif o == 0x03:
            s.append(s[-1])
        elif o == 0x04:
            a = s.pop()
            b = s.pop()
            s.append(a)
            s.append(b)
        elif o == 0x05:
            b = s.pop()
            a = s.pop()
            s.append((a + b) & 0xffffffff)
        elif o == 0x06:
            b = s.pop()
            a = s.pop()
            s.append((a - b) & 0xffffffff)
        elif o == 0x07:
            b = s.pop()
            a = s.pop()
            s.append(a ^ b)
        elif o == 0x08:
            b = s.pop()
            a = s.pop()
            s.append(a & b)
        elif o == 0x09:
            r = s.pop() & 7
            a = s.pop()
            v = a & 0xff
            if r:
                v = ((v << r) | (v >> (8 - r))) & 0xff
            s.append(v)
        elif o == 0x0A:
            s.append(m[s.pop() & 0xff])
        elif o == 0x0B:
            a = s.pop() & 0xff
            v = s.pop() & 0xff
            m[a] = v
        elif o == 0x0C:
            out.append(s.pop() & 0xff)
        elif o == 0x0D:
            break
        else:
            raise RuntimeError(f"bad opcode {o:#04x} at {k-1}")
    return s, m, bytes(out)
if __name__ == "__main__":
    code = BLOB.read_bytes()
    listing = disassemble(code)
    hist = {}
    for _, _, name, _ in listing:
        hist[name] = hist.get(name, 0) + 1
    print(f"prog.bin: {len(code)} bytes, {len(listing)} instructions")
    print("opcode histogram:", ", ".join(f"{k}={v}" for k, v in sorted(hist.items())))
    print()
    if "--dis" in sys.argv:
        print("--- disassembly ---")
        for off, o, name, arg in listing:
            if arg is None:
                print(f"{off:04x}  {o:02x}  {name}")
            else:
                print(f"{off:04x}  {o:02x}  {name} {arg} (0x{arg & 0xffffffff:08x})")
    stack, mem, out = run(code)
    text = bytes(mem).split(b"\x00")[0]
    print("\n--- result ---")
    print("printed output:", repr(out), "(the program never calls putchar)")
    print("final stack depth:", len(stack))
    print(f"m[0..{len(text)-1}] :", text.decode('ascii', 'replace'))
    print("m[0..64] hex:", bytes(mem[:64]).hex(' '))
    print("\nFLAG:", text.decode('ascii', 'replace'))
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page. Reverse engineering, wave 4, 132 points, a bytecode file, a reference interpreter and a README that warns that running it is unenlightening. 2. I unpacked the archive, hashed the three files and read vm.c end to end, and that gave me the ISA, the stack and the 256 byte memory array. 3. I compiled the interpreter and ran the bytecode on it, and the program exited with no output at all. 4. I noticed the opcode set has STORE into the memory array and a separate PRINT, so a program with no PRINT leaves its result in memory. 5. I wrote a Python disassembler and emulator that mirror vm.c exactly, including the quirk that STORE pops the index before the value. 6. I ran it and got 296 instructions, no PRINT, and the flag sitting in m[0] to m[58]. 7. I checked the first two bytes by hand, 11 XOR 91 is 0x50, the letter P, and 207 XOR 128 is 0x4f, the letter O. 8. I patched the shipped vm.c to dump the memory at exit, rebuilt it and got the same bytes, so the two implementations agree.

## Tools Used

- gcc -O2 to build the shipped interpreter and the instrumented copy of it
- Python 3 for the disassembler and the emulator
- sha256sum to check the integrity of the three kit files
- xxd to look at the first bytes of prog.bin

## Key Takeaways

- A silent program can still be a talkative one. Look at the state the program leaves behind, not only at what it prints.
- Read the interpreter before the bytecode. 56 lines of C gave the whole ISA and told me in one glance that the interesting state is m[256], not the stack.
- The operand order matters more than it looks. STORE pops the index before the value, and getting it wrong scrambles the output instead of crashing.
- A uniform 17 byte block pattern means the program needs no general analysis. The opcode histogram told me it was a table and the answer fell out of one XOR per block.
- Verify with the reference implementation. Two independent implementations that agree byte for byte turn a guess into a fact.

## Flag

```bash
POCTF{123.2109.430d283cb03eba90.SKR2XEU5Z63RLGTH4DZWOD3HE2}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
