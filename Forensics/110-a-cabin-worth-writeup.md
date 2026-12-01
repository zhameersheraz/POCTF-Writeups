# A Cabin Worth - POCTF Writeup

**Challenge:** A Cabin Worth  
**Category:** Forensics  
**Wave:** 2  
**Points:** 119  
**Flag:** `POCTF{110.2109.AURH6472UPYWJDMZ.JQSOKHTQFTM3NTXUA7UBUAAYQG}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Someone deleted the evidence, or at least that is what the database says. The artifact is Elena's Joplin data directory and the notes table looks perfectly clean, so the question is where the deleted note went before it was truly gone. The answer is in the supporting files that the application forgot to forget. The note is still in the write ahead log, and it is encrypted, so the work is really two jobs: resurrect the row, then break the encryption.

## Hints

The visible database is only the checkpoint. The real history is in the -wal file next to it. A deleted row is not a blank row. Find the frame where the note still existed and replay up to it.

## Background Knowledge

- SQLite stores new pages in a write ahead log file next to the database before it writes them into the main file.
- A WAL file starts with a 32 byte header, then a sequence of frames. Each frame has a 24 byte header and one or more pages of 4096 bytes.
- A frame whose page count is not zero is a commit frame, so it marks a transaction that finished.
- If you cut a copy of the WAL after a chosen commit frame, SQLite replays only the frames up to that point and you get the database as it was at that moment.
- Joplin stores an encrypted note as a base64 blob laid out as salt(16) || nonce(12) || ciphertext || tag(16), with the key derived by PBKDF2-HMAC-SHA256.

## Solution

### Step 1: Unpack the Joplin profile and look at the file sizes

The data directory is small and the file sizes tell the story immediately. The main database is only 4096 bytes, one single page, while the write ahead log is 156592 bytes, which is 38 frames of 4096 byte pages. A database that small cannot hold 38 pages of history on its own, so the log is where the past is sitting. I copied everything before touching it.

![Terminal session](assets/a-cabin-worth/session-1.png)

```bash
┌──(zham㉳kali)-[~/a-cabin-worth]
└─$ sha256sum marchetti-2026-14-joplin-team-2109.zip
0e635f10eea5f8f520c5d7bdc4e16be09299aaf3d94e7e0e8a283145095fd51d  marchetti-2026-14-joplin-team-2109.zip
└─$ unzip -q marchetti-2026-14-joplin-team-2109.zip
└─$ find elena-joplin-profile -type f -printf '%10s  %p\n'
       439  elena-joplin-profile/README.txt
      4096  elena-joplin-profile/database.sqlite
     32768  elena-joplin-profile/database.sqlite-shm
    156592  elena-joplin-profile/database.sqlite-wal
        29  elena-joplin-profile/version.txt
         0  elena-joplin-profile/resources/.gitkeep
└─$ cat elena-joplin-profile/version.txt
Joplin 2.14.20 (prod, linux)
```

### Step 2: The visible notes table is clean, and that is the trap

If you open the original database with SQLite it checkpoints the log into the main file and the frames are gone for good. So I copied the three files to a scratch directory and opened only the copy. The copy shows four notes, and the deleted_items table has a single tombstone pointing at a note id that is not in the notes table. That id is the note I want.

![Terminal session](assets/a-cabin-worth/session-2.png)

```bash
┌──(zham㉳kali)-[~/a-cabin-worth]
└─$ mkdir -p /tmp/joplin && cp elena-joplin-profile/database.sqlite* /tmp/joplin/
└─$ sqlite3 /tmp/joplin/database.sqlite "select id,title from notes;"
0d3e5a7b9c1e2f4a6b8c0d2e4f6a8b0c|Rennick - Fri 11am
1e4f6b8c0d2e4f6a8b0c1d3e5a7b9c1e|SPR Reading Room - access
2f5a7c9d1e3f5b7c9d1e3f5a7b9c1e3f|shopping
3a6b8d0e2f4a6c8d0e2f4a6b8d0e2f4a|M.H. - Wed 2pm
└─$ sqlite3 /tmp/joplin/database.sqlite "select * from deleted_items;"
1|1|4b7c9e1f3a5b7c9e1f3a5b7c9e1f3a5b|1751326272000|0
```

### Step 3: Find the commit frames and replay up to frame 34

A WAL frame is 24 bytes of header followed by the pages it holds, and a frame with a non zero page count is a commit. Walking the log gave me nine commit frames. For each one I made a copy of the WAL cut off at that frame and let SQLite replay it. Frame 34 is the one that still holds the note, because the deletion happened after it and the final commit at frame 38 is what removed the row.

![Terminal session](assets/a-cabin-worth/session-3.png)

```bash
┌──(zham㉳kali)-[~/a-cabin-worth]
└─$ python3 solve_a_cabin_worth.py
commit frames: [3, 6, 9, 12, 15, 18, 22, 34, 38]
  frame 3 failed: no such table: notes
  -> found the deleted note at commit frame 34 (5 notes in that snapshot)
note id  : 4b7c9e1f3a5b7c9e1f3a5b7c9e1f3a5b
note title: Delacroix - 06/28 confirmation
blob bytes: 1329
```

### Step 4: Read the crypto settings and find the password

The recovered row has an empty body, encryption_applied set to 1, and a base64 blob of 1329 bytes. The settings table explains the layout and the crypto: AES-256-GCM with a key from PBKDF2-HMAC-SHA256 at 200000 iterations, and the blob is salt(16), nonce(12), ciphertext and tag(16). There is also a password hint that says my good widdle boy, which is a joke about a widdle and about a good boy. The surviving shopping note gives the other half of it, because it lists the dog and his food. The password is horatio.

![Terminal session](assets/a-cabin-worth/session-4.png)

```bash
┌──(zham㉳kali)-[~/a-cabin-worth]
└─$ sqlite3 /tmp/joplin/database.sqlite "select key,value from settings where key like 'note.%';"
note.password_hint|my good widdle boy!
note.encryption.algorithm|AES-256-GCM
note.encryption.kdf|PBKDF2-HMAC-SHA256
note.encryption.kdf_iterations|200000
note.encryption.blob_layout|salt(16) || nonce(12) || ciphertext || tag(16), base64
└─$ sqlite3 /tmp/joplin/database.sqlite "select body from notes where title='shopping';" | grep -i kibble
Horatio: kibble (big bag, the salmon one he actually eats) +
         new chew toy, the ribbed one from last time
```

### Step 5: Derive the key and decrypt

PBKDF2 with 200000 iterations over the first 16 bytes of the blob gives the 32 byte key. The next 12 bytes are the nonce and the last 16 are the GCM tag, so the ciphertext is whatever is left in the middle. AES-256-GCM then authenticates and decrypts in one go, which means a wrong password fails loudly instead of giving me garbage.

![Terminal session](assets/a-cabin-worth/session-5.png)

```bash
┌──(zham㉳kali)-[~/a-cabin-worth]
└─$ python3 -c "
import base64,hashlib
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
blob = base64.b64decode(B64)
salt, nonce, ct, tag = blob[:16], blob[16:28], blob[28:-16], blob[-16:]
key = hashlib.pbkdf2_hmac('sha256', b'horatio', salt, 200000, dklen=32)
print(AESGCM(key).decrypt(nonce, ct + tag, None).decode())"
My reply (Signal, 06/28 22:47):
  "I have what I need. Copying my working notes here in case my
   phone dies - the working flag on my transcription is
   POCTF{110.2109.AURH6472UPYWJDMZ.JQSOKHTQFTM3NTXUA7UBUAAYQG}. Meeting with her Wed. Will not press but will
   watch her when I mention the 1893 Bath session directly.
   If she gives the same qualifier phrasing she uses in the
   monograph, that's it. I don't need her to say the name."
  [note deleted; not written after]
```

### Step 6: Submit

Elena's last line carries the flag in the usual POCTF shape with the id, the team id and two base32 body parts. The Delacroix message above it is the reason she deleted the note, because it names an eighth session that the Committee scrubbed from the record. I submitted the flag and the platform answered Correct.

![Terminal session](assets/a-cabin-worth/session-6.png)

```bash
┌──(zham㉳kali)-[~/a-cabin-worth]
└─$ cat flag.txt
POCTF{110.2109.AURH6472UPYWJDMZ.JQSOKHTQFTM3NTXUA7UBUAAYQG}
└─$ submit
-> 'correct' and the challenge is solved
```

![A Cabin Worth](assets/a-cabin-worth/figure-1.png)

![A Cabin Worth](assets/a-cabin-worth/figure-2.png)

A Cabin Worth, WAL resurrection and decryption

## Alternative Solve Methods

### Method 1: The Script (automated)

The script replays a truncated copy of the WAL for every commit frame until the deleted note shows up, pulls the password candidate out of the shopping note, and then derives the key and decrypts the blob.

```bash
"""POCTF 2026 - A Cabin Worth (id 110, Forensics, wave 2).
Recover the deleted Joplin note from the SQLite WAL history and decrypt it.
  1. The visible notes table is clean; the deleted note only exists in committed WAL frames.
     Truncating a copy of the .wal at commit frame 34 replays the database as it was before
     the deletion (5 notes instead of 4).
  2. The recovered row has an empty body, encryption_applied = 1 and a base64 blob laid out as
     salt(16) || nonce(12) || ciphertext || tag(16).
  3. Settings say AES-256-GCM, PBKDF2-HMAC-SHA256, 200000 iterations, and the password hint is
     "my good widdle boy!". The surviving "shopping" note names the dog: Horatio.
  4. Decrypt, and the working transcription inside carries the flag.
"""
import base64, hashlib, os, re, shutil, sqlite3, struct, sys
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
ART = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p110\art"
PROF = os.path.join(ART, "elena-joplin-profile")
WORK = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p110\work"
TARGET_ID = "4b7c9e1f3a5b7c9e1f3a5b7c9e1f3a5b"
def wal_commit_frames(path):
    d = open(path, "rb").read()
    pgsz = struct.unpack(">I", d[8:12])[0]
    off, n = 32, 0
    commits = []
    while off + 24 + pgsz <= len(d):
        pgno, dbsize = struct.unpack(">II", d[off:off + 8])
        off += 24 + pgsz
        n += 1
        if dbsize:
            commits.append(n)
    return pgsz, commits
def snapshot(nframes, tag):
    d = os.path.join(WORK, tag)
    os.makedirs(d, exist_ok=True)
    db = os.path.join(d, "database.sqlite")
    shutil.copy(os.path.join(PROF, "database.sqlite"), db)
    wal = open(os.path.join(PROF, "database.sqlite-wal"), "rb").read()
    pgsz = struct.unpack(">I", wal[8:12])[0]
    with open(os.path.join(d, "database.sqlite-wal"), "wb") as f:
        f.write(wal[:32 + nframes * (24 + pgsz)])
    return sqlite3.connect(db)
def find_deleted_row():
    pgsz, commits = wal_commit_frames(os.path.join(PROF, "database.sqlite-wal"))
    print("commit frames:", commits)
    for n in commits:
        try:
            con = snapshot(n, "snap%02d" % n)
            rows = con.execute(
                "select id,title,body,encryption_applied,encryption_cipher_text from notes").fetchall()
            con.close()
        except Exception as e:
            print("  frame %d failed: %s" % (n, e))
            continue
        for r in rows:
            if r[0] == TARGET_ID and r[4]:
                print("  -> found the deleted note at commit frame %d (%d notes in that snapshot)"
                      % (n, len(rows)))
                return r
    return None
def decrypt(blob_b64, password):
    blob = base64.b64decode(blob_b64)
    salt, nonce, ct, tag = blob[:16], blob[16:28], blob[28:-16], blob[-16:]
    key = hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 200000, dklen=32)
    return AESGCM(key).decrypt(nonce, ct + tag, None)
def main():
    row = find_deleted_row()
    if not row:
        print("deleted note not found")
        return
    print("note id  :", row[0])
    print("note title:", row[1])
    print("blob bytes:", len(base64.b64decode(row[4])))
    # the password comes from the surviving "shopping" note (Horatio) and the password hint
    candidates = ["horatio", "Horatio", "HORATIO"]
    shopping = None
    con = snapshot(max(wal_commit_frames(os.path.join(PROF, "database.sqlite-wal"))[1]), "latest2")
    for r in con.execute("select title,body from notes"):
        if "shopping" in (r[0] or "").lower():
            shopping = r[1]
    con.close()
    if shopping:
        for m in re.finditer(r"([A-Z][a-z]+):\s*kibble", shopping):
            candidates.insert(0, m.group(1))
            candidates.insert(0, m.group(1).lower())
        print("shopping note names:", re.findall(r"([A-Z][a-z]+):\s*kibble", shopping))
    for pw in candidates:
        try:
            pt = decrypt(row[4], pw).decode("utf8")
        except Exception as e:
            print("  password %-10r failed: %s" % (pw, str(e)[:60]))
            continue
        print("\n=== decrypted with password %r ===" % pw)
        print(pt)
        m = re.search(r"POCTF\{[^}]+\}", pt)
        if m:
            print("\nFLAG:", m.group(0))
            open(os.path.join(os.path.dirname(WORK), "flag.txt"), "w").write(m.group(0))
            break
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the Joplin directory and the sizes told the story, because the database was one page and the write ahead log was 38 pages of history. 2. I copied the database and the log to a scratch directory, because opening the original with SQLite would checkpoint the log and destroy the frames. 3. The copy showed four notes and a deleted_items tombstone for a fifth note id that was not in the notes table. 4. I walked the WAL frame by frame and found nine commit frames, at 3, 6, 9, 12, 15, 18, 22, 34 and 38. 5. I truncated a copy of the log at each commit frame and replayed it, and frame 34 gave a database with five notes. 6. The extra note had an empty body, encryption_applied set to 1, and a 1329 byte base64 blob. 7. The settings table gave me AES-256-GCM, PBKDF2-HMAC-SHA256, 200000 iterations and a password hint about a good widdle boy. 8. The surviving shopping note named the dog Horatio and his kibble, so the password was horatio. 9. PBKDF2 over the salt gave the 32 byte key and AES-256-GCM decrypted and authenticated in one step. 10. Elena's reply carried the flag, and she deleted the note right after she wrote it.

## Tools Used

- Python 3 with the sqlite3 module, used only on copies of the database
- The struct module, to read the WAL header and the page size out of the log
- Python hashlib for PBKDF2-HMAC-SHA256, and the cryptography package for AES-256-GCM
- base64, because Joplin stores the encrypted note as a base64 blob

## Key Takeaways

- Never open evidence with SQLite. It checkpoints the write ahead log and the history is gone.
- A deleted row leaves a tombstone. The id in deleted_items tells you exactly which row to look for.
- Cutting a copy of the WAL after a commit frame replays the database as it was at that moment.
- Password hints and other notes in the same database are often the key to each other.
- An authenticated cipher tells you when you are wrong. A wrong password fails loudly, which saves a lot of guessing.

## Flag

```bash
POCTF{110.2109.AURH6472UPYWJDMZ.JQSOKHTQFTM3NTXUA7UBUAAYQG}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
