# Everything Left Open - POCTF Writeup

**Challenge:** Everything Left Open  
**Category:** Forensics  
**Wave:** 1  
**Points:** 67  
**Flag:** `POCTF{109.2109.4LYACMSOIB67VDR6.FWH34M4F4ZU52AKM4GNGQQFSCS}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A hotel security officer bagged a laptop that a guest walked away from, and it was still unlocked with the browser open and a form half filled in. An outside IT firm zipped it up and handed it over. The hint in the prompt text is that the flag is in that session, but that you should pay attention to the details. The last active tab of the profile holds form data that was typed but never submitted, and that is where the flag lives.

## Hints

A browser that was killed mid-form keeps what was typed even if the form was never sent. The session store in a Firefox profile is not plain JSON. Check the first bytes before you parse it.

## Background Knowledge

- A Firefox profile keeps places.sqlite for history and bookmarks, formhistory.sqlite for saved form fields, logins.json for stored passwords and prefs.js for settings.
- sessionstore-backups/recovery.jsonlz4 holds the live session, including the text of any form the user had typed but not submitted.
- The .jsonlz4 file is a MOZ_LZ4 container: the magic bytes mozLz40\0, then a uint32 little endian uncompressed size, then one raw LZ4 block.
- The LZ4 block format is a sequence of tokens. The high nibble of a token is the literal length, the low nibble is the match length, and a two byte little endian offset points back into the output.
- A base32 body part is A-Z plus 2-7, so the digits 0, 1, 8 and 9 never appear in a flag.

## Solution

### Step 1: Unpack the profile and check the digest

The archive is a Firefox profile, not a disk image, so this is a file level job. The digest I get is the same one printed on the challenge page, which is a good sign. The profile is small and every file in it is worth a look, but the interesting one is in the sessionstore-backups folder.

![Terminal session](assets/everything-left-open/session-1.png)

```bash
┌──(zham㉳kali)-[~/everything-left-open]
└─$ sha256sum left-open-profile-team-2109.zip
e2985c44fd213348dd2c8e38836336edbbdd77368bbfb99a1dd3a9815045b554  left-open-profile-team-2109.zip
└─$ unzip -q left-open-profile-team-2109.zip
└─$ find k-vance-profile -type f -printf '%10s  %p\n'
      8192  k-vance-profile/formhistory.sqlite
      1017  k-vance-profile/logins.json
     12288  k-vance-profile/places.sqlite
       212  k-vance-profile/prefs.js
       588  k-vance-profile/sessionstore-backups/recovery.jsonlz4
```

### Step 2: Look at the decoys before the session store

I checked the obvious places first so I did not get pulled into them. The passwords in logins.json claim to be encrypted, but they are only base64, so e.marchetti@hollis.edu, anon-analyst and hunter2 are all readable in one pass. There is also a bookmark called flag draft (do not lose), but it points at the Hollis special collections page for the LSSF papers and it holds no flag. places.sqlite has a visit to the Wikipedia page for LZ4, which told me the container format I was dealing with.

![Terminal session](assets/everything-left-open/session-2.png)

```bash
┌──(zham㉳kali)-[~/everything-left-open]
└─$ python3 -c "import json,base64;d=json.load(open('k-vance-profile/logins.json'));\
[print(base64.b64decode(l['encryptedUsername']).decode(), '|', base64.b64decode(l['encryptedPassword']).decode()) for l in d['logins']]"
e.marchetti@hollis.edu | MnDayW3dnesd@y7
anon-analyst | hunter2
└─$ sqlite3 k-vance-profile/places.sqlite "select title,url from moz_bookmarks;"
flag draft (do not lose)|https://hollis.edu/special-collections/lssf-papers
└─$ sqlite3 k-vance-profile/places.sqlite "select url from moz_places where url like '%LZ4%';"
https://en.wikipedia.org/wiki/LZ4_(compression_algorithm)
```

### Step 3: Decode the MOZ_LZ4 container

The session store is not JSON, it is a MOZ_LZ4 container. The first eight bytes are the magic, then a four byte little endian length of the uncompressed data, then one raw LZ4 block. Here the uncompressed size is 658 bytes. The LZ4 block has to be decoded before it can be parsed as JSON, and the raw format is simple enough to write by hand if the lz4 module is not installed.

![Terminal session](assets/everything-left-open/session-3.png)

```bash
┌──(zham㉳kali)-[~/everything-left-open]
└─$ xxd -l 32 k-vance-profile/sessionstore-backups/recovery.jsonlz4
00000000: 6d6f 7a4c 7a34 3000 9202 0000 f325 7b22  mozLz40......%{"
00000010: 7665 7273 696f 6e22 3a20 5b22 7365 7373  version": ["sess
└─$ python3 -c "import struct;d=open('k-vance-profile/sessionstore-backups/recovery.jsonlz4','rb').read();\
print(d[:8], struct.unpack('<I', d[8:12])[0])"
b'mozLz40\x00' 658
```

### Step 4: Read the last active tab and its form data

After the decode there is one window, one tab and one entry. The entry points at the SPR catalogue page for the apparatus provenance record, and it carries a formdata object with four fields: workstation, analyst-name, artifact-flag and case-notes. The artifact-flag field holds the flag. This is the only POCTF string in the whole session store, and neither places.sqlite nor formhistory sqlite has another one.

![Terminal session](assets/everything-left-open/session-4.png)

```bash
┌──(zham㉳kali)-[~/everything-left-open]
└─$ python3 solve_everything_left_open.py
raw size: 588 magic: b'mozLz40\x00'
decompressed: 658
top-level keys: ['version', 'windows']
=== flag-shaped strings ===
  /windows/[0]/tabs/[0]/entries/[0]/formdata/id/artifact-flag = 'POCTF{109.2109.4LYACMSOIB67VDR6.FWH34M4F4ZU52AKM4GNGQQFSCS}'
=== tabs / formdata ===
--------------------------------------------------------------------------------
window 0 tab 0  state=None  index=None
  entries:
    url='https://catalog.spr.org.uk/apparatus/provenance/lssf'
    title='LSSF Apparatus, Provenance & Loan History'
```

### Step 5: Dump the whole form and confirm it

I printed the full decoded session store so I could read the four fields as a human wrote them. The workstation is the Hollis office desktop, the analyst is K. Vance, and the case notes point at the Marchetti docket. That all lines up with the README in the artifact.

![Terminal session](assets/everything-left-open/session-5.png)

```bash
┌──(zham㉳kali)-[~/everything-left-open]
└─$ python3 -m json.tool recovery.json | head -40
{
    "version": [
        "sessionrestore",
        1
    ],
    "windows": [
        {
            "tabs": [
                {
                    "entries": [
                        {
                            "url": "https://catalog.spr.org.uk/apparatus/provenance/lssf",
                            "title": "LSSF Apparatus, Provenance & Loan History",
                            "formdata": {
                                "id": {
                                    "workstation": "hollis-office-desktop-elena",
                                    "analyst-name": "K. Vance",
                                    "artifact-flag": "POCTF{109.2109.4LYACMSOIB67VDR6.FWH34M4F4ZU52AKM4GNGQQFSCS}",
                                    "case-notes": "Subject: E. Marchetti disappearance. Chain of custody initiated 2026-06-29. See docket MARCHETTI/2026-14."
                                }
                            },
                            "scroll": "0,240"
                        }
                    ],
                    "lastAccessed": 1782753382000,
                    "userTypedValue": "https://catalog.spr.org.uk/apparatus/provenance/lssf",
                    "userTypedClear": 0
                }
            ],
            "selected": 1
        }
    ]
}
```

### Step 6: Submit

The artifact-flag field is the flag, in the usual POCTF shape with the id, the team id and two base32 body parts. I submitted it and the platform answered Correct.

![Terminal session](assets/everything-left-open/session-6.png)

```bash
┌──(zham㉳kali)-[~/everything-left-open]
└─$ cat flag.txt
POCTF{109.2109.4LYACMSOIB67VDR6.FWH34M4F4ZU52AKM4GNGQQFSCS}
└─$ submit
-> 'correct' and the challenge is solved
```

![Everything Left Open](assets/everything-left-open/figure-1.png)

![Everything Left Open](assets/everything-left-open/figure-2.png)

Everything Left Open, session store recovery

## Alternative Solve Methods

### Method 1: The Script (automated)

The script decodes the MOZ_LZ4 container with a small LZ4 block decompressor, then walks the decoded JSON and prints every flag shaped string it finds, followed by the tab and the form fields of the last active tab.

```bash
"""POCTF 2026 - Everything Left Open (id 109, Forensics).
Target: k-vance-profile/sessionstore-backups/recovery.jsonlz4
MOZ_LZ4 container: b"mozLz40\\0" + uint32 LE uncompressed size + raw LZ4 block.
The unsubmitted form data of the last active tab holds the flag in an "artifact-flag" field.
"""
import json, os, struct, sys, zipfile
ART = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p109\art"
TARGET = os.path.join(ART, "k-vance-profile", "sessionstore-backups", "recovery.jsonlz4")
def lz4_block_decompress(src, out_len):
    """Minimal LZ4 block-format decompressor."""
    out = bytearray()
    i = 0
    n = len(src)
    while i < n:
        token = src[i]
        i += 1
        lit_len = token >> 4
        if lit_len == 15:
            while True:
                b = src[i]
                i += 1
                lit_len += b
                if b != 255:
                    break
        out += src[i:i + lit_len]
        i += lit_len
        if i >= n:
            break
        offset = src[i] | (src[i + 1] << 8)
        i += 2
        match_len = token & 0x0F
        if match_len == 15:
            while True:
                b = src[i]
                i += 1
                match_len += b
                if b != 255:
                    break
        match_len += 4
        start = len(out) - offset
        if offset == 0:
            raise ValueError("bad offset 0")
        for k in range(match_len):
            out.append(out[start + k])
    if len(out) != out_len:
        print("  [warn] decompressed %d bytes, header said %d" % (len(out), out_len))
    return bytes(out)
def moz_lz4_decode(data):
    if data[:8] != b"mozLz40\x00":
        raise ValueError("not a mozLz40 file, magic=%r" % data[:8])
    out_len = struct.unpack("<I", data[8:12])[0]
    body = data[12:]
    try:
        import lz4.block  # optional
        return lz4.block.decompress(body, uncompressed_size=out_len)
    except Exception:
        pass
    return lz4_block_decompress(body, out_len)
def walk(obj, path=""):
    """Yield (path, key, value) for every scalar in a nested structure."""
    if isinstance(obj, dict):
        for k, v in obj.items():
            yield from walk(v, path + "/" + str(k))
    elif isinstance(obj, list):
        for i, v in enumerate(obj):
            yield from walk(v, path + "/[%d]" % i)
    else:
        yield (path, obj, obj)
def main():
    raw = open(TARGET, "rb").read()
    print("raw size:", len(raw), "magic:", raw[:8])
    plain = moz_lz4_decode(raw)
    print("decompressed:", len(plain))
    data = json.loads(plain.decode("utf8"))
    print("top-level keys:", list(data.keys()))
    with open(os.path.join(os.path.dirname(ART), "recovery.json"), "w", encoding="utf8") as f:
        json.dump(data, f, indent=1)
    # 1) look for anything flag-shaped
    print("\n=== flag-shaped strings ===")
    for path, key, val in walk(data):
        if isinstance(val, str) and ("POCTF" in val or "flag" in val.lower()):
            print("  %s = %r" % (path, val))
    # 2) dump every form data entry of every tab
    print("\n=== tabs / formdata ===")
    windows = data.get("windows") or []
    for wi, win in enumerate(windows):
        tabs = win.get("tabs") or []
        for ti, tab in enumerate(tabs):
            print("-" * 80)
            print("window %d tab %d  state=%r  index=%s" % (wi, ti, tab.get("state"), tab.get("index")))
            print("  entries:")
            for e in tab.get("entries") or []:
                print("    url=%r" % e.get("url"))
                print("    title=%r" % e.get("title"))
            fd = tab.get("formdata") or {}
            for field, entries in (fd.get("entries") or {}).items():
                print("    FIELD %r -> %r" % (field, entries))
            for extra in ("formdata", "storage"):
                if extra in tab and extra != "formdata":
                    print("    %s=%r" % (extra, tab[extra]))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the profile and checked the digest against the one printed on the challenge page, and they matched. 2. I read logins.json first and saw that the encrypted fields were only base64, so I wrote them down and moved on. 3. The bookmark called flag draft (do not lose) turned out to point at a Hollis library page with no flag in it. 4. places.sqlite had a visit to the Wikipedia article on LZ4, which told me the session store was compressed. 5. I hexdumped recovery.jsonlz4 and saw the mozLz40 magic followed by the uncompressed size, so it was a MOZ_LZ4 container. 6. I decoded the raw LZ4 block by hand, because the format is simple and the lz4 module was not installed. 7. The decoded JSON had one window, one tab and one entry on the SPR catalogue provenance page. 8. The entry carried formdata.id with four fields, and the artifact-flag field held the flag. 9. It was the only POCTF string in the session store and neither places.sqlite nor formhistory.sqlite had another one.

## Tools Used

- Python 3 with the json and struct modules, to parse the container and the decoded session store
- A hand written LZ4 block decompressor, because the raw format is small and the module was not there
- sqlite3 the command line client, for the places.sqlite bookmarks and history
- xxd, to read the container header before guessing the format

## Key Takeaways

- A browser killed mid-form keeps the typed text. The last active tab is where the interesting data is.
- Check the first bytes of a file before you trust its extension. The .jsonlz4 was not JSON.
- Firefox encrypted fields are only as strong as the master password. Here they were plain base64.
- A bookmark with a tempting name is not evidence. Follow where it actually points.
- Read the history for hints about the format. A visit to the LZ4 article was the clue that made the container obvious.

## Flag

```bash
POCTF{109.2109.4LYACMSOIB67VDR6.FWH34M4F4ZU52AKM4GNGQQFSCS}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
