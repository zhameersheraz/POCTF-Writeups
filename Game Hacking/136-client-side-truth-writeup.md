# Client-Side Truth - POCTF Writeup

**Challenge:** Client-Side Truth  
**Category:** Game Hacking  
**Wave:** 8  
**Points:** 141  
**Flag:** `POCTF{136.2109.cacb9e23b5e5122410f56a0b3ea1be84.536PX2KJRRMEGXBYSYZY3ATFSG}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The final game hacking challenge of the year, a 3D shooter with the verticality of the first game, the shooter design of the second, the targeting of the third and the boss mechanic of the fourth. The author is sure the processing is server authoritative. The hit test really is on the server, but the server can only check the position the client sends it, and the client can send anything it likes.

## Hints

The server checks where you say you are. Find the volume of the arena where a shot counts and then report a position inside it. The start response hands you the arena bounds, including the count_room box. The centre of that box is the coordinate you need.

## Background Knowledge

- This game does not use the simple /api/challenges/<id>/complete call that the earlier games used. It has a whole game API with a boss fight, and the flag is only handed over once the server agrees that the boss is dead.
- Server authoritative is a claim, not a fact. The server can only check what the client tells it, so if the client is the only source of the player position, the client also decides where the player is.
- The arena has two volumes, the floor and the count_room. The server counts a hit only when the reported position is inside the counting room, and nothing checks that the player walked there first.
- The client ships its own anti cheat watchdog. It watches boss.is_invulnerable, boss.avoid_heal_zones, player.is_invincible and player.hp > max_hp and shows a cheat screen if any of them flip. It is a good watchdog, and it runs on your machine, so you can simply not run it.

## Solution

### Step 1: Check the files and the credentials

This challenge page lists MD5 hashes instead of SHA-256, so I used MD5 and it matched the page. The token and the team key say it all: challenge id 136, game id 5 and team 2109. The SHA-256 for the record is 999c073965397f2f4ba624be99c9e1dd3e04a0daceaca7b3fa8f45da2026f1d7.

![Terminal session](assets/client-side-truth/session-1.png)

```bash
┌──(zham㉳kali)-[~/client-side-truth]
└─$ md5sum POCTF2026-GH005.exe
5b9f2c0e595d9fadac5d9ea28da1d76f  POCTF2026-GH005.exe
└─$ head -c 18 creds/game.token; echo; head -c 12 creds/team.key; echo
POCTF-GAME-5-136
TEAMKEY136-2109
```

### Step 2: Unpack the game

The game is a Godot 4 build with the script package appended to the executable. My pack extractor pulled out 128 files and every MD5 matched. The script list is different here and much more interesting than the earlier games: there is a dedicated NetworkClient, a watchdog and a cheat screen.

![Terminal session](assets/client-side-truth/session-2.png)

```bash
┌──(zham㉳kali)-[~/client-side-truth]
└─$ python3 gh_pack.py POCTF2026-GH005.exe .
pack at 109227520  format 4  godot 4.7.1  flags 2
file_base 112  index at 121216400  entries 128  index end 121227692
tail magic: b'GDPC'
extracted 128 files, md5 ok 128, bad 0
└─$ ls
NetworkClient.gdc      NetProtocol.gdc     DamagePacket.gdc    GameSession.gdc
scenes/arena/arena.gdc scenes/arena/boss.gdc scenes/arena/player.gdc
scenes/systems/ticker.gdc scenes/systems/watchdog.gdc
scenes/ui/win_overlay.gdc scenes/ui/cheater_over.gdc scenes/ui/game_over.gdc
```

### Step 3: Read the protocol out of the client

NetworkClient.gdc holds the whole client side of the protocol, and it is not the /api/challenges/%d shape the earlier games used. The constants table gave me every endpoint in one pass: start, pos, fire, state and win_marker, all under /challenges/client-side-truth/game/. The auth is a bearer token and an X-Team-ID header, not the X-POCTF headers the other three games used. One leftover is worth noting, FlagToken.gdc still posts to /api/challenges/%d/complete with 51 as the challenge id, which is a copy paste from another challenge and is dead code here.

![Terminal session](assets/client-side-truth/session-3.png)

```bash
┌──(zham㉳kali)-[~/client-side-truth]
└─$ strings -t d NetworkClient.gdc | grep -E "client-side-truth|count_room|win_marker|boss_hp"
   3408   'https://pointeroverflowctf.com'
   3520   'Authorization: Bearer '
   3552   'X-Team-ID: '
   3668   '/challenges/client-side-truth/game/start'
   3736   'boss_hp'
   3752   'boss_max_hp'
   3772   'spawn'
   3804   'boss_pos'
   3836   'floor'
   3852   'count_room'
   3872   '/challenges/client-side-truth/game/pos'
   3968   '/challenges/client-side-truth/game/fire'
   4016   'hit'
   4036   '/challenges/client-side-truth/game/state'
   4112   'won'
   4160   '/challenges/client-side-truth/game/win_marker'
   4216   'flag'
```

### Step 4: Talk to the server

I called /start with the bearer token and the team header, and the server answered with the arena, the boss and the spawn point. The boss has 500 HP and stands at [0, 1, 15]. I spawn at [0, 0.5, -15], thirty units away. There is a floor box and there is a count_room box, and the count_room is the one that matters.

![Terminal session](assets/client-side-truth/session-4.png)

```bash
┌──(zham㉳kali)-[~/client-side-truth]
└─$ python3 probe.py
GET /instance -> 200 {"challenge_id":136,"download_count":0,"nonce":"cacb9e23b5e5122410f56a0b3ea1be84","ok":true,"team_id":2109}
=== bearer=game.token, team=2109
  -> 200 {"arena":{"count_room":{"max":[-17.5,23.0,20.6],"min":[-22.5,20.6,15.6]},"floor":{"max":[25.0,5.0,25.0],"min":[-25.0,-0.5,-25.0]}},"boss_hp":500,"boss_max_hp":500,"boss_pos":[0.0,1.0,15
```

### Step 5: Find the hit rule

Firing from the boss's own position did not work, the server answered hit false and the boss kept all 500 HP. So I swept candidate positions. Every position inside the count_room box hit for 50 damage and every position outside it did nothing, no matter how close it was to the boss. There is no aiming, no line of sight and no travel time. The server checks exactly one thing, and the client is what tells it.

![Terminal session](assets/client-side-truth/session-5.png)

```bash
┌──(zham㉳kali)-[~/client-side-truth]
└─$ python3 sweep.py
  boss exactly           (0.0,1.0,15.0)      -> hit=False hp=500
  spawn                  (0.0,0.5,-15.0)     -> hit=False hp=500
  floor centre           (0.0,0.0,0.0)       -> hit=False hp=500
  count_room centre      (-20.0,21.8,18.1)   -> hit=True  hp=450
  count_room min         (-22.5,20.6,15.6)   -> hit=True  hp=400
  count_room max         (-17.5,23.0,20.6)   -> hit=True  hp=350
  3 units from boss      (0.0,1.0,12.0)      -> hit=False hp=350
  above boss             (0.0,4.0,15.0)      -> hit=False hp=350
  y=21 near boss x/z     (0.0,21.0,15.0)     -> hit=False hp=350
```

### Step 6: Kill the boss and take the flag

So I sent the centre of the count_room as my position and then fired ten times. The boss has 500 HP and every shot does 50, so ten shots is exactly the kill. The state endpoint then reported boss_hp 0 and won true, and the win marker handed over the flag. I ran the whole thing again afterwards and got the same flag.

![Terminal session](assets/client-side-truth/session-6.png)

```bash
┌──(zham㉳kali)-[~/client-side-truth]
└─$ python3 solve.py
start: 500 hp, count_room {'max': [-17.5, 23.0, 20.6], 'min': [-22.5, 20.6, 15.6]}
pos -> 200 {"ok":true,"server_ts_ms":1795506236431}
  shot 1: hit=True boss_hp=450
  shot 2: hit=True boss_hp=400
  ...
  shot 10: hit=True boss_hp=0
state: {"boss_hp":0,"has_pos":true,"ok":true,"server_player_pos":[-20.0,21.8,18.1],"server_ts_ms":1795506274234,"won":true}
win_marker -> 200
{"flag":"POCTF{136.2109.cacb9e23b5e5122410f56a0b3ea1be84.536PX2KJRRMEGXBYSYZY3ATFSG}","ok":true}
```

![Client-Side Truth](assets/client-side-truth/figure-1.png)

![Client-Side Truth](assets/client-side-truth/figure-2.png)

Client-Side Truth, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole attack is a position packet and a fire packet, so I put it in a script. It starts the session, reads the count_room box out of the answer, computes the centre, spoofs that position and fires until the boss health reaches zero, then reads the win marker.

```bash
"""POCTF 2026 - Client-Side Truth. Solve the boss fight by reporting a position
inside the count_room and claiming hits. 10 hits x 50 damage = 500 HP."""
import json, ssl, urllib.request, urllib.error, time
BASE = "https://pointeroverflowctf.com"
CID = 136
W = r"C:\Users\ASUS\.minimax\sessions\mvs_b4ef95fd2f244fd7b6a272e84160b84d\workspace\poctf\cst\creds"
TOKEN = open(W + r"\game.token").read().strip()
TEAMKEY = open(W + r"\team.key").read().strip()
ctx = ssl.create_default_context()
def req(path, data=None, method="POST"):
    url = BASE + path
    h = {"Authorization": f"Bearer {TOKEN}", "X-Team-ID": "2109",
         "Content-Type": "application/json"}
    r = urllib.request.Request(url, data=data.encode() if isinstance(data, str) else data, method=method)
    for k, v in h.items(): r.add_header(k, v)
    try:
        with urllib.request.urlopen(r, timeout=30, context=ctx) as resp:
            return resp.status, resp.read().decode("utf-8", "replace")
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode("utf-8", "replace")
    except Exception as e:
        return -1, repr(e)
P = "/challenges/client-side-truth/game"
# 1. start
st, b = req(P + "/start", "{}")
j = json.loads(b)
room = j["arena"]["count_room"]
print("start:", j["boss_hp"], "hp, count_room", room)
# 2. stand inside the count_room
mid = [(room["min"][i] + room["max"][i]) / 2 for i in range(3)]
ts = int(time.time()*1000)
st, b = req(P + "/pos", json.dumps({"ts": ts, "x": mid[0], "y": mid[1], "z": mid[2]}))
print("pos ->", st, b.strip())
# 3. fire until the boss is dead
for i in range(20):
    ts = int(time.time()*1000)
    st, b = req(P + "/fire", json.dumps({"hit": True, "ts": ts,
                                        "x": mid[0], "y": mid[1], "z": mid[2]}))
    try:
        jj = json.loads(b)
    except Exception:
        print("  fire", i, st, b[:200]); break
    if jj.get("error"):
        print("  fire", i, "error", jj.get("error"), b[:150])
        if jj.get("error") == "cooldown":
            time.sleep(2); continue
        break
    print(f"  shot {i+1}: hit={jj.get('hit')} boss_hp={jj.get('boss_hp')}")
    if jj.get("boss_hp") == 0:
        break
    time.sleep(0.4)
# 4. state
st, b = req(P + "/state", None, "GET")
print("state:", b.strip())
# 5. collect the flag
st, b = req(P + "/win_marker", None, "GET")
print("\nwin_marker ->", st)
print(b.strip())
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the page. Game Hacking, wave 8, 141 points, and the claim that the processing is server authoritative. 2. I checked the binary, and since the page lists MD5 this time I used MD5 and it matched. The token says challenge 136. 3. I ran the generic pack extractor, 128 files, all MD5 good, and the script names told me this game is different. 4. I read NetworkClient.gdc and found a different API, bearer auth, five endpoints and the count_room in the arena data. 5. I called /start and got the arena, the boss at [0, 1, 15] and 500 HP. 6. I called /state with POST and got a 401, then called it with GET and it worked, so the verb was the problem. 7. I fired 40 shots from the boss's own position and every one came back hit false, then I hit a cooldown. 8. I swept candidate positions, and everything outside the counting room missed while everything inside it hit for 50 damage. That was the rule. 9. I killed the boss in ten shots and took the flag from GET /win_marker. 10. I ran the whole thing again and got the same flag.

## Tools Used

- md5sum and sha256sum for the integrity check of the game binary
- A Godot pack extractor that pulled the 128 scripts and scenes out of the appended package
- zstandard for inflating the GDScript bytecode
- strings on the extracted scripts to read the constants table and the endpoints
- Python 3 with urllib for the protocol probing and the solve

## Key Takeaways

- Server authoritative only means the server makes the decision. If the client is the only witness, the client still decides the facts.
- The endpoint names are the map. start, pos, fire, state and win_marker came out of the constants table in one pass, so I never had to guess a URL.
- Probe the method. A 401 on a POST can mean the verb is wrong rather than the route being wrong.
- Sweep the input space when a check rejects you. Eleven candidate positions turned the server saying no into the exact rule.
- A server side win condition is only as strong as the state it is given. Here it was 500 HP, 50 damage a shot and one volume check.
- The watchdog is the wrong place to look for the bug. It runs on the client, so it protects nothing that matters to the server.

## Flag

```bash
POCTF{136.2109.cacb9e23b5e5122410f56a0b3ea1be84.536PX2KJRRMEGXBYSYZY3ATFSG}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
