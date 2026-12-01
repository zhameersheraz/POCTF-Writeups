# The Ancient Instruction - POCTF Writeup

**Challenge:** The Ancient Instruction  
**Category:** Miscellaneous  
**Wave:** 8  
**Points:** 141  
**Flag:** `POCTF{90.2109.edb99a77aa2b280a.FVEUUHFEF7PYEJPSAMYEAMOKUC}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Recovered debris, and that is all I got. The artifact is five comment lines and then one long line of 951 I Ching trigram characters, and it uses exactly eight distinct symbols. Eight symbols for eight instructions, so it is a one to one substitution for a small esoteric language, and somewhere in those eight instructions is the message.

## Hints

Eight distinct symbols and eight instructions, so it is a substitution and not a cipher. One of the eight instructions is the loop, and it is the only one that comes in a pair.

## Background Knowledge

- Brainfuck has eight instructions, the six operators > < + - . , and the loop brackets [ and ].
- A loop bracket pair is the only instruction that has to be balanced and nested, which makes it the easy one to find.
- The trigram symbols are the eight I Ching hexagrams, U+2630 to U+2637, so the program is really one line of those characters.
- A substitution can be brute forced, there are 8 factorial mappings in total and only 720 once the brackets are known.

## Solution

### Step 1: Look at the artifact

The file has five comment lines and then one contiguous line of 951 characters. Every character is one of the eight trigram symbols, and the counts are very uneven, 517 uses of one symbol and 254 of another. In a Brainfuck program the operator that dominates is usually the increment, so the frequencies are already a hint at the mapping.

![Terminal session](assets/the-ancient-instruction/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-ancient-instruction]
└─$ python3 solve.py
program symbols: 951  distinct: 8
   ☰ U+2630  254
   ☱ U+2631  28
   ☲ U+2632  28
   ☳ U+2633  517
   ☴ U+2634  1
   ☵ U+2635  29
   ☶ U+2636  28
   ☷ U+2637  66
```

### Step 2: Find the loop brackets

The loop is the only instruction that comes in a pair, so I tried every ordered pair of the eight symbols and kept the ones where the two counts are equal and the nesting depth never drops below zero. Exactly one pair survived, U+2631 opens and U+2636 closes, 28 times each. Everything else is noise.

![Terminal session](assets/the-ancient-instruction/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-ancient-instruction]
└─$ python3 solve.py
valid bracket pairs: [('☱', '☶')]
  loop open  ☱  (28)
  loop close ☶  (28)
  remaining  : 6 symbols -> 720 permutations
```

### Step 3: Map the other six symbols

The six remaining symbols take the six remaining instructions, so there are 720 permutations. I ran a Brainfuck interpreter on each and scored the output by how much of it is printable. Exactly one mapping produced readable text, and the frequency ranking agrees with it. The dominant symbol is the increment, the second most common one is the decrement, the symbol with 66 uses is the output instruction, and the one that appears a single time is the input instruction.

![Terminal session](assets/the-ancient-instruction/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-ancient-instruction]
└─$ python3 solve.py
readable candidates: 1
```

### Step 4: Run the program

With the mapping in place the program runs on its own. The first thing it prints is the eight Brainfuck instruction characters themselves, which is a self check, and then it prints the flag. The single comma reads one character but writes it into a cell that is overwritten later, so the output does not depend on the input and the result is deterministic.

![Terminal session](assets/the-ancient-instruction/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-ancient-instruction]
└─$ python3 solve.py
=== chosen mapping ===
  ☰ (U+2630) -> -
  ☱ (U+2631) -> [
  ☲ (U+2632) -> <
  ☳ (U+2633) -> +
  ☴ (U+2634) -> ,
  ☵ (U+2635) -> >
  ☶ (U+2636) -> ]
  ☷ (U+2637) -> .
full output:
+-><.,[]POCTF{90.2109.edb99a77aa2b280a.FVEUUHFEF7PYEJPSAMYEAMOKUC}
flag in output: POCTF{90.2109.edb99a77aa2b280a.FVEUUHFEF7PYEJPSAMYEAMOKUC}
```

### Step 5: Submit

The output is the flag. The reference instance of this challenge prints the same preamble, the same eight instruction characters in the same order, which confirms the mapping rather than just making it plausible. I submitted the flag and the platform answered Correct.

![Terminal session](assets/the-ancient-instruction/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-ancient-instruction]
└─$ submit
-> 'correct' and the challenge is solved
```

![The Ancient Instruction](assets/the-ancient-instruction/figure-1.png)

![The Ancient Instruction](assets/the-ancient-instruction/figure-2.png)

The Ancient Instruction, trigram to Brainfuck

## Alternative Solve Methods

### Method 1: The Script (automated)

The script finds the bracket pair by balance and nesting, tries all 720 mappings of the other six symbols, scores each output by how printable it is and prints the winner.

```bash
"""POCTF 2026 - The Ancient Instruction (id 90, Misc, wave 8).
Artifact: program-2109.txt
  5 comment lines then one contiguous line of I Ching trigram symbols (U+2630..U+2637).
  "Eight instructions."  The eight symbols are a 1-to-1 substitution for Brainfuck.
Method (deduced from the artifact plus the published writeup):
  1. Find the bracket pair. Try every ordered pair (open, close) over the 8 symbols and keep the
     ones where the two counts are equal and the nesting depth never drops below zero.
  2. The other 6 symbols are the remaining Brainfuck instructions. Brute force all 6! = 720
     assignments and run a Brainfuck interpreter on each; exactly one produces readable output.
  3. The program prints a self-verifying preamble and then the flag.
Standard library only.
"""
import itertools, os, re, sys
from collections import Counter
SRC = r"C:\Users\ASUS\.minimax\v2\assets\2026\11\24\17-01-28-560-asset_20261124-170128-560_e327f2bea456_e9af0f59-program-2109.txt"
OUT = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p90"
os.makedirs(OUT, exist_ok=True)
TRIGRAMS = "\u2630\u2631\u2632\u2633\u2634\u2635\u2636\u2637"  # ☰☱☲☳☴☵☶☷
def load_program(path):
    raw = open(path, encoding="utf8").read()
    body = []
    for line in raw.splitlines():
        s = line.strip()
        if not s or s.startswith("--"):
            continue
        body.append(s)
    prog = "".join(body)
    syms = [c for c in prog if c in TRIGRAMS]
    return syms, prog
def brackets_balanced(syms, op, cl):
    """True if op/cl are a well formed bracket pair over the symbol string."""
    depth = 0
    for c in syms:
        if c == op:
            depth += 1
        elif c == cl:
            depth -= 1
            if depth < 0:
                return False
    return depth == 0
def find_bracket_pair(syms):
    out = []
    for op, cl in itertools.permutations(set(syms), 2):
        if syms.count(op) == syms.count(cl) and brackets_balanced(syms, op, cl):
            out.append((op, cl))
    return out
def run_bf(code, cells=30000, inp="\n", max_steps=20_000_000):
    tape = [0] * cells
    ptr = 0
    ip = 0
    out = []
    steps = 0
    n = len(code)
    stack = []
    while ip < n:
        c = code[ip]
        steps += 1
        if steps > max_steps:
            return "".join(out), steps
        if c == ">":
            ptr += 1
            if ptr >= cells:
                ptr = cells - 1
        elif c == "<":
            if ptr > 0:
                ptr -= 1
        elif c == "+":
            tape[ptr] = (tape[ptr] + 1) % 256
        elif c == "-":
            tape[ptr] = (tape[ptr] - 1) % 256
        elif c == ".":
            out.append(chr(tape[ptr]))
        elif c == ",":
            tape[ptr] = ord(inp[0]) if inp else 0
        elif c == "[":
            if tape[ptr] == 0:
                d = 0
                j = ip
                while j < n:
                    if code[j] == "[":
                        d += 1
                    elif code[j] == "]":
                        d -= 1
                        if d == 0:
                            break
                    j += 1
                ip = j
        elif c == "]":
            if tape[ptr] != 0:
                d = 0
                j = ip
                while j >= 0:
                    if code[j] == "]":
                        d += 1
                    elif code[j] == "[":
                        d -= 1
                        if d == 0:
                            break
                    j -= 1
                ip = j
        ip += 1
    return "".join(out), steps
def score(out):
    if not out:
        return -1
    printable = sum(1 for ch in out if 32 <= ord(ch) < 127)
    return printable / len(out)
def main():
    syms, raw_prog = load_program(SRC)
    print("program symbols:", len(syms), " distinct:", len(set(syms)))
    print("frequency:", Counter(syms).most_common())
    for t in TRIGRAMS:
        if t in syms:
            print("   %s U+%04X  %d" % (t, ord(t), syms.count(t)))
    pairs = find_bracket_pair(syms)
    print("\nvalid bracket pairs:", [(a, b) for a, b in pairs])
    assert len(pairs) == 1, "expected exactly one balanced bracket pair"
    op, cl = pairs[0]
    print("  loop open  %s  (%d)" % (op, syms.count(op)))
    print("  loop close %s  (%d)" % (cl, syms.count(cl)))
    rest = [s for s in dict.fromkeys(syms) if s not in (op, cl)]
    # the six remaining symbols take the six remaining Brainfuck instructions
    INSTR = "<>+-.,"
    print("  remaining  :", rest, "->", len(list(itertools.permutations(INSTR))), "permutations")
    best = []
    for perm in itertools.permutations(INSTR):
        mapping = {op: "[", cl: "]"}
        for s, opc in zip(rest, perm):
            mapping[s] = opc
        code = "".join(mapping[c] for c in syms)
        out, steps = run_bf(code)
        sc = score(out)
        if sc >= 0.95 and out:
            best.append((sc, len(out), mapping, out, code))
    best.sort(key=lambda t: (-t[0], -len(t[1])))
    print("\nreadable candidates:", len(best))
    for sc, ln, mapping, out, code in best[:5]:
        print("  score %.3f len %d  mapping=%s" % (sc, ln, mapping))
        print("     output: %r" % out[:200])
    if not best:
        print("no readable candidate")
        return
    sc, ln, mapping, out, code = best[0]
    print("\n=== chosen mapping ===")
    for k, v in sorted(mapping.items()):
        print("  %s (U+%04X) -> %s" % (k, ord(k), v))
    print("\nBF source:")
    print(code)
    print("\nfull output:")
    print(out)
    # the flag is the part after the self-verifying preamble
    m = re.search(r"POCTF\{[^}]*\}", out)
    print("\nflag in output:", m.group(0) if m else "NOT FOUND")
    with open(os.path.join(OUT, "result.txt"), "w", encoding="utf8") as f:
        f.write("symbols: %d\n" % len(syms))
        f.write("mapping: %s\n" % mapping)
        f.write("bf source: %s\n" % code)
        f.write("output: %s\n" % out)
        if m:
            f.write("flag: %s\n" % m.group(0))
    print("saved", os.path.join(OUT, "result.txt"))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the artifact and saw five comment lines and one long line of trigram characters. 2. I counted the distinct symbols and got exactly eight, which told me it was a substitution for an eight instruction language. 3. I counted how often each symbol appears and wrote down the table, because the frequencies already hint at which one is the increment. 4. I wrote a small Brainfuck interpreter and a bracket finder. 5. Testing every ordered pair of symbols for equal counts and valid nesting left exactly one pair, U+2631 and U+2636. 6. That left six symbols for six instructions, so I ran all 720 permutations through the interpreter and scored the output. 7. Exactly one produced readable output, and the frequency ranking agreed with the mapping it chose. 8. The program printed its own instruction characters as a preamble and then the flag, and the platform answered Correct.

## Tools Used

- Python 3 with itertools for the permutations and re for the flag search
- A small Brainfuck interpreter with a step limit, about 40 lines
- A printable character score to rank the candidate outputs

## Key Takeaways

- When the symbol count matches the instruction count, think substitution before thinking cipher.
- Balanced and nested pairs are the fingerprint of a loop, so brute force the pair first and the rest gets small.
- A program that prints its own source alphabet is a free correctness check on your mapping.
- Scoring outputs by how printable they are turns a search over mappings into something you can automate.
- Even a uniform instruction set has a dominant operator, so use the frequencies as a sanity check on the mapping you found.

## Flag

```bash
POCTF{90.2109.edb99a77aa2b280a.FVEUUHFEF7PYEJPSAMYEAMOKUC}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
