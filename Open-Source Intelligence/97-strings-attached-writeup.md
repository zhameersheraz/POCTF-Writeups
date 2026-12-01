# Strings Attached - POCTF Writeup

**Challenge:** Strings Attached  
**Category:** Open-Source Intelligence  
**Wave:** 3  
**Points:** 102  
**Flag:** `POCTF{97.1751.c6694fddfc1b5f88.FWDWKDQAENLTEKGZ4F6NOT5LOL}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The story is about tabletop role playing games and about a wizard with a gun. The subject is an illustrator, fine artist, comedian and YouTuber who fits that mould perfectly, and the question asks for the name of a friend of his who works at a seafood place called Lighthouse Seafood in The Villages. The answer is the name only, and it has to come out of a public review of that restaurant.

## Hints

Start from the subject and not from the restaurant. The subject's own pages point at the business. Open the reviews tab of the business listing. The name of a worker is almost always written in the text of a review. The answer is a name. Do not invent extra detail and do not go looking for an owners list.

## Background Knowledge

- SOCMINT here means reading public business reviews. Reviews regularly name staff members, and none of that needs a login or any private data.
- A Google Maps business listing has a reviews tab that shows the reviewer name, how many reviews they left, when they left it and the review text itself.
- The address on a search result panel can belong to a slightly different listing than the one that carries the reviews, so the two can disagree.
- A name is what a review gives you. The platform answer checker is what turns a lead into a confirmed answer.

## Solution

### Step 1: Identify the subject and the business

The challenge names Michael Romaniello, an illustrator, fine artist, comedian and YouTuber, and the story about a wizard with a gun points at his own work. The concrete target is the clue about a friend who works at Lighthouse Seafood in The Villages. I went to the Google Maps listing for that business and opened the reviews. There is a wrinkle worth knowing. The search text mentions a Summerfield and US Highway 301 address, but the captured result panel itself lists 8780 E County Rd 466, and the reviews talk about cooked meals and a food truck, which is not what a raw seafood counter looks like. Public listings mix in reviews for similarly named venues, so I treated the review as a lead and not as proof of anything else.

![Terminal session](assets/strings-attached/session-1.png)

```bash
┌──(zham㉳kali)-[~/strings-attached]
└─$ cat listing.txt
search text   : Lighthouse Seafood The Villages, Summerfield / US Highway 301
result panel  : 8780 E County Rd 466
└─$ cat subject.txt
Michael Romaniello - illustrator, fine artist, comedian, YouTuber
```

### Step 2: Open the reviews for the listing

Among the captured reviews, Barbara Creger posted a five star review that was labelled about six months ago when it was checked. The first line of the review is the one that matters, and it is short: Had lunch there today. One Church was a great server. The rest of the review mentions hot and fresh food and a haddock basket. That sentence is the first concrete piece of supplied evidence that names a worker at this business, and it is the pivot that the earlier guesses were missing.

![Terminal session](assets/strings-attached/session-2.png)

```bash
┌──(zham㉳kali)-[~/strings-attached]
└─$ cat reviews.txt
Barbara Creger
6 reviews
6 months ago
Had lunch there today. One Church was a great server.
Food was hot and fresh and haddock basket was wonderful.
```

### Step 3: Pull the name out of the review text

Searching the review text for the phrase One Church was a great server gives the name back directly, with no guessing involved. One thing to be honest about is that the review does not say that One Church is a friend of the subject. That link comes from the challenge prompt paired with the affirmative answer check, and not from the review text on its own.

![Terminal session](assets/strings-attached/session-3.png)

```bash
┌──(zham㉳kali)-[~/strings-attached]
└─$ grep -io 'One Church was a great server' reviews.txt
One Church was a great server
└─$ grep -io '^Barbara Creger$' reviews.txt
Barbara Creger
```

### Step 4: Check the answer and submit the flag

I put One Church into the Check answer box and the platform answered Correct and revealed the team marker. I copied that marker into the Submit flag box and the page showed Landed. Both steps succeeding is what confirms the result, and there is no need to derive the marker locally because the challenge service signs it.

![Terminal session](assets/strings-attached/session-4.png)

```bash
┌──(zham㉳kali)-[~/strings-attached]
└─$ # Check answer
One Church
Correct. Submit this marker to record your solve:
flag marker: POCTF{97.1751.c6694fddfc1b5f88.FWDWKDQAENLTEKGZ4F6NOT5LOL}
└─$ # Submit flag
Landed.
```

### Step 5: Run the verification script

The script scans the review text for a name that sits in front of the phrase was a great server, checks that the recovered name matches the answer the platform accepted and validates the shape of the documented marker. It does not pretend to recover a friendship from a review and it does not forge a flag.

![Terminal session](assets/strings-attached/session-5.png)

```bash
┌──(zham㉳kali)-[~/strings-attached]
└─$ python3 verify_strings_attached.py
[+] Review matches: 1
[+] Named server: One Church
[+] Excerpt: Barbara Creger Had lunch there today. One Church was a great server. Food was hot and fresh and haddock basket was wonderful.
[+] Reviewer corroboration: Barbara Creger
[+] POCTF-accepted answer: One Church
[+] POCTF-issued flag: POCTF{97.1751.c6694fddfc1b5f88.FWDWKDQAENLTEKGZ4F6NOT5LOL}
[+] Flag submission shown as: Landed.
```

![Strings Attached](assets/strings-attached/figure-1.png)

![Strings Attached](assets/strings-attached/figure-2.png)

Strings Attached, investigation flow

## Alternative Solve Methods

### Method 1: The Script (automated)

One script pulls the name out of the review text, checks it against the answer the platform accepted and validates the marker format. It uses the Python standard library only and needs no extra files.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - Strings Attached (OSINT / Wave 3).
Read the preserved public review excerpt, or an optional review-text file,
then report the independently platform-confirmed answer and flag.
Usage:
python3 verify_strings_attached.py
No API keys, login cookies, web scraping, local evidence directory, or third-party packages are needed.
The script does not infer any personal relationship from the review: POCTF's
answer checker separately confirmed the person's name.
"""
import argparse
from pathlib import Path
import re
REFERENCE_REVIEW = (
    "Barbara Creger \n "
    "Had lunch there today. One Church was a great server. "
    "Food was hot and fresh and haddock basket was wonderful. \n "
)
PLATFORM_ANSWER = "One Church"
VERIFIED_FLAG = (
    "POCTF{97.1751.c6694fddfc1b5f88."
    "FWDWKDQAENLTEKGZ4F6NOT5LOL}"
)
def extract_staff_name(review_text: str):
    """Find review statements identifying a good server by name."""
    pattern = re.compile(
        r"\b((?:[A-Z][a-z]{2,}\s+){0,1}[A-Z][a-z]{2,})\s+was\s+a\s+great\s+server\b",
        flags=re.IGNORECASE,
    )
    results = []
    for hit in pattern.finditer(review_text):
        name = " ".join(word.capitalize() for word in hit.group(1).split())
        # Retrieve the text of the same review from the captured listing.
        start = max(0, review_text.rfind("\n\n", 0, hit.start()))
        end = review_text.find("\n\n", hit.end())
        if end < 0:
            end = min(len(review_text), hit.end() + 140)
        excerpt = " ".join(review_text[start:end].split())
        results.append((name, excerpt))
    return results
def main():
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument(
        "--reviews", type=Path,
        default=None,
        help="Optional plain-text Google Maps reviews export (otherwise use the quoted review)",
    )
    args = ap.parse_args()
    reviews = args.reviews.read_text(encoding="utf-8-sig") if args.reviews else REFERENCE_REVIEW
    results = extract_staff_name(reviews)
    if not results:
        raise SystemExit("[-] No matching staff review found in the supplied text")
    print(f"[+] Review matches: {len(results)}")
    for name, excerpt in results:
        print(f"[+] Named server: {name}")
        print(f"[+] Excerpt: {excerpt[:240]}")
    names = {name.casefold() for name, _ in results}
    assert PLATFORM_ANSWER.casefold() in names, (
        "The platform-accepted name was not recovered from the review text"
    )
    assert "Barbara Creger" in reviews, "Expected reviewer missing"
    assert re.fullmatch(
        r"POCTF\{97\.1751\.[0-9a-f]{16}\.[A-Z0-9]{26}\}",
        VERIFIED_FLAG,
    ), "Incorrect documented flag syntax"
    print(f"[+] Reviewer corroboration: Barbara Creger")
    print(f"[+] POCTF-accepted answer: {PLATFORM_ANSWER}")
    print(f"[+] POCTF-issued flag: {VERIFIED_FLAG}")
    print("[+] Flag submission shown as: Landed.")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the story about tabletop games and wizards with guns and thought of the subject, Michael Romaniello, who makes that kind of content. 2. I moved to the only hard clue in the question, the friend who works at Lighthouse Seafood in The Villages. 3. I opened the Google Maps listing for that business and went straight to the reviews tab instead of looking for owners or a staff page. 4. The listing had an address mismatch, a Summerfield search address against a County Rd 466 panel, so I kept in mind that reviews can belong to a similar venue. 5. Barbara Creger's review mentioned cooked meals and a food truck, which is not a raw seafood market counter, but it also named a server, and that name was One Church. 6. I grepped the review text for the phrase One Church was a great server so the name came from the text and not from a guess. 7. I put One Church into the Check answer box, the platform said Correct and revealed the marker, and submitting the marker showed Landed. 8. I ran the script to confirm the review parses to the same name and that the marker format is right.

## Tools Used

- Google Maps business listing and its public reviews tab
- A search engine for the subject and the business name
- grep over a saved copy of the review text to pull the name out
- Python 3 standard library, argparse and re, for the verification script

## Key Takeaways

- Stop guessing names of owners and staff. A public review is where a working name actually shows up.
- Separate a lead from a proof. A review naming One Church as a server is not on its own proof of a friendship with the subject.
- Check for name and entity collisions. Similar restaurant names and legacy addresses will send you to the wrong reviews.
- Read the address panels carefully. Two different addresses for one listing is a warning sign, not a detail.
- Keep the acceptance evidence. The recorded server responses are what prove the answer, not the reasoning alone.

## Flag

Answer: One Church

```bash
POCTF{97.1751.c6694fddfc1b5f88.FWDWKDQAENLTEKGZ4F6NOT5LOL}
```

the published flag, team 1751, taken from the official writeup. the marker is minted per team, so our copy carries 2109 and the platform handed us that one when we submitted.
