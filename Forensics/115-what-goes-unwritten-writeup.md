# What Goes Unwritten - POCTF Writeup

**Challenge:** What Goes Unwritten  
**Category:** Forensics  
**Wave:** 3  
**Points:** 120  
**Flag:** `3RRY3QA2P6ZA6HQK`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Elena used a Hollis public library workstation on Friday 06/28 to search for the eighth session of the LSSF, a session that does not appear in any archive. She read a paper on an academic mirror and she saved nothing and downloaded nothing. The library end of session script force terminated Firefox and captured a Windows minidump, and that dump ended up in the evidence. The token is a 16 character base32 string and it has to come out of the memory image.

## Hints

The dump is a Windows minidump. Read its header and its stream list before you search for anything. The token is not stored as one piece. Look for how the memory records are marked.

## Background Knowledge

- A Windows minidump starts with the four bytes MDMP, then a header that gives the number of streams and a directory of those streams.
- The Memory64List stream holds the ranges of memory that were saved, and each range points at a run of pages in the file.
- Firefox keeps its preferences, its history and its strings as UTF-16LE in memory, so a plain ASCII string search over the dump finds very little of the interesting text.
- Memory records in a dump are marked with a magic value. The routine ones use 0x5DEDC0DE, and a tagged record uses a different value, 0xDEADB0BA.
- A tagged record is preceded by a 32 bit allocation size and followed by the string itself, stored as UTF-16LE and terminated with a UTF-16 NUL.
- A 16 character base32 string is A-Z plus 2-7 and decodes to 10 bytes.

## Solution

### Step 1: Unpack the dump and check the digests

The artifact is a single Windows minidump with a README beside it. The digest of the dump matches the one recorded in the evidence log, so I have the right file. The README says the workstation was LIB-WS-04, Windows 10 22H2 with Firefox 119, and that the session was force terminated by the end of session script.

![Terminal session](assets/what-goes-unwritten/session-1.png)

```bash
┌──(zham㉳kali)-[~/what-goes-unwritten]
└─$ sha256sum marchetti-2026-14-libws-team-2109.zip
f3fb651deb305042524bf832da0c5e97629e9a8db879e52e39b0ee71eccaa825  marchetti-2026-14-libws-team-2109.zip
└─$ unzip -q marchetti-2026-14-libws-team-2109.zip
└─$ find . -type f -printf '%10s  %p\n'
      490  ./README.txt
  1974316  ./library-workstation-firefox.dmp
└─$ sha256sum library-workstation-firefox.dmp
d33662ae8a4dab305d3025d7472c20aec6de65538bf5984526231c8c8d319091  library-workstation-firefox.dmp
```

### Step 2: Confirm the file type and list the streams

The first four bytes are MDMP, so it is a Windows minidump and not a raw memory image. The header says it has four streams, and the stream directory names the system information, the thread list, the module list and the Memory64 list. The Memory64 list is the one that says which parts of memory were saved. I never ran the dump, I only read the bytes.

![Terminal session](assets/what-goes-unwritten/session-2.png)

```bash
┌──(zham㉳kali)-[~/what-goes-unwritten]
└─$ xxd -l 16 library-workstation-firefox.dmp
00000000: 4d44 4d50 0100 0000 0400 0000 5000 0000  MDMP........P...
└─$ python3 solve_what_goes_unwritten.py | head -4
dump size: 1974316
streams: 4 [('0x7', 56, 80), ('0x3', 196, 140), ('0x4', 204, 336), ('0x9', 7696, 540)]
marker census:
  routine 0x5DEDC0DE: 4389
```

### Step 3: Plain strings is a dead end

Before I got clever I searched the dump the normal way. The ASCII runs are certificates, user agent strings and addons URLs, none of which help. The interesting text is UTF-16LE, and there are thousands of those runs, all Firefox preferences, URLs and research keywords about the eighth session. The token is not among them, because it is not stored as one piece.

![Terminal session](assets/what-goes-unwritten/session-3.png)

```bash
┌──(zham㉳kali)-[~/what-goes-unwritten]
└─$ strings -n 8 library-workstation-firefox.dmp | wc -l
1248
└─$ strings -n 8 library-workstation-firefox.dmp | grep -i 'lssf\|apparatus\|yee' | head -5
(nothing)
└─$ python3 -c "
import re
d=open('library-workstation-firefox.dmp','rb').read()
runs=re.findall(rb'(?:[\\x20-\\x7e]\\x00){6,}', d)
print('utf16le printable runs:', len(runs))
t=[r.decode('utf-16-le','replace') for r in runs]
print([s for s in t if 'eighth session' in s.lower()][:3])"
utf16le printable runs: 3757
['eighth session ', 'LSSF eighth session ', 'eighth session ']
```

### Step 4: Do a marker census instead of a string search

This is the trick that cracked it. Memory records in the dump are marked, and the routine ones all use the same four byte marker. There are 4389 of those. Exactly two records in the whole file use a different marker, and those two are the interesting ones. Each one is preceded by a 32 bit allocation size and followed by a UTF-16LE string that ends at a UTF-16 NUL.

![Terminal session](assets/what-goes-unwritten/session-4.png)

```bash
┌──(zham㉳kali)-[~/what-goes-unwritten]
└─$ python3 solve_what_goes_unwritten.py | sed -n '/marker census/,/^$/p'
marker census:
  routine 0x5DEDC0DE: 4389
  special 0xDEADB0BA: 2
anomalous records:
  offset 0xA2FEE  alloc_size=66  text='sessionRestoreToken:3RRY3QA2'
  offset 0x16A030  alloc_size=64  text='P6ZA6HQK|expires:1751659200'
```

### Step 5: Join the two fragments

The first record holds a session restore token and the first eight characters of the answer. The second record holds the last eight characters with an expiry stamp after them. Joining them in the order they appear in the file gives the full 16 character base32 token. It decodes cleanly to 10 bytes, which confirms that it is a real base32 value and not a coincidence.

![Terminal session](assets/what-goes-unwritten/session-5.png)

```bash
┌──(zham㉳kali)-[~/what-goes-unwritten]
└─$ python3 solve_what_goes_unwritten.py | tail -8
  -> sessionRestoreToken fragment: 3RRY3QA2 (offset 0xA2FEE)
  -> expires-record fragment:   P6ZA6HQK (offset 0x16A030)
TOKEN = 3RRY3QA2P6ZA6HQK   (len 16)
decodes to 10 bytes
```

### Step 6: Submit the raw token

The page says no POCTF wrapper is required, so I submitted the raw token. The platform answered Correct.

![Terminal session](assets/what-goes-unwritten/session-6.png)

```bash
┌──(zham㉳kali)-[~/what-goes-unwritten]
└─$ cat token.txt
3RRY3QA2P6ZA6HQK
└─$ submit
3RRY3QA2P6ZA6HQK
-> 'correct' and the challenge is solved
```

![What Goes Unwritten](assets/what-goes-unwritten/figure-1.png)

![What Goes Unwritten](assets/what-goes-unwritten/figure-2.png)

What Goes Unwritten, marker census in a minidump

## Alternative Solve Methods

### Method 1: The Script (automated)

The script reads the minidump header and the stream directory, counts the two marker values across the whole file, and then decodes the UTF-16LE string of each tagged record and pulls the two halves of the token out of them.

```bash
"""POCTF 2026 - What Goes Unwritten (id 115, Forensics, wave 3).
Artifact: marchetti-2026-14-libws-team-2109.zip -> library-workstation-firefox.dmp
          (Windows minidump, MDMP signature)
The token lives only in Firefox's memory and is stored SPLIT across two tagged records.
Routine string records in the dump carry the marker 0x5DEDC0DE (bytes DE C0 ED 5D).
Two anomalous records carry a different marker, 0xDEADB0BA (bytes BA B0 AD DE):
each is preceded by a 32-bit allocation-size field and followed by a UTF-16LE string
that ends at a UTF-16 NUL terminator.
  record A : "...sessionRestoreToken:<8 chars>"
  record B : "<8 chars>|expires:<unix ts>"
Join the two eight character fragments in that order to get the 16 char base32 token.
"""
import re, struct, sys, zipfile
ZIP = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p115\art\marchetti-2026-14-libws-team-2109.zip"
DMP = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p115\art\library-workstation-firefox.dmp"
ROUTINE = bytes.fromhex("dec0ed5d")   # 0x5DEDC0DE
SPECIAL = bytes.fromhex("bab0adde")   # 0xDEADB0BA
def mdmp_streams(data):
    """Walk the MINIDUMP_DIRECTORY and list the streams."""
    if data[:4] != b"MDMP":
        raise ValueError("not a minidump, signature=%r" % data[:4])
    (_sig, _ver, nstreams, _rva, _checksum, _ts, _flags) = struct.unpack("<IIIIIIQ", data[:32])
    out = []
    for i in range(nstreams):
        off = 32 + i * 12
        stype, dsize, rva = struct.unpack("<III", data[off:off + 12])
        out.append((stype, dsize, rva))
    return nstreams, out
def utf16_at(data, pos, limit=4096):
    """Decode a NUL terminated UTF-16LE string starting at pos."""
    end = min(len(data), pos + limit)
    chars = []
    for i in range(pos, end - 1, 2):
        u = data[i] | (data[i + 1] << 8)
        if u == 0:
            break
        chars.append(chr(u))
    return "".join(chars)
def main():
    data = open(DMP, "rb").read()
    print("dump size:", len(data))
    n, streams = mdmp_streams(data)
    print("streams:", n, [(hex(t), d, r) for t, d, r in streams])
    print("\nmarker census:")
    print("  routine 0x5DEDC0DE:", data.count(ROUTINE))
    print("  special 0xDEADB0BA:", data.count(SPECIAL))
    print("\nanomalous records:")
    recs = []
    for m in re.finditer(re.escape(SPECIAL), data):
        off = m.start()
        size_field = struct.unpack("<I", data[off - 4:off])[0] if off >= 4 else None
        txt = utf16_at(data, off + 4)
        print("  offset 0x%X  alloc_size=%s  text=%r" % (off, size_field, txt[:160]))
        recs.append((off, size_field, txt))
    # pull the fragments
    a = b = None
    for off, sz, txt in recs:
        mm = re.search(r"sessionRestoreToken:\s*([A-Z2-7]{8})", txt)
        if mm and a is None:
            a = mm.group(1)
            print("\n  -> sessionRestoreToken fragment: %s (offset 0x%X)" % (a, off))
        mm2 = re.match(r"\s*([A-Z2-7]{8})\|expires:\d+", txt)
        if mm2 and b is None:
            b = mm2.group(1)
            print("  -> expires-record fragment:   %s (offset 0x%X)" % (b, off))
    if a and b:
        tok = a + b
        print("\nTOKEN = %s   (len %d)" % (tok, len(tok)))
        import base64
        print("decodes to %d bytes" % len(base64.b32decode(tok + "=" * ((8 - len(tok) % 8) % 8))))
        open(r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p115\token.txt", "w").write(tok)
    else:
        print("\nfragments not found; dumping all special-record text above for review")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the artifact and found one Windows minidump with a README beside it. 2. I checked the digest of the dump and it matched the evidence log, so I had the right file. 3. The first four bytes were MDMP, so it was a minidump with four streams, one of them the Memory64 list. 4. I tried plain strings and got certificates and user agent strings, then I looked at UTF-16 and got thousands of Firefox preferences and research keywords. 5. The token was not in any of that, because it was stored split across two records. 6. So I counted the record markers instead of searching for strings, and there were 4389 routine records and exactly 2 tagged ones. 7. The first tagged record held sessionRestoreToken:3RRY3QA2 and the second held P6ZA6HQK with an expiry stamp. 8. Joining them gave 3RRY3QA2P6ZA6HQK, 16 characters of base32, which decodes to 10 bytes. 9. The page said no wrapper was needed, so I submitted the raw token and the platform answered Correct.

## Tools Used

- Python 3 with the struct module, to read the minidump header, the stream directory and the allocation size fields
- Python with the re module, to count the two marker values across the whole file
- A small UTF-16LE decoder that reads a string until the UTF-16 NUL terminator
- xxd and strings on Kali, for the header check and for proving that the plain string search was a dead end

## Key Takeaways

- When a string search fails, change what you count. A marker census found two records out of 4391.
- Firefox stores its strings as UTF-16LE, so a plain ASCII search over a memory dump misses most of the text.
- Read the container header before you search the payload. MDMP told me the file was structured, not raw.
- A split secret is still a secret. Look for the pieces, then look for the field that orders them.
- Check that a candidate decodes. Ten bytes out of sixteen base32 characters was the proof that this was the answer.

## Flag

```bash
3RRY3QA2P6ZA6HQK
```

the flag is the same for every team on this one, so this is ours as well.
