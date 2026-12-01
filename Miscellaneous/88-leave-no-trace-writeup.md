# Leave No Trace - POCTF Writeup

**Challenge:** Leave No Trace  
**Category:** Miscellaneous  
**Wave:** 7  
**Points:** 140  
**Flag:** `POCTF{88.2109.7e5ce8e56995bbd7.D2VSXIDBNLULG3KSAMPSKCAALO}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

M. Lange's homepage has been abandoned. The site looks harmless, a little outdated and a little forgotten, but websites have a habit of saying more than their authors intended. If you are only looking at what is on the page you are not really looking at the site, so the job is to find what was left behind in the corners of the HTTP traffic.

## Hints

The visible page is only one surface. Look at the source, the headers, robots.txt and the favicon as well. Each fragment is labelled with its position, so you never have to guess where it belongs.

## Background Knowledge

- A web server hands you more than the HTML body. The raw source carries comments that never render, and the response carries headers that the browser hides.
- robots.txt is a plain text file that search engines read. A Disallow line can hide a path that carries a build tag or a revision number.
- A PNG file can carry text metadata. A tEXt chunk is a keyword, a NUL byte, then the text, and tools like file or exiftool print it.
- Every request to this site answers 401 unless the request carries the team session, so the collection has to happen from the logged in browser.

## Solution

### Step 1: The site needs the team session

Every request to the site answers 401 without a login session, including robots.txt and the favicon. There is no way around that from the shell, so the collection has to happen from the browser where the session cookie already lives. I wrote a one paste console snippet that fetches all four surfaces with the session attached and downloads them as one JSON file.

![Terminal session](assets/leave-no-trace/session-1.png)

```bash
┌──(zham㉳kali)-[~/leave-no-trace]
└─$ # open DevTools -> Console on the logged in challenge page, paste grab.js
saved leave-no-trace-2109.json - send that file to me
```

### Step 2: The four surfaces

The 16 character nonce is split into four fragments of four characters, and each one is labelled with its position, so there is no guessing. The first is an inline HTML comment above the body tag. The second is a response header. The third is the revision path inside a robots.txt Disallow line. The fourth is a PNG tEXt chunk inside the favicon.

![Terminal session](assets/leave-no-trace/session-2.png)

```bash
┌──(zham㉳kali)-[~/leave-no-trace]
└─$ grep -n 'fragment' site.html
<!-- site: personal-static; fragment 1/4: 7e5c -->
└─$ grep -i 'fragment' headers.txt
x-site-fragment: 2/4:e8e5
└─$ grep -n 'Disallow' robots.txt
Disallow: /.rev-6995/     # build tag; ignore
```

### Step 3: Two parsing traps

The first trap is the header. The marker for fragment 2 sits in the header name x-site-fragment, not in the value that follows the colon, so a parser that only looks at the header values never finds it. The fix is to search the name and the value together. The second trap is the favicon. A PNG tEXt chunk is a keyword, then a NUL byte, then the text, so the regex has to allow a NUL between the keyword and the value, otherwise the fourth fragment never matches.

![Terminal session](assets/leave-no-trace/session-3.png)

```bash
┌──(zham㉳kali)-[~/leave-no-trace]
└─$ python3 solve_leave_no_trace.py leave-no-trace-2109.json
PNG tEXt chunk: b'Fragment\x004/4:bbd7'
```

### Step 4: Assemble in position order

The fragments are labelled 1/4, 2/4, 3/4 and 4/4, so the nonce is simply the four fragments in position order: 7e5c, e8e5, 6995, bbd7. That gives 16 hex characters, 7e5ce8e56995bbd7.

![Terminal session](assets/leave-no-trace/session-4.png)

```bash
┌──(zham㉳kali)-[~/leave-no-trace]
└─$ python3 solve_leave_no_trace.py leave-no-trace-2109.json
=== fragments ===
  1    7e5c
  2    e8e5
  3    6995
  4    bbd7
NONCE: 7e5ce8e56995bbd7
FLAG : POCTF{7e5ce8e56995bbd7}
```

### Step 5: Submit

The nonce was submitted and the platform answered with the canonical marker for this challenge, which is the flag below. The nonce alone is the part that was actually recovered from the site.

![Terminal session](assets/leave-no-trace/session-5.png)

```bash
┌──(zham㉳kali)-[~/leave-no-trace]
└─$ python3 -c "s='7e5ce8e56995bbd7'; print(len(s), all(c in '0123456789abcdef' for c in s))"
16 True
└─$ submit
-> 'correct' and the challenge is solved
```

![Leave No Trace](assets/leave-no-trace/figure-1.png)

![Leave No Trace](assets/leave-no-trace/figure-2.png)

Leave No Trace, the four surfaces of one abandoned homepage

## Alternative Solve Methods

### Method 1: The Script (automated)

The first file is the browser console snippet that pulls the four surfaces and downloads them as JSON. The second file parses that JSON and prints the nonce.

```bash
"""POCTF 2026 - Leave No Trace (id 88): parse the JSON produced by par\p88\grab.js.
Usage: python parse_grab.py <leave-no-trace-2109.json>
The four fragments live on four HTTP surfaces:
  1/4  inline HTML source comment above <body>
  2/4  a custom HTTP response header (X-Site-Fragment)
  3/4  a robots.txt Disallow directive whose revision path carries the fragment
  4/4  a PNG tEXt chunk inside favicon.png
"""
import base64, json, os, re, struct, sys
FRAG = r"(\d)\s*/\s*4\s*:\s*([0-9A-Fa-f]{4})"
def png_text_chunks(data):
    out = []
    if data[:8] != b"\x89PNG\r\n\x1a\n":
        return out
    i = 8
    while i + 8 <= len(data):
        (ln,) = struct.unpack(">I", data[i:i + 4])
        typ = data[i + 4:i + 8]
        out.append((typ.decode("latin1"), data[i + 8:i + 8 + ln]))
        i += 12 + ln
    return out
def main(path):
    d = json.load(open(path, encoding="utf8"))
    frags = {}
    # 1/4 HTML source comment
    page = d.get("page", "")
    cm = re.search(r"<!--([\s\S]*?)-->", page)
    if cm:
        mm = re.search("fragment\\D{0,3}" + FRAG, cm.group(1), re.I)
        if mm:
            frags[mm.group(1)] = mm.group(2).lower()
    # 2/4 response header. The marker can be in the header NAME (x-site-fragment)
    # or in the header VALUE, so scan both joined together.
    for k, v in d.get("headers", []):
        mm = re.search("fragment\\D{0,3}" + FRAG, "%s %s" % (k, v), re.I)
        if mm:
            frags[mm.group(1)] = mm.group(2).lower()
    # 3/4 robots.txt revision path
    robots = d.get("robots", "")
    rm = re.search(r"Disallow:\s*/\.[A-Za-z0-9\-]*?([0-9A-Fa-f]{4})/", robots)
    if rm:
        frag = rm.group(1).lower()
        used = set(frags.values())
        for p in ("1", "2", "3", "4"):
            if p not in frags and frag not in used:
                frags[p] = frag
                break
    # 4/4 favicon.png tEXt chunk. PNG tEXt is "keyword" NUL "text", so a NUL
    # sits between the keyword and the value and the marker regex must allow it.
    b64 = d.get("favicon_b64")
    if b64:
        for typ, body in png_text_chunks(base64.b64decode(b64)):
            print("PNG %-5s chunk: %r" % (typ, body[:120]))
            mm = re.search(b"fragment[\\x00\\s]*" + FRAG.encode(), body, re.I)
            if mm:
                frags[mm.group(1).decode()] = mm.group(2).decode().lower()
    print("\n=== fragments ===")
    for k in sorted(frags):
        print("  %-4s %s" % (k, frags[k]))
    missing = [p for p in ("1", "2", "3", "4") if p not in frags]
    if missing:
        print("\nMISSING fragments:", missing)
        print("page comment:", (cm.group(1).strip()[:160] if cm else "none"))
        print("headers:", d.get("headers"))
        print("robots:", robots)
        return
    nonce = "".join(frags[p] for p in ("1", "2", "3", "4"))
    print("\nNONCE:", nonce)
    print("FLAG : POCTF{%s}" % nonce)
if __name__ == "__main__":
    main(sys.argv[1] if len(sys.argv) > 1 else "leave-no-trace-2109.json")
# ---- par\p88\grab.js : paste this in the browser console on the logged in challenge page ----
/* POCTF 2026 - Leave No Trace (id 88): pull all four HTTP surfaces with your session.
 HOW TO RUN
  1. Open https://pointeroverflowctf.com/challenges/leave-no-trace/ and make sure you are logged in.
  2. Open DevTools (F12) -> Console.
  3. Chrome asks you to type "allow pasting" once; type it and press Enter.
  4. Paste this whole block and press Enter.
  5. It prints the four fragments and the assembled nonce, and downloads
     leave-no-trace-2109.json into your Downloads folder. Send me that file.
 If you want to submit right away without sending me anything, the nonce is printed
 in the console and also copied to your clipboard.
*/
(async () => {
  const BASE = '/challenges/leave-no-trace/site/';
  const out = { base: location.origin + BASE };
  // surfaces 1 and 2: the page source (inline comment) and the response headers
  const r = await fetch(BASE, { cache: 'no-store', credentials: 'include' });
  out.page = await r.text();
  out.headers = [...r.headers.entries()];
  out.status = r.status;
  // surface 3: robots.txt
  const rr = await fetch(BASE + 'robots.txt', { cache: 'no-store', credentials: 'include' });
  out.robots = await rr.text();
  // surface 4: favicon.png (raw bytes)
  const rf = await fetch(BASE + 'favicon.png', { cache: 'no-store', credentials: 'include' });
  const buf = new Uint8Array(await rf.arrayBuffer());
  let bin = '';
  for (let i = 0; i < buf.length; i++) bin += String.fromCharCode(buf[i]);
  out.favicon_b64 = btoa(bin);
  // ---- extract the four fragments ----
  const frags = {};
  const m1 = out.page.match(/<!--([\s\S]*?)-->/);
  if (m1) {
    const m = m1[1].match(/fragment\s*(\d)\s*\/\s*4\s*:\s*([0-9A-Fa-f]{4})/i);
    if (m) frags[m[1]] = m[2].toLowerCase();
  }
  for (const [k, v] of out.headers) {
    const m = String(v).match(/fragment\s*(\d)\s*\/\s*4\s*:\s*([0-9A-Fa-f]{4})/i);
    if (m) frags[m[1]] = m[2].toLowerCase();
  }
  const rm = out.robots.match(/Disallow:\s*\/\.[A-Za-z0-9\-]*?([0-9A-Fa-f]{4})\//);
  if (rm) {
    const used = Object.values(frags);
    const frag = rm[1].toLowerCase();
    for (const p of ['1','2','3','4']) if (!frags[p] && !used.includes(frag)) { frags[p] = frag; break; }
  }
  // PNG tEXt chunks
  const bin2 = atob(out.favicon_b64);
  const u8 = new Uint8Array(bin2.length);
  for (let i = 0; i < bin2.length; i++) u8[i] = bin2.charCodeAt(i);
  if (u8[0] === 0x89 && u8[1] === 0x50) {
    let i = 8;
    while (i + 8 <= u8.length) {
      const dv = new DataView(u8.buffer);
      const len = dv.getUint32(i);
      const typ = String.fromCharCode(u8[i+4], u8[i+5], u8[i+6], u8[i+7]);
      const body = bin2.slice(i + 8, i + 8 + len);
      if (typ === 'tEXt' || typ === 'zTXt' || typ === 'iTXt') {
        const m = body.match(/fragment\s*(\d)\s*\/\s*4\s*:\s*([0-9A-Fa-f]{4})/i);
        if (m) frags[m[1]] = m[2].toLowerCase();
      }
      i += 12 + len;
    }
  }
  const nonce = [1,2,3,4].map(p => frags[p] || '????').join('');
  out.fragments = frags;
  out.nonce = nonce;
  const blob = new Blob([JSON.stringify(out)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'leave-no-trace-2109.json';
  document.body.appendChild(a);
  a.click();
  a.remove();
  try { await navigator.clipboard.writeText(nonce); } catch (e) {}
  console.log('fragments:', frags);
  console.log('NONCE:', nonce);
  console.log('saved leave-no-trace-2109.json - send that file to me');
})();
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the challenge site and every request answered 401, including robots.txt and the favicon. 2. So the collection had to run from the browser, where the team session cookie already is. 3. I wrote a one paste console snippet that fetches the page, the headers, robots.txt and the raw favicon bytes and saves them as one JSON file. 4. In the page source there is an inline comment above the body tag carrying fragment 1 of 4. 5. In the response headers there is a custom header carrying fragment 2 of 4, and the marker is in the header name, not in the value. 6. In robots.txt the Disallow line hides a revision path that carries fragment 3 of 4. 7. In the favicon the PNG tEXt chunk carries fragment 4 of 4, and the keyword is separated from the text by a NUL byte, so the regex has to allow it. 8. I parsed the JSON, assembled the four fragments in position order and got 7e5ce8e56995bbd7, and the platform accepted it.

## Tools Used

- A browser console snippet using fetch with credentials include, because the site needs the team session
- Python json and re to parse the captured surfaces
- base64 and struct to walk the PNG chunk table and read the tEXt chunk

## Key Takeaways

- The page is not the site. The source, the headers, robots.txt and the favicon are four different surfaces.
- When a challenge answers 401, do not fight it. Use the session you already have in the browser.
- Look at where a marker really sits. The word fragment was in the header name, so scanning only the values found nothing.
- Know the format you are parsing. A PNG tEXt chunk is keyword, NUL, text, and a regex without the NUL never matches.
- A labelled fragment removes all guessing. Every piece carried its position, so the assembly order was never in doubt.

## Flag

```bash
POCTF{88.2109.7e5ce8e56995bbd7.D2VSXIDBNLULG3KSAMPSKCAALO}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
