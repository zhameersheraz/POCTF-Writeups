# Leap of Faith - POCTF Writeup

**Challenge:** Leap of Faith  
**Category:** Game Hacking  
**Wave:** 2  
**Points:** 87  
**Flag:** `POCTF{47.2109.5effaf934aeb425bbe7c3c662082563c.MWYE3DEKTROIDA27JCXFVS3N2H}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

This is a Godot platformer where the jump height is not quite enough to reach the last platform. The win check lives in the client. A goal area watches for the player, fires a signal, and only then does the game ask the server for the flag. The server never checks that the player actually got there, and the whole protocol is sitting in the compiled scripts inside the executable, so the game does not have to be played.

## Hints

The game binary is a Godot export, so the compiled scripts and the scenes are inside the executable. Compiled GDScript keeps its string and number constants in the clear. The endpoint, the headers and the challenge id are all in there.

## Background Knowledge

- A Godot 4 export for Windows is an exe with the game data appended to it. That data is a PCK pack and the engine finds it by its magic bytes.
- The PCK header of format 4 is 112 bytes: the GDPC magic, the pack format, the engine version, the flags, the file base and the offset of the file index.
- The file index sits at the end of the pack, not at the front. Every entry has the path, the offset, the size, the MD5 of the file and the flags, so an extraction can be checked instead of trusted.
- A .gdc file is GDSC, a bytecode version, the uncompressed size and a zstd stream. After decompression the tokenizer tables and the literal constants are readable.

## Solution

### Step 1: Get the files and check the hash

The page gives the binary and a small credentials bundle. The sha256 of the binary matched the one printed on the page, so I knew I had the right file before I opened it. The page also warns that the wrong game version was uploaded and that the shipped test binary trivialises the challenge. The bundle holds two text files, the game token and the team key. The token already tells me the challenge id is 47, and the team key confirms team 2109.

![Terminal session](assets/leap-of-faith/session-1.png)

```bash
┌──(zham㉳kali)-[~/leap-of-faith]
└─$ sha256sum POCTF2026-GH001.exe
857837acddceb924c654bb8fc535a69417a955cf1b3b43a2d79230d6416bc269  POCTF2026-GH001.exe
└─$ cat creds/game.token; echo; cat creds/team.key
POCTF-GAME-1-47-5642e956e5d722c6169c93
TEAMKEY47-2109-7F8291D607F4
```

### Step 2: Find the pack inside the executable

A Godot export is an exe with a pack glued to the end, and the engine locates that pack by its magic bytes. I searched the file for GDPC and it hit at 109228032. The header says pack format 4, engine 4.7.1, flags 2, file base 112, and the file index offset 0xb0c6f0 relative to the pack start.

![Terminal session](assets/leap-of-faith/session-2.png)

```bash
┌──(zham㉳kali)-[~/leap-of-faith]
└─$ python3 pck2.py
=== pack header @ 109228032 (128 bytes)
   109228032  47 44 50 43 04 00 00 00 04 00 00 00 07 00 00 00  GDPC............
   109228048  01 00 00 00 02 00 00 00 70 00 00 00 00 00 00 00  ........p.......
   109228064  f0 c6 b0 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
```

### Step 3: Extract the pack and verify every file

Pack format 4 keeps the file index at the end of the pack, so the old layout where the index comes first will not parse this one. The index is a u32 count followed by that many entries. My parser read 79 entries and every one of the 79 MD5 hashes matched, so the extraction is exact and not a guess. The interesting files are the compiled scripts and the scenes.

![Terminal session](assets/leap-of-faith/session-3.png)

```bash
┌──(zham㉳kali)-[~/leap-of-faith]
└─$ python3 extract2.py
file_count: 79  index at 120813296
parsed 79 entries, index ends at 120819592 (footer at 120819604 )
md5 ok: 79 / 79
└─$ ls pck/*.gdc
AudioManager.gdc    FlagToken.gdc   GameController.gdc   SceneManager.gdc
SessionStore.gdc    Ticker.gdc      auth_check.gdc      end_screen.gdc
goal.gdc            platform.gdc    player.gdc          reset_zone.gdc
splash.gdc          scenes/help_overlay.gdc
```

### Step 4: Read the protocol out of the bytecode

The scripts are zstd compressed, so I inflated them and dumped the printable strings. Then I wrote a constant table scanner to pull the literal values in order. You do not need a decompiler to read the protocol out of a game, you only need the literal constants. The int right before the base URL is the challenge id, 47, and the other two scripts give the rest of the protocol.

![Terminal session](assets/leap-of-faith/session-4.png)

```bash
┌──(zham㉳kali)-[~/leap-of-faith]
└─$ python3 gdcload.py auth_check.gdc 0 32
auth_check.gdc ver=101 len=16176
       0  73 00 00 00 3a 00 00 00 92 00 00 00 c4 03 00 00  s...:...........
      16  07 00 00 00 f5 b6 b6 b6 d9 b6 b6 b6 d8 b6 b6 b6  ................
└─$ python3 consts.py pck/auth_check.gdc
   @4824 int 47
   @4832 'https://pointeroverflowctf.com'
   @4872 '/api/challenges/%d/instance'
   @4988 'game.token'
   @5008 'team.key'
   @5140 'X-POCTF-GAME-TOKEN: '
   @5168 'X-POCTF-TEAM-KEY: '
   @5668 'nonce'
   @5740 'Access granted.\nGood luck.'
```

### Step 5: Find the win check

goal.gdc is the goal area, it watches for the player entering and then emits goal_reached. GameController.gdc connects that signal and switches to the end screen. end_screen.gdc calls the flag service, which is FlagToken.gdc, the autoload that does the POST to the complete endpoint. The heartbeat script Ticker.gdc adds the third route, a tick, and it signs its payload with a hmac. So the game speaks three endpoints on the platform, all under challenge 47, and the flag comes back in the JSON field called marker. That whole chain is in the client. The server has no idea whether the player ever touched the hoop, it only sees a POST to the complete endpoint.

![Terminal session](assets/leap-of-faith/session-5.png)

```bash
┌──(zham㉳kali)-[~/leap-of-faith]
└─$ python3 consts.py pck/Ticker.gdc pck/FlagToken.gdc
########## Ticker.gdc
   @3120 int 47
   @3128 'https://pointeroverflowctf.com'
   @3168 '/api/challenges/%d/tick'
   @3340 'tick:%d:%s:%d'
   @3364 'seq'
   @3376 'hmac'
   @3428 'X-POCTF-GAME-TOKEN: '
   @3456 'X-POCTF-TEAM-KEY: '
   @3484 'X-POCTF-CHALLENGE-NONCE: '
########## FlagToken.gdc
   @2560 int 47
   @2568 'https://pointeroverflowctf.com'
   @2608 '/api/challenges/%d/complete'
   @2752 'X-POCTF-GAME-TOKEN: '
   @2780 'X-POCTF-TEAM-KEY: '
   @2808 'X-POCTF-CHALLENGE-NONCE: '
   @2844 'Content-Type: application/json'
   @3160 'marker'
   @3176 '{}'
└─$ python3 consts.py pck/goal.gdc pck/GameController.gdc
########## goal.gdc
   @948   'GOAL body_entered by:'
   @948+  'goal_reached'
########## GameController.gdc
   'GameController: connected goal_reached OK'
   'GOAL: reached, stopping BGM + win SFX, then end screen'
```

### Step 6: Replay the API

The platform has CSRF protection on POST, so the login call is easier over GET, which is exempt. My script grabs a session and a CSRF token from the site, asks for the instance to get the nonce, then posts an empty JSON object to the complete endpoint. No jump, no hoop, no goal area. Three HTTP requests and the flag is handed over. I ran the whole thing a second time and got the same nonce and the same flag.

![Terminal session](assets/leap-of-faith/session-6.png)

```bash
┌──(zham㉳kali)-[~/leap-of-faith]
└─$ python3 mint.py
GET /instance -> 200 {"challenge_id":47,"download_count":0,"nonce":"5effaf934aeb425bbe7c3c662082563c","ok":true,"team_id":2109}
nonce: 5effaf934aeb425bbe7c3c662082563c
POST /complete [{}] -> 200
   {"challenge_id":47,"marker":"POCTF{47.2109.5effaf934aeb425bbe7c3c662082563c.MWYE3DEKTROIDA27JCXFVS3N2H}","team_id":2109}
```

![Leap of Faith](assets/leap-of-faith/figure-1.png)

![Leap of Faith](assets/leap-of-faith/figure-2.png)

Leap of Faith, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

This is the script that minted the flag. It grabs a session and a CSRF token from the site, asks for the instance to get the nonce, then posts to the complete endpoint and prints the marker.

```bash
"""POCTF Leap of Faith (cid 47): get nonce + CSRF, then mint the flag."""
import json, ssl, urllib.request, urllib.error, http.cookiejar, re, base64
BASE = "https://pointeroverflowctf.com"
CID = 47
W = r"C:\Users\ASUS\.minimax\sessions\mvs_b4ef95fd2f244fd7b6a272e84160b84d\workspace\poctf\leap\creds"
TOKEN = open(W + r"\game.token").read().strip()
TEAMKEY = open(W + r"\team.key").read().strip()
ctx = ssl.create_default_context()
UA = "Godot Engine (https://godotengine.org)"
jar = http.cookiejar.CookieJar()
op = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(jar),
                                 urllib.request.HTTPSHandler(context=ctx))
def req(url, headers, data=None, method="POST"):
    r = urllib.request.Request(url, data=data.encode() if isinstance(data, str) else data, method=method)
    for k, v in headers.items(): r.add_header(k, v)
    try:
        with op.open(r, timeout=30) as resp:
            return resp.status, resp.read().decode("utf-8", "replace")
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode("utf-8", "replace")
    except Exception as e:
        return -1, repr(e)
# 1. session + csrf token from the site
st, html = req(BASE + "/", {"User-Agent": UA}, None, "GET")
m = re.search(r'name="csrf-token" content="([^"]+)"', html)
csrf = m.group(1) if m else None
sess = next((c.value for c in jar if c.name == "session"), None)
print("GET / ->", st, "csrf:", csrf, "session:", (sess or "")[:40])
GH = {"X-POCTF-GAME-TOKEN": TOKEN, "X-POCTF-TEAM-KEY": TEAMKEY,
      "Content-Type": "application/json", "User-Agent": UA}
if csrf: GH["X-CSRFToken"] = csrf
# 2. nonce
st, body = req(f"{BASE}/api/challenges/{CID}/instance", GH, "{}")
print("\nPOST /instance ->", st, body[:400])
nonce = None
try: nonce = json.loads(body).get("nonce")
except Exception: pass
if not nonce:
    st, body = req(f"{BASE}/api/challenges/{CID}/instance", GH, None, "GET")
    print("GET /instance ->", st, body[:400])
    try: nonce = json.loads(body).get("nonce")
    except Exception: pass
print("nonce:", nonce)
if not nonce:
    raise SystemExit("no nonce")
CH = dict(GH); CH["X-POCTF-CHALLENGE-NONCE"] = nonce
# 3. complete: try a few body shapes
bodies = [
    ("{}", "{}"),
    ("marker empty", '{"marker": ""}'),
    ("marker nonce", json.dumps({"marker": nonce})),
    ("marker team", json.dumps({"marker": TEAMKEY})),
    ("marker token", json.dumps({"marker": TOKEN})),
]
for label, b in bodies:
    st, body = req(f"{BASE}/api/challenges/{CID}/complete", CH, b)
    print(f"\nPOST /complete [{label}] -> {st}\n   {body[:600]}")
    if "POCTF{" in body:
        print("\n*** FLAG FOUND ***")
        break
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page. Game Hacking, wave 2, 87 points. The note about the wrong binary being uploaded means the binary on the page is the trivialising one. 2. I checked the hashes. The binary in Downloads matched the page exactly, and the credentials bundle had the right contents even though its own hash did not match the page. 3. I read game.token and team.key. The token says POCTF-GAME-1-47, so the challenge id is 47, and the team key confirms team 2109. 4. I searched the executable for GDPC and found the pack header at 109228032, Godot 4.7.1, pack format 4. 5. I worked out the index layout, the file count 79, the index sitting at the end of the pack, and the entries with path, offset, size and MD5. 6. I extracted all 79 files and every MD5 matched. The scripts came out as .gdc files. 7. I decompressed the .gdc files with zstd and dumped the printable strings. The three API paths, the header names and the field names nonce and marker were all in there. 8. I wrote a constant table scanner to pull the literal values in order, which gave the challenge id 47 and the empty {} body. 9. I read the goal and the controller scripts and confirmed the win check is entirely client side. 10. I called the API. The POST to the instance endpoint was blocked by the platform CSRF middleware, so I used GET for the nonce and POST for the complete call. I got the flag, then ran the whole thing a second time and got the same nonce and the same flag.

## Tools Used

- python3 for the pack parser, the extractor, the constant scanner and the API replay
- zstandard to inflate the compiled GDScript bytecode
- numpy and PIL for the image work on the screenshots
- the browser for the challenge page, the description and the download hashes

## Key Takeaways

- The win check was in the client, so I did not have to beat the game. The server mints the flag for anyone who knows the endpoint and the headers, and the whole protocol was sitting in the executable in plain sight.
- You do not need a decompiler for a Godot game. Unpack the PCK, inflate the .gdc, and the string and integer constants give you the endpoint, the headers and the challenge id. That was the whole protocol.
- Pack format 4 puts the file index at the end of the pack, not at the front, and the header holds the index offset as a u64. The old layout will not parse this one.
- Every PCK entry carries an MD5, so you can prove your extraction is right. All 79 files matched, which meant I could trust the strings that came out.
- A CSRF guard on POST is not a wall when GET is exempt. The same route that hands out the nonce still works, and the mint call itself is not guarded.
- Read the token. POCTF-GAME-1-47 handed over the challenge id before a single byte of bytecode was read.
- When a challenge says a number is not quite big enough, check whether you have to use that number at all.

## Flag

```bash
POCTF{47.2109.5effaf934aeb425bbe7c3c662082563c.MWYE3DEKTROIDA27JCXFVS3N2H}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
