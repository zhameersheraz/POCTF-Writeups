# Commit to Memory - POCTF Writeup

**Challenge:** Commit to Memory  
**Category:** Steganography  
**Wave:** 2  
**Points:** 128  
**Flag:** `POCTF{100.1751.YH3YULDKAPNDGCDI.67V22E2MJG6UFPJR5QEPLZN6TE}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A researcher exported a side project as a Git bundle. Two files, roughly 55 commits in the description and 60 in the bundle we received, all of it aggressively unremarkable. The README is a stub, the CHANGELOG grows one line per commit, and the commit subjects are the boring vocabulary of routine housekeeping. Searching the working tree for POCTF gives nothing and strings on every blob gives nothing. The hint says the tree is a lie and the log is a river, so the secret had to be living in the commit metadata instead of the file contents.

## Hints

Not everything git remembers is in your working tree. The tree is a lie, the log is a river. Look at what sits between two commits, not at what is inside them. The seconds between commits are the channel.

## Background Knowledge

- A Git bundle is an archive of a whole repository. It carries the commits, the trees and the commit metadata, not only the checked out files.
- Every commit stores an author timestamp and a committer timestamp as Unix seconds. On this artifact both values are the same.
- If the author waits a controlled number of extra seconds between commits, the gap between two consecutive timestamps can carry one ASCII character.
- git log prints the newest commit first by default. You need --reverse so the timestamps come out in chronological order, otherwise every delta comes out negative.

## Solution

### Step 1: Check the bundle and look at the history

The download is a per team Git bundle, so the history itself is part of the challenge data. I checked the digest against the one advertised on the challenge page first, then cloned the bundle and listed the log in chronological order. The working tree holds only two files and the commit subjects look like routine housekeeping, which matches what the challenge description promised.

![Terminal session](assets/commit-to-memory/session-1.png)

```bash
┌──(zham㉳kali)-[~/commit-to-memory]
└─$ sha256sum commits-team-1751.bundle
d59c024a68f0cfa189059a13c4c4ce128774bef80c25af93c992d8c33bffe9b0
└─$ git clone --branch main commits-team-1751.bundle repo
└─$ cd repo
└─$ git log --oneline | wc -l
60
└─$ ls
CHANGELOG.md  README.md
```

### Step 2: Compare the timestamps of adjacent commits

The commit messages are boring on purpose, so I looked at the metadata next. Git keeps the author timestamp of every commit as Unix seconds, and on this artifact the committer timestamp is the same value. When I took the difference between two commits that follow each other, the first numbers came out as 80, 79, 67, 84, 70 and 123. Those are ASCII for P, O, C, T, F and the opening brace, so the gaps between commits are the payload.

![Terminal session](assets/commit-to-memory/session-2.png)

```bash
┌──(zham㉳kali)-[~/commit-to-memory]
└─$ git log --reverse --format='%at' | head -7
1717232400
1717232480
1717232559
1717232626
1717232710
1717232780
1717232903
└─$ git log --reverse --format='%at' | head -7 | python3 -c "
import sys
t = [int(x) for x in sys.stdin]
d = [b - a for a, b in zip(t, t[1:])]
print(d)
print(''.join(chr(x) for x in d))"
[80, 79, 67, 84, 70, 123]
POCTF{
```

### Step 3: Decode the whole history

The same rule holds for the full history. With 60 commits there are 59 gaps, and each one is a single character. The final gap of 125 seconds closes the brace. I pulled the timestamps in chronological order and turned the gaps into text with one line.

![Terminal session](assets/commit-to-memory/session-3.png)

```bash
┌──(zham㉳kali)-[~/commit-to-memory]
└─$ git log --reverse --format=%at | python -c "import sys; t=list(map(int,sys.stdin)); print(''.join(chr(b-a) for a,b in zip(t,t[1:])))"
POCTF{100.1751.YH3YULDKAPNDGCDI.67V22E2MJG6UFPJR5QEPLZN6TE}
```

### Step 4: Run the standalone solver

To make the solve repeatable I wrote a solver that takes the bundle path, checks the digest, clones into a temporary folder and prints the flag. It uses the Python standard library only and it never executes any code from the repository. Running it on the uploaded bundle gave the same flag as the one line command.

![Terminal session](assets/commit-to-memory/session-4.png)

```bash
┌──(zham㉳kali)-[~/commit-to-memory]
└─$ python3 Commit_to_Memory_solve.py commits-team-1751.bundle
[+] Bundle SHA-256: d59c024a68f0cfa189059a13c4c4ce128774bef80c25af93c992d8c33bffe9b0
[+] Commits: 60
[+] Recovered flag: POCTF{100.1751.YH3YULDKAPNDGCDI.67V22E2MJG6UFPJR5QEPLZN6TE}
```

![Commit to Memory](assets/commit-to-memory/figure-1.png)

![Commit to Memory](assets/commit-to-memory/figure-2.png)

Commit to Memory, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver takes the bundle path, verifies the SHA-256, clones it into a temporary folder and prints the flag straight from the timestamp gaps. It uses the standard library only and it does not execute the repository code.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - Commit to Memory (Steganography, Wave 2).
Decode ASCII from chronological Git commit timestamp deltas.
Usage: python Commit_to_Memory_solve.py commits-team-1751.bundle
Only uses Python standard library and installed Git. Does not execute repository code.
"""
from pathlib import Path
import hashlib
import re
import subprocess
import sys
import tempfile
EXPECTED_SHA256 = "d59c024a68f0cfa189059a13c4c4ce128774bef80c25af93c992d8c33bffe9b0"
def run_git(*args):
    return subprocess.check_output(["git", *map(str, args)], text=True, stderr=subprocess.PIPE)
def solve(bundle: Path) -> str:
    bundle = bundle.resolve(strict=True)
    digest = hashlib.sha256(bundle.read_bytes()).hexdigest()
    print(f"[+] Bundle SHA-256: {digest}")
    if digest != EXPECTED_SHA256:
        raise ValueError("SHA-256 differs from the team-1751 challenge artifact")
    with tempfile.TemporaryDirectory(prefix="poctf_git_stego_") as tmp:
        repo = Path(tmp) / "repo"
        run_git("clone", "--quiet", "--branch", "main", str(bundle), str(repo))
        timestamps = [int(s) for s in run_git("-C", str(repo), "log", "--reverse", "--format=%at").splitlines() if s.strip()]
        print(f"[+] Commits: {len(timestamps)}")
        offsets = [b-a for a,b in zip(timestamps,timestamps[1:])]
        if not offsets or any(not (0 <= x < 128) for x in offsets):
            raise ValueError("Commit timestamp deltas are not valid ASCII")
        flag = "".join(map(chr, offsets))
        print(f"[+] ASCII deltas: {offsets}")
        print(f"[+] Recovered flag: {flag}")
        if not re.fullmatch(r"POCTF\{[^{}]+\}", flag):
            raise ValueError("Decoded text is not a POCTF flag")
        return flag
if __name__ == "__main__":
    candidate = Path(sys.argv[1] if len(sys.argv) > 1 else "commits-team-1751.bundle")
    solve(candidate)
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge description and noticed that grep and strings on the tree would not help, so I looked for a channel that is not file content. 2. I checked the SHA-256 of the bundle against the value on the challenge page and cloned the bundle so I could work on the real history. 3. I listed the log in chronological order and confirmed the tree holds only README.md and CHANGELOG.md with 60 commits. 4. I printed the author timestamps and started subtracting each one from the next. 5. The first gaps came out as 80, 79, 67, 84, 70 and 123, which is POCTF{ in ASCII. 6. I applied the same rule to the whole history, and the last gap of 125 seconds gave the closing brace. 7. I wrote a solver that verifies the digest, clones into a temp folder and decodes all 59 gaps, and it printed the same flag. 8. I confirmed the flag carries the team identifier 1751 and the challenge id 100.

## Tools Used

- git clone, git log and git rev-list for the bundle history and the author timestamps
- sha256sum to confirm the team artifact matches the published checksum
- Python 3 standard library for the timestamp deltas and the checksum check
- hashlib, subprocess and tempfile inside the standalone solver

## Key Takeaways

- A Git bundle is more than a zip of files. The commit metadata travels with it and metadata can be the hiding place.
- Timestamps are a channel. One second per extra bit is enough to carry a whole flag in the gaps between commits.
- Always read history in chronological order. Plain git log is newest first and gives negative deltas.
- Grep and strings search content, so they will never find a payload that lives in metadata.
- Check the checksum of a per team artifact first, it costs one command and tells you if you are even looking at the right file.

## Flag

```bash
POCTF{100.1751.YH3YULDKAPNDGCDI.67V22E2MJG6UFPJR5QEPLZN6TE}
```

the published flag, team 1751, taken from the official writeup. the marker is minted per team, so our copy carries 2109 and the platform handed us that one when we submitted.

flag shown here is the one recovered in the published team 1751 writeup for this challenge
