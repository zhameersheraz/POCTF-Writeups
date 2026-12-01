# Against the Clock - POCTF Writeup

**Challenge:** Against the Clock  
**Category:** Reverse Engineering  
**Wave:** 8  
**Points:** 145  
**Flag:** `POCTF{118.2109.AQ3YPVBQ2W4ONY4D.NWNSWKHL2QOEFGT643ABX3CPXO}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A stripped Linux x86-64 ELF, time-locked. There is no if (time == target) check to patch; the current system clock is material in the decryption key itself. Run it at the right moment and the output is your flag. Run it at any other moment and you get 56 bytes of noise with no error. Three ways in: reverse the binary, reconstruct the target epoch, replay the KDF in Python; or run it with faketime '@<epoch>” ./clock; or attach a debugger and read the derived key out of memory at the right breakpoint.

```bash
A stripped x86-64 Linux ELF called clock. Run it at the wrong moment and you get 59
```

bytes of noise with no error message at all. The system clock is not a check that you can patch, it is the key.

## Hints

(None used)

## Background Knowledge

Before jumping in, here are the ideas behind this challenge.

- Time locked binary: the clock is the key, there is no equality check to patch
- Anti-debugger timing branch (t ^ 0x5a17eddecade5a17 when the run takes 2 seconds or more)
- Counter mode SHA-256 as a stream cipher
- Known plaintext recovery of a 32 bit epoch (the POCTF{ prefix)
![Against the Clock](assets/against-the-clock/figure-1.png)

## Solution

### Step 1: Check the binary

I downloaded the binary and looked at it before running it.

![Terminal session](assets/against-the-clock/session-1.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
└─$ file clock
clock: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked,
interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, stripped
```

### Step 2: Run it

It prints 59 bytes of noise with no error message at all, no matter when you run it.

![Terminal session](assets/against-the-clock/session-2.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
└─$ ./clock | xxd | head -2
00000000: 9703 bd05 e56d 970f 0f9b 6faa 15d8 0ee7  ....m.......
```

### Step 3: Disassemble and map the data

I disassembled main and mapped the data sections so I knew what each address held.

![Terminal session](assets/against-the-clock/session-3.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
└─$ objdump -d -M intel clock | grep -A6 'call.*time@plt' | head -8
10d7: call 1090 <time@plt>
10dc: xor edi,edi
10de: mov rbx,rax
10e1: call 1090 <time@plt>
```

### Step 4: Read the key derivation

```bash
The key was time(NULL) itself, with a branch that XORed it against a constant when the
run took two seconds or more. The 30 million iteration loop between the two time() calls
```

was a decoy whose result was discarded.

![Terminal session](assets/against-the-clock/session-4.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
└─$ objdump -d -M intel clock | grep -E '0x5a17eddecade5a17|movabs' | head -4
1141: movabs rsi,0x5a17eddecade5a17
114b: sub rax,rbp
114e: xor rsi,rbx
115a: cmovl rsi,rbx
```

### Step 5: Rebuild the KDF

The 20 byte input was the key, a salt and a counter, and the keystream was two SHA- 256 blocks in counter mode.

![Terminal session](assets/against-the-clock/session-5.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
└─$ readelf -S clock | grep -A1 rodata
15] .rodata  PROGBITS  0000000000002000  00002000
       0000000000000180  0000000000000000  R      0   0  4
```

### Step 6: Recover the epoch

```bash
Every flag starts with POCTF{, so the first 6 keystream bytes were known and I could
```

brute force candidate epochs with one SHA-256 each.

![Terminal session](assets/against-the-clock/session-6.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
└─$ ./sweep 0 2147483648 0 | head -1
HIT t=1393034816: POCTF{118.2109.AQ3YPVBQ2W4ONY4D.NWNSWKHL2QOEFGT643ABX3CPXO}
```

### Step 7: Decrypt

Decrypting at that epoch gave the flag. I also confirmed it by faking the clock and letting the real binary print it.

![Terminal session](assets/against-the-clock/session-7.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
└─$ LD_PRELOAD=./fake.so FAKE_TIME=1393034816 ./clock
POCTF{118.2109.AQ3YPVBQ2W4ONY4D.NWNSWKHL2QOEFGT643ABX3CPXO}
```

### Step 8: Run the solver

The solver extracts the ciphertext and the salt from the binary and replays the KDF at the recovered epoch.

![Terminal session](assets/against-the-clock/session-8.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
└─$ python3 solve_against_the_clock.py ./clock 1393034816
[+] binary        : ./clock
[+] ciphertext     : 59 bytes @ .rodata
[+] salt constant : 0x53080640
[+] epoch         : 1393034816
[+] flag          : POCTF{118.2109.AQ3YPVBQ2W4ONY4D.NWNSWKHL2QOEFGT643ABX3CPXO}
```

### Step 9: Submit

I submitted the flag.

![Terminal session](assets/against-the-clock/session-9.png)

```bash
┌──(zham㉳kali)-[~/against-the-clock]
-> 'correct' and the challenge is solved
```

![Against the Clock](assets/against-the-clock/figure-2.png)

The KDF layout, the epoch recovery and the recovered flag.

## Alternative Solve Methods

### Method 1: The Script (automated)

The same solve as a script, it runs end to end and prints the flag:

```bash
   #!/usr/bin/env python3
   """
   POCTF 2026 - "Against the Clock" (Reverse Engineering, Wave 8)
   A stripped x86-64 ELF whose *current system clock* is the decryption key.
   There is no `if (time == target)` check to patch: the epoch is mixed into the
   KDF input, so the payload only decrypts at one specific second.
   Binary layout (recovered by reversing `clock`):
     .rodata 0x2020 : 59-byte ciphertext
     .rodata 0x2060 : SHA-256 round constants K[0..63]
     .rodata 0x2160 : SHA-256 initial values H0..H7
   main() (0x10c0):
     t0 = time(NULL)                       ; rbx
     ... 30,000,000-iteration busy loop ... ; anti-analysis / anti-debug delay
     t1 = time(NULL)
     key = (t1 - t0 >= 2) ? (t0 ^ 0x5a17eddecade5a17) : t0
           ^ single-stepping in a debugger takes >= 2 s, so the debugger path
             silently derives a *wrong* key (there is no error, just noise)
   KDF input buffer (20 bytes) at [rsp+0x30]:
     [0..7]   u64 le  key
     [8..15]  u64 le  salt (0x53080640 in this build)
     [16..19] u32 le  block counter (0, 1, ...)
     keystream = SHA256(block0) || SHA256(block1)        (counter-mode SHA-256)
     plaintext = ciphertext XOR keystream                  (59 bytes)
   Epoch recovery (known-plaintext):
     every POCTF flag starts with "POCTF{", so the first 6 keystream bytes are
     known:  ks[0..5] = ct[0..5] ^ b"POCTF{".  Brute-forcing candidate epochs
     until SHA256(key||salt||0)[:6] matches recovers the unique target epoch.
   Usage:
     python3 solve_against_the_clock.py [clock_binary] [epoch]
     (with no epoch it brute-forces the full 32-bit range)
   """
   import hashlib
   import struct
   import sys
   SALT_DEFAULT = 0x53080640
   XOR_CONST = 0x5A17EDDEDECADE5A17
   FLAG_PREFIX = b"POCTF{"
   def find_ciphertext(blob: bytes) -> bytes:
       """Locate the 59-byte ciphertext in .rodata.
       Two independent anchors:
         * the SHA-256 K table (K[0] = 0x428a2f98) lives at .rodata+0x2060, and
           the ciphertext ends 5 bytes before it (.rodata+0x2020 .. 0x205a);
         * `lea rbx, [rip+disp32]` inside main() points straight at it.
       """
       # anchor 1: the RIP-relative lea that loads the ciphertext address
       i = 0
       while True:
           i = blob.find(b"\x48\x8d\x1d", i)          # lea rbx, [rip+disp32]
           if i == -1:
               break
           disp = struct.unpack_from("<i", blob, i + 3)[0]
           target = i + 7 + disp                       # file offset == vaddr here
           cand = blob[target:target + 59]
           if len(cand) == 59 and cand[:4] != b"\x00\x00\x00\x00":
               return cand
           i += 1
       # anchor 2: relative to the K table
       k_table = struct.pack("<I", 0x428A2F98)
       pos = blob.find(k_table)
       if pos == -1:
           raise SystemExit("[!] SHA-256 K table not found - wrong binary?")
       return blob[pos - 64:pos - 5]
   def find_salt(blob: bytes) -> int:
       """Recover the 8-byte salt constant: `mov QWORD PTR [rsp+0x38], imm64`."""
       pattern = b"\x48\xc7\x44\x24\x38"          # mov QWORD PTR [rsp+0x38], imm32
       pos = blob.find(pattern)
       if pos != -1:
           return struct.unpack_from("<I", blob, pos + len(pattern))[0]
       pattern = b"\x48\xc7\x44\x24\x38" + b"\x00"  # imm32 sign-extended form
       pos = blob.find(pattern)
       if pos != -1:
           return struct.unpack_from("<i", blob, pos + len(pattern))[0] & 0xFFFFFFFFFFFFFFFF
       return SALT_DEFAULT
   def keystream(epoch: int, salt: int, slow_path: bool = False) -> bytes:
       key = (epoch ^ XOR_CONST) & 0xFFFFFFFFFFFFFFFF if slow_path else epoch
       out = b""
       for counter in range(2):                       # 2 x 32 bytes >= 59
           out += hashlib.sha256(struct.pack("<QQI", key, salt, counter)).digest()
       return out
   def decrypt(epoch: int, ct: bytes, salt: int, slow_path: bool = False) -> bytes:
       ks = keystream(epoch, salt, slow_path)
       return bytes(a ^ b for a, b in zip(ct, ks))
   def brute_force(ct: bytes, salt: int, lo: int = 0, hi: int = 2 ** 31):
       """Recover the target epoch using the known 'POCTF{' plaintext prefix."""
       want = bytes(a ^ b for a, b in zip(ct[:6], FLAG_PREFIX))
       for epoch in range(lo, hi):
           key = struct.pack("<Q", epoch)
           d = hashlib.sha256(key + struct.pack("<Q", salt) + struct.pack("<I", 0)).digest()
           if d[:6] == want:
               pt = decrypt(epoch, ct, salt)
               if pt.startswith(FLAG_PREFIX):
                   return epoch, pt
       return None, None
   def main() -> None:
       path = sys.argv[1] if len(sys.argv) > 1 else "/workspace/work/clock/clock"
       blob = open(path, "rb").read()
       ct = find_ciphertext(blob)
       salt = find_salt(blob)
       print(f"[+] binary        : {path}")
       print(f"[+] ciphertext     : {len(ct)} bytes @ .rodata")
       print(f"[+] salt constant : 0x{salt:08x}")
       epoch = None
       pt = None
       if len(sys.argv) > 2:
           epoch = int(sys.argv[2])
           pt = decrypt(epoch, ct, salt)
           print(f"[+] epoch         : {epoch}")
       else:
           print("[+] brute-forcing the epoch (known-plaintext 'POCTF{') ...")
           epoch, pt = brute_force(ct, salt)
           if epoch is None:
               print("[-] no epoch found")
               return
           print(f"[+] epoch         : {epoch}")
       print(f"[+] flag          : {pt.decode('ascii', errors='replace')}")
   if __name__ == "__main__":
       main()
Run it with: python3 solve_against_the_clock.py
```

## What Happened Internally

Here is the step by step timeline of how the flag came out:

- 1. I downloaded the binary and looked at it before running it.
- 2. It prints 59 bytes of noise with no error message at all, no matter when you run it.
- 3. I disassembled main and mapped the data sections so I knew what each address held.
- 
```bash
4. The key was time(NULL) itself, with a branch that XORed it against a constant when
```

the run took two seconds or more. The 30 million iteration loop between the two

```bash
time() calls was a decoy whose result was discarded.
```

- 5. The 20 byte input was the key, a salt and a counter, and the keystream was two SHA-256 blocks in counter mode.
- 
```bash
6. Every flag starts with POCTF{, so the first 6 keystream bytes were known and I
```

could brute force candidate epochs with one SHA-256 each.

- 7. Decrypting at that epoch gave the flag. I also confirmed it by faking the clock and letting the real binary print it.
- 8. The solver extracts the ciphertext and the salt from the binary and replays the KDF at the recovered epoch.
- 9. I submitted the flag.

## Tools Used

- objdump and readelf for the disassembly and the section map
- gcc for the epoch sweeper and the LD_PRELOAD time shim
- Python 3 (hashlib, struct) for the offline replay
- gdb (optional, read only) to watch the derived key

## Key Takeaways

- When a binary reads the clock, assume the clock is the key, not a comparison to patch.
- A debug delay that changes the key derivation is a trap. The debugger path must fail loudly.
- Known plaintext turns a key search into one hash per candidate.

## Flag

```bash
POCTF{118.2109.AQ3YPVBQ2W4ONY4D.NWNSWKHL2QOEFGT643ABX3CPXO}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
