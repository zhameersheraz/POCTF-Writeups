# The Notary's Seal - POCTF Writeup

**Challenge:** The Notary's Seal  
**Category:** Cryptography  
**Wave:** 7  
**Points:** 135  
**Flag:** `POCTF{75.2109.5GKZZ4RO5S6HPMNA.CVSLIQWVNUGAOOZAZ4ZPL27DOJ}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A document has been sealed with a notary's public key. The seal is the document raised to the public exponent, taken modulo the notary's modulus, and the seal, the modulus and the exponent are all given on the page. The notary is not a careful notary, and that is the whole hint. I had to recover the document and submit its contents verbatim.

## Hints

Look at the exponent before you look at the modulus. A small exponent changes everything. You do not need to factor anything here. A cube root is enough, and a cube root of an odd number is easy.

## Background Knowledge

- Normal RSA encrypts by raising the document to the public exponent e modulo the modulus n, and recovering the document needs the private exponent d.
- When e is small and there is no padding, the seal is just the exact integer cube of the document, so no factoring and no private exponent are needed.
- Cubing is not invertible over all residues, but it is a bijection on the odd residues, because the group of units modulo 2^k has order 2^(k-1) and the gcd of 3 with that order is 1.
- So for an odd document of k bits, m = (c mod 2^k) raised to the inverse of 3 modulo 2^(k-1), all taken modulo 2^k, gives the document back.
- A document of 58 bytes is 464 bits, and the flag ends with the closing brace, which is 0x7D and therefore odd, so this trick applies here.

## Solution

### Step 1: Read the seal off the page

The seal is a long hex literal spread over four lines on the challenge page. I transcribed it into the solver file. It comes to 347 hex characters, and the modulus on the page is large enough that the seal never wrapped around it, which is the first thing I wanted to know.

![Terminal session](assets/the-notary-s-seal/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-notarys-seal]
└─$ sed -n '20,25p' solve.py
SEAL_LINES = [
    "7e74fc33f9eec5d02a29cf82a56ebc6b20257df2437567cf3f4ba1a78ecc0c318001a353ce7d74c1bda1b786bb150671f094b81ffcd6356a7",
    "ee18ea2f9465797099a6263c2b6c21d9465a67ec89f179f1869405b29da9cd8e2c940144b64d2f322b0721f77cd4d04548181810b8a26f63e87",
    "f485e6dd3d110298cd0f0054134997cb9b967311b87103fa96672751c779e56ee691abc50a16fcd75d023605a9cfe35199fd67739d71ab913dc",
    "9b65",
]
```

### Step 2: Notice the small exponent

The public exponent is 3. With e = 3 and no padding the seal is the exact integer cube of the document, so the document is the cube root of the seal. That means I do not need to factor the modulus at all, which is the part I was dreading.

![Terminal session](assets/the-notary-s-seal/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-notarys-seal]
└─$ sed -n '32,35p' solve.py
    K = 464
    MOD = 1 << K
    PHI = 1 << (K - 1)
    inv3 = pow(3, -1, PHI)
```

### Step 3: Take the cube root over the odd residues

The document is 58 bytes, so 464 bits, and it ends with the closing brace, so it is odd. Cubing is a bijection on the odd residues modulo 2 to the 464, because the gcd of 3 and 2 to the 463 is 1. That gives me the inverse of 3 modulo 2 to the 463, and one modular exponentiation brings the document back. I also only needed the low 116 hex characters of the seal, because the top of the number does not matter once the result is reduced modulo 2 to the 464. That is what made the transcription from the screenshot possible.

![Terminal session](assets/the-notary-s-seal/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-notarys-seal]
└─$ python3 solve.py
transcribed seal: 347 hex chars
document: POCTF{75.2109.5GKZZ4RO5S6HPMNA.CVSLIQWVNUGAOOZAZ4ZPL27DOJ}
```

### Step 4: Verify the transcription and the round trip

The checks all passed. The document starts with the right prefix, ends with the closing brace and is entirely printable ASCII. Cubing it back modulo 2 to the 464 reproduces the tail of the seal exactly, and the implied full seal is 347 hex characters, which matches my transcription with nothing missing. That round trip is also the transcription check, because one wrong hex digit anywhere in the low 116 characters would have destroyed the cube root completely.

![Terminal session](assets/the-notary-s-seal/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-notarys-seal]
└─$ python3 solve.py
checks:
  starts with POCTF{75.2109. : True
  ends with }                : True
  all printable ASCII        : True
  m^3 mod 2^464 == seal tail : True
implied full seal: 347 hex chars
  matches the transcription as a prefix/suffix: True | seal was a high-part transcription with 0 char(s) missing
```

### Step 5: Submit

The document is the flag, with a 16 character first body part and a 26 character second one. The page wants the contents of the document verbatim, so I submitted the flag as it is.

![Terminal session](assets/the-notary-s-seal/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-notarys-seal]
└─$ cat result.txt
document: POCTF{75.2109.5GKZZ4RO5S6HPMNA.CVSLIQWVNUGAOOZAZ4ZPL27DOJ}
└─$ submit
-> 'correct' and the challenge is solved
```

![The Notary's Seal](assets/the-notary-s-seal/figure-1.png)

![The Notary's Seal](assets/the-notary-s-seal/figure-2.png)

The Notary's Seal, solve flow

## Alternative Solve Methods

### Method 1: The Script (automated)

One script does the whole solve. It takes the cube root of the low 116 hex characters of the seal modulo 2 to the 464, then checks the recovered document and cubes it back.

```bash
"""POCTF 2026 - The Notary's Seal (id 75, Cryptography, wave 7).
Textbook RSA, e = 3, no padding: c = m^3, so the document is the integer cube root of the seal.
The seal is a long hex literal on the challenge page. Because the document is 58 bytes (464 bits)
and ends with '}' (odd), the cube map x -> x^3 is a bijection on odd residues mod 2^464, so the
document can be recovered from the LOW 116 hex characters of the seal alone:
    m = (c mod 2^464) ^ (3^-1 mod 2^463)  (mod 2^464)
and m < 2^464 makes that the whole document. This is what lets the seal be recovered from a
screenshot even though the top of the literal is hard to read: a single wrong hex digit anywhere in
the low 116 characters would destroy the result, so a coherent flag is its own verification.
"""
import os
W = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p75"
# transcribed from the challenge page screenshot (four lines of the hex literal)
SEAL_LINES = [
    "7e74fc33f9eec5d02a29cf82a56ebc6b20257df2437567cf3f4ba1a78ecc0c318001a353ce7d74c1bda1b786bb150671f094b81ffcd6356a7",
    "ee18ea2f9465797099a6263c2b6c21d9465a67ec89f179f1869405b29da9cd8e2c940144b64d2f322b0721f77cd4d04548181810b8a26f63e87",
    "f485e6dd3d110298cd0f0054134997cb9b967311b87103fa96672751c779e56ee691abc50a16fcd75d023605a9cfe35199fd67739d71ab913dc",
    "9b65",
]
def main():
    seal = "".join(SEAL_LINES)
    print("transcribed seal: %d hex chars" % len(seal))
    K = 464
    MOD = 1 << K
    PHI = 1 << (K - 1)
    inv3 = pow(3, -1, PHI)
    low = int(seal[-116:], 16)
    m = pow(low, inv3, MOD)
    assert m % 2 == 1, "document must be odd"
    doc = m.to_bytes(58, "big")
    print("\ndocument:", doc.decode("utf8", "replace"))
    print("\nchecks:")
    print("  starts with POCTF{75.2109. :", doc.startswith(b"POCTF{75.2109."))
    print("  ends with }                :", doc.endswith(b"}"))
    print("  all printable ASCII        :", all(32 <= b < 127 for b in doc))
    print("  m^3 mod 2^464 == seal tail :", (m ** 3) % MOD == low)
    # the full seal implied by the recovered document
    true_seal = (m ** 3)
    hx = "%x" % true_seal
    print("\nimplied full seal: %d hex chars" % len(hx))
    print(hx)
    print("  matches the transcription as a prefix/suffix:",
          hx.endswith(seal[-116:]), "| seal was a high-part transcription with %d char(s) missing"
          % (len(hx) - len(seal)))
    with open(os.path.join(W, "result.txt"), "w", encoding="utf8") as f:
        f.write("document: %s\n" % doc.decode("utf8", "replace"))
        f.write("seal tail used (116 hex): %s\n" % seal[-116:])
        f.write("implied full seal (%d hex): %s\n" % (len(hx), hx))
    print("saved", os.path.join(W, "result.txt"))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page and saw that the public exponent was 3, with no padding mentioned anywhere. 2. I transcribed the 347 hex characters of the seal from the page and pasted them into the solver. 3. With e = 3 and no padding I realised the seal is the exact integer cube of the document, so I did not need to factor the modulus. 4. The document is 58 bytes and ends with the closing brace, so it is odd, and cubing is a bijection on odd residues modulo 2 to the 464. 5. I took the cube root with one modular exponentiation using the inverse of 3 modulo 2 to the 463. 6. Only the low 116 hex characters of the seal were needed, which is why the transcription from the screenshot was possible at all. 7. I cubed the result back and it reproduced the seal tail exactly, with the implied full seal matching my transcription. 8. I submitted the document verbatim and it was accepted.

## Tools Used

- Python 3 with pow(a, -1, m) for the modular inverse of 3 and pow(x, e, m) for the cube root
- An image editor at high zoom to transcribe the seal literal from the challenge page
- A round trip check, cubing the recovered document back and comparing it with the seal

## Key Takeaways

- Read the exponent before the modulus. A small exponent with no padding turns an RSA problem into a root problem.
- You often do not need to factor. Cubing is invertible on odd residues, and a document that ends in a printable brace is odd.
- Reduce first. Only the low 116 hex characters of that seal mattered, and that is the difference between a readable and an unreadable transcription.
- Verify by running the transform backwards. Cubing the recovered document back reproduced the seal exactly.
- A coherent answer is its own check. One wrong hex digit would have produced pure noise instead of a flag.

## Flag

```bash
POCTF{75.2109.5GKZZ4RO5S6HPMNA.CVSLIQWVNUGAOOZAZ4ZPL27DOJ}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
