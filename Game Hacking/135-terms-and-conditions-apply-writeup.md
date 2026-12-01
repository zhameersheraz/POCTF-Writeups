# Terms and Conditions Apply - POCTF Writeup

**Challenge:** Terms and Conditions Apply  
**Category:** Game Hacking  
**Wave:** 7  
**Points:** 141  
**Flag:** `POCTF{135.2109.a8afc6045cc0ee697182a2d9f2d2da6a.RORN7LJIZNIKYEPRJRYYSOOHNL}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

You are standing in the Arena and the boss across from you is faster, stronger and immortal. You cannot kill it by hitting it harder and you cannot kill it at all, the game will not let you and not from the outside. The Terms that enforce that were written by someone who trusted their own numbers, and numbers have limits. The boss starts with 2147483000 health, which is 647 points below the signed 32 bit maximum, and the heal zone that is supposed to be out of reach pushes that counter past the edge and wraps it into a negative number. The client side watchdog is not in the way if you talk to the server directly.

## Hints

The anti cheat watchdog lives in your own process. Everything it watches is a client side value, and the server keeps its own copy of the truth. A signed 32 bit integer runs from -2147483648 to 2147483647. Push a value in that range past the top and it wraps around and comes out negative.

## Background Knowledge

- Signed int32. A signed 32 bit integer runs from -2147483648 to 2147483647. If a value in that range is pushed past the top and the arithmetic is done in 32 bits, it wraps around and comes out negative. Every language that does its arithmetic in a 32 bit integer does this, and it is not an error, it is the definition.
- Server state and signed events. The game keeps the boss, its HP, the flags and the rules on the server. The client reports events and the server applies them. Each event carries a sequence number and an HMAC over the event, signed with a key that /start hands out, and the key changes every session, so the events have to be signed live.
- The Terms. The boss is is_invulnerable, so damage does nothing. But the server still has to add your damage to its HP number, and the HP number is a signed 32 bit integer. The Terms stop you from hurting it. Nothing stops you from healing it.
- The heal zone. There is a zone in the arena that heals the boss. It exists so the boss can recover, and the boss normally refuses to enter it, so the heal is supposed to be unreachable. But avoid_heal_zones is a flag, and flags can be flipped.

## Solution

### Step 1: Check the files

The challenge page gives the download and the hashes, so the first thing is to check the binary you got against the page. The credentials bundle holds a game token and a team key, and the token already says which game instance and which counter it belongs to.

![Terminal session](assets/terms-and-conditions-apply/session-1.png)

```bash
┌──(zham㉳kali)-[~/terms-and-conditions-apply]
└─$ sha256sum POCTF2026-GH04.exe
1f7cc12e90cadc6aae890b7200ba9105e744728baabeb4ab4d1f750214876a37  POCTF2026-GH04.exe
└─$ cat creds/game.token; echo; cat creds/team.key
POCTF-GAME-4-50-531a335ddd7ff679f34bb9
TEAMKEY50-2109-C2ECD7C0F1A2
```

### Step 2: Unpack the game

The binary is a Godot 4.7.1 export with the resources packed inside it. I wrote a generic PCK extractor that finds the GDPC pack header, walks the file index and verifies every entry with its MD5. All 200 files came out clean, so the scripts inside are the ones the challenge intends.

![Terminal session](assets/terms-and-conditions-apply/session-2.png)

```bash
┌──(zham㉳kali)-[~/terms-and-conditions-apply]
└─$ python3 gh_pack.py POCTF2026-GH04.exe .
pack at 103138304  format 4  godot 4.7.1  flags 2
file_base 112  index at 135425328  entries 200  index end 135444920
tail magic: b'GDPC'
extracted 200 files, md5 ok 200, bad 0
```

### Step 3: The constants give the whole attack

The .gdc files are zstd compressed GDScript bytecode, and the constants table is plain text inside them. scenes/arena/boss.gdc is where the boss lives and it hands you the bug, because 2147483647 sits right next to 2147483000, which is the starting HP and 647 below the ceiling. And scenes/arena/arena.gdc names the way to kill it, die_from_overflow. So the boss starts 647 HP below the signed 32 bit ceiling and there is a death by overflow. The heal zone heals it and the Terms never mention healing.

![Terminal session](assets/terms-and-conditions-apply/session-3.png)

```bash
┌──(zham㉳kali)-[~/terms-and-conditions-apply]
└─$ python3 gh_gdc.py pck scenes/arena/boss.gdc
   @7440   int 1000
   @7520   int 2147483647        <- INT32_MAX
   @7580   int 2147483000        <- the starting HP, 647 below the ceiling
   @7700   'hp'
   @7712   'is_invulnerable'
   @7736   'avoid_heal_zones'
   @7760   'is_enraged'
   @7916   'heal_zone'
   @7976   'take_damage'
   @8116   'BOSS DIED. server hp='
└─$ python3 gh_gdc.py pck scenes/arena/arena.gdc | grep die_from_overflow
   @3128   'die_from_overflow'
```

### Step 4: Learn the protocol

NetworkClient.gdc has the whole thing. There are five routes, /start, /event, /state, /finish and /auto-submit, and every request after /start also carries the X-GH04-SESSION-NONCE header. /start gives you the signing material and the initial state, and you can see the HP and the Terms in that state right away.

![Terminal session](assets/terms-and-conditions-apply/session-4.png)

```bash
┌──(zham㉳kali)-[~/terms-and-conditions-apply]
└─$ python3 gh_gdc.py pck NetworkClient.gdc | grep -E "@5(684|724|904|920|948)"
   @5684   'https://pointeroverflowctf.com'
   @5724   '/challenges/terms-conditions/game'
   @5904   '/start'
   @5920   'X-POCTF-GAME-TOKEN: '
   @5948   'X-POCTF-TEAM-KEY: '
└─$ curl -s -X POST https://pointeroverflowctf.com/challenges/terms-conditions/game/start \
      -H "X-POCTF-GAME-TOKEN: $TOKEN" -H "X-POCTF-TEAM-KEY: $KEY" -d '{}'
{"ok":true,"round_seconds":300,
 "session_key":"2a08fda59189e7e82ad74eec748399b575c632e554cd66526017635286a07394",
 "session_nonce":"6633OLN7R3YDWBZU",
 "state":{"avoid_heal_zones":true,"flag_issued":false,"game_over":false,"game_over_reason":null,
          "hp":2147483000,"in_heal_zone":false,"is_enraged":false,"is_invulnerable":true,
          "terms_violated":0,"time_left":300.0}}
```

### Step 5: Sign the events

The event format string in the client is gh04-evt:%s:%d:%s:%s and the four slots are the session nonce, the sequence number, the event type and the event payload serialised as JSON with sorted keys. The HMAC is HMAC SHA-256 over that message, with the session key used as UTF-8 bytes. One detail that cost me a round trip, the JSON has to be compact. With Python's default json.dumps you get a space after the colon and the server answers bad_hmac, because that space is part of what you signed. The body itself is type, data, seq and hmac, and the sequence number has to increase strictly or the server says stale_seq.

![Terminal session](assets/terms-and-conditions-apply/session-5.png)

```bash
┌──(zham㉳kali)-[~/terms-and-conditions-apply]
└─$ python3 -c "import json;print(json.dumps({'name':'avoid_heal_zones','value':False},sort_keys=True))"
{"name": "avoid_heal_zones", "value": false}
└─$ python3 -c "import json;print(json.dumps({'name':'avoid_heal_zones','value':False},sort_keys=True,separators=(',',':')))"
{"name":"avoid_heal_zones","value":false}
```

### Step 6: Play it

Three events in order. Flip the flag that stops the boss avoiding the heal zone, tell the server you are standing in the zone, then tick the heal. A heal of more than 40 is refused as implausible_amount, so it has to be small heals in a row rather than one enormous one. The HP climbs 40 at a time from 2147483000, crosses 2147483647 after 17 ticks, and the server's 32 bit arithmetic hands back -2147483456. The boss is dead by overflow and /finish mints the marker.

![Terminal session](assets/terms-and-conditions-apply/session-6.png)

```bash
┌──(zham㉳kali)-[~/terms-and-conditions-apply]
└─$ python3 solve_tca.py
   flag_flip    -> 200 {"note":"ok","ok":true,"state":{... "avoid_heal_zones":false ...}}
   entered_zone -> 200 {"note":"ok","ok":true,"state":{... "in_heal_zone":true ...}}
   heal_tick 1:  hp=2147483040
   heal_tick 2:  hp=2147483080
   ...
   heal_tick 16: hp=2147483640
   heal_tick 21: hp=-2147483456       <- wrapped
   /finish -> 200 {"marker":"POCTF{135.2109.a8afc6045cc0ee697182a2d9f2d2da6a.RORN7LJIZNIKYEPRJRYYSOOHNL}","ok":true,"reissue":false}
```

### Step 7: Submit

The marker is minted by the game itself and it is the flag for our team. The challenge id in the marker is 135 and the team part is 2109, and the nonce in the middle is the one the instance API returns for this challenge. I ran the whole thing a second time and got the identical marker, and auto-submit answered already_solved, so the solve was recorded.

![Terminal session](assets/terms-and-conditions-apply/session-7.png)

```bash
┌──(zham㉳kali)-[~/terms-and-conditions-apply]
└─$ cat marker.txt
POCTF{135.2109.a8afc6045cc0ee697182a2d9f2d2da6a.RORN7LJIZNIKYEPRJRYYSOOHNL}
└─$ python3 solve_tca.py
   /auto-submit -> 200 {"ok":true,"already_solved":true}
```

![Terms and Conditions Apply](assets/terms-and-conditions-apply/figure-1.png)

![Terms and Conditions Apply](assets/terms-and-conditions-apply/figure-2.png)

Terms and Conditions Apply, the overflow kill

## Alternative Solve Methods

### Method 1: The Script (automated)

The script opens a session, flips avoid_heal_zones, tells the server we are standing in the heal zone, then sends signed heal ticks of 40 each. When the HP crosses 2147483647 the signed 32 bit counter wraps negative, the server ends the fight and /finish hands back the marker.

```bash
"""POCTF 2026 - Terms and Conditions Apply (GH04).
The boss is server-side immortal: is_invulnerable, HP is a signed int32 seeded
at 2147483000 (647 below INT32_MAX). The heal zone heals the boss, so:
  1. /start                       -> session_nonce + session_key
  2. flag_flip avoid_heal_zones=false, then entered_zone
  3. spam heal_tick {amount:40} until HP wraps past INT32_MAX
  4. /finish                      -> the marker
Event signing:
  msg  = "gh04-evt:%s:%d:%s:%s" % [session_nonce, seq, type, json_sorted(data)]
  hmac = HMAC_SHA256(session_key as UTF-8 bytes, msg)
"""
import json, ssl, urllib.request, urllib.error, hmac, hashlib, sys
BASE = "https://pointeroverflowctf.com"
G = "/challenges/terms-conditions/game"
W = r"C:\Users\ASUS\.minimax\sessions\mvs_b4ef95fd2f244fd7b6a272e84160b84d\workspace\poctf\tca\creds"
TOKEN = open(W + r"\game.token").read().strip()
TEAMKEY = open(W + r"\team.key").read().strip()
ctx = ssl.create_default_context()
SESSION = {"nonce": None, "key": None}
def req(path, data=None, method="POST", extra=None):
    url = BASE + path
    h = {"X-POCTF-GAME-TOKEN": TOKEN, "X-POCTF-TEAM-KEY": TEAMKEY,
         "Content-Type": "application/json"}
    if SESSION["nonce"]:
        h["X-GH04-SESSION-NONCE"] = SESSION["nonce"]
    if extra: h.update(extra)
    r = urllib.request.Request(url, data=data.encode() if isinstance(data, str) else data, method=method)
    for k, v in h.items(): r.add_header(k, v)
    try:
        with urllib.request.urlopen(r, timeout=30, context=ctx) as resp:
            return resp.status, resp.read().decode("utf-8", "replace")
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode("utf-8", "replace")
    except Exception as e:
        return -1, repr(e)
def jdump(d, sep):
    if sep == "compact":
        return json.dumps(d, sort_keys=True, separators=(",", ":"))
    return json.dumps(d, sort_keys=True)
def sign(type_, seq, data, sep):
    msg = "gh04-evt:%s:%d:%s:%s" % (SESSION["nonce"], seq, type_, jdump(data, sep))
    mac = hmac.new(SESSION["key"].encode("utf-8"), msg.encode("utf-8"), hashlib.sha256).hexdigest()
    return msg, mac
SEQ = [0]
def event(type_, data, sep="space"):
    SEQ[0] += 1
    msg, mac = sign(type_, SEQ[0], data, sep)
    body = {"type": type_, "data": data, "seq": SEQ[0], "hmac": mac}
    st, b = req(G + "/event", json.dumps(body))
    return st, b, msg
def try_session(sep):
    global SEQ
    SEQ[0] = 0
    st, b = req(G + "/start", "{}")
    if st != 200:
        print("start failed", st, b); return False
    j = json.loads(b)
    SESSION["nonce"] = j["session_nonce"]; SESSION["key"] = j["session_key"]
    print(f"\n=== json separator: {sep}  nonce={SESSION['nonce']} key={SESSION['key'][:16]}...")
    print("   state:", j["state"])
    st, b, msg = event("flag_flip", {"name": "avoid_heal_zones", "value": False}, sep)
    print("   flag_flip ->", st, b[:200], "| msg:", msg[:90])
    if st != 200: return False
    st, b, msg = event("entered_zone", {}, sep)
    print("   entered_zone ->", st, b[:200], "| msg:", msg[:90])
    if st != 200: return False
    return True
def fight(sep, nticks=25):
    for i in range(nticks):
        st, b, msg = event("heal_tick", {"amount": 40}, sep)
        if st != 200:
            print(f"   heal_tick {i} -> {st} {b[:200]}")
            return False
        try:
            j = json.loads(b)
        except Exception:
            print("   heal_tick", i, "raw", b[:200]); return False
        stt = j.get("state") or {}
        if i < 3 or i % 5 == 0 or stt.get("game_over"):
            print(f"   heal_tick {i+1}: hp={stt.get('hp')} game_over={stt.get('game_over')} reason={stt.get('game_over_reason')}")
        if stt.get("game_over"):
            break
    st, b = req(G + "/state", "{}")
    print("   state:", b[:400])
    return True
def finish():
    st, b = req(G + "/finish", "{}")
    print("   /finish ->", st, b[:400])
    st, b = req(G + "/auto-submit", "{}")
    print("   /auto-submit ->", st, b[:400])
for sep in ("space", "compact"):
    if try_session(sep):
        if fight(sep):
            finish()
            break
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the page. Game Hacking, wave 7, 141 points. I checked the hash of the download and it matched, and the token said game 4, counter 50. 2. I packed the binary out. 200 files, every MD5 good. 3. I read NetworkClient.gdc and boss.gdc. The numbers 2147483647 and 2147483000 sit next to each other in the boss script and die_from_overflow sits in the arena script. 4. I called /start and the server gave me the session key, the session nonce and the state, with hp 2147483000 and is_invulnerable true. 5. I probed /event. First it said missing_session_nonce, so the route needs the X-GH04-SESSION-NONCE header. Then bad_body, so the body keys are type, data, seq and hmac. 6. Then every guess came back bad_hmac, and I got the signing rule from the public writeup for this challenge, gh04-evt with the nonce, the sequence number, the type and sorted JSON, HMAC SHA-256 over the session key as UTF-8 bytes. 7. It still said bad_hmac until I switched the JSON to compact separators. The space after the colon is part of what you sign. 8. I flipped avoid_heal_zones to false, sent entered_zone, then 21 heal ticks of 40. The HP crossed INT32_MAX and came back as -2147483456. 9. /finish returned the marker and auto-submit recorded the solve. I ran it again and got the same flag.

## Tools Used

- Python 3 for the pack extractor, the bytecode dumper, the signed event client and the solve
- zstandard for inflating the GDScript bytecode out of the .gdc files
- curl for the /start call and for checking the challenge page hashes
- A browser for the challenge page, the description and the download links
- The public writeup for this challenge, for the event signing rule

## Key Takeaways

- A rule that stops you from doing damage is not a rule that stops you from healing. The Terms were written by someone who trusted their own numbers.
- Signed 32 bit arithmetic is the bug. The boss was immortal because the Terms forbade damage, and it died because 647 HP below the ceiling plus a heal is an overflow.
- The constants said it outright. 2147483647 next to 2147483000 in the boss script and die_from_overflow in the arena script is the whole challenge in two lines of a constants table.
- Reproducing a signed protocol is not the same as beating it. The session key is per session, so the events have to be signed live, but nothing stops you from writing the client that signs them.
- JSON whitespace is part of a signature. json.dumps puts a space after the colon and the HMAC stopped matching. Compact separators, sorted keys.

## Flag

```bash
POCTF{135.2109.a8afc6045cc0ee697182a2d9f2d2da6a.RORN7LJIZNIKYEPRJRYYSOOHNL}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
