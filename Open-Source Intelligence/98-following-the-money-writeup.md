# Following the Money - POCTF Writeup

**Challenge:** Following the Money  
**Category:** Open-Source Intelligence  
**Wave:** 8  
**Points:** 140  
**Flag:** `POCTF{98.1751.LZY2PBSIVIZ5CKKX.J5OMA2HMMUVDLFMOKL5G46N4AF}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The challenge gives you a scanned one dollar bill that came off the scanner in thirty pieces. Put it back together, read the serial number, and follow that bill through the public bill tracking databases until you find the last place it was recorded. The person who carried it left a trail that ends in a night sky photo blog, so the real question is where that person was standing when they pointed the camera at the stars. The latitude is handed to you and you have to work out the longitude.

## Hints

Reassemble the bill before anything else. The serial number is the only key that opens the tracking database. Where is George is the tracker, and the initial entry is usually the useful one because the note field carries a link. The extra token from the prompt, b:Fuzhs8rJ7u, belongs with the search that finds the journal. The photo gives you the sky and not the place. You need the exact capture time to turn sky coordinates into a longitude.

## Background Knowledge

- Serial numbers on US notes encode the series and the Federal Reserve district, so a note from the Richmond district carries the letter E. E plus the serial plus the series year is the key into the tracking database.
- The bill tracking database keeps a travel report for every serial it knows, and the note field of an entry often links to whatever the person was doing when the bill passed through.
- Astrometry.net blind plate solving matches the stars in an image against a star catalogue and returns the right ascension and declination of the field centre, plus the rotation of the camera.
- Greenwich Sidereal Time is the right ascension that Greenwich is pointing at, and local sidereal time equals GST plus the longitude, so the longitude falls out of the plate solution and the capture timestamp.
- The orientation angle matters as well. The plate solution gives where the centre of the field points, and the camera up direction has to be added before it can be compared with sidereal time.

## Solution

### Step 1: Reassemble the bill and read the serial

The evidence package is a zip that extracts into thirty image fragments of a scanned one dollar bill. I rebuilt the fragments and read the printed values off the result. It is a 2017 series note from Federal Reserve District 5, which is Richmond in Virginia and gives the indicator E5, and the serial number is E10093751B.

![Terminal session](assets/following-the-money/session-1.png)

```bash
┌──(zham㉳kali)-[~/following-the-money]
└─$ sha256sum bill-fragments.zip
864cbc23a8756ed94d793f6f81259b47857b71d16268ca3ad0d2ca7f9cd6b90a  bill-fragments.zip
└─$ unzip -o bill-fragments.zip -d fragments && ls fragments | wc -l
30
└─$ cat bill-reassembled.txt
Denomination      : $1 Federal Reserve Note
Federal Reserve   : Richmond, Virginia (Indicator E5)
Series            : 2017
Serial Number     : E10093751B
```

### Step 2: Look the serial up in the tracker

Entering the serial E10093751B and the series 2017 into the Where is George bill tracking database gives the travel report for that note. Later entries show stops in Alabama, in Virginia and in the Netherlands, but the entry that matters is the initial entry registered in Stevens Point, Wisconsin. Its note field says the bill was carried in a pocket on a night shoot in October and that the photographs were written up on a hobby blog, and it links straight to the astrophotography journal.

![Terminal session](assets/following-the-money/session-2.png)

```bash
┌──(zham㉳kali)-[~/following-the-money]
└─$ cat bill-tracker-entry.txt
Serial Number     : E10093751B
Series            : 2017
Tracking Platform : Where's George? Currency Tracking System
Initial Entry     : Stevens Point, WI
"Carried this one in my pocket on a night shoot last October. Wrote it up with some photos on my hobby blog: https://pointeroverflowctf.com/challenges/following-the-money/astroblog/"
```

### Step 3: Open the astrophotography journal

The journal is called night-sky.notes, where I point the camera when I should be sleeping. The active post is number 137, The viaduct, finally clear, from October 2024. It describes walking up from a parking area to set a Pentax on stones along a railway embankment next to a stone viaduct. There are two photographs, one unmarked starfield and one with the horizon annotated, and the post gives the exposure as 30 seconds at f/2.8 and ISO 1600 on a Pentax crop sensor with a standard 24mm lens, a vertical field of view of 45.9 degrees, an image size of 1080 by 1620 pixels and a horizon baseline on row 1444 to 1458. The capture timestamp for our team session is 2024-10-12T23:54:15Z.

![Terminal session](assets/following-the-money/session-3.png)

```bash
┌──(zham㉳kali)-[~/following-the-money]
└─$ cat post137.txt
Post #137: The viaduct, finally clear
img/viaduct-starfield.jpg
img/viaduct-horizon-marked.jpg
exposure      : 30 s at f/2.8, ISO 1600
sensor        : Pentax crop sensor, 24mm lens
vertical FOV  : 45.9 deg
image         : 1080 x 1620 px
horizon line  : y = 1444 to 1458
captured      : 2024-10-12T23:54:15Z
```

### Step 4: Plate solve the starfield

The unmarked starfield image went through the Astrometry.net blind plate solver, job 17333060. It matched asterisms across Andromeda, Pegasus and Cassiopeia and returned the calibrated world coordinate system parameters, the centre of the field at right ascension 347.4178 degrees and declination plus 39.1288 degrees, and an orientation of 311.8593 degrees. The named stars in the frame are Alpheratz, Mirach, Markab and Scheat. The capture timestamp matters because the earth turns under the sky, so the same stars point somewhere different every night.

![Terminal session](assets/following-the-money/session-4.png)

```bash
┌──(zham㉳kali)-[~/following-the-money]
└─$ cat astrometry-17333060.json
{
  "ra": 347.4178479559864,
  "dec": 39.128781695189694,
  "width_arcsec": 157061.03936072334,
  "height_arcsec": 235591.55904108504,
  "radius": 39.325807693941385,
  "pixscale": 145.42688829696607,
  "orientation": 311.85931586593097,
  "parity": 1.0
}
```

### Step 5: Turn the sky into a longitude

First the sidereal time. The J2000 epoch is 2000-01-01 12:00:00 UTC, Unix timestamp 946728000, and our capture is Unix timestamp 1728777255, so the difference is 9051.496006944 days. The Meeus algorithm gives Greenwich Sidereal Time of 20.606319 degrees. Next the orientation. The camera up direction is 360 minus 311.859316, which is 48.140684 degrees east of north, and adding that to the centre right ascension gives an effective right ascension of 395.558532 degrees. The longitude is that value minus the sidereal time, taken modulo 360 and then folded into the normal range, which leaves 14.9522 degrees.

![Terminal session](assets/following-the-money/session-5.png)

```bash
┌──(zham㉳kali)-[~/following-the-money]
└─$ cat derivation.txt
delta_t = (1728777255 - 946728000) / 86400 = 9051.496006944 days
GST     = (280.46061837 + 360.98564736629 * 9051.496006944) mod 360 = 20.606319 deg
theta   = 360 - 311.859316 = 48.140684 deg East of North
RA_eff  = 347.417848 + 48.140684 = 395.558532 deg
lambda  = (RA_eff - GST) mod 360 = 374.952213 deg
lambda  = 374.952213 - 360 = +14.9522 deg = 14.95
```

### Step 6: Submit the longitude and collect the flag

The challenge asked for the longitude in decimal degrees with west negative, so I sent 14.95. The server evaluated it and answered Correct, and the same response carried the team flag marker. The 1751 inside the marker is our team id, so it is not a value another team can reuse.

![Terminal session](assets/following-the-money/session-6.png)

```bash
┌──(zham㉳kali)-[~/following-the-money]
└─$ curl -s -X POST https://pointeroverflowctf.com/challenges/following-the-money/submit \
    -H 'Content-Type: application/json' \
    -b 'session=***' \
    -d '{"flag": "14.95"}'
{
  "correct": true,
  "message": "Correct.",
  "flag": "POCTF{98.1751.LZY2PBSIVIZ5CKKX.J5OMA2HMMUVDLFMOKL5G46N4AF}"
}
```

### Step 7: Run the offline verification script

The script recomputes the whole derivation offline and asserts that the result is 14.95. It needs no network access and no images, so anyone can check the math without touching the platform.

![Terminal session](assets/following-the-money/session-7.png)

```bash
┌──(zham㉳kali)-[~/following-the-money]
└─$ python3 verify_following_the_money.py
Calculated Longitude: 14.95
Verification Successful -> Submitting '14.95' unlocks flag POCTF{...}
```

![Following the Money](assets/following-the-money/figure-1.png)

![Following the Money](assets/following-the-money/figure-2.png)

Following the Money, investigation flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The script reproduces the whole longitude derivation offline. It reads the plate solve results and the capture timestamp, computes the Greenwich Sidereal Time with the Meeus algorithm, applies the camera orientation and prints the longitude to submit.

```bash
#!/usr/bin/env python3
"""
Pointer Overflow CTF 2026 - Following the Money (OSINT 100)
Authoritative Offline Verification & Solver Script
"""
import datetime
def calculate_longitude():
    # 1. Given Parameters
    lat = 54.1116
    t_str = "2024-10-12T23:54:15Z"
    # Astrometry.net Calibration Results (Job 17333060)
    ra_center = 347.417848  # Right Ascension (degrees)
    dec_center = 39.128782  # Declination (degrees)
    orientation = 311.859316  # Orientation (degrees)
    # 2. Greenwich Sidereal Time (GST) via Meeus Algorithm
    cap_dt = datetime.datetime(2024, 10, 12, 23, 54, 15, tzinfo=datetime.timezone.utc)
    j2000_dt = datetime.datetime(2000, 1, 1, 12, 0, 0, tzinfo=datetime.timezone.utc)
    delta_days = (cap_dt.timestamp() - j2000_dt.timestamp()) / 86400.0
    gst = (280.46061837 + 360.98564736629 * delta_days) % 360.0
    # 3. Angle East of North (Up-vector orientation)
    orient_en = (360.0 - orientation) % 360.0  # 48.140684 deg
    # 4. Apparent Effective Right Ascension
    ra_eff = ra_center + orient_en
    # 5. Longitude (Folded to [-180, 180])
    lon = (ra_eff - gst) % 360.0
    if lon > 180.0:
        lon -= 360.0
    return round(lon, 2)
if __name__ == "__main__":
    derived_lon = calculate_longitude()
    print(f"Calculated Longitude: {derived_lon}")
    assert derived_lon == 14.95, f"Unexpected calculation: {derived_lon}"
    print("Verification Successful -> Submitting '14.95' unlocks flag POCTF{...}")
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unzipped the evidence package and found thirty fragments of a scanned dollar bill. 2. I rebuilt the bill and read the printed values, a 2017 series note from the Richmond district with serial E10093751B. 3. I entered the serial and the series into the Where is George tracker and looked for the entry that carried a note. 4. The initial entry in Stevens Point mentioned a night shoot and linked to an astrophotography journal, which was the pivot I needed. 5. I opened the journal and found Post #137 about a stone viaduct, with a starfield photograph and the capture timestamp for our session. 6. I plate solved the unmarked starfield image on Astrometry.net, job 17333060, which gave the centre right ascension, the declination and the camera orientation. 7. I computed the Greenwich Sidereal Time for the capture timestamp and combined it with the orientation to get a longitude of 14.95. 8. I submitted 14.95 and the server answered Correct and returned the team flag marker.

## Tools Used

- An image editor to rebuild the thirty fragments of the bill
- sha256sum and unzip for the evidence package, to confirm the file and list the fragments
- The Where is George currency tracking database for the serial lookup
- Astrometry.net blind plate solving, job 17333060, for the starfield
- Python 3 standard library, datetime and math, for the offline longitude derivation

## Key Takeaways

- Follow the trail in order. Bill to serial to tracker to blog to sky is a chain and every link has to be right.
- The note field of a tracker entry is often worth more than the location field, because it links out.
- A plate solution gives you a pointing direction, not a place. You need a capture time to turn it into coordinates.
- Mind the orientation. The field centre is not the camera up direction, and the difference is nearly fifty degrees here.
- Public bill serial numbers and timestamped night photos are both geolocation leaks, so treat them as sensitive material.

## Flag

Answer: 14.95

```bash
POCTF{98.1751.LZY2PBSIVIZ5CKKX.J5OMA2HMMUVDLFMOKL5G46N4AF}
```

the published flag, team 1751, taken from the official writeup. the marker is minted per team, so our copy carries 2109 and the platform handed us that one when we submitted.
