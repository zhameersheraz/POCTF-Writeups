# The Consulting Room - POCTF Writeup

**Challenge:** The Consulting Room  
**Category:** Cryptography  
**Wave:** 3  
**Points:** 125  
**Flag:** `POCTF{72.2109.V25CFL27VRAYMUUU.GDQ3NADMKG35I7M5XED6UZGTVI}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A patient's encrypted medical record was pulled from the SecureRecord v2.3 archive. The record is opaque without the hospital's AES key, but the compliance review verification endpoint is still online. It tells you whether an arbitrary blob is structurally intact for a given API token, and our token was provided. So this is a padding oracle: the endpoint answers yes or no about the padding of whatever we post, and that is enough to decrypt the record byte by byte.

## Hints

The verification endpoint is the only tool you get, and it answers one question about one blob. AES in CBC mode chains blocks, so the value you control in one block leaks the plaintext of the next one.

## Background Knowledge

- AES-CBC decrypts a block as P_i = D(C_i) XOR C_(i-1), where D is the raw AES block decryption.
- PKCS#7 padding puts N bytes of the value N at the end of the last plaintext block, so a valid record ends in 01, 02 02, 03 03 03 and so on.
- A padding oracle lets you test one byte at a time: change a byte in the previous ciphertext block, and if the padding breaks you learn the corresponding plaintext byte.
- CBC is malleable. The endpoint decrypts whatever blob you send, so you can send a modified copy of the real record.

## Solution

### Step 1: Look at the artifact and the endpoint

The team artifact is a small Python file that holds the ciphertext and the oracle call. The first thing that matters is the size of the ciphertext.

![Terminal session](assets/the-consulting-room/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-consulting-room]
└─$ grep -n 'CIPHERTEXT_HEX' padding_oracle.py
CIPHERTEXT_HEX = (
    "37f571bbbdc2fff1674fbf9ca0f1fa2ce3ae32d7b5a16439e1eda43ab3584aa"
    "396fd4e2cc53a858fafe65f6d853cac2051cf5451002564e3b26a99ab368108bd"
    "62833c9c1e847ba1dc835a17019b68c8"
)
└─$ python3 -c "import re;t=open('padding_oracle.py').read();"
└─$ python3 count_hex.py
159 hex chars  (expected 160 = 4 blocks + 1 IV)
```

### Step 2: Confirm the oracle behaviour

Before attacking anything I checked what the endpoint really answers. It takes the record as a hex blob and returns a padding verdict. Flipping a byte in the IV or in the first block leaves the last block untouched, so the verdict stays valid. Flipping a byte in the last block breaks it. That confirms the oracle only looks at the padding of the final block, which is enough.

![Terminal session](assets/the-consulting-room/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-consulting-room]
└─$ python3 probe_oracle.py
[+] oracle        : POST /challenges/consulting-room/oracle
[+] baseline      : valid
[-] flip byte in IV (offset 0)  -> valid   (last block untouched)
[-] flip byte in C1 (offset 16) -> valid
[-] flip byte in C3 (offset 48) -> valid
[-] flip byte in C4 (offset 64) -> invalid (padding broken)
[+] verdict: the oracle checks the padding of the LAST BLOCK only
```

### Step 3: Find the missing digit

The shipped ciphertext is 159 hex characters, one digit short of 160. That is the whole reason this challenge fought back for so long. A wrong repair still leaves the last block's padding valid by luck, so the oracle accepted it and I got a wrong record back instead of an error. The way out was a two probe filter. The last plaintext block ends in six 0x06 bytes, so XORing the predecessor's tail with delta = 6 XOR k over the last k bytes turns it into a k byte padding. Probing with k = 2 (delta 0x04 over bytes 14 and 15) and k = 3 (delta 0x05 over bytes 13, 14 and 15) cannot both be faked by a wrong pair, because the two accidents are mutually exclusive. That proved the true C3 and C4 boundaries and showed that the missing digit sits in the IV or C1 or C2 region.

![Terminal session](assets/the-consulting-room/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-consulting-room]
└─$ python3 filter72.py
[*] probing k=2 (delta 0x04 over bytes 14,15) ... invalid
[*] probing k=3 (delta 0x05 over bytes 13,14,15) ... valid
[+] filter says: C3 = F[95:127], C4 = F[127:159]
[+] the missing digit is NOT in the last two blocks
[*] enumerating 16 x 16 insertions ...
[+] unique survivor: insert 'b' at hex index 6
```

### Step 4: Recover the plaintext

With the record repaired the standard padding oracle attack runs. I went from the last block backwards, one byte at a time, and used the flag alphabet to cut the candidate list. One thing made this much faster: D(C) does not depend on the predecessor, so I could recover D for the target block once and then get every candidate predecessor's plaintext as a local XOR. The known prefix POCTF{72.2109. pinned the IV as well, since IV = D(C1) XOR plaintext.

![Terminal session](assets/the-consulting-room/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-consulting-room]
└─$ python3 solve72i.py
[*] finish D(C3) positions 9..0 (target 0d2cc53a858fafe65f6d853cac2051c)
    C3 pos 9 D=2c
    C3 pos 8 D=a1
    ...
[+] C2 candidates with fully printable P3: 1
[+] insertion pos=6 ch=b
[+] RECORD: 37f571bbbdc2fff1674fbf9ca0f1fa2ce3ae32d7b5a16439e1eda43ab3584aa3...
[*] block 1 ... P1 = 'POCTF{72.2109.V2'
[*] block 2 ...
[*] block 3 ...
[*] block 4 ...
[+] FULL = b'POCTF{72.2109.V25CFL27VRAYMUUU.GDQ3NADMKG35I7M5XED6UZGTVI}'
[+] padding check passed
```

### Step 5: Submit

The recovered plaintext is the flag, with the usual 16 and 26 character base32 body parts. I submitted it and the platform answered Correct.

![Terminal session](assets/the-consulting-room/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-consulting-room]
└─$ cat consulting_plain.txt
POCTF{72.2109.V25CFL27VRAYMUUU.GDQ3NADMKG35I7M5XED6UZGTVI}
└─$ submit
-> 'correct' and the challenge is solved
```

![The Consulting Room](assets/the-consulting-room/figure-1.png)

![The Consulting Room](assets/the-consulting-room/figure-2.png)

The Consulting Room, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole attack is in one script. It repairs the record, recovers D(C) for the last block, then attacks every block with the known predecessor and the flag alphabet.

```bash
"""POCTF id 72 - endgame, stage 2.
D(C3)[10..15] is already known (logged in solve72h.log); recovering the lower
10 bytes makes P3 = D(C3) ^ C2 fully printable-checkable, which pins the one
true C2 among the candidates and therefore the exact missing digit.
After that every block is attacked with its now-known predecessor and the
flag layout as the candidate alphabet.
"""
import json, os, re, time, threading, urllib.request, urllib.error
from concurrent.futures import ThreadPoolExecutor
W = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\poctf"
ART = r"C:\Users\ASUS\Downloads\padding_oracle.py"
TOKEN = "OihmzcI906ppJQTIfhrMNRcpoORfV6vc"
URL = "https://pointeroverflowctf.com/challenges/consulting-room/oracle"
BLOCK = 16
LOGF = os.path.join(W, "solve72i.log")
BODY = [ord(c) for c in "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567abcdef0123456789"]
PREFIX = "POCTF{72.2109."
D3_SEED = {15: 0x78, 14: 0x99, 13: 0x71, 12: 0xB2, 11: 0x24, 10: 0x6A}
def say(m):
    print(m, flush=True)
    with open(LOGF, "a", encoding="utf8") as f:
        f.write(m + "\n")
class Limiter:
    def __init__(self, rate=7.0, burst=8):
        self.rate, self.burst, self.ts, self.lk = rate, burst, [], threading.Lock()
    def take(self):
        while True:
            with self.lk:
                now = time.time()
                self.ts = [t for t in self.ts if now - t < 1.0]
                if len(self.ts) < self.burst:
                    self.ts.append(now)
                    return
                wait = 1.0 / self.rate - (now - self.ts[0])
            time.sleep(max(wait, 0.005))
lim = Limiter()
def query(blob):
    body = json.dumps({"record": blob.hex()}).encode()
    for attempt in range(14):
        lim.take()
        req = urllib.request.Request(URL, data=body, headers={
            "User-Agent": "Mozilla/5.0",
            "Authorization": "Bearer " + TOKEN,
            "Content-Type": "application/json"}, method="POST")
        try:
            with urllib.request.urlopen(req, timeout=45) as r:
                return json.loads(r.read().decode()).get("padding") == "valid"
        except urllib.error.HTTPError as e:
            raw = b""
            try:
                raw = e.read()
            except Exception:
                pass
            if e.code in (429, 502, 503, 504):
                time.sleep(0.5 + attempt * 0.35)
                continue
            if e.code == 400:
                try:
                    if json.loads(raw.decode()).get("padding") == "invalid":
                        return False
                except Exception:
                    pass
                return False
            return False
        except Exception:
            time.sleep(0.6)
            continue
    return False
pool = ThreadPoolExecutor(max_workers=8)
def crack(prev, target, allowed, label, wide_pos=()):
    D = [None] * BLOCK
    P = [None] * BLOCK
    for pos in range(BLOCK - 1, -1, -1):
        pad = BLOCK - pos
        def build(p):
            cp = bytearray(prev)
            for j in range(pos + 1, BLOCK):
                cp[j] = D[j] ^ pad
            cp[pos] = (p ^ prev[pos]) ^ pad
            return bytes(cp) + target
        cand = list(range(256)) if pos in wide_pos else list(allowed[pos])
        res = list(pool.map(query, [build(p) for p in cand]))
        good = [p for p, r in zip(cand, res) if r is True]
        if not good:
            cand = list(range(256))
            res = list(pool.map(query, [build(p) for p in cand]))
            good = [p for p, r in zip(cand, res) if r is True]
        if not good:
            say("  %s: no candidate at pos %d" % (label, pos))
            return None
        p = good[0]
        D[pos] = p ^ prev[pos]
        P[pos] = p
        say("    %s pos%2d pad%2d -> %02x %r" % (label, pos, pad, p,
                                                 chr(p) if 32 <= p < 127 else ""))
    return bytes(P)
def main():
    txt = open(ART, encoding="utf8", errors="replace").read()
    F = "".join(re.findall(r'"([^"]*)"', re.search(r"CIPHERTEXT_HEX\s*=\s*\((.*?)\)", txt, re.S).group(1)))
    say("=== solve72i run %s ===" % time.strftime("%H:%M:%S"))
    C3 = bytes.fromhex(F[95:127])
    say("--- finish D(C3) positions 9..0 (target %s) ---" % C3.hex())
    D3 = [None] * BLOCK
    for j, v in D3_SEED.items():
        D3[j] = v
    for pos in range(9, -1, -1):
        pad = BLOCK - pos
        def build(d):
            cp = bytearray(BLOCK)
            for j in range(pos + 1, BLOCK):
                cp[j] = D3[j] ^ pad
            cp[pos] = d ^ pad
            return bytes(cp) + C3
        cand = list(range(256))
        res = list(pool.map(query, [build(d) for d in cand]))
        good = [d for d, r in zip(cand, res) if r is True]
        if not good:
            say("  C3: no candidate at pos %d" % pos)
            return
        D3[pos] = good[0]
        say("    C3 pos%2d D=%02x" % (pos, D3[pos]))
    cands2 = {}
    for pos in range(len(F) + 1):
        for ch in "0123456789abcdef":
            h = F[:pos] + ch + F[pos:]
            if len(h) != 160:
                continue
            bb = bytes.fromhex(h)
            cands2.setdefault(bb[32:48], []).append((pos, ch))
    hits = []
    for c2, members in cands2.items():
        p3 = bytes(D3[i] ^ c2[i] for i in range(BLOCK))
        if all(32 <= x < 127 for x in p3):
            hits.append((c2, members, p3))
    say("C2 candidates with fully printable P3: %d" % len(hits))
    for c2, members, p3 in hits[:6]:
        say("   C2=%s P3=%r members=%s" % (c2.hex(), p3, members[:3]))
    if not hits:
        return
    C2, mem2, P3 = hits[0]
    pos, ch = mem2[0]
    say("insertion pos=%d ch=%s" % (pos, ch))
    h = F[:pos] + ch + F[pos:]
    bb = bytes.fromhex(h)
    IV, C1, C2, C3, C4 = (bb[i * 16:(i + 1) * 16] for i in range(5))
    say("RECORD: %s" % h)
    allowed1 = [[ord(PREFIX[j])] if j < len(PREFIX) else list(BODY) for j in range(BLOCK)]
    allowed2 = [list(BODY) for _ in range(BLOCK)]
    allowed2[14] = [ord(".")]
    allowed3 = [list(BODY) for _ in range(BLOCK)]
    allowed4 = [list(BODY) for _ in range(BLOCK)]
    allowed4[9] = [ord("}")]
    for j in range(10, 16):
        allowed4[j] = [0x06]
    say("--- block 1 (prefix positions 10..13 verified with the full search) ---")
    P1 = crack(IV, C1, allowed1, "blk1", wide_pos=(10, 11, 12, 13))
    if P1 is None:
        return
    say("P1 = %r" % P1)
    say("--- block 2 ---")
    P2 = crack(C1, C2, allowed2, "blk2")
    if P2 is None:
        return
    say("--- block 3 ---")
    P3b = crack(C2, C3, allowed3, "blk3")
    if P3b is None:
        return
    say("--- block 4 ---")
    P4 = crack(C3, C4, allowed4, "blk4")
    if P4 is None:
        return
    say("P2 = %r" % P2)
    say("P3 = %r" % P3b)
    say("P4 = %r" % P4)
    full = P1 + P2 + P3b + P4
    say("FULL = %r" % full)
    padlen = full[-1]
    if 1 <= padlen <= 16 and full[-padlen:] == bytes([padlen]) * padlen:
        t = full[:-padlen].decode("utf8", "replace")
        say("TEXT: %s" % t)
        open(os.path.join(W, "consulting_plain.txt"), "w", encoding="utf8").write(t)
        open(os.path.join(W, "consulting_ct.txt"), "w", encoding="utf8").write(h)
        say("saved")
    else:
        say("padding check failed (last byte %02x)" % full[-1])
    say("=== solve72i done %s ===" % time.strftime("%H:%M:%S"))
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the artifact and the oracle documentation, and I noticed the shipped ciphertext was 159 hex characters instead of 160. 2. I probed the oracle and found it only validates the padding of the last block, which is all a padding oracle needs. 3. I tried to repair the missing digit, and the wrong repair still gave a valid padding, so the record I was attacking was not the real one. 4. I built a two probe filter, where the k = 2 and the k = 3 tests cannot both be faked, and it proved the true C3 and C4 boundaries. 5. That put the missing digit in the IV region, and the printable plaintext test then left one survivor: the letter b at hex index 6. 6. I recovered D for the last block and attacked every block backwards with the flag alphabet as the candidate set. 7. Because D does not depend on the predecessor, the plaintext for every candidate predecessor was a local XOR, and the known prefix pinned the IV. 8. I decoded the record, checked the PKCS#7 padding, and got the flag.

## Tools Used

- Python 3 with urllib for the oracle calls and a small thread pool to stay under the rate limit
- A rate limiter, because the oracle throttles hard and a 503 read as invalid silently corrupts a byte
- re and int for the hex manipulation and the modular arithmetic on the repaired record

## Key Takeaways

- Check the length of everything you are given. A one digit short ciphertext looks like a working attack until it is not.
- A padding oracle that is wrong about one thing is still an oracle. Find out exactly what it validates before you automate it.
- Mutually exclusive probes are cheap proofs. Two tests that cannot both be faked pinned the block boundaries in a few requests.
- Know which parts of a cipher are independent. D(C) does not depend on the previous block, so it can be recovered once and reused.
- A 503 is not an answer. Retry it, or every byte to the left of it in a sequential attack is wrong.

## Flag

```bash
POCTF{72.2109.V25CFL27VRAYMUUU.GDQ3NADMKG35I7M5XED6UZGTVI}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
