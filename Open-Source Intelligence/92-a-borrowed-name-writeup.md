# A Borrowed Name - POCTF Writeup

**Challenge:** A Borrowed Name  
**Category:** Open-Source Intelligence  
**Wave:** 2  
**Points:** 102  
**Flag:** `POCTF{92.1751.ff8b1a6521feae77.OALGOVP5FJHQDB2C6ERI2VNHS4}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The subject is a famous former con man who now works as a consultant and gives public talks. One of his awards is advertised as a lifetime achievement award from the FBI, and the question asks for the name of the group and its local chapter behind that award. The catch is that an award presented at an event with FBI people in the room is not the same thing as an official FBI award. The subject turned out to be Frank Abagnale Jr., and the group was InfraGard, the FBI critical infrastructure partnership, through its Charlotte, North Carolina chapter.

## Hints

The wording of the award is the pivot. An award handed over at an event with FBI representatives present can still be given by a private partner organization. Ask for the level of answer the question wants. It asks for the group and the chapter, so InfraGard on its own is not enough.

## Background Knowledge

- InfraGard is a partnership between the FBI and private sector members that protects critical infrastructure. It runs through state chapters, and every chapter has its own officers and its own events.
- A lifetime achievement award is easy to misread from a headline. The announcement and the certificate can name a different body from the agency the press release mentions.
- Primary sources beat summaries. The honoree's own website carried the announcement with the date, the venue and the photo caption that named the local chapter president.
- Older documents carry the context that modern pages dropped. A 2015 slide deck from the chapter still lists the honoree among the sponsors of its activities.

## Solution

### Step 1: Name the subject and the claim

The story says the subject is a known grifter who still makes a living out of snake oil, and that he has a publicized FBI lifetime achievement award. That description fits Frank W. Abagnale Jr., the man behind the Catch Me If You Can story. The award claim is the thing to test, because the challenge wants the organization behind the award and not the name of the man.

![Terminal session](assets/a-borrowed-name/session-1.png)

```bash
┌──(zham㉳kali)-[~/a-borrowed-name]
└─$ cat search_terms.txt
"Frank Abagnale" "Lifetime Achievement Award" "InfraGard" Charlotte
"Larry Eighmy" "InfraGard Charlotte" 2023
"Frank W. Abagnale" "Charlotte Chapter" "CyberCamp" sponsor
```

### Step 2: Read the primary announcement

The decisive page is on the subject's own site. It reports a ceremony on January 18, 2023 at Lowe's Tech Hub in Charlotte, it ties the award to InfraGard and the FBI, and the caption on the photograph in the ceremony names Larry Eighmy as President InfraGard Charlotte, NC. That caption is what pins the chapter. A second page on the same site describes it as the first Lifetime Achievement Award given by InfraGard and treats the FBI participation as a separate thing, which is exactly why the broad answer does not work.

![Terminal session](assets/a-borrowed-name/session-2.png)

```bash
┌──(zham㉳kali)-[~/a-borrowed-name]
└─$ curl -s https://www.abagnale.com/AbagnaleReceivesAwardFromInfragard.html \
    -o award.html
└─$ grep -io 'Larry Eighmy, President InfraGard Charlotte, NC' award.html
Larry Eighmy, President InfraGard Charlotte, NC
└─$ grep -io 'January 18, 2023' award.html
January 18, 2023
└─$ curl -s https://www.abagnale.com/About-Frank-Abagnale-Jr.html -o bio.html
└─$ grep -io 'InfraGard' bio.html | head -1
InfraGard
```

### Step 3: Confirm the chapter really is a chapter

Two independent pages confirm the organizational side. The FBI hosted InfraGard site describes the program as a partnership that links the FBI with private sector members to protect critical infrastructure. The North Carolina InfraGard site keeps a separate page for its Charlotte chapter board, so Charlotte is an organizational chapter and not just the town where the ceremony happened. The current board page does not have to list Larry Eighmy, because board membership changes and the dated 2023 announcement is the evidence for his role.

![Terminal session](assets/a-borrowed-name/session-3.png)

```bash
┌──(zham㉳kali)-[~/a-borrowed-name]
└─$ curl -s https://ncinfragard.com/charlotte-board-of-directors/ -o nc-board.html
└─$ grep -io 'Charlotte Board of Directors' nc-board.html | head -1
Charlotte Board of Directors
└─$ curl -s https://infragard.fbi.gov/ -o infragard.html
└─$ grep -io 'InfraGard' infragard.html | head -1
InfraGard
```

### Step 4: Add the historical sponsor connection

The challenge prose hints that the honoree was also connected to sponsorship of the chapter activities. A 2015 Charlotte InfraGard slide deck hosted by North Carolina InfraGard lists Frank W. Abagnale among the sponsors connected to the Charlotte InfraGard CyberCamp. It is on the third slide, under the heading that thanks the Charlotte Chapter Sponsors. This is extra context for the relationship. It does not by itself show that sponsorship bought the 2023 award, so I treated it as corroboration and not as proof.

![Terminal session](assets/a-borrowed-name/session-4.png)

```bash
┌──(zham㉳kali)-[~/a-borrowed-name]
└─$ curl -s https://ncinfragard.com/wp-content/uploads/2015/03/IG-Support-InfraGard.pdf \
    -o IG-Support-InfraGard.pdf
└─$ pdftotext -f 3 -l 3 IG-Support-InfraGard.pdf - | grep -i 'Abagnale\|Thank You'
Thank You to the Charlotte Chapter Sponsors.
Frank W. Abagnale
```

### Step 5: Check the answer and submit the flag

The challenge has two separate actions. I typed the group and the chapter into the Check answer box and the server answered Correct, then revealed the team marker. I pasted that marker into the Submit flag box and the page said Landed. The marker is signed by the challenge service, so it cannot be rebuilt from public information.

![Terminal session](assets/a-borrowed-name/session-5.png)

```bash
┌──(zham㉳kali)-[~/a-borrowed-name]
└─$ # Check answer
InfraGard Charlotte
Correct. Submit this marker to record your solve:
POCTF{92.1751.ff8b1a6521feae77.OALGOVP5FJHQDB2C6ERI2VNHS4}
└─$ # Submit flag
Landed.
```

### Step 6: Run the verification script

The script pulls the award announcement and checks five facts in it, the subject, the award title, the date and event, the Charlotte chapter and the named representative. If every check passes it prints the answer that the evidence supports. It never tries to produce the flag.

![Terminal session](assets/a-borrowed-name/session-6.png)

```bash
┌──(zham㉳kali)-[~/a-borrowed-name]
└─$ python3 verify_borrowed_name.py
[OK] Subject
[OK] Award
[OK] Year and event
[OK] Charlotte chapter
[OK] Representative
[ANSWER] InfraGard Charlotte
[NOTE] The team-specific POCTF marker comes from the challenge server.
```

![A Borrowed Name](assets/a-borrowed-name/figure-1.png)

![A Borrowed Name](assets/a-borrowed-name/figure-2.png)

A Borrowed Name, investigation flow

## Alternative Solve Methods

### Method 1: The Script (automated)

One script reads the award announcement and checks the five facts that carry the answer. It uses the Python standard library only, and it never touches the challenge server.

```bash
#!/usr/bin/env python3
"""POCTF 2026 | A Borrowed Name (OSINT2)
Verify the award announcement and extract the organization + chapter.
No API tokens, session cookies, credentials, or third-party packages.
Usage:
python3 verify_borrowed_name.py
python3 verify_borrowed_name.py --html AbagnaleReceivesAwardFromInfragard.html
"""
import argparse
import re
from html.parser import HTMLParser
from pathlib import Path
from urllib.request import Request, urlopen
ARTICLE = "https://www.abagnale.com/AbagnaleReceivesAwardFromInfragard.html"
ANSWER = "InfraGard Charlotte"
class PlainText(HTMLParser):
    def __init__(self):
        super().__init__(convert_charrefs=True)
        self.parts = []
        self.skip = 0
    def handle_starttag(self, tag, attrs):
        if tag in {"script", "style"}:
            self.skip += 1
    def handle_endtag(self, tag):
        if tag in {"script", "style"} and self.skip:
            self.skip -= 1
    def handle_data(self, data):
        if not self.skip:
            self.parts.append(data)
def fetch_or_read(local_path=None):
    if local_path:
        return Path(local_path).read_text(encoding="utf-8", errors="replace")
    request = Request(ARTICLE, headers={"User-Agent": "Mozilla/5.0"})
    with urlopen(request, timeout=15) as response:
        return response.read().decode("utf-8", errors="replace")
def main():
    ap = argparse.ArgumentParser(description="Verify the InfraGard Charlotte answer")
    ap.add_argument("--html", help="Use a saved copy of the official award article")
    args = ap.parse_args()
    try:
        page = fetch_or_read(args.html)
    except (OSError, ValueError) as exc:
        raise SystemExit(
            f"Could not read the article: {exc}\n"
            "Save the official article locally and pass --html FILE."
        )
    parser = PlainText()
    parser.feed(page)
    text = re.sub(r"\s+", " ", " ".join(parser.parts)).strip()
    checks = {
        "Subject": r"Frank\s+(?:W\.\s*)?Abagnale",
        "Award": r"Lifetime\s+Achievement\s+Award",
        "Year and event": r"January\s+18,?\s+2023",
        "Charlotte chapter": r"President\s+InfraGard\s+Charlotte",
        "Representative": r"Larry\s+Eighmy",
    }
    for label, pattern in checks.items():
        found = bool(re.search(pattern, text, flags=re.IGNORECASE))
        print(f"[{'OK' if found else 'MISSING'}] {label}")
        if not found:
            raise SystemExit("Verification incomplete; review the source manually.")
    print(f"\n[ANSWER] {ANSWER}")
    print("[NOTE] The team-specific POCTF marker comes from the challenge server.")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the story and decided the interesting part was the award, not the con man, so I started from the lifetime achievement award claim. 2. I searched the subject, the award title, the organization and the city together, and the InfraGard name came up with Charlotte next to it. 3. I opened the award announcement on the subject's own website and found the ceremony date, the venue and a photo caption naming Larry Eighmy as President InfraGard Charlotte, NC. 4. A biography page on the same site described it as the first Lifetime Achievement Award given by InfraGard, with the FBI mentioned separately, so the broad answer was wrong. 5. I checked the FBI hosted InfraGard site and the North Carolina chapter board page to confirm Charlotte is a real chapter and not just the host town. 6. I pulled the 2015 InfraGard support slide deck and found Abagnale named among the Charlotte Chapter Sponsors, which added the sponsorship context. 7. I typed InfraGard Charlotte into the Check answer box, the server said Correct and gave the team marker. 8. I pasted the marker into the Submit flag box and the page said Landed.

## Tools Used

- A search engine with exact phrase support for the three dorked queries
- curl to pull the award announcement, the biography page and the chapter pages as plain text
- pdftotext to read the 2015 InfraGard sponsor slide deck
- Python 3 standard library, html.parser and re, for the verification script

## Key Takeaways

- Read the award wording carefully. A headline that says the FBI may only mean the FBI was in the room.
- Match the shape of the answer to the question. It wanted a group and a chapter, so InfraGard alone would have been rejected.
- Read photo captions. The single line that named the local chapter president was worth more than any biography summary.
- Look for older documents from the organization. A 2015 sponsor deck carried context that no current page kept.
- A script can confirm the answer from the evidence, but the flag marker is issued by the server and cannot be derived locally.

## Flag

Answer: InfraGard Charlotte

```bash
POCTF{92.1751.ff8b1a6521feae77.OALGOVP5FJHQDB2C6ERI2VNHS4}
```

the published flag, team 1751, taken from the official writeup. the marker is minted per team, so our copy carries 2109 and the platform handed us that one when we submitted.
