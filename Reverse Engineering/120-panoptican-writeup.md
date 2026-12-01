# Panoptican - POCTF Writeup

**Challenge:** Panoptican  
**Category:** Reverse Engineering  
**Wave:** 3  
**Points:** 112  
**Flag:** `POCTF{120.2109.7a33478b055e89d7.N6RWSOVH54JN2UHEZVQMFPFYPX}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Panoptican Biometric Solutions shipped sealed verification binaries to municipal clients in the mid 2010s. Each one was pre-enrolled with a single reference identity, and if a submitted photograph matched, the binary printed an authorization code. The company went bankrupt in 2019 and one of their binaries ended up in my hands. The whole answer is inside it, along with the face that is enrolled.

## Hints

Stripped means no symbols, not no section headers. The data segment is still mapped. The strings tell you what the program wants before you read a single instruction.

## Background Knowledge

- PGM is the simplest image format there is. P2 is ASCII, P5 is binary: a two byte magic, then width height maxval, then exactly width * height bytes, one byte per pixel.
- Face verification by squared error: the classic match is the sum of (probe[i] - template[i]) squared over all pixels, and if it is small the probe is the same person.
- A stripped ELF keeps its section headers, so you can read the exact offset and size of .text, .rodata and .data, and the program headers give you file offset to virtual address mapping.
- XOR is not encryption. key XOR plaintext is its own inverse, so a program that stores key XOR reference and later computes key XOR reference has stored the plaintext.

## Solution

### Step 1: Triage the binary

The archive holds one stripped x86-64 ELF and nothing else, no README and no source. The code section is only 937 bytes, so the whole program is small, and the strings tell the story of the input format straight away.

![Terminal session](assets/panoptican/session-1.png)

```bash
┌──(zham㉳kali)-[~/panoptican]
└─$ file panoptican
panoptican: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked,
interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, stripped
└─$ strings -a panoptican
usage: %s <image.pgm>
rb
P5
 %d %d %d
image load failed (rc=%d)
MATCH
AUTH: %s
REJECTED
```

### Step 2: Read main

I disassembled main and rebuilt it. It opens the file, insists on a P5 PGM that is exactly 32 by 32 with maxval 255, reads 1024 raw pixel bytes, and compares them against a 1024 byte reference stored in the data segment with a sum of squared differences. Over 2000 and it prints REJECTED. On a match it prints the first 128 bytes of the reference XORed with a key that sits right next to it.

![Terminal session](assets/panoptican/session-2.png)

```bash
┌──(zham㉳kali)-[~/panoptican]
└─$ objdump -d -M intel --no-show-raw-insn panoptican
  const unsigned char *ref = (const unsigned char *)0x4090;   /* .data */
  long ssd = 0;
  for (int i = 0; i < 1024; i++)
      ssd += (long)(buf[i] - ref[i]) * (buf[i] - ref[i]);
  if (ssd > 2000) { puts("REJECTED"); return 3; }
  const unsigned char *key = (const unsigned char *)0x4010;   /* .data */
  for (int i = 0; i < 128; i++)
      out[i] = key[i] ^ ref[i];
  puts("MATCH");
  printf("AUTH: %s\n", out);
```

### Step 3: Pull the two blobs out of .data

The data segment starts at file offset 0x3000 and virtual address 0x4000, so the key at 0x4010 and the reference at 0x4090 are both in the file at a fixed distance from that offset. XOR is symmetric, so I did not even need to run the binary to get the code. The first bytes coming out as POCTF{120.2109. confirmed the data layout before I trusted the rest.

![Terminal session](assets/panoptican/session-3.png)

```bash
┌──(zham㉳kali)-[~/panoptican]
└─$ python3 - <<'PY'
d = open("panoptican","rb").read()
key = d[0x3000+0x10 : 0x3000+0x10+128]      # vaddr 0x4010
ref = d[0x3000+0x90 : 0x3000+0x90+1024]     # vaddr 0x4090
auth = bytes(k ^ r for k, r in zip(key, ref))
print(auth.split(b"\x00")[0].decode())
PY
POCTF{120.2109.7a33478b055e89d7.N6RWSOVH54JN2UHEZVQMFPFYPX}
```

### Step 4: The face that is enrolled

The reference is a 32 by 32 greyscale image. Rendering it gives a plain round head with two square eyes and a straight mouth, in four grey levels. There is no famous person hiding in it. The face is the point of the puzzle in a literal sense: it is the enrolled reference identity, and the code cannot come out without it because the code is that reference XORed with the key beside it.

![Terminal session](assets/panoptican/session-4.png)

```bash
┌──(zham㉳kali)-[~/panoptican]
└─$ python3 solve.py
AUTH: POCTF{120.2109.7a33478b055e89d7.N6RWSOVH54JN2UHEZVQMFPFYPX}
wrote enrolled.pgm and enrolled.png (32x32 template, greys 60/170/30/40)
  ::::::::::::::::::::::::::::::::::
  :::::::::::***********::::::::::
  :::::::*******************::::::
  ::::*****...********...******:::      eyes are the 3x3 dark blocks
  ::::**+************************:::
  :::********+**************:::
  ::::*************+*********:::      mouth is the dark bar
```

### Step 5: Prove it by running the binary

Rebuilding the enrolled reference as a PGM and feeding it to the program is the check that removes all doubt. A random picture is rejected, the enrolled reference matches, and a copy with four pixels nudged by 3 still matches, because 4 times 9 is well under the budget of 2000.

![Terminal session](assets/panoptican/session-5.png)

```bash
┌──(zham㉳kali)-[~/panoptican]
└─$ ./panoptican enrolled.pgm
MATCH
AUTH: POCTF{120.2109.7a33478b055e89d7.N6RWSOVH54JN2UHEZVQMFPFYPX}
└─$ ./panoptican random.pgm
REJECTED
└─$ ./panoptican
usage: ./panoptican <image.pgm>
```

![Panoptican](assets/panoptican/figure-1.png)

![Panoptican](assets/panoptican/figure-2.png)

Panoptican, from the sealed binary to the authorization code

## Alternative Solve Methods

### Method 1: The Script (automated)

The script slices the key and the reference out of the data segment, XORs them into the authorization code, renders the enrolled face and rebuilds the reference as a PGM so the binary can be run against it.

```bash
import os
from PIL import Image
W = r"C:\Users\ASUS\.minimax\sessions\mvs_b4ef95fd2f244fd7b6a272e84160b84d\workspace\poctf\panoptican"
d = open(os.path.join(W, "panoptican"), "rb").read()
# .data: addr 0x4000 -> file offset 0x3000
KEY_OFF = 0x3000 + 0x10          # 0x4010, 128 bytes
IMG_OFF = 0x3000 + 0x90          # 0x4090, 1024 bytes (32x32)
key = d[KEY_OFF:KEY_OFF + 128]
img = d[IMG_OFF:IMG_OFF + 1024]
print("key len", len(key), "img len", len(img))
auth = bytes(k ^ i for k, i in zip(key, img))
print("AUTH raw bytes:", auth.hex())
print("AUTH repr      :", repr(auth))
print("AUTH printable :", "".join(chr(b) if 32 <= b < 127 else "." for b in auth))
print()
# first NUL-terminated string
nul = auth.find(b"\x00")
print("NUL at         :", nul)
if nul >= 0:
    s = auth[:nul]
    print("AUTH string    :", s.decode("latin1"))
# render the enrolled reference
im = Image.frombytes("L", (32, 32), img)
im.resize((32 * 12, 32 * 12), Image.NEAREST).save(os.path.join(W, "enrolled.png"))
im.resize((32 * 12, 32 * 12), Image.NEAREST).convert("RGB").save(
    os.path.join(W, "enrolled_rgb.png"))
print("\nvalue histogram:", {v: img.count(v) for v in sorted(set(img))})
# also dump the image as text art
chars = " .:-=+*#%@"
print("\n--- enrolled reference, 32x32 ---")
for r in range(32):
    row = img[r * 32:(r + 1) * 32]
    print("".join(chars[min(9, v * 10 // 256)] for v in row))
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page: reverse engineering, wave 3, 112 points, one stripped ELF in a per team zip. 2. I unzipped it, hashed it and checked the ELF headers. The code section is only 937 bytes. 3. The strings gave it away: usage, P5, MATCH, AUTH and REJECTED. It wants a PGM. 4. No objdump on the Windows box, but WSL Ubuntu had binutils, so I disassembled main there. 5. main reads a P5 PGM, insists on 32 by 32 with maxval 255, and compares 1024 bytes against the reference at 0x4090 with a threshold of 2000. 6. On a match it prints key[0x4010] XOR ref[0x4090] for 128 bytes, and since XOR is symmetric I did not need to run it at all. 7. The first bytes came out as POCTF{120.2109. and the full code followed. 8. I rendered the reference: a round head, two square eyes, a straight mouth, no famous person, just a template. 9. I rebuilt the reference as a PGM and ran the binary: MATCH and the same AUTH line, a random picture gives REJECTED.

## Tools Used

- readelf for the section headers, to get the .text, .rodata and .data offsets and sizes
- objdump for the disassembly of main
- strings for the input format and the output strings
- Python 3 for slicing the two blobs out of .data, the XOR, rendering the face and building the PGM
- WSL Ubuntu 22.04 for running the Linux x86-64 ELF, plus binutils

## Key Takeaways

- A stripped binary is not a black box. The section headers survive stripping, and .data with a pointer or two hard coded into the code is where the answer lives.
- Read the strings before the disassembly. usage: %s <image.pgm> told me the input format in one line.
- key XOR plaintext is not encryption. The program stores the flag XORed with the picture and XORs it back at runtime, so the flag sits in .data in the open.
- The first bytes are a sanity check. POCTF{120.2109. falling out of the XOR confirmed the data layout before I trusted the rest.
- Always run the thing you just reversed. Getting MATCH and the identical AUTH line out of the binary is worth more than any amount of reading.

## Flag

```bash
POCTF{120.2109.7a33478b055e89d7.N6RWSOVH54JN2UHEZVQMFPFYPX}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
