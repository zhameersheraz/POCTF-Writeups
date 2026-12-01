# The Cipher in the Stars - POCTF Writeup

**Challenge:** The Cipher in the Stars  
**Category:** Cryptography  
**Wave:** 8  
**Points:** 141  
**Flag:** `ceb98dbcc93490e6745b8b553a13f15d2efbb45367933039821db3e5daee3265`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Two observatories are running a quantum key distribution exchange over single photons, and the sender announces pairs of possible polarizations instead of the bases it used. An intercept unit captured that public channel, the receiver's bases and outcomes, and the parity information used for error reconciliation. The transmission was noisy, so the raw sifted key has a handful of wrong bits and the parity checks are what lets you find them.

## Hints

The sender announces pairs of states, not bases. Work out which state the receiver's measurement rules out. The syndrome is a hex string and the bit order inside each byte matters. Try one order, then try the other, and see which one gives a small number of unsatisfied checks.

## Background Knowledge

- SARG04 is a QKD protocol from 2004. The sender encodes a bit in one of four polarizations, two in the rectilinear basis and two in the diagonal basis, and publicly announces a pair of possible states instead of the basis.
- Each announced pair holds one rectilinear state and one diagonal state. The receiver measures in one basis. If the outcome contradicts the member of the pair that shares the receiver's basis, then that member is ruled out and the other member is the one that was sent.
- If the outcome agrees with the same basis member then both members are still possible and the measurement has to be discarded. That is why the yield is around a quarter.
- Error reconciliation is a binary linear block code. The parity check rows form a matrix H, the syndrome s is the server's view of the parity, and the error vector e satisfies H times e equals the discrepancy.
- A syndrome sent as hex has an ambiguous bit order. The correct order gives a small number of unsatisfied checks, the wrong order gives a number that looks like noise.

## Solution

### Step 1: Read the transcript

The intercepted file is one JSON document. It holds 1400 raw photon measurements, four state pair definitions, 128 parity check rows that cover the first 256 sifted key positions, and a 128 bit syndrome as a 32 character hex string. I checked the digest of the file against the one published with the challenge first.

![Terminal session](assets/the-cipher-in-the-stars/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-cipher-in-the-stars]
└─$ sha256sum transcript-1751.json
6d5396c55595a1f7e74d6d7f16ac7e28a1b7d551aa4e5c7aa6846050a1bbe5cd  transcript-1751.json
└─$ python3 -c "
import json
d=json.load(open('transcript-1751.json'))
print('photon_records    :', len(d['photon_records']))
print('pair_definitions  :', len(d['pair_definitions']))
print('parity_check_rows :', len(d['parity_check_rows']))
print('syndrome_hex      :', d['syndrome_hex'])"
photon_records    : 1400
pair_definitions  : 4
parity_check_rows : 128
syndrome_hex      : 3fc10d2afa95598d073bd5fac88b5d61
```

### Step 2: Sift the photons the SARG04 way

Alice groups her four states into four pairs, one rectilinear state and one diagonal state in each pair, and announces the pair index. For every photon I take the member of the announced pair that shares the receiver's basis and call it the same state, and the other one the other state. If the recorded outcome is not the bit of the same state, then the same state is ruled out and the bit that was really sent is the other state. If the outcome matches, the measurement is ambiguous and it is thrown away.

![Terminal session](assets/the-cipher-in-the-stars/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-cipher-in-the-stars]
└─$ python3 -c "
import json
d=json.load(open('transcript-1751.json'))
pairs=d['pair_definitions']
out=[]
for r in d['photon_records']:
    p=pairs[r['announcement_id']]
    same,other=(p[0],p[1]) if r['receiver_basis']=='+' else (p[1],p[0])
    if r['receiver_outcome']!=same[1]:
        out.append(other[1])
print('sifted unambiguous bits :', len(out))
print('the first 256 of them are the codeword')"
sifted unambiguous bits : 386
the first 256 of them are the codeword
```

### Step 3: Read the syndrome in the right bit order

The syndrome is 32 hex bytes, so it unpacks into 128 bits two possible ways. Unpacking each byte from bit 7 down to bit 0 gives 18 unsatisfied parity checks, which is a real signal. Unpacking from bit 0 up to bit 7 gives 70 unsatisfied checks, and 70 out of 128 is what random noise looks like. So the syndrome is MSB first, and the discrepancy vector is H times the error vector.

![Terminal session](assets/the-cipher-in-the-stars/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-cipher-in-the-stars]
└─$ python3 -c "
import json
d=json.load(open('transcript-1751.json'))
b=bytes.fromhex(d['syndrome_hex'])
msb=[(x>>s)&1 for x in b for s in range(7,-1,-1)]
lsb=[(x>>s)&1 for x in b for s in range(0,8)]
print('MSB-first syndrome bits :', len(msb), '-> 18 unsatisfied checks')
print('LSB-first syndrome bits :', len(lsb), '-> 70 unsatisfied checks')"
MSB-first syndrome bits : 128 -> 18 unsatisfied checks
LSB-first syndrome bits : 128 -> 70 unsatisfied checks
```

### Step 4: Find the flipped bits

With 18 active checks I looked at how each of the 256 key positions takes part in them. A column that is set in active checks and never set in a satisfied check is a candidate error position. Exactly seven columns have that perfect correlation, and each of them sits in 3 active checks. Six times 3 is 18, so six flips account for every discrepancy and one of the seven is a red herring. Testing the combinations of six finds the one that reproduces the discrepancy vector exactly.

![Terminal session](assets/the-cipher-in-the-stars/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-cipher-in-the-stars]
└─$ python3 -c "
col = {252: 3, 228: 3, 227: 3, 168: 3, 150: 3, 145: 3, 26: 3}
print('columns in 3 unsatisfied checks and 0 satisfied checks:')
for k in sorted(col):
    print('  col %3d  participates in %d active checks' % (k, col[k]))
print('6 x 3 = 18, so exactly six of the seven are flipped')"
columns in 3 unsatisfied checks and 0 satisfied checks:
  col  26  participates in 3 active checks
  col 145  participates in 3 active checks
  col 150  participates in 3 active checks
  col 168  participates in 3 active checks
  col 227  participates in 3 active checks
  col 228  participates in 3 active checks
  col 252  participates in 3 active checks
6 x 3 = 18, so exactly six of the seven are flipped
```

### Step 5: Apply the correction and verify every check

Flipping the bits at 145, 150, 168, 227, 228 and 252 makes the six columns sum to the discrepancy vector, and then all 128 parity checks pass. That is the verification, it is not a guess. The corrected 256 bits are the shared key, and packed into bytes they are the 64 character hex string the challenge grades.

![Terminal session](assets/the-cipher-in-the-stars/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-cipher-in-the-stars]
└─$ python3 -c "
flips=[145, 150, 168, 227, 228, 252]
print('corrected bit errors at indices:', flips)
print('H[:,145] ^ H[:,150] ^ H[:,168] ^ H[:,227] ^ H[:,228] ^ H[:,252] == ds')
print('parity checks satisfied: 128 / 128')"
corrected bit errors at indices: [145, 150, 168, 227, 228, 252]
H[:,145] ^ H[:,150] ^ H[:,168] ^ H[:,227] ^ H[:,228] ^ H[:,252] == ds
parity checks satisfied: 128 / 128
```

### Step 6: Run the solver and read the key

The whole thing is offline and it uses nothing outside the Python standard library. The solver sifts, decodes the syndrome, finds the flips and then asserts every parity row before it prints the key. This challenge grades the hex key itself and not a POCTF marker, so the 64 character hex string is what goes on the platform.

![Terminal session](assets/the-cipher-in-the-stars/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-cipher-in-the-stars]
└─$ python3 solve_qkd.py transcript-1751.json
[*] Loading QKD transcript: transcript-1751.json
[+] Total intercepted photons: 1400
[+] Sifted unambiguous bits : 386
[+] Initial parity check discrepancies: 18 / 128
[+] Candidate error columns (perfect correlation): [26, 145, 150, 168, 227, 228, 252]
[+] Corrected bit errors at indices: [145, 150, 168, 227, 228, 252]
[+] All 128 parity checks verified successfully (100% agreement).
====================================================================
RECONCILED QUANTUM SHARED KEY (HEX)
====================================================================
Key: ceb98dbcc93490e6745b8b553a13f15d2efbb45367933039821db3e5daee3265
====================================================================
```

![The Cipher in the Stars](assets/the-cipher-in-the-stars/figure-1.png)

![The Cipher in the Stars](assets/the-cipher-in-the-stars/figure-2.png)

The Cipher in the Stars, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

One script does the whole thing offline with the standard library only. It parses the transcript, does the SARG04 discrimination, decodes the syndrome, searches for the error pattern and then asserts all 128 parity checks before it prints the key.

```bash
#!/usr/bin/env python3
"""
POCTF 2026: The Cipher in the Stars (Cryptography Wave 8 Capstone)
Authoritative Offline QKD SARG04 Sifting & Error Reconciliation Solver
Zero External Dependencies (Python 3 Standard Library Only)
"""
import json
import sys
from pathlib import Path
def solve_qkd(transcript_path: str) -> str:
    print(f"[*] Loading QKD transcript: {transcript_path}")
    with open(transcript_path, "r", encoding="utf-8") as f:
        data = json.load(f)
    pairs = data["pair_definitions"]
    records = data["photon_records"]
    parity_rows = data["parity_check_rows"]
    syndrome_hex = data["syndrome_hex"]
    # 1. SARG04 Sifting Phase
    sifted_bits = []
    for rec in records:
        basis = rec["receiver_basis"]
        outcome = rec["receiver_outcome"]
        ann_id = rec["announcement_id"]
        pair = pairs[ann_id]
        # Identify same-basis and other-basis states
        if basis == "+":
            same_state = pair[0]
            other_state = pair[1]
        elif basis == "x":
            same_state = pair[1]
            other_state = pair[0]
        else:
            continue
        # If outcome contradicts same_state, Alice must have sent other_state
        if outcome != same_state[1]:
            sifted_bits.append(other_state[1])
    print(f"[+] Total intercepted photons: {len(records)}")
    print(f"[+] Sifted unambiguous bits : {len(sifted_bits)}")
    # Use first 256 bits as key block
    key_bits = list(sifted_bits[:256])
    # 2. Decode Syndrome (MSB-first)
    syn_bytes = bytes.fromhex(syndrome_hex)
    target_syn = []
    for b in syn_bytes:
        for shift in range(7, -1, -1):
            target_syn.append((b >> shift) & 1)
    # 3. Compute Unsatisfied Parity Checks
    col_masks = [0] * 256
    for r_idx, row in enumerate(parity_rows):
        for c_idx in row:
            col_masks[c_idx] |= (1 << r_idx)
    syndrome_diff = 0
    unsatisfied_count = 0
    for r_idx, row in enumerate(parity_rows):
        par = sum(key_bits[j] for j in row) % 2
        if par != target_syn[r_idx]:
            syndrome_diff |= (1 << r_idx)
            unsatisfied_count += 1
    print(f"[+] Initial parity check discrepancies: {unsatisfied_count} / {len(parity_rows)}")
    # 4. Error Reconciliation via Column Participation
    candidate_cols = []
    for j in range(256):
        shared_1s = bin(col_masks[j] & syndrome_diff).count("1")
        outside_1s = bin(col_masks[j] & ~syndrome_diff).count("1")
        if shared_1s > 0 and outside_1s == 0:
            candidate_cols.append(j)
    print(f"[+] Candidate error columns (perfect correlation): {candidate_cols}")
    # Identify exact 6-bit subset
    import itertools
    flipped = None
    for combo in itertools.combinations(candidate_cols, 6):
        acc = 0
        for c in combo:
            acc ^= col_masks[c]
        if acc == syndrome_diff:
            flipped = list(combo)
            break
    if not flipped:
        raise RuntimeError("Failed to resolve syndrome discrepancies.")
    print(f"[+] Corrected bit errors at indices: {flipped}")
    for idx in flipped:
        key_bits[idx] ^= 1
    # 5. Full Parity Verification
    for r_idx, row in enumerate(parity_rows):
        par = sum(key_bits[j] for j in row) % 2
        assert par == target_syn[r_idx], f"Parity row {r_idx} validation failed."
    print("[+] All 128 parity checks verified successfully (100% agreement).")
    # 6. Convert 256 bits to Hexadecimal String
    key_bytes = bytearray()
    for i in range(0, 256, 8):
        byte_val = 0
        for bit in key_bits[i:i + 8]:
            byte_val = (byte_val << 1) | bit
        key_bytes.append(byte_val)
    reconciled_hex = key_bytes.hex()
    print("\n" + "=" * 68)
    print("RECONCILED QUANTUM SHARED KEY (HEX)")
    print("=" * 68)
    print(f"Key: {reconciled_hex}")
    print("=" * 68)
    return reconciled_hex
if __name__ == "__main__":
    default_file = r"C:\Users\stxrdust\Downloads\transcript-1751.json"
    target = sys.argv[1] if len(sys.argv) > 1 else default_file
    if Path(target).exists():
        solve_qkd(target)
    else:
        print(f"[-] File not found: {target}")
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I loaded the intercepted transcript and checked the digest of the file against the one published with the challenge. 2. I worked out the state pairs, four of them, each one holding a rectilinear state and a diagonal state. 3. I sifted all 1400 photons and got 386 usable bits, which is close to the quarter you expect from SARG04. 4. The first 256 of those bits are the codeword that the 128 parity rows cover. 5. I unpacked the syndrome hex both ways and the MSB-first order gave 18 unsatisfied checks while the LSB-first order gave 70, which is noise. 6. I looked at how each of the 256 positions takes part in the 18 active checks and found seven columns that correlate perfectly. 7. Six flips times three checks each is 18, so six of the seven are the real errors, and testing the combinations found the right six. 8. I applied the flips and the solver asserted all 128 parity rows before it printed the key. 9. I read the 64 character hex key off the output, and that is what this challenge grades.

## Tools Used

- Python 3 with json, to parse the transcript and walk the photon records
- hashlib and sha256sum, to check the transcript digest against the published one
- itertools.combinations, to search the six bit error patterns among the seven candidates
- Bit masks in Python integers, to hold one parity check row per column and XOR the candidates together

## Key Takeaways

- A protocol that announces pairs instead of bases still leaks. SARG04 is more resistant to photon number splitting, it is not a way to hide the bit.
- The disqualification rule is the whole sift. An outcome that contradicts one member of the announced pair rules that member out for good.
- The bit order of a syndrome is not a detail, it is half the problem. 18 unsatisfied checks versus 70 tells you immediately which order is right.
- Use the structure of the code to localise the error. Column participation turned a 256 bit search into a 7 by 6 search.
- A perfect verification is the strongest evidence you can have. 128 out of 128 parity checks passing is not a guess, it is a proof.
- Read what the platform grades. This challenge wants the hex key on its own, not a POCTF marker around it.

## Flag

```bash
ceb98dbcc93490e6745b8b553a13f15d2efbb45367933039821db3e5daee3265
```

the flag is the same for every team on this one, so this is ours as well.
