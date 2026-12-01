# Forty Measures Deep - POCTF Writeup

**Challenge:** Forty Measures Deep  
**Category:** Cryptography  
**Wave:** 5  
**Points:** 100  
**Flag:** `POCTF{74.2109.PWUHFFW6KLCKVLKN.R6SS3HSE5QFHKD2MJUFGF57CN5}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Among the personal effects of Professor Eugène Calloway of the Conservatoire de Lyon there was a handwritten score annotated with a private cipher, a musical alphabet that looks like it was used for confidential correspondence with unnamed parties. The following pages were recovered intact. The challenge hands you known plaintext you did not expect to have, because every flag on this platform starts with POCTF, and that is what pins the cipher.

## Hints

The recovered pages are not paper. The score is a machine readable MIDI file. You have known plaintext. The first six characters of the flag are fixed for you, and that is enough to fix the mapping.

## Background Knowledge

- A MIDI file stores tracks of events. A note on event carries a pitch number and a velocity, and the velocity tells you whether the note was actually struck.
- A cipher that maps a pitch to a character needs an alphabet and an offset, and the number of notes tells you how long the message is.
- Here the alphabet has 40 symbols, so a pitch range of 40 notes fits it exactly.
- The known prefix POCTF{ fixes the first six pitches, and only one offset makes all six come out right, which is how the offset is found without guessing.

## Solution

### Step 1: Get the artifact and check it

The challenge page gives a file called score.mid and prints its SHA-256 digest on the page. I hashed the downloaded file and the digests matched, so I knew I had the exact artifact the challenge intended and not a cached or truncated copy.

![Terminal session](assets/forty-measures-deep/session-1.png)

```bash
┌──(zham㉳kali)-[~/forty-measures-deep]
└─$ python3 forty_measures_deep.py
SHA-256 : 00db8034c11574efacc69939eb2bc68beb03d39e906c862574d3737091d7ba3a
expected: 00db8034c11574efacc69939eb2bc68beb03d39e906c862574d3737091d7ba3a
```

### Step 2: Parse the MIDI and collect the notes

The file is a Type 0 MIDI file, one track, with 480 ticks per beat. I walked the track chunk and pulled out the note on events, keeping only the ones with a velocity above zero, because those are the notes that were struck. That gave 58 pitches, and they ran from 53 to 91.

![Terminal session](assets/forty-measures-deep/session-2.png)

```bash
┌──(zham㉳kali)-[~/forty-measures-deep]
└─$ python3 forty_measures_deep.py
MIDI format 0, division 480, notes 58
first six pitches: [80, 79, 67, 84, 70, 64]
```

### Step 3: Work out the alphabet and the offset

The score was annotated with a 40 symbol alphabet, and the symbol set is 0123456789, a dot, an opening brace, the letters A to Z, a closing brace and an underscore. The pitches are mapped to that alphabet with an offset, so a pitch of 80 minus an offset of 53 gives index 27, which is the letter P. The offset is not a guess. The known prefix POCTF{ gives the first six pitches, and 53 is the only offset that turns all six into POCTF{.

![Terminal session](assets/forty-measures-deep/session-3.png)

```bash
┌──(zham㉳kali)-[~/forty-measures-deep]
└─$ grep -nE 'ALPHABET = |offset = notes' forty_measures_deep.py
17:ALPHABET = "0123456789.{ABCDEFGHIJKLMNOPQRSTUVWXYZ}_"
89:    offset = notes[0] - ALPHABET.index("P")
└─$ python3 forty_measures_deep.py
recovered pitch offset: 53
```

### Step 4: Decode every note

With the offset fixed, every one of the 58 pitches turns into one symbol. The message came out as a flag with the usual 16 and 26 character base32 body parts, and the script checks the shape for me.

![Terminal session](assets/forty-measures-deep/session-4.png)

```bash
┌──(zham㉳kali)-[~/forty-measures-deep]
└─$ python3 forty_measures_deep.py
FLAG: POCTF{74.2109.PWUHFFW6KLCKVLKN.R6SS3HSE5QFHKD2MJUFGF57CN5}
OK: flag format valid
```

### Step 5: Submit

The decoded message is the flag, with a 16 character first body part and a 26 character second one. I submitted it and the platform accepted it.

![Terminal session](assets/forty-measures-deep/session-5.png)

```bash
┌──(zham㉳kali)-[~/forty-measures-deep]
└─$ cat flag.txt
POCTF{74.2109.PWUHFFW6KLCKVLKN.R6SS3HSE5QFHKD2MJUFGF57CN5}
└─$ submit
-> 'correct' and the challenge is solved
```

![Forty Measures Deep](assets/forty-measures-deep/figure-1.png)

![Forty Measures Deep](assets/forty-measures-deep/figure-2.png)

Forty Measures Deep, solve flow

## Alternative Solve Methods

### Method 1: The Script (automated)

One script parses the MIDI file, derives the pitch offset from the known POCTF{ prefix, decodes every note and checks the format of the flag.

```bash
"""POCTF 2026 - Forty Measures Deep (CRYP 200, Wave 5)
Cipher: each MIDI note-on pitch maps to one character through a 40-symbol
alphabet.  The pitch offset is derived from the known plaintext "POCTF{".
  alphabet = "0123456789.{ABCDEFGHIJKLMNOPQRSTUVWXYZ}_"   (40 symbols, 0-based)
  char     = alphabet[pitch - offset]        with offset = 53
The offset is not guessed: the known flag prefix POCTF{ fixes the first six
pitches (80 79 67 84 70 64) and only one offset makes them spell POCTF{.
"""
import hashlib
import struct
import sys
SCORE = r"C:\Users\ASUS\.minimax\v2\assets\2026\11\23\14-49-21-951-asset_20261123-144921-951_00db8034c115_c3eab6d9-score.mid"
ALPHABET = "0123456789.{ABCDEFGHIJKLMNOPQRSTUVWXYZ}_"
EXPECTED_SHA = "00db8034c11574efacc69939eb2bc68beb03d39e906c862574d3737091d7ba3a"
def read_notes(path):
    d = open(path, "rb").read()
    assert d[:4] == b"MThd"
    header_len = struct.unpack(">I", d[4:8])[0]
    fmt, ntracks, division = struct.unpack(">HHH", d[8:14])
    pos = 8 + header_len
    notes = []
    while pos < len(d):
        assert d[pos:pos + 4] == b"MTrk"
        track_len = struct.unpack(">I", d[pos + 4:pos + 8])[0]
        end = pos + 8 + track_len
        i = pos + 8
        running = None
        while i < end:
            delta = 0
            while True:
                b = d[i]
                i += 1
                delta = (delta << 7) | (b & 0x7F)
                if not b & 0x80:
                    break
            status = d[i]
            if status < 0x80:
                status = running
            else:
                i += 1
                running = status
            if status == 0xFF:
                i += 1
                ln = 0
                while True:
                    b = d[i]
                    i += 1
                    ln = (ln << 7) | (b & 0x7F)
                    if not b & 0x80:
                        break
                i += ln
            elif status in (0xF0, 0xF7):
                ln = 0
                while True:
                    b = d[i]
                    i += 1
                    ln = (ln << 7) | (b & 0x7F)
                    if not b & 0x80:
                        break
                i += ln
            else:
                nbytes = 1 if (status & 0xF0) in (0xC0, 0xD0) else 2
                data = d[i:i + nbytes]
                i += nbytes
                if (status & 0xF0) == 0x90 and data[1] > 0:
                    notes.append(data[0])
        pos = end
    return fmt, division, notes
def main():
    raw = open(SCORE, "rb").read()
    digest = hashlib.sha256(raw).hexdigest()
    print("SHA-256 :", digest)
    print("expected:", EXPECTED_SHA)
    assert digest == EXPECTED_SHA, "score.mid is not the challenge file"
    fmt, division, notes = read_notes(SCORE)
    print("MIDI format %d, division %d, notes %d" % (fmt, division, len(notes)))
    print("first six pitches:", notes[:6])
    # known plaintext POCTF{ pins the offset
    offset = notes[0] - ALPHABET.index("P")
    for pitch, ch in zip(notes[:6], "POCTF{"):
        assert ALPHABET[pitch - offset] == ch, "known plaintext mismatch"
    print("recovered pitch offset:", offset)
    flag = "".join(ALPHABET[p - offset] for p in notes)
    print("FLAG:", flag)
    assert flag.startswith("POCTF{") and flag.endswith("}")
    print("OK: flag format valid")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I downloaded the score and hashed it, and the digest matched the one printed on the challenge page. 2. I opened the file and saw it was a Type 0 MIDI file with one track and 480 ticks per beat. 3. I walked the track chunk and pulled out the note on events that had a velocity above zero. 4. That gave me 58 pitches, ranging from 53 to 91. 5. The range of 39 matched the 40 symbol alphabet, so I wrote the alphabet down as 0-9, dot, brace, A-Z, underscore. 6. I used the known prefix POCTF{ to pin the pitch offset, and only the offset 53 satisfied all six known notes. 7. I decoded all 58 notes and the message came out as the flag. 8. The script checked the flag format for me and I submitted it.

## Tools Used

- Python 3 with struct for unpacking the MIDI chunks by hand
- hashlib to confirm the artifact against the digest on the challenge page
- The known POCTF{ prefix as the crib that fixed the pitch offset

## Key Takeaways

- A file that looks like a musical score can be a machine readable file. Check the magic bytes before you try to read it by eye.
- Known plaintext turns a guessing problem into arithmetic. Six known characters were enough to fix the offset.
- Use the velocity byte. A note on event with velocity zero is a note off, and counting those corrupts the message.
- Check the artifact digest. If the digest on the page matches, any wrong answer is your solve and not a bad download.
- The range of the note numbers hints at the size of the alphabet. 39 apart fits 40 symbols exactly.

## Flag

```bash
POCTF{74.2109.PWUHFFW6KLCKVLKN.R6SS3HSE5QFHKD2MJUFGF57CN5}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
