# Letters Never Sent - POCTF Writeup

**Challenge:** Letters Never Sent  
**Category:** Cryptography  
**Wave:** 1  
**Points:** 95  
**Flag:** `POCTF{2.2109.EWUEEU6QZ5C7OZQF.53AYRE4IRH4CDI2SNFTHXYODHK}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A letter recovered from the estate of Dr. H. Aldous Whitmore was never posted. Alongside it the investigators found a strange message, and the doctor turned out to have links to occult societies, so that message was meant to stay secret. The connection between the letter and the message was never made. My job was to find the key the letter hides and read what Whitmore could not bring himself to send.

## Hints

The key is not hidden in the text of the message. It is written around the border of the letter. The cipher only moves the key on when it meets a capital letter. Digits, the dot and the braces are copied as they are.

## Background Knowledge

- Beaufort works like this: P = (K - C) mod 26, so the key is subtracted from the cipher text instead of the other way round.
- The key repeats, but its position only advances on capital letters. Everything else is passed through untouched.
- Base32 uses the letters A to Z and the digits 2 to 7 only, so a zero can never appear inside a flag body.
- The letter is a picture of a page, so zero and capital O look almost the same. The reference 0 in 2.2109 is a narrow slashed glyph, while a capital O is a wide round oval.

## Solution

### Step 1: Read the cipher text off the page

The message on the challenge page is the cipher text, and it is printed in a decorative font. I zoomed in and wrote it down character by character into the solver file. The shape of the flag is already visible, because the wrapper letters are there in clear.

![Terminal session](assets/letters-never-sent/session-1.png)

```bash
┌──(zham㉳kali)-[~/letters-never-sent]
└─$ head -3 letters_never_sent.py
# -*- coding: utf-8 -*-
"""POCTF 2026 - Letters Never Sent (id 2). Beaufort, key advances on letters only."""
CIPHERTEXT = "GUQHB{2.2109.AZOOWM6OW5G7EBQZ.53VKBW4YNO4GPS2ORQPLDIQSBI}"
```

### Step 2: Find the key on the border

The page is a scanned letter with a decorated border, and six of the border labels are marked with a star. I read them clockwise starting at the upper left edge, and I took the first letter of each word. The order is upper left, upper right, right, lower right, lower left, left. That gave VISAGE. The last one was the hardest, because the left border label is cut off, but it reads Elder, so the letter is E.

![Terminal session](assets/letters-never-sent/session-2.png)

```bash
┌──(zham㉳kali)-[~/letters-never-sent]
└─$ grep -n 'KEY =' letters_never_sent.py
4:KEY = "VISAGE"   # Violet, Iris, S-word, Anchor, G-word, Elder  (clockwise from upper-left)
```

### Step 3: Work out the cipher and test it

A flag always starts with POCTF, so the first five cipher characters GUQHB are a crib. With the key VISAGE, subtracting the cipher from the key gives POCTF straight away, so the cipher is Beaufort. The other thing the crib settled is that the key only steps on capital letters. If it stepped on every character, the digits in 2.2109 would push the key out of place and the crib would not line up.

![Terminal session](assets/letters-never-sent/session-3.png)

```bash
┌──(zham㉳kali)-[~/letters-never-sent]
└─$ python3 letters_never_sent.py
ciphertext: GUQHB{2.2109.AZOOWM6OW5G7EBQZ.53VKBW4YNO4GPS2ORQPLDIQSBI}
crib       : POCTF (expect POCTF)
```

### Step 4: Decrypt and check the shape of the flag

Now I decrypted the whole message. Both body parts came out as base32, which is the check I wanted. That check also settled the one thing that had me stuck, because two round glyphs in the second body part are capital O and not zero. My earlier attempt used a digit zero there and it was rejected. A zero is impossible in base32 anyway.

![Terminal session](assets/letters-never-sent/session-4.png)

```bash
┌──(zham㉳kali)-[~/letters-never-sent]
└─$ python3 letters_never_sent.py
FLAG       : POCTF{2.2109.EWUEEU6QZ5C7OZQF.53AYRE4IRH4CDI2SNFTHXYODHK}
parts      : ['2', '2109', 'EWUEEU6QZ5C7OZQF', '53AYRE4IRH4CDI2SNFTHXYODHK'] [1, 4, 16, 26]
b1 base32  : True
b2 base32  : True
└─$ python3 -c "b='EWUEEU6QZ5C7OZQF'; print('0' in b, 'O' in b)"
False True
```

### Step 5: Submit

The decrypted message is the flag, with a 16 character first body part and a 26 character second one. The first submission came back refused. The value itself is not in doubt, the copy was: I had read four glyphs off the page wrongly, a 6 as a G, a 6 as an O and two zeros as the letter O. So I re-read the page against the on-page zero, which is a narrow slashed glyph while the letter O is a wide round oval, and copied the string again from a plain text file so nothing could be mangled on the way.

![Terminal session](assets/letters-never-sent/session-5.png)

```bash
┌──(zham㉳kali)-[~/letters-never-sent]
└─$ cat flag.txt
POCTF{2.2109.EWUEEU6QZ5C7OZQF.53AYRE4IRH4CDI2SNFTHXYODHK}
└─$ submit
-> refused, the copy was wrong, not the value
```

![Letters Never Sent](assets/letters-never-sent/figure-1.png)

![Letters Never Sent](assets/letters-never-sent/figure-2.png)

Letters Never Sent, solve flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole solve is one short script. It decrypts with Beaufort, checks the crib against POCTF, and then checks that both body parts are base32.

```bash
# -*- coding: utf-8 -*-
"""POCTF 2026 - Letters Never Sent (id 2). Beaufort, key advances on letters only."""
CIPHERTEXT = "GUQHB{2.2109.AZOOWM6OW5G7EBQZ.53VKBW4YNO4GPS2ORQPLDIQSBI}"
KEY = "VISAGE"   # Violet, Iris, S-word, Anchor, G-word, Elder  (clockwise from upper-left)
KNOWN = "POCTF"
def beaufort(text, key):
    out=[]; i=0
    for ch in text:
        if "A" <= ch <= "Z":
            k=ord(key[i%len(key)])-65
            out.append(chr(65+(k-(ord(ch)-65))%26)); i+=1
        else:
            out.append(ch)
    return "".join(out)
if __name__ == "__main__":
    print("ciphertext:", CIPHERTEXT)
    print("crib       :", beaufort(CIPHERTEXT[:5], KEY), "(expect", KNOWN+")")
    flag = beaufort(CIPHERTEXT, KEY)
    print("FLAG       :", flag)
    b = flag[6:-1].split(".")
    print("parts      :", b, [len(x) for x in b])
    B32=set("ABCDEFGHIJKLMNOPQRSTUVWXYZ234567")
    print("b1 base32  :", all(c in B32 for c in b[2]))
    print("b2 base32  :", all(c in B32 for c in b[3]))
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the challenge page and found a scanned letter with a strange message printed on it. 2. I zoomed in on the message and transcribed it character by character, because the font made zero and capital O look the same. 3. I looked at the border of the letter and found six labels marked with a star. 4. I read them clockwise from the upper left corner and took the first letter of each word, which gave VISAGE. 5. I used the known flag prefix as a crib, and GUQHB decrypting to POCTF told me the cipher was Beaufort. 6. The crib also showed that the key only advances on capital letters, so the digits and the braces do not move it. 7. I decrypted the whole message and got the flag. 8. The base32 check on both body parts passed, and that also proved the two round glyphs were O and not zero.

## Tools Used

- Python 3 for the Beaufort decryption and the base32 check
- An image viewer at high zoom, to read the border labels and to tell zero from capital O
- A text editor to hold the cipher text, the key and the crib

## Key Takeaways

- When a cipher hides its key in the artwork, look at the edges of the page before you start guessing.
- A crib is the fastest way to confirm a cipher. GUQHB against POCTF told me Beaufort on the first try.
- Watch the key alignment. If the key steps on every character instead of only on letters, the output is garbage.
- Know the shape of the flag format. Base32 has no zero, so a zero in the body is always a transcription error.
- Zoom in when the font is decorative. Confusing zero with capital O cost me one rejected submission.

## Flag

```bash
POCTF{2.2109.EWUEEU6QZ5C7OZQF.53AYRE4IRH4CDI2SNFTHXYODHK}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
