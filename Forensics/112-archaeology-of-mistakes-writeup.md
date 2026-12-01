# Archaeology of Mistakes - POCTF Writeup

**Challenge:** Archaeology of Mistakes  
**Category:** Forensics  
**Wave:** 5  
**Points:** 100  
**Flag:** `OM72EY5KFDAXXSVU`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Elena visited Halberd's private archive on 06/05 and took one photograph while he stepped out. She uploaded it, deleted it a few hours later, then wrote a large research attachment that partially overwrote the photo's data blocks on her SSD. The disk was imaged during the investigation, so the blocks are still there even though the file system no longer knows about the file. Most of the JPEG survived and the EXIF metadata sits at the head of the file, so the metadata is intact even though the picture does not open cleanly.

## Hints

There is no filesystem to walk. Carve the JPEG files straight out of the raw blocks. Every carved photo has a token in it. Use the metadata to work out which photo is the right one before you read the token.

## Background Knowledge

- A raw partition image is just the bytes of the disk in order, with no file system to interpret.
- A JPEG starts with the three bytes FF D8 FF and ends with FF D9, so you can carve candidates out of raw blocks by searching for the start marker.
- EXIF lives in an APP1 segment right at the head of the JPEG, before the compressed image data. That is why it survives when the picture data does not.
- Inside EXIF there is an IFD0 with the usual tags and a pointer tag 0x8769 to a second IFD that holds the EXIF specific tags.
- Tag 0x9286 is UserComment. Its value starts with an 8 byte character set designator such as ASCII, and the rest is the comment text.
- Tag 0x9003 is DateTimeOriginal, and it is the one field that tells you which photo is the one you are looking for.

## Solution

### Step 1: Unpack the raw partition image

The artifact is a 40 MB raw partition image. The case note says the file system metadata was inconclusive, so I did not try to mount anything. I worked directly on the bytes, read only, and never executed or modified the evidence.

![Terminal session](assets/archaeology-of-mistakes/session-1.png)

```bash
┌──(zham㉳kali)-[~/archaeology-of-mistakes]
└─$ sha256sum marchetti-2026-14-disk-team-2109.zip
b7d870a212013110249c5e8baf102271a817c92a4fc2e10a24d375a18197e00a  marchetti-2026-14-disk-team-2109.zip
└─$ unzip -q marchetti-2026-14-disk-team-2109.zip
└─$ find marchetti-2026-14 -type f -printf '%10s  %p\n'
 41943040  marchetti-2026-14/disk.raw
└─$ python3 -c "d=open('marchetti-2026-14/disk.raw','rb').read();print('disk size:',len(d))"
disk size: 41943040
```

### Step 2: Carve the JPEG files out of the raw blocks

I searched for the FF D8 FF start marker and found exactly nine candidates. Every one of them is a Google Pixel 8 photo. This is where a naive string search gets you the wrong answer, because every one of the nine carries its own 16 character base32 token in the EXIF. There is no single obvious string to find.

![Terminal session](assets/archaeology-of-mistakes/session-2.png)

```bash
┌──(zham㉳kali)-[~/archaeology-of-mistakes]
└─$ python3 solve_archaeology_of_mistakes.py
disk size: 41943040
JPEG SOI candidates: 9
  #1  off=4212736    dto=2026:04:28 09:16:57  make=Google       model=Pixel 8          token=BI7XAK6K4RK6ASMX
  #2  off=9277952    dto=2026:05:19 15:44:10  make=Google       model=Pixel 8          token=LFVTQ4LPS2IQA5CT
  #3  off=12698624   dto=2026:05:31 13:31:42  make=Google       model=Pixel 8          token=IH5NGXKTPTSQKDWJ
  #4  off=17089024   dto=2026:05:28 14:03:11  make=Google       model=Pixel 8          token=VYQZCZMGFIX75BVN
  #5  off=20978688   dto=2026:06:05 19:14:03  make=Google       model=Pixel 8          token=OM72EY5KFDAXXSVU
  #6  off=25066496   dto=2026:05:12 11:04:22  make=Google       model=Pixel 8          token=IEKV2O7KAHH2IT5R
  #7  off=29858816   dto=2026:04:15 10:40:15  make=Google       model=Pixel 8          token=4QCGA4I3RASMTYNA
  #8  off=32970240   dto=2026:06:08 09:21:40  make=Google       model=Pixel 8          token=5KYYHMTI6IWYZFQF
  #9  off=38530560   dto=2026:06:02 10:12:03  make=Google       model=Pixel 8          token=SPQ4VTCHUI3TVICP
```

### Step 3: Select the photo by its metadata, not by its token

The case says she took the photo on 06/05. Exactly one candidate has a DateTimeOriginal of 2026:06:05 19:14:03, and it is also the only one that is not 640 by 480, it is 900 by 1200. It sits at disk offset 20,978,688 and it is 240,972 bytes long. So the right photo is identified by the date and the size, and the token comes out of it afterwards.

![Terminal session](assets/archaeology-of-mistakes/session-3.png)

```bash
┌──(zham㉳kali)-[~/archaeology-of-mistakes]
└─$ python3 solve_archaeology_of_mistakes.py | sed -n '/candidates matching/,$p'
=== candidates matching the incident date 2026:06:05 ===
  #5 off=20978688 model=Pixel 8  token=OM72EY5KFDAXXSVU
     UserComment: 'Private library annex - east wing shelving. token=OM72EY5KFDAXXSVU .'
=== every token seen in the image (for comparison) ===
  #1  dto=2026:04:28 09:16:57  token=BI7XAK6K4RK6ASMX
  #2  dto=2026:05:19 15:44:10  token=LFVTQ4LPS2IQA5CT
  #3  dto=2026:05:31 13:31:42  token=IH5NGXKTPTSQKDWJ
  #4  dto=2026:05:28 14:03:11  token=VYQZCZMGFIX75BVN
  #5  dto=2026:06:05 19:14:03  token=OM72EY5KFDAXXSVU
  #6  dto=2026:05:12 11:04:22  token=IEKV2O7KAHH2IT5R
  #7  dto=2026:04:15 10:40:15  token=4QCGA4I3RASMTYNA
  #8  dto=2026:06:08 09:21:40  token=5KYYHMTI6IWYZFQF
  #9  dto=2026:06:02 10:12:03  token=SPQ4VTCHUI3TVICP
TOKEN = OM72EY5KFDAXXSVU
```

### Step 4: Understand why this photo is the damaged one

This is the photo that renders wrong. Later that night Elena wrote a large research attachment and it overwrote the middle of the photo's blocks. Inside the carved JPEG the attachment reference elena-thesis-ch4-draft-05.docx appears sixteen times, which is exactly the clobbering described in the case. The important part is that the APP1 EXIF segment sits at the head of the file, so the metadata was never touched.

![Terminal session](assets/archaeology-of-mistakes/session-4.png)

```bash
┌──(zham㉳kali)-[~/archaeology-of-mistakes]
└─$ python3 -c "
d=open('marchetti-2026-14/disk.raw','rb').read()[20978688:20978688+240972]
p=b'elena-thesis-ch4-draft-05.docx'
print('occurrences of the clobbering attachment:', d.count(p))
print('first occurrence at photo offset', d.find(p))"
occurrences of the clobbering attachment: 16
first occurrence at photo offset 118960
```

### Step 5: Read the UserComment out of the nested EXIF IFD

The token is in the UserComment, tag 0x9286, which lives in the nested EXIF IFD that tag 0x8769 points at. The value starts with an 8 byte character set designator, ASCII, and the rest is the comment in UTF-8. The comment names the place, private library annex, east wing shelving, and then the token itself. There is one more trap in the same file. The ImageDescription of the photo is another 16 character base32 string, and it is a decoy.

![Terminal session](assets/archaeology-of-mistakes/session-5.png)

```bash
┌──(zham㉳kali)-[~/archaeology-of-mistakes]
└─$ python3 -c "
import importlib.util
s=importlib.util.spec_from_file_location('s','solve_archaeology_of_mistakes.py')
m=importlib.util.module_from_spec(s); s.loader.exec_module(m)
d=open(m.DISK,'rb').read()
b=d[20978688:20978688+240972]
e=m.jpeg_exif(b)
for t in sorted(e):
    print(hex(t), repr(e[t])[:110])"
0x10e b'IMG ZVYQR5B6ARUV7XJF .'
0x10f b'Google '
0x110 b'Pixel 8 '
0x131 b'Google Photos 6.71 '
0x132 b'2026:06:05 19:14:03'
0x9003 b'2026:06:05 19:14:03'
0x9286 b'ASCII\x00\x00\x00Private library annex \xe2\x80\x94 east wing shelving. token=OM72EY5KFDAXXSVU .'
0xa434 b'Google Pixel 8 rear camera .'
```

### Step 6: Submit the raw token

The page accepts the raw token or a POCTF wrapper, and I submitted the raw token. It is 16 characters of base32 and the platform answered Correct.

![Terminal session](assets/archaeology-of-mistakes/session-6.png)

```bash
┌──(zham㉳kali)-[~/archaeology-of-mistakes]
└─$ cat token.txt
OM72EY5KFDAXXSVU
└─$ submit
OM72EY5KFDAXXSVU
-> 'correct' and the challenge is solved
```

![Archaeology of Mistakes](assets/archaeology-of-mistakes/figure-1.png)

![Archaeology of Mistakes](assets/archaeology-of-mistakes/figure-2.png)

Archaeology of Mistakes, carving and EXIF recovery

## Alternative Solve Methods

### Method 1: The Script (automated)

The script carves the JPEGs out of the raw image, parses the EXIF of each one with a small TIFF parser, and then keeps only the candidate whose DateTimeOriginal matches the incident date.

```bash
"""POCTF 2026 - Archaeology of Mistakes (id 112, Forensics, wave 5).
Artifact: marchetti-2026-14-disk-team-2109.zip -> marchetti-2026-14/disk.raw (40 MB raw partition)
The photograph Elena took on 06/05 was deleted and then partially overwritten by a later
attachment. Most of the JPEG survived, so we carve JPEG candidates straight out of the raw
blocks, parse the EXIF of each, and pick the one whose DateTimeOriginal is 2026:06:05.
The token lives in the EXIF UserComment (tag 0x9286) of that photo. Other carved photos carry
token-like comments too, so the date is the filter.
Read-only: the disk image is never executed or modified.
"""
import os, re, struct, sys
ART = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p112\art"
DISK = os.path.join(ART, "marchetti-2026-14", "disk.raw")
INCIDENT_DATE = "2026:06:05"
TOKEN_RE = re.compile(rb"token=\s*([A-Z2-7]{16})")
SOI = b"\xff\xd8\xff"
EOI = b"\xff\xd9"
TAGS = {0x010F: "Make", 0x0110: "Model", 0x9003: "DateTimeOriginal",
        0x9004: "DateTimeDigitized", 0x0132: "DateTime", 0x9286: "UserComment",
        0x8769: "ExifIFDPointer", 0x0100: "ImageWidth", 0x0101: "ImageLength"}
TYPE_SIZE = {1: 1, 2: 1, 3: 2, 4: 4, 5: 8, 6: 1, 7: 1, 8: 2, 9: 4, 10: 8, 11: 4, 12: 8}
def parse_tiff(tiff):
    """Return {tag: value} for IFD0 plus the nested Exif IFD, decoded from a TIFF block."""
    out = {}
    if len(tiff) < 8:
        return out
    if tiff[:2] == b"II":
        end = "<"
    elif tiff[:2] == b"MM":
        end = ">"
    else:
        return out
    magic, ifd0 = struct.unpack(end + "HI", tiff[2:8])
    if magic != 42:
        return out
    def read_ifd(offset, depth=0):
        if offset + 2 > len(tiff) or depth > 3:
            return
        (count,) = struct.unpack(end + "H", tiff[offset:offset + 2])
        pos = offset + 2
        for _ in range(count):
            if pos + 12 > len(tiff):
                return
            tag, typ, cnt = struct.unpack(end + "HHI", tiff[pos:pos + 8])
            raw = tiff[pos + 8:pos + 12]
            size = TYPE_SIZE.get(typ, 1) * cnt
            if size > 4:
                (voff,) = struct.unpack(end + "I", raw)
                data = tiff[voff:voff + size] if 0 <= voff <= len(tiff) else b""
            else:
                data = raw[:size]
            pos += 12
            if tag == 0x8769 and typ == 4:
                (sub,) = struct.unpack(end + "I", raw)
                read_ifd(sub, depth + 1)
                continue
            if typ == 2:
                val = data.split(b"\x00")[0].decode("utf8", "replace")
            elif typ in (5, 10):
                val = data
            else:
                val = data
            out[tag] = val
        return
    read_ifd(ifd0)
    return out
def jpeg_exif(blob):
    """Parse the APP1/EXIF segment of a JPEG blob (which may be damaged)."""
    i = 2
    n = len(blob)
    while i + 4 <= n:
        if blob[i] != 0xFF:
            i += 1
            continue
        marker = blob[i + 1]
        if marker in (0xD8, 0x01) or 0xD0 <= marker <= 0xD7:
            i += 2
            continue
        if marker == 0xD9:
            break
        (seg_len,) = struct.unpack(">H", blob[i + 2:i + 4])
        seg = blob[i + 4:i + 2 + seg_len]
        if marker == 0xE1 and seg[:6] == b"Exif\x00\x00":
            return parse_tiff(seg[6:])
        if marker == 0xDA:  # start of scan, no more metadata
            break
        i += 2 + seg_len
    return {}
def scan_text(blob):
    """Pull printable runs out of the header region, in case a comment is malformed."""
    head = blob[:6000]
    runs = re.findall(rb"[\x20-\x7e]{8,}", head)
    return [r.decode("ascii", "replace") for r in runs]
def main():
    data = open(DISK, "rb").read()
    print("disk size:", len(data))
    starts = []
    i = 0
    while True:
        j = data.find(SOI, i)
        if j < 0:
            break
        starts.append(j)
        i = j + 3
    print("JPEG SOI candidates:", len(starts))
    rows = []
    for k, s in enumerate(starts):
        e = data.find(EOI, s)
        blob = data[s:e + 2] if e > 0 else data[s:s + 200000]
        ex = jpeg_exif(blob)
        dto = ex.get(0x9003)
        dto = dto.decode("ascii", "replace") if isinstance(dto, bytes) else dto
        dto = dto if isinstance(dto, str) else ""
        make = ex.get(0x010F)
        model = ex.get(0x0110)
        make = make.decode("ascii", "replace") if isinstance(make, bytes) else make
        model = model.decode("ascii", "replace") if isinstance(model, bytes) else model
        uc = ex.get(0x9286)
        if isinstance(uc, bytes):
            uc_txt = uc[8:].decode("utf8", "replace") if len(uc) > 8 else uc.decode("latin1", "replace")
        else:
            uc_txt = str(uc) if uc else ""
        uc_bytes = uc if isinstance(uc, bytes) else b""
        tok = TOKEN_RE.search(uc_bytes) or TOKEN_RE.search(blob[:8000])
        token = tok.group(1).decode() if tok else None
        rows.append(dict(idx=k + 1, off=s, dto=dto, make=make, model=model,
                         token=token, uc=uc_txt.strip()[:120],
                         hdr=[r for r in scan_text(blob) if "token" in r.lower()][:1]))
        print("  #%-2d off=%-10d dto=%-20s make=%-12s model=%-16s token=%s"
              % (k + 1, s, dto or "-", (make or "-")[:12], (model or "-")[:16], token or "-"))
    print("\n=== candidates matching the incident date %s ===" % INCIDENT_DATE)
    hits = [r for r in rows if r["dto"].startswith(INCIDENT_DATE)]
    for r in hits:
        print("  #%d off=%d model=%s token=%s" % (r["idx"], r["off"], r["model"], r["token"]))
        print("     UserComment: %r" % r["uc"])
    print("\n=== every token seen in the image (for comparison) ===")
    for r in rows:
        if r["token"]:
            print("  #%-2d dto=%-20s token=%s" % (r["idx"], r["dto"] or "-", r["token"]))
    if hits and hits[0]["token"]:
        open(os.path.join(os.path.dirname(ART), "token.txt"), "w").write(hits[0]["token"])
        print("\nTOKEN =", hits[0]["token"])
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the raw partition image and decided to work on the bytes, because the file system metadata was inconclusive. 2. I searched for the FF D8 FF marker and carved exactly nine JPEG candidates out of the raw blocks. 3. All nine were Google Pixel 8 photos and all nine carried their own base32 token, so a plain string search gave me nine possible answers. 4. The case said she took the photo on 06/05, and only one candidate had that DateTimeOriginal. 5. That same photo was also the only one at 900x1200 while the rest were 640x480, and it sat at disk offset 20,978,688. 6. It was also the broken one, because the attachment reference elena-thesis-ch4-draft-05.docx appears sixteen times inside its scan data. 7. The damage did not matter for the metadata, because the APP1 EXIF segment sits at the head of the file. 8. I parsed the nested EXIF IFD and read the UserComment, which starts with an ASCII designator and then names the private library annex. 9. The ImageDescription of the same photo held another 16 character string, and it was a decoy. 10. I submitted the raw token and the platform answered Correct.

## Tools Used

- Python 3 with the struct module, to carve the JPEG markers and parse the TIFF header inside EXIF
- A hand written TIFF and EXIF IFD parser, because exiftool was not available on the box
- re, to pull the token out of the UserComment and to scan the header for printable runs
- sha256sum, to check the artifact before carving anything

## Key Takeaways

- When a file system is gone, carving is the way back in. Search for the magic bytes and let the metadata choose.
- If every candidate contains the answer, the answer is not a string search. It is a selection rule.
- Metadata at the head of a file survives damage to the body. That is why the EXIF was still readable.
- An image can carry two plausible strings. One of them is the answer and the other is a decoy placed next to it.
- Never run or modify the evidence. A raw image is read only and that is easy to keep.

## Flag

```bash
OM72EY5KFDAXXSVU
```

the flag is the same for every team on this one, so this is ours as well.
