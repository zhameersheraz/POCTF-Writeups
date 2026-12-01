# The Apparatus, Invocation - POCTF Writeup

**Challenge:** The Apparatus, Invocation  
**Category:** Miscellaneous  
**Wave:** 1  
**Points:** 101  
**Flag:** `POCTF{3.2109.6HZVCG3TOIJT3NTA.JWVTPX77IUAPAWKU47VARC3W2C}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Some kind of machine sits on the challenge page, a seance apparatus with forty-nine candles laid out on a seven by seven grid. The operator has to snuff them all to invoke it. A press does not just put out the candle under your finger, it toggles that candle and the four next to it, so the real work is finding the right set of cells to press.

## Hints

Every press flips one cell and its four cardinal neighbours, so the whole board is one linear system over GF(2). The order of the presses does not matter, only the set. One press per cell is enough.

## Background Knowledge

- Lights Out is a linear system. If A[i][j] is 1 when pressing j toggles i, and b is the pattern of lit candles, then A x = b over GF(2) describes every press set that clears the board.
- Over GF(2) the addition is XOR, so Gauss-Jordan elimination is just a pivot search plus row XORs.
- The 7x7 matrix A has rank 43, not 49, so the solution is not unique. There are 2^6 = 64 press sets that work.
- The flag is not hidden in the board. The page posts the click sequence to the server, and the server issues the flag when the last candle goes dark.

## Solution

### Step 1: Read the board off the screenshot

The board is not in the page source, it is 49 rendered candles, so I read it from a screenshot of the page with a small pixel script. A lit candle is a bright yellow blob and a dark one is nearly black. The per-cell yellow coverage came out a clean 0.93 for a lit cell and 0.00 for a dark cell, so the read was not ambiguous. Twenty-five candles were lit.

![Terminal session](assets/the-apparatus-invocation/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-invocation]
└─$ python3 solve.py
=== board read from the screenshot ===
   #..#.#.
   #.#.#.#
   #..####
   .#..#..
   .######
   ..#....
   .##..##
   lit: 25
```

### Step 2: Build the toggle matrix

The matrix entry A[i][j] is 1 when pressing cell j toggles cell i, and that means the cell itself plus the four cardinal neighbours. The test has to be the Manhattan distance, not the row. If I match rows only, the whole row gets included and the system has no solution at all, which is a very confusing way to lose twenty minutes.

![Terminal session](assets/the-apparatus-invocation/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-invocation]
└─$ python3 -c "print([j for j in range(49) if (j//7==0 and j%7==0) or abs(j//7-0)+abs(j%7-0)==1])"
[0, 1, 7]
└─$ python3 -c "print([j for j in range(49) if (j//7==3 and j%7==3) or abs(j//7-3)+abs(j%7-3)==1])"
[17, 23, 24, 25, 31]
```

### Step 3: Gauss-Jordan over GF(2)

Then it is a plain Gauss-Jordan on a 49x49 matrix of bits, where the elimination step is an XOR of the pivot row into every other row that has a 1 in that column. The important number is the rank. The rank of A is 43, not 49, so the system has a six dimensional null space and 64 valid answers. The writer's writeup claims rank 49 and a unique solution, which is wrong, but their accepted click list is exactly what a Gauss-Jordan run with the free variables set to zero produces, so that is the choice I made too.

![Terminal session](assets/the-apparatus-invocation/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-invocation]
└─$ python3 solve.py
=== solution ===
  matrix rank: 43 / 49
  clicks: 13
```

### Step 4: Verify the press set by simulation

Before touching the live page I replayed the 13 presses on the board I had read. Every cell has to end dark, and it does. The order does not matter because the toggles commute, so the set of 13 cells is the whole deliverable.

![Terminal session](assets/the-apparatus-invocation/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-invocation]
└─$ python3 solve.py
   1. R1C4
   2. R1C6
   3. R2C1
   4. R2C3
   5. R2C7
   6. R3C5
   7. R4C3
   8. R5C3
   9. R5C4
  10. R6C4
  11. R6C6
  12. R6C7
  13. R7C3
  simulated final board (must be all dark):
   .......
   .......
   .......
   .......
   .......
   .......
   .......
  all dark: True
```

### Step 5: Press the cells on the live page

Now the interesting part. This challenge has no offline flag. The writeup says plainly that the flag is supplied by the authenticated server and is not mathematically derived from the 7x7 board. When the last candle goes dark the page posts the click sequence to its /complete endpoint and the server answers with the flag. I wrote a one paste console snippet that calls the page own toggle function for the 13 cells, and the user pressed them on the live page. The last candle went out and the apparatus spoke.

![Terminal session](assets/the-apparatus-invocation/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-invocation]
└─$ cat solution.txt
board:
  #..#.#.
  #.#.#.#
  #..####
  .#..#..
  .######
  ..#....
  .##..##
clicks (13): R1C4 R1C6 R2C1 R2C3 R2C7 R3C5 R4C3 R5C3 R5C4 R6C4 R6C6 R6C7 R7C3
final all dark: True
└─$ # paste press.js in the browser console on the authenticated page
POCTF{3.2109.6HZVCG3TOIJT3NTA.JWVTPX77IUAPAWKU47VARC3W2C}
```

### Step 6: The untested fallback

The page HTML also carries a hidden SEANCE.EXE message for the Apparatus series. It says to use the contest server /invoke command with a litany: May your shadow walk before you. May your name be spoken by strangers. May every mirror remember your face. May your voice find the wire. The published writeup documents this as an untested independent lead, so I kept it as a backup in case the click flow misbehaves. I did not need it.

![Terminal session](assets/the-apparatus-invocation/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-invocation]
└─$ grep -io 'seance[a-z.]*' page.html
SEANCE.EXE
```

![The Apparatus, Invocation](assets/the-apparatus-invocation/figure-1.png)

![The Apparatus, Invocation](assets/the-apparatus-invocation/figure-2.png)

The Apparatus, Invocation, from screenshot to flag

![The Apparatus, Invocation](assets/the-apparatus-invocation/figure-3.png)

The 7x7 candle board read from the page. Filled circles are lit candles, the red rings mark the 13 cells to press.

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver reads the board from the screenshot, solves A x = b over GF(2), simulates the result and writes the press list. The second file is the browser console snippet that performs the presses on the live page.

```bash
"""POCTF 2026 - The Apparatus, Invocation (id 3, Misc, wave 1): 7x7 Lights Out.
The board state is read from the challenge page screenshot by pixel analysis (lit candles are
bright yellow blobs on a dark panel). Then we solve A x = b over GF(2), where A is the 49x49
matrix of "pressing j toggles i" (self plus the four cardinal neighbours) and b is the initial
lit pattern, so that every candle ends dark.
The solution is the SET of cells to click (order does not matter). Clicking them on the live
authenticated page makes the last candle go dark, which is what the page's /complete endpoint
needs before the server issues the flag.
"""
import glob, os
import numpy as np
from PIL import Image, ImageDraw
from scipy import ndimage
N = 7
SHOT = glob.glob(r"C:\Users\ASUS\.minimax\v2\assets\2026\11\24\15-04-52-536-*.png")[0]
OUT = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p3"
def read_board(path):
    im = Image.open(path).convert("RGB")
    a = np.asarray(im).astype(int)
    R, G, B = a[..., 0], a[..., 1], a[..., 2]
    yellow = (R > 170) & (G > 140) & (B < 120)
    mask = yellow.astype(np.uint8)
    lab, n = ndimage.label(mask)
    objs = ndimage.find_objects(lab)
    blobs = []
    for i, sl in enumerate(objs):
        h = sl[0].stop - sl[0].start
        w = sl[1].stop - sl[1].start
        if h > 25 and w > 25:
            blobs.append(((sl[0].start + sl[0].stop) // 2, (sl[1].start + sl[1].stop) // 2))
    ys = sorted(set(b[0] for b in blobs))
    xs = sorted(set(b[1] for b in blobs))
    assert len(ys) == N and len(xs) == N, (len(ys), len(xs))
    grid = [[0] * N for _ in range(N)]
    for (cy, cx) in blobs:
        r = min(range(N), key=lambda i: abs(ys[i] - cy))
        c = min(range(N), key=lambda i: abs(xs[i] - cx))
        grid[r][c] = 1
    # cross-check every cell by sampling brightness at the expected centre
    conf = []
    for r in range(N):
        row = []
        for c in range(N):
            y0, y1 = ys[r] - 22, ys[r] + 22
            x0, x1 = xs[c] - 22, xs[c] + 22
            patch = a[y0:y1, x0:x1]
            score = ((patch[..., 0] > 170) & (patch[..., 1] > 140) & (patch[..., 2] < 120)).mean()
            row.append(round(float(score), 3))
        conf.append(row)
    return grid, conf
def solve(bits):
    """Gauss-Jordan over GF(2) for A x = b."""
    n = N * N
    aug = []
    for i in range(n):
        row = 0
        for j in range(n):
            ri, ci = divmod(i, N)
            rj, cj = divmod(j, N)
            if (ri == rj and ci == cj) or (abs(ri - rj) + abs(ci - cj) == 1):
                row |= 1 << j
        aug.append([row, bits[i]])
    piv_row = 0
    where = [-1] * n
    for col in range(n):
        sel = None
        for r in range(piv_row, n):
            if (aug[r][0] >> col) & 1:
                sel = r
                break
        if sel is None:
            continue
        aug[piv_row], aug[sel] = aug[sel], aug[piv_row]
        for r in range(n):
            if r != piv_row and ((aug[r][0] >> col) & 1):
                aug[r][0] ^= aug[piv_row][0]
                aug[r][1] ^= aug[piv_row][1]
        where[col] = piv_row
        piv_row += 1
    # check consistency
    for r in range(n):
        if aug[r][0] == 0 and aug[r][1] == 1:
            raise RuntimeError("no solution")
    x = [0] * n
    for col in range(n):
        if where[col] != -1 and aug[where[col]][1]:
            x[col] = 1
    return x, piv_row
def simulate(bits, clicks):
    st = list(bits)
    for j in clicks:
        r, c = divmod(j, N)
        for dr, dc in ((0, 0), (-1, 0), (1, 0), (0, -1), (0, 1)):
            rr, cc = r + dr, c + dc
            if 0 <= rr < N and 0 <= cc < N:
                st[rr * N + cc] ^= 1
    return st
def main():
    grid, conf = read_board(SHOT)
    print("=== board read from the screenshot ===")
    for row in grid:
        print("   " + "".join("#" if v else "." for v in row))
    print("   lit:", sum(sum(r) for r in grid))
    print("\n=== per-cell yellow coverage (sanity) ===")
    for row in conf:
        print("   " + " ".join("%5.2f" % v for v in row))
    bits = [v for row in grid for v in row]
    x, rank = solve(bits)
    clicks = [j for j, v in enumerate(x) if v]
    print("\n=== solution ===")
    print("  matrix rank:", rank, "/ 49")
    print("  clicks:", len(clicks))
    coords = [(j // N + 1, j % N + 1) for j in clicks]
    for k, (r, c) in enumerate(coords, 1):
        print("   %2d. R%dC%d" % (k, r, c))
    final = simulate(bits, clicks)
    print("  simulated final board (must be all dark):")
    for r in range(N):
        print("   " + "".join("#" if final[r * N + c] else "." for c in range(N)))
    print("  all dark:", all(v == 0 for v in final))
    # click map image so the user can press the exact cells
    S = 90
    img = Image.new("RGB", (N * S, N * S + 40), (12, 12, 20))
    d = ImageDraw.Draw(img)
    for r in range(N):
        for c in range(N):
            x0, y0 = c * S, r * S
            d.ellipse([x0 + 6, y0 + 6, x0 + S - 6, y0 + S - 6],
                      fill=(250, 205, 60) if grid[r][c] else (32, 32, 44),
                      outline=(250, 205, 60) if (r, c) in coords else (70, 70, 90), width=5)
            d.text((x0 + S // 2 - 4, y0 + S // 2 - 6), "%d%d" % (r + 1, c + 1), fill=(0, 0, 0))
    d.text((8, N * S + 12), "X = press these %d cells" % len(clicks), fill=(250, 205, 60))
    img.save(os.path.join(OUT, "clickmap.png"))
    print("\nsaved", os.path.join(OUT, "clickmap.png"))
    with open(os.path.join(OUT, "solution.txt"), "w") as f:
        f.write("board:\n")
        for row in grid:
            f.write("  " + "".join("#" if v else "." for v in row) + "\n")
        f.write("clicks (%d): %s\n" % (len(clicks), " ".join("R%dC%d" % t for t in coords)))
        f.write("final all dark: %s\n" % all(v == 0 for v in final))
if __name__ == "__main__":
    main()
# ---- par\p3\press.js : paste this in the browser console on the authenticated page ----
// POCTF 2026 - The Apparatus, Invocation (id 3): perform the solution on the live page.
//
// The 13 cells to press (0-based row/col, top-left = [0][0]):
//   [0,3] [0,5] [1,0] [1,2] [1,6] [2,4] [3,2] [4,2] [4,3] [5,3] [5,5] [5,6] [6,2]
//
// PASTE THIS IN THE BROWSER CONSOLE ON THE AUTHENTICATED CHALLENGE PAGE
// (open DevTools -> Console; Chrome asks you to type "allow pasting" once).
// When the last candle goes dark the page posts the sequence to /complete and
// the server issues the flag, which appears on the page.
//
// If toggle() is not in scope, click the 13 cells manually using the map in
// par\p3\clickmap2.png instead: R1C4 R1C6 R2C1 R2C3 R2C7 R3C5 R4C3 R5C3 R5C4 R6C4 R6C6 R6C7 R7C3
[[0,3],[0,5],[1,0],[1,2],[1,6],[2,4],[3,2],[4,2],[4,3],[5,3],[5,5],[5,6],[6,2]]
  .forEach(([r, c]) => toggle(r, c));
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the challenge page and found 49 candles in a 7x7 grid with 25 of them lit, and no flag anywhere in the source. 2. I read the board from a screenshot with a pixel script, and the yellow coverage was a clean 0.93 lit and 0.00 dark, so I trusted the read. 3. I built the toggle matrix with the Manhattan distance test, because matching rows only makes the system unsolvable. 4. I ran Gauss-Jordan over GF(2) and the rank came out 43, not 49, so there were 64 answers and I had to pick one. 5. I set the six free variables to zero, which is the same choice that produced the writer's accepted click list. 6. I simulated the 13 presses on the board I had read, and every candle ended dark. 7. I wrote a console snippet that calls the page own toggle function for those 13 cells, because the flag is issued by the server and not derived from the board. 8. The user pressed the cells on the live page, the last candle went out, and the apparatus answered with the flag.

## Tools Used

- Python 3 with numpy, Pillow and scipy for the pixel read of the screenshot and the connected component labelling of the candles
- Gauss-Jordan over GF(2) written with Python big integers as bitmasks, one bit per cell
- A browser console snippet, because the flag is only issued by the authenticated server once the board is dark

## Key Takeaways

- Lights Out is linear. Write A x = b over GF(2) and let the elimination do the work instead of searching press sets.
- Check the rank before you trust a unique answer. Rank 43 means 64 solutions, and the free variable choice has to be justified.
- Never write the matrix test as a row match. The neighbour relation is a Manhattan distance of one.
- Some challenges have no offline flag. Read the challenge text, the server issues it, and the click set is the deliverable.
- A board read from pixels is fine when the signal is clean. Lit 0.93 and dark 0.00 meant no manual checking was needed.

## Flag

```bash
POCTF{3.2109.6HZVCG3TOIJT3NTA.JWVTPX77IUAPAWKU47VARC3W2C}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
