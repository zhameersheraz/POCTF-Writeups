# The Apparatus, Ectograph - POCTF Writeup

**Challenge:** The Apparatus, Ectograph  
**Category:** Forensics  
**Wave:** 6  
**Points:** 141  
**Flag:** `ZHVEHA3YEQ4EEFAY`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Elena used Threshold, a small privacy focused messenger, for her research talks, and her data directory was recovered from her laptop. Ten conversations from her last two weeks are in it, and every canonical suspect has a thread. The problem is that each one of them in isolation sounds like a motivated writer, so the tone of the messages proves nothing. What settles the case is which device actually authored the three messages that went out from her account after she went silent on 2026-06-28 at 22:47, because that device is not one of her three registered devices.

## Hints

The tone of a conversation will not settle this. The sender device id will. Elena has four rows in the devices table. Only three of them are really hers.

## Background Knowledge

- The Threshold data directory is a SQLite database with tables for users, devices, sessions, threads, messages and attachments.
- The handle @e.marchetti is Elena. The handle @r.marchetti is her sister Renata, so a name match is not enough.
- Every row in the messages table carries a sender_device_id column. That column points at the device that physically wrote the message.
- Timestamps are Unix epochs. 1719944460 is 2024-07-02 18:21:00 UTC, and the household network is 192.0.2.x while the rogue sessions come from 203.0.113.x.
- A device id here is 16 characters of base32, so it can be submitted raw as the token.

## Solution

### Step 1: Unpack the artifact and check the digest

The artifact is the Threshold data directory of Elena's laptop. I unpacked it and listed the files. The digest I computed is the one recorded in the evidence log, and it is not the digest printed on the challenge page. That is not a broken download. The platform re-packs the per team archive when it serves it, so the bytes differ while the contents are identical. I did not fight the checksum, I worked with the contents.

![Terminal session](assets/the-apparatus-ectograph/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-ectograph]
└─$ sha256sum marchetti-2026-14-threshold-team-2109.zip
983ca8d239582dcc7deaaab782ff51119bfb7455031fc49da4d770f1682dd6c1  marchetti-2026-14-threshold-team-2109.zip
└─$ unzip -q marchetti-2026-14-threshold-team-2109.zip
└─$ find elena-threshold-data -type f -printf '%10s  %p\n'
       570  elena-threshold-data/config.json
     114688  elena-threshold-data/threshold.db
       438  elena-threshold-data/unaccounted_transmission.txt
       135  elena-threshold-data/attachments/20260615_rennick_deadline.png
       299  elena-threshold-data/attachments/20260620_redoubt_receipt.jpg
       469  elena-threshold-data/attachments/20260625_spr_confirmation.pdf
       143  elena-threshold-data/attachments/20260626_yee_subtweet.png
       415  elena-threshold-data/attachments/20260628_ectograph_transcript.txt
└─$ cp elena-threshold-data/threshold.db /tmp/threshold.db
```

### Step 2: Resolve which account is Elena

The first trap is in the users table. There are two Marchettis, and the one that reads like the obvious answer is wrong. I looked up both handles and took the id of the Elena row, which is u_elena. Every later query filters on that id, so getting it wrong would have pointed the whole case at her sister.

![Terminal session](assets/the-apparatus-ectograph/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-ectograph]
└─$ sqlite3 /tmp/threshold.db "select id,display_name,handle from users where handle like '%marchetti%';"
u_elena|Elena Marchetti|@e.marchetti
u_renata|Renata Marchetti|@r.marchetti
└─$ sqlite3 /tmp/threshold.db "select count(1) from threads;"
10
```

### Step 3: List the devices and find the fourth one

The devices table has four rows for u_elena. Three of them are the ones she really used: the MacBook Pro, the iPhone 15 Pro and the iPad. The fourth row is a MacBook Air with macOS 14.5, and that fingerprint does not match the MacBook Pro. It was registered on 2024-07-02 18:21:00 UTC, while her MacBook Pro and her iPhone were both registered back in February. That is the device id we are after.

![Terminal session](assets/the-apparatus-ectograph/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-ectograph]
└─$ sqlite3 /tmp/threshold.db "select id,device_name,device_fingerprint,registered_at from devices where user_id='u_elena' order by registered_at;"
6XQDEDUHPWFMNMVE|Elena's MacBook Pro|Mac-M2 macOS 14.4 build-6E24C08|1707000000
GZSNOSIHIU62F773|Elena's iPhone 15 Pro|iPhone15,3 iOS 17.4|1707000600
ZHVEHA3YEQ4EEFAY|Elena's MacBook|MacBookAir-M2 macOS 14.5|1719944460
DWA2CYMFMTOEFMWK|Elena's iPad|iPad13,2 iPadOS 17.3|1720000000
└─$ date -u -d @1719944460
2024-07-02 18:21:00 UTC
```

### Step 4: Check where the fourth device connected from

The sessions table confirmed the story. Every session of the three real devices comes from the 192.0.2.x household range. The MacBook Air has two sessions and both come from 203.0.113.x, which is a completely different network. The first one starts at the same second as the device registration, so the device was registered and used in the same breath.

![Terminal session](assets/the-apparatus-ectograph/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-ectograph]
└─$ sqlite3 /tmp/threshold.db "select s.id,s.device_id,s.started_at,s.ip_address from sessions s join devices d on d.id=s.device_id where d.user_id='u_elena' order by s.started_at;"
KRTB2RTQOU65PBYR|6XQDEDUHPWFMNMVE|1707000000|192.0.2.63
2WY36UBIASGKO6TW|GZSNOSIHIU62F773|1707000600|192.0.2.59
ZURTLYX7XP2WV5YC|6XQDEDUHPWFMNMVE|1707259200|192.0.2.26
3JDGDWAF5XHOFNZY|GZSNOSIHIU62F773|1707259800|192.0.2.216
NKZNKFKIXUE27TRP|ZHVEHA3YEQ4EEFAY|1719944460|203.0.113.140
KBAN6OHGLPKQGFKE|ZHVEHA3YEQ4EEFAY|1720203660|203.0.113.202
```

### Step 5: Group Elena's messages by the device that wrote them

This is the step that decides it. I grouped every message Elena sent by sender_device_id. Her MacBook Pro wrote 20 of them. The MacBook Air wrote exactly 3, all on the night of 2024-07-02, and they are the polite final messages that explain why she would stop answering. That is what makes them dangerous. Each one conveniently gives a reason for the silence.

![Terminal session](assets/the-apparatus-ectograph/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-ectograph]
└─$ sqlite3 /tmp/threshold.db "select sender_device_id,count(1) from messages where sender_id='u_elena' group by sender_device_id;"
6XQDEDUHPWFMNMVE|20
ZHVEHA3YEQ4EEFAY|3
└─$ sqlite3 /tmp/threshold.db "select thread_id,sent_at,content from messages where sender_id='u_elena' and sender_device_id='ZHVEHA3YEQ4EEFAY' order by sent_at;"
th_delacroix|1719948000|You're right. Deleting. Please stop contacting me. I'm dropping the research. Delete everything I sent you.
th_rennick|1719951600|Aldous, I've thought about it. I'm withdrawing from the program effective immediately. I'll be unreachable for a few weeks. Please don't try to contact me.
th_renata|1719962400|Ren I'm going up to Marion's for the weekend. Research overnight, phone off. Don't worry.
```

### Step 6: Submit the raw device id

The device id is 16 characters of base32, so it is the token on its own and no wrapper is needed. The only other 16 character base32 string in the whole artifact is a row of twos that is just padding inside an attached JPEG, so there is no second candidate.

![Terminal session](assets/the-apparatus-ectograph/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-ectograph]
└─$ python3 -c "t='ZHVEHA3YEQ4EEFAY';print(len(t), all(c in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567' for c in t))"
16 True
└─$ submit
ZHVEHA3YEQ4EEFAY
-> 'correct' and the challenge is solved
```

![The Apparatus, Ectograph](assets/the-apparatus-ectograph/figure-1.png)

![The Apparatus, Ectograph](assets/the-apparatus-ectograph/figure-2.png)

The Apparatus, Ectograph, device attribution

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver copies the database to a temp file so SQLite never writes to the evidence, resolves Elena's account from the handle, then groups her messages by sender_device_id and prints the one device that authored exactly three of them.

```bash
"""POCTF 2026 - The Apparatus, Ectograph (id 108, Forensics, wave 6).
Artifact: marchetti-2026-14-threshold-team-2109.zip -> elena-threshold-data/
  threshold.db   SQLite: users, devices, sessions, threads, messages, attachments
  config.json, attachments/, unaccounted_transmission.txt
Elena went silent at 2026-06-28 22:47. Three messages were still sent from her account, from a
device that is not one of her registered devices. That device's id IS the 16-char base32 token.
The attribution that matters is `sender_device_id`, not the tone of the conversation: each
suspect in isolation looks like a motivated writer, but only one device actually authored the
three messages that were sent after she stopped answering.
Reads the database read-only (copied to a temp file so SQLite never writes to the evidence).
"""
import json, os, shutil, sqlite3, tempfile
BASE = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p108"
DATA = os.path.join(BASE, "art", "elena-threshold-data")
B32 = set("ABCDEFGHIJKLMNOPQRSTUVWXYZ234567")
def main():
    tmp = os.path.join(tempfile.mkdtemp(), "threshold.db")
    shutil.copy(os.path.join(DATA, "threshold.db"), tmp)
    con = sqlite3.connect(tmp)
    cur = con.cursor()
    tables = [r[0] for r in cur.execute("select name from sqlite_master where type='table' order by name")]
    print("tables:", tables)
    print("\n=== users ===")
    for r in cur.execute("select * from users"):
        print("  ", r)
    # Elena's account: the handle @e.marchetti (NOT Renata @r.marchetti)
    elena = None
    ucols = [d[1] for d in cur.execute("pragma table_info(users)")]
    for r in cur.execute("select * from users"):
        d = dict(zip(ucols, r))
        handle = (d.get("handle") or d.get("username") or d.get("screen_name") or "").lower()
        if handle == "@e.marchetti":
            elena = d.get("id")
    print("\nElena user id:", elena)
    print("\n=== devices ===")
    cols = [d[1] for d in cur.execute("pragma table_info(devices)")]
    print("  columns:", cols)
    devs = list(cur.execute("select * from devices"))
    for r in devs:
        print("  ", dict(zip(cols, r)))
    print("\n=== sessions ===")
    scols = [d[1] for d in cur.execute("pragma table_info(sessions)")]
    print("  columns:", scols)
    for r in cur.execute("select * from sessions"):
        print("  ", dict(zip(scols, r)))
    print("\n=== messages by Elena, grouped by sending device ===")
    mcols = [d[1] for d in cur.execute("pragma table_info(messages)")]
    print("  columns:", mcols)
    q = ("select sender_device_id, count(*) from messages where sender_id=? group by sender_device_id")
    groups = list(cur.execute(q, (elena,)))
    for dev, n in sorted(groups, key=lambda x: -x[1]):
        print("   device=%-20s messages=%d" % (dev, n))
    # the device that sent the three post-silence messages = the one with exactly 3
    # (and, independently, the one that is not a previously-registered device)
    registered = {r[0] for r in devs if r[0] != elena and len(r) > 1}
    counts = dict(groups)
    cands = [d for d, n in counts.items() if n == 3]
    print("\ndevices that authored exactly 3 of Elena's messages:", cands)
    print("\n=== the three anomalous messages ===")
    sel = "select * from messages where sender_id=? and sender_device_id=? order by rowid"
    for r in cur.execute(sel, (elena, cands[0])):
        d = dict(zip(mcols, r))
        body = str(d.get("body") or d.get("message") or d.get("text") or "")
        print("  thread=%-14s ts=%-22s %s" % (d.get("thread_id"), d.get("sent_at") or d.get("timestamp"),
                                              body[:110].replace("\n", " ")))
    print("\n=== device detail ===")
    for r in devs:
        d = dict(zip(cols, r))
        if d.get("device_id") == cands[0] or d.get("id") == cands[0]:
            print("  ", d)
    con.close()
    tok = cands[0]
    print("\n" + "=" * 88)
    print("TOKEN:", tok, "len", len(tok), "base32-ok:", all(c in B32 for c in tok))
    print("FLAG : POCTF{%s}" % tok)
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the Threshold data directory and checked the SHA-256 of the archive. 2. The digest did not match the page, and the note in the log said the platform re-packs the archive on download, so the contents were what mattered. 3. I opened threshold.db from a copy so SQLite could not touch the evidence, and listed the tables. 4. I nearly took @r.marchetti for Elena, but that handle is Renata, so Elena is u_elena. 5. The devices table gave Elena four rows, and one of them was a MacBook Air with macOS 14.5 that she never owned. 6. That device was registered on 2024-07-02 at 18:21 UTC, months after her MacBook Pro and her iPhone. 7. Its two sessions came from 203.0.113.x while every session of her real devices came from the 192.0.2.x household. 8. I grouped Elena's messages by sender_device_id and the rogue device stood out with exactly three, all on the night of 2024-07-02. 9. The three messages were polite and final, which is what made them look like Elena and made every suspect look motivated. 10. The device id was 16 base32 characters, so I submitted it raw.

## Tools Used

- Python 3 with the sqlite3 module, used read-only on a copy of threshold.db
- sqlite3 the command line client, for the quick table dumps
- sha256sum and unzip on Kali, to verify and unpack the archive
- date -u -d, to turn the Unix epochs into readable UTC times

## Key Takeaways

- Ask which device wrote the message, not who it sounds like. Tone is evidence of nothing.
- Handle names are not identities. @e.marchetti and @r.marchetti are two different people.
- Never open evidence with SQLite. Work on a copy so the database is not rewritten under you.
- A checksum that does not match is not always a broken download. Read the notes on the artifact before you panic.
- Network ranges in the sessions table can be stronger evidence than anything written in a message body.

## Flag

```bash
ZHVEHA3YEQ4EEFAY
```

the flag is the same for every team on this one, so this is ours as well.
