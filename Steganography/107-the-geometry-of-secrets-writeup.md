# The Geometry of Secrets - POCTF Writeup

**Challenge:** The Geometry of Secrets  
**Category:** Steganography  
**Wave:** 7  
**Points:** 140  
**Flag:** `C8F87797197E23E8`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A Wavefront OBJ file made by Marchetti Modeling Suite. It looks like a small decorative construction of vertices and faces and nothing more. The file holds more than a model of three dimensional space, because the message is encoded in the coordinates of the first sixteen vertices. Each of those vertices carries four bits, three signs and one magnitude, so sixteen vertices carry sixteen hex digits.

## Hints

Only the first sixteen vertices carry data, everything after the comment is reference geometry. Each vertex has three signs and one magnitude. That is four bits, which is one hex digit.

## Background Knowledge

- An OBJ file stores vertices on lines that start with v, followed by the x, y and z coordinates, and then faces that reference the vertex numbers.
- The 16 data vertices use coordinate magnitudes of 0.5 or 1.0, the 8 reference vertices after the comment use magnitude 2.0.
- A positive coordinate is a 1 and a negative coordinate is a 0, so the three signs give three bits.
- The magnitude is the fourth bit, absolute value 1.0 is 1 and absolute value 0.5 is 0.

## Solution

### Step 1: Read the OBJ file and find the boundary

The artifact is piece.obj. The vertex records are the interesting part, and the comment tells me where they stop being useful. The first sixteen vertices have coordinates of 0.5 or 1.0, then the file marks the reference geometry, and the eight vertices after that use magnitude 2.0. The face records only reference vertices 17 to 24, so the two groups are separate.

![Terminal session](assets/the-geometry-of-secrets/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-geometry-of-secrets]
└─$ ls
piece.obj
└─$ grep '^v ' piece.obj | head -16
v 0.5000 0.5000 -0.5000
v 0.5000 -0.5000 -0.5000
v 1.0000 1.0000 1.0000
v 0.5000 -0.5000 -0.5000
v -1.0000 1.0000 1.0000
v -1.0000 1.0000 1.0000
v 1.0000 -1.0000 -1.0000
v -1.0000 1.0000 1.0000
v -1.0000 -1.0000 -1.0000
v 1.0000 -1.0000 -1.0000
v -1.0000 1.0000 1.0000
v 0.5000 0.5000 0.5000
v -0.5000 -0.5000 0.5000
v -1.0000 -1.0000 1.0000
v 0.5000 0.5000 0.5000
v 0.5000 -0.5000 -0.5000
└─$ grep '^v ' piece.obj | wc -l
24
└─$ grep '#' piece.obj
# reference geometry follows
```

### Step 2: Work out the bit order

Each data vertex is one four bit value. The first three bits are the signs of X, Y and Z, positive is 1 and negative is 0. The fourth bit is the magnitude, absolute value 1.0 is 1 and absolute value 0.5 is 0. All three coordinates of a data vertex share the same magnitude, so I can read that bit from any one of them.

![Terminal session](assets/the-geometry-of-secrets/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-geometry-of-secrets]
└─$ python3 -c "def bits(x,y,z): return ''.join('1' if v>0 else '0' for v in (x,y,z)) + ('1' if abs(x)==1.0 else '0'); print('v 0.5000 0.5000 -0.5000 ->', bits(0.5,0.5,-0.5), '->', format(int(bi
v 0.5000 0.5000 -0.5000 -> 1100 -> C
v 1.0000 1.0000 1.0000 -> 1111 -> F
```

### Step 3: Decode all sixteen data vertices

I applied the same rule to every data vertex and kept the original file order, because the order is part of the encoding. Every vertex gives one hex digit, and the solver prints the coordinates, the four bits and the digit for each of the sixteen.

![Terminal session](assets/the-geometry-of-secrets/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-geometry-of-secrets]
└─$ python3 solve.py
[+] Decoding data vertices
01. ( 0.5,  0.5, -0.5) => 1100 => C
02. ( 0.5, -0.5, -0.5) => 1000 => 8
03. ( 1.0,  1.0,  1.0) => 1111 => F
04. ( 0.5, -0.5, -0.5) => 1000 => 8
05. (-1.0,  1.0,  1.0) => 0111 => 7
06. (-1.0,  1.0,  1.0) => 0111 => 7
07. ( 1.0, -1.0, -1.0) => 1001 => 9
08. (-1.0,  1.0,  1.0) => 0111 => 7
09. (-1.0, -1.0, -1.0) => 0001 => 1
10. ( 1.0, -1.0, -1.0) => 1001 => 9
11. (-1.0,  1.0,  1.0) => 0111 => 7
12. ( 0.5,  0.5,  0.5) => 1110 => E
13. (-0.5, -0.5,  0.5) => 0010 => 2
14. (-1.0, -1.0,  1.0) => 0011 => 3
15. ( 0.5,  0.5,  0.5) => 1110 => E
16. ( 0.5, -0.5, -0.5) => 1000 => 8
[+] Recovered value: C8F87797197E23E8
[+] Value matches the accepted challenge submission.
```

### Step 4: Join the hex digits

Sixteen digits in file order give the sixteen character value. There is no text string anywhere in the file, the message was always the coordinates.

![Terminal session](assets/the-geometry-of-secrets/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-geometry-of-secrets]
└─$ python3 -c "h=['C','8','F','8','7','7','9','7','1','9','7','E','2','3','E','8']; print(' '.join(h)); print(''.join(h))"
C 8 F 8 7 7 9 7 1 9 7 E 2 3 E 8
C8F87797197E23E8
```

### Step 5: Submit the raw value

This challenge accepts the raw sixteen character hex value directly, it does not need to be wrapped in POCTF. I entered it as it is and the challenge website answered Correct.

![Terminal session](assets/the-geometry-of-secrets/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-geometry-of-secrets]
└─$ submit
C8F87797197E23E8
-> 'correct' and the challenge is solved
```

![The Geometry of Secrets](assets/the-geometry-of-secrets/figure-1.png)

![The Geometry of Secrets](assets/the-geometry-of-secrets/figure-2.png)

The Geometry of Secrets, reading the OBJ vertices

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver uses the standard library only. It reads the vertex records, takes the first sixteen, turns each one into four bits and one hex digit, joins them in file order and checks the result against the expected value.

```bash
#!/usr/bin/env python3
from pathlib import Path
OBJ_FILE = Path("piece.obj")
DATA_VERTEX_COUNT = 16
def vertex_to_hex(x, y, z):
    coordinates = (x, y, z)
    # The sign of each coordinate provides the first three bits.
    sign_bits = "".join(
        "1" if value > 0 else "0"
        for value in coordinates
    )
    # All three coordinates in a data vertex have the same magnitude.
    magnitudes = {abs(value) for value in coordinates}
    if len(magnitudes) != 1 or not magnitudes.issubset({0.5, 1.0}):
        raise ValueError(f"Unexpected vertex coordinates: {coordinates}")
    # Magnitude 1.0 gives 1; magnitude 0.5 gives 0.
    magnitude_bit = "1" if abs(x) == 1.0 else "0"
    bits = sign_bits + magnitude_bit
    return bits, format(int(bits, 2), "X")
def main():
    vertices = []
    for line in OBJ_FILE.read_text(encoding="utf-8").splitlines():
        fields = line.split()
        if fields and fields[0] == "v":
            x, y, z = map(float, fields[1:4])
            vertices.append((x, y, z))
    if len(vertices) < DATA_VERTEX_COUNT:
        raise ValueError(
            f"Expected at least {DATA_VERTEX_COUNT} vertices, "
            f"but found {len(vertices)}"
        )
    # Only the first 16 vertices contain the encoded value.
    data_vertices = vertices[:DATA_VERTEX_COUNT]
    decoded = []
    print("[+] Decoding data vertices")
    for index, (x, y, z) in enumerate(data_vertices, start=1):
        bits, hex_character = vertex_to_hex(x, y, z)
        decoded.append(hex_character)
        print(
            f"{index:02d}. ({x:5.1f}, {y:5.1f}, {z:5.1f}) "
            f"=> {bits} => {hex_character}"
        )
    result = "".join(decoded)
    print()
    print("[+] Recovered value:", result)
    assert result == "C8F87797197E23E8"
    print("[+] Value matches the accepted challenge submission.")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened piece.obj and looked at the vertex records, the first sixteen had coordinates of 0.5 or 1.0. 2. I found the comment that marks the reference geometry, and the eight vertices after it use magnitude 2.0, so they are not part of the message. 3. I worked out the bit order on two examples, the signs of X, Y and Z and then the magnitude. 4. The first vertex, 0.5, 0.5, -0.5, gave 1100 and the hex digit C. 5. I applied the same rule to all sixteen data vertices and got C 8 F 8 7 7 9 7 1 9 7 E 2 3 E 8. 6. I joined the hex digits in file order and got C8F87797197E23E8. 7. The challenge takes the raw sixteen character hex value, so I submitted it as it is. 8. The challenge website answered Correct.

## Tools Used

- Python 3 with pathlib, for the solver that reads the vertex records and joins the nibbles
- The standard library only, no numpy and no network access needed
- Grep, to separate the 16 data vertices from the 8 reference vertices
- A bit and hex conversion per vertex, because one vertex is one hex digit

## Key Takeaways

- A model file can be a message. The coordinates were carrying four bits each and nobody said so.
- The comment in the file is the boundary. Read the structure of the file, not just its size.
- Four bits per vertex and sixteen vertices gives sixteen hex digits. Count the entities before you decode.
- The reference geometry is a trap. Its vertices have a third magnitude and would break the rule.
- The bit order is part of the encoding. Signs first, magnitude last.

## Flag

```bash
C8F87797197E23E8
```

the flag is the same for every team on this one, so this is ours as well.
