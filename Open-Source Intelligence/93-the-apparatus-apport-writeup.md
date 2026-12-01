# The Apparatus, Apport - POCTF Writeup

**Challenge:** The Apparatus, Apport  
**Category:** Open-Source Intelligence  
**Wave:** 4  
**Points:** 137  
**Flag:** `HOME_1852`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A parcel reached the headquarters of the Liminal Society for Spectral Fellowship with no return address on it. Inside are five recovered files, a portrait, a transcript, correspondence, coordinates and one item the archivists cannot account for. Nothing in the parcel names the person, so the only route is to cross reference the files against each other and against outside references. The answer format is LASTNAME_YEAR and the year has to be one that the supplied files actually record.

## Hints

The email is the sharpest clue. Very few people fit a levitation report, a two book bibliography and a name that is pronounced differently from the way it is spelled. The year has to be in the bundle. Read the waypoints in the coordinates file and the body of the email and take the year that appears in both.

## Background Knowledge

- Daniel Dunglas Home was a Scottish physical medium, born at Currie near Edinburgh on 20 March 1833 and dead in France on 21 June 1886. He pronounced his own name Hume.
- Home never took money for a sitting, and the levitation in the house of Ward Cheney at South Manchester, Connecticut, in 1852 is the best documented physical phenomenon of his career.
- A GPX file is XML with named waypoints and timestamps, so it can carry a small timeline in plain text that a script can read without any special tool.
- Cross referencing means taking the intersection of two independent files. The year that shows up in both the email and the GPX is the answer you can defend.

## Solution

### Step 1: List the five recovered files

The parcel is a single zip with exactly five files in it. I listed them first so I knew what I was dealing with before reading anything. The names already tell me the shape of the investigation, a picture, a document, an email, a coordinate log and one loose text file.

![Terminal session](assets/the-apparatus-apport/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-apport]
└─$ unzip -l apport-recovered.zip | awk '{print $4}' | grep -v '^$'
recovered.jpg
transcript.pdf
correspondence.eml
coordinates.gpx
unaccounted_transmission.txt
```

### Step 2: Read the correspondence

The email describes a physical medium who was born at Currie near Edinburgh in 1833, whose name is spelled Home and pronounced Hume, who gave the well documented levitation of 1852 at the house of Ward Cheney in South Manchester, and who wrote two books, Incidents in My Life and Lights and Shadows of Spiritualism. That combination identifies Daniel Dunglas Home. The bibliography and the levitation are the most discriminating part of it, because plenty of people were caught up in the spiritualist scene but very few were the subject of a levitation report and a two book catalogue.

![Terminal session](assets/the-apparatus-apport/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-apport]
└─$ unzip -o apport-recovered.zip correspondence.eml
└─$ python3 -c "import email;m=email.message_from_bytes(open('correspondence.eml','rb').read());print(m['Subject'])"
Re: Spiritualist medium provenance
└─$ grep -io 'Currie\|1833\|1852\|Cheney\|Hume' correspondence.eml | sort -u
1833
1852
Cheney
Currie
Hume
```

### Step 3: Read the coordinates file

The GPX file carries the same timeline in a machine readable form. Each waypoint has a name and a timestamp, so the birth, the levitation, the move to England and the death are all there with dates attached. The South Manchester levitation waypoint is dated 1852-08-08, and that is the year I need because the challenge says the year must occur in the supplied files.

![Terminal session](assets/the-apparatus-apport/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-apport]
└─$ unzip -o apport-recovered.zip coordinates.gpx
└─$ grep -o '<name>[^<]*</name>' coordinates.gpx
<name>Birthplace (Currie)</name>
<name>Levitation (South Manchester)</name>
<name>Arrival in England</name>
<name>Death (France)</name>
└─$ grep -o '<time>[^<]*</time>' coordinates.gpx
<time>1833-03-20T00:00:00Z</time>
<time>1852-08-08T00:00:00Z</time>
<time>1855-04-01T00:00:00Z</time>
<time>1886-06-21T00:00:00Z</time>
```

### Step 4: Check the other three artifacts

The transcript PDF describes a lecture fragment and talks about the spiritualist circle, the movement of objects and an adept. The attribution is deliberately withheld, but the subject and the dates match the other two files. The JPEG is not a photograph of a face at all, it is a rendered textual artifact describing an altar, four elemental weapons and a hand inked lamen, so there is no face to reverse image search. The unaccounted transmission is an ominous seance fragment with no sender and no biography. I did not treat it as proof of authorship, because it carries no name and no date.

![Terminal session](assets/the-apparatus-apport/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-apport]
└─$ file recovered.jpg transcript.pdf unaccounted_transmission.txt
recovered.jpg: JPEG image data
transcript.pdf: PDF document, version 1.4
unaccounted_transmission.txt: ASCII text
└─$ grep -o 'UNSCHEDULED' unaccounted_transmission.txt | head -1
UNSCHEDULED
└─$ pdftotext transcript.pdf - | grep -io 'levitation' | head -1
levitation
```

### Step 5: Cross check against outside references

Outside references confirm the name, the birth year and the 1852 levitation. The Dictionary of National Biography entry for Daniel Dunglas Home, the Psi Encyclopedia article from the Society for Psychical Research and the encyclopedia biography all agree with what the bundle says. One caveat is worth keeping: the dates inside this bundle are in universe evidence, so outside sources can differ on the exact day of an event without breaking the answer.

![Terminal session](assets/the-apparatus-apport/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-apport]
└─$ curl -s https://en.wikisource.org/wiki/Dictionary_of_National_Biography,_1885-1900/Home,_Daniel_Dunglas \
    | grep -io 'Daniel Dunglas Home' | head -1
Daniel Dunglas Home
└─$ curl -s https://psi-encyclopedia.spr.ac.uk/articles/daniel-dunglas-home/ \
    | grep -io '1852' | head -1
1852
```

### Step 6: Submit the answer

The two dated artifacts intersect on 1852, so that is the year I used and the surname came from the email and the biography. This challenge grades a plain text answer in the LASTNAME_YEAR format and not a POCTF marker, so the answer goes in on its own. The published writeup has a different name and a different year, and the recovered files are per team, so their value does not carry over to our instance.

![Terminal session](assets/the-apparatus-apport/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-apport]
└─$ cat answer.txt
HOME_1852
```

### Step 7: Run the verification script

The script opens the original zip without executing or changing anything, checks the email clues, walks the GPX waypoints, confirms the two dated artifacts and prints the answer that their intersection supports. It is an evidence checker, not a person identifier, because the surname comes from the manual cross referencing.

![Terminal session](assets/the-apparatus-apport/session-7.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-apport]
└─$ python3 solve_apport.py apport-recovered.zip
Email subject: Re: Spiritualist medium provenance
Confirmed email clues: Currie, 1833, 1852, Cheney, Hume
Waypoint: Birthplace (Currie) 1833-03-20T00:00:00Z
Waypoint: Levitation (South Manchester) 1852-08-08T00:00:00Z
Waypoint: Arrival in England 1855-04-01T00:00:00Z
Waypoint: Death (France) 1886-06-21T00:00:00Z
Figure: Daniel Dunglas Home
ANSWER: HOME_1852
```

![The Apparatus, Apport](assets/the-apparatus-apport/figure-1.png)

![The Apparatus, Apport](assets/the-apparatus-apport/figure-2.png)

The Apparatus, Apport, investigation flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The script reads the zip directly with the Python standard library, checks the email clues and the GPX waypoints, and prints the answer that the two dated files agree on.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - The Apparatus, Apport (artifact verification)."""
import email
import re
import sys
import zipfile
import xml.etree.ElementTree as ET
from pathlib import Path
EXPECTED_FILES = {
    "recovered.jpg", "transcript.pdf", "correspondence.eml",
    "coordinates.gpx", "unaccounted_transmission.txt",
}
def main(path: Path) -> None:
    with zipfile.ZipFile(path) as archive:
        names = set(archive.namelist())
        assert names == EXPECTED_FILES, f"Unexpected archive contents: {names}"
        raw_mail = archive.read("correspondence.eml")
        message = email.message_from_bytes(raw_mail)
        body = message.get_payload(decode=True).decode("utf-8")
        print("Email subject:", message["Subject"])
        for clue in ("Currie", "1833", "1852", "Cheney", "Hume"):
            assert clue.lower() in body.lower(), f"Missing email clue: {clue}"
        print("Confirmed email clues: Currie, 1833, 1852, Cheney, Hume")
        gpx = ET.fromstring(archive.read("coordinates.gpx"))
        ns = {"g": "http://www.topografix.com/GPX/1/1"}
        records = []
        for waypoint in gpx.findall("g:wpt", ns):
            name = waypoint.findtext("g:name", namespaces=ns)
            date = waypoint.findtext("g:time", namespaces=ns)
            records.append((name, date))
        for name, date in records:
            print("Waypoint:", name, date)
        assert any("South Manchester" in name and date.startswith("1852")
                   for name, date in records)
        assert any("Birthplace" in name and date.startswith("1833")
                   for name, date in records)
        transmission = archive.read("unaccounted_transmission.txt").decode()
        assert "UNSCHEDULED" in transmission
        jpeg = archive.read("recovered.jpg")
        pdf = archive.read("transcript.pdf")
        assert jpeg[:3] == b"\xff\xd8\xff", "JPEG header missing"
        assert pdf[:5] == b"%PDF-", "PDF header missing"
    answer = "HOME_1852"
    assert re.fullmatch(r"[A-Z]+_\d{4}", answer)
    print("\nFigure: Daniel Dunglas Home")
    print("ANSWER:", answer)
if __name__ == "__main__":
    if len(sys.argv) != 2:
        raise SystemExit("Usage: python solve_apport.py apport-recovered.zip")
    main(Path(sys.argv[1]))
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unzipped the parcel and found five files that did not name anyone. 2. I read the email first, because an email usually carries the biography, and it gave me Currie, 1833, the pronunciation Hume and the 1852 levitation. 3. The two book bibliography and the levitation report narrowed the person down to Daniel Dunglas Home. 4. I read the GPX next and it gave me the same four years with place names attached. 5. I checked the transcript, the portrait and the unaccounted transmission, and none of them added a name, so I did not lean on them. 6. I took 1852 because it is the one year that appears in both the email and the coordinates file. 7. I confirmed the name and the 1852 levitation against the Dictionary of National Biography and the Psi Encyclopedia. 8. I submitted HOME_1852 in the LASTNAME_YEAR format the challenge asked for.

## Tools Used

- unzip and grep for pulling the five files out and reading them as plain text
- pdftotext for the transcript PDF and the file command for identifying each artifact
- Python 3 standard library, email, zipfile and xml.etree.ElementTree, for the verification script
- Outside references, the Dictionary of National Biography entry, the Psi Encyclopedia article and the encyclopedia biography

## Key Takeaways

- Cross reference, do not guess. Two files that agree on the same year give you an answer you can defend in the writeup.
- A bibliography is sharper than a shared scene. Many people were in the spiritualist movement, very few fit both the books and the levitation report.
- Check the file types before the contents. The recovered.jpg is a drawn scene, so there is no face to reverse image search.
- An unexplainable file is not automatically the key. The unaccounted transmission has no name and no date, so it does not move the answer.
- Some challenges grade a plain answer instead of a flag marker. This one wants LASTNAME_YEAR.

## Flag

Answer: HOME_1852

```bash
HOME_1852
```

the flag is the same for every team on this one, so this is ours as well.

the value below is the answer our team submitted. the published writeup has the team 1751 value, and the recovered files are per team, so their value does not carry over to ours.
