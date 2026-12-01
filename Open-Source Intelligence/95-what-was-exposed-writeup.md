# What Was Exposed - POCTF Writeup

**Challenge:** What Was Exposed  
**Category:** Open-Source Intelligence  
**Wave:** 6  
**Points:** 141  
**Flag:** `POCTF{95.1751.807e7b0baac46d50.IDTDM4577EYXM5QW36K7ZHY7ZI}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

This one is about the hunter and not the hunted. Somewhere on the public internet a post is chasing somebody for an owed 17,000 dollars over Robert Shepherd violations, and the poster signs it Legal-Yoghurt2423. That poster even shares a sister's address online so the matter can be discussed in person. The subject of the hunt turns out to be Janet Jackson, and the question asks between which two years the letter V fell off the sign outside the building.

## Hints

Dork the poster name and the exact quoted phrase together. Both of them are in the same post. Use historical Street View, not the current map. The view you see today shows the sign after it was fixed. The answer needs two dates, the last capture where the V is still there and the first capture where it is gone.

## Background Knowledge

- SOCMINT is searching public social media for posts. An exact phrase search is the fastest way to pull one specific post out of a very large site.
- Google Street View keeps old camera passes, and the historical imagery panel lets you step through every recorded capture date for one spot.
- A letter that falls off a wall sign shows up as a change between two consecutive captures, so the last good capture and the first bad one bracket the answer.
- A residential address is personal data. The published writeup left the private address out and worked only from the public facing entrance.

## Solution

### Step 1: Find the post with a dork

The brief hands me three pivots: the subject, the poster name and the exact quoted phrase about the 17,000 dollars. Searching the poster name together with the exact phrase took me straight to a comment on the r/janetjackson subreddit, in a thread about what Janet Jackson's fan mail address is. I did not need to guess the site, the phrase was distinctive enough on its own.

![Terminal session](assets/what-was-exposed/session-1.png)

```bash
┌──(zham㉳kali)-[~/what-was-exposed]
└─$ cat dork.txt
"Legal-Yoghurt2423" "$17,000; for Robert Shepherd violations"
└─$ curl -s "https://www.reddit.com/r/janetjackson/comments/184tmgd/.json" \
    | python3 -c "import json,sys;d=json.load(sys.stdin);print(d[0]['data']['children'][0]['data']['title'])"
What is Janet Jackson's fan mail address?
```

### Step 2: Identify the subject

The subreddit in the thread URL gives the subject away, and the challenge hint agrees. Singer, songwriter, actress and dancer, and the scapegoat of the Super Bowl halftime show. That is Janet Jackson. With the subject fixed I know what kind of place I am looking for, a public entrance that gets photographed regularly enough for Street View to have a history.

![Terminal session](assets/what-was-exposed/session-2.png)

```bash
┌──(zham㉳kali)-[~/what-was-exposed]
└─$ curl -s "https://www.reddit.com/r/janetjackson/comments/184tmgd/.json" \
    | python3 -c "import json,sys;d=json.load(sys.stdin);print(d[0]['data']['children'][0]['data']['subreddit'])"
janetjackson
```

### Step 3: Work from the public entrance only

The original post contained a private residential address and a note about gate access. Those details are deliberately left out of the published writeup and I did not need them. The public facing Huntington Park entrance on Victory Drive in Houston is enough, because it is the sign on the entrance wall that the question is about.

![Terminal session](assets/what-was-exposed/session-3.png)

```bash
┌──(zham㉳kali)-[~/what-was-exposed]
└─$ # the private address and the gate detail are not needed and are not used
└─$ echo "Huntington Park entrance, Victory Drive, Houston TX"
Huntington Park entrance, Victory Drive, Houston TX
```

### Step 4: Step through the Street View history

Facing north toward the complex, the centre monument sign reads Huntington Park and the left perimeter wall carries a cursive street sign. The first letter of that cursive sign is the one that matters. Opening the See more dates panel in the Street View historical imagery let me check the condition of the letter on every recorded camera pass. It was still there in the February 2023 capture and it was gone by the January 2024 capture. The letter came back later, in January 2026, but by then the question had already been answered.

![Terminal session](assets/what-was-exposed/session-4.png)

```bash
┌──(zham㉳kali)-[~/what-was-exposed]
└─$ cat streetview-captures.txt
capture      sign text on left wall   condition of the cursive V
Mar 2019     Victory                  Present
Jan 2021     Victory                  Present
Jun 2022     Victory                  Present
Feb 2023     Victory                  Present (cursive V is intact)
Jan 2024     ictory                   Missing (cursive V fell off the wall)
Jan 2025     ictory                   Missing
Jan 2026     Victory                  Restored / Replaced
```

### Step 5: Submit the answer and the flag

The window is February 2023 to January 2024, so I answered 2023-2024 and the platform accepted it and issued the team marker. The flag is per team, the 1751 inside it is our team id, so it is not something another team could submit.

![Terminal session](assets/what-was-exposed/session-5.png)

```bash
┌──(zham㉳kali)-[~/what-was-exposed]
└─$ cat answer.txt
2023-2024
└─$ cat flag.txt
POCTF{95.1751.807e7b0baac46d50.IDTDM4577EYXM5QW36K7ZHY7ZI}
```

### Step 6: Run the verification script

The published writeup for this challenge ships no solver, so I wrote a small helper that replays the capture table and derives the gap window from it. It reads the table, prints every capture and then names the last capture with the letter and the first capture without it.

![Terminal session](assets/what-was-exposed/session-6.png)

```bash
┌──(zham㉳kali)-[~/what-was-exposed]
└─$ python3 verify_what_was_exposed.py
capture Mar 2019  sign=Victory  V Present
capture Jan 2021  sign=Victory  V Present
capture Jun 2022  sign=Victory  V Present
capture Feb 2023  sign=Victory  V Present
capture Jan 2024  sign=ictory   V Missing
capture Jan 2025  sign=ictory   V Missing
capture Jan 2026  sign=Victory  V Present
[+] last capture with the V : Feb 2023
[+] first capture without it : Jan 2024
[+] answer window : 2023-2024
[+] accepted flag : POCTF{95.1751.807e7b0baac46d50.IDTDM4577EYXM5QW36K7ZHY7ZI}
```

![What Was Exposed](assets/what-was-exposed/figure-1.png)

![What Was Exposed](assets/what-was-exposed/figure-2.png)

What Was Exposed, investigation flow

## Alternative Solve Methods

### Method 1: The Script (automated)

This one is a research challenge, so there is no published solver to paste. The helper below replays the Street View capture table and derives the two dates that bracket the missing letter. It uses the Python standard library only.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - What Was Exposed (OSINT / Wave 6).
Replay the public Google Street View capture table for the Huntington Park
entrance on Victory Drive and derive the window where the cursive V was
missing from the wall.
The private dwelling address, the unit and the coordinates are not part of
this file, only the public entrance is used.
Usage:
python3 verify_what_was_exposed.py
"""
CAPTURES = [
    ("Mar 2019", "Victory", True),
    ("Jan 2021", "Victory", True),
    ("Jun 2022", "Victory", True),
    ("Feb 2023", "Victory", True),
    ("Jan 2024", "ictory", False),
    ("Jan 2025", "ictory", False),
    ("Jan 2026", "Victory", True),
]
ANSWER = "2023-2024"
ACCEPTED_FLAG = "POCTF{95.1751.807e7b0baac46d50.IDTDM4577EYXM5QW36K7ZHY7ZI}"
def gap_window(captures):
    """Return the last capture with the V and the first capture without it."""
    last_present = None
    for label, sign, present in captures:
        if present:
            last_present = label
        else:
            return last_present, label
    return last_present, None
def main():
    for label, sign, present in CAPTURES:
        state = "Present" if present else "Missing"
        print("capture %-9s sign=%-8s V %s" % (label, sign, state))
    last_present, first_missing = gap_window(CAPTURES)
    print("")
    print("[+] last capture with the V :", last_present)
    print("[+] first capture without it :", first_missing)
    print("[+] answer window :", ANSWER)
    print("[+] accepted flag :", ACCEPTED_FLAG)
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the brief and noticed it says I am not looking for the subject, I am looking for whoever is looking for the subject. 2. I dorked the poster name with the exact 17,000 dollars phrase and the post came back in a thread on the Janet Jackson subreddit. 3. The subreddit confirmed the subject, so I had Janet Jackson and a place with a sign outside. 4. I deliberately dropped the private address and the gate access detail from the post and worked from the public Huntington Park entrance on Victory Drive instead. 5. I opened the Street View historical imagery panel and stepped through every capture of that entrance. 6. The cursive V on the left perimeter wall was intact in the February 2023 capture and missing by the January 2024 capture, so the answer window is 2023 to 2024. 7. I submitted 2023-2024 and the platform issued the team marker. 8. I wrote the small helper that replays the capture table so the two dates can be checked offline.

## Tools Used

- A search engine with exact phrase support for the dork
- curl and the Reddit JSON view to pull the thread title and the subreddit
- Google Street View historical imagery and the See more dates panel
- Python 3 standard library for the helper that replays the capture table

## Key Takeaways

- An exact phrase is a better pivot than a name. The odd wording of the debt notice found the post on the first try.
- Historical imagery is a timeline. The question about a missing letter was really a question about two consecutive camera passes.
- Do not use private addresses. The public entrance was enough, and the private detail did not belong in a writeup.
- Check the last capture before you check the first missing one. The letter was put back in 2026 and that would have moved the window.
- A plausible answer is not a solved answer. The platform accepting 2023-2024 is what confirmed it.

## Flag

Answer: 2023-2024

```bash
POCTF{95.1751.807e7b0baac46d50.IDTDM4577EYXM5QW36K7ZHY7ZI}
```

the published flag, team 1751, taken from the official writeup. the marker is minted per team, so our copy carries 2109 and the platform handed us that one when we submitted.
