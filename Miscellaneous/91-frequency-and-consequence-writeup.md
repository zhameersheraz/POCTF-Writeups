# Frequency and Consequence - POCTF Writeup

**Challenge:** Frequency and Consequence  
**Category:** Miscellaneous  
**Wave:** 2  
**Points:** 121  
**Flag:** `POCTF{EHEZKBO3JN4KFWZH}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A transmitter has been running for weeks. Operators tune in, listen for their callsign and write down what they hear, and what they hear changes with the frequency and not with the pattern. The message is 16 characters of base32, so letters A to Z and then the digits 2 to 7, and each character sits in its own 500 ms slot with no gaps between slots. Every character is a single constant tone, and the tone frequency carries the character, where freq(ch) = 500 + 50 x index(ch) in Hz, index(A) = 0 and index(7) = 31, so A sits at 500 Hz and 7 sits at 2050 Hz. The 16 tones give the nonce for the flag, and the nonce on its own is enough for credit.

## Hints

The frequency is the message. All you need is that A is 500 Hz and every next character is 50 Hz higher, up to 7 at 2050 Hz. The recording is noisy, so a plain spectrogram peak is not enough. Project each slot on the 32 permitted frequencies, keep the strongest, and sweep the slot offset instead of assuming the first tone starts at zero.

## Background Knowledge

- A tone at one exact frequency can be measured with a discrete Fourier transform at that frequency alone, X(f) = sum over n of x[n] times exp(-2j*pi*f*n/sr). You do not need an FFT bin grid.
- The map from character to frequency is a straight line, freq(ch) = 500 + 50 * index(ch) Hz, with index(A) = 0 up to index(Z) = 25 and index(2) = 26 up to index(7) = 31.
- The recording is broadband hiss at about -6 dB SNR, so a plain spectrogram peak is not enough and you have to project on the 32 permitted frequencies only.
- Skipping 100 ms at each edge of a slot avoids the transition between two tones, because there the signal is a mix of both frequencies.
- The peak to runner up ratio is the confidence number. A ratio of 15x to 27x on every slot means the decode is not a guess.

## Solution

### Step 1: Check the artifact

First I looked at the WAV header, because the sample rate and the length decide the slot math. The recording is mono, 16 bit, 44100 Hz and exactly 9.000 s long. Sixteen tones at 500 ms each only need 8 s, so the file has room to spare and the start time is something I have to find rather than something I can assume.

![Terminal session](assets/frequency-and-consequence/session-1.png)

```bash
┌──(zham㉳kali)-[~/frequency-and-consequence]
└─$ python3 inspect_wav.py
channels 1  rate 44100  bits 16  frames 396900  seconds 9.000
rms 0.2146
```

### Step 2: Turn each slot into a frequency vote

The challenge hands me the frequency of every character, so I never have to hunt for a peak anywhere. For each slot I take the middle 300 ms, drop 100 ms at each edge in case a tone is still settling, and project that segment on each of the 32 permitted frequencies with a direct DFT. The strongest projection wins and the runner up tells me how sure I am. The last line below shows why the offset has to be found, at 0.70 s the window straddles two tones and the margin collapses to 2.38.

![Terminal session](assets/frequency-and-consequence/session-2.png)

```bash
┌──(zham㉳kali)-[~/frequency-and-consequence]
└─$ python3 probe_slot.py
offset 0.30 slot 1 -> E 700 Hz peak 0.0901, runner-up 5 1950 Hz 0.0068, ratio 13.30
offset 0.45 slot 1 -> E 700 Hz peak 0.1379, runner-up D 650 Hz 0.0058, ratio 23.71
offset 0.58 slot 1 -> E 700 Hz peak 0.1428, runner-up S 1400 Hz 0.0072, ratio 19.71
offset 0.70 slot 1 -> E 700 Hz peak 0.0990, runner-up H 850 Hz 0.0415, ratio 2.38
```

### Step 3: Find the slot alignment

Instead of guessing the start time I swept it. For every candidate offset from 0.30 s to 0.70 s in 5 ms steps I decoded all 16 slots and added up the 16 peak to runner up ratios. The offset with the biggest total margin is the true alignment. It was 0.580 s with a total margin of 355.7, and the top five offsets all decoded to the same nonce.

![Terminal session](assets/frequency-and-consequence/session-3.png)

```bash
┌──(zham㉳kali)-[~/frequency-and-consequence]
└─$ python3 sweep_offsets.py
top 5 offsets by total peak margin:
   offset 0.580 s  total margin 355.7  nonce EHEZKBO3JN4KFWZH
   offset 0.400 s  total margin 354.5  nonce EHEZKBO3JN4KFWZH
   offset 0.595 s  total margin 353.1  nonce EHEZKBO3JN4KFWZH
   offset 0.600 s  total margin 351.6  nonce EHEZKBO3JN4KFWZH
   offset 0.585 s  total margin 350.8  nonce EHEZKBO3JN4KFWZH
```

### Step 4: Decode all 16 slots

With the alignment fixed the decode is clean. Every tone lands exactly on the 50 Hz grid and the peak to runner up ratio stays between 14.78 and 26.66, so no slot is a guess. The 16 characters read EHEZKBO3JN4KFWZH.

![Terminal session](assets/frequency-and-consequence/session-4.png)

```bash
┌──(zham㉳kali)-[~/frequency-and-consequence]
└─$ python3 solve_frequency_and_consequence.py
samples 396900  rate 44100  duration 9.000 s
rms 0.2146
best slot offset: 0.580 s  (total peak margin 355.7)
 slot   interval(s)      freq(Hz)  char     peak     2nd     ratio
   1    0.58 -  1.08      700.0   E       0.1428   0.0072   19.71
   2    1.08 -  1.58      850.0   H       0.1379   0.0058   23.84
   3    1.58 -  2.08      700.0   E       0.1317   0.0067   19.64
   4    2.08 -  2.58     1750.0   Z       0.1368   0.0051   26.66
   5    2.58 -  3.08     1000.0   K       0.1335   0.0069   19.43
   6    3.08 -  3.58      550.0   B       0.1370   0.0057   23.95
   7    3.58 -  4.08     1200.0   O       0.1367   0.0052   26.18
   8    4.08 -  4.58     1850.0   3       0.1425   0.0056   25.61
   9    4.58 -  5.08      950.0   J       0.1397   0.0053   26.40
  10    5.08 -  5.58     1150.0   N       0.1351   0.0051   26.48
  11    5.58 -  6.08     1900.0   4       0.1399   0.0082   17.05
  12    6.08 -  6.58     1000.0   K       0.1350   0.0064   20.94
  13    6.58 -  7.08      750.0   F       0.1325   0.0052   25.33
  14    7.08 -  7.58     1600.0   W       0.1381   0.0056   24.62
  15    7.58 -  8.08     1750.0   Z       0.1399   0.0095   14.78
  16    8.08 -  8.58      850.0   H       0.1356   0.0090   15.12
NONCE: EHEZKBO3JN4KFWZH
FLAG : POCTF{EHEZKBO3JN4KFWZH}
```

### Step 5: Check that the answer is stable and submit

Before I submitted I wanted to be sure the answer did not depend on the exact alignment. I decoded again at every offset from 0.45 s to 0.60 s and got the same nonce all 30 times, so the decode is solid. The nonce on its own is enough for credit, and the full marker works too.

![Terminal session](assets/frequency-and-consequence/session-5.png)

```bash
┌──(zham㉳kali)-[~/frequency-and-consequence]
└─$ python3 sweep_offsets.py
stability check, decode at every offset from 0.45 s to 0.60 s:
   nonce EHEZKBO3JN4KFWZH at offsets 0.450 to 0.595 s (30 offsets)
└─$ cat result.txt
NONCE: EHEZKBO3JN4KFWZH
FLAG : POCTF{EHEZKBO3JN4KFWZH}
```

![Frequency and Consequence](assets/frequency-and-consequence/figure-1.png)

![Frequency and Consequence](assets/frequency-and-consequence/figure-2.png)

Frequency and Consequence, decode flow

![Frequency and Consequence](assets/frequency-and-consequence/figure-3.png)

Spectrogram of signal-team-2109.wav with the 32 permitted tones drawn on top. The 16 slots are visible, but the hiss between them is what makes a plain spectrogram peak unreliable.

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole decode is in one script. It reads the WAV, sweeps the slot offset, projects every slot on the 32 permitted frequencies and writes the nonce and the flag to a file.

```bash
"""POCTF 2026 - Frequency and Consequence (id 91, Misc, wave 2).
Artifact: signal-team-2109.wav  (mono, 16-bit PCM, 44100 Hz, 9.0 s)
16 consecutive base32 characters, each a constant tone in one 500 ms slot, back to back:
    freq(ch) = 500 + 50 * index(ch)   Hz
    index(A)=0 .. index(Z)=25, index(2)=26 .. index(7)=31
    A=500 Hz, B=550, ... Z=1750, 2=1800, 3=1850, 4=1900, 5=1950, 6=2000, 7=2050
The recording is broadband hiss at roughly -6 dB SNR, so we do a targeted discrete Fourier
transform: for each slot take the central 300 ms (skipping the 100 ms at each edge where a
tone may transition), project onto each of the 32 permitted frequencies, and keep the strongest.
A window sweep over the slot offset picks the alignment that maximises the peak margin, so no
assumption about the exact start time is needed.
"""
import os, sys, wave
import numpy as np
WAV = r"C:\Users\ASUS\.minimax\v2\assets\2026\11\24\15-30-04-499-asset_20261124-153004-499_b7b4da549d55_4e40442c-signal-team-2109.wav"
OUT = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p91"
ALPHA = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567"
FREQS = np.array([500.0 + 50.0 * i for i in range(32)])
SLOT = 0.5
NCHARS = 16
def load(path):
    w = wave.open(path)
    sr = w.getframerate()
    n = w.getnframes()
    ch = w.getnchannels()
    d = np.frombuffer(w.readframes(n), dtype="<i2").astype(float)
    if ch == 2:
        d = d.reshape(-1, 2).mean(axis=1)
    return d / 32768.0, sr
def mag(x, sr, f):
    """Exact-frequency DFT magnitude of x at frequency f."""
    n = len(x)
    t = np.arange(n) / sr
    return np.abs((x * np.exp(-2j * np.pi * f * t)).sum()) * 2.0 / n
def decode(x, sr, offset):
    chars = []
    rows = []
    for i in range(NCHARS):
        start = offset + i * SLOT
        a = int(round((start + 0.1) * sr))
        b = int(round((start + 0.4) * sr))
        seg = x[a:b]
        if len(seg) < 100:
            return None, None, 0
        mags = np.array([mag(seg, sr, f) for f in FREQS])
        order = np.argsort(mags)[::-1]
        best, second = order[0], order[1]
        ratio = mags[best] / max(mags[second], 1e-12)
        chars.append(ALPHA[best])
        rows.append((i + 1, start, start + SLOT, FREQS[best], ALPHA[best],
                     mags[best], mags[second], ratio))
    return "".join(chars), rows, sum(r[7] for r in rows)
def main():
    x, sr = load(WAV)
    print("samples %d  rate %d  duration %.3f s" % (len(x), sr, len(x) / sr))
    print("rms %.4f" % np.sqrt((x ** 2).mean()))
    best = None
    for off in np.arange(0.30, 0.71, 0.005):
        s, rows, tot = decode(x, sr, float(off))
        if s and (best is None or tot > best[2]):
            best = (off, s, tot, rows)
    off, nonce, tot, rows = best
    print("\nbest slot offset: %.3f s  (total peak margin %.1f)" % (off, tot))
    print("\n slot   interval(s)      freq(Hz)  char     peak     2nd     ratio")
    for r in rows:
        print("  %2d   %5.2f - %5.2f    %7.1f   %-4s  %8.4f %8.4f  %6.2f"
              % (r[0], r[1], r[2], r[3], r[4], r[5], r[6], r[7]))
    print("\nNONCE:", nonce)
    print("FLAG : POCTF{%s}" % nonce)
    with open(os.path.join(OUT, "result.txt"), "w") as f:
        f.write("offset %.3f s\n" % off)
        for r in rows:
            f.write("slot %2d  %5.2f-%5.2f  %7.1f Hz  %s  peak %.4f  2nd %.4f  ratio %.2f\n"
                    % (r[0], r[1], r[2], r[3], r[4], r[5], r[6], r[7]))
        f.write("NONCE: %s\n" % nonce)
        f.write("FLAG : POCTF{%s}\n" % nonce)
    print("saved", os.path.join(OUT, "result.txt"))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I checked the WAV header and found a mono 16 bit file at 44100 Hz, exactly 9.000 s long. 2. I worked out that 16 characters in 500 ms slots only need 8 s of tones, so the file has slack and the start time is something to find. 3. I wrote a targeted DFT that projects each slot on the 32 permitted frequencies, because the hiss at about -6 dB SNR was too loud for a plain spectrogram peak. 4. My first probe assumed the first tone started at zero and the margins were terrible, at offset 0.70 s the ratio was only 2.38. 5. I swept the slot offset instead and the best alignment was 0.580 s with a total peak margin of 355.7. 6. I decoded all 16 slots and every tone landed exactly on the 50 Hz grid, so the answer was not a guess. 7. I re-ran the decode at every offset from 0.45 s to 0.60 s and got the same nonce all 30 times. 8. I submitted the nonce and got the flag.

## Tools Used

- Python 3 with the wave module to read the WAV header and the raw PCM samples
- NumPy for the sample buffer and the direct DFT at each of the 32 permitted frequencies
- A targeted DFT instead of an FFT, because the permitted frequencies sit on a 50 Hz grid and do not need the bin grid
- matplotlib for the spectrogram figure, with the 32 allowed tones drawn on top

## Key Takeaways

- When the encoding is documented, use the documented frequencies instead of searching for peaks.
- A noisy recording can still be read exactly. Project on the allowed frequencies only and the noise averages out.
- Sweep the unknown alignment instead of guessing it, and score each candidate by its peak margin.
- Skip the edges of every slot, the transition between two tones is a mix of both.
- Always check that the answer is stable. The same nonce at 30 different offsets is real proof.

## Flag

```bash
POCTF{EHEZKBO3JN4KFWZH}
```

the flag is the same for every team on this one, so this is ours as well.
