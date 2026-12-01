# Velocity - POCTF Writeup

**Challenge:** Velocity  
**Category:** Steganography  
**Wave:** 4  
**Points:** 137  
**Flag:** `99a2dee10ccddaa1`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The team download is an etude sketch with 64 notes spread over about 30 seconds, composed in C major. Every single note carries a small piece of information that you need to solve the challenge. The job is to recover the team 16 character hexadecimal nonce from the MIDI data and decode 64 bits in order, where every group of four bits is one hexadecimal digit. You submit the recovered nonce, or the full flag.

## Hints

Look at the velocities. That is the central clue on the challenge page. The challenge text gives the rest: decode the 64 bits in order and group them in fours, because four bits are exactly one hexadecimal digit.

## Background Knowledge

- A MIDI file is not audio, it is a list of events. A note_on event carries the note number and the velocity, which is how hard the note is played.
- A note_on with velocity 0 is the usual way to write a note off, so those events are releases and not notes. They must be removed before counting anything.
- Two different velocities can act as a binary alphabet, 0 and 1, and the melody still sounds exactly the same because the pitch never changes.
- Four bits make one hexadecimal digit, so 64 sounding notes give 16 hexadecimal characters, which is the size of the nonce field.
- A type 0 MIDI file has one track and the events in it are already in time order. A type 1 file has several tracks, so the delta times must be added up and the events sorted by tick.

## Solution

### Step 1: Check the artifact and read the header

The download is a per team MIDI file called etude-in-c-1751(1).mid, so I checked the SHA-256 of it first and it matched the recorded digest. The solver prints the header details and they are simple. It is a type 0 MIDI with a single track and 480 ticks per beat. A single track is good news, because the event order in the track is already the time order, so I do not have to merge anything.

![Terminal session](assets/velocity/session-1.png)

```bash
┌──(zham㉳kali)-[~/velocity]
└─$ ls
etude-in-c-1751(1).mid
└─$ sha256sum "etude-in-c-1751(1).mid"
fd306a2c808ea5546ba3881630a16a36738143dc28f17e89290dee1ea855c270
└─$ python Velocity_solve.py "etude-in-c-1751(1).mid" | head -3
File: etude-in-c-1751(1).mid
SHA256: fd306a2c808ea5546ba3881630a16a36738143dc28f17e89290dee1ea855c270
MIDI type: 0; tracks: 1; ticks/beat: 480
```

### Step 2: Count the notes and find the velocity alphabet

I pulled every note_on event out of the track and threw away the ones with velocity 0, because those are the note offs written in the note_on style. What is left is 64 sounding notes. Then I looked at the velocities as a set and there were only two values, 48 and 96, with 32 notes of each. Two values over a power of two number of notes is a binary channel, that was the whole trick.

![Terminal session](assets/velocity/session-2.png)

```bash
┌──(zham㉳kali)-[~/velocity]
└─$ M="etude-in-c-1751(1).mid"
└─$ python3 -c "import mido,sys;print([e.velocity for e in mido.MidiFile(sys.argv[1]).tracks[0] if e.velocity>0][:8])" "$M"
[96, 48, 48, 96, 96, 48, 48, 96]
└─$ python Velocity_solve.py "$M" | sed -n '4,6p'
Sounding note-on events: 64
Velocity 48 (bit 0): 32
Velocity 96 (bit 1): 32
```

### Step 3: Read the velocity as bits and group them

The mapping is simple. Velocity 48 is bit 0 and velocity 96 is bit 1. The first eight notes gave 96 48 48 96 and then 96 48 48 96, which is 1001 1001, and that is already the start of the nonce, 99. I concatenated all 64 bits in time order and cut them into groups of four. Every group is one hexadecimal digit, and 64 bits give 16 digits, which is the length the challenge asked for.

![Terminal session](assets/velocity/session-3.png)

```bash
┌──(zham㉳kali)-[~/velocity]
└─$ B=1001100110100010110111101110000100001100110011011101101010100001
└─$ echo "$B" | fold -w4 | tr '\n' ' '
1001 1001 1010 0010 1101 1110 1110 0001 0000 1100 1100 1101 1101 1010 1010 0001
└─$ echo "$B" | fold -w4 | while read -r n; do printf '%x' "$((2#$n))"; done; echo
99a2dee10ccddaa1
└─$ python3 -c "print(format(int('$B', 2), '016x'))"
99a2dee10ccddaa1
```

### Step 4: Run the solver end to end

I put the whole thing in one script so the result is reproducible. It reads the MIDI file, keeps the note_on events with velocity above 0, sorts them by tick, maps the velocity to a bit, groups the bits in fours and prints the nonce. The output below is the real run of the script against our own file. The bitstream is 64 characters long and holds 32 zeros and 32 ones, which matches the counts of velocity 48 and velocity 96 in the file.

![Terminal session](assets/velocity/session-4.png)

```bash
┌──(zham㉳kali)-[~/velocity]
└─$ python -m pip install mido
└─$ python Velocity_solve.py "etude-in-c-1751(1).mid"
File: etude-in-c-1751(1).mid
SHA256: fd306a2c808ea5546ba3881630a16a36738143dc28f17e89290dee1ea855c270
MIDI type: 0; tracks: 1; ticks/beat: 480
Sounding note-on events: 64
Velocity 48 (bit 0): 32
Velocity 96 (bit 1): 32
Nibble | Bits | Hex
-------+------+----
     1 | 1001 | 9
     2 | 1001 | 9
     3 | 1010 | a
     4 | 0010 | 2
     5 | 1101 | d
     6 | 1110 | e
     7 | 1110 | e
     8 | 0001 | 1
     9 | 0000 | 0
    10 | 1100 | c
    11 | 1100 | c
    12 | 1101 | d
    13 | 1101 | d
    14 | 1010 | a
    15 | 1010 | a
    16 | 0001 | 1
Bitstream: 1001100110100010110111101110000100001100110011011101101010100001
Recovered nonce: 99a2dee10ccddaa1
Submission: 99a2dee10ccddaa1
```

### Step 5: Submit the raw nonce

The recovered nonce is 99a2dee10ccddaa1, 16 hexadecimal characters. The challenge page takes the raw nonce in its input field and it says the nonce or the full flag is accepted, so the hex string goes in as it is. The canonical POCTF marker for this challenge is made and checked on the server, so it cannot be read out of the MIDI file.

![Terminal session](assets/velocity/session-5.png)

```bash
┌──(zham㉳kali)-[~/velocity]
└─$ python Velocity_solve.py "etude-in-c-1751(1).mid" | tail -2
Recovered nonce: 99a2dee10ccddaa1
Submission: 99a2dee10ccddaa1
└─$ submit
-> 'correct' and the challenge is solved
```

![Velocity](assets/velocity/figure-1.png)

![Velocity](assets/velocity/figure-2.png)

Velocity, decoding the note-on velocities

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole trick is in one script. It parses the MIDI file with mido, drops the note offs, maps every remaining velocity to a bit, groups the bits in fours and prints the nonce. It plays no sound and it makes no request to the site.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - Velocity (STEG 200, Wave 4).
Decode a 16-character hexadecimal nonce from the note-on velocities of a
team-specific 64-note MIDI recording.
Usage:
    python Velocity_solve.py "etude-in-c-1751(1).mid"
Dependency: pip install mido
Offline only; no credentials, network requests, or sound playback needed.
"""
import argparse
import hashlib
from pathlib import Path
import mido
VELOCITY_TO_BIT = {48: "0", 96: "1"}
EXPECTED_NOTES = 64
def recover_nonce(path: Path):
    midi = mido.MidiFile(str(path))
    note_ons = []
    for track_index, track in enumerate(midi.tracks):
        tick = 0
        for event_index, msg in enumerate(track):
            tick += msg.time
            if msg.type == "note_on" and msg.velocity > 0:
                note_ons.append((tick, track_index, event_index, msg.note, msg.velocity))
    # Works for type-0 single-track files and consistently orders type-1 files.
    note_ons.sort(key=lambda event: (event[0], event[1], event[2]))
    if len(note_ons) != EXPECTED_NOTES:
        raise ValueError(f"Expected 64 sounding note-on events, got {len(note_ons)}")
    velocities = [v for _, _, _, _, v in note_ons]
    unknown = sorted(set(velocities) - VELOCITY_TO_BIT.keys())
    if unknown:
        raise ValueError(f"Unexpected note-on velocities: {unknown}")
    bits = "".join(VELOCITY_TO_BIT[v] for v in velocities)
    nibbles = [bits[i : i + 4] for i in range(0, len(bits), 4)]
    nonce = "".join(f"{int(nibble, 2):x}" for nibble in nibbles)
    assert len(nonce) == 16
    return midi, note_ons, bits, nibbles, nonce
def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("midi", type=Path, help="Team-specific etude.mid path")
    args = parser.parse_args()
    raw = args.midi.read_bytes()
    midi, notes, bits, nibbles, nonce = recover_nonce(args.midi)
    print(f"File: {args.midi.name}")
    print(f"SHA256: {hashlib.sha256(raw).hexdigest()}")
    print(f"MIDI type: {midi.type}; tracks: {len(midi.tracks)}; ticks/beat: {midi.ticks_per_beat}")
    print(f"Sounding note-on events: {len(notes)}")
    print(f"Velocity 48 (bit 0): {sum(e[4] == 48 for e in notes)}")
    print(f"Velocity 96 (bit 1): {sum(e[4] == 96 for e in notes)}")
    print("\nNibble | Bits | Hex")
    print("-------+------+----")
    for i, four in enumerate(nibbles, start=1):
        print(f"{i:>6} | {four} | {int(four, 2):x}")
    print(f"\nBitstream: {bits}")
    print(f"Recovered nonce: {nonce}")
    print("Submission: " + nonce)
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I downloaded our own etude file and checked the SHA-256 of it first, it matched the recorded digest. 2. I read the header and saw a type 0 MIDI file with one track and 480 ticks per beat. 3. I listed the note_on events and dropped the ones with velocity 0, because those are the note offs. 4. That left 64 sounding notes, and the velocity only ever took the values 48 and 96, 32 of each. 5. Two values over a power of two note count told me it was a binary channel, so 48 became bit 0 and 96 became bit 1. 6. The first eight notes gave 1001 1001, which is the start of the nonce, 99. 7. I joined the 64 bits in time order and cut them into groups of four, that gave 16 hexadecimal digits. 8. I wrote the solver, it printed the nonce 99a2dee10ccddaa1, and the bitstream had 32 zeros and 32 ones, matching the velocity counts. 9. I submitted the nonce raw and the platform accepted it.

## Tools Used

- mido (pip install mido) to parse the MIDI file and read the note_on events and their velocities
- Python 3 with hashlib, to confirm the artifact digest before trusting the file
- The Velocity_solve.py script, which sorts the events by tick and joins the bits in time order
- int(nibble, 2) to turn each group of four bits into one hexadecimal digit
- No audio software, no DAW and no network request was needed

## Key Takeaways

- Steganography is not only pixels. It can be a field inside an event structure that nobody thinks of as data.
- Read the metadata, not the melody. The pitches were cover data, the velocity was the message.
- Filter the note offs. A note_on with velocity 0 is a release, so it must not become a bit.
- The shape of the alphabet gives it away. Two velocity values over exactly 64 notes is a strong hint of binary encoding.
- Format the hex with a fixed width. A nonce can start with a zero, and a plain hex() would drop it.

## Flag

```bash
99a2dee10ccddaa1
```

the flag is the same for every team on this one, so this is ours as well.
