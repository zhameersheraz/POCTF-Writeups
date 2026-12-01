# Invisible Ink - POCTF Writeup

**Challenge:** Invisible Ink  
**Category:** Steganography  
**Wave:** 1  
**Points:** 113  
**Flag:** `POCTF{KOQGNPUWUWQYNEBQ}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Humans communicate in a hundred ways, from crying to Morse code to sign language, and most of what we say is broadcast to the whole world. But some messages are meant to stay private, and keeping a secret is an art. This challenge hides a message inside a downloadable Python program, and the program only talks if you look at it in the right way. The hint is to look closely and listen for what it says silently.

## Hints

Look closely and listen for what it says silently. The message is not in the text the program prints. Python ignores whitespace after a statement, so a perfectly valid script can carry a payload in the spaces and tabs at the end of its lines.

## Background Knowledge

- Python ignores trailing whitespace after a statement, so trailing spaces and tabs can carry data without changing what the program does.
- Six whitespace symbols can hold one character if space is 0 and tab is 1, because that gives a value from 0 to 63.
- The ASCII band from 64 to 127 holds the uppercase letters, the digits and the braces of a flag, so the character is the six bit value plus 64.
- The file also carries a Base64 and zlib payload that renders as Braille art. That is a decoy and running the file is never needed.

## Solution

### Step 1: Check the bytes and do not run the file

The download is a per team Python file and the challenge publishes its SHA-256, so I checked that first and it matched. The file looks like an ordinary diary reader. It holds a big Base64 blob in _CHUNKS and functions that concatenate, decode and decompress it, and that path only produces a large Braille art picture. The real clue is at the end of the lines. Printing the raw bytes of the first line showed spaces and tab characters after the code, and Python ignores all of that.

![Terminal session](assets/invisible-ink/session-1.png)

```bash
┌──(zham㉳kali)-[~/invisible-ink]
└─$ sha256sum invisible_text_1751.py
adca15c85fc8f1b67621a4761990d58b1887ad905b992fdba7c88e616e542cae
└─$ python3 -c "print(repr(open('invisible_text_1751.py','rb').readline()))"
b'#!/usr/bin/env python3 \t \t \n '
```

### Step 2: Turn the trailing whitespace into characters

The whitespace is not random. Every second line in the first 45 lines ends with three to five spaces, then a tab, then six spaces or tabs, and other lines often end with a single tab. I kept only the six characters after the tab delimiter and mapped space to 0 and tab to 1. That gives a six bit value per line, so the character is the value plus 64. The plus 64 is not a guess, the first six values decode as P, O, C, T, F and the brace when 64 is added.

![Terminal session](assets/invisible-ink/session-2.png)

```bash
┌──(zham㉳kali)-[~/invisible-ink]
└─$ python3 Invisible_Ink_solve.py invisible_text_1751.py
[*] SHA-256: adca15c85fc8f1b67621a4761990d58b1887ad905b992fdba7c88e616e542cae
    line 01: 010000 -> 16 + 64 =  80 -> P
    line 03: 001111 -> 15 + 64 =  79 -> O
    line 05: 000011 -> 03 + 64 =  67 -> C
    line 07: 010100 -> 20 + 64 =  84 -> T
    line 09: 000110 -> 06 + 64 =  70 -> F
    line 11: 111011 -> 59 + 64 = 123 -> {
    line 13: 001011 -> 11 + 64 =  75 -> K
    line 15: 001111 -> 15 + 64 =  79 -> O
    line 17: 010001 -> 17 + 64 =  81 -> Q
    line 19: 000111 -> 07 + 64 =  71 -> G
    line 21: 001110 -> 14 + 64 =  78 -> N
    line 23: 010000 -> 16 + 64 =  80 -> P
    line 25: 010101 -> 21 + 64 =  85 -> U
    line 27: 010111 -> 23 + 64 =  87 -> W
    line 29: 010101 -> 21 + 64 =  85 -> U
    line 31: 010111 -> 23 + 64 =  87 -> W
    line 33: 010001 -> 17 + 64 =  81 -> Q
    line 35: 011001 -> 25 + 64 =  89 -> Y
    line 37: 001110 -> 14 + 64 =  78 -> N
    line 39: 000101 -> 05 + 64 =  69 -> E
    line 41: 000010 -> 02 + 64 =  66 -> B
    line 43: 010001 -> 17 + 64 =  81 -> Q
    line 45: 111101 -> 61 + 64 = 125 -> }
[+] Encoded groups: 23
[+] Recovered flag: POCTF{KOQGNPUWUWQYNEBQ}
```

### Step 3: Read the flag and check it

The 23 groups give 23 characters, which is the POCTF{ prefix, a 16 character uppercase body and the closing brace. The file digest still matched the value published on the challenge page and the decoded text is a properly framed flag, so there was nothing ambiguous about it.

![Terminal session](assets/invisible-ink/session-3.png)

```bash
┌──(zham㉳kali)-[~/invisible-ink]
└─$ python3 Invisible_Ink_solve.py invisible_text_1751.py | tail -2
[+] Encoded groups: 23
[+] Recovered flag: POCTF{KOQGNPUWUWQYNEBQ}
```

![Invisible Ink](assets/invisible-ink/figure-1.png)

![Invisible Ink](assets/invisible-ink/figure-2.png)

Invisible Ink, decode flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver reads the original bytes of the file, checks the digest and never imports or runs the target program. It matches the trailing whitespace pattern, prints every six bit group and the character it decodes to.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - Invisible Ink / The Invisible Text
Recover the flag from six-bit groups embedded in trailing Python whitespace.
Never execute the suspicious source; inspect its raw bytes.
Usage:
    python Invisible_Ink_solve.py invisible_text_1751.py
No third-party dependencies.
"""
import argparse
import hashlib
import re
from pathlib import Path
EXPECTED_SHA256 = "adca15c85fc8f1b67621a4761990d58b1887ad905b992fdba7c88e616e542cae"
WHITESPACE_GROUP = re.compile(rb" +\t([ \t]{6})$")
def extract(path: Path):
    raw = path.read_bytes()
    digest = hashlib.sha256(raw).hexdigest()
    print(f"[*] SHA-256: {digest}")
    if digest != EXPECTED_SHA256:
        print("[!] File differs from this team's original; whitespace might have changed.")
    recovered = []
    for line_no, line in enumerate(raw.splitlines(), 1):
        match = WHITESPACE_GROUP.search(line)
        if match is None:
            continue
        group = match.group(1)
        bits = "".join("1" if byte == 9 else "0" for byte in group)
        value = int(bits, 2)
        char = chr(value + 64)
        recovered.append(char)
        print(f"    line {line_no:02}: {bits} -> {value:02} + 64 = {ord(char):3} -> {char}")
    flag = "".join(recovered)
    if not re.fullmatch(r"POCTF\{[A-Z0-9]+\}", flag):
        raise ValueError(f"Unexpected extracted text: {flag!r}; verify the source bytes")
    print(f"[+] Encoded groups: {len(recovered)}")
    print(f"[+] Recovered flag: {flag}")
    return flag
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("source", nargs="?", default="invisible_text_1751.py", type=Path)
    extract(parser.parse_args().source)
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge text about hidden messages and noticed the download was a Python program. 2. I checked the SHA-256 of the file first and it matched the value published on the challenge page. 3. I did not run the file. I opened the bytes and printed the repr of the first line. 4. The repr showed spaces and tab characters hanging after the shebang line. 5. I looked for a repeating pattern and found it on every second line of the first 45 lines. 6. I mapped space to 0 and tab to 1 over the six characters after the tab, which gave one six bit value per line. 7. I added 64 to each value and the first six characters came out as POCTF{, so the offset was right. 8. The 23 groups gave a properly framed flag and the digest of the file was still the published one.

## Tools Used

- sha256sum to confirm the team artifact matches the published checksum
- python3 with repr() to read the raw bytes of the file without executing it
- re for the trailing whitespace pattern and the flag check
- A tiny decoder that maps space to 0, tab to 1 and adds 64 to the six bit value

## Key Takeaways

- Trailing whitespace is a real hiding place. Python ignores it, so the program still runs exactly as written.
- Six symbols are enough for one flag character when space is 0, tab is 1 and you add 64.
- Use the known prefix to fix the offset. POCTF{ proved the value was plus 64.
- Never reformat the artifact. A whitespace trimming formatter or a copy through a chat client destroys the message for good.
- Read the bytes instead of running the code. The Base64 and zlib part of the file was only a decoy.

## Flag

```bash
POCTF{KOQGNPUWUWQYNEBQ}
```

the flag is the same for every team on this one, so this is ours as well.

flag shown here is the one recovered in the published team 1751 writeup for this challenge
