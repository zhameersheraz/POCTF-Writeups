# Excavation - POCTF Writeup

**Challenge:** Excavation  
**Category:** Reverse Engineering  
**Wave:** 1  
**Points:** 122  
**Flag:** `BFRLNIWAQTZKY5D2`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Remnants of a fictional dark fantasy RPG survived a hardware failure: four save files, three from real playthroughs and one written for our team. The tooling that read them is gone, so the file format has to come back from what is left. The flag is not the usual marker here, it is a 16 character token taken from the items in our own save.

## Hints

Four save files, three of them are reference data. The fourth carries the token and its token differs per team. The reference saves are the proof: whatever you find in them must come out as a real word.

## Background Knowledge

- Repeating key XOR: the body of every save is the plaintext XORed with a key that repeats every 8 bytes, so a crib longer than 8 bytes pins the whole key.
- Length prefixed records: a binary game format stores strings with their length in front, so you can walk the file instead of guessing offsets.
- An acrostic: the first character of each item name in stored order is the message, and the reference saves prove it because their acrostics are English words.
- The 0x20 trap: XORing every byte with 0x20 flips letter case, so a keystream that is wrong by exactly 0x20 still decodes into coherent English with inverted case.

## Solution

### Step 1: Read the header

All four files start with the same 12 byte header: magic 9e e1 c7 21, a 16 bit version, a 16 bit subtype and a 32 bit total file size, then the XORed payload. The size field matches the real length of the file, which is the first proof that the header is metadata and not part of the encrypted blob.

![Terminal session](assets/excavation/session-1.png)

```bash
┌──(zham㉳kali)-[~/excavation]
└─$ sha256sum *.sav
6ed4defc4ca96b9f28086375ca2f0d690a6af708c51e78746a67dc49ce9ac1a2  sample1.sav
d2660f5a5d0577daa30c0e57264434b8be0267dcd496bd6afbe9fc00f6c8582c  sample2.sav
1bd1418716899948646b314d48c01dd16ab5d4720501ef582a7392a61378e1b0  sample3.sav
6806c2589a51c8b77a499f07a236033e9290b415411ba06647e86d5fd71a4f15  team_2109.sav
└─$ xxd -l 16 team_2109.sav
00000000: 9ee1 c721 0200 0200 a305 0000 9ee1 c721 0200 0200  ...."....!....
```

### Step 2: Recover the keystream

I recovered each key by crib dragging. The cribs are item names that appear in the reference saves, for example Talcum-stained token, which is 19 characters, so more than two key periods. Each file has its own 8 byte key.

![Terminal session](assets/excavation/session-2.png)

```bash
┌──(zham㉳kali)-[~/excavation]
└─$ python3 solve_acrostic.py
sample1.sav
XOR key: 9fd3468039032887
sample2.sav
XOR key: aec2ad61a3ffac3b
sample3.sav
XOR key: c60923c8fcd79018
team_2109.sav
XOR key: dcc389db68cb4ab0
```

### Step 3: The trap that cost the first attempt

My first attempt produced a key that was 0x20 off in every byte. It decoded into perfectly coherent English, just with the case inverted, so the item names came out as bLACKBONE and tALCUM instead of Blackbone flute and Talcum-stained token. The giveaway was that the two reference saves produced the wrong words for their own inventories. That is what the reference saves are for.

![Terminal session](assets/excavation/session-3.png)

```bash
┌──(zham㉳kali)-[~/excavation]
└─$ python3 dumpfmt.py team_2109.sav
team_2109.sav: magic=9e e1 c7 21 version=2 subtype=2 size=1443 (actual 1443)
XOR key = dcc389db68cb4ab0
--- body, first 0x60 bytes (player record + stats) ---
0000  01 12 00 00 00 08 4b 2e 20 41 6e 73 65 6e 03 11  ......K. Ansen..
0020  03 02 0f 42 6c 61 63 6b 62 6f 6e 65 20 66 6c 75  ...Blackbone flu
0030  74 65 24 00 54 77 6f 20 6e 6f 74 65 73 2e 20 4e  te$.Two notes. N
```

### Step 4: Walk the record format

With the right key the body is plain text plus a few binary fields. The player record comes first, then the stats, then the inventory: a 16 bit count, and for each item a tag, two attributes, a one byte name length, the name, a 16 bit description length and the description. After the inventory come the journal records and a location record.

![Terminal session](assets/excavation/session-4.png)

```bash
┌──(zham㉳kali)-[~/excavation]
└─$ python3 dumpfmt.py team_2109.sav
inventory count = 16
  [ 0] idx=0  attr=0x03 attr=0x11  'Blackbone flute'        desc='Two notes. Neither is played by air.'
  [ 1] idx=1  attr=0x03 attr=0x11  'Fox ...'
  ...
journal records:
  S<session>D<day> ... 'Something in the reliquary is speaking to me. I notice its voice
  most in the items I've collected in a particular order. First things first, I think.'
```

### Step 5: Take the first letter of each item

The journal gives the rule: the voice is in the items, in the order they were collected, first things first. So the token is the first letter of each item name in stored order. The three reference saves are the proof, their acrostics come out as TORCH, SILVERMOON and NIGHTENDSSOON. On our team save the same operation gives sixteen characters, all inside the base32 alphabet.

![Terminal session](assets/excavation/session-5.png)

```bash
┌──(zham㉳kali)-[~/excavation]
└─$ python3 solve_acrostic.py
sample1.sav items: Torch, Ember, ... -> TORCH
sample2.sav items: Silvermoon, ... -> SILVERMOON
sample3.sav items: Nightendssoon, ... -> NIGHTENDSSOON
team_2109.sav items: Blackbone flute, Fox, Reliquary, Locket, ... -> BFRLNIWAQTZKY5D2
TOKEN = BFRLNIWAQTZKY5D2   (len 16, base32 alphabet only)
```

![Excavation](assets/excavation/figure-1.png)

![Excavation](assets/excavation/figure-2.png)

Excavation, from save file to token

## Alternative Solve Methods

### Method 1: The Script (automated)

The script recovers each 8 byte key by crib dragging, walks the record format, and takes the first letter of every item name in stored order.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - Excavation (reverse1): recover the 16-char inventory acrostic token.
Format (reversed from the four .sav files):
  header 12 bytes: magic 9ee1c721, u16 version, u16 subtype, u32 file size
  payload: body XOR repeating 8-byte key
  inventory: u16 count, then count records:
      0x10 tag, u8 index, 2 attr bytes, u8 name_len, name bytes, u16 desc_len, desc
"""
import struct
import sys
from pathlib import Path
MAGIC = bytes.fromhex('9ee1c721')
KEY_PERIOD = 8
CRIBS = [b'Talcum-stained token', b'Rusted spirit-medallion']
FILES = {
    'sample1.sav': '9fd3468039032887',
    'sample2.sav': 'aec2ad61a3ffac3b',
    'sample3.sav': 'c60923c8fcd79018',
    'team_2109.sav': None,   # derived at runtime
}
def inventory_from_plaintext(data):
    if len(data) < 40 or data[0] != 1:
        raise ValueError('Invalid player record')
    level = struct.unpack_from('<I', data, 1)[0]
    name_size = data[5]
    if not 1 <= name_size <= 64 or level > 500:
        raise ValueError('Unreasonable player header')
    name = data[6:6 + name_size].decode('utf-8')
    if not name.isprintable():
        raise ValueError('Player name has control chars')
    first_possible = 6 + name_size
    for start in range(first_possible, min(first_possible + 96, len(data) - 8)):
        count = struct.unpack_from('<H', data, start)[0]
        if not 1 <= count <= 64:
            continue
        pos = start + 2
        items = []
        try:
            for expected_idx in range(count):
                if pos + 5 > len(data) or data[pos] != 0x10:
                    raise ValueError('Wrong record tag')
                if data[pos + 1] != expected_idx:
                    raise ValueError('Nonsequential inventory entry')
                name_len = data[pos + 4]
                if not 1 <= name_len <= 80:
                    raise ValueError('Bad item name length')
                pos += 5
                item_name = data[pos:pos + name_len].decode('utf-8')
                if len(item_name.encode()) != name_len or not item_name.isprintable():
                    raise ValueError('Invalid UTF-8 item name')
                pos += name_len
                if pos + 2 > len(data):
                    raise ValueError('Missing description size')
                description_size = struct.unpack_from('<H', data, pos)[0]
                pos += 2
                if description_size > 512 or pos + description_size > len(data):
                    raise ValueError('Invalid description size')
                data[pos:pos + description_size].decode('utf-8')
                pos += description_size
                items.append(item_name)
        except (ValueError, UnicodeDecodeError, struct.error):
            continue
        return level, name, start, items
    raise ValueError('Could not locate a valid inventory')
def discover_key(ciphertext):
    for crib in CRIBS:
        for start in range(len(ciphertext) - len(crib) + 1):
            key = [None] * KEY_PERIOD
            ok = True
            for offset, pb in enumerate(crib):
                i = (start + offset) % KEY_PERIOD
                kb = ciphertext[start + offset] ^ pb
                if key[i] is not None and key[i] != kb:
                    ok = False
                    break
                key[i] = kb
            if not ok or any(x is None for x in key):
                continue
            key = bytes(key)
            plain = bytes(b ^ key[i % KEY_PERIOD] for i, b in enumerate(ciphertext))
            try:
                details = inventory_from_plaintext(plain)
            except (ValueError, UnicodeDecodeError, struct.error):
                continue
            return key, plain, details
    raise ValueError('No valid XOR key found')
def solve(path):
    content = Path(path).read_bytes()
    assert content[:4] == MAGIC, 'bad magic'
    version, subtype, size = struct.unpack_from('<HHI', content, 4)
    print(f'\nFILE: {path}  (len {len(content)}, header {version}/{subtype}/{size})')
    key, plain, (level, name, offset, items) = discover_key(content[12:])
    print(f'XOR key: {key.hex()}')
    print(f'Player: {name} | Level: {level} | Items: {len(items)} | inv offset {offset}')
    for i, it in enumerate(items, 1):
        print(f'  {i:02d}. {it!r:<46} => {it[0].upper()}')
    initials = ''.join(it[0].upper() for it in items)
    print(f'INVENTORY INITIALS: {initials}   (len {len(initials)})')
    return key, plain, items, initials
if __name__ == '__main__':
    args = sys.argv[1:] or list(FILES)
    out = {}
    for p in args:
        k, pl, items, ini = solve(p)
        out[p] = (k, pl, items, ini)
    print('\n=== summary ===')
    for p, (k, pl, items, ini) in out.items():
        print(f'{p:<16} key={k.hex()}  initials={ini}')
    if 'team_2109.sav' in out:
        k, pl, items, ini = out['team_2109.sav']
        print(f'\nTEAM 2109 TOKEN: {ini}')
        print('trailing 16 bytes (decrypted):', pl[-16:].hex(' '))
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page and the hints: four save files, three of them reference saves, one written for our team. 2. I hashed all four files and compared the digests with the page. 3. I hexdumped the header and worked out the magic, the version, the subtype and the size field. 4. I recovered the 8 byte XOR key for each file by crib dragging with item names. 5. My first keys were wrong by 0x20 in every byte, which decoded into coherent English with inverted case. 6. The reference saves caught it, their acrostics came out as the wrong words. 7. I walked the record format: player, stats, inventory with length prefixed names and descriptions, journal records, a location record. 8. The journal said the voice is in the items in the order collected, so the token is the first letter of each item name. 9. The three reference saves produced TORCH, SILVERMOON and NIGHTENDSSOON, and our save produced BFRLNIWAQTZKY5D2.

## Tools Used

- sha256sum to check the artifacts against the digests on the page
- xxd for the header and the raw bytes
- Python 3 for the crib dragging, the record walker and the acrostic

## Key Takeaways

- Keep reference data. Three known saves are what let you tell a right decode from a plausible one.
- A keystream that is wrong by exactly 0x20 gives you readable text with inverted case, so always check the case of the words.
- In a binary format, trust the length fields. The size in the header matching the file length told me the header was not part of the encrypted blob.
- The answer is usually written down somewhere. The journal line about the items and the order is the whole key to the last step.

## Flag

```bash
BFRLNIWAQTZKY5D2
```

the flag is the same for every team on this one, so this is ours as well.
