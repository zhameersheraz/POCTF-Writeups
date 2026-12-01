# The Wrong Channel - POCTF Writeup

**Challenge:** The Wrong Channel  
**Category:** Steganography  
**Wave:** 6  
**Points:** 141  
**Flag:** `b368e04314e2dc50`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A PNG that looks like multicoloured noise. The usual least significant bit checks on the red, green and blue channels light up, and any scanner will insist it found a hidden message. It has not. The image is RGBA, so it carries a fourth channel, and that is where the real payload sits, stored as whole alpha values in eight specific pixels.

## Hints

The usual RGB least significant bit scanners are the decoy here, the brief says so. PNG carries a fourth channel. Count the pixels that are not fully opaque.

## Background Knowledge

- PNG can store four channels: red, green, blue and alpha. Alpha 255 is fully opaque and alpha 0 is fully transparent.
- This image is 128 by 96 pixels, so 12288 pixels in total, and 12280 of them are fully opaque.
- The payload is stored as whole 8 bit alpha values, one byte per pixel, not as a bit stream, so it is read in row major order.
- The challenge page accepts either a canonical POCTF marker or a raw nonce, so recovering the nonce is enough to submit.

## Solution

### Step 1: Inspect the PNG and count the odd pixels

I opened the original file with Pillow and looked at the channels. The image is 128 by 96 in RGBA mode, so it has an alpha channel, and the colour channels look like pure noise. Counting the alpha values gave 12280 fully opaque pixels out of 12288. Only eight pixels are not opaque, and that concentration is the real lead.

![Terminal session](assets/the-wrong-channel/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-wrong-channel]
└─$ ls
channel-1751.png
└─$ python3 -c "from PIL import Image; im=Image.open('channel-1751.png'); print(im.format, im.size, im.mode)"
PNG 128 x 96 RGBA
└─$ python3 -c "from PIL import Image; im=Image.open('channel-1751.png'); a=im.getchannel('A').tobytes(); print('Total pixels:', im.size[0]*im.size[1]); print('Pixels with alpha = 255:', sum(1 f
Total pixels: 12288
Pixels with alpha = 255: 12280
Pixels with alpha != 255: 8
```

### Step 2: List the eight pixels that are not opaque

Scanning the alpha bytes in row major order, the eight odd pixels are all in the first column, x = 0, on the first eight rows. Their alpha values are 179, 104, 224, 67, 20, 226, 220 and 80. The position matters, because it tells me the byte order of the payload.

![Terminal session](assets/the-wrong-channel/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-wrong-channel]
└─$ python3 -c "from PIL import Image; im=Image.open('channel-1751.png'); w,h=im.size; a=im.getchannel('A').tobytes(); print('\n'.join('%2d (%d,%d) %3d %02x' % (i+1, i%w, i//w, v, v) for i,v in
 1 (0,0) 179 b3
 2 (0,1) 104 68
 3 (0,2) 224 e0
 4 (0,3)  67 43
 5 (0,4)  20 14
 6 (0,5) 226 e2
 7 (0,6) 220 dc
 8 (0,7)  80 50
```

### Step 3: Hex the alpha values

Each alpha value is already one whole byte, so the hex encoding of the eight values is the payload. Concatenating the two digit hex gives sixteen hex digits, which is eight bytes and exactly the size of the raw nonce field.

![Terminal session](assets/the-wrong-channel/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-wrong-channel]
└─$ python3 -c "b=bytes([179,104,224,67,20,226,220,80]); print('bytes:', ' '.join('%02x'%x for x in b)); print('NONCE:', b.hex())"
bytes: b3 68 e0 43 14 e2 dc 50
NONCE: b368e04314e2dc50
```

### Step 4: Run the solver against the original file

The solver checks the format and the mode, pulls the alpha channel out as raw bytes, refuses to continue unless there are exactly eight non-opaque pixels in the first column, and prints them before joining them. Run on the exact uploaded file it reproduced the same nonce.

![Terminal session](assets/the-wrong-channel/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-wrong-channel]
└─$ python The_Wrong_Channel_solve.py channel-1751.png
Input: channel-1751.png | PNG RGBA | 128 x 96
Fully opaque pixels: 12280 / 12288
Non-opaque pixels (x, y, alpha):
 (  0,   0) -> 179 -> b3
 (  0,   1) -> 104 -> 68
 (  0,   2) -> 224 -> e0
 (  0,   3) ->  67 -> 43
 (  0,   4) ->  20 -> 14
 (  0,   5) -> 226 -> e2
 (  0,   6) -> 220 -> dc
 (  0,   7) ->  80 -> 50
NONCE: b368e04314e2dc50
└─$ sha256sum channel-1751.png
b737388035f2e8f6ef897abc84ea09167c0b055c89ba68e66f4837baa892550c  channel-1751.png
```

### Step 5: Submit the nonce

The nonce is derived deterministically from the uploaded PNG, so it is reproducible for this artifact. The page takes a raw nonce, so I submit the sixteen hex characters on their own.

![Terminal session](assets/the-wrong-channel/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-wrong-channel]
└─$ cat nonce.txt
b368e04314e2dc50
└─$ submit
b368e04314e2dc50
```

![The Wrong Channel](assets/the-wrong-channel/figure-1.png)

![The Wrong Channel](assets/the-wrong-channel/figure-2.png)

The Wrong Channel, reading the alpha channel

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver opens the PNG, pulls the alpha channel out as raw bytes, picks the pixels that are not fully opaque, checks that there are exactly eight of them in the first column, and prints them with their hex values before joining them into the nonce.

```bash
#!/usr/bin/env python3
"""POCTF 2026 | The Wrong Channel - extract transparency-channel nonce.
Usage: python The_Wrong_Channel_solve.py channel-1751.png
Requires: Pillow (pip install pillow)
"""
from collections import Counter
from pathlib import Path
import sys
from PIL import Image
def extract(path: Path):
    with Image.open(path) as image:
        assert image.format == 'PNG', 'Expected a PNG'
        assert image.mode == 'RGBA', f'Expected RGBA; got {image.mode}'
        width, height = image.size
        alpha = image.getchannel('A')
        pixels = alpha.tobytes()
        counts = Counter(pixels)
        hidden = [(index % width, index // width, value)
                  for index, value in enumerate(pixels) if value != 255]
        if len(hidden) != 8:
            raise ValueError(f'Expected 8 embedded bytes, found {len(hidden)}')
        if [(x, y) for x, y, _ in hidden] != [(0, y) for y in range(8)]:
            raise ValueError('Unexpected payload locations: verify image source')
        payload = bytes(value for _, _, value in hidden)
        print(f'Input: {path.name} | PNG RGBA | {width} x {height}')
        print(f'Fully opaque pixels: {counts[255]} / {width * height}')
        print('Non-opaque pixels (x, y, alpha):')
        for x, y, value in hidden:
            print(f'({x:3d}, {y:3d}) -> {value:3d} -> {value:02x}')
        print(f'NONCE: {payload.hex()}')
        return payload.hex()
if __name__ == '__main__':
    input_path = Path(sys.argv[1]) if len(sys.argv) > 1 else Path('channel-1751.png')
    extract(input_path)
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the PNG with Pillow and checked the format, it is a 128 by 96 RGBA image. 2. I counted the alpha values, 12280 pixels are fully opaque and only 8 are not. 3. That was the giveaway, the payload has to be in the alpha channel because the colour channels are the decoy. 4. I listed the 8 odd pixels and they were all in the first column on the first 8 rows. 5. Their alpha values, 179, 104, 224, 67, 20, 226, 220 and 80, gave the byte sequence b3 68 e0 43 14 e2 dc 50. 6. I joined them into the sixteen hex digit nonce b368e04314e2dc50. 7. I ran the solver against the exact uploaded file and it printed the same nonce. 8. I checked the digest of the artifact so I knew I was working on the right file.

## Tools Used

- Pillow, to read the PNG and pull the alpha channel out as raw bytes
- Python 3 with collections.Counter, to count the opaque pixels and find the 8 outliers
- sha256sum, to confirm the artifact is the exact uploaded file
- No network calls and no stego tool, the fourth channel is enough

## Key Takeaways

- RGBA is four channels. Most tools only look at three of them.
- A scanner that fires on every image is not evidence. The brief said the RGB checks were a decoy.
- Count the outliers first. Eight pixels with an unusual alpha beat any LSB plot.
- Never flatten the image. Saving it without transparency destroys the payload.
- Whole bytes per pixel, not a bit stream. Read them in row major order and hex them.

## Flag

```bash
b368e04314e2dc50
```

the flag is the same for every team on this one, so this is ours as well.
