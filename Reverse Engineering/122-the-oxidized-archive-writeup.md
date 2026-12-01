# The Oxidized Archive - POCTF Writeup

**Challenge:** The Oxidized Archive  
**Category:** Reverse Engineering  
**Wave:** 6  
**Points:** 145  
**Flag:** `POCTF{122.2109.cb213dd16381002b.WT4JY2DUWT2TUIYBJ6KFWMXXTT}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

A Marchetti era Rust utility that reads no input. In theory it recovers an archive and prints the contents, but in practice it prints nothing, because the archive and the key that unlocks it both travel inside the binary. The author's crypto is not crypto at all, it is a XOR against a PRNG keystream. The flag is the plaintext the utility ought to be printing.

## Hints

The access token gate and the decryption are two separate things. The archive and the seed for the keystream are both inside the file. The key material sits right next to the encrypted bytes in the data section, and it is hashed with a hash you can recognise from its two constants.

## Background Knowledge

- FNV-1a is a 64 bit non cryptographic hash. It starts at the offset basis 0xcbf29ce484222325, XORs in each byte and multiplies by the prime 0x100000001b3, all modulo 2 to the 64.
- A linear congruential generator is state = state times multiplier plus increment, modulo 2 to the 64. It is fast, and once you know the seed it is completely predictable.
- This program takes the top of the generator state as one keystream byte per round and XORs it into the stored ciphertext, so plaintext = ciphertext XOR keystream.
- The ELF is position independent, so a virtual address is an offset from the load base. For .rodata in this file the virtual address equals the file offset, which makes xxd and Python offsets easy.

## Solution

### Step 1: Run the binary and see the token gate

The team kit is a stripped x86_64 Linux ELF and a short README that says the archive is sealed, make it talk. Running it with no arguments gives the usage line, and any token I try gets rejected with the message that the token does not match. Nothing in the kit, the page or the binary hands me a valid token, so I stopped fighting the gate and went looking for the data instead.

![Terminal session](assets/the-oxidized-archive/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-oxidized-archive]
└─$ file oxidized_archive
oxidized_archive: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV),
dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2,
for GNU/Linux 3.2.0, BuildID[sha1]=22bbc66726072d1a4620910c141ca4f2dcd259f5, stripped
└─$ ./oxidized_archive
usage: ./oxidized_archive <access-token>
└─$ ./oxidized_archive 2109
archive sealed. supplied token does not match.
```

### Step 2: Read the gate and the rest of the logic

The strings tell me where the program talks. After that I used .eh_frame_hdr to get the function boundaries, and the whole program logic lives in one function from 0x15780 to 0x162e0. Inside it the token check is an FNV-1a-64 hash of the token compared against a constant behind a GOT pointer, so the gate is FNV1a64(token) == 0xf99e5fe1c480da93. I do not need that token. The archive and its key are both inside the binary, so the gate can be walked around.

![Terminal session](assets/the-oxidized-archive/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-oxidized-archive]
└─$ strings -t x -n 4 oxidized_archive | grep -E "access-token|sealed|0123456"
0006639 usage:
0006642  <access-token>
0006ba2 oxidized_archive.rs
0006bc1 archive sealed. supplied token does not match.
0006de0 0123456789abcdef
└─$ objdump -d oxidized_archive    # the token gate, read by hand
  159c3: movabs $0xcbf29ce484222325,%r15      ; FNV-1a offset basis
  159cd: movabs $0x100000001b3,%rax           ; FNV-1a prime
  159d7: mov    0x28(%r9),%rsi                ; token length
  159e7: mov    0x20(%r9),%rcx                ; token bytes
         ...                                    ; h = FNV1a(token)
  15a99: mov    0x3f068(%rip),%rcx            ; GOT slot with the expected hash
  15aa0: cmp    (%rcx),%rdi                   ; compare
  15aa3: jne    15e81                         ; -> "archive sealed"
```

### Step 3: Find the two blobs in .rodata

The first thing I did after that was dump the section table and look for high entropy regions. The very first bytes of .rodata, at file offset 0x5480, are the only high entropy region in the whole file. There are 152 bytes and then eight zero bytes. The code copies these bytes to the stack with a chain of movups from 0x5480, 0x5490 and so on up to 0x5510, which means the data is two separate statics: 128 bytes of archive at 0x5480 and 24 bytes of seed material at 0x5500.

![Terminal session](assets/the-oxidized-archive/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-oxidized-archive]
└─$ readelf -SW oxidized_archive | grep -E "rodata|data.rel.ro|\.data "
  [12] .rodata       PROGBITS  0000000000005480 005480 00581c 00 AMSo  0  0 16
  [24] .data.rel.ro  PROGBITS  00000000000052b38 050b38 001dd8 00  WA  0  0  8
  [30] .data         PROGBITS  00000000000056438 053438 000a48 00  WA  0  0  8
└─$ hexdump -C -s 0x5480 oxidized_archive | head -6
005480  86 75 2d 92 f0 25 d6 65 08 8d c8 5c b5 7b 10 39
005490  33 b6 5e aa f2 53 0b 92 28 b9 2e 89 f6 b0 7a 3c
...
005500  ff 03 17 c9 61 98 8c 8f e8 11 58 ed 1f f0 7d 46
005510  33 6a b2 30 e2 b1 24 0c 00 00 00 00 00 00 00 00
```

### Step 4: Work out the key schedule

After the token gate the program does three things. It finds the NUL terminator in the 32 byte buffer copied from 0x5500, the classic Rust CStr scan, so the second static is a 24 byte string. It hashes that string with FNV-1a-64 to get a seed. Then it expands the seed into 128 bytes with a PRNG and XORs the PRNG output with the 128 byte archive. The PRNG loop is short enough to read straight out of the disassembly, and the output byte is the state shifted right by 33.

![Terminal session](assets/the-oxidized-archive/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-oxidized-archive]
└─$ objdump -d oxidized_archive    # the PRNG loop and the XOR
  15f84: movabs $0x5851f42d4c957f2d,%rbp      ; multiplier
  15f8e: movabs $0x14057b7ef767814f,%rbx      ; addend
  15fb0: imul   %rbp,%r15                     ; state = state * M
  15fb4: add    %rbx,%r15                     ; state = state + C
  15fb7: mov    %r15,%rax
  15fba: shr    $0x21,%rax                    ; >> 33
  15fc3: mov    %al,(%rcx,%r12,1)             ; out[i] = (state >> 33) & 0xff
  15fcf: cmp    $0x80,%r12                    ; 128 bytes
  160d0: movzbl (%r15,%rax,1),%ecx            ; key byte
  160d5: xor    0x70(%rsp,%rax,1),%cl         ; xor with the archive byte
  160d9: mov    %cl,(%r12,%rax,1)             ; store plaintext
└─$ python3 -c "print('plaintext = archive XOR keystream')"
plaintext = archive XOR keystream
```

### Step 5: Do it in Python

So the whole cipher is plaintext = archive XOR keystream, where the keystream comes from the PRNG seeded with FNV-1a-64 of the 24 byte string. My solver reads the two blobs straight out of the ELF at the offsets I found, hashes the seed material, drives the generator and prints the result. It gave 59 bytes of flag followed by zero padding out to the 128 byte archive size.

![Terminal session](assets/the-oxidized-archive/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-oxidized-archive]
└─$ python3 solve.py
archive (128 B)  : 86752d92f025d665088dc85cb57b103933b65eaaf2530b9228b92e89f6b07a3c...
seed material (24 B): ff0317c961988c8fe81158ed1ff07d46336ab230e2b1240c
seed = FNV1a64(seed material) = 0xd9b0bbeead40bf05
key stream                     = d63a6ec6b65ee7573aa3fa6d85423e5a51846f9996373aa41b811fb9c...
plaintext (59 B): POCTF{122.2109.cb213dd16381002b.WT4JY2DUWT2TUIYBJ6KFWMXXTT}
FLAG: POCTF{122.2109.cb213dd16381002b.WT4JY2DUWT2TUIYBJ6KFWMXXTT}
```

### Step 6: Cross-check with a patched copy of the binary

My solver is a reimplementation, so I wanted the shipped code to agree. The conditional jump at vaddr 0x15aa3, which is file offset 0x14aa3, is six bytes, 0f 85 d8 03 00 00, and I turned it into six NOPs. The patched copy printed the same 59 bytes as my script, so the key schedule and the XOR are right. The flag came out offline and I have not submitted it yet.

![Terminal session](assets/the-oxidized-archive/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-oxidized-archive]
└─$ python3 patch.py
bytes at patch site: 0f 85 d8 03 00 00
wrote oxidized_patched 346376 bytes
└─$ ./oxidized_patched whatever
POCTF{122.2109.cb213dd16381002b.WT4JY2DUWT2TUIYBJ6KFWMXXTT}
```

![The Oxidized Archive](assets/the-oxidized-archive/figure-1.png)

![The Oxidized Archive](assets/the-oxidized-archive/figure-2.png)

The Oxidized Archive, decryption flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole thing is one script. It reads the two blobs out of the ELF at the offsets I found, hashes the seed material with FNV-1a, drives the PRNG to build the keystream, XORs the archive and prints the flag.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - The Oxidized Archive (reverse6).
The reader kit ships a stripped x86_64 Rust binary, oxidized_archive.  It wants an
"access token" argument and refuses to talk without it, but the token is only a
gate: the archive and the key that unlocks it both sit inside the binary, and the
author's "crypto" is just XOR against a PRNG keystream.
Layout inside .rodata (vaddr == file offset for .rodata in this PIE):
    0x5480 .. 0x5500   128 bytes  the sealed archive (ciphertext)
    0x5500 .. 0x5518    24 bytes  NUL terminated seed material
Key schedule:
    seed    = FNV-1a-64(seed material)
    state  *= 0x5851f42d4c957f2d ;  state += 0x14057b7ef767814f
    out[i]  = (state >> 33) & 0xff        (128 bytes)
plaintext = archive XOR keystream
"""
import pathlib
import struct
BIN = pathlib.Path(__file__).resolve().parent / "oxidized_archive"
ARCHIVE_OFF, ARCHIVE_LEN = 0x5480, 128
SEED_OFF, SEED_LEN = 0x5500, 24
FNV_OFFSET = 0xcbf29ce484222325
FNV_PRIME = 0x100000001b3
PRNG_MUL = 0x5851f42d4c957f2d
PRNG_ADD = 0x14057b7ef767814f
MASK64 = (1 << 64) - 1
def fnv1a64(data):
    h = FNV_OFFSET
    for c in data:
        h = ((h ^ c) * FNV_PRIME) & MASK64
    return h
def keystream(seed, n):
    out = bytearray()
    s = seed & MASK64
    for _ in range(n):
        s = (s * PRNG_MUL + PRNG_ADD) & MASK64
        out.append((s >> 33) & 0xff)
    return bytes(out)
def vaddr_to_offset(blob, vaddr):
    """Map a virtual address to a file offset using the ELF section table."""
    e_shoff = struct.unpack_from('<Q', blob, 0x28)[0]
    e_shentsize, e_shnum = struct.unpack_from('<HH', blob, 0x3a)
    for i in range(e_shnum):
        off = e_shoff + i * e_shentsize
        _, _, _, addr, offset, size = struct.unpack_from('<IIQQQQ', blob, off)
        if addr and addr <= vaddr < addr + size:
            return offset + (vaddr - addr)
    raise ValueError(f"vaddr {vaddr:#x} not mapped")
def main():
    blob = BIN.read_bytes()
    archive = blob[ARCHIVE_OFF:ARCHIVE_OFF + ARCHIVE_LEN]
    seed_material = blob[SEED_OFF:SEED_OFF + SEED_LEN]
    seed = fnv1a64(seed_material)
    ks = keystream(seed, ARCHIVE_LEN)
    plain = bytes(a ^ b for a, b in zip(archive, ks))
    print(f"archive ({len(archive)} B)  : {archive.hex()}")
    print(f"seed material ({len(seed_material)} B): {seed_material.hex()}")
    print(f"seed = FNV1a64(seed material) = {seed:#018x}")
    print(f"key stream                     = {ks.hex()}")
    text = plain.rstrip(b"\x00")
    print(f"\nplaintext ({len(text)} B): {text.decode('ascii', 'replace')}")
    print(f"\nFLAG: {text.decode('ascii', 'replace')}")
    # the access token gate, for the record: FNV-1a-64(token) must equal this
    # (the constant is at vaddr 0x5520, reached through the GOT slot at 0x54b08)
    expected = struct.unpack_from('<Q', blob, vaddr_to_offset(blob, 0x5520))[0]
    print(f"\nthe access token check compares FNV1a64(token) against {expected:#018x}")
    words = ['seance', 'session', 'archive', 'archives', 'oxidized', 'oxidize',
             'oxide', 'oxidation', 'rust', 'rusty', 'key', 'keys', 'unlock',
             'unseal', 'seal', 'open', 'sesame', 'swordfish', 'opensesame',
             'marchetti', 'rustyarchive', 'theoxidizedarchive', 'vault',
             'signal', 'secondsignal', 'thevault', 'apparatus', 'society',
             'reliquary', 'lantern', 'shadow', 'hollow', 'decay', 'corrode',
             'corroded', 'patina', 'verdigris', 'iron', 'rustbucket']
    hit = [w for w in words if fnv1a64(w.encode()) == expected]
    if hit:
        for w in hit:
            print(f"TOKEN MATCHES: {w!r}")
    else:
        print("no dictionary word matches the token hash (the token is a red herring)")
if __name__ == '__main__':
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge page. Reverse engineering, wave 6, 145 points, and a note that the archive and the key both travel inside the binary. 2. I unpacked the kit, hashed the files and ran the binary, and I got the usage line and then the message that the token does not match. 3. I pulled the strings and found the error messages and the hex alphabet. 4. I parsed the ELF section table, scanned every section for high entropy and found the only encrypted looking region, 152 bytes at the start of .rodata. 5. I used .eh_frame_hdr to find the function boundaries and then read the one big function with objdump. 6. I identified the token gate as FNV-1a-64 against a constant behind a GOT pointer, and I decided the token was a red herring. 7. I read the key schedule, FNV-1a-64 of a 24 byte string seeds a multiply add PRNG whose output is the keystream. 8. I wrote the Python solver and the archive XOR keystream gave me the flag. 9. I cross checked by patching the jne into NOPs, and the patched binary printed the same flag.

## Tools Used

- file and strings to see what the binary is and which messages it holds
- readelf -SW and the .eh_frame_hdr dump for the section table and the function boundaries
- objdump -d to read the token gate, the key schedule and the XOR loop
- hexdump -C to look at the .rodata blob byte by byte
- Python 3 standard library for the ELF parsing, the FNV-1a hash, the PRNG and the XOR
- A disposable patched copy of the ELF, six NOPs over one jump, used only to confirm the plaintext

## Key Takeaways

- A gate is not the puzzle. The binary refused to print because of one jne after one hash comparison, and the archive plus its key were sitting in .rodata the whole time.
- The same primitive can be the lock and the key. FNV-1a-64 appears twice, once to check the token and once to seed the keystream.
- Not actually crypto usually means XOR, and a PRNG keystream is just XOR with extra steps.
- A multiplier, an addend and a shift by 33 give the generator away in a disassembly.
- Always confirm with the original binary. The patched copy printed the same 59 bytes as my reimplementation.

## Flag

```bash
POCTF{122.2109.cb213dd16381002b.WT4JY2DUWT2TUIYBJ6KFWMXXTT}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
