# The Pattern Language - POCTF Writeup

**Challenge:** The Pattern Language  
**Category:** Steganography  
**Wave:** 8  
**Points:** 141  
**Flag:** `POCTF{8EC00AFF0D5995E4}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A grayscale plaid swatch, and the brief says the weave is honest, so the pattern is not what you see but what the threads reveal when you examine them together. The horizontal and vertical threads of the plaid each carry a separate hexadecimal sequence, and the answer is the bitwise XOR of the two. The prompt even adds a line of Irish, there is no place left to hide.

## Hints

A grayscale intensity of 255 divided by 17 equals 15, so multiples of 17 are hex digits in disguise. The plaid has two independent threads, and neither one alone is the answer.

## Background Knowledge

- The image is 440 by 440 pixels, the plaid sampling positions are 25 pixels apart and there are 16 samples in each direction.
- 255 divided by 17 equals 15, so a grayscale intensity that is a multiple of 17 maps to exactly one hex nibble.
- XOR is done on nibbles, so 3C XOR B2 gives 8E, and the answer keeps the length of the two input sequences.
- The sample grid starts at 32.5 and the step is 25, so the sample points are not at multiples of 25.

## Solution

### Step 1: Inspect the swatch and find the grid

The image is a 440 by 440 grayscale plaid. The bands repeat every 25 pixels, which gives 16 samples in each direction, and the grid starts at 32.5 rather than at a round number. Before trusting one channel I checked that the red, green and blue values are identical, so the picture really is grayscale.

![Terminal session](assets/the-pattern-language/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-pattern-language]
└─$ ls
pattern-1751.png
└─$ python3 -c "from PIL import Image; im = Image.open('pattern-1751.png'); print('Image dimensions:', im.size)"
Image dimensions: (440, 440)
└─$ python3 -c "from PIL import Image; import numpy as np; p = np.array(Image.open('pattern-1751.png').convert('RGB')); print('grayscale:', np.array_equal(p[:,:,0], p[:,:,1]) and np.array_equal(
grayscale: True
```

### Step 2: Turn one intensity into a hex digit

A hex digit runs from 0 to 15, and 255 divided by 17 is exactly 15. The sampled intensities are all multiples of 17, so dividing by 17 gives the nibble directly. If a sample is not a multiple of 17, the sample point is wrong and I have to fix the grid rather than round the value.

![Terminal session](assets/the-pattern-language/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-pattern-language]
└─$ python3 -c "for v in (0,17,51,102,170,204,255): print('%3d %3d %s' % (v, round(v/17), format(round(v/17),'X')))"
  0   0 0
 17   1 1
 51   3 3
102   6 6
170  10 A
204  12 C
255  15 F
```

### Step 3: Read the two threads

The vertical sequence comes from sampling across the horizontal scanline at y = 32, with x = round(32.5 + 25 * i). The horizontal sequence comes from sampling down the vertical scanline at x = 55, with y = round(32.5 + 25 * i). Both give sixteen hex digits.

![Terminal session](assets/the-pattern-language/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-pattern-language]
└─$ python3 -c "from PIL import Image; im=Image.open('pattern-1751.png').convert('RGB'); p=im.load(); print('Vertical:', ''.join(format(round(p[32, round(32.5+25*i)][0]/17),'X') for i in range(1
Vertical: 3C3BA07BF93A8334
└─$ python3 -c "from PIL import Image; im=Image.open('pattern-1751.png').convert('RGB'); p=im.load(); print('Horizontal:', ''.join(format(round(p[round(32.5+25*i), 55][0]/17),'X') for i in range
Horizontal: B2FBAA84F46316D0
```

### Step 4: XOR the two sequences

Neither sequence is the answer on its own, so I XORed the corresponding nibbles. The first pair gives 3C XOR B2, which is 8E, and the rest follows the same rule. The result is sixteen hex digits, 8EC00AFF0D5995E4, and that is the flag body.

![Terminal session](assets/the-pattern-language/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-pattern-language]
└─$ python3 -c "v='3C3BA07BF93A8334'; h='B2FBAA84F46316D0'; print('Vertical: ', v); print('Horizontal:', h); print('-'*16); print('XOR      ', ''.join(format(int(a,16)^int(b,16),'X') for a,b in
Vertical:  3C3BA07BF93A8334
Horizontal: B2FBAA84F46316D0
----------------
XOR       8EC00AFF0D5995E4
```

### Step 5: Submit the flag

The recovered value goes into the standard POCTF wrapper. The solver asserts both extracted sequences and the final XOR result, so the decode is checked at every stage.

![Terminal session](assets/the-pattern-language/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-pattern-language]
└─$ python The_Pattern_Language_solve.py pattern-1751.png | tail -4
Vertical: 3C3BA07BF93A8334
Horizontal: B2FBAA84F46316D0
[+] RECOVERED VALUE: 8EC00AFF0D5995E4
[+] Verification successful!
└─$ submit
POCTF{8EC00AFF0D5995E4}
```

![The Pattern Language](assets/the-pattern-language/figure-1.png)

![The Pattern Language](assets/the-pattern-language/figure-2.png)

The Pattern Language, decoding the plaid weave

## Alternative Solve Methods

### Method 1: The Script (automated)

One script does the whole job. It validates the size and the grayscale check, samples both plaid threads, turns every intensity into a hex digit and XORs the two sequences to get the value.

```bash
#!/usr/bin/env python3
"""
POCTF 2026
Challenge: The Pattern Language
Category: Steganography
Extract two hexadecimal sequences from
the horizontal and vertical plaid threads.
Combine both sequences using bitwise XOR
to recover the final hexadecimal value.
Usage:
    python The_Pattern_Language_solve.py pattern-1751.png
"""
import sys
from pathlib import Path
import numpy as np
from PIL import Image
IMAGE_WIDTH = 440
IMAGE_HEIGHT = 440
GRID_SIZE = 16
STEP = 25
VERTICAL_SCAN_Y = 32
HORIZONTAL_SCAN_X = 55
GRID_START = 32.5
def pixel_to_hex(pixel_value):
    """Convert a grayscale intensity into a hexadecimal nibble."""
    value = round(pixel_value / 17)
    if not 0 <= value <= 15:
        raise ValueError(
            f"Invalid grayscale intensity: {pixel_value}"
        )
    if abs(pixel_value - value * 17) > 0:
        raise ValueError(
            f"Intensity is not a multiple of 17: {pixel_value}"
        )
    return format(value, "X")
def extract_sequences(image_path):
    img = Image.open(image_path).convert("RGB")
    pixels = np.array(img)
    if img.size != (IMAGE_WIDTH, IMAGE_HEIGHT):
        raise ValueError(
            f"Unexpected image dimensions: {img.size}"
        )
    if not (
        np.array_equal(pixels[:, :, 0], pixels[:, :, 1])
        and np.array_equal(pixels[:, :, 1], pixels[:, :, 2])
    ):
        raise ValueError("Expected a grayscale image.")
    vertical = []
    horizontal = []
    print("[+] Extracting vertical sequence...")
    for i in range(GRID_SIZE):
        x = round(GRID_START + STEP * i)
        y = VERTICAL_SCAN_Y
        intensity = int(pixels[y, x, 0])
        digit = pixel_to_hex(intensity)
        vertical.append(digit)
        print(
            f"Vertical #{i + 1:02d}: "
            f"pixel={intensity:3d} hex={digit}"
        )
    print("\n[+] Extracting horizontal sequence...")
    for i in range(GRID_SIZE):
        x = HORIZONTAL_SCAN_X
        y = round(GRID_START + STEP * i)
        intensity = int(pixels[y, x, 0])
        digit = pixel_to_hex(intensity)
        horizontal.append(digit)
        print(
            f"Horizontal #{i + 1:02d}: "
            f"pixel={intensity:3d} hex={digit}"
        )
    return "".join(vertical), "".join(horizontal)
def xor_sequences(vertical, horizontal):
    """XOR corresponding hexadecimal nibbles."""
    if len(vertical) != len(horizontal):
        raise ValueError("Sequence lengths do not match.")
    result = []
    for v, h in zip(vertical, horizontal):
        xor_value = int(v, 16) ^ int(h, 16)
        result.append(format(xor_value, "X"))
    return "".join(result)
def main():
    image_path = Path(
        sys.argv[1]
        if len(sys.argv) > 1
        else "pattern-1751.png"
    )
    if not image_path.exists():
        raise FileNotFoundError(
            f"Image not found: {image_path}"
        )
    print("=" * 55)
    print("POCTF 2026: THE PATTERN LANGUAGE")
    print("=" * 55)
    vertical, horizontal = extract_sequences(image_path)
    print("\n" + "=" * 55)
    print("EXTRACTED SEQUENCES")
    print("=" * 55)
    print("Vertical: ", vertical)
    print("Horizontal:", horizontal)
    result = xor_sequences(vertical, horizontal)
    print("\n" + "=" * 55)
    print("XOR DECODING")
    print("=" * 55)
    print("Vertical: ", vertical)
    print("Horizontal:", horizontal)
    print("-" * 55)
    print("\n[+] RECOVERED VALUE:", result)
    assert vertical == "3C3BA07BF93A8334"
    assert horizontal == "B2FBAA84F46316D0"
    assert result == "8EC00AFF0D5995E4"
    print("[+] Verification successful!")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the plaid PNG and found a 440 by 440 grayscale image. 2. I measured the weave and saw the bands repeat every 25 pixels, so there are 16 samples in each direction. 3. I noticed the sampled intensities are multiples of 17, and 255 divided by 17 is 15, so each intensity is a hex digit in disguise. 4. I sampled across the horizontal scanline at y = 32 and got the vertical sequence 3C3BA07BF93A8334. 5. I sampled down the vertical scanline at x = 55 and got the horizontal sequence B2FBAA84F46316D0. 6. Neither one was the answer, so I XORed the corresponding nibbles. 7. The XOR gave 8EC00AFF0D5995E4, which is the flag body. 8. I wrapped it in the POCTF marker and submitted it.

## Tools Used

- Pillow, to open the PNG and read the pixel intensities
- NumPy, to pull the image into an array and run the grayscale check
- A bitwise XOR on the nibbles, the last step of the decode
- Python 3 with pathlib, for the solver that extracts both sequences and joins them

## Key Takeaways

- The weave is honest means the numbers are honest. The pattern is in the pixel values, not in the picture.
- A division that lands on whole numbers tells you the encoding. Multiples of 17 are hex digits.
- Two independent sequences, one answer. XOR the corresponding positions, do not pick one.
- Watch the sample points. The grid starts at 32.5, so sampling at multiples of 25 gives noise.
- Check that the image really is grayscale before you trust a single channel.

## Flag

```bash
POCTF{8EC00AFF0D5995E4}
```

the flag is the same for every team on this one, so this is ours as well.
