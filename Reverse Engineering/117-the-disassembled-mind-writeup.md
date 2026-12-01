# The Disassembled Mind - POCTF Writeup

**Challenge:** The Disassembled Mind  
**Category:** Reverse Engineering  
**Wave:** 2  
**Points:** 118  
**Flag:** `POCTF{117.2109.FWBNAJJAGEQNYMI6.2A562YIVT42QJBW7NCWUMKECI3}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A specimen of some dusty occult interpreter was captured mid-thought. The archive holds a compiled Python module with one small function, five inline byte constants and a check that verifies exactly one string against exactly one flag. Two of the constants are decoys that the function never touches. The other three combine byte-wise into the answer, and the module itself will confirm the result.

## Hints

The magic number in the header tells you which interpreter produced the file, and the reader kit says it has to match. Stored is not used. Look for the locals that are actually read.

## Background Knowledge

- A .pyc file is a compiled Python module: a 16 byte header with a magic number, flags, timestamp and source size, then a marshal payload holding the code objects.
- marshal.loads(data[16:]) gives you the top level code object, and dis.get_instructions(code) gives you its bytecode as data you can walk.
- Since Python 3.11 the compiler emits fused superinstructions. LOAD_FAST_LOAD_FAST reads two locals at once and packs their indices as (first << 4) | second, so a plain grep for LOAD_FAST misses half of them.
- XOR is its own inverse, so a XOR b XOR c over three byte strings of the same length reconstructs the secret.

## Solution

### Step 1: Check the magic number

The kit says the module needs Python 3.11 or newer and warns that the magic has to match or it will not wake. I hexdumped the first 16 bytes: f30d0d0a, which is magic 3571, that is Python 3.13. The box already runs 3.13, so the module loads directly with no interpreter juggling and no decompiler needed.

![Terminal session](assets/the-disassembled-mind/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-disassembled-mind]
└─$ xxd -l 16 program.pyc
00000000: f30d 0d0a 0000 0000 0000 0000 4c06 0000  ............L...
00000010: e300 0000                                  ....
└─$ python3 -c "import importlib.util as u; print(u.MAGIC_NUMBER.hex())"
f30d0d0a
```

### Step 2: Load and disassemble the module

I ran the skeleton script from the README over the whole module. It has a top level code object plus two functions, check and main. The interesting one is check, and it is short enough to read in full.

![Terminal session](assets/the-disassembled-mind/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-disassembled-mind]
└─$ python3 dis_it.py
magic: f30d0d0a flags: 0 mtime: 0 srcsize: 1612
loaded: <class 'code'> name: <module> filename: program.pyc
=== code object: <module> (argcount=0) ===
co_names   : ('__doc__', 'sys', 'check', 'main', '__name__', 'exit')
co_consts  :
  [0] 'program.pyc - reader/verifier.'
  [1] 0
  [2] None
  [3] <code check>
  [4] <code main>
  [5] '__main__'
```

### Step 3: Read check back into Python

The bytecode is a loop that XORs three of the five constants byte by byte into a buffer, then compares that buffer against the input. The other two constants are stored into locals that are never read. That is the decoy line from the briefing: they belong to no memory the specimen ever accessed.

![Terminal session](assets/the-disassembled-mind/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-disassembled-mind]
└─$ python3 dis_it.py
=== code object: check (argcount=1) ===
co_varnames: ('user_input', 'enc1', '_a', 'enc2', 'key2', '_b', 'n', 'computed', 'i', 'expected', 'given')
  6           LOAD_CONST               1 (b'\xcf\xd5\x5b\x96I\xf4_')
              STORE_FAST               1 (enc1)
  8           LOAD_CONST               3 (b'A\xc6n2\x0f\xb5\xde~')
              STORE_FAST               3 (enc2)
 14           LOAD_FAST_LOAD_FAST     24 (enc1, i)
              BINARY_SUBSCR
              LOAD_FAST_LOAD_FAST     56 (enc2, i)
              BINARY_SUBSCR
              BINARY_OP               12 (^)
              LOAD_FAST_LOAD_FAST     72 (key2, i)
              BINARY_SUBSCR
              BINARY_OP               12 (^)
```

### Step 4: Let the bytecode pick the live constants

Rather than trust my eye on the opcode names I let the bytecode decide. A local is live if some instruction reads it, and LOAD_FAST_LOAD_FAST reads two at once with the argument packed as (first << 4) | second. Decoding that is the whole trick: argument 56 means enc2 and i, because enc2 is local 3 and i is local 8, so (3 << 4) | 8 is 56. The analysis comes out with three live constants and two dead.

![Terminal session](assets/the-disassembled-mind/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-disassembled-mind]
└─$ python3 solve.py
locals that are read: ['user_input', 'enc1', 'enc2', 'key2', 'n', 'computed', 'i', 'expected', 'given']
LIVE (stored into a local that is later read):
   enc1   len=59 cf78645b9649f45f8ed5b1ad...
   enc2   len=59 41c66e320fb5de7e180d0d52...
   key2   len=59 def1493ddf871b10a1f68ece...
DEAD (stored, never read):
   _a     len=59 ea2d4e31cba12d17ca1da58a...
   _b     len=59 7c02222477a3052456495ba8...
```

### Step 5: Chain-XOR and let the module verify

XORing the three live constants gives a 59 byte string that decodes to ASCII. The module is an oracle, so it can prove the answer on its own: the right string gets Correct. and a control string gets Wrong. That rules out a lucky read of the constants.

![Terminal session](assets/the-disassembled-mind/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-disassembled-mind]
└─$ python3 solve.py
XOR result (hex)  : 504f4354467b3131372e323130392e4657424e414a4a414745514e594d49362e3241353632594956543432514a4257374e4357554d4b454349337d
XOR result (ascii): POCTF{117.2109.FWBNAJJAGEQNYMI6.2A562YIVT42QJBW7NCWUMKECI3}
length: 59
└─$ python program.pyc "POCTF{117.2109.FWBNAJJAGEQNYMI6.2A562YIVT42QJBW7NCWUMKECI3}"
  stdout: Correct.
  rc    : 0
control (wrong guess) stdout: Wrong.
```

![The Disassembled Mind](assets/the-disassembled-mind/figure-1.png)

![The Disassembled Mind](assets/the-disassembled-mind/figure-2.png)

The Disassembled Mind, from pyc to flag

## Alternative Solve Methods

### Method 1: The Script (automated)

The script loads the module, works out which constants are actually read by decoding the fused opcodes, XORs the three live ones and then runs the module to confirm the answer.

```bash
import marshal, os, subprocess, sys, dis
W = r"C:\Users\ASUS\.minimax\sessions\mvs_b4ef95fd2f244fd7b6a272e84160b84d\workspace\poctf\mind"
data = open(os.path.join(W, "program.pyc"), "rb").read()
code = marshal.loads(data[16:])
func = next(k for k in code.co_consts
            if hasattr(k, "co_code") and k.co_name == "check")
consts = list(func.co_consts)
varnames = func.co_varnames
ins = list(dis.get_instructions(func))
def locals_read(i):
    """Local variable indices read by instruction i."""
    op, a = i.opname, i.arg
    if op == "LOAD_FAST":
        return [a]
    if op == "LOAD_FAST_LOAD_FAST":
        return [a >> 4, a & 0xF]
    if op == "LOAD_FAST_LOAD_FAST_STORE_FAST":
        return [a >> 8, (a >> 4) & 0xF, a & 0xF]
    if op == "LOAD_FAST_CHECK":
        return [a]
    return []
read_idx = set()
for i in ins:
    read_idx.update(locals_read(i))
print("locals that are read:", [varnames[x] for x in sorted(read_idx)])
# pair each LOAD_CONST with the STORE_FAST that immediately follows it
stored = {}
for n, i in enumerate(ins):
    if i.opname == "LOAD_CONST" and n + 1 < len(ins) \
            and ins[n + 1].opname == "STORE_FAST":
        stored[varnames[ins[n + 1].arg]] = i.argval
live, dead = [], []
for name, val in stored.items():
    if not isinstance(val, bytes):
        continue
    idx = varnames.index(name)
    (live if idx in read_idx else dead).append((name, val))
print("\nLIVE (stored into a local that is later read):")
for name, v in live:
    print(f"   {name:6s} len={len(v)} {v[:12].hex()}...")
print("DEAD (stored, never read):")
for name, v in dead:
    print(f"   {name:6s} len={len(v)} {v[:12].hex()}...")
assert len(live) == 3, f"expected 3 live constants, got {len(live)}"
assert len(dead) == 2, f"expected 2 dead constants, got {len(dead)}"
n = len(live[0][1])
assert all(len(v) == n for _, v in live), "length mismatch"
out = bytes(live[0][1][i] ^ live[1][1][i] ^ live[2][1][i] for i in range(n))
print("\nXOR result (hex)  :", out.hex())
text = out.decode("ascii", "replace")
print("XOR result (ascii):", text)
print("length:", len(out))
open(os.path.join(W, "candidate.txt"), "w", encoding="utf-8").write(text)
r = subprocess.run([sys.executable, os.path.join(W, "program.pyc"), text],
                   capture_output=True, text=True)
print(f"\n$ python program.pyc \"{text}\"")
print("  stdout:", r.stdout.strip())
print("  stderr:", r.stderr.strip()[:300])
print("  rc    :", r.returncode)
r = subprocess.run([sys.executable, os.path.join(W, "program.pyc"), "POCTF{wrong}"],
                   capture_output=True, text=True)
print("\ncontrol (wrong guess) stdout:", r.stdout.strip())
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page: reverse engineering, wave 2, 118 points, a pyc with five byte constants. 2. I hexdumped the header and found magic f30d0d0a, which is Python 3.13, the same version the box runs. 3. I wrote the disassembly script from the README skeleton and dumped the module, the check function and main. 4. I read check back into Python: five constants, a loop that XORs three of them, and a comparison against the input. 5. The two decoys are _a and _b, stored into locals that are never read, so I wrote an analysis that decodes LOAD_FAST_LOAD_FAST and lists every local that is read. 6. That came out with three live constants and two dead, exactly as the briefing promised. 7. I chain-XORed the live ones and got POCTF{117.2109.FWBNAJJAGEQNYMI6.2A562YIVT42QJBW7NCWUMKECI3}, 59 bytes. 8. I ran the module with that string and it printed Correct., and a dummy string printed Wrong.

## Tools Used

- Python 3.13 for marshal, dis, the bytecode liveness analysis, the XOR and running the module
- xxd for the .pyc header and the magic number
- the README skeleton disassembly script that ships with the kit

## Key Takeaways

- Check the magic before you plan the work. It told me the file was loadable with no interpreter hunting and no decompiler.
- Stored is not used. The decoys are loaded into locals and never touched, and the bytecode for the live locals is what separates them.
- Python 3.11 and later fuse opcodes. If you grep for LOAD_FAST you will miss enc2 and key2 entirely and conclude the function never uses them.
- When the artifact is an oracle, let it grade your answer. Correct. on the candidate and Wrong. on a control is the cheapest verification there is.

## Flag

```bash
POCTF{117.2109.FWBNAJJAGEQNYMI6.2A562YIVT42QJBW7NCWUMKECI3}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
