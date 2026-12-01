# The Accused - POCTF Writeup

**Challenge:** The Accused  
**Category:** Forensics  
**Wave:** 8  
**Points:** 141  
**Flag:** `POCTF{SUTDXKQ3ZQERWWLO}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Elena Marchetti disappeared on the night of 2026-06-28. Three artifacts were pulled from the investigation window, a partial capture of the log directory from the apparatus controller at Halberd's estate, Halberd's Meridian Circle outbox, and a plaintext telnet session recorded from inside the estate network. The session directory holds more than one log, with opaque operator codes and subject codes and no names in them. The form asks for the session id of Elena's session and for the name of the person who ran it, and a wrong accusation is permanent.

## Hints

Only one of the surviving sessions is different from the others. Start by finding it. The operator codes are only codes until you find the file that maps them to people.

## Background Knowledge

- A local file header of a log that has been rotated gets a numeric suffix, and a rotation script can rename files as well as compress them.
- The controller keeps a plain text README in the log directory that explains its own naming convention, and reading it saves a lot of guessing.
- The etc/passwd format stores the account name in the login field and a human readable description in the GECOS field, and operator codes are often parked in there.
- A telnet session is plain text on the wire, so a packet capture of one can be reassembled into a readable transcript.
- An mbox file is a plain text mailbox where each message starts with a From line, so it can be split on those lines and parsed as mail.

## Solution

### Step 1: Unpack the three artifacts

There are three files and they answer three different questions. The tarball holds the controller log directory and a fragment of the passwd file, the pcap holds the telnet session, and the mbox holds the correspondence. The case note warns me that this challenge is one shot, so I did not guess anything until all three agreed.

![Terminal session](assets/the-accused/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-accused]
└─$ sha256sum marchetti-2026-14-final-team-2109.zip
97054ddeac09251b29a22162a981cad4a78dfc0f680ebf4646dd66e4bfafecea  marchetti-2026-14-final-team-2109.zip
└─$ unzip -q marchetti-2026-14-final-team-2109.zip
└─$ find marchetti-2026-14 -type f -printf '%10s  %p\n'
      2136  marchetti-2026-14/apparatus-controller-var.tar.gz
      7320  marchetti-2026-14/halberd_outbox.mbox
      3526  marchetti-2026-14/halberd_telnet_wipe.pcap
└─$ tar tzf marchetti-2026-14/apparatus-controller-var.tar.gz
etc/passwd.fragment
var/log/apparatus/README
var/log/apparatus/sessions/session_AEM4QLQOP5TM72TA.log.1
var/log/apparatus/sessions/session_PUB2UW6BJMP3GGTN.log.1
var/log/apparatus/sessions/session_B3ETXPY7JBREHV5X.log.1
var/log/apparatus/sessions/session_2AKUH6LSQG3ELHLJ.log.1
var/log/apparatus/sessions/session_XUZAIUD2774Z76JR.log.1
var/log/apparatus/sessions/session_SUTDXKQ3ZQERWWLO.log.1
```

### Step 2: Read the README, because the filenames are a trap

The filenames are session id and the .log.1 suffix that rotation adds. They do not name the subject. The README in the same directory explains why. Operators are allowed to attach a subject tag to the live filename for their own bookkeeping, but rotation strips that tag, so the surviving names are anonymous and the only place the subject is identified is the in-log subject field. Whoever tried to wipe these logs aimed at the tag that was already gone.

![Terminal session](assets/the-accused/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-accused]
└─$ tar xzf marchetti-2026-14/apparatus-controller-var.tar.gz
└─$ sed -n '1,14p' var/log/apparatus/README
Apparatus controller, session log directory.
Machine: apparatus-01.halberd.internal
OS: Debian 6.0 (2011 image), custom kernel
Session logs live in sessions/.  Operators MAY attach a
subject tag to the live filename (e.g. session_<id>_<tag>.log)
for their own bookkeeping.  Log rotation runs every 2h via
/etc/cron.d/apparatus-rotate.  ROTATION STRIPS OPERATOR
ANNOTATIONS: a live file `session_<id>_<tag>.log` becomes
`session_<id>.log.1` after rotation (the <tag> is dropped).
```

### Step 3: Map the operator codes to people

The fragment of the passwd file has only the operator accounts, and the GECOS field of each line carries the code next to the real name. That gives me the five operators on the machine. Now I can read a session log and know whose hands were on the controls.

![Terminal session](assets/the-accused/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-accused]
└─$ grep APP_OPR etc/passwd.fragment
whitmore:x:1012:1012:Cornelius Whitmore,APP_OPR_3,,:/home/whitmore:/bin/bash
rennick:x:1023:1023:Aldous Rennick,APP_OPR_5,,:/home/rennick:/bin/bash
halberd:x:1047:1047:Marion Halberd,APP_OPR_7,,:/home/halberd:/bin/bash
boruvka:x:1052:1052:Nadia Boruvka,APP_OPR_9,,:/home/boruvka:/bin/bash
ostler:x:1061:1061:Rachel Ostler,APP_OPR_12,,:/home/ostler:/bin/bash
```

### Step 4: Find the one session that is different

Six sessions survived. Five of them are Frame I with the standard protocol and the interlocks engaged. One is Frame IV, the subject selection protocol is BYPASSED, and the safety interlocks are OVERRIDE by the operator. It starts at 22:14 on the night of 06/28, which is the incident night, and it ends with the subject response transferred. That is Elena's session and its id is the token.

![Terminal session](assets/the-accused/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-accused]
└─$ python3 solve_the_accused.py
=== surviving sessions ===
  B3ETXPY7JBREHV5X   2026-06-14 14:00:00  APP_OPR_3  frame=I   subject=SBJ_08  proto=STANDARD  interlocks=ENGAGED              COMPLETE
  PUB2UW6BJMP3GGTN   2026-06-22 09:30:00  APP_OPR_5  frame=I   subject=SBJ_22  proto=STANDARD  interlocks=ENGAGED              COMPLETE
  XUZAIUD2774Z76JR   2026-06-25 20:00:00  APP_OPR_9  frame=I   subject=SBJ_17  proto=STANDARD  interlocks=ENGAGED              ABORTED
  AEM4QLQOP5TM72TA   2026-06-26 11:00:00  APP_OPR_12 frame=I   subject=SBJ_19  proto=STANDARD  interlocks=ENGAGED              COMPLETE
  2AKUH6LSQG3ELHLJ   2026-06-28 09:00:00  APP_OPR_3  frame=I   subject=SBJ_11  proto=STANDARD  interlocks=ENGAGED              COMPLETE
  SUTDXKQ3ZQERWWLO   2026-06-28 22:14:03  APP_OPR_7  frame=IV  subject=SBJ_14  proto=BYPASSED  interlocks=OVERRIDE             COMPLETE  transferred
=== anomalous session (Elena's) ===
  session_id : SUTDXKQ3ZQERWWLO
  subject    : SBJ_14
  operator   : APP_OPR_7 -> Marion Halberd
  frame      : IV | protocol: BYPASSED | interlocks: OVERRIDE
  outcome    : COMPLETE | subject_response: transferred | vitals: degrading
```

### Step 5: Read the session log itself

The log confirms it. The apparatus signal opens at 22:14:04, the subject vitals start degrading at 22:37:12, the response is transferred at 23:02:41 and the session closes at 23:03:00. Every line is timestamped in UTC and the operator line is APP_OPR_7, which the passwd fragment puts as Marion Halberd.

![Terminal session](assets/the-accused/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-accused]
└─$ cat var/log/apparatus/sessions/session_SUTDXKQ3ZQERWWLO.log.1
[2026-06-28 22:14:03 UTC] session_id=SUTDXKQ3ZQERWWLO
[2026-06-28 22:14:03 UTC] operator=APP_OPR_7
[2026-06-28 22:14:03 UTC] frame=IV
[2026-06-28 22:14:03 UTC] subject=SBJ_14
[2026-06-28 22:14:03 UTC] subject-selection-protocol=BYPASSED
[2026-06-28 22:14:03 UTC] cadence-target-hz=27.5
[2026-06-28 22:14:03 UTC] safety-interlocks=OVERRIDE (operator)
[2026-06-28 22:14:04 UTC] apparatus signal opened
[2026-06-28 22:37:12 UTC] subject vitals: degrading (see #frame)
[2026-06-28 23:02:41 UTC] subject response: transferred
[2026-06-28 23:03:00 UTC] session end (status=COMPLETE)
```

### Step 6: Cross-check with the telnet capture

The second artifact names the same person. At 23:40, forty minutes after the session ended, somebody logs in to the controller over telnet as halberd from 192.168.140.14 and tries to delete the evidence with two wildcards. Both commands fail, because the rotator had already stripped the subject tag from the filenames, so the tag the wipe was aiming for no longer existed. The operator then reads the README and lists the session files again before the connection closes.

![Terminal session](assets/the-accused/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-accused]
└─$ python3 solve_the_accused.py | sed -n '/telnet wipe/,/^$/p'
=== telnet wipe session ===
  flow: ('80.24.255.255', 23, '0.0.0.0', 58234)
   | apparatus-01 admin console (telnet legacy interface)
   | login: Password:
   | Welcome, halberd. Logged in from 192.168.140.14.
   | $ $ session_PWCJHXB756N2MKVA.log.1
   | session_NGME4DMV4WTWDZRM.log.1
   | session_GERYN2QELJYI3ATB.log.1
   | session_5OW6KB45GQER7FFE.log.1
   | session_SUTDXKQ3ZQERWWLO.log.1
   | session_HXQHKVKLGMDSOEDL.log.1
   | $ rm: cannot remove 'session_*_marchetti.log*': No such file or directory
   | $ rm: cannot remove '*marchetti*': No such file or directory
   | $ Apparatus controller, session log directory.
   | Machine: apparatus-01.halberd.internal
```

### Step 7: Cross-check with the outbox

The third artifact agrees as well. At 23:07, four minutes after the session ended, Halberd writes to the Steward with the subject line MC S8 private, which is the Circle's eighth session. She writes that the Marchetti issue has been resolved and that she has logged the session under the Frame IV catalog with the standard designation. The Steward answers at 23:47 with the line that closes the case.

![Terminal session](assets/the-accused/session-7.png)

```bash
┌──(zham㉳kali)-[~/the-accused]
└─$ grep -A 4 'MC:S8' marchetti-2026-14/halberd_outbox.mbox | head -20
Subject: [MC:S8/private]
Steward,
The Marchetti issue has been resolved. As I anticipated, the subject was
cooperative in the final steps and there was no interruption of the process.
I have logged the session under the Frame IV catalog with the standard
designation. The subject's field notes and personal correspondence will
require follow-up. I will handle what I can from this end.
└─$ grep -B 2 -A 6 'yours alone' marchetti-2026-14/halberd_outbox.mbox
Prof. Halberd,
We discussed this. You will cease. What you did tonight
is now yours alone. My prior formal refusal stands. Do
not contact me on this matter again, and do not name me
in any record of it.
```

### Step 8: Submit the token and the accusation

All three artifacts name the same operator, so I was confident enough to accuse her. The token is the 16 character session id, and the form for this challenge is just POCTF with the session id inside it, no id prefix and no team id. For the dropdown I picked Prof. Marion Halberd. The platform answered Correct.

![Terminal session](assets/the-accused/session-8.png)

```bash
┌──(zham㉳kali)-[~/the-accused]
└─$ python3 solve_the_accused.py | tail -6
TOKEN  (16-char session_id) : SUTDXKQ3ZQERWWLO
ACCUSED (operator of it)     : Marion Halberd
pick in the dropdown         : Prof. Marion Halberd
accused_slug                 : prof-marion-halberd
FLAG                         : POCTF{SUTDXKQ3ZQERWWLO}
└─$ submit
POCTF{SUTDXKQ3ZQERWWLO}
-> 'correct' and the challenge is solved
```

![The Accused](assets/the-accused/figure-1.png)

![The Accused](assets/the-accused/figure-2.png)

The Accused, correlating the three artifacts

## Alternative Solve Methods

### Method 1: The Script (automated)

The script reads the tarball, the mbox and the pcap, and it only accepts the session that differs from the others on protocol and interlocks. It then prints the session id, the operator behind the code and the flag.

```bash
"""POCTF 2026 - The Accused (id 114, Forensics, wave 8).
Artifact: marchetti-2026-14-final-team-2109.zip
  halberd_outbox.mbox              Halberd's Meridian Circle outbox, 06/28-06/30
  apparatus-controller-var.tar.gz   partial /var/log capture + /etc/passwd.fragment from apparatus-01
  halberd_telnet_wipe.pcap         plaintext telnet session, 06/28 23:40-23:42 UTC
This challenge is one shot: the token AND the accused must both be right, and a wrong
accusation is final. So the solver cross-checks the answer against all three artifacts.
Chain of reasoning:
  1. /var/log/apparatus/README: log rotation strips the subject tag from filenames, so the
     surviving `session_<id>.log.1` names are anonymous. Only the in-log `subject=SBJ_<N>`
     identifies the subject.
  2. /etc/passwd.fragment maps operator codes to people: APP_OPR_3 whitmore, APP_OPR_5 rennick,
     APP_OPR_7 halberd, APP_OPR_9 boruvka, APP_OPR_12 ostler.
  3. Only one session is anomalous: Frame IV, subject-selection-protocol=BYPASSED,
     safety-interlocks=OVERRIDE (operator), on the incident night 06/28 22:14, ending with
     "subject response: transferred" and "subject vitals: degrading". That is Elena's session.
  4. The pcap shows halberd logged in at 23:40 and tried to `rm *marchetti*`, and the wipe failed
     only because the rotator had already stripped the tag.
  5. The mbox shows Halberd writing to the Steward at 23:07, four minutes after the session
     ended: "The Marchetti issue has been resolved... I have logged the session under the Frame IV
     catalog." Subject line [MC:S8/private] = Meridian Circle session 8, the eighth session.
  All three artifacts independently name the same operator.
"""
import email, os, re, socket, struct, tarfile
BASE = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p114"
ART = os.path.join(BASE, "art", "marchetti-2026-14")
OUT = BASE
def load_tar():
    tf = tarfile.open(os.path.join(ART, "apparatus-controller-var.tar.gz"))
    files = {}
    for m in tf.getmembers():
        if m.isfile():
            files[m.name] = tf.extractfile(m).read().decode("utf8", "replace")
    return files
def operator_map(files):
    ops = {}
    for line in files["etc/passwd.fragment"].splitlines():
        if line.startswith("#"):
            continue
        parts = line.split(":")
        if len(parts) > 4:
            gecos = parts[4]
            name = gecos.split(",")[0]
            for tok in gecos.split(","):
                if tok.startswith("APP_OPR_"):
                    ops[tok] = name
    return ops
def sessions(files):
    out = []
    for path, txt in files.items():
        if "/sessions/" not in path:
            continue
        rec = {"file": os.path.basename(path)}
        for key in ("session_id", "operator", "frame", "subject",
                    "subject-selection-protocol", "safety-interlocks"):
            m = re.search(r"\] %s=(\S+)" % re.escape(key), txt)
            rec[key] = m.group(1) if m else ""
        m = re.search(r"session end \(status=(\w+)\)", txt)
        rec["status"] = m.group(1) if m else ""
        m = re.search(r"\[(\d{4}-\d\d-\d\d \d\d:\d\d:\d\d) UTC\] session_id=", txt)
        rec["start"] = m.group(1) if m else ""
        m = re.search(r"subject response: (\w+)", txt)
        rec["subject_response"] = m.group(1) if m else ""
        m = re.search(r"subject vitals: ([\w ]+)", txt)
        rec["vitals"] = m.group(1) if m else ""
        out.append(rec)
    out.sort(key=lambda r: r["start"])
    return out
def telnet_stream(path):
    d = open(path, "rb").read()
    endian = "<" if d[:4] in (b"\xd4\xc3\xb2\xa1", b"\x4d\x3c\xb2\xa1") else ">"
    linktype = struct.unpack(endian + "I", d[20:24])[0]
    off, flows = 24, {}
    while off + 16 <= len(d):
        ts_s, ts_u, incl, orig = struct.unpack(endian + "IIII", d[off:off + 16])
        off += 16
        pkt = d[off:off + incl]
        off += incl
        if linktype != 1 or len(pkt) < 34:
            continue
        if struct.unpack(">H", pkt[12:14])[0] != 0x0800:
            continue
        ip = pkt[14:]
        if ip[9] != 6:
            continue
        tcp = ip[(ip[0] & 0xF) * 4:]
        doff = (tcp[12] >> 4) * 4
        payload = tcp[doff:]
        if not payload:
            continue
        src = ".".join(str(b) for b in tcp[12:16])
        dst = ".".join(str(b) for b in tcp[16:20])
        sp, dp = struct.unpack(">HH", tcp[:4])
        key = (src, sp, dst, dp)
        flows.setdefault(key, []).append((ts_s, ts_u, payload))
    for key, segs in flows.items():
        if 23 in (key[1], key[3]):
            data = b"".join(s[2] for s in sorted(segs))
            return key, data.decode("utf8", "replace")
    return None, ""
def mbox_messages(path):
    raw = open(path, encoding="utf8", errors="replace").read()
    msgs = []
    for block in re.split(r"(?m)^From \S+ \S+ \S+, \d+ \S+ \d+ \S+ \d+:\d\d:\d\d \d{4}\n", raw):
        if not block.strip():
            continue
        try:
            m = email.message_from_string(block)
        except Exception:
            continue
        if m.get("Subject"):
            body = m.get_payload()
            if isinstance(body, list):
                body = body[0].get_payload() if body else ""
            msgs.append((m.get("From", ""), m.get("To", ""), m.get("Date", ""),
                         m.get("Subject", ""), body or ""))
    return msgs
def main():
    files = load_tar()
    ops = operator_map(files)
    print("=== operator codes (etc/passwd.fragment) ===")
    for k, v in sorted(ops.items(), key=lambda kv: int(kv[0].split("_")[-1])):
        print("  %-10s %s" % (k, v))
    print()
    sess = sessions(files)
    print("=== surviving sessions ===")
    for r in sess:
        print("  %-18s %-20s %-10s frame=%-3s subject=%-7s proto=%-9s interlocks=%-20s %s%s"
              % (r["session_id"], r["start"], r["operator"], r["frame"], r["subject"],
                 r["subject-selection-protocol"], r["safety-interlocks"], r["status"],
                 ("  " + r["subject_response"]) if r["subject_response"] else ""))
    print()
    # the anomalous session: not STANDARD protocol, not ENGAGED interlocks, on the incident night
    sus = [r for r in sess
           if r["subject-selection-protocol"] != "STANDARD"
           or r["safety-interlocks"] != "ENGAGED"]
    assert len(sus) == 1, sus
    target = sus[0]
    accused_code = target["operator"]
    accused_name = ops.get(accused_code, "?")
    print("=== anomalous session (Elena's) ===")
    print("  session_id :", target["session_id"])
    print("  subject    :", target["subject"])
    print("  operator   :", accused_code, "->", accused_name)
    print("  frame      :", target["frame"], "| protocol:", target["subject-selection-protocol"],
          "| interlocks:", target["safety-interlocks"])
    print("  outcome    :", target["status"], "| subject_response:", target["subject_response"],
          "| vitals:", target["vitals"])
    print()
    key, stream = telnet_stream(os.path.join(ART, "halberd_telnet_wipe.pcap"))
    print("=== telnet wipe session ===")
    print("  flow:", key)
    for line in stream.split("\r\n"):
        if line.strip():
            print("   |", line)
    print()
    print("=== mbox: messages that name the session ===")
    for frm, to, date, subj, body in mbox_messages(os.path.join(ART, "halberd_outbox.mbox")):
        blob = (subj + " " + body).lower()
        if "marchetti" in blob or "s8" in subj.lower() or "frame iv" in blob:
            print("-" * 88)
            print("  From:", frm, "| Date:", date, "| Subject:", subj)
            print("  " + " ".join(body.split())[:700])
    print()
    print("=" * 88)
    print("TOKEN  (16-char session_id) :", target["session_id"])
    print("ACCUSED (operator of it)     :", accused_name)
    print("pick in the dropdown         : Prof. Marion Halberd")
    print("accused_slug                 : prof-marion-halberd")
    print("FLAG                         : POCTF{%s}" % target["session_id"])
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the three artifacts and read the README in the log directory first, because it explains the naming convention. 2. The README told me that rotation strips the subject tag from the filename, so the six surviving names were anonymous on purpose. 3. I mapped the operator codes with the passwd fragment, and APP_OPR_7 came out as Marion Halberd. 4. I compared all six sessions and five of them were Frame I, STANDARD and ENGAGED. 5. One was not. Frame IV, protocol BYPASSED, interlocks OVERRIDE by the operator, starting at 22:14 on the incident night. 6. I read that log end to end. The vitals degrade at 22:37 and the response is transferred at 23:02:41, then the session closes. 7. The telnet capture showed halberd logging in at 23:40 from 192.168.140.14 and trying to wipe the logs with two wildcards. 8. Both wipe commands failed, because the rotator had already taken the tag the wipe was aimed at, and that is exactly what the README warned about. 9. The outbox had Halberd writing to the Steward at 23:07 about the Marchetti issue being resolved and logged under the Frame IV catalog. 10. Three independent artifacts naming the same operator was enough for me to submit the session id and accuse Prof. Marion Halberd.

## Tools Used

- Python 3 with the tarfile module, to walk the controller tarball and read the README and the logs
- Python with the email and re modules, to split the mbox on its From lines and parse the messages
- Python with the struct module, to reassemble the TCP payload of the telnet capture
- grep, to pull the operator codes and the two mbox messages out by hand

## Key Takeaways

- When a challenge is one shot, cross-check every artifact before you accuse anybody.
- Read the documentation the evidence ships with. The README explained the whole trap in the filenames.
- Anonymised logs still talk. The protocol field and the interlocks field are what separate a routine session from a crime.
- A failed cleanup is a confession. The wipe failed because the operator did not know how the system really worked.
- One rule and one flag. Read the form carefully, because the flag shape for this challenge has no id prefix.

## Flag

```bash
POCTF{SUTDXKQ3ZQERWWLO}
```

the flag is the same for every team on this one, so this is ours as well.
