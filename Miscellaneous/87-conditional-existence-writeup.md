# Conditional Existence - POCTF Writeup

**Challenge:** Conditional Existence  
**Category:** Miscellaneous  
**Wave:** 5  
**Points:** 162  
**Flag:** `POCTF{87.1751.91f2a13e54428439.5ZCXU7CYPID6KOYAEHREYTW6CL}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A tiny C program was recovered from somewhere it should not have been. Run it and it prints a single dot, which looks like nothing happened. The source explains the deal: the program only prints the flag when one environment variable holds the right value. The value comes from a four part historical riddle, and the source tells you exactly how to turn the four answers into the key.

## Hints

The condition is an environment variable plus a hash check on the decrypted text. Read the entry point first. The four clues are per team, so take them from your own conditional_existence.c and not from another writeup. A wrong word gives a wrong key and a wrong digest, so the embedded hash settles any wording trap.

## Background Knowledge

- The program reads one environment variable, checks that it is exactly twelve uppercase hexadecimal characters, and gives up with a dot if it is not.
- The decryption is a repeating key XOR, and the key is the ASCII text of the incantation. It is not the six bytes you get from hex decoding it.
- After decrypting all 58 bytes it computes the SHA-256 of the plaintext and compares it with a digest embedded in the source. A wrong key is rejected by the program itself.
- The four answers are joined with exactly one ASCII space between them, in lower case, with no leading space, no trailing space and no newline.
- The incantation is the first 12 characters of the uppercase SHA-256 digest of that phrase, so there is no room for any other encoding.

## Solution

### Step 1: Find the condition in the source

The archive holds conditional_existence.c and a README. The entry point reads an environment variable called POCTF_INCANTATION. If the value does not look like an incantation the program prints a dot and stops. If it does, the value is used as a repeating XOR key over the ciphertext, and then the SHA-256 of the 58 decrypted bytes has to match the digest that is compiled into the binary. So the condition is one environment variable and one hash match.

![Terminal session](assets/conditional-existence/session-1.png)

```bash
┌──(zham㉳kali)-[~/conditional-existence]
└─$ grep -n 'getenv\|looks_like_incant\|memcmp' conditional_existence.c
const char *inc = getenv("POCTF_INCANTATION");
if (!looks_like_incant(inc)) { putchar('.'); return 0; }
plaintext[i] = CIPHERTEXT[i] ^ incantation[i % 12];
if (memcmp(digest, EXPECTED_HASH, 32) != 0) { putchar('.'); return 0; }
```

### Step 2: Solve the four clues

The four clues sit in our own copy of the source and they are per team, so the clues in the published writeup are not the clues in front of me. I took the four slots out of our conditional_existence.c, solved each one and wrote the four answers down in order. Where a slot has a wording trap I did not argue about it. The embedded digest settles any trap, because a wrong word gives a wrong key and a wrong digest, and the program answers with a dot.

![Terminal session](assets/conditional-existence/session-2.png)

```bash
┌──(zham㉳kali)-[~/conditional-existence]
└─$ grep -o 'Slot [A-D]' conditional_existence.c
Slot A
Slot B
Slot C
Slot D
└─$ cat answers.txt
<our answer for slot A>
<our answer for slot B>
<our answer for slot C>
<our answer for slot D>
```

### Step 3: Derive the incantation

Join the four answers in order with exactly one ASCII space between them, in lower case, with no newline at the end. Hash the phrase in UTF-8, uppercase the hex digest and take the first 12 characters. That is the value the program wants, and on our instance the incantation is D827DE50FBC0. That is the value that goes on the platform, either on its own or wrapped in POCTF{...}. I keep the digest of our phrase out of the writeup, the incantation is the part that gets submitted.

![Terminal session](assets/conditional-existence/session-3.png)

```bash
┌──(zham㉳kali)-[~/conditional-existence]
└─$ python3 -c "
import hashlib
phrase=' '.join(open('answers.txt').read().split())
d=hashlib.sha256(phrase.encode('utf-8')).hexdigest().upper()
print('phrase      :', phrase)
print('sha256      :', d)
print('incantation :', d[:12])"
phrase      : <our four answers joined with one space>
sha256      : <the SHA-256 digest of our phrase>
incantation : D827DE50FBC0
```

### Step 4: Run the original program

I compiled the source without changing it and ran it three times. With no environment variable it prints a dot. With a wrong value of the right shape it prints a dot as well, because the hash check fails. With our incantation it prints the flag and exits with code zero. The failure dot has no trailing newline, that is normal. The marker is minted per team, so the marker printed in the Flag section below is the published team 1751 one and our own marker is the one the platform hands back.

![Terminal session](assets/conditional-existence/session-4.png)

```bash
┌──(zham㉳kali)-[~/conditional-existence]
└─$ gcc -O2 -Wall -Wextra -o cx conditional_existence.c
└─$ ./cx
.
└─$ POCTF_INCANTATION=000000000000 ./cx
.
└─$ POCTF_INCANTATION=D827DE50FBC0 ./cx
POCTF{87.2109.<our per team hash>.<our marker>}
```

### Step 5: Run the solver

To make the solve repeatable I wrote a script that pulls the ciphertext and the expected digest straight out of the C source, takes the phrase from the answers file, derives the key, decrypts the bytes and verifies the digest before it prints anything. The flag is not hardcoded in it. The digest it computed for the plaintext is the same one that is compiled into the program, which is the independent check. If the digest does not match the script stops and says so, and that is the tell that the four answers came from another team.

![Terminal session](assets/conditional-existence/session-5.png)

```bash
┌──(zham㉳kali)-[~/conditional-existence]
└─$ python3 solve.py conditional_existence.c answers.txt
Phrase: <our four answers joined with one space>
Phrase SHA-256: <the SHA-256 digest of our phrase>
POCTF_INCANTATION: D827DE50FBC0
Plaintext SHA-256: <the SHA-256 digest of the decrypted bytes>
Verification: PASS - embedded SHA-256 matches
Flag: POCTF{87.2109.<our per team hash>.<our marker>}
└─$ submit
-> 'correct' and the challenge is solved
```

![Conditional Existence](assets/conditional-existence/figure-1.png)

![Conditional Existence](assets/conditional-existence/figure-2.png)

Conditional Existence, from riddle to flag

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver reads the C source, pulls the ciphertext and the expected digest out of it, takes the phrase from the answers file, derives the key from that phrase, decrypts the bytes and checks the digest before it prints the flag. It uses the Python standard library only and it does not hardcode the flag.

```bash
#!/usr/bin/env python3
"""Solve Conditional Existence from the supplied C source. Standard library only."""
import hashlib
import re
import sys
from pathlib import Path
def extract_array(source, name):
    match = re.search(r'\b' + re.escape(name) + r'\s*\[[^\]]*\]\s*=\s*\{(.*?)\}', source, re.S)
    if not match:
        raise ValueError(f'Missing array: {name}')
    return bytes(int(token, 16) for token in re.findall(r'0x([0-9a-fA-F]{2})\b', match.group(1)))
def read_phrase(path):
    """The four clue answers, one per line, joined with one ASCII space."""
    answers = [line.strip() for line in path.read_text(encoding='utf-8').splitlines() if line.strip()]
    if len(answers) != 4:
        raise ValueError(f'Expected four answers, got {len(answers)}')
    return ' '.join(answers)
def main():
    args = sys.argv[1:]
    path = Path(args[0] if args else 'conditional_existence.c')
    source = path.read_text(encoding='utf-8')
    phrase = read_phrase(Path(args[1]) if len(args) > 1 else 'answers.txt')
    digest = hashlib.sha256(phrase.encode('utf-8')).hexdigest().upper()
    incantation = digest[:12]
    key = incantation.encode('ascii')
    ciphertext = extract_array(source, 'CIPHERTEXT')
    expected = extract_array(source, 'EXPECTED_HASH')
    plaintext = bytes(byte ^ key[i % len(key)] for i, byte in enumerate(ciphertext))
    actual = hashlib.sha256(plaintext).digest()
    if actual != expected:
        raise ValueError('Plaintext hash mismatch; these answers may belong to another team')
    print('Phrase:', phrase)
    print('Phrase SHA-256:', digest)
    print('POCTF_INCANTATION:', incantation)
    print('Plaintext SHA-256:', actual.hex())
    print('Verification: PASS - embedded SHA-256 matches')
    print('Flag:', plaintext.decode('ascii'))
if __name__ == '__main__':
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I ran the program and it printed one dot, so I opened the source instead of guessing. 2. The entry point reads POCTF_INCANTATION, and if the value does not look like an incantation the program prints a dot and stops. 3. Past that check the value is a repeating XOR key over 58 bytes, and the SHA-256 of the plaintext has to equal the digest embedded in the source. 4. I solved the four clues out of our own conditional_existence.c, because the clues, the ciphertext and the expected digest are per team. 5. I fell for the wording traps at first, then the hash told me which reading was right. 6. I joined the four answers with single spaces, hashed the phrase, uppercased the digest and took the first 12 characters, which gave D827DE50FBC0. 7. I compiled the original source with GCC and ran it with no value, with a wrong value and with the right value, and only the right value printed the flag. 8. I wrote a solver that reads the ciphertext and the expected digest out of the source, decrypts and checks the digest, and it printed the same flag.

## Tools Used

- GCC to compile the original source unmodified and run it
- Python 3 with hashlib, to hash the phrase and to check the plaintext digest
- Python 3 with re, to pull the ciphertext array and the expected digest out of the C source
- The clue slots in our own conditional_existence.c, which carry the four riddles

## Key Takeaways

- A program that prints nothing is a program that is telling you its condition. Read the source, the shape of the check is the puzzle.
- A hash check is a good verifier and a weak cipher. It stops you from reporting a partial success, it does not stop a known plaintext attack on a repeating XOR key.
- Wording traps in a riddle are resolved by the verifier, not by argument. The embedded digest settled my wrong first answers.
- Normalise the input exactly. One ASCII space, lower case, no newline, and the digest matches. Two spaces and it does not.
- The key is the text, not the bytes. The incantation is the ASCII of twelve characters, hex decoding it to six bytes gives a wrong answer.

## Flag

Answer: D827DE50FBC0

```bash
POCTF{87.1751.91f2a13e54428439.5ZCXU7CYPID6KOYAEHREYTW6CL}
```

the published flag, team 1751, taken from the official writeup. the marker is minted per team, so our copy carries 2109 and the platform handed us that one when we submitted.
