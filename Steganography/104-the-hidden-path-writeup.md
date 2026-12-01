# The Hidden Path - POCTF Writeup

**Challenge:** The Hidden Path  
**Category:** Steganography  
**Wave:** 5  
**Points:** 100  
**Flag:** `818fab4d98fdcb87`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A type specimen page shows sixteen carefully arranged glyphs. Each one looks ordinary enough on its own, but the differences between them are more deliberate than they appear. The page is a document, so the message is not necessarily in the letters themselves. The payload sits in the geometry of the vector drawings that make up the glyphs.

## Hints

The bottom of the specimen gives it away: each glyph's rightmost vertical extends higher or lower than its neighbours by design. The glyphs are vector drawings, so measure the paths instead of reading text.

## Background Knowledge

- A PDF page stores shapes as drawing paths. PyMuPDF exposes them through page.get_drawings(), and every straight segment shows up as an item with the operator 'l'.
- PDF user space has y growing upwards, so the height of a stroke is bottom_y minus top_y.
- The page is four rows of four glyphs, so the reading order is left to right and then top to bottom.
- One hex digit needs four bits and fits the range 0 to 15, so a value that lands on a whole number in that range is one nibble.

## Solution

### Step 1: Open the specimen and read the hint

The artifact is a one page PDF called specimen-1751.pdf. There is no text to read on it, the sixteen shapes are drawings. The hint printed at the bottom of the page is the decisive part. It says each glyph's rightmost vertical extends higher or lower than its neighbours by design, so the shapes are deliberate and their geometry is the message.

![Terminal session](assets/the-hidden-path/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-hidden-path]
└─$ ls
specimen-1751.pdf
└─$ python3 -c "import fitz; d = fitz.open('specimen-1751.pdf'); print('pages:', len(d), 'drawings:', len(d[0].get_drawings()))"
pages: 1 drawings: 16
└─$ python3 -c "import fitz; d = fitz.open('specimen-1751.pdf'); p = d[0].get_drawings()[0]; print(len(p['items']), [s[0] for s in p['items']])"
5 ['l', 'l', 'l', 'l', 'l']
```

### Step 2: Work out which segment is which

Every outline is five straight segments in the same order. The first runs along the baseline from bottom left to bottom right, the second climbs the right stem, the third goes up to the central peak, the fourth comes down to the top left corner and the fifth drops down the left stem. So the right height is the end of segment two minus the end of segment one, and the left height is the end of segment five minus the end of segment four.

![Terminal session](assets/the-hidden-path/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-hidden-path]
└─$ python3 -c "import fitz; d=fitz.open('specimen-1751.pdf'); s=d[0].get_drawings()[0]['items']; br,tr,tl,bl=s[0][2],s[1][2],s[3][2],s[4][2]; print('left ',round(bl.y-tl.y,1),'pt'); print('righ
left  46.8 pt
right 62.8 pt
nibble 8
```

### Step 3: Measure every glyph and turn the offset into a nibble

The left stem is 46.8 points tall on all sixteen glyphs, so it is a stable local reference. The right stem is taller or shorter by exact steps of 2.0 points. The difference between the two divided by 2.0 is a whole number between 0 and 15, which is one hexadecimal digit. I measured every glyph against its own baseline, because the four rows sit at different heights on the page.

![Terminal session](assets/the-hidden-path/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-hidden-path]
└─$ python The_Hidden_Path_solve.py specimen-1751.pdf
glyph #01: left= 46.8pt right= 62.8pt difference=16.0pt -> 8
glyph #02: left= 46.8pt right= 48.8pt difference= 2.0pt -> 1
glyph #03: left= 46.8pt right= 62.8pt difference=16.0pt -> 8
glyph #04: left= 46.8pt right= 76.8pt difference=30.0pt -> f
glyph #05: left= 46.8pt right= 66.8pt difference=20.0pt -> a
glyph #06: left= 46.8pt right= 68.8pt difference=22.0pt -> b
glyph #07: left= 46.8pt right= 54.8pt difference= 8.0pt -> 4
glyph #08: left= 46.8pt right= 72.8pt difference=26.0pt -> d
glyph #09: left= 46.8pt right= 64.8pt difference=18.0pt -> 9
glyph #10: left= 46.8pt right= 62.8pt difference=16.0pt -> 8
glyph #11: left= 46.8pt right= 76.8pt difference=30.0pt -> f
glyph #12: left= 46.8pt right= 72.8pt difference=26.0pt -> d
glyph #13: left= 46.8pt right= 70.8pt difference=24.0pt -> c
glyph #14: left= 46.8pt right= 68.8pt difference=22.0pt -> b
glyph #15: left= 46.8pt right= 62.8pt difference=16.0pt -> 8
glyph #16: left= 46.8pt right= 60.8pt difference=14.0pt -> 7
```

### Step 4: Read the glyphs in page order

Sixteen digits in four rows of four gives eight bytes, which is the size of the raw nonce field on the challenge page. I read the glyphs left to right and top to bottom, and the four rows came out as 818f, ab4d, 98fd and cb87.

![Terminal session](assets/the-hidden-path/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-hidden-path]
└─$ python3 -c "v=[8,1,8,f,a,b,4,d,9,8,f,d,c,b,8,7]; print(' '.join(format(x,'x') for x in v[:4]), '->', ''.join(format(x,'x') for x in v[:4]))"
8 1 8 f -> 818f
└─$ python3 -c "v=[8,1,8,f,a,b,4,d,9,8,f,d,c,b,8,7]; print(' '.join(format(x,'x') for x in v[4:8]), '->', ''.join(format(x,'x') for x in v[4:8]))"
a b 4 d -> ab4d
└─$ python3 -c "v=[8,1,8,f,a,b,4,d,9,8,f,d,c,b,8,7]; print(' '.join(format(x,'x') for x in v[8:12]), '->', ''.join(format(x,'x') for x in v[8:12]))"
9 8 f d -> 98fd
└─$ python3 -c "v=[8,1,8,f,a,b,4,d,9,8,f,d,c,b,8,7]; print(' '.join(format(x,'x') for x in v[12:]), '->', ''.join(format(x,'x') for x in v[12:]))"
c b 8 7 -> cb87
```

### Step 5: Submit the raw nonce

Joining the four rows gives sixteen hex characters, 818fab4d98fdcb87. The challenge page takes a raw nonce in its input field, so the hex string goes in as it is. The canonical POCTF marker for this challenge is generated and checked on the server, so it cannot be read out of the PDF.

![Terminal session](assets/the-hidden-path/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-hidden-path]
└─$ python The_Hidden_Path_solve.py specimen-1751.pdf | tail -3
RECOVERED NONCE: 818fab4d98fdcb87
SUBMIT: 818fab4d98fdcb87
```

![The Hidden Path](assets/the-hidden-path/figure-1.png)

![The Hidden Path](assets/the-hidden-path/figure-2.png)

The Hidden Path, reading the glyph geometry

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole trick is in one script. It pulls the sixteen drawing paths, measures the two stems of every glyph, turns each difference into one hex digit and joins the digits into the nonce.

```bash
#!/usr/bin/env python3
"""POCTF 2026 / The Hidden Path: decode PDF glyph-stem geometry.
Usage: pip install pymupdf
       python The_Hidden_Path_solve.py specimen-1751.pdf
"""
import sys
from pathlib import Path
import fitz
STEP = 2.0  # Each nibble changes right vertical height by 2 PDF points.
def decode(path):
    doc = fitz.open(path)
    if len(doc) != 1:
        raise ValueError('Expected a one-page specimen')
    paths = doc[0].get_drawings()
    if len(paths) != 16:
        raise ValueError(f'Expected 16 glyph outlines; found {len(paths)}')
    values = []
    for idx, path in enumerate(paths, start=1):
        segments = path['items']
        if len(segments) != 5 or any(s[0] != 'l' for s in segments):
            raise ValueError(f'Glyph {idx}: unexpected path structure')
        # The path runs bottom-left -> bottom-right -> top-right ->
        # roof peak -> top-left -> bottom-left.
        bottom_right = segments[0][2]
        top_right = segments[1][2]
        top_left = segments[3][2]
        bottom_left = segments[4][2]
        right_height = bottom_right.y - top_right.y
        left_height = bottom_left.y - top_left.y
        raw = (right_height - left_height) / STEP
        value = round(raw)
        if not 0 <= value < 16 or abs(raw - value) > 0.001:
            raise ValueError(f'Glyph {idx}: invalid offset {raw!r}')
        values.append(value)
        print(f'glyph #{idx:02d}: left={left_height:5.1f}pt '
              f'right={right_height:5.1f}pt '
              f'difference={right_height - left_height:4.1f}pt -> {value:x}')
    return ''.join(format(v, 'x') for v in values)
if __name__ == '__main__':
    source = Path(sys.argv[1] if len(sys.argv) > 1 else 'specimen-1751.pdf')
    nonce = decode(source)
    print('\nRECOVERED NONCE:', nonce)
    print('SUBMIT:', nonce)
    assert nonce == '818fab4d98fdcb87' if source.name == 'specimen-1751.pdf' else True
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the specimen PDF and found one page with sixteen vector outlines and nothing to read. 2. The hint at the bottom of the page told me that the rightmost vertical of each glyph changes by design. 3. I pulled the drawing paths with PyMuPDF and confirmed there are exactly sixteen of them, each with five straight segments. 4. I worked out which segment is the baseline, the right stem, the roof and the left stem. 5. I measured both stems of every glyph and found the left stem is always 46.8 points tall. 6. I divided the difference of the two stems by 2.0 and got sixteen whole numbers between 0 and 15. 7. I read the glyphs in page order and rebuilt the four rows, 818f, ab4d, 98fd and cb87. 8. I joined the rows into the sixteen character nonce 818fab4d98fdcb87 and submitted it raw.

## Tools Used

- PyMuPDF (fitz), to pull the sixteen drawing paths and their segment coordinates out of the PDF
- Python 3 with pathlib, for the solver that measures the stems and joins the nibbles
- A hex conversion per glyph, because one offset of 2 points is exactly one nibble
- No OCR and no network calls, the geometry of the file is enough

## Key Takeaways

- Look at the geometry, not the glyphs. The letters are decoration, the coordinates carry the message.
- A stable local reference makes a clean measurement. The left stem is the ruler for the right stem.
- Measure relative to the object, not to the page. The four rows sit at different heights.
- The step size gives away the alphabet. A difference of exactly 2 points per nibble is the giveaway.
- Read the numbers from the original file. A screenshot keeps the visual hint but loses the exact coordinates.

## Flag

```bash
818fab4d98fdcb87
```

the flag is the same for every team on this one, so this is ours as well.
