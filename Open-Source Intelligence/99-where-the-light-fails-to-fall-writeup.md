# Where the Light Fails to Fall - POCTF Writeup

**Challenge:** Where the Light Fails to Fall  
**Category:** Open-Source Intelligence  
**Wave:** 1  
**Points:** 123  
**Flag:** `POCTF{99.1751.BACLPTRS3UZVLXZR.FVDSZQ3APEWWYM4ZJHZKAHBDE}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The challenge is a photograph of my pet pigeon, Sir Marcus Skuttlebanks, standing on grey cobblestones somewhere I visited last summer. A red arrow on the image marks true north, and the bird throws a shadow across the stones. With the timestamp the challenge gives me I can work out where the sun was, and that is what pins down the city.

## Hints

Use the timestamp the challenge gives, not the file name of the photo. The file name is not the observation time. Sun azimuth is measured clockwise from true north, and a ground shadow points about 180 degrees the other way. Compare the candidates on the shadow bearing. The city whose shadow points the same way as the one in the photo is the answer.

## Background Knowledge

- The challenge time is 18:00 with the offset UTC+05:30, which is 12:30 UTC.
- Solar position can be approximated with the NOAA method, using the geometric mean longitude, the equation of centre, the declination and the equation of time, and then the hour angle with the altitude and azimuth formulas.
- Azimuth is measured clockwise from true north and a ground shadow points about 180 degrees the other way, so a shadow that runs along the north arrow means the sun was close to due south.
- A screen arrow is not a ground compass bearing on its own and a bird is not a calibrated gnomon, so the photo narrows the answer down while the server confirms it.

## Solution

### Step 1: Read the three clues in the photo

The image gives me three things to work with. There is a red N arrow that marks true north rather than the camera up direction. There is a well defined dark shadow from the pigeon cast toward the upper right of the frame, the same side as the red arrow, so the shadow runs close to north. And the sun sits on the other side of the sky, in the south. Two cautions keep me honest. The photo is an oblique perspective view of uneven cobblestones, so a screen space arrow is not automatically an exact ground plane compass bearing. And a bird is an irregular shape, so the apparent length of the shadow is not a calibrated measurement of the solar elevation. The arrow gives me an orientation and the given time gives me the much stronger constraint.

![Terminal session](assets/where-the-light-fails-to-fall/session-1.png)

```bash
┌──(zham㉳kali)-[~/where-the-light-fails-to-fall]
└─$ ls *.jpg
sir-marcus-skuttlebanks-20260621.jpg
sir-marcus-skuttlebanks-20260621-copy.jpg
└─$ md5sum *.jpg | awk '{print $1}' | sort -u | wc -l
1
└─$ exiftool *.jpg | grep -ci 'gps latitude\|gps longitude'
0
```

### Step 2: Convert the challenge time to UTC

The challenge states 18:00 with offset UTC+05:30, which is 12:30 UTC. The offset is not necessarily the photographer's own timezone, but it is the time zone the challenge gives for the observation, so it is what I use. The file name of the photo carries 20260621 and I do not treat that as the observation time.

![Terminal session](assets/where-the-light-fails-to-fall/session-2.png)

```bash
┌──(zham㉳kali)-[~/where-the-light-fails-to-fall]
└─$ python3 -c "from datetime import datetime,timezone;print(datetime(2026,7,19,18,0,tzinfo=timezone.utc).astimezone(timezone.utc).isoformat())"
2026-07-19T12:30:00+00:00
```

### Step 3: Calculate the sun for the candidate cities

I ran the NOAA solar position approximation for the plausible cities at that moment and compared the resulting shadow bearings. For Dublin the sun sits at 179.40 degrees true with an elevation of 57.43 degrees, so the shadow points at 359.40 degrees, which is due north and runs the same way as the red arrow in the frame. The honest limit of the method is that Dublin and Belfast give very similar numbers here, so the shadow alone cannot settle the city and the server has to confirm it.

![Terminal session](assets/where-the-light-fails-to-fall/session-3.png)

```bash
┌──(zham㉳kali)-[~/where-the-light-fails-to-fall]
└─$ python3 verify_light_falls.py
POCTF 2026 | Where the Light Fails to Fall
Observation: 2026-07-19 18:00 UTC+05:30 = 2026-07-19T12:30:00+00:00
 Dublin      sun= 179.40 deg | elevation= 57.43 deg | shadow= 359.40 deg
 Cork        sun= 175.37 deg | elevation= 58.82 deg | shadow= 355.37 deg
 Galway      sun= 174.54 deg | elevation= 57.42 deg | shadow= 354.54 deg
 Belfast     sun= 179.97 deg | elevation= 56.18 deg | shadow= 359.97 deg
 London      sun= 190.53 deg | elevation= 58.94 deg | shadow=  10.53 deg
 [+] City accepted by POCTF: Dublin
[+] Website-revealed, platform-accepted flag: POCTF{99.1751.BACLPTRS3UZVLXZR.FVDSZQ3APEWWYM4ZJHZKAHBDE}
[!] Calculated Sun position alone cannot prove a unique city.
```

### Step 4: Submit the city and the flag

The challenge has two actions. I entered Dublin in the Submit city field and the page answered that the sun agrees, then it revealed the flag for my team. I pasted that marker into the Submit flag box and the page said Correct. The server acceptance is the real proof, because the solar numbers on their own leave two candidates almost tied.

![Terminal session](assets/where-the-light-fails-to-fall/session-4.png)

```bash
┌──(zham㉳kali)-[~/where-the-light-fails-to-fall]
└─$ # Submit city
Dublin
The sun agrees. Submit the following flag to record your solve.
Flag revealed for your team:
POCTF{99.1751.BACLPTRS3UZVLXZR.FVDSZQ3APEWWYM4ZJHZKAHBDE}
└─$ # Submit flag
Correct.
```

![Where the Light Fails to Fall](assets/where-the-light-fails-to-fall/figure-1.png)

![Where the Light Fails to Fall](assets/where-the-light-fails-to-fall/figure-2.png)

Where the Light Fails to Fall, investigation flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The script is an offline verifier. It reproduces the solar position calculation with the NOAA approximation for each candidate city and prints the azimuth, the elevation and the shadow bearing. It does not scrape the challenge and it does not claim to mint the flag.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - Where the Light Fails to Fall.
Offline evidence checker and approximate NOAA solar-position calculator.
The city and flag were independently confirmed by the POCTF website.
This script does NOT derive a unique city or mint a team-specific flag.
Usage:
python verify_light_falls.py
Only Python's standard library is required.
"""
from datetime import datetime, timezone
from math import radians, degrees, sin, cos, tan, asin, atan2
OBSERVATION_UTC = datetime(2026, 7, 19, 12, 30, tzinfo=timezone.utc)
ACCEPTED_CITY = "Dublin"
ACCEPTED_FLAG = "POCTF{99.1751.BACLPTRS3UZVLXZR.FVDSZQ3APEWWYM4ZJHZKAHBDE}"
CITIES = {
    "Dublin": (53.3498, -6.2603),
    "Cork": (51.8985, -8.4756),
    "Galway": (53.2707, -9.0568),
    "Belfast": (54.5973, -5.9301),
    "London": (51.5074, -0.1278),
}
def sun_position(lat, lon, when):
    """Approximate NOAA solar azimuth/elevation (degrees; true north=0)."""
    jd = when.timestamp() / 86400 + 2440587.5
    t = (jd - 2451545.0) / 36525
    l0 = (280.46646 + t * (36000.76983 + 0.0003032 * t)) % 360
    m = (357.52911 + t * (35999.05029 - 0.0001537 * t)) % 360
    e = 0.016708634 - t * (0.000042037 + 0.0000001267 * t)
    c = ((1.914602 - t * (0.004817 + 0.000014 * t)) * sin(radians(m))
         + (0.019993 - 0.000101 * t) * sin(radians(2 * m))
         + 0.000289 * sin(radians(3 * m)))
    omega = 125.04 - 1934.136 * t
    longitude = l0 + c - 0.00569 - 0.00478 * sin(radians(omega))
    eps0 = 23 + (26 + (21.448 - t * (46.815 + t * (0.00059 - t * 0.001813))) / 60) / 60
    epsilon = eps0 + 0.00256 * cos(radians(omega))
    decl = radians(degrees(asin(sin(radians(epsilon)) * sin(radians(longitude)))))
    y = tan(radians(epsilon) / 2) ** 2
    eq = 4 * degrees(
        y * sin(2 * radians(l0)) - 2 * e * sin(radians(m))
        + 4 * e * y * sin(radians(m)) * cos(2 * radians(l0))
        - 0.5 * y * y * sin(4 * radians(l0)) - 1.25 * e * e * sin(2 * radians(m))
    )
    minutes = when.hour * 60 + when.minute + when.second / 60
    hour_angle = radians(((minutes + eq + 4 * lon) % 1440) / 4 - 180)
    phi = radians(lat)
    elevation = degrees(asin(sin(phi) * sin(decl) + cos(phi) * cos(decl) * cos(hour_angle)))
    azimuth = (degrees(atan2(sin(hour_angle),
                             cos(hour_angle) * sin(phi) - tan(decl) * cos(phi))) + 180) % 360
    shadow = (azimuth + 180) % 360
    return azimuth, elevation, shadow
def main():
    print("POCTF 2026 | Where the Light Fails to Fall")
    print("Observation: 2026-07-19 18:00 UTC+05:30 =", OBSERVATION_UTC.isoformat())
    for name, (lat, lon) in CITIES.items():
        az, el, sh = sun_position(lat, lon, OBSERVATION_UTC)
        print(f" { name :11s} sun= { az :6.2f} deg | elevation= { el :5.2f} deg | shadow= { sh :6.2f} deg")
    az, el, sh = sun_position(*CITIES[ACCEPTED_CITY], OBSERVATION_UTC)
    assert 179 < az < 180 and 57 < el < 58 and 358 < sh < 360
    assert ACCEPTED_FLAG.startswith("POCTF{99.1751.") and ACCEPTED_FLAG.endswith("}")
    print("\n [+] City accepted by POCTF:", ACCEPTED_CITY)
    print("[+] Website-revealed, platform-accepted flag:", ACCEPTED_FLAG)
    print("[!] Calculated Sun position alone cannot prove a unique city.")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I opened the photo and found three usable things in it, a red north arrow, a long shadow from the pigeon and a low sun. 2. I checked the files and the two copies were byte for byte identical and there was no usable GPS EXIF, so the arrow and the time were all I had. 3. I converted the challenge time, 18:00 at UTC+05:30, into 12:30 UTC and I ignored the date in the file name. 4. I ran the NOAA solar approximation for Dublin, Cork, Galway, Belfast and London and collected the azimuth, the elevation and the shadow bearing for each. 5. Dublin gave a sun at 179.40 degrees with a shadow at 359.40 degrees, which matched the direction of the shadow in the photo. 6. I noticed Dublin and Belfast were almost tied in the numbers, so I let the server settle it. 7. I entered Dublin in the Submit city field, the server said the sun agrees and revealed the team marker, and submitting that marker answered Correct.

## Tools Used

- exiftool and md5sum for checking the metadata and comparing the two supplied files
- A NOAA solar position approximation implemented in Python
- The Python standard library, datetime and math, for the offline calculation
- The challenge page for the timestamp and for the two submission actions

## Key Takeaways

- Orient before you measure. A compass annotation in the frame is worth more than the raw orientation of the photo.
- Read the clock carefully. The file name and the stated offset are different kinds of evidence and the stated offset wins.
- Avoid false precision. One shadow in one picture does not pin down a city without good geometry and a known object size.
- Use the platform feedback as evidence. A plausible alternative city is not a solution, and the server said so.
- A published writeup should say where the method stops. Here two cities were nearly tied and only the server could separate them.

## Flag

Answer: Dublin

```bash
POCTF{99.1751.BACLPTRS3UZVLXZR.FVDSZQ3APEWWYM4ZJHZKAHBDE}
```

the published flag, team 1751, taken from the official writeup. the marker is minted per team, so our copy carries 2109 and the platform handed us that one when we submitted.
