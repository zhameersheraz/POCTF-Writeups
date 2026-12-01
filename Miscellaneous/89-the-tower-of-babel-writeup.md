# The Tower of Babel - POCTF Writeup

**Challenge:** The Tower of Babel  
**Category:** Miscellaneous  
**Wave:** 6  
**Points:** 141  
**Flag:** `6ac446b3891f970c`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Someone went to extraordinary lengths to make a simple message hard to read. What I got is a fragment of text in a language I do not recognise, wrapped inside another language I do not recognise, wrapped inside another one. The reference sheet that came with it describes five operations, four base N encodings and one transposition, and the order has to be worked out from the character set at each stage.

## Hints

Start peeling from the outside and let the character set of each layer tell you which alphabet comes next. One of the five operations is not an encoding at all, it moves characters around.

## Background Knowledge

- A base N encoding treats the whole input as one big integer in base N and writes it back out with an alphabet of N symbols.
- Converting back means taking the digits as one big-endian integer and writing the minimal big-endian byte string. A block oriented decoder such as b85decode does not do that and will not work here.
- A column transposition writes the text across a grid of a fixed width and reads it out column by column, so undoing it is a matter of putting the columns back in place.
- Padding is added when the text does not fill the grid, and the padding character only shows up in its real place after the transposition has been undone.

## Solution

### Step 1: Read the reference sheet

The artifact is a 1960s style reference sheet plus one wrapped message of 399 characters. The sheet describes five operations and it does not number them in the order they were applied. It says to work the order out from the character set at each stage, and that is exactly what works. Peeling from the outside in the order is base 7, base 85, undo a transposition, base 58, base 3.

![Terminal session](assets/the-tower-of-babel/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-tower-of-babel]
└─$ python3 solve.py
wrapped length: 399
charset: ['A', 'E', 'I', 'O', 'U', 'X', 'Y']
```

### Step 2: Layer 1, base 7 with the alphabet AEIOUYX

The outer message uses seven distinct symbols, so it is base 7, and the custom alphabet is AEIOUYX. Converting it gives 140 bytes of printable ASCII, and the bytes contain braces, backticks and angle brackets, which is the giveaway for the next layer.

![Terminal session](assets/the-tower-of-babel/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-tower-of-babel]
└─$ python3 solve.py
layer 1: base 7 (AEIOUYX) -> bytes
  -> 140 bytes: b'B^Uf4MCp*962Mt6XIC>T98p*Y8lwY(ji$rvRygf^nkAqjSrEX-Ah2ykD%a@lJlsMEx>yu;pP<vFjnk3uyV)Yn2*QZ@5{;V1tq4K`jIPH!KCPp4gCjg>J%7Ojpy(0T6zh$XpKglxtfajy'
```

### Step 3: Layer 2, base 85 with the RFC 1924 alphabet

The next layer uses the RFC 1924 base 85 alphabet, 85 symbols from 0 to 9, then the letters, then the punctuation. It decodes to 112 characters. The interesting detail is that this string contains three 0 characters, and base 58 has no 0 in it at all, so those zeros can only be padding from the transposition that comes next.

![Terminal session](assets/the-tower-of-babel/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-tower-of-babel]
└─$ python3 solve.py
layer 2: base 85 (RFC 1924) -> bytes
  -> 112 bytes: b'YQeog5YgZYp9B6Fn6bcHxy6qVwdA3bG3FwWTeYuMD5t1ZgH7xztGUdzyznHA8vTu9yMizxGawWrJFRf0WBxf6qfBSVtQC4Q0HkQNPPkK3ar311x0'
```

### Step 4: Layer 3, undo the width 7 transposition

The transposition writes the text across a grid seven columns wide and reads it down the columns, so to undo it I put each column back into its place, with original at row times 7 plus column. The height is 112 divided by 7, so 16 rows. And here is the trap that costs you the whole challenge if you get it wrong: the padding zeros have to be stripped after the transposition is undone, never before. Before undoing it the zeros are scattered through the middle of the string, and stripping them there removes real characters. After the reconstruction all three zeros sit together at the very end, and only then can they be removed. What is left is 109 characters, all of them valid Bitcoin base 58.

![Terminal session](assets/the-tower-of-babel/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-tower-of-babel]
└─$ python3 solve.py
layer 3: undo width-7 transposition, then strip the '0' padding
  reconstructed: 112 chars, trailing zeros: 3
  -> 109 chars: 'Y6Fx9WHQbwzyBkecWtMxQoHTGifNgxeUz6P5yYdxqPY6uzGfkgqMyaBKZVDzwS3Yw5nWVapdtHrtr9A1AJQ3B3Z8FC16bgvR41FGHTfQxn37u'
```

### Step 5: Layers 4 and 5, base 58 then base 3

Base 58 with the Bitcoin alphabet, the one without 0, O, I or l, gives 80 bytes and those 80 bytes are all the digits 0, 1 and 2, so the last layer is base 3. Base 3 of that gives 16 bytes of ASCII, which is the nonce.

![Terminal session](assets/the-tower-of-babel/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-tower-of-babel]
└─$ python3 solve.py
layer 4: base 58 -> bytes
  -> 80 bytes: b'11101211120102111021210112111211200111020110101101012002211222220011121111121110'
layer 5: base 3 -> bytes
  -> 16 bytes: b'6ac446b3891f970c'
NONCE: 6ac446b3891f970c
FLAG : POCTF{6ac446b3891f970c}
```

### Step 6: Round trip check and submit

The nonce is 16 lowercase hex characters and the page wants it raw. Before submitting I encoded it forward through all five operations again and compared it with the wrapped message, and it is identical, so every layer was peeled the right way round. The platform accepted the raw nonce.

![Terminal session](assets/the-tower-of-babel/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-tower-of-babel]
└─$ python3 solve.py
round-trip check (encode forward and compare with the wrapped message):
  identical: True
└─$ submit
-> 'correct' and the challenge is solved
```

![The Tower of Babel](assets/the-tower-of-babel/figure-1.png)

![The Tower of Babel](assets/the-tower-of-babel/figure-2.png)

The Tower of Babel, peeling five layers from the outside in

![The Tower of Babel](assets/the-tower-of-babel/figure-3.png)

The size of the message at every layer: 399 characters, then 140 bytes, 112 characters, 109 characters, 80 ternary digits and 16 bytes of ASCII.

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver peels the five layers in order, asserts the alphabet of every layer as it goes, and then encodes the nonce forward again to prove the round trip.

```bash
"""POCTF 2026 - The Tower of Babel (id 89, Misc, wave 6).
Artifact: babel-2109.txt - a reference sheet plus one wrapped message.
The nonce (16 lowercase hex chars) was passed through five operations:
  1. base 3 over the digits 012
  2. base 58 over the Bitcoin alphabet
  3. a width-7 column transposition (write across rows, read down columns), last row padded
     on the right with '0'
  4. whole-integer base 85 over the RFC 1924 alphabet
  5. base 7 over the custom alphabet AEIOUYX
so the wrapped message is peeled in the reverse order: base 7, base 85, undo the
transposition, base 58, base 3.
Every integer encoding treats the input bytes as one big-endian integer and converts back to
the minimal big-endian byte representation (NOT a block-oriented b85decode).
"""
import os, re, sys
SRC = r"C:\Users\ASUS\.minimax\v2\assets\2026\11\24\17-20-44-186-asset_20261124-172044-186_8062ddf44b35_3dccefb6-babel-2109.txt"
OUT = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p89"
os.makedirs(OUT, exist_ok=True)
B7 = "AEIOUYX"
B58 = "123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz"
B85 = ("0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
       "!#$%&()*+-;<=>?@^_`{|}~")
assert len(B7) == 7 and len(B58) == 58 and len(B85) == 85
def bN_decode(s, alphabet):
    n = 0
    for ch in s:
        n = n * len(alphabet) + alphabet.index(ch)
    b = n.to_bytes((n.bit_length() + 7) // 8, "big") if n else b""
    return b
def bN_encode(raw, alphabet):
    if isinstance(raw, str):
        raw = raw.encode("ascii")
    n = int.from_bytes(raw, "big")
    base = len(alphabet)
    out = ""
    while n:
        n, r = divmod(n, base)
        out = alphabet[r] + out
    return out or alphabet[0]
def undo_transposition(t, width=7):
    """transposed = read columns of a width-7 grid; invert it."""
    if len(t) % width:
        raise ValueError("transposed length %d is not a multiple of %d" % (len(t), width))
    height = len(t) // width
    out = [""] * len(t)
    for col in range(width):
        chunk = t[col * height:(col + 1) * height]
        for row, ch in enumerate(chunk):
            out[row * width + col] = ch
    return "".join(out)
def apply_transposition(s, width=7):
    height = (len(s) + width - 1) // width
    padded = s.ljust(height * width, "0")
    grid = [padded[i * width:(i + 1) * width] for i in range(height)]
    return "".join(grid[r][c] for c in range(width) for r in range(height))
def main():
    raw = open(SRC, encoding="utf8").read()
    m = re.search(r"Wrapped message:\s*\n([A-Z0-9\n\r]+)", raw)
    wrapped = "".join(m.group(1).split())
    print("wrapped length:", len(wrapped))
    print("charset:", sorted(set(wrapped)))
    assert set(wrapped) <= set(B7), "outermost layer is not the AEIOUYX alphabet"
    print("\nlayer 1: base 7 (AEIOUYX) -> bytes")
    l1 = bN_decode(wrapped, B7)
    print("  ->", len(l1), "bytes:", repr(l1[:160]))
    assert all(32 <= c < 127 for c in l1), "layer 1 is not printable"
    print("\nlayer 2: base 85 (RFC 1924) -> bytes")
    l2 = bN_decode(l1.decode("ascii"), B85)
    print("  ->", len(l2), "bytes:", repr(l2[:160]))
    l2s = l2.decode("ascii")
    print("\nlayer 3: undo width-7 transposition, then strip the '0' padding")
    l3 = undo_transposition(l2s)
    print("  reconstructed:", len(l3), "chars, trailing zeros:", len(l3) - len(l3.rstrip("0")))
    l3 = l3.rstrip("0")
    print("  ->", len(l3), "chars:", repr(l3))
    assert set(l3) <= set(B58), "layer 3 is not the Bitcoin base58 alphabet"
    print("\nlayer 4: base 58 -> bytes")
    l4 = bN_decode(l3, B58)
    print("  ->", len(l4), "bytes:", repr(l4))
    assert set(l4.decode("ascii")) <= set("012")
    print("\nlayer 5: base 3 -> bytes")
    l5 = bN_decode(l4.decode("ascii"), "012")
    print("  ->", len(l5), "bytes:", repr(l5))
    nonce = l5.decode("ascii")
    print("\nNONCE:", nonce)
    print("FLAG : POCTF{%s}" % nonce)
    assert re.fullmatch(r"[0-9a-f]{16}", nonce), "nonce is not 16 lowercase hex chars"
    print("\nround-trip check (encode forward and compare with the wrapped message):")
    t = bN_encode(nonce.encode(), "012")
    t = bN_encode(t, B58)
    t = apply_transposition(t, 7)
    t = bN_encode(t.encode(), B85)
    t = bN_encode(t.encode(), B7)
    print("  identical:", t == wrapped)
    with open(os.path.join(OUT, "result.txt"), "w", encoding="utf8") as f:
        f.write("wrapped: %s\n" % wrapped)
        f.write("l1 base7  (%d bytes): %s\n" % (len(l1), l1.decode()))
        f.write("l2 base85 (%d bytes): %s\n" % (len(l2), l2s))
        f.write("l3 transposed back (%d chars): %s\n" % (len(l3), l3))
        f.write("l4 base58 (%d bytes): %s\n" % (len(l4), l4.decode()))
        f.write("NONCE: %s\n" % nonce)
        f.write("round trip identical: %s\n" % (t == wrapped))
    print("saved", os.path.join(OUT, "result.txt"))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the reference sheet, it listed five operations but not the order they were applied in. 2. The wrapped message was 399 characters using exactly seven symbols, so the outer layer had to be base 7 with the alphabet AEIOUYX. 3. That gave 140 printable bytes full of braces, backticks and angle brackets, which pointed at the next alphabet. 4. The next layer was base 85 over the RFC 1924 alphabet and it produced 112 characters with three 0 characters in it. 5. Base 58 has no 0, so those zeros had to be transposition padding, and that fixed the order of the layers. 6. I undid the width 7 transposition and nearly lost the padding the first time because I stripped the zeros before the reconstruction, then saw that after the reconstruction all three zeros sit together at the end. 7. Base 58 then base 3 gave 16 bytes of ASCII, which was the nonce. 8. I encoded the nonce forward through all five layers again and it reproduced the wrapped message byte for byte, so I submitted the raw nonce.

## Tools Used

- Python for the big integer arithmetic, one int.from_bytes and one to_bytes per layer
- Python re to pull the wrapped message out of the reference sheet
- Assertions on the alphabet of every layer, so a wrong order fails loudly instead of producing garbage

## Key Takeaways

- Let the data tell you the order. The character set of a layer is the strongest hint you get.
- One big integer per layer. A block oriented decoder will produce bytes that look plausible and are wrong.
- Padding is only recognisable after the layer above it is removed. Strip it last, never first.
- An impossible character is a clue. The three 0 characters in a base 85 layer meant the transposition underneath.
- Always round trip. Encoding the answer forward again is the cheapest proof that you peeled in the right order.

## Flag

```bash
6ac446b3891f970c
```

the flag is the same for every team on this one, so this is ours as well.
