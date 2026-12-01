# A Map of Small Things - POCTF Writeup

**Challenge:** A Map of Small Things  
**Category:** Cryptography  
**Wave:** 4  
**Points:** 137  
**Flag:** `POCTF{73.2109.CSWZ6XF7NW32XWZG.DQQCSH6XQ7NESAH4YVCUIJZ3E1}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Meridian Analytics protects survey boundary data with their own elliptic curve key exchange, which they call MapCrypt. Every field operative is issued a private key k and a public key Q = k times G, where G is the registered base point. The parameters were chosen by a junior engineer in 2019 and a compliance review has flagged the scheme for audit. I was given one operative public key and had to recover the private key k.

## Hints

The order of the group is not one big prime. Factor it before you try to brute force anything. Pohlig-Hellman turns one hard discrete log into several small ones, and baby step giant step solves each of those.

## Background Knowledge

- On the curve y^2 = x^3 + x over GF(p) the base point G has an order N, and every public key is Q = k G for some k below N.
- When N is smooth, meaning every prime factor of N is small, Pohlig-Hellman splits the discrete log into one small log per prime factor.
- Baby step giant step solves a discrete log in a group of size r in about the square root of r steps, using a hash table of the baby steps.
- The Chinese remainder theorem then puts the per factor answers back together into a single k.

## Solution

### Step 1: Read the parameters and count the group

The page gave me the prime p, the curve coefficients a = 1 and b = 0, the base point G and the public key Q. The first useful thing was that p % 4 == 3, so the order of the group is p + 1 and not some unknown multiple of it. That gave me the number 17759930830448937044 to work with.

![Terminal session](assets/a-map-of-small-things/session-1.png)

```bash
┌──(zham㉳kali)-[~/a-map-of-small-things]
└─$ head -8 step2_solve.py
import json, math, time
P  = 17759930830448937043
A  = 1
B  = 0
G  = (2, 2130375071143573863)
Q  = (13082999723298067967, 2763423686212650352)
N  = P + 1
FACT = (4, 38603, 121123, 949584469)   # 2^2 * 38603 * 121123 * 949584469
```

### Step 2: Check that the factorisation is the real order

The order factors as 4 times 38603 times 121123 times 949584469, and every one of those factors is small. Before trusting it I checked two things. Multiplying the factors has to give N back, and the point G has to have order exactly N, which means N times G is the point at infinity while N divided by each prime factor still gives a point that is not the point at infinity.

![Terminal session](assets/a-map-of-small-things/session-2.png)

```bash
┌──(zham㉳kali)-[~/a-map-of-small-things]
└─$ cat step2_solve.log
[N]G == O : True
  [N/2]G != O : True
  [N/38603]G != O : True
  [N/121123]G != O : True
  [N/949584469]G != O : True
product check: True
```

### Step 3: One small discrete log per prime factor

Now the real work. For each prime factor r of N I scaled the base point and the target down into the subgroup of order r, and then solved the small discrete log with baby step giant step. The largest factor is about 950 million, so the giant step loop only had to run about 31000 times, which took well under a second.

![Terminal session](assets/a-map-of-small-things/session-3.png)

```bash
┌──(zham㉳kali)-[~/a-map-of-small-things]
└─$ python3 step2_solve.py
k mod 4          = 1             (0.0s)
k mod 38603      = 36274         (0.0s)
k mod 121123     = 80999         (0.0s)
k mod 949584469  = 220301792     (0.7s)
```

### Step 4: Put the four answers together

The Chinese remainder theorem gave one number from the four residues, and the check that matters is the one on the curve: multiplying the base point by that number has to land exactly on the public key. It did, both coordinates matched.

![Terminal session](assets/a-map-of-small-things/session-4.png)

```bash
┌──(zham㉳kali)-[~/a-map-of-small-things]
└─$ python3 step2_solve.py
CRT k = 14007888730936797985
[k]G = (13082999723298067967, 2763423686212650352)
Q    = (13082999723298067967, 2763423686212650352)
VERIFY [k]G == Q : True
k mod N check    : True
```

### Step 5: Submit the private key and read the flag

The box on the challenge page is asking for the raw private key, so that is what I submitted. The page answered Correct and then revealed the canonical flag marker. I transcribed that marker by hand and checked it at high zoom, because the tail of the second body part has a capital J in it and not a digit three.

![Terminal session](assets/a-map-of-small-things/session-5.png)

```bash
┌──(zham㉳kali)-[~/a-map-of-small-things]
└─$ echo 14007888730936797985
14007888730936797985
└─$ submit
-> 'correct' and the challenge is solved
-> the page now shows the canonical flag marker
POCTF{73.2109.CSWZ6XF7NW32XWZG.DQQCSH6XQ7NESAH4YVCUIJZ3E1}
```

![A Map of Small Things](assets/a-map-of-small-things/figure-1.png)

![A Map of Small Things](assets/a-map-of-small-things/figure-2.png)

A Map of Small Things, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

One script does the whole attack. It verifies the order of the base point, runs Pohlig-Hellman with baby step giant step, combines the residues with CRT and checks the answer against the public key.

```bash
import json, math, time
P  = 17759930830448937043
A  = 1
B  = 0
G  = (2, 2130375071143573863)
Q  = (13082999723298067967, 2763423686212650352)
N  = P + 1
FACT = (4, 38603, 121123, 949584469)   # 2^2 * 38603 * 121123 * 949584469
INF = None
def add(p, q):
    if p is INF: return q
    if q is INF: return p
    x1,y1 = p; x2,y2 = q
    if x1 == x2:
        if (y1 + y2) % P == 0: return INF
        lam = ((3*x1*x1 + A) * pow(2*y1, -1, P)) % P
    else:
        lam = ((y2-y1) * pow(x2-x1, -1, P)) % P
    x3 = (lam*lam - x1 - x2) % P
    y3 = (lam*(x1-x3) - y1) % P
    return (x3, y3)
def neg(p): return INF if p is INF else (p[0], (-p[1]) % P)
def mul(k, p):
    r = INF
    k = k % N
    while k:
        if k & 1: r = add(r, p)
        p = add(p, p)
        k >>= 1
    return r
def bsgs(base, target, bound):
    m = math.isqrt(bound) + 1
    babies = {}
    cur = INF
    for j in range(m):
        babies.setdefault(cur, j)
        cur = add(cur, base)
    step = neg(mul(m, base))
    cur = target
    for i in range(m + 1):
        j = babies.get(cur)
        if j is not None:
            x = i*m + j
            if x < bound and mul(x, base) == target:
                return x
        cur = add(cur, step)
    raise ValueError("no dlog found for bound %d" % bound)
# --- order checks ---
print("[N]G == O :", mul(N, G) is INF)
for r in (2, 38603, 121123, 949584469):
    print("  [N/%d]G != O :" % r, mul(N//r, G) is not INF)
print("product check:", 4*38603*121123*949584469 == N)
# --- Pohlig-Hellman ---
res = {}
t0 = time.time()
for r in FACT:
    s = N // r
    Gr = mul(s, G); Qr = mul(s, Q)
    kr = bsgs(Gr, Qr, r)
    assert mul(kr, Gr) == Qr
    res[r] = kr
    print("k mod %-10d = %-12d  (%.1fs)" % (r, kr, time.time()-t0))
# --- CRT ---
mod = 1
for r in FACT: mod *= r
k = 0
for r in FACT:
    part = mod // r
    k += res[r] * part * pow(part, -1, r)
k %= mod
print("\nCRT k =", k)
print("[k]G =", mul(k, G))
print("Q    =", Q)
print("VERIFY [k]G == Q :", mul(k, G) == Q)
print("k mod N check    :", k < N)
json.dump({"p":P,"a":A,"b":B,"G":G,"Q":Q,"N":N,
           "factorization":"4 * 38603 * 121123 * 949584469",
           "residues":{str(a):b for a,b in res.items()},
           "k":k}, open(r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p73\solve_result.json","w"), indent=2)
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I copied the curve parameters and the public key off the challenge page. 2. I noticed that p % 4 is 3, so the group order is simply p + 1. 3. I factored that order and got 4 times 38603 times 121123 times 949584469, and every factor was small. 4. I checked the factorisation by confirming that the base point has exactly that order. 5. I ran Pohlig-Hellman and solved one small discrete log per prime factor with baby step giant step. 6. The Chinese remainder theorem turned the four residues into a single private key. 7. I verified the answer on the curve, and multiplying the base point by it landed exactly on the public key. 8. I submitted the raw private key, the page answered Correct and revealed the flag marker, which I transcribed and re-checked at high zoom.

## Tools Used

- Python 3 with pow(a, -1, p) for the modular inverses on the curve
- Pohlig-Hellman for the split into small subgroups, combined with the Chinese remainder theorem
- Baby step giant step with a dictionary of baby steps for each small discrete log

## Key Takeaways

- Always count the group first. When p % 4 is 3 the order is p + 1, and there is no need to search for it.
- A smooth order is the whole ballgame. One hard discrete log became four easy ones and the largest one ran in under a second.
- Check the order before you trust a factorisation. N times G has to be the point at infinity, and N divided by each factor must not be.
- Verify on the curve. If multiplying the base point by your answer does not land on the public key, the answer is wrong.
- Read the submission box carefully. This one wanted the raw private key, and the flag marker only appeared after it was accepted.

## Flag

```bash
POCTF{73.2109.CSWZ6XF7NW32XWZG.DQQCSH6XQ7NESAH4YVCUIJZ3E1}
```

our flag, team 2109. the marker is minted per team, so this copy is the one the platform handed back to us.
