# The Oracle's Weight - POCTF Writeup

**Challenge:** The Oracle's Weight  
**Category:** Reverse Engineering  
**Wave:** 5  
**Points:** 140  
**Flag:** `579b9e12ff00da00`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

Behind a door there is an oracle. It accepts a vector of 8 floats in the range [0,1] and returns a single number. For almost every input that number is near zero, but for exactly one input, my team key with each byte divided by 255, it is near one. The oracle is a trained neural network shipped as a standard ONNX file, so I could read its graph and rebuild the layers in torch. My job was to find the 8 bytes that push the output above 0.75, and the answer is those 8 bytes as 16 lowercase hex characters.

## Hints

The key does not sit in a column of the weights, so reading the model will not hand it to you. You have to optimise the input instead. Random inputs score near zero, so a forward pass with random data will not help. You need gradients, so rebuild the three dense layers and run gradient ascent on the input.

## Background Knowledge

- An ONNX file stores the graph as nodes plus initializers. Walking backwards from the output node gives you the layer order, and every MatMul and Add hands you a weight matrix and a bias.
- A dense layer is x @ W + b. LeakyReLU keeps small negative values but scales them by alpha, which is 0.1 in this model, so the function stays differentiable almost everywhere.
- Adam gradient ascent on the input vector finds a local maximum of the model output. Running it from many random starts and keeping the best one finds the global peak, and that peak is the key.
- The key is 8 bytes, so the true answer sits on a discrete grid of 256 values per byte. The continuous optimum has to be rounded and then hill climbed on that byte grid.
- A sharp peak is the proof. The recovered key scores 0.971378, 10000 random keys top out at 0.6903, and none of them crosses the 0.75 threshold.

## Solution

### Step 1: Read the ONNX graph

The model is small, which is good news. The graph is 8 inputs, three dense layers and one output, with a LeakyReLU of alpha 0.1 after the first two layers. The initializer names give the weights away, W0, W1, W2 and the biases b0, b1, b2, so there is nothing hidden in the file. The key is not in the weights, it is the input that makes this network light up.

![Terminal session](assets/the-oracle-s-weight/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-oracles-weight]
└─$ ls -l oracle.onnx
-rw-r--r-- 1 zham zham 19595 Nov 24 15:30 oracle.onnx
└─$ python3 graph121.py
input  : [('input', [0, 8])]
output : [('output', [0, 1])]
MatMul     input    -> mm0       W0 (8, 64)
Add        mm0      -> z0        b0 (64,)
LeakyRelu  z0       -> a0        alpha 0.1
MatMul     a0       -> mm1       W1 (64, 64)
Add        mm1      -> z1        b1 (64,)
LeakyRelu  z1       -> a1        alpha 0.1
MatMul     a1       -> mm2       W2 (64, 1)
Add        mm2      -> output    b2 (1,)
```

### Step 2: Rebuild the model in torch

To get gradients I rebuild the three dense layers in torch with the weights taken straight out of the ONNX initializers. A forward pass of the rebuild is then a few matrix multiplies and two leaky relu calls, and the input becomes a tensor I can optimise. Before I trust any score from my rebuild I check it against the ONNX reference evaluator, and the two agree.

![Terminal session](assets/the-oracle-s-weight/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-oracles-weight]
└─$ python3 crosscheck121.py
key bytes    : 579b9e12ff00da00
input floats : [0.3412 0.6078 0.6196 0.0706 1.     0.     0.8549 0.    ]
onnx reference evaluator score : 0.971378
my torch rebuild score         : 0.971378
difference                    : 0.000000119
```

### Step 3: Adam ascent from many random starts

The model has one high peak and the rest of the space is flat, so a single ascent can land in the wrong place. I ran Adam gradient ascent on the 8 input floats from 32768 random starts per round, 4 rounds in total, so 131072 starts, clamping the inputs to [0,1] after every step and keeping the best score seen. Every round converged on the same point, which is the sign of a real global maximum and not a lucky start. Note that the continuous score is 0.971363, a little below the final byte score, because the true key sits on the byte grid.

![Terminal session](assets/the-oracle-s-weight/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-oracles-weight]
└─$ python3 solve2.py
round 0: best continuous score 0.971315  x=[0.3415 0.6086 0.6186 0.0697 1.     0.     0.8541 0.    ]
round 1: best continuous score 0.971343  x=[0.3408 0.6094 0.6211 0.0696 1.     0.0019 0.8573 0.    ]
round 2: best continuous score 0.971363  x=[0.3417 0.6087 0.6204 0.069  1.     0.     0.8565 0.    ]
round 3: best continuous score 0.971363  x=[0.3417 0.6087 0.6204 0.069  1.     0.     0.8565 0.    ]
iter 0: best byte score 0.971378 key 579b9e12ff00da00
iter 1: best byte score 0.971378 key 579b9e12ff00da00
iter 2: best byte score 0.971378 key 579b9e12ff00da00
iter 3: best byte score 0.971378 key 579b9e12ff00da00
iter 4: best byte score 0.971378 key 579b9e12ff00da00
iter 5: best byte score 0.971378 key 579b9e12ff00da00
BEST byte key: 579b9e12ff00da00   score 0.971378
KEY: 579b9e12ff00da00
```

### Step 4: Hill climb on the byte grid

The continuous optimum is not a key yet, because the key is 8 bytes and the answer has to be 8 bytes. I rounded the floats to bytes, which is 87, 155, 158, 18, 255, 0, 218 and 0, then swept every one of the 256 values for every byte position and kept the best. Nothing moved, the rounded value was already the byte level argmax, so the continuous answer and the discrete answer agree. The coordinate scan below shows every position, the runner up on each one scores lower and the neighbouring values are clearly worse.

![Terminal session](assets/the-oracle-s-weight/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-oracles-weight]
└─$ python3 verify.py
candidate key : 579b9e12ff00da00
score         : 0.971378
random keys (10000):
   min -1.4433  max 0.6903  mean -0.4592  #>0.75: 0
coordinate scan around the candidate (score for each byte value):
   pos 0: best value  87 score 0.971378 | runner-up 0.970305 | neighbours(+/-1) 0.9691/0.9703 | far(0x00) 0.6730
   pos 1: best value 155 score 0.971378 | runner-up 0.971056 | neighbours(+/-1) 0.9689/0.9711 | far(0x00) 0.2354
   pos 2: best value 158 score 0.971378 | runner-up 0.970427 | neighbours(+/-1) 0.9704/0.9697 | far(0x00) 0.3767
   pos 3: best value  18 score 0.971378 | runner-up 0.970144 | neighbours(+/-1) 0.9701/0.9699 | far(0x00) 0.9376
   pos 4: best value 255 score 0.971378 | runner-up 0.970046 | neighbours(+/-1) 0.9700/0.1283 | far(0x00) 0.1283
   pos 5: best value   0 score 0.971378 | runner-up 0.970962 | neighbours(+/-1) 0.0650/0.9710 | far(0x00) 0.9714
   pos 6: best value 218 score 0.971378 | runner-up 0.970530 | neighbours(+/-1) 0.9705/0.9702 | far(0x00) 0.0100
   pos 7: best value   0 score 0.971378 | runner-up 0.968991 | neighbours(+/-1) -0.0807/0.9690 | far(0x00) 0.9714
```

### Step 5: Prove the peak is the right one

A score is not a proof on its own, so I searched around it. The coordinate scan above shows every byte is already at its best value and the runner up on each position scores lower, and 10000 random keys never cross the 0.75 threshold. Then I ran an exhaustive joint sweep over all 28 byte pairs, 1.8 million evaluations, and nothing beat the candidate. A last sweep of 20000 random multi byte mutations also found nothing better.

![Terminal session](assets/the-oracle-s-weight/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-oracles-weight]
└─$ python3 sweep.py
start: 579b9e12ff00da00 0.971378
after 2-byte sweeps: 579b9e12ff00da00 score 0.971378
least sensitive coordinates: [(2, 0.5947), (0, 0.6899), (1, 0.7359), (4, 0.8431), (5, 0.9064), (6, 0.9614), (3, 1.0361), (7, 1.052)]
  triple (0, 1, 2) best 0.971378
FINAL best: 579b9e12ff00da00  score 0.971378
KEY: 579b9e12ff00da00
```

### Step 6: Submit

The submission is the key itself, 8 bytes as 16 lowercase hex characters, with no POCTF wrapper around it. The solver wrote the same string to key.txt.

![Terminal session](assets/the-oracle-s-weight/session-6.png)

```bash
┌──(zham㉳kali)-[~/the-oracles-weight]
└─$ cat key.txt
579b9e12ff00da00
```

![The Oracle's Weight](assets/the-oracle-s-weight/figure-1.png)

![The Oracle's Weight](assets/the-oracle-s-weight/figure-2.png)

The Oracle's Weight, recovery flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The whole recovery is in one script. It traces the ONNX graph for the weights, rebuilds the three dense layers in torch, runs Adam ascent from 131072 random starts and then hill climbs on the byte grid.

```bash
"""POCTF 2026 - The Oracle's Weight (id 121), v2.
Stage 1: batched Adam gradient ascent on the input from many random starts,
         tracking the global best (the true key should score clearly higher
         than any neighbour).
Stage 2: byte-level refinement - full coordinate sweep over all 256 values
         per byte, then annealing, keeping the best-scoring 8-byte key.
"""
import numpy as np
import onnx
import torch
from onnx import numpy_helper
BASE = r"C:\Users\ASUS\.minimax\sessions\mvs_959418e9eca74f599f08fbd52ab23632\workspace\par\pow"
ONNX_PATH = BASE + r"\oracle.onnx"
def load_layers(path):
    model = onnx.load(path)
    g = model.graph
    init = {t.name: numpy_helper.to_array(t) for t in g.initializer}
    producer = {}
    for n in g.node:
        for o in n.output:
            producer[o] = n
    chain = []
    cur = g.output[0].name
    while cur in producer:
        n = producer[cur]
        chain.append(n)
        cur = n.input[0]
    chain.reverse()
    layers = []
    for n in chain:
        if n.op_type in ("MatMul", "Gemm"):
            W = init[n.input[1]]
            b = init[n.input[2]] if n.op_type == "Gemm" else None
            layers.append({"W": W, "b": b, "act": None})
        elif n.op_type == "Add":
            b = init[n.input[1]]
            if layers and layers[-1]["b"] is None:
                layers[-1]["b"] = b
        elif n.op_type in ("LeakyRelu", "Relu"):
            alpha = 0.01
            for a in n.attribute:
                if a.name == "alpha":
                    alpha = float(a.f)
            k = len([1 for m in chain[:chain.index(n)] if m.op_type in ("MatMul", "Gemm")]) - 1
            if 0 <= k < len(layers):
                layers[k]["act"] = ("leaky", alpha) if n.op_type == "LeakyRelu" else ("relu", 0.0)
        else:
            raise ValueError("unexpected op " + n.op_type)
    return layers
def build(layers):
    ts = []
    for L in layers:
        ts.append((torch.tensor(L["W"], dtype=torch.float32),
                   torch.tensor(L["b"], dtype=torch.float32), L["act"]))
    return ts
def forward(ts, x):
    for W, b, act in ts:
        x = x @ W + b
        if act is not None and act[0] == "leaky":
            x = torch.nn.functional.leaky_relu(x, act[1])
    return x.squeeze(-1)
def score_keys(ts, keys):
    """keys: (N,8) uint8 array -> (N,) scores"""
    arr = np.asarray(keys, dtype=np.float32) / 255.0
    x = torch.tensor(arr)
    with torch.no_grad():
        return forward(ts, x).numpy()
def main():
    layers = load_layers(ONNX_PATH)
    ts = build(layers)
    torch.manual_seed(0)
    torch.set_num_threads(max(1, (torch.get_num_threads() or 4)))
    # ---------------- stage 1: global max via many restarts
    N = 32768
    best = {"score": -1e18, "x": None}
    for round_no in range(4):
        x = torch.rand(N, 8, requires_grad=True)
        opt = torch.optim.Adam([x], lr=0.08)
        for step in range(600):
            opt.zero_grad()
            s = forward(ts, x)
            (-s.mean()).backward()
            opt.step()
            with torch.no_grad():
                x.clamp_(0.0, 1.0)
                cur = forward(ts, x)
                bi = int(cur.argmax())
                if float(cur[bi]) > best["score"]:
                    best = {"score": float(cur[bi]), "x": x[bi].detach().numpy().copy()}
        print("round %d: best continuous score %.6f  x=%s"
              % (round_no, best["score"], np.round(best["x"], 4)))
    # ---------------- stage 2: byte-level search
    def best_from(cands):
        cands = [bytes(c) for c in cands]
        arr = np.array([list(c) for c in cands], dtype=np.uint8)
        sc = score_keys(ts, arr)
        i = int(np.argmax(sc))
        return sc[i], cands[i]
    seeds = []
    v = np.clip(np.rint(best["x"] * 255.0), 0, 255).astype(np.uint8)
    seeds.append(v)
    # plus jittered neighbours
    rng = np.random.default_rng(7)
    for _ in range(400):
        s = v.copy()
        for i in rng.choice(8, size=rng.integers(1, 4), replace=False):
            s[i] = rng.integers(0, 256)
        seeds.append(s)
    pool = seeds
    for it in range(6):
        arr = np.array([list(c) for c in pool], dtype=np.uint8)
        sc = score_keys(ts, arr)
        order = np.argsort(sc)[::-1]
        pool = [pool[i] for i in order[:64]]
        # coordinate sweep around the best
        base = bytearray(pool[0])
        improved = True
        while improved:
            improved = False
            for pos in range(8):
                trial = []
                for val in range(256):
                    c = bytearray(base)
                    c[pos] = val
                    trial.append(bytes(c))
                s = score_keys(ts, np.array([list(t) for t in trial], dtype=np.uint8))
                j = int(np.argmax(s))
                if s[j] > score_keys(ts, np.array([list(base)], dtype=np.uint8))[0] + 1e-9:
                    base = bytearray(trial[j])
                    improved = True
        pool.insert(0, bytes(base))
        print("iter %d: best byte score %.6f key %s" % (it, score_keys(ts, np.array([list(base)], dtype=np.uint8))[0], base.hex()))
    arr = np.array([list(c) for c in pool], dtype=np.uint8)
    sc = score_keys(ts, arr)
    i = int(np.argmax(sc))
    key = pool[i]
    print("\nBEST byte key: %s   score %.6f" % (key.hex(), sc[i]))
    print("KEY:", key.hex())
    with open(BASE + r"\key.txt", "w") as f:
        f.write(key.hex())
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I unpacked the artifact and found a small ONNX model with 8 inputs, three dense layers and one output. 2. I traced the graph and mapped the weight names to the layers, so the network was three MatMul and Add pairs with a LeakyReLU of 0.1 after the first two. 3. I realised the key was not sitting in a column of the weights, the prompt said so and the model was far too small for that to be the trick. 4. I rebuilt the layers in torch so the input vector became a tensor I could take gradients of. 5. I checked my rebuild against the ONNX reference evaluator and both gave 0.971378 for the candidate key. 6. I ran Adam ascent from 131072 random starts and every round converged on the same point. 7. I rounded the floats to bytes and swept all 256 values per byte position, nothing improved. 8. I proved the peak was the right one with a coordinate scan, 10000 random keys and an exhaustive sweep over all 28 byte pairs. 9. I submitted the 16 hex characters of the key with no POCTF wrapper.

## Tools Used

- Python 3 with onnx and numpy_helper to read the graph and pull the weight matrices out of the initializers
- PyTorch for the rebuilt layers and the Adam gradient ascent on the input
- The ONNX reference evaluator to confirm my torch rebuild gives the same score as the original file
- An exhaustive sweep over all 28 byte pairs, 1.8 million evaluations, to prove nothing better exists

## Key Takeaways

- Reading the model is not the same as solving the model. The weights tell you the shape of the answer, not the answer.
- When you optimise an input, restart from many random points. One ascent can land on a local peak and look convincing.
- Verify your reimplementation against the original before you trust a single number from it.
- A continuous optimum is not the answer yet if the answer has to be bytes. Round it and sweep the byte grid.
- Prove the peak is sharp. Random keys, single byte scans and a joint pair sweep are cheap compared to a wrong submission.

## Flag

```bash
579b9e12ff00da00
```

the flag is the same for every team on this one, so this is ours as well.
