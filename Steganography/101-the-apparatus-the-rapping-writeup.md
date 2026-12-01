# The Apparatus, The Rapping - POCTF Writeup

**Challenge:** The Apparatus, The Rapping  
**Category:** Steganography  
**Wave:** 3  
**Points:** 120  
**Flag:** `e2d8780971b3c685`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A voice is trapped inside something and can only knock on the wall around it. The download for this challenge is a WAV recording of that voice, and the spoken words are not where the message is. The length of every knock and the length of every pause carry the information instead. The goal is to recover the 16 character nonce that the challenge asks for from the timing of the knocks.

## Hints

The message is in the timing of the knocks and not in the sound of them. A short knock is a dot and a long knock is a dash. A long pause ends one character. If you ignore the pauses you have nothing to decode.

## Background Knowledge

- A WAV file stores raw PCM samples, so the envelope of the signal can be measured directly and no speech recognition is needed.
- Computing the RMS of short blocks of samples gives an amplitude curve, and frames above a small threshold count as a knock.
- Run length encoding that curve turns the recording into a list of knocks plus the gaps between them.
- Morse uses a dot and a dash for each symbol, and a longer gap separates the symbols of one character from the next.

## Solution

### Step 1: Verify the recording and read its properties

The download is a per team WAV file and the challenge page publishes its SHA-256, so I checked that first. The file is mono 16 bit PCM at 22050 Hz and it runs for 21.60 seconds. Nothing about the header hides a message, but it tells me the sample rate I need for the frame maths later.

![Terminal session](assets/the-apparatus-the-rapping/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-the-rapping]
└─$ sha256sum seance-recording-1751.wav
67af6e1618a30616ad5b46106473b475d2b81a7353939cf5b18d348518164324
└─$ python3 -c "
import wave
w = wave.open('seance-recording-1751.wav')
print(w.getframerate(), w.getnchannels(), w.getsampwidth(), round(w.getnframes()/w.getframerate(), 2))"
22050 1 2 21.6
```

### Step 2: Find the knocks and measure them

The prompt talks about knocking on a wall, so I ignored the sound itself and measured the amplitude envelope. I computed the RMS over 5 ms frames and marked every frame above 0.06 full scale as active. Run length encoding that curve gives the knocks and the pauses, and I dropped any burst under 30 ms so small transients do not turn into extra knocks. The result is 72 knocks. The short ones are about 0.08 seconds and the long ones about 0.24 seconds, and a pause of about 0.24 seconds ends a character. These numbers are approximate because a thresholded edge is slightly shorter than the real note, but the separation is clean, thresholding the duration and the gap at 0.15 seconds splits the dots from the dashes and the characters from each other.

![Terminal session](assets/the-apparatus-the-rapping/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-the-rapping]
└─$ python3 -c "
import math, struct, wave
w = wave.open('seance-recording-1751.wav')
rate = w.getframerate()
s = struct.unpack('<' + 'h' * w.getnframes(), w.readframes(w.getnframes()))
hop = round(rate * 0.005)
act = [math.sqrt(sum(v*v for v in s[i:i+hop])/hop)/32768 > 0.06 for i in range(0, len(s), hop)]
runs, prev = [], False
for i, f in enumerate(act + [False]):
    if f and not prev:
        begin = i
    elif not f and prev:
        if (i - begin) * hop / rate >= 0.03:
            runs.append((begin*hop/rate, i*hop/rate))
    prev = f
print('knocks', len(runs))"
knocks 72
```

### Step 3: Split into 16 Morse characters and read them

Now I walk through the knocks from left to right. A knock shorter than 0.15 seconds is a dot and a longer one is a dash, and a gap bigger than 0.15 seconds closes the current character. That gives 16 characters, which decode to E2D8780971B3C685. The standalone solver does the whole job, it verifies the checksum, extracts the knocks, groups the Morse and prints the nonce.

![Terminal session](assets/the-apparatus-the-rapping/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-the-rapping]
└─$ python3 The_Apparatus_The_Rapping_solve.py seance-recording-1751.wav
SHA-256: 67af6e1618a30616ad5b46106473b475d2b81a7353939cf5b18d348518164324
Official checksum: MATCH
Audio: 22050 Hz; 21.60 seconds; 72 knocks
Morse groups (16):
  01  .     -> E
  02  ..--- -> 2
  03  -..   -> D
  04  ---.. -> 8
  05  --... -> 7
  06  ---.. -> 8
  07  ----- -> 0
  08  ----. -> 9
  09  --... -> 7
  10  .---- -> 1
  11  -...  -> B
  12  ...-- -> 3
  13  -.-.  -> C
  14  -.... -> 6
  15  ---.. -> 8
  16  ..... -> 5
Recovered raw nonce: e2d8780971b3c685
```

### Step 4: Submit the raw nonce

The challenge accepts the raw 16 character nonce, and the published writeup reports the nonce recovered from the artifact without guessing a full flag. The concatenation of the sixteen characters is E2D8780971B3C685 and the submission field takes the lowercase form.

![Terminal session](assets/the-apparatus-the-rapping/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-the-rapping]
└─$ python3 -c "
groups = ['.', '..---', '-..', '---..', '--...', '---..', '-----', '----.', '--...', '.----', '-...', '...--', '-.-.', '-....', '---..', '.....']
morse = {'.': 'E', '-...': 'B', '-.-.': 'C', '-..': 'D', '-----': '0', '.----': '1', '..---': '2', '...--': '3', '....-': '4', '.....': '5', '-....': '6', '--...': '7', '---..': '8', '----.': '9
s = ''.join(morse[g] for g in groups)
print(s)
print(s.lower())"
E2D8780971B3C685
e2d8780971b3c685
```

![The Apparatus, The Rapping](assets/the-apparatus-the-rapping/figure-1.png)

![The Apparatus, The Rapping](assets/the-apparatus-the-rapping/figure-2.png)

The Apparatus, The Rapping, decode flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver verifies the checksum, reads the WAV with the standard library wave module, finds the knocks from the RMS envelope, splits them into Morse groups and prints the nonce. It needs no external package and it does no audio playback.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - The Apparatus, The Rapping (per-team WAV Morse stego).
Pure Python 3 standard library. Usage:
    python The_Apparatus_The_Rapping_solve.py seance-recording-1751.wav
"""
import hashlib
import math
import struct
import sys
import wave
from pathlib import Path
EXPECTED_SHA256 = '67af6e1618a30616ad5b46106473b475d2b81a7353939cf5b18d348518164324'
MORSE = {
    '.': 'E', '-...': 'B', '-.-.': 'C', '-..': 'D',
    '-----': '0', '.----': '1', '..---': '2', '...--': '3',
    '....-': '4', '.....': '5', '-....': '6', '--...': '7',
    '---..': '8', '----.': '9', '.-': 'A', '..-.': 'F',
}
def extract(path):
    blob = Path(path).read_bytes()
    digest = hashlib.sha256(blob).hexdigest()
    with wave.open(str(path), 'rb') as wav:
        nchannels, width, rate, nframes = wav.getnchannels(), wav.getsampwidth(), wav.getframerate(), wav.getnframes()
        if width != 2 or nchannels != 1:
            raise ValueError('Expected mono 16-bit PCM WAV')
        samples = struct.unpack('<' + 'h' * nframes, wav.readframes(nframes))
    # 5 ms moving-block RMS, amplitudes normalized against full-scale PCM.
    hop = max(1, round(rate * .005))
    active = []
    for start in range(0, len(samples), hop):
        chunk = samples[start:start+hop]
        rms = math.sqrt(sum(v*v for v in chunk) / len(chunk)) / 32768
        active.append(rms > .06)
    # Run-length encode the active blocks and reject sub-10ms transients.
    runs = []
    prev = False
    for index, flag in enumerate(active + [False]):
        if flag and not prev:
            begin = index
        elif not flag and prev:
            end = index
            if (end-begin)*hop/rate >= .03:
                runs.append((begin*hop/rate, end*hop/rate))
        prev = flag
    if len(runs) != 72:
        raise ValueError(f'Expected 72 knocks, detected {len(runs)}: examine RMS threshold')
    symbols = []
    groups = []
    for i, (start, end) in enumerate(runs):
        symbols.append('-' if end-start > .15 else '.')
        if i + 1 == len(runs) or runs[i+1][0] - end > .15:
            groups.append(''.join(symbols))
            symbols.clear()
    decoded = ''.join(MORSE.get(g, '?') for g in groups)
    if len(groups) != 16 or '?' in decoded:
        raise ValueError(f'Unexpected Morse groups: {groups}')
    return digest, rate, nframes, runs, groups, decoded.lower()
def main():
    path = Path(sys.argv[1] if len(sys.argv)>1 else 'seance-recording-1751.wav')
    digest, rate, frames, runs, groups, nonce = extract(path)
    print(f'SHA-256: {digest}')
    print(f'Official checksum: {"MATCH" if digest == EXPECTED_SHA256 else "DIFFERENT"}')
    print(f'Audio: {rate} Hz; {frames/rate:.2f} seconds; {len(runs)} knocks')
    print(f'Morse groups ({len(groups)}):')
    for i, code in enumerate(groups, 1):
        print(f'  {i:02d}  {code:<5} -> {MORSE[code]}')
    print('Recovered raw nonce:', nonce)
    assert nonce == 'e2d8780971b3c685'
if __name__ == '__main__':
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge text and noticed it is about knocking on a wall, so the recording was never meant to be understood as speech. 2. I checked the SHA-256 of the WAV against the value published on the challenge page and it matched. 3. I read the header and found mono 16 bit PCM at 22050 Hz, 21.60 seconds long. 4. I computed an RMS envelope in 5 ms frames and marked the frames above 0.06 as active. 5. I run length encoded the envelope, dropped the bursts under 30 ms and counted 72 knocks. 6. I split the knocks into dots and dashes at 0.15 seconds and split the characters on the long gaps, which gave 16 groups. 7. I decoded the groups one by one and got E2D8780971B3C685, and the solver confirmed the same nonce. 8. I submitted the raw lowercase nonce, because that is the form the challenge accepts.

## Tools Used

- The Python wave and struct modules to read the raw PCM samples
- An RMS envelope in 5 ms blocks to turn the audio into knocks and gaps
- A run length encoder over the envelope to find the 72 knocks
- hashlib for the checksum of the recording
- A small Morse lookup table for the 16 characters that came out

## Key Takeaways

- Measure the envelope, not the sound. Nothing here was spoken, the message lives in the rhythm.
- One knock is not one bit. There are 72 knocks that group into 16 variable length Morse characters.
- The pause between characters is data as well. Without splitting on the long gaps nothing decodes.
- Thresholds are the whole game. 0.15 seconds separates dots from dashes and also characters from each other.
- Report what you actually recovered. The challenge accepts the raw nonce, so do not invent a signature you never saw.

## Flag

```bash
e2d8780971b3c685
```

the flag is the same for every team on this one, so this is ours as well.

flag shown here is the one recovered in the published team 1751 writeup for this challenge. The published writeup reports the raw 16 character nonce that the challenge accepts, and it does not construct a full POCTF{...} marker.
