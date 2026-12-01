# The Preserved Moment - POCTF Writeup

**Challenge:** The Preserved Moment  
**Category:** Open-Source Intelligence  
**Wave:** 5  
**Points:** 100  
**Flag:** `POCTF{94.2109.8785747fd1e46b2.EGWSOVE6LLLQCKQTD7A64PGTOV}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The subject is a small town grocery chain that started out employee owned. When a larger distributor tried to buy the chain out, every store had to decide for itself, so some stores sold and some did not. That gives one brand with many stores under many different owners, and therefore several web domains over the years. The question asks for the third item on offer on Sunday, March 30th 2008 at the Sturgeon Bay store, so the answer can only be in an old snapshot of an old site. This challenge has an answer box and a separate flag box, so the answer is the deliverable and the platform hands back our team marker once it accepts the answer.

## Hints

The word that matters is years. The live website of the chain will not carry a 2008 deli list, so the Wayback Machine is the only place to look. A chain site and a store site are different things. The banner website only exists to link you out to the independently owned stores, and the store website is where the archive actually has 2008.

## Background Knowledge

- The Wayback Machine CDX API at web.archive.org/cdx/search/cdx returns every capture of a URL as JSON, so you can ask a page what dates it exists on.
- A banner or franchise group runs one website for all of its stores, and that website links out to the independently owned stores, each of which runs its own site. That is why one brand ends up on several domains.
- A deli specials page is not a price list, it is a hot case menu. It lists what is available each day of the week with one heading per day, and it is rewritten every week, so the capture date decides which week you are looking at.
- The CDX API takes a prefix wildcard and a from and to range, so one call can give you every capture of one page inside one year instead of a list of links to click.

## Solution

### Step 1: Identify the subject and the store

The target page calls the subject Econo Foods. The real chain is Econofoods, the grocery banner run by the Nash Finch Company and later Tadych's Econofoods, doing business as T&C Markets. The store the question is about is in Sturgeon Bay, Wisconsin, at 1250 North 14th Avenue. That address is the anchor for everything that follows, because the store is the one that runs its own website.

![Terminal session](assets/the-preserved-moment/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-preserved-moment]
└─$ python3 - <<'PY'
import re, html
raw = open('pages/econofoods_yourstore_20080315.html','rb').read().decode('latin1')
txt = html.unescape(re.sub(r'<[^>]+>', ' ', raw))
print([l.strip() for l in txt.split('\n') if 'Sturgeon' in l])
PY
['WI, Sturgeon Bay: 1250 North 14th Avenue']
```

### Step 2: Follow the domain hop

The chain site is econofoods.com and it is the Nash Finch site. It carries the copyright Nash Finch Company and the line Our Family, Quality Since 1904. Its page ef_TNC.htm is titled Independently Owned/Operated Econofoods Stores in Michigan and Wisconsin, and the Sturgeon Bay entry on that page is a link out. That link is the domain hop the challenge is about. The store was independently owned, so its specials live on econotnc.com and not on econofoods.com, and that second domain is the only one the archive has 2008 in.

![Terminal session](assets/the-preserved-moment/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-preserved-moment]
└─$ grep -o '<a href="http://www.econotnc.com/sturgeonbay.php">[^<]*</a>' pages/econofoods_TNC.html
<a href="http://www.econotnc.com/sturgeonbay.php">Econofoods 1250 North 14th Avenue Sturgeon Bay, WI</a>
└─$ grep -o 'Copyright Nash Finch Company' pages/econofoods_home_20080309.html | head -1
Copyright Nash Finch Company
```

### Step 3: Find the specials page and confirm the week

The store page econotnc.com/sturgeonbay.php has a Check Out Your Deli Specials block, and it points at deli-sturgeonbay.shtml. It also shows the weekly ad range for that week, 3/30/2008 to 4/5/2008, so Sunday 30 March 2008 sits inside that ad week and I know which week I am looking for. The ad PDFs themselves are listed as Print_Ads pages, but none of them are archived for that week. So the answer cannot be the grocery ad, it has to be the deli specials, because those are dated per day of the week.

![Terminal session](assets/the-preserved-moment/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-preserved-moment]
└─$ grep -o '3/30/2008 - 4/5/2008' pages/econotnc_sturgeonbay_20080324.html
3/30/2008 - 4/5/2008
└─$ grep -o 'Print_Ads/[A-Za-z0-9_.-]*\.pdf' pages/econotnc_sturgeonbay_20080324.html | head -3
Print_Ads/1_3-31SB.pdf
Print_Ads/2_3-31SB.pdf
Print_Ads/3_3-31SB.pdf
└─$ python3 cdx.py
=== econotnc.com/Print_Ads/*3-24*
   ERR/empty
=== econotnc.com/Print_Ads/*3-3*
   (no rows)
```

### Step 4: Find the capture that carries the Sunday

The deli specials page was captured on 27 March 2008, three days before the target date, and that capture carries the whole week including the Sunday. The solver asks the CDX API for every capture of the page, walks the 2008 ones, and looks for the heading Sunday, March 30, 2008. The earlier capture from January does not have it, so the capture date really does decide the content.

![Terminal session](assets/the-preserved-moment/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-preserved-moment]
└─$ python3 solve_osint6.py
== 1. find the archived captures of the Sturgeon Bay deli page
== 2. look for the daily list that covers Sunday, March 30, 2008
   20080125174804: no 'Sunday, March 30, 2008' section
   FOUND in capture 20080327220217
      1. HOT HAM
      2. STUFFING
      3. SWEDISH MEATBALLS
      4. BAKED BEANS
      5. CHEEZY POTATOES
      6. RICE PUDDING
      7. CHICKEN BREAST SANDWICH
      8. FRENCH FRIES
      9. TURKEY&GRAVY
== 3. the third item on offer
   ANSWER: SWEDISH MEATBALLS
```

### Step 5: Read the raw list so there is no misread

The list is nine items and the third one is SWEDISH MEATBALLS. Here is the raw HTML of that capture, so there is no room for a misread. The evidence URL is the archived page itself, capture 20080327220217 of econotnc.com/deli-sturgeonbay.shtml.

![Terminal session](assets/the-preserved-moment/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-preserved-moment]
└─$ curl -s 'http://web.archive.org/web/20080327220217id_/http://www.econotnc.com:80/deli-sturgeonbay.shtml' \
    | sed -n '/Sunday, March 30, 2008/,/<\/font>/p'
<b>Sunday, March 30, 2008</b></font><br>
<b>CHOOSE FROM THE FOLLOWING CHOICES</b></font><br>
<font face="Arial" style="font-size: 9pt">
HOT HAM<br>STUFFING<br>SWEDISH MEATBALLS<br>BAKED BEANS<br>CHEEZY POTATOES<br>
RICE PUDDING<br>CHICKEN BREAST SANDWICH<br>FRENCH FRIES<br>TURKEY&amp;GRAVY</font>
```

### Step 6: Submit the answer

The third item on offer is SWEDISH MEATBALLS. This challenge grades a plain text answer, so the answer box is the deliverable and not a flag marker. Once the platform accepts the answer it hands back the per team marker, and that marker is the flag printed in the Flag section below.

![Terminal session](assets/the-preserved-moment/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-preserved-moment]
└─$ cat answer.txt
SWEDISH MEATBALLS
└─$ cat marker.txt
POCTF{94.2109.8785747fd1e46b2.EGWSOVE6LLLQCKQTD7A64PGTOV}
```

![The Preserved Moment](assets/the-preserved-moment/figure-1.png)

![The Preserved Moment](assets/the-preserved-moment/figure-2.png)

The Preserved Moment, from the banner site to the 2008 deli list

## Alternative Solve Methods

### Method 1: The Script (automated)

The script asks the Wayback CDX API for every capture of the Sturgeon Bay deli page, walks the 2008 captures, pulls out the block that follows the Sunday, March 30, 2008 heading and prints the third item. It also cross checks the store page for the weekly ad range and confirms that the ad PDFs for that week are not archived.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - The Preserved Moment (OSINT, osint6).
The subject is Econo Foods (Nash Finch's "Econofoods" banner, later T&C Markets).
The Sturgeon Bay, WI store was independently owned, so the chain site
(econofoods.com) just links out to the store's own site (econotnc.com).
That site has the store's DAILY DELI SPECIALS, with one heading per day of the
week.  The Wayback capture of 2008-03-27 carries the "Sunday, March 30, 2008"
list.  The third item on that list is the answer.
usage: python3 solve_osint6.py
"""
import json, re, html, urllib.request, time, sys
SB_DELI = "econotnc.com/deli-sturgeonbay.shtml"
CHAIN_PAGE = "econotnc.com/sturgeonbay.php"
TARGET_DATE = "Sunday, March 30, 2008"
def cdx(url, extra=""):
    q = f"http://web.archive.org/cdx/search/cdx?url={url}&output=json&limit=3000{extra}"
    for _ in range(3):
        try:
            with urllib.request.urlopen(q, timeout=120) as r:
                return json.loads(r.read().decode())
        except Exception as e:
            err = e
            time.sleep(2)
    return [["ERR", str(err)]]
def fetch(url, tries=4):
    last = None
    for i in range(tries):
        try:
            req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
            with urllib.request.urlopen(req, timeout=120) as r:
                data = r.read().decode("latin1")
            if len(data) > 5000:
                return data
            last = f"short page {len(data)}"
        except Exception as e:
            last = e
        time.sleep(2 + 3 * i)
    raise RuntimeError(f"fetch failed: {last}")
def section_for_date(html_text, date_label):
    """Pull the item list that follows a given day heading."""
    m = re.search(re.escape(date_label), html_text, re.I)
    if not m:
        return None
    blk = html_text[m.end(): m.end() + 1500]
    blk = blk.split("</tr>")[0]
    blk = re.sub(r"(?i)<br\s*/?>", "\n", blk)
    blk = re.sub(r"<[^>]+>", " ", blk)
    blk = html.unescape(blk)
    out = []
    for line in blk.split("\n"):
        line = line.strip()
        if not line:
            continue
        if line.isupper() and len(line) > 1:
            if "CHOOSE FROM" in line:      # page heading, not an item
                continue
            out.append(line)
    return out
print("== 1. find the archived captures of the Sturgeon Bay deli page")
rows = cdx(SB_DELI, "&filter=statuscode:200")
caps = [(r[1], r[2]) for r in rows[1:]] if rows and rows[0][0] != "ERR" else []
caps.sort()
for ts, u in caps:
    print(f"   {ts}  {u}")
print("\n== 2. look for the daily list that covers Sunday, March 30, 2008")
answer = None
for ts, u in caps:
    if ts[:4] != "2008":
        continue
    try:
        page = fetch(f"http://web.archive.org/web/{ts}id_/{u}")
    except Exception as e:
        print(f"   {ts}: fetch failed {e}")
        continue
    items = section_for_date(page, TARGET_DATE)
    if items:
        print(f"   FOUND in capture {ts}")
        for i, it in enumerate(items, 1):
            print(f"      {i}. {it}")
        answer = items[2] if len(items) >= 3 else None
        break
    print(f"   {ts}: no {TARGET_DATE!r} section")
    time.sleep(1)
print("\n== 3. the third item on offer")
print("   ANSWER:", answer)
print("\n== 4. cross check: the store page's weekly ad range for that week")
try:
    srows = cdx(CHAIN_PAGE, "&filter=statuscode:200&from=2008&to=2008")
    for r in srows[1:]:
        ts, u = r[1], r[2]
        page = fetch(f"http://web.archive.org/web/{ts}id_/{u}")
        m = re.search(r"(\d+/\d+/\d{4}\s*-\s*\d+/\d+/\d{4})", page)
        if m and "3/30/2008" in m.group(1):
            print(f"   store page {ts}: ad range {m.group(1)}")
            for ad in sorted(set(re.findall(r"Print_Ads/[\w\-.]+\.pdf", page))):
                print("      ad:", ad)
            break
except Exception as e:
    print("   ", e)
print("\n== 5. is the weekly ad PDF for that week archived?")
rows = cdx("econotnc.com/Print_Ads/*3-3*")
print("   ad PDFs matching 3-3:", 0 if (rows and rows[0][0] == "ERR") else max(0, len(rows) - 1))
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page. The subject is Econo Foods and the question is about the Sturgeon Bay store on Sunday, March 30th 2008. 2. I confirmed that the chain is Econofoods, the Nash Finch banner, later Tadych's Econofoods and T&C Markets, and that the store is at 1250 North 14th Avenue. 3. I pulled the Wayback CDX index for econofoods.com and econotnc.com and found ef_TNC.htm, the page of independently owned stores. 4. That page links the Sturgeon Bay store to econotnc.com/sturgeonbay.php, which is the domain hop the challenge is about. 5. The store page pointed at the deli specials and showed the ad range 3/30/2008 to 4/5/2008, so I knew which week the target date fell into. 6. I checked the weekly ad PDFs and none of them were archived for that week, so the deli specials page had to be the source. 7. The capture of 27 March 2008 carries the heading Sunday, March 30, 2008, and the list under it starts HOT HAM, STUFFING, SWEDISH MEATBALLS. 8. I wrote the solver, it reproduced the list and the third item from the archive on its own, and SWEDISH MEATBALLS went into the answer box.

## Tools Used

- Python 3 with urllib for the CDX queries, fetching the captures and parsing the dated list
- The Wayback Machine CDX API and the raw captures on web.archive.org
- grep and sed for pulling the store link and the dated block out of the saved pages
- A browser for the challenge page and the target page, and web search for identifying the chain and the store address

## Key Takeaways

- Read the store's own site, not the banner site. The chain website only exists to point you at the store websites, and the store website is where the archive actually has 2008.
- Emphasis on the years means the capture date decides the content. A specials page is rewritten every week, so only the 27 March 2008 capture shows the week that ends on Sunday 30 March.
- Check whether the obvious candidate is even archived. The weekly ad PDF for that week is not, and that is a strong hint that the answer is somewhere else on the same site.
- Count the heading as a heading. CHOOSE FROM THE FOLLOWING CHOICES is where the list starts, it is not item one of the list.
- The CDX API beats clicking through the archive. Asking for one URL with a from and to range gave me the handful of captures to choose from in a single call.

## Flag

Answer: SWEDISH MEATBALLS

```bash
POCTF{94.2109.8785747fd1e46b2.EGWSOVE6LLLQCKQTD7A64PGTOV}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
