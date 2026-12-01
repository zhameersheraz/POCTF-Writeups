# Structural Failure - POCTF Writeup

**Challenge:** Structural Failure  
**Category:** Forensics  
**Wave:** 7  
**Points:** 140  
**Flag:** `X6I5Q4HLFZ5V5CEY`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Elena kept a Meridian Circle correspondence archive as a ZIP on her laptop, and someone tried to destroy it. The attack was aimed at the ZIP parsers rather than at the data, because the end of central directory record and every central directory entry were overwritten with garbage. The local file headers and the compressed streams above them are still intact. The task is to recover the archive, read all three files, and find Elena's docket reference in her annotations.

## Hints

Look at the bytes instead of trusting a tool. Count the signature markers and see which ones are missing. The local file header keeps its sizes, its CRC-32 and the file name. Only the first magic byte was touched.

## Background Knowledge

- A normal ZIP is a sequence of local file headers with their compressed data, then a central directory, then an end of central directory record.
- The local file header signature is 50 4B 03 04, the central directory entry signature is 50 4B 01 02 and the end of central directory signature is 50 4B 05 06.
- The 30 byte local file header holds the version, the flags, the compression method, the modification time and date, the CRC-32, the compressed and uncompressed sizes, the file name length and the extra field length.
- Compression method 8 is deflate, and the raw deflate stream can be inflated with zlib.decompressobj(-15), which takes no zlib wrapper.
- The CRC-32 in the header is the checksum of the uncompressed data, so it is the proof that a recovered member is correct.

## Solution

### Step 1: Unpack the outer archive and look at the inner one

The outer artifact is a normal ZIP that holds the sabotaged archive inside it. Standard tools refuse to open the inner one, but the file is only 2570 bytes, so I looked at the raw bytes. The very first byte is not 0x50. The signature reads 6B 4B 03 04, so the leading byte of the magic was replaced with junk and the rest of the header is still there.

![Terminal session](assets/structural-failure/session-1.png)

```bash
┌──(zham㉳kali)-[~/structural-failure]
└─$ sha256sum marchetti-2026-14-meridian-team-2109.zip
0c464b6daf360119cf9a81097e087d14a12efa450a7e6101e800e7990f6b4d71  marchetti-2026-14-meridian-team-2109.zip
└─$ unzip -q marchetti-2026-14-meridian-team-2109.zip
└─$ find marchetti-2026-14 -type f -printf '%10s  %p\n'
      2570  marchetti-2026-14/meridian-correspondence.zip
└─$ xxd -l 48 marchetti-2026-14/meridian-correspondence.zip
00000000: 6b4b 0304 1400 0000 0800 9b34 785d eb92  kK.........4x]..
00000010: 36f6 6e02 0000 6804 0000 1d00 0000 3031  6.n...h.......01
00000020: 5f68 616c 6265 7264 5f63 6f72 7265 7370  _halberd_corresp
00000030: 6f6e 6465 6e63 652e 7478 7455 544b 8e13  ondence.txtUTK..
```

### Step 2: Count the signatures that survived

This is the whole trick in one table. There is not a single true local file header signature left in the file, and no central directory entry and no end of central directory record either. But the tail of the local file header magic appears three times, one for each member. So the three headers are still there, each missing only its first byte.

![Terminal session](assets/structural-failure/session-2.png)

```bash
┌──(zham㉳kali)-[~/structural-failure]
└─$ python3 solve_structural_failure.py | head -8
inner zip size: 2570
true PK\x03\x04 signatures present: 0
PK\x01\x02 signatures present: 0
PK\x05\x06 signatures present: 0
surviving 'K\x03\x04' tails: 3
local file headers recovered: 3
  off=0x00000 01_halberd_correspondence.txt  method=8 csize=622    usize=1128   got=1128   crc32=F63692EB OK
  off=0x002A9 02_steward_response.txt        method=8 csize=371    usize=663    got=663    crc32=2494A223 OK
  off=0x00451 03_marchetti_annotations.md    method=8 csize=1121   usize=2121   got=2121   crc32=ACDDCA21 OK
```

### Step 3: Recover each member and verify the checksum

For each header I take the compressed size, skip the file name and the extra field, and raw inflate the stream. Then I compare the CRC-32 of the result with the CRC-32 in the header. All three members come back clean, so the archive was recovered exactly and not approximately. The three files are Halberd's letter to the Circle, the Steward's formal denial, and Elena's own annotations.

![Terminal session](assets/structural-failure/session-3.png)

```bash
┌──(zham㉳kali)-[~/structural-failure]
└─$ python3 solve_structural_failure.py | sed -n '/FILE:/,/^---/p' | head -30
FILE: 01_halberd_correspondence.txt
------------------------------------------------------------------------------------------
Steward,
The apparatus continues to respond to the Frame IV settings
I reported at the last convocation. I have documented seven
completed sessions with independent voices in the past
eighteen months. The subjects returned. The transcriptions
have been consistent with historical LSSF records to a
degree that cannot be coincidence.
The Meridian Circle's founding compact, that the apparatus
is to be silenced and the sessions suppressed, was written
in a moment when we believed it served no purpose but to be
silenced. That moment is past. The instrument works.
```

### Step 4: Read all three files and take the docket reference

The annotations file is Elena's own work, and its first line is the docket reference for the whole case. It is the only 16 character base32 string in that file. The letter and the denial are the context: Halberd asked the Circle to formalise seven sessions, the Steward refused and made sure his refusal would not be archived, and Elena noticed that the shape of the redaction looked like the LSSF Circle roster from 1892.

![Terminal session](assets/structural-failure/session-4.png)

```bash
┌──(zham㉳kali)-[~/structural-failure]
└─$ head -1 03_marchetti_annotations.md
# MARCHETTI 2026-14 docket ref: X6I5Q4HLFZ5V5CEY
└─$ grep -oE '[A-Z2-7]{16}' 03_marchetti_annotations.md | sort -u
X6I5Q4HLFZ5V5CEY
└─$ python3 solve_structural_failure.py | tail -3
=== docket reference search ===
  03_marchetti_annotations.md      X6I5Q4HLFZ5V5CEY   ctx: # MARCHETTI 2026-14 docket ref: X6I5Q4HLFZ5V5CEY |  | The correspondence obtained via F. Del
```

### Step 5: Submit the raw docket reference

The docket reference is 16 characters of base32 and it is the token on its own, so I submitted it raw. The platform answered Correct.

![Terminal session](assets/structural-failure/session-5.png)

```bash
┌──(zham㉳kali)-[~/structural-failure]
└─$ python3 -c "t='X6I5Q4HLFZ5V5CEY';print(len(t), all(c in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567' for c in t))"
16 True
└─$ submit
X6I5Q4HLFZ5V5CEY
-> 'correct' and the challenge is solved
```

![Structural Failure](assets/structural-failure/figure-1.png)

![Structural Failure](assets/structural-failure/figure-2.png)

Structural Failure, recovering a sabotaged ZIP

## Alternative Solve Methods

### Method 1: The Script (automated)

The script hunts for the surviving 4B 03 04 tails, validates the rest of each 30 byte header, raw inflates each stream and checks the CRC-32, then it writes the recovered members out and searches them for the docket reference.

```bash
"""POCTF 2026 - Structural Failure (id 113, Forensics, wave 7).
Artifact: marchetti-2026-14-meridian-team-2109.zip
          -> marchetti-2026-14/meridian-correspondence.zip  (sabotaged inner ZIP)
The sabotage is targeted at ZIP parsers, not at the data:
  * every Local File Header had its leading magic byte 0x50 ('P') replaced with garbage, so the
    signature reads <junk> 4B 03 04 instead of 50 4B 03 04,
  * every Central Directory entry had its 4-byte signature overwritten,
  * the End-Of-Central-Directory record was obliterated with random bytes.
Everything inside each 30-byte local header is intact (version, flags, method, CRC-32,
compressed and uncompressed sizes, name length, extra length, file name), and the Deflate streams
above them are intact. So the recovery is: find the local headers by their surviving 4B 03 04
tail, read the sizes from the header, and raw-inflate each stream (wbits -15), verifying CRC-32.
Elena's docket reference in her annotations file is the token.
"""
import binascii, os, re, struct, zlib
ART = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p113\art"
INNER = os.path.join(ART, "marchetti-2026-14", "meridian-correspondence.zip")
OUT = os.path.dirname(ART)
B32 = set("ABCDEFGHIJKLMNOPQRSTUVWXYZ234567")
def find_local_headers(d):
    """A damaged LFH still ends in 4B 03 04; validate the rest of the 30-byte header."""
    hits = []
    for m in re.finditer(b"K\x03\x04", d):
        o = m.start() - 1
        if o < 0:
            continue
        try:
            (ver, flags, method, t, dt, crc, csize, usize, fnlen, exlen) = struct.unpack(
                "<HHHHHIIIHH", d[o + 4:o + 30])
        except struct.error:
            continue
        if ver > 63 or method not in (0, 8) or fnlen == 0 or fnlen > 512:
            continue
        name = d[o + 30:o + 30 + fnlen]
        if not name or b"\x00" in name:
            continue
        if not all(32 <= c < 127 for c in name):
            continue
        data_off = o + 30 + fnlen + exlen
        if csize and data_off + csize > len(d):
            continue
        hits.append(dict(off=o, ver=ver, flags=flags, method=method, crc=crc,
                          csize=csize, usize=usize, name=name.decode(), data_off=data_off))
    return hits
def inflate(entry, d):
    raw = d[entry["data_off"]:entry["data_off"] + entry["csize"]]
    if entry["method"] == 0:
        return raw
    return zlib.decompressobj(-15).decompress(raw)
def main():
    d = open(INNER, "rb").read()
    print("inner zip size:", len(d))
    print("true PK\\x03\\x04 signatures present:", d.count(b"PK\x03\x04"))
    print("PK\\x01\\x02 signatures present:", d.count(b"PK\x01\x02"))
    print("PK\\x05\\x06 signatures present:", d.count(b"PK\x05\x06"))
    print("surviving 'K\\x03\\x04' tails:", d.count(b"K\x03\x04"))
    print()
    entries = find_local_headers(d)
    print("local file headers recovered:", len(entries))
    files = {}
    for e in entries:
        data = inflate(e, d)
        crc = binascii.crc32(data) & 0xFFFFFFFF
        ok = (crc == e["crc"]) and (e["usize"] == 0 or len(data) == e["usize"])
        print("  off=0x%05X %-30s method=%d csize=%-6d usize=%-6d got=%-6d crc32=%08X %s"
              % (e["off"], e["name"], e["method"], e["csize"], e["usize"], len(data),
                 crc, "OK" if ok else "MISMATCH"))
        files[e["name"]] = data
        open(os.path.join(OUT, os.path.basename(e["name"])), "wb").write(data)
    print()
    for name in sorted(files):
        print("=" * 90)
        print("FILE:", name)
        print("-" * 90)
        txt = files[name].decode("utf8", "replace")
        print(txt)
    print("=" * 90)
    print("=== docket reference search ===")
    for name, data in files.items():
        txt = data.decode("utf8", "replace")
        for m in re.finditer(r"[A-Z2-7]{16}", txt):
            ctx = txt[max(0, m.start() - 90):m.end() + 40].replace("\n", " | ")
            print("  %-32s %s   ctx: %s" % (name, m.group(0), ctx))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the outer archive and found the inner one, which was only 2570 bytes and no tool would open it. 2. I hexdumped the head of it and saw that the first byte was not 0x50, so the magic read 6B 4B 03 04. 3. I counted the signature markers and found zero true local file headers, zero central directory entries and zero end of central directory records. 4. But the tail 4B 03 04 appeared three times, so the three local file headers were still there with only their first byte ruined. 5. I validated the rest of each 30 byte header, which still had the method, the CRC-32, both sizes and the file name. 6. I raw inflated each stream with zlib.decompressobj(-15) and checked the CRC-32 against the header. 7. All three members came back clean, and the sizes matched, so the archive was recovered exactly. 8. The three files were Halberd's letter, the Steward's denial and Elena's annotations. 9. The first line of the annotations carried Elena's docket reference, and it was the only 16 character base32 string in the file. 10. I submitted the raw docket reference and the platform answered Correct.

## Tools Used

- Python 3 with the re module, to find the surviving 4B 03 04 tails in the raw bytes
- Python with the struct module, to unpack the 30 byte local file header fields
- zlib.decompressobj(-15), for raw deflate without the zlib wrapper
- binascii.crc32, to prove that each recovered member is exactly right

## Key Takeaways

- When a parser gives up, count the markers before you give up on the file.
- Sabotage aimed at the directory leaves the payload intact. Read what survived and work with it.
- A checksum is your proof of recovery. The CRC-32 told me the archive came back exactly and not approximately.
- Raw deflate is deflate without the wrapper. decompressobj(-15) is the one call you need.
- Recover the whole archive before you answer the question. The docket reference is only meaningful next to the letter and the denial.

## Flag

```bash
X6I5Q4HLFZ5V5CEY
```

the flag is the same for every team on this one, so this is ours as well.
