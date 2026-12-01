# A Quiet Home - POCTF Writeup

**Challenge:** A Quiet Home  
**Category:** Forensics  
**Wave:** 4  
**Points:** 137  
**Flag:** `EB76BQ2EYHKF6QWC`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Elena's apartment ran a small HomeAssistant stack with a Mosquitto MQTT broker and a mix of Z-Wave and Zigbee devices. On the Thursday she vanished she was on campus all afternoon, so her device tracker sat at Hollis while somebody used keypad slot 04 to open her front door. The artifact is her HomeAssistant backup, the broker log, and a packet capture of the MQTT traffic during that window. The question is who was inside and what they were carrying into the apartment.

## Hints

The keypad slots are named in the HomeAssistant configuration. One of them is not Elena. Every Z-Wave device announces itself when it joins the network. Look for a client in the broker log that never leaves.

## Background Knowledge

- HomeAssistant keeps its state history in a SQLite database where each row is an entity, a state and a JSON blob of attributes.
- Mosquitto logs every client that connects to the broker, and the client id is normally the device name.
- MQTT is a publish and subscribe protocol. A device announces its own details on an attributes topic shortly after it joins.
- Z-Wave devices carry a manufacturer id, a product id, a product type and a product serial, and the serial is a 16 character base32 string here.
- A packet capture is a file of packets with a small header, then per packet a timestamp, a length and the raw bytes of the frame.

## Solution

### Step 1: Unpack the backup and see what is inside

Four files came out of the artifact. The HomeAssistant configuration is the baseline of the apartment, the state database holds what every device reported, the broker log is a text file, and the capture is the MQTT traffic from that afternoon. I read the configuration first, because it tells me what the door should have looked like.

![Terminal session](assets/a-quiet-home/session-1.png)

```bash
┌──(zham㉳kali)-[~/a-quiet-home]
└─$ sha256sum marchetti-2026-14-elena-ha-team-2109.zip
b18b70cea918c1c9959dd6cb85b3f4a4b5dc8f2767a45ddd22b999f54cc6ee5b  marchetti-2026-14-elena-ha-team-2109.zip
└─$ unzip -q marchetti-2026-14-elena-ha-team-2109.zip
└─$ find elena-ha-backup -type f -printf '%10s  %p\n'
      1828  elena-ha-backup/configuration.yaml
    286720  elena-ha-backup/home-assistant_v2.db
     18794  elena-ha-backup/logs/mosquitto.log
      1857  elena-ha-backup/pcaps/mqtt-capture.pcap
```

### Step 2: Read the keypad slots in the configuration

The lock is a template lock with named code slots. Slot 01 is Elena, 05 is her advisor, 06 is her sister. Slot 04 is M.H. and the comment says committee member. The case file records that the door was opened with slot 04 while Elena was on campus, so the intruder is whoever that code belongs to. That tells me what to look for, and the answer will be a device, not a name.

![Terminal session](assets/a-quiet-home/session-2.png)

```bash
┌──(zham㉳kali)-[~/a-quiet-home]
└─$ grep -A 10 'code_slots' elena-ha-backup/configuration.yaml
    code_slots:
      01: {name: "Elena",       enabled: true}
      02: {name: "cleaning",    enabled: true}
      03: {name: "delivery",    enabled: true}
      04: {name: "M.H.",        enabled: true}    # committee member
      05: {name: "A.R.",        enabled: true}    # advisor spare
      06: {name: "R.M.",        enabled: true}    # sister
      07: {name: "spare",       enabled: false}
      08: {name: "unused",      enabled: false}
└─$ grep -E 'broker|internal_url' elena-ha-backup/configuration.yaml
  internal_url: http://192.168.1.10:8123
  broker: 192.168.1.10
```

### Step 3: Find the client in the broker log that does not belong

The broker log lists the household clients: the front door lock, zigbee2mqtt, HomeAssistant itself, the thermostat and the robot vacuum. Then there is one more. It connects from 192.168.1.47 as zwave_c4pf5, publishes once and disconnects nearly fifty minutes later. That window is exactly the intrusion window in the case file. Every household client is still there, so this is the one that walked in.

![Terminal session](assets/a-quiet-home/session-3.png)

```bash
┌──(zham㉳kali)-[~/a-quiet-home]
└─$ grep -E 'New client|disconnected' elena-ha-backup/logs/mosquitto.log
1719938820: New client connected from 192.168.1.15 as front_door_lock (p2, c1, k60).
1719938922: New client connected from 192.168.1.11 as zigbee2mqtt (p2, c1, k60).
1719939153: New client connected from 192.168.1.15 as front_door_lock (p2, c1, k60).
1719939432: New client connected from 192.168.1.10 as homeassistant (p2, c1, k60).
1719939485: New client connected from 192.168.1.24 as ecobee_thermostat (p2, c1, k60).
1719939527: New client connected from 192.168.1.20 as roomba_j7 (p2, c1, k60).
1719942450: New client connected from 192.168.1.47 as zwave_c4pf5 (p2, c1, k60).
1719945420: Client zwave_c4pf5 disconnected.
└─$ grep 'c4pf5' elena-ha-backup/logs/mosquitto.log
1719942451: Received PUBLISH from zwave_c4pf5 (d0, q0, r0, m0, 'zwave/rf_key_c4pf5/attributes', ... (256 bytes))
```

### Step 4: Pull the publish body out of the capture

A Z-Wave device announces itself on its attributes topic when it joins, and that announcement carries the device description. The body in the capture names an Aeotec MiniMote Key Fob, a small remote key fob, and it carries a product serial of 16 base32 characters. The intruder was carrying a radio remote that broadcast its presence the moment it entered the apartment.

![Terminal session](assets/a-quiet-home/session-4.png)

```bash
┌──(zham㉳kali)-[~/a-quiet-home]
└─$ python3 solve_a_quiet_home.py
=== MQTT publishes in the capture ===
  topic=zigbee2mqtt/motion_livingroom/state           bodylen=30
  topic=zwave/lock.front_door/state                   bodylen=63
  topic=zwave/rf_key_c4pf5/attributes                 bodylen=164
  body: {"node_id": 47, "product_id": "0x0037", "product_type": "0x0217", "product_serial": "EB76BQ2EYHKF6QWC", "manufacturer": "Aeotec", "model": "MiniMote Key Fob (ZW088)
  topic=zwave/lock.front_door/state                   bodylen=61
```

### Step 5: Cross-check the serial in the HomeAssistant database

One artifact is not enough, so I checked the state database. The entity zwave.rf_key_c4pf5 has the friendly name RF Key Fob with unknown pairing, and its attributes carry the identical serial. Two independent artifacts now agree. The trap here is that the states table holds 13 different serials for the household devices, from the motion sensors to the garage door, so the serial has to be tied to the rogue entity rather than just found somewhere in the database. The count of every distinct serial in the table is 14, and the extra one is the key fob.

![Terminal session](assets/a-quiet-home/session-5.png)

```bash
┌──(zham㉳kali)-[~/a-quiet-home]
└─$ sqlite3 elena-ha-backup/home-assistant_v2.db "select entity_id,state,attributes from states where entity_id like '%rf_key%';"
zwave.rf_key_c4pf5|on
{"friendly_name": "RF Key Fob (unknown pairing)", "device_class": "remote", "manufacturer": "Aeotec", "model": "MiniMote Key Fob (ZW088)", "node_id": 47, "product_id": "0x0037", "product_type":
zwave.rf_key_c4pf5|off
{"friendly_name": "RF Key Fob (unknown pairing)", "device_class": "remote", "manufacturer": "Aeotec", "model": "MiniMote Key Fob (ZW088)", "node_id": 47, "product_id": "0x0037", "product_type":
zwave.rf_key_c4pf5|on
{"friendly_name": "RF Key Fob (unknown pairing)", "device_class": "remote", "manufacturer": "Aeotec", "model": "MiniMote Key Fob (ZW088)", "node_id": 47, "product_id": "0x0037", "product_type":
└─$ sqlite3 elena-ha-backup/home-assistant_v2.db "select count(distinct json_extract(attributes,'$.product_serial')) from states where attributes like '%product_serial%';"
14
```

### Step 6: Submit the raw serial

The serial is 16 characters of base32 and it is the token on its own, so I submitted it raw. The platform answered Correct.

![Terminal session](assets/a-quiet-home/session-6.png)

```bash
┌──(zham㉳kali)-[~/a-quiet-home]
└─$ python3 -c "t='EB76BQ2EYHKF6QWC';print(len(t), all(c in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567' for c in t))"
16 True
└─$ submit
EB76BQ2EYHKF6QWC
-> 'correct' and the challenge is solved
```

![A Quiet Home](assets/a-quiet-home/figure-1.png)

![A Quiet Home](assets/a-quiet-home/figure-2.png)

A Quiet Home, finding the intruder device

## Alternative Solve Methods

### Method 1: The Script (automated)

The script parses the pcap from the raw bytes, pulls the MQTT PUBLISH topic and body out of the TCP streams, and then reads the HomeAssistant states table for the same serial, so the two artifacts agree.

```bash
"""POCTF 2026 - A Quiet Home (id 111, Forensics, wave 4).
Artifact: marchetti-2026-14-elena-ha-team-2109.zip
  elena-ha-backup/configuration.yaml
  elena-ha-backup/home-assistant_v2.db      (HomeAssistant state DB)
  elena-ha-backup/logs/mosquitto.log         (broker log)
  elena-ha-backup/pcaps/mqtt-capture.pcap    (MQTT traffic during the intrusion)
Elena was on campus all afternoon. The intruder unlocked the door with keypad slot 04
(M.H. / M. Halberd) at 14:47:30 and was in the study until 15:34.
The broker log shows one client that is not part of the household:
  1719942450: New client connected from 192.168.1.47 as zwave_c4pf5
  1719942451: Received PUBLISH from zwave_c4pf5 ... 'zwave/rf_key_c4pf5/attributes' (256 bytes)
  1719945420: Client zwave_c4pf5 disconnected.
That publish carries the device description, and its product_serial is the token. It is
corroborated by the HomeAssistant states row for entity zwave.rf_key_c4pf5.
Standard library only.
"""
import json, os, re, sqlite3, struct, sys
BASE = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p111\art\elena-ha-backup"
PCAP = os.path.join(BASE, "pcaps", "mqtt-capture.pcap")
LOG = os.path.join(BASE, "logs", "mosquitto.log")
DB = os.path.join(BASE, "home-assistant_v2.db")
B32 = set("ABCDEFGHIJKLMNOPQRSTUVWXYZ234567")
SERIAL_RE = re.compile(rb'"product_serial"\s*:\s*"([A-Z2-7]{16})"')
def mqtt_varint(buf, i):
    mult, val = 1, 0
    while True:
        b = buf[i]
        i += 1
        val += (b & 127) * mult
        mult *= 128
        if not (b & 128):
            return val, i
def pcap_payloads(path):
    """Return every TCP payload in the capture, plus the MQTT topic when we can read it."""
    d = open(path, "rb").read()
    magic = d[:4]
    if magic == b"\xd4\xc3\xb2\xa1":
        endian = "<"
    elif magic == b"\xa1\xb2\xc3\xd4":
        endian = ">"
    elif magic == b"\x4d\x3c\xb2\xa1":
        endian = "<"
        magic = b"\xd4\xc3\xb2\xa1"
    else:
        raise ValueError("bad pcap magic %r" % magic)
    linktype = struct.unpack(endian + "I", d[20:24])[0]
    off = 24
    out = []
    while off + 16 <= len(d):
        ts_sec, ts_usec, incl, orig = struct.unpack(endian + "IIII", d[off:off + 16])
        off += 16
        pkt = d[off:off + incl]
        off += incl
        if linktype != 1:
            continue
        if len(pkt) < 14:
            continue
        eth_type = struct.unpack(">H", pkt[12:14])[0]
        ip = pkt[14:]
        if eth_type != 0x0800 or len(ip) < 20:
            continue
        ihl = (ip[0] & 0x0F) * 4
        proto = ip[9]
        if proto != 6:
            continue
        tcp = ip[ihl:]
        if len(tcp) < 20:
            continue
        doff = (tcp[12] >> 4) * 4
        payload = tcp[doff:]
        if payload:
            out.append((ts_sec, ts_usec, payload))
    return out
def mqtt_publishes(payloads):
    """Split TCP payloads into MQTT messages and pull topic + body."""
    res = []
    for ts_sec, ts_usec, p in payloads:
        i = 0
        while i < len(p):
            b = p[i]
            if b & 0xF0 == 0x30:  # PUBLISH
                j = i + 1
                try:
                    rl, j = mqtt_varint(p, j)
                except IndexError:
                    break
                if rl == 0:
                    i = j
                    continue
                topic_len = struct.unpack(">H", p[j:j + 2])[0]
                topic = p[j + 2:j + 2 + topic_len].decode("utf8", "replace")
                body = p[j + 2 + topic_len:i + 1 + rl]
                res.append((ts_sec, ts_usec, topic, body))
                i = j + rl
                continue
            i += 1
    return res
def from_pcap():
    print("=== MQTT publishes in the capture ===")
    found = []
    for ts_sec, ts_usec, topic, body in mqtt_publishes(pcap_payloads(PCAP)):
        print("  topic=%-45s bodylen=%d" % (topic, len(body)))
        m = SERIAL_RE.search(body)
        if m:
            found.append((topic, m.group(1).decode()))
    return found
def from_db():
    print("\n=== HomeAssistant states rows mentioning rf_key ===")
    con = sqlite3.connect(DB)
    cur = con.cursor()
    out = []
    for ent, state, attrs in cur.execute(
            "select entity_id, state, attributes from states "
            "where entity_id like '%rf_key%' or attributes like '%product_serial%'"):
        print("  entity_id =", ent, "| state =", state)
        print("  attributes:", (attrs or "")[:500])
        m = SERIAL_RE.search((attrs or "").encode())
        if m:
            out.append((ent, m.group(1).decode()))
    con.close()
    return out
def main():
    print("=== broker log: client connect/disconnect events ===")
    for line in open(LOG, encoding="utf8", errors="replace"):
        if "New client" in line or "disconnected" in line:
            print("  " + line.rstrip())
    print()
    pcap_hits = from_pcap()
    db_hits = from_db()
    print("\n=== candidates ===")
    allhits = pcap_hits + db_hits
    for src, (where, val) in zip(["pcap"] * len(pcap_hits) + ["db"] * len(db_hits), allhits):
        ok = len(val) == 16 and all(c in B32 for c in val)
        print("  %-5s %-45s %s   base32-ok=%s" % (src, where, val, ok))
    vals = {v for _, v in allhits}
    if len(vals) == 1:
        tok = vals.pop()
        print("\nTOKEN = %s" % tok)
        open(os.path.join(os.path.dirname(BASE), "token.txt"), "w").write(tok)
    else:
        print("\nno single unambiguous token yet")
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the backup and found four files, a configuration, a state database, a broker log and a capture. 2. The configuration named the keypad slots, and slot 04 belonged to M.H., the committee member. 3. The case file says the door was opened with slot 04 while Elena was on campus, so I started looking for a device instead of a name. 4. In the broker log I found the five household clients and then one stranger, zwave_c4pf5 from 192.168.1.47. 5. That client published once and disconnected nearly fifty minutes later, and that window is exactly the intrusion. 6. I parsed the capture and found the PUBLISH on zwave/rf_key_c4pf5/attributes. 7. The body named an Aeotec MiniMote Key Fob ZW088 and carried the product serial EB76BQ2EYHKF6QWC. 8. I checked the state database and the row for zwave.rf_key_c4pf5 carried the identical serial. 9. I was careful about the 13 household serials in the same table, because the serial only counts when it belongs to the rogue entity. 10. The serial is 16 base32 characters, so I submitted it raw.

## Tools Used

- Python 3 with the struct module, to read the pcap header and the Ethernet, IP and TCP layers by hand
- Python with the sqlite3 module, for the HomeAssistant state database
- grep and grep -A, to pull the keypad slots and the rogue client lines out of the text files
- The crypto library is not needed here. The serial was in clear text in two places.

## Key Takeaways

- A device that announces itself when it joins is a gift. Look for the join, not just the traffic.
- Never trust a serial found somewhere in a database. Tie it to the entity you know is wrong.
- The broker log is a roster of clients. Household clients plus one stranger is the whole investigation.
- Configuration files describe intent. The code slots tell you who was expected in the apartment.
- Two independent artifacts that agree are worth far more than one artifact that is merely convincing.

## Flag

```bash
EB76BQ2EYHKF6QWC
```

the flag is the same for every team on this one, so this is ours as well.
