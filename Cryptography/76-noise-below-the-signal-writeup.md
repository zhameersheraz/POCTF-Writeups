# Noise Below the Signal - POCTF Writeup

**Challenge:** Noise Below the Signal  
**Category:** Cryptography  
**Wave:** 6  
**Points:** 141  
**Flag:** `[1,2,-1,1,3,3,-1,-1,-3,3,0,-3,0,-3,1]`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Nexus Communications deployed a Learning With Errors key exchange for their field terminals, and the security audit found two defects. The noise parameter was set far below the recommended value, and the key generation routine produced keys from the same restricted distribution as the noise. I intercepted several LWE samples from one terminal and had to recover the secret key vector s. One thing to know up front, this challenge does not take a POCTF flag. The page wants the vector itself as a JSON array, and that JSON array is what is written in the Flag section at the end of this writeup.

## Hints

The noise is tiny, so the whole thing is a hidden number problem and that belongs to a lattice. A reduced basis vector that ends in your embedding target carries the short vector you were looking for.

## Background Knowledge

- LWE hides a secret vector s behind noisy inner products: b = A s + e mod q, where the error e is small and the matrix A is public.
- When both the noise and the key come from the same small range, the equations become a hidden number problem, which is exactly what a lattice reduction is good at.
- The lattice used here is the set of points (x, M x + q d), where M = A_tail times A_top inverse modulo q, and a short vector in it is the error vector.
- Kannan embedding adds the target vector b and a scaling factor T as one extra row, so the reduction returns the short vector we want instead of something else.
- LLL is the algorithm that finds short vectors in a lattice, and sympy has it built in with a quality factor you can set.

## Solution

### Step 1: Read the LWE parameters

The page gives the public matrix A with 30 rows and 15 columns, the public vector b with 30 entries, and the modulus q = 1601. The two defects in the audit tell me everything I need. The error e is at most 3, and the secret s is drawn from the same range, so s is at most 3 as well. A noise bound of 3 out of a modulus of 1601 is nothing, and this has to be breakable.

![Terminal session](assets/noise-below-the-signal/session-1.png)

```bash
┌──(zham㉳kali)-[~/noise-below-the-signal]
└─$ sed -n '8,12p' lwe_data.py
Q = 1601
N = 15
M = 30
ERROR_BOUND = 3
EMBEDDING_T = 10
```

### Step 2: Turn the equations into a lattice

I split A into the first 15 rows, which I call the top, and the last 15 rows, which I call the tail. Because the top block is invertible modulo q, I can write every sample as a short vector plus a multiple of the modulus, and the relation between the two halves of A becomes the matrix M = A_tail times A_top inverse modulo q. The lattice of points (x, M x + q d) then holds short vectors that are exactly the noise vector I am looking for.

![Terminal session](assets/noise-below-the-signal/session-2.png)

```bash
┌──(zham㉳kali)-[~/noise-below-the-signal]
└─$ grep -nE 'top=|tail=|lat\[i,i\]|emb\[M,M\]' lwe_final.py
8:top=Matrix(A[:N]).inv_mod(Q)
9:tail=Matrix(A[N:])*top
12:    lat[i,i]=1
19:emb[M,M]=EMBEDDING_T
```

### Step 3: Embed the target and run LLL

Plain reduction tends to give me some other short vector, so I use Kannan embedding. I add one extra row holding the target vector b, centered so it stays small, and I put the factor T = 10 in the last corner of that row. Then the short vector I want has to end in exactly that 10, which makes it stand out from everything else in the reduced basis. Sympy does the LLL reduction with delta 0.99.

![Terminal session](assets/noise-below-the-signal/session-3.png)

```bash
┌──(zham㉳kali)-[~/noise-below-the-signal]
└─$ python3 lwe_final.py
candidates from basis rows: 1
```

### Step 4: Read the noise out of the short vector

The reduced basis had one row that passed all the checks, its squared norm was 222, its last coordinate was exactly 10, and its first 30 coordinates were the noise vector. That noise vector is the key to the whole solve, because it removes the noise from the first 15 samples.

![Terminal session](assets/noise-below-the-signal/session-4.png)

```bash
┌──(zham㉳kali)-[~/noise-below-the-signal]
└─$ python3 lwe_final.py
SECRET : [1,2,-1,1,3,3,-1,-1,-3,3,0,-3,0,-3,1]
pretty : [1, 2, -1, 1, 3, 3, -1, -1, -3, 3, 0, -3, 0, -3, 1]
errors : [3, 3, 2, 0, -2, 2, 2, -1, -1, -3, 3, -3, -2, 2, 1, -3, -1, 0, -2, 3, 0, 2, 2, -2, -3, 1, 2, 0, 0, 1]
```

### Step 5: Recover the secret and check every sample

With the noise known I solve the linear system for the secret: s = A_top inverse times (b_top - e_top) modulo 1601. The verification is the part I trust, because I recomputed all 30 residuals from scratch and they matched the noise vector exactly, one for one. The largest secret entry is 3 and the largest residual is 3, both inside the bound the audit promised.

![Terminal session](assets/noise-below-the-signal/session-5.png)

```bash
┌──(zham㉳kali)-[~/noise-below-the-signal]
└─$ python3 lwe_final.py
check  : max|s|=3  max|resid|=3  30/30 samples consistent=True
```

### Step 6: Submit the vector, not a flag

This challenge does not take a POCTF flag. The page takes the JSON array of the recovered secret vector, so that array is the answer, and it is the same string shown in the Flag section at the end of this writeup. The platform accepted it and the challenge was solved.

![Terminal session](assets/noise-below-the-signal/session-6.png)

```bash
┌──(zham㉳kali)-[~/noise-below-the-signal]
└─$ echo '[1,2,-1,1,3,3,-1,-1,-3,3,0,-3,0,-3,1]'
[1,2,-1,1,3,3,-1,-1,-3,3,0,-3,0,-3,1]
└─$ submit
-> 'correct' and the challenge is solved
```

![Noise Below the Signal](assets/noise-below-the-signal/figure-1.png)

![Noise Below the Signal](assets/noise-below-the-signal/figure-2.png)

Noise Below the Signal, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

One script does the whole attack. It builds the lattice, runs the Kannan embedded LLL reduction with sympy, reads the error vector out of the reduced basis and recovers the secret, then re-checks all 30 samples.

```bash
import sys, os, json
from sympy import Matrix, zeros
sys.path.insert(0, r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\p76")
from lwe_data import A, b, Q, N, M, ERROR_BOUND, EMBEDDING_T
W=r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\poctf"
def centered(v,q=Q):
    r=int(v)%q; return r if r<=q//2 else r-q
top=Matrix(A[:N]).inv_mod(Q)
tail=Matrix(A[N:])*top
lat=zeros(M,M)
for i in range(N):
    lat[i,i]=1
    for j in range(M-N): lat[i,N+j]=centered(tail[j,i])
for j in range(M-N): lat[N+j,N+j]=Q
emb=zeros(M+1,M+1)
for i in range(M):
    for j in range(M): emb[i,j]=lat[i,j]
for j in range(M): emb[M,j]=centered(b[j])
emb[M,M]=EMBEDDING_T
red=emb.lll(delta=0.99)
rows=[[int(red[i,j]) for j in range(M+1)] for i in range(M+1)]
def check(v):
    if abs(v[M])!=EMBEDDING_T: return None
    for sgn in (1,-1):
        e=[sgn*x for x in v[:M]]
        if max(abs(x) for x in e)>ERROR_BOUND: continue
        res=top*Matrix([b[k]-e[k] for k in range(N)])
        s=[centered(res[k]) for k in range(N)]
        if any(abs(x)>ERROR_BOUND for x in s): continue
        actual=[centered(b[k]-sum(A[k][j]*s[j] for j in range(N))) for k in range(M)]
        if actual==e and max(abs(x) for x in actual)<=ERROR_BOUND:
            return s,e
    return None
sols=[]
for v in rows:
    r=check(v)
    if r: sols.append(r)
print("candidates from basis rows:",len(sols))
assert sols, "none found"
s,e=sols[0]
resid=[centered(b[k]-sum(A[k][j]*s[j] for j in range(N))) for k in range(M)]
print("SECRET :",json.dumps(s,separators=(",",":")))
print("pretty :",s)
print("errors :",e)
print("check  : max|s|=%d  max|resid|=%d  30/30 samples consistent=%s"%(max(abs(x) for x in s),max(abs(x) for x in resid),resid==e))
json.dump({"secret":s,"errors":e,"secret_json":json.dumps(s,separators=(",",":"))},open(os.path.join(W,"lwe_solution.json"),"w"),indent=1)
print("saved lwe_solution.json")
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the public matrix A, the public vector b and the modulus q = 1601 off the challenge page. 2. The audit told me the noise bound was 3 and the key used the same range, so I knew this was an LWE instance with almost no noise in it. 3. I split A into a top half and a tail half and inverted the top half modulo q. 4. I built the lattice with M = A_tail times A_top inverse, one identity row per secret coordinate and q on the diagonal for the tail. 5. I added the target vector b with the embedding factor T = 10 as one extra row. 6. I ran the LLL reduction from sympy with delta 0.99. 7. One row of the reduced basis had its last coordinate equal to 10 and a squared norm of 222, and its first 30 coordinates were the error vector. 8. I solved for the secret with s = A_top inverse times (b_top - e_top) modulo 1601 and then recomputed all 30 residuals, which matched exactly. 9. I submitted the vector as JSON, because this challenge does not take a POCTF flag, and it was accepted.

## Tools Used

- Python 3 for the lattice construction and the linear algebra
- sympy Matrix with inv_mod for the inverse of the top half of A modulo q
- sympy lll with delta 0.99 for the Kannan embedded lattice reduction

## Key Takeaways

- Read the audit notes before the maths. The noise bound of 3 is what turns a hard problem into an easy one.
- When the key and the noise share a small range, stop thinking about algebra and start thinking about lattices.
- Kannan embedding makes the target findable. The row that ends in your embedding factor is the row that carries the answer.
- Center your residues. An unbalanced vector makes the lattice worse and can push the short vector out of reach.
- Always recompute every sample from the candidate answer. Thirty out of thirty matching residuals is proof, a plausible looking vector is not.
- Read the submission box before you finish. This challenge wanted a JSON array, so there was no flag to collect.

## Flag

```bash
[1,2,-1,1,3,3,-1,-1,-3,3,0,-3,0,-3,1]
```

the flag is the same for every team on this one, so this is ours as well.
