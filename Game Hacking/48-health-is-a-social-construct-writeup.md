# Health Is a Social Construct - POCTF Writeup

**Challenge:** Health Is a Social Construct  
**Category:** Game Hacking  
**Wave:** 4  
**Points:** 138  
**Flag:** `POCTF{48.2109.6d3ba4c6573a401ba2ffd0b0c68db482.B5PAR2MOFWGCY3MBG2NRZRWNNQ}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

This is a 2D top-down shooter with three rooms, and the final room has a boss that you cannot chew through and cannot survive. The challenge says to change the math. The math is a client side number, the win check is a client side signal, and the request that mints the flag carries an empty body, so the server never sees your score, your health or your three rooms. Read the protocol out of the compiled scripts and call the server yourself.

## Hints

The binary is a Godot export, so the compiled scripts are inside the executable and the client to server conversation is written in plain constants. Look at the body of the request that asks for the flag. If it is empty, the server has nothing to check.

## Background Knowledge

- A Godot 4 export is an exe with a PCK pack appended. The pack header names the engine version and where the file index lives, and every entry in the index carries the MD5 of its file.
- A .gdc file is GDSC, a version, the uncompressed size and a zstd stream. Inflate it and the string and integer constants are in the clear.
- These game challenges share one API. The client asks for an instance, gets a nonce, keeps a heartbeat ticking, and when it thinks it has won it asks for the flag, which comes back in a JSON field called marker.
- The body of the win request is the empty JSON object {}. There is no score in it, no room number and no proof of anything, so the server has to trust the client.

## Solution

### Step 1: Check the files

The sha256 of the binary matched the one printed on the challenge page, so I had the right file. The credentials bundle holds the game token and the team key. The token format is POCTF-GAME, then the game id, then the challenge id, then a random tail, so it told me the challenge id was 48 and the team key confirmed team 2109.

![Terminal session](assets/health-is-a-social-construct/session-1.png)

```bash
┌──(zham㉳kali)-[~/health-is-a-social-construct]
└─$ sha256sum POCTF2026-GH002.exe
68d24709a071c2b01d61ebd32773cad25193a17087481e7001487e8d80212152  POCTF2026-GH002.exe
└─$ cat creds/game.token; echo; cat creds/team.key
POCTF-GAME-2-48-99f4c6e2ec4fcafa767962
TEAMKEY48-2109-21C81794C4FD
```

### Step 2: Unpack the Godot data

I wrote a generic pack extractor for this one instead of reusing the parser from the last challenge with its offsets hardcoded. It searches for the magic and it validates every file by MD5, which paid for itself immediately. The pack holds 396 files and all 396 hashes matched. This is a bigger game than the last one, with room01, room02 and room03, a bigboss scene, three enemy scripts, the wave logic, a HUD with weapons and upgrades and the usual autoloads.

![Terminal session](assets/health-is-a-social-construct/session-2.png)

```bash
┌──(zham㉳kali)-[~/health-is-a-social-construct]
└─$ python3 gh_pack.py POCTF2026-GH002.exe .
pack at 109228032  format 4  godot 4.7.1  flags 2
file_base 112  index at 118479440  entries 396  index end 118516240
tail magic: b'GDPC'
extracted 396 files, md5 ok 396, bad 0
```

### Step 3: Read the protocol

Same service, same shape as the other two games. The flag service script gives the completion endpoint, the three header names, the content type, the field that carries the flag and the body shape. The int right before the base URL is the challenge id, 48, and it matches the token.

![Terminal session](assets/health-is-a-social-construct/session-3.png)

```bash
┌──(zham㉳kali)-[~/health-is-a-social-construct]
└─$ python3 gh_gdc.py pck FlagToken.gdc
########## FlagToken.gdc  ver=101 raw=7240
   @2036   int 48
   @2044   'https://pointeroverflowctf.com'
   @2084   '/api/challenges/%d/complete'
   @2192   'X-POCTF-GAME-TOKEN: '
   @2220   'X-POCTF-TEAM-KEY: '
   @2248   'X-POCTF-CHALLENGE-NONCE: '
   @2284   'Content-Type: application/json'
   @2600   'marker'
   @2616   '{}'
```

### Step 4: The math you were supposed to change

The boss room is scenes/game/room03.gdc. It holds 3000, which is the boss HP, and 20, which is the damage of one boss hit. The ordinary enemy script has the values 20 and 10, plus apply_damage and apply_damage_from, and that is how the boss damage reaches the player. The wave script holds the wave counters, wave_counts and wave_durations, and an integer_division to work out how many of each enemy to spawn. The real find is the controller, which collects the enemies group, calls apply_damage with 999999 on each one, which kills the boss outright, then prints YOU WIN! and asks the FlagService autoload for a marker.

![Terminal session](assets/health-is-a-social-construct/session-4.png)

```bash
┌──(zham㉳kali)-[~/health-is-a-social-construct]
└─$ python3 gh_gdc.py pck room03.gdc
   @3980   int 3000
   @4360   'set_target'
   @4380   'died'
   @4480   ' attack_damage='
   @4504   int 20
└─$ python3 gh_gdc.py pck game_controller.gdc
   @8380   'enemies'
   @8396   'apply_damage'
   @8416   int 999999
   @8456   'YOU WIN!'
   @8520   'Flag generating, please wait...'
   @8592   'FlagService'
   @8816   'request_marker'
   @9064   'set_marker'
   @9092   'ROOM CLEARED!'
```

### Step 5: Replay the API

So the math the challenge wants you to change is the boss HP of 3000, or to call apply_damage with 999999 on the boss yourself. That is the honest in game route. But look at the request body again, it is {}. The boss HP, the damage numbers and the three rooms are never sent to the server, the server has no idea what you fought. The platform guards POST with CSRF, so I took the nonce over GET, which is exempt. I got the marker, then I ran it a second time and got the same nonce and the same flag.

![Terminal session](assets/health-is-a-social-construct/session-5.png)

```bash
┌──(zham㉳kali)-[~/health-is-a-social-construct]
└─$ python3 gh_mint.py creds 48
cid 48
token POCTF-GAME-2-48-99f4c6e2ec4fcafa767962
team key TEAMKEY48-2109-21C81794C4FD
GET /instance -> 200 {"challenge_id":48,"download_count":0,"nonce":"6d3ba4c6573a401ba2ffd0b0c68db482","ok":true,"team_id":2109}
nonce: 6d3ba4c6573a401ba2ffd0b0c68db482
POST /complete -> 200
{"challenge_id":48,"marker":"POCTF{48.2109.6d3ba4c6573a401ba2ffd0b0c68db482.B5PAR2MOFWGCY3MBG2NRZRWNNQ}","team_id":2109}
```

![Health Is a Social Construct](assets/health-is-a-social-construct/figure-1.png)

![Health Is a Social Construct](assets/health-is-a-social-construct/figure-2.png)

Health Is a Social Construct, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

This is the script that minted the flag. It reads the two credential files, asks for the instance over GET to get the nonce, then posts the empty body to the complete endpoint and prints the marker.

```bash
"""Replay the POCTF game API (cid from game.token) to mint the flag.
usage: python gh_mint.py <creds_dir> [cid]
"""
import json, ssl, urllib.request, urllib.error, re, sys, os
BASE = "https://pointeroverflowctf.com"
CREDS = sys.argv[1]
CID = int(sys.argv[2]) if len(sys.argv) > 2 else None
TOKEN = open(os.path.join(CREDS, "game.token")).read().strip()
TEAMKEY = open(os.path.join(CREDS, "team.key")).read().strip()
if CID is None:
    CID = int(re.search(r"-(\d+)-", TOKEN).group(1))
print("cid", CID)
print("token", TOKEN)
print("team key", TEAMKEY)
ctx = ssl.create_default_context()
jar = []
def req(url, headers, data=None, method="GET"):
    r = urllib.request.Request(url, data=data.encode() if isinstance(data, str) else data, method=method)
    for k, v in headers.items(): r.add_header(k, v)
    try:
        with urllib.request.urlopen(r, timeout=30, context=ctx) as resp:
            return resp.status, resp.read().decode("utf-8", "replace")
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode("utf-8", "replace")
    except Exception as e:
        return -1, repr(e)
H = {"X-POCTF-GAME-TOKEN": TOKEN, "X-POCTF-TEAM-KEY": TEAMKEY,
     "Content-Type": "application/json", "User-Agent": "Godot Engine (https://godotengine.org)"}
# 1. nonce
st, body = req(f"{BASE}/api/challenges/{CID}/instance", H, None, "GET")
print("\nGET /instance ->", st, body[:400])
nonce = None
try: nonce = json.loads(body).get("nonce")
except Exception: pass
if not nonce:
    st, body = req(f"{BASE}/api/challenges/{CID}/instance", H, "{}", "POST")
    print("POST /instance ->", st, body[:400])
    try: nonce = json.loads(body).get("nonce")
    except Exception: pass
if not nonce:
    raise SystemExit("no nonce")
print("nonce:", nonce)
CH = dict(H); CH["X-POCTF-CHALLENGE-NONCE"] = nonce
# 2. complete
st, body = req(f"{BASE}/api/challenges/{CID}/complete", CH, "{}", "POST")
print("\nPOST /complete ->", st)
print(body[:1000])
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page. Game Hacking, wave 4, 138 points. The boss has too much HP and hits too hard, so change the math. 2. I checked the binary hash against the page and it matched. I read the credentials and the token said challenge 48. 3. I copied the generic pack extractor over and ran it. Pack at 109228032, 396 files, every MD5 good. 4. I ran the bytecode dumper. The flag service script gave me the protocol and confirmed challenge id 48, the empty body and the field marker. 5. I pulled the game logic. The boss HP of 3000 and damage of 20 sit in room03.gdc, and apply_damage with 999999 sits in the game controller, which is the built in win path. 6. I replayed the API, GET for the nonce and POST for the complete call, and the response carried the marker. 7. I ran it a second time and got the same nonce and the same flag.

## Tools Used

- python3 for the pack extractor, the bytecode dumper and the API replay
- zstandard to inflate the compiled GDScript bytecode
- the browser for the challenge page, the description and the download hashes

## Key Takeaways

- The boss HP is a client side number. 3000 lives in the script, the server never hears about it, and the win request body is {}. You do not have to fight anything.
- The game already contains the cheat you wanted to write. The controller calls apply_damage with 999999 on every enemy in the group, so the intended patch is sitting in the binary.
- The third game in a row had the same API. Extract the pack, inflate the scripts, read the constants, and the challenge id, the endpoints, the headers and the body shape all come out in one pass.
- GET beats a CSRF guard because CSRF only guards state changing methods. Every one of these logins hands out the nonce over GET.
- Read the credential file first. POCTF-GAME-2-48 gives the challenge id before you touch the binary, and it also gives you the team number that has to be in the flag.
- When the text says the math is stacked against you, check whether the server is even keeping score. Here it was not.

## Flag

```bash
POCTF{48.2109.6d3ba4c6573a401ba2ffd0b0c68db482.B5PAR2MOFWGCY3MBG2NRZRWNNQ}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
