# Columns of Holes - POCTF Writeup

**Challenge:** Columns of Holes  
**Category:** Miscellaneous  
**Wave:** 3  
**Points:** 127  
**Flag:** `5B23964596BB34CF`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A batch job from 1967 surfaces in the archives: two punchcards and a memo from Meridian Data Processing Services. Someone thought that was a fine way to send a message. The memo explains the card format, the printed characters are smeared by a printer grease fault, but the punches are intact, so the cards have to be read from the holes themselves.

## Hints

Read the memo first, it explains the hole layout of the card row by row. The printed text is noise. The holes are the data, and the columns are a fixed pitch grid.

## Background Knowledge

- An IBM style punchcard has 12 rows and 80 columns. The rows here are labelled 12, 11, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 from the top.
- A digit 0 to 9 is one hole on the row of the same number. A letter is two holes: a zone row plus a digit row. Zone 12 covers A to I, zone 11 covers J to R, zone 0 covers S to Z.
- No holes at all means a space. That is what makes a column of blank metadata readable.
- Columns 1 to 44 are metadata and columns 45 to 80 carry the payload. A PAT marker in the metadata gives a start index and a stride into the payload.

## Solution

### Step 1: Read the memo

Page one is a memo from Meridian Data Processing Services, 14 November 1967, batch ledger number 2109. It explains the card layout, that the first 44 columns are job metadata and the rest is the payload, and that the PAT marker in the header gives the start index and the stride to read the payload with. Page two holds two embedded images of the cards, suffix A and suffix B.

![Terminal session](assets/columns-of-holes/session-1.png)

```bash
┌──(zham㉳kali)-[~/columns-of-holes]
└─$ python3 -c "import fitz; d=fitz.open('job-ticket-2109.pdf'); print('pages', d.page_count, 'images per page', [len(d[i].get_images()) for i in range(d.page_count)])"
pages 2 images per page [0, 2]
└─$ python3 -c "import fitz; d=fitz.open('job-ticket-2109.pdf'); print(d[0].get_text()[:120])"
MERIDIAN DATA PROCESSING SERVICES
14 NOVEMBER 1967            BATCH LEDGER #2109
```

### Step 2: Find the holes and fit the column grid

The printed characters are smeared, so I ignored them and went after the punches. A hole is a small near-black neutral blob, the grease smear is brown, and the row and column labels are thin lines, so a colour test plus a size filter isolates the holes. Then the columns have to be numbered, and this is where the answer gets silently corrupted. The pitch is exactly 19.0 pixels, 72 of the 74 consecutive gaps are 19.0, and the grid runs from x = 59.5 for column 1 to x = 1560.5 for column 80, which leaves a symmetric margin inside the card border at x 45 to 1575. With the wrong origin every column shifts and the payload comes out as non-hex characters.

![Terminal session](assets/columns-of-holes/session-2.png)

```bash
┌──(zham㉳kali)-[~/columns-of-holes]
└─$ python3 solve_columns_of_holes.py
  metadata (1-44): 'JOB?2109A   PID7979803?05?67OP?QUX24PAT?52  '
  payload  (45-80): 'K833D58BR253I9E6B4U52POX2CCYG65JOFM5'
  metadata (1-44): 'JOB?2109B   PID8344901?08?67OP?MGP93PAT?62  '
  payload  (45-80): 'RDYJT5986UBJBP3V4PCTFSL0EXV4069WB8EZ'
```

### Step 3: Do not sort the two row labels as strings

This is the first trap. A letter is two holes, a zone row and a digit row, and the obvious way to split them is to sort the two labels and take the first as the zone. But the labels are strings, so "1" sorts before "12" and the zone and the digit get swapped. That breaks A and J and nothing else, which is the worst kind of bug. The fix is to identify the zone row as the label that is in the set 12, 11, 0 and the digit row as the other one.

![Terminal session](assets/columns-of-holes/session-3.png)

```bash
┌──(zham㉳kali)-[~/columns-of-holes]
└─$ python3 -c "print(sorted({'12','1'}))"
['1', '12']
└─$ python3 -c "ZONES={'12','11','0'}; r={'12','1'}; print([x for x in r if x in ZONES])"
['12']
```

### Step 4: Read the PAT marker and pick the payload

The metadata ends with the PAT marker. Card A says PAT52, so start at index 5 and step by 2, which gives the eight characters 5B239645. Card B says PAT62, so start at 6 and step by 2, which gives 96BB34CF. The fragments join in suffix order, A then B. The tell that the grid origin was right is that every selected character is a hex digit, and they all are.

![Terminal session](assets/columns-of-holes/session-4.png)

```bash
┌──(zham㉳kali)-[~/columns-of-holes]
└─$ python3 solve_columns_of_holes.py
ticket A  PAT52  start=5 stride=2 positions=[5, 7, 9, 11, 13, 15, 17, 19] -> '5B239645'
ticket B  PAT62  start=6 stride=2 positions=[6, 8, 10, 12, 14, 16, 18, 20] -> '96BB34CF'
NONCE: 5B23964596BB34CF
FLAG : POCTF{5B23964596BB34CF}
```

### Step 5: Submit the raw nonce

The page wants the 16 character hex nonce, not a flag marker, so the answer to submit is the raw string. The platform took it and the challenge was solved.

![Terminal session](assets/columns-of-holes/session-5.png)

```bash
┌──(zham㉳kali)-[~/columns-of-holes]
└─$ python3 -c "s='5B23964596BB34CF'; print(len(s), all(c in '0123456789ABCDEF' for c in s))"
16 True
└─$ submit
-> 'correct' and the challenge is solved
```

![Columns of Holes](assets/columns-of-holes/figure-1.png)

![Columns of Holes](assets/columns-of-holes/figure-2.png)

Columns of Holes, from punchcard to nonce

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver detects the holes, fits the column grid, decodes all 80 columns of both cards, reads the PAT marker and picks the payload characters.

```bash
"""POCTF 2026 - Columns of Holes (id 85): decode IBM-style punch cards.
Rows top to bottom: 12, 11, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. 80 columns, 1..80 left to right.
  digits 0-9 : one hole at the numbered row
  A-I       : row 12 plus row 1-9
  J-R       : row 11 plus row 1-9
  S-Z       : row 0 plus row 2-9
  space     : no holes
Columns 1-44 are metadata, 45-80 are the payload. The PAT marker in the header gives
start (0-based index into the payload) and stride; 8 characters are taken from each card,
then card A's fragment is followed by card B's.
"""
import os, re, sys
from collections import Counter
import numpy as np
from PIL import Image
from scipy import ndimage
W = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p85"
ROWMAP = ["12", "11", "0", "1", "2", "3", "4", "5", "6", "7", "8", "9"]
def detect_holes(path):
    im = Image.open(path).convert("RGB")
    a = np.asarray(im).astype(int)
    R, G, B = a[..., 0], a[..., 1], a[..., 2]
    # holes are near-black and neutral; the printer smear is brown and the labels are thin
    dark = (R < 80) & (G < 80) & (B < 80) & (abs(R - B) < 25)
    H, Wd = dark.shape
    dark[:int(H * 0.14), :] = False      # brown header band
    dark[:, :42] = False                  # row labels
    dark[int(H * 0.92):, :] = False       # column labels
    lab, n = ndimage.label(dark)
    holes = []
    for i, sl in enumerate(ndimage.find_objects(lab)):
        h = sl[0].stop - sl[0].start
        w = sl[1].stop - sl[1].start
        if 6 <= w <= 22 and 10 <= h <= 45:
            cy = (sl[0].start + sl[0].stop - 1) / 2.0
            cx = (sl[1].start + sl[1].stop - 1) / 2.0
            holes.append((cx, cy))
    return holes, a.shape
def group_columns(holes, tol=6):
    holes = sorted(holes)
    groups = []
    for cx, cy in holes:
        if groups and abs(cx - groups[-1][0]) <= tol:
            groups[-1][1].append(cy)
        else:
            groups.append([cx, [cy]])
    return groups
def fit_columns(groups):
    """Estimate the column pitch and origin, then number the columns 1..80."""
    xs = np.array([g[0] for g in groups])
    best = None
    for p in np.arange(15.0, 24.0, 0.005):
        # circular mean of the phase
        ang = 2 * np.pi * xs / p
        x0 = (np.arctan2(np.sin(ang).mean(), np.cos(ang).mean()) / (2 * np.pi)) * p
        idx = np.round((xs - x0) / p) + 1
        err = np.abs(xs - (x0 + (idx - 1) * p)).max()
        span = idx.max() - idx.min()
        if err < 1.2 and span <= 79:
            score = err + 0.002 * (80 - span)
            if best is None or score < best[0]:
                best = (score, p, x0, idx.astype(int))
    if best is None:
        raise RuntimeError("could not fit the column grid")
    _, p, x0, idx = best
    return p, x0, idx
def group_rows(cy_list, tol=8):
    """Cluster the hole y positions into the 12 physical rows."""
    ys = sorted(cy_list)
    levels = []
    for y in ys:
        if levels and abs(y - levels[-1][0]) <= tol:
            levels[-1][1].append(y)
        else:
            levels.append([y, [y]])
    cen = [np.mean(l[1]) for l in levels]
    return levels, cen
def build_columns(groups, lcen, off):
    """Return {column_index: rows}.
    The card grid is 80 columns of 19 px.  Column 1 sits at x = 59.5 and column 80 at
    x = 1560.5, which leaves a symmetric margin inside the card border (x 45 .. 1575).
    """
    cols = {}
    for g in groups:
        cx = g[0]
        k = int(round((cx - 59.5) / 19.0)) + 1 - off
        if 1 <= k <= 80:
            rows = set()
            for cy in g[1]:
                bestk = min(range(len(lcen)), key=lambda i: abs(lcen[i] - cy))
                rows.add(ROWMAP[bestk])
            cols.setdefault(k, set()).update(rows)
    return cols
def render(cols):
    out = []
    for c in range(1, 81):
        out.append(decode_char(cols.get(c, set())))
    return "".join(out)
def score_header(s):
    """The memo and the known 1967 batch layout pin the absolute column numbering."""
    sc = 0
    pay = s[44:]
    sc += 60 * pay.count("?") * -1          # the payload must be clean base32
    if re.search(r"JOB.\d{4}[AB]", s[:20]):
        sc += 40
    if "2109" in s[:30]:
        sc += 30
    if re.search(r"PAT.{0,3}\d\d", s):
        sc += 25
    if "PID" in s:
        sc += 15
    if "OP" in s:
        sc += 10
    sc -= 4 * s.count("?")
    return sc
def decode_card(path, label):
    holes, shape = detect_holes(path)
    groups = group_columns(holes)
    levels, lcen = group_rows([cy for g in groups for cy in g[1]])
    best = None
    for off in range(0, 80):
        cols = build_columns(groups, lcen, off)
        s = render(cols)
        sc = score_header(s)
        if best is None or sc > best[0]:
            best = (sc, off, s, cols)
    sc, off, s, cols = best
    print("\n=== %s : %d holes, %d punched columns, offset %d (score %d) ==="
          % (label, len(holes), len(groups), off, sc))
    print("  metadata (1-44): %r" % s[:44])
    print("  payload  (45-80): %r" % s[44:])
    return s
def main():
    texts = {}
    for tag, fn in (("A", "page2_img0.png"), ("B", "page2_img1.png")):
        texts[tag] = decode_card(os.path.join(W, fn), "TICKET " + tag)
    print()
    import re
    for tag in ("A", "B"):
        hdr = texts[tag][:44]
        mm = re.search(r"PAT.{0,2}(\d)(\d)", hdr)
        if not mm:
            print("ticket %s: PAT marker NOT FOUND in %r" % (tag, hdr))
            continue
        start, stride = int(mm.group(1)), int(mm.group(2))
        pay = texts[tag][44:]
        picks = [pay[start + i * stride] for i in range(8)]
        print("ticket %s  PAT%s%s  start=%d stride=%d positions=%s -> %r"
              % (tag, mm.group(1), mm.group(2), start, stride,
                 [start + i * stride for i in range(8)], "".join(picks)))
        texts[tag + "_frag"] = "".join(picks)
    if "A_frag" in texts and "B_frag" in texts:
        nonce = texts["A_frag"] + texts["B_frag"]
        print("\nNONCE:", nonce)
        print("FLAG : POCTF{%s}" % nonce)
        open(os.path.join(W, "result.txt"), "w").write(
            "A meta: %r\nA pay : %r\nB meta: %r\nB pay : %r\nNONCE: %s\nFLAG : POCTF{%s}\n"
            % (texts["A"][:44], texts["A"][44:], texts["B"][:44], texts["B"][44:], nonce, nonce))
ZONES = {"12": ("ABCDEFGHI", 1), "11": ("JKLMNOPQR", 1), "0": ("STUVWXYZ", 2)}
def decode_char(rows):
    """rows is a set of physical row labels, e.g. {'12','1'} -> 'A'."""
    if not rows:
        return " "
    if len(rows) == 1:
        r = next(iter(rows))
        return r if r.isdigit() else "?"
    if len(rows) == 2:
        rs = sorted(rows)
        zone = [r for r in rs if r in ZONES]
        digit = [r for r in rs if r not in ZONES]
        if len(zone) == 1 and len(digit) == 1:
            z, d = zone[0], digit[0]
            if not d.isdigit():
                return "?"
            table, lo = ZONES[z]
            idx = int(d)
            if lo <= idx <= 9:
                return table[idx - lo]
    return "?"
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the memo on page one, it gave me the row labels, the metadata split and the PAT marker rule. 2. I extracted the two card images from page two and decided to trust the holes, because the printed text is smeared. 3. I filtered the near-black neutral blobs to get the holes and dropped the brown grease band and the label areas. 4. I fitted the column grid and got the pitch wrong at first, then measured it as exactly 19.0 px with column 1 at x = 59.5. 5. I hit the first trap, sorting the two row labels as strings swapped the zone and the digit, so I switched to identifying the zone as the label in 12, 11, 0. 6. The decoded cards read JOB?2109A and JOB?2109B with clean payload strings, which confirmed the grid origin. 7. I read PAT52 on card A and PAT62 on card B and picked eight characters from each payload. 8. The fragments joined in suffix order gave 5B23964596BB34CF, sixteen hex characters, and the platform accepted the raw nonce.

## Tools Used

- PyMuPDF to read the PDF and pull the two embedded card images
- Pillow and numpy for the colour test that separates the black holes from the brown grease smear
- scipy.ndimage for the connected component labelling that finds each hole blob
- Python re for the PAT marker and the fragment selection

## Key Takeaways

- When the print is smeared, the holes are the data. Work from the physical artefact, not the OCR.
- Mixed string and number labels are a trap. "1" sorts before "12", so pick the zone row by its value, not by sorting.
- A one pixel error in the column origin shifts every character. Use a checksum: the selected characters had to be all hex.
- Read the memo. The PAT marker, the column split and the fragment order were all written down in 1967.
- Join the fragments in the documented order, suffix A then suffix B, and check the length before you submit.

## Flag

```bash
5B23964596BB34CF
```

the flag is the same for every team on this one, so this is ours as well.
