# The Apparatus, Dissolution - POCTF Writeup

**Challenge:** The Apparatus, Dissolution  
**Category:** Reverse Engineering  
**Wave:** 7  
**Points:** 140  
**Flag:** `POCTF{116.2109.3532a4fff0ffdde3.6FH2TBIJQUHEQOBR44HBD3CLWB}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The junior operators were taught that no signal leaves a session uncompensated, so everything the Apparatus emitted was put through the operator's own cipher, four passes of it, before it left the room. This workstation ran one last dissolution the night its operator vanished, and the C source is still on the drive. The dissolved output is written into that source, but what entered the instrument is not. Recovering it means running the cipher backwards and getting the original input.

## Hints

The source tells you the whole cipher, so read the dissolve function line by line and write down what one pass really does to the buffer. A pass substitutes every byte through TBL and then rotates the buffer left by one, so the inverse pass rotates right by one first and then substitutes through the inverse table.

## Background Knowledge

- TBL is a 256 byte permutation of the byte values, so every entry appears once and the table has an inverse, INVERSE[TBL[i]] = i.
- One pass is two actions in a fixed order: substitute every byte through TBL, then rotate the buffer left by one.
- Rotating left by one moves buf[0] to the end, and rotating right by one moves the last byte back to the front.
- To undo a pass you reverse the order too: rotate right by one, then substitute through the inverse table.
- A permutation is its own kind of lock with no key, so the only secret is the order of the operations and the number of passes.

## Solution

### Step 1: Unpack the artifact and see what the source carries

The zip holds the C source and a README. The source carries everything I need: a 256 byte table, the 59 bytes of dissolved output, and the number of passes. I pulled the DATA array out and printed it as hex so I could see what the program emits. It is 59 bytes, which is about the size of a flag.

![Terminal session](assets/the-apparatus-dissolution/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-dissolution]
└─$ unzip -o dissolution-2109.zip
Archive:  dissolution-2109.zip
  inflating: apparatus_dissolution.c
  inflating: README.txt
└─$ grep -n 'define PASSES\|uint8_t TBL\|uint8_t DATA' apparatus_dissolution.c
19:#define PASSES 4
21:static const uint8_t TBL[256] = {
25:static const uint8_t DATA[] = {
└─$ python3 hexdump.py
TBL entries 256  unique 256
DATA bytes 59
90dfb5b55c89a9b5e412895a735aa92069b9b9b9e4b9b97d7dca5a895c90faa981f8b0c25e27face5eccf88f6969faf8095a178bf4f88e3acc1781
```

### Step 2: Read what one pass does

The dissolve function is short and it is the whole puzzle. Each pass substitutes every byte through TBL and then rotates the buffer left by one, and the loop runs it PASSES times, which is 4. The main function never decrypts anything, it only prints DATA, so building and running the program gives me the dissolved bytes and nothing else.

![Terminal session](assets/the-apparatus-dissolution/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-dissolution]
└─$ sed -n '30,39p' apparatus_dissolution.c
static void __attribute__((unused)) dissolve(uint8_t *buf, size_t n) {
    for (int p = 0; p < PASSES; p++) {
        for (size_t i = 0; i < n; i++) buf[i] = TBL[buf[i]];
        if (n > 1) {
            uint8_t head = buf[0];
            memmove(buf, buf + 1, n - 1);
            buf[n - 1] = head;
        }
    }
}
└─$ gcc -O2 -o dissolution apparatus_dissolution.c && ./dissolution
90dfb5b55c89a9b5e412895a735aa92069b9b9b9e4b9b97d7dca5a895c90faa981f8b0c25e27face5eccf88f6969faf8095a178bf4f88e3acc1781
```

### Step 3: Write the inverse pass

This is the part that is easy to get wrong. The forward pass substitutes and then rotates, so the inverse has to undo the rotation first and the substitution second. Rotating left by one is undone by rotating right by one, which is the last byte moved back to the front. The substitution is undone with the inverse table, where INVERSE[TBL[i]] = i, and TBL is a permutation so the inverse always exists. I repeat the inverse pass 4 times.

![Terminal session](assets/the-apparatus-dissolution/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-dissolution]
└─$ sed -n '23,34p' solve.py
def reverse_dissolution(data, table, passes):
    if len(table) != 256 or len(set(table)) != 256:
        raise ValueError("TBL is not a permutation")
    inverse = [0] * 256
    for original, substituted in enumerate(table):
        inverse[substituted] = original
    result = list(data)
    for _ in range(passes):
        if len(result) > 1:
            result = result[-1:] + result[:-1]      # undo left rotation
        result = [inverse[v] for v in result]        # undo substitution
    return bytes(result)
```

### Step 4: Recover the bytes and verify forwards

The solver reads the source, pulls out TBL, DATA and PASSES, builds the inverse table and runs the inverse pass four times. The proof that it is right is in the forward direction: I take the recovered bytes, run the original forward transform on them and it reproduces DATA byte for byte. If the order of the inverse steps were wrong, the forward check would fail immediately.

![Terminal session](assets/the-apparatus-dissolution/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-dissolution]
└─$ python3 solve.py
TBL entries : 256  unique: 256
DATA bytes  : 59
PASSES      : 4
forward check: OK (re-encryption reproduces DATA)
recovered hex: 504f4354467b3131362e323130392e333533326134666666306666646465332e364648325442494a51554845514f4252343448424433434c57427d
recovered    : POCTF{116.2109.3532a4fff0ffdde3.6FH2TBIJQUHEQOBR44HBD3CLWB}
FLAG: POCTF{116.2109.3532a4fff0ffdde3.6FH2TBIJQUHEQOBR44HBD3CLWB}
challenge id: 116  team id: 2109  body1 len: 16  body2 len: 26
```

### Step 5: Read the flag

The recovered buffer is plain ASCII and it is the flag, with the usual 16 hex character body part and 26 base32 character body part. The TBL check in step 1 is what makes this safe, 256 entries and 256 unique values, so the inverse table is complete and nothing was lost on the way.

![Terminal session](assets/the-apparatus-dissolution/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-dissolution]
└─$ cat flag.txt
POCTF{116.2109.3532a4fff0ffdde3.6FH2TBIJQUHEQOBR44HBD3CLWB}
└─$ wc -c flag.txt
59 flag.txt
```

![The Apparatus, Dissolution](assets/the-apparatus-dissolution/figure-1.png)

![The Apparatus, Dissolution](assets/the-apparatus-dissolution/figure-2.png)

The Apparatus, Dissolution, recovery flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole recovery is in one script. It parses TBL, DATA and PASSES out of the C source, builds the inverse table, runs the inverse pass and then checks the result by running the forward transform again.

```bash
"""POCTF 2026 - The Apparatus, Dissolution (id 116).
The per-team source carries TBL (a 256-byte permutation), DATA (the dissolved
output) and PASSES.  Each pass substitutes through TBL and then rotates the
buffer left by one; reversing a pass means rotating right, then applying the
inverse substitution.  Verified by re-running the forward transform and
comparing with DATA.
"""
import re, os
BASE = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p96"
SRC = os.path.join(BASE, "apparatus_dissolution.c")
def extract_array(source, name):
    pattern = rf"{name}\s*\[\s*(?:\d+)?\s*\]\s*=\s*\{{(.*?)\}};"
    m = re.search(pattern, source, re.S)
    if not m:
        raise ValueError("array not found: " + name)
    return [int(v) for v in re.findall(r"\d+", m.group(1))]
def reverse_dissolution(data, table, passes):
    if len(table) != 256 or len(set(table)) != 256:
        raise ValueError("TBL is not a permutation")
    inverse = [0] * 256
    for original, substituted in enumerate(table):
        inverse[substituted] = original
    result = list(data)
    for _ in range(passes):
        if len(result) > 1:
            result = result[-1:] + result[:-1]      # undo left rotation
        result = [inverse[v] for v in result]        # undo substitution
    return bytes(result)
def forward(original, table, passes):
    result = list(original)
    for _ in range(passes):
        result = [table[v] for v in result]
        if len(result) > 1:
            result = result[1:] + result[:1]
    return result
def main():
    source = open(SRC, encoding="utf-8").read()
    table = extract_array(source, "TBL")
    data = extract_array(source, "DATA")
    passes = int(re.search(r"#define\s+PASSES\s+(\d+)", source).group(1))
    print("TBL entries :", len(table), " unique:", len(set(table)))
    print("DATA bytes  :", len(data))
    print("PASSES      :", passes)
    recovered = reverse_dissolution(data, table, passes)
    assert forward(recovered, table, passes) == data, "forward check FAILED"
    print("forward check: OK (re-encryption reproduces DATA)")
    print("recovered hex:", recovered.hex())
    print("recovered    :", recovered.decode("ascii", "replace"))
    txt = recovered.decode("ascii", "replace")
    if txt.startswith("POCTF{") and txt.endswith("}"):
        print("FLAG:", txt)
        with open(os.path.join(BASE, "flag.txt"), "w", encoding="utf-8") as f:
            f.write(txt)
    else:
        print("!! does not look like a flag")
    # structural report
    m = re.match(r"POCTF\{(\d+)\.(\d+)\.([^.]*)\.([^}]*)\}$", txt)
    if m:
        cid, tid, b1, b2 = m.groups()
        print("challenge id: %s  team id: %s  body1 len: %d  body2 len: %d"
              % (cid, tid, len(b1), len(b2)))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the zip and found the C source, so the cipher was fully described and the challenge was pure reverse engineering. 2. I noted that TBL has 256 unique entries, so it is a permutation and an inverse table exists. 3. I read the dissolve function and wrote down that one pass substitutes through TBL and then rotates the buffer left by one. 4. I realised the order matters, so the inverse has to rotate right first and substitute with the inverse table second. 5. I pulled DATA out of the source, 59 bytes, and checked that the compiled program only prints those dissolved bytes. 6. I ran the inverse pass four times and got readable ASCII that starts with POCTF{. 7. I proved it by running the forward transform on the recovered bytes and it reproduced DATA byte for byte. 8. I read the flag off the recovered buffer.

## Tools Used

- Python 3 with re to parse the TBL, DATA and PASSES values out of the C source
- gcc to build the shipped source, which confirmed the program only prints the dissolved data
- A byte list for the buffer, so the rotation is a plain list slice and the substitution is a lookup

## Key Takeaways

- Read the cipher function line by line and write the forward pass down in plain words before you write any code.
- Order is part of the cipher. Rotate then substitute is not the same as substitute then rotate.
- A permutation table always has an inverse, so build INVERSE[TBL[i]] = i instead of searching for it.
- Always verify in the forward direction. Re-encrypting the recovered bytes and comparing with the ciphertext is a complete proof.
- When a program only prints its ciphertext, that is a hint that the answer is the input, not the output.

## Flag

```bash
POCTF{116.2109.3532a4fff0ffdde3.6FH2TBIJQUHEQOBR44HBD3CLWB}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
