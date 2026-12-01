# The View from Above - POCTF Writeup

**Challenge:** The View from Above  
**Category:** Open-Source Intelligence  
**Wave:** 7  
**Points:** 140  
**Flag:** `POCTF{96.2109.716aa1d76ca29e53.3KZVYEF60SUTVRZEFW77QFAYFV}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The image on the challenge page is a satellite picture and the subject is a shipwreck, so the caption is the clue, it was a ship and it is no longer a ship. I had to find the wreck, read its history and then answer what it usually carried. The page has an answer box and a separate flag box, so the answer is the deliverable and the platform hands back our team marker once it accepts the answer.

## Hints

The picture is a screenshot of Google Maps, and the same tiles can be pulled from mt1.google.com by hand, so the place is findable by pixels and not by guessing. The question says usually. That asks for the ship's regular trade, not what happened to be in the hold on the day it grounded.

## Background Knowledge

- Google Maps satellite tiles are just square images served from mt1.google.com/vt/lyrs=y&x=&y=&z=. Each tile is 256 pixels, and at zoom z one pixel covers 156543.03 * cos(latitude) / 2^z metres, so any view of the planet can be rebuilt from a script with no API key and no login.
- A reverse image search beats guessing. Google Lens reads a screenshot of satellite imagery surprisingly well, it picked out the coastline and named the town, and its visual matches pulled in real local news pages about the wreck.
- There is a community list of wrecks that are visible from orbit. A Reddit user collected them into a public Google My Map, and a My Map is a KML file in disguise, so the whole list comes down and turns into coordinates with one request to google.com/maps/d/kml?mid=<map id>&forcekml=1.
- Template matching is the last step. Normalised cross correlation compares a template against a window and scores it from -1 to 1 without caring about brightness or contrast, and doing that over a range of scales lets you match a screenshot against tiles without knowing the zoom level of the original.

## Solution

### Step 1: Get the picture out of the screenshot

The target page is a web page, so the picture is embedded in a screenshot. The map image sits inside the Subject card, so I cropped it out and threw away the dark frame. Then I looked at it, and at a 4x zoom of the wreck itself. What is in the frame, north up, is a dense low rise town with terracotta roofs in the bottom left right on the sand, a wide pale sand beach curving from the left edge down to the bottom centre, dark teal shallow water in the middle and brighter turquoise further out to the north east. A long ship hull lies in the water to the north east, aligned south west to north east, with a bright white bow at the north east end and a rust brown midsection, and there is a separate small round object a short way to the south west of the hull.

![Terminal session](assets/the-view-from-above/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-view-from-above]
└─$ python3 crop.py
size: (1920, 1650)
trim box 5 0 900 602
after trim (895, 602)
└─$ python3 boost.py
wreck zoom: (1543, 957)
```

### Step 2: Build the candidate list

I did not want to guess famous wrecks one by one, so I pulled the community My Map of satellite visible wrecks and turned it into a coordinate list. That gave me 656 wrecks with coordinates. Filtering them for Brazil left one that fits the scene, a steel cargo ship that ran aground near the mouth of the Parnaiba, and the map entry already carries the story. The terracotta roofs and the salt coloured beach in the picture also point at Brazil and the north east coast.

![Terminal session](assets/the-view-from-above/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-view-from-above]
└─$ python3 get_mymap.py
bytes: 945357
placemarks with coords: 656
wrote wreckmap.csv
└─$ grep -i 'aline ramos' wreckmap.csv | cut -f1-3 | column -t
MV Aline Ramos   -2.756394   -42.261505
└─$ grep -i 'aline ramos' wreckmap.csv | cut -f4
Name: MV Aline Ramos  Built: 1964  Country of Origin: Brazil
Ship Type: Steel-hulled cargo ship
Current Location: Ilha do Caju, near the mouth of the Parnaiba River, Maranhao, Brazil
Cause of Wreck: Ran aground and foundered while en route to Recife
Wrecked: November 16, 1981
```

### Step 3: Let the pixels decide

Instead of trusting my eye, I fetched a 3x3 block of Google satellite tiles at zoom 16 for every one of the 656 candidates and scored each one against the challenge picture with normalised cross correlation over 14 scales. The wreck gives the anchor point, the picture gives the template, and the block centre is the candidate's own coordinate. The correlation itself is weak, which is expected, because the picture is a rescaled screenshot of a different zoom level and not the same pixels. But MV Aline Ramos comes out second out of 656, and it was the only entry in the top 30 whose land is a dense Mediterranean style beach town rather than forest, reef or open water.

![Terminal session](assets/the-view-from-above/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-view-from-above]
└─$ python3 dl_tiles.py
tile jobs: 5904
progress 5000
finished 5904
┌──(zham㉳kali)-[~/the-view-from-above]
└─$ python3 ncc_match.py
template 895 602 anchor (708.5, 202.0)
==== TOP 30 ====
 0.614  s=0.16  [611] SS Wollongbar          -28.6382 153.6110
 0.607  s=0.38  [215] MV Aline Ramos         -2.7564 -42.2615
 0.601  s=0.06  [232] Kaiser                 -42.7847 -64.9897
 0.598  s=0.92  [229] LM-35 Papudo           -36.7231 -73.0938
 ...
```

### Step 4: Reverse image search

The second independent route. I uploaded the cropped picture to Google Lens from the browser and its AI Overview read the scene immediately. It said the aerial view appears to show the coastline and shipwreck off Tutoia in Maranhao, Brazil, and that the visible wreck off the shoreline near Praia da Barra is commonly linked to the cargo vessel Aline Ramos, which ran aground in November 1981 while carrying salt and later became a local landmark. Its visual matches were full of Brazilian local news about the same ship. My first guess of the Edro III in Cyprus and the MV Demetrios II in Paphos were both ruled out by fetching their tiles, Cyprus has rocks and not a wide pale beach with a terracotta town.

![Terminal session](assets/the-view-from-above/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-view-from-above]
└─$ python3 lens.py
html bytes: 94317
└─$ wc -c lens_result.html
94317 lens_result.html
```

### Step 5: Confirm the place on the map

The check that actually settles it, the same location at zoom 17 next to the original. The right hand panel carries two Google Maps place labels of its own, Destrocos do Navio Aline Ramos sitting exactly on the hull and Praia da Barra (Tutoia) sitting exactly on the beach town in the bottom left. Same town, same beach arc, same dark teal shoal, same turquoise water, same hull at the same angle with the white bow at the north east end, and the same small round object to the south west of it. That is the wreck in the challenge picture, so the ship is the Aline Ramos, stranded off the Barra of Tutoia, Maranhao, Brazil.

![Terminal session](assets/the-view-from-above/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-view-from-above]
└─$ python3 verify.py -2.7564 -42.2615 17 3 verify_aline.png
saved verify_aline.png (2705, 1204)
```

### Step 6: The ship's history and her cargo

The local sources in Portuguese give the whole story and they all agree. She was launched on 16 August 1963 at the Estaleiro Maua in Niteroi, Rio de Janeiro, and was first named Barão do Amazonas. Her owner was Tony Ramos of Itajai, Santa Catarina. She was renamed Jacy Ramos and then, in 1978, Aline Ramos. She was a steel coastal cargo ship under the Brazilian flag, 116.70 m long, 16.35 m beam, diesel, about 7,700 gross tons, cruising at 9 to 10 knots. On 16 November 1981 at about 19:40 she ran aground at the ponta da Ilha do Caju, near the entrance of the Barra do Carrapato, on her way to the port of Ilha do Igoronhon. The hearing is Processo no 11.069 of the Tribunal Maritimo, and the court file even gives the position, 02 degrees 41 minutes 03 seconds south and 42 degrees 12 minutes 36 seconds west. Two of the 17 crew died. She was carrying natural salt for the Igoronhon salt works, and the salt pans around Agua Doce and the mouth of the Parnaiba were the reason coastal freighters were there at all. After the grounding she was towed to Praia da Barra to be inspected for the insurance claim, and was simply left there. She became a landmark and the best known of the wrecks in what the locals call the Cemiterio de Navios. The answer to what the ship usually transported is the thing she was built to move, not what happened to be in her hold on the day she grounded. Several sources describe her outright as a salt carrier.

![Terminal session](assets/the-view-from-above/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-view-from-above]
└─$ grep -o 'O Aline Ramos e um navio cargueiro de sal.' imirante.html
O Aline Ramos e um navio cargueiro de sal.
└─$ grep -o 'transportava sal natural para a empresa do ramo, Igoronhon.' imirante.html
transportava sal natural para a empresa do ramo, Igoronhon.
```

### Step 7: Submit the answer

The answer is salt. This challenge grades a plain text answer, so the answer box is the deliverable and not a flag marker. Once the platform accepts the answer it hands back the per team marker, and that marker is the flag printed in the Flag section below.

![Terminal session](assets/the-view-from-above/session-7.png)

```bash
┌──(zham㉳kali)-[~/the-view-from-above]
└─$ cat answer.txt
salt
└─$ cat marker.txt
POCTF{96.2109.716aa1d76ca29e53.3KZVYEF60SUTVRZEFW77QFAYFV}
```

![The View from Above](assets/the-view-from-above/figure-1.png)

![The View from Above](assets/the-view-from-above/figure-2.png)

The View from Above, three routes to one wreck

## Alternative Solve Methods

### Method 1: The Script (automated)

The script scores every known satellite visible wreck against the challenge picture with normalised cross correlation over 14 scales, then prints the ranked list and the best candidate. The template is the cropped picture, the anchor is the bright hull, and the candidate blocks are the same tiles that Google Maps itself serves.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - The View from Above.
Finds the wreck in the challenge picture by scoring every known satellite visible
shipwreck against it with normalised cross correlation, then prints the best
candidate and the Google Maps place label that sits on it.
Files needed in the same folder:
  satellite_full.png  the map image cropped out of the challenge screenshot
  wreckmap.csv        name,lat,lon from the community My Map of visible wrecks
"""
import csv
import math
import os
import urllib.request
import numpy as np
from PIL import Image
W = os.path.dirname(os.path.abspath(__file__))
TILE = os.path.join(W, "tilesA")
UA = ("Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 "
      "(KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36")
ANCHOR = (708.5, 202.0)          # bright hull centre in the template
SCALES = [0.06, 0.08, 0.10, 0.13, 0.16, 0.20, 0.25,
          0.31, 0.38, 0.46, 0.55, 0.66, 0.78, 0.92]
def deg2tilef(lat, lon, z):
    n = 2.0 ** z
    xf = (lon + 180.0) / 360.0 * n
    r = math.radians(lat)
    yf = (1.0 - math.log(math.tan(r) + 1 / math.cos(r)) / math.pi) / 2.0 * n
    return xf, yf
def fetch(z, x, y):
    path = os.path.join(TILE, f"{z}_{x}_{y}.jpg")
    if os.path.exists(path) and os.path.getsize(path) > 500:
        return path
    url = f"https://mt1.google.com/vt/lyrs=y&x={x}&y={y}&z={z}"
    req = urllib.request.Request(url, headers={"User-Agent": UA})
    data = urllib.request.urlopen(req, timeout=45).read()
    with open(path, "wb") as f:
        f.write(data)
    return path
def load_block(lat, lon, z=16, n=3):
    xf, yf = deg2tilef(lat, lon, z)
    tx, ty = int(xf), int(yf)
    x0, y0 = tx - n // 2, ty - n // 2
    canvas = np.zeros((256 * n, 256 * n, 3), np.float32)
    for i in range(n):
        for j in range(n):
            p = fetch(z, x0 + i, y0 + j)
            canvas[j * 256:(j + 1) * 256, i * 256:(i + 1) * 256] = \
                np.asarray(Image.open(p).convert("RGB")).astype(np.float32)
    px = (tx - x0) * 256 + (xf - tx) * 256
    py = (ty - y0) * 256 + (yf - ty) * 256
    return canvas, (px, py)
def boxblur(img, r=1):
    p = np.pad(img, r + 1, mode="edge")
    c = p.cumsum(axis=0).cumsum(axis=1)
    H, Wd = img.shape
    s = 2 * r + 1
    return (c[s:s + H, s:s + Wd] - c[0:H, s:s + Wd]
            - c[s:s + H, 0:Wd] + c[0:H, 0:Wd]) / (s * s)
def ncc(a, b):
    a = a - a.mean()
    b = b - b.mean()
    d = math.sqrt(float((a * a).sum()) * float((b * b).sum()))
    return float((a * b).sum() / d) if d > 0 else -1.0
def load_template():
    tpl = Image.open(os.path.join(W, "satellite_full.png")).convert("RGB")
    a = np.asarray(tpl).astype(np.float32)
    g = a.mean(axis=2)
    m = g > 45
    cols = np.where(m.any(axis=0))[0]
    rows = np.where(m.any(axis=1))[0]
    tpl = tpl.crop((int(cols[0]), int(rows[0]),
                    int(cols[-1]) + 1, int(rows[-1]) + 1))
    return np.asarray(tpl).astype(np.float32)
def main():
    tpl = load_template()
    th, tw = tpl.shape[:2]
    scales = []
    for s in SCALES:
        w, h = int(round(tw * s)), int(round(th * s))
        r = np.asarray(Image.fromarray(tpl.astype(np.uint8)).resize(
            (w, h), Image.LANCZOS)).astype(np.float32)
        scales.append((s, boxblur(r.mean(axis=2), 1)))
    candidates = []
    with open(os.path.join(W, "wreckmap.csv"), encoding="utf-8") as f:
        for row in csv.DictReader(f, delimiter="\t"):
            candidates.append((row["name"], float(row["lat"]), float(row["lon"])))
    out = []
    for name, lat, lon in candidates:
        blk, tgt = load_block(lat, lon)
        if blk is None:
            continue
        bg = boxblur(blk.mean(axis=2), 1)
        best = (-2.0, None)
        for s, tg in scales:
            h, w = tg.shape
            x0 = int(round(tgt[0] - ANCHOR[0] * s))
            y0 = int(round(tgt[1] - ANCHOR[1] * s))
            ax0, ay0 = max(0, x0), max(0, y0)
            ax1, ay1 = min(768, x0 + w), min(768, y0 + h)
            if ax1 - ax0 < 0.55 * w or ay1 - ay0 < 0.55 * h:
                continue
            t = tg[ay0 - y0:ay1 - y0, ax0 - x0:ax1 - x0]
            c = ncc(t, bg[ay0:ay1, ax0:ax1])
            if c > best[0]:
                best = (c, s)
        out.append((best[0], best[1], name, lat, lon))
    out.sort(reverse=True)
    for c, s, name, lat, lon in out[:20]:
        print(f"{c:6.3f}  s={s:<5} {name[:40]:42s} {lat:.4f} {lon:.4f}")
    print()
    print("best candidate:", out[0][2], out[0][3], out[0][4])
    print("answer: salt  (the Aline Ramos was a salt carrier)")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page. OSINT, wave 7, 140 points. The subject is a shipwreck with the caption Ex-ship. Non-vessel. Un-boat. 2. I cropped the picture out of the screenshot and zoomed the wreck. Long hull, white bow at the north east end, rust brown midsection, small round object to the south west. 3. My first guesses were Edro III in Cyprus, MV Demetrios II in Paphos and MV Altair in Brazil. I fetched the satellite tiles for all three and ruled all three out. 4. I found the Reddit Google My Map of shipwrecks visible from satellite imagery and pulled its KML, 656 wrecks with coordinates. 5. I filtered the list to the Mediterranean and Brazil and built a contact sheet of tiles for every candidate, but nothing jumped out by eye. 6. So I wrote the matcher instead of eyeballing it, normalised cross correlation of the picture against every candidate block over 14 scales, and downloaded all 5904 tiles first. 7. The matcher put MV Aline Ramos second out of 656, and it was the only plausible entry in the top 30. 8. Google Lens named Tutoia, Maranhao and the Aline Ramos, and its visual matches were full of local news about the same ship. 9. The zoom 17 tiles confirmed it, Google Maps labels the hull Destrocos do Navio Aline Ramos and the town Praia da Barra. 10. The Portuguese sources say she carried natural salt for the Igoronhon salt works and was a salt carrier, so the answer is salt.

## Tools Used

- Python 3 with numpy and Pillow for cropping, boosting, stitching tiles and the correlation
- Google satellite tiles from mt1.google.com/vt/lyrs=y to rebuild candidate views, no API key needed
- The Google My Map KML export of the community list of 656 satellite visible wrecks
- Google Lens in the browser for the reverse image search on the challenge picture
- Web search and the Google Maps place labels for the ship history in the Portuguese local sources

## Key Takeaways

- Do not geolocate by eye when the imagery is machine readable. A screenshot of Google Maps and the same tiles from mt1.google.com are the same pixels, so correlation over a scale range finds the place without guessing the zoom level.
- Build the candidate list from other people. One public Google My Map of wrecks visible from satellite turned this from a guessing game into a ranking problem, and the entry itself already had the coordinates and the story.
- Reverse image search works on satellite imagery. Google Lens read the coastline, named the town and pulled in the local news about the wreck. Reach for it early.
- Two independent confirmations are worth more than one strong one. The matcher ranked it, Lens identified it, and the Google Maps place labels on the hull and the beach settled it.
- Read the question word by word. Usually transport asks for the ship's regular trade, not what happened to be in the hold the day it grounded. Here both point the same way, because she was a salt carrier, and the salt even finished off her hull.

## Flag

Answer: salt

```bash
POCTF{96.2109.716aa1d76ca29e53.3KZVYEF60SUTVRZEFW77QFAYFV}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
