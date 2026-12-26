# hunt.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Hill-climb for a VC<=2 class with no good point: score = number of bad (x,b) pairs; moves add/remove/swap a word."""
import random, sys, time
from core import *
from cex import lq
n, seed, T = int(sys.argv[1]), int(sys.argv[2]), float(sys.argv[3])
rng = random.Random(seed)
def score(C):
    bad = sum(1 for x in range(n) for b in (0, 1) if not lq(n, C, x, b))
    badpts = sum(1 for x in range(n) if not (lq(n, C, x, 0) and lq(n, C, x, 1)))
    return badpts * 10 + bad, badpts
def vc_ok_add(C, w):
    S = set(C)
    for D in triples(n):
        pats = {c & D for c in C}
        if len(pats) == 7 and (w & D) not in pats: return False
    return True
t0 = time.time(); best = None
while time.time() - t0 < T:
    k = rng.uniform(0.3, 0.8); C = [c for c in maximal(n, rng) if rng.random() < k]
    sc, bp = score(C); stall = 0
    while stall < 150 and time.time() - t0 < T:
        D = list(C); mv = rng.random()
        if mv < 0.4 and len(D) > 3: D.remove(rng.choice(D))
        else:
            w = rng.randrange(1 << n)
            if w in D or not vc_ok_add(D, w): stall += 1; continue
            D.append(w)
            if mv > 0.8 and len(D) > 4: D.remove(rng.choice(D[:-1]))
        s2, b2 = score(D)
        if s2 >= sc:
            if s2 > sc: stall = 0
            else: stall += 1
            C, sc, bp = sorted(D), s2, b2
        else: stall += 1
        if best is None or sc > best[0]:
            best = (sc, bp, sorted(C)); print(f"t={time.time()-t0:.0f} score={sc} badpoints={bp}/{n} |C|={len(C)} C={sorted(C)}", flush=True)
        if bp == n: print("NO GOOD POINT FOUND", sorted(C), flush=True); sys.exit(0)
print("best", best)
```
