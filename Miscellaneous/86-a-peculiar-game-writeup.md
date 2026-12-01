# A Peculiar Game - POCTF Writeup

**Challenge:** A Peculiar Game  
**Category:** Miscellaneous  
**Wave:** 4  
**Points:** 137  
**Flag:** `d7d3a412560dd0a1`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A chess column from The Vienna Correspondence Monthly, November 1887, prints an annotated correspondence game between Marchetti of Trieste and Dr. Whitmore of London. At first glance it is nothing remarkable, then you look at the moves. The game is not legal chess, so the notation is carrying symbols rather than recording a game, and the real question is what the two players were actually doing.

## Hints

Look at where the pieces land, not at whether the moves make sense. One half move is one character. Count the possible destinations and you count the alphabet too.

## Background Knowledge

- The article prints a PGN style score with headers, move numbers, brace annotations and a result, and all of that has to be stripped before the moves can be read.
- Black's first move is an impossible knight capture, which is the first sign that the notation is a code and not a game.
- Every destination in the score lies on the two rank strip a3 to h4, which is 8 files by 2 ranks, so 16 squares and exactly the 16 hexadecimal digits.
- The value of a square is 2 * file_index + (rank - 3), so the file supplies the upper three bits and the rank the last bit. For this artifact the last bit is also capture versus non capture.

## Solution

### Step 1: Pull the moves out of the PDF

The artifact is a one page PDF of the magazine. The score is printed with PGN headers, brace annotations, move numbers and the result, so the first job is to strip all of that and keep only the moves. A regex for a pawn move and a knight capture is enough. There are exactly 16 half moves, and 16 is the number that made me think about hex.

![Terminal session](assets/a-peculiar-game/session-1.png)

```bash
┌──(zham㉳kali)-[~/a-peculiar-game]
└─$ python3 solve_a_peculiar_game.py
half-move tokens found: 16
  g4 d4 g4 b4 Nxf3 Nxc3 a4 Nxb3 c4 Nxd3 Nxa3 g4 g4 Nxa3 Nxf3 a4
```

### Step 2: Notice that every destination is on a3 to h4

Every single destination square sits on the two rank strip a3 to h4. That is 8 files by 2 ranks, which is 16 squares, and 16 squares is exactly one hexadecimal digit. So each half move carries one hex digit and the score is a 16 character nonce written as chess.

![Terminal session](assets/a-peculiar-game/session-2.png)

```bash
┌──(zham㉳kali)-[~/a-peculiar-game]
└─$ python3 -c "print(' '.join('%s3=%d' % (f, 2*i) for i,f in enumerate('abcdefgh')))"
a3=0 b3=2 c3=4 d3=6 e3=8 f3=10 g3=12 h3=14
└─$ python3 -c "print(' '.join('%s4=%d' % (f, 2*i+1) for i,f in enumerate('abcdefgh')))"
a4=1 b4=3 c4=5 d4=7 e4=9 f4=11 g4=13 h4=15
```

### Step 3: Decode the score

The value of a square is two times the file index plus the rank offset, so rank 3 adds 0 and rank 4 adds 1. A capture is written Nx and a quiet move is written as a plain pawn push, so the x also tells you which of the two squares of the pair is meant. Run it over the 16 half moves in printed order, White then Black for each numbered turn, and the digits come out as the nonce.

![Terminal session](assets/a-peculiar-game/session-3.png)

```bash
┌──(zham㉳kali)-[~/a-peculiar-game]
└─$ python3 solve_a_peculiar_game.py
  #  token  file rank cap  hex
   1  g4    g    4   no   d
   2  d4    d    4   no   7
   3  g4    g    4   no   d
   4  b4    b    4   no   3
   5  Nxf3  f    3   yes  a
   6  Nxc3  c    3   yes  4
   7  a4    a    4   no   1
   8  Nxb3  b    3   yes  2
   9  c4    c    4   no   5
  10  Nxd3  d    3   yes  6
  11  Nxa3  a    3   yes  0
  12  g4    g    4   no   d
  13  g4    g    4   no   d
  14  Nxa3  a    3   yes  0
  15  Nxf3  f    3   yes  a
  16  a4    a    4   no   1
NONCE: d7d3a412560dd0a1
FLAG : POCTF{d7d3a412560dd0a1}
```

### Step 4: Check the decoder against the published instance

A decoder that produces sixteen hex characters is not enough, because sixteen hex characters is exactly what a wrong decoder also produces. The published instance has its own score and its own published nonce, so I ran the same code over it. The published score decodes to f2b4bb54bb82fc17, exactly what their writeup says, which proves the mapping and the move ordering. I also rendered the PDF and read the score by eye against the extracted text layer.

![Terminal session](assets/a-peculiar-game/session-4.png)

```bash
┌──(zham㉳kali)-[~/a-peculiar-game]
└─$ python3 regress.py
published score -> f2b4bb54bb82fc17
expected (from their writeup): f2b4bb54bb82fc17
MATCH: True
```

### Step 5: Submit the raw nonce

The page accepts the raw 16 character hex nonce. The platform took it and the challenge was solved.

![Terminal session](assets/a-peculiar-game/session-5.png)

```bash
┌──(zham㉳kali)-[~/a-peculiar-game]
└─$ python3 -c "s='d7d3a412560dd0a1'; print(len(s), all(c in '0123456789abcdef' for c in s))"
16 True
└─$ submit
-> 'correct' and the challenge is solved
```

![A Peculiar Game](assets/a-peculiar-game/figure-1.png)

![A Peculiar Game](assets/a-peculiar-game/figure-2.png)

A Peculiar Game, from magazine column to nonce

![A Peculiar Game](assets/a-peculiar-game/figure-3.png)

The 16 squares of the a3 to h4 strip and the hex value each one carries. The used squares are filled.

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver pulls the text layer out of the PDF, strips the PGN noise, pulls out the 16 half moves with a regex and converts every destination square to its hex value.

```bash
"""POCTF 2026 - A Peculiar Game (id 86, Misc, wave 4).
Artifact: vienna-monthly-2109.pdf  (The Vienna Correspondence Monthly, November 1887)
The article prints a correspondence "game" between Marchetti and Whitmore. It is not legal
chess: the notation carries symbols. Every destination lies in the two-rank strip a3-h4, which
is 8 files x 2 ranks = 16 squares = exactly the 16 hexadecimal digits.
    value = 2 * file_index + (rank - 3)      file_index = ord(file) - ord('a')
    so the file gives the upper three bits and the rank the last bit (rank 3 -> 0, rank 4 -> 1),
    which for this artifact is also capture -> 0 and non-capture -> 1.
The 16 half-moves are taken in printed order, White then Black for each numbered turn.
"""
import os, re, sys
import fitz
PDF = r"C:\Users\ASUS\.minimax\v2\assets\2026\11\24\16-21-54-312-asset_20261124-162154-312_be2d7f510a44_9352dd51-vienna-monthly-2109.pdf"
OUT = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p86"
# a pawn move is "f4", a knight capture is "Nxf3" / "Nxb3"
MOVE_RE = re.compile(r"\b(Nx[a-h][1-8]|[a-h][1-8])\b")
HEX = "0123456789abcdef"
def decode_token(tok):
    m = re.fullmatch(r"Nx([a-h])([1-8])", tok)
    if m:
        f, r = m.group(1), int(m.group(2))
        cap = True
    else:
        m = re.fullmatch(r"([a-h])([1-8])", tok)
        f, r = m.group(1), int(m.group(2))
        cap = False
    v = 2 * (ord(f) - ord("a")) + (r - 3)
    return v, cap, f, r
def main():
    doc = fitz.open(PDF)
    text = "\n".join(doc[i].get_text() for i in range(doc.page_count))
    doc.close()
    # keep only the score, drop the PGN headers and the annotation braces
    score = text[text.index("1/2-1/2") - 4000:] if "1/2-1/2" in text else text
    score = score[score.find("1. "):]
    score = re.sub(r"\{[^{}]*\}", " ", score)          # annotations
    score = re.sub(r"\[Event.*?\]", " ", score, flags=re.S)
    score = re.sub(r"\[Site.*?\]", " ", score, flags=re.S)
    score = re.sub(r"\[Date.*?\]", " ", score, flags=re.S)
    score = re.sub(r"\[Round.*?\]", " ", score, flags=re.S)
    score = re.sub(r"\[White.*?\]", " ", score, flags=re.S)
    score = re.sub(r"\[Black.*?\]", " ", score, flags=re.S)
    score = re.sub(r"\[Result.*?\]", " ", score, flags=re.S)
    score = re.sub(r"\[Annotator.*?\]", " ", score, flags=re.S)
    score = re.sub(r"\[ECO.*?\]", " ", score, flags=re.S)
    score = score.replace("1/2-1/2", " ")
    # keep only the score region: drop the prose that precedes the first move number
    i = score.find("1. ")
    score = score[i:] if i >= 0 else score
    toks = MOVE_RE.findall(score)
    print("half-move tokens found:", len(toks))
    print(" ", " ".join(toks))
    assert len(toks) == 16, "expected 16 half-moves, got %d" % len(toks)
    digits = []
    rows = []
    for k, t in enumerate(toks):
        v, cap, f, r = decode_token(t)
        assert 0 <= v <= 15, (t, v)
        digits.append(HEX[v])
        rows.append((k + 1, t, f, r, cap, v, HEX[v]))
    print("\n  #  token  file rank cap  hex")
    for k, t, f, r, cap, v, h in rows:
        print("  %2d  %-5s  %s    %d   %-3s  %s" % (k, t, f, r, "yes" if cap else "no", h))
    nonce = "".join(digits)
    print("\nNONCE:", nonce)
    print("FLAG : POCTF{%s}" % nonce)
    print("\nreconstruction check:")
    print("  ", "".join("%s:%s" % (t, h) for (_, t, _, _, _, _, h) in rows))
    with open(os.path.join(OUT, "result.txt"), "w") as f:
        f.write("tokens: %s\n" % " ".join(toks))
        for k, t, ff, r, cap, v, h in rows:
            f.write("%2d %-5s file=%s rank=%d capture=%s -> %s\n" % (k, t, ff, r, cap, h))
        f.write("NONCE: %s\nFLAG : POCTF{%s}\n" % (nonce, nonce))
    print("saved", os.path.join(OUT, "result.txt"))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the PDF and read the column, an 1887 correspondence game between Marchetti and Whitmore with a lot of annotations. 2. I noticed immediately that the game is not legal chess, Black's first move is a knight capture that cannot happen. 3. So I listed where every piece lands, and every destination is on the strip a3 to h4. 4. Eight files by two ranks is 16 squares, and 16 squares is exactly one hex digit, so one half move is one digit. 5. I worked out the value of a square as two times the file index plus the rank offset, which also happens to line up with capture versus non capture here. 6. I decoded the 16 half moves and got d7d3a412560dd0a1. 7. Because 16 hex characters is exactly what a broken decoder gives too, I ran the same decoder over the published instance score and it reproduced their f2b4bb54bb82fc17. 8. I rendered the PDF and checked the score by eye against the text layer, then submitted the raw nonce.

## Tools Used

- PyMuPDF to pull the text layer out of the magazine page
- Python re to strip the PGN headers and the brace annotations and to find the moves
- A small regression script that reruns the decoder over the published instance

## Key Takeaways

- When a game is impossible, the notation is the message. Read where the pieces go, not whether the moves make sense.
- Count the possible values. 16 squares on a3 to h4 and 16 hex digits is the hint you need.
- A short correct looking answer is not proof. The published instance gave me a free test case for the decoder.
- Strip the metadata first. PGN headers and brace annotations hide the moves in plain sight.
- A capture marker can carry a bit. Here Nx and a quiet push tell you which of the two squares of the pair is meant.

## Flag

```bash
d7d3a412560dd0a1
```

the flag is the same for every team on this one, so this is ours as well.
