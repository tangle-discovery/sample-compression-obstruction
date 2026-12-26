# lemq4.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Lemma Q exhaustive/random with variants:
 FREE: q on {empty} + labeled points.  W1: labeled points only (no empty set).  W2: q(empty)=p0 for EVERY p0 in P."""
import random, sys, itertools
from core import *
from lemq3 import kstars, solve
def variants(n, C, x, b):
    bx = 1 << x; P = [c & ~bx for c in C if (c >> x & 1) == b]
    if not P: return None
    K = kstars(n, C, x, b)
    free = solve(n, x, P, K)
    w1 = solve(n, x, P, K, lambda A, v: set() if A == 0 else set(range(len(P))))
    w2 = all(solve(n, x, P, K, lambda A, v, p0=p0: {P.index(p0)} if A == 0 else set(range(len(P)))) for p0 in P)
    return free, w1, w2
if __name__ == "__main__":
    n, mode = int(sys.argv[1]), sys.argv[2]
    stats = {}; ex = {}
    def gen():
        if mode == "all":
            for m in range(1, 1 << (1 << n)):
                C = [w for w in range(1 << n) if m >> w & 1]
                if vc(n, C) <= 2: yield C
        else:
            rng = random.Random(17)
            for t in range(int(sys.argv[3])):
                C = maximal(n, rng)
                if mode == "sub":
                    k = rng.uniform(0.3, 0.95); C = [c for c in C if rng.random() < k] or C
                yield C
    cnt = 0
    for C in gen():
        cnt += 1
        for x in range(n):
            for b in (0, 1):
                v = variants(n, C, x, b)
                if v is None: continue
                stats[v] = stats.get(v, 0) + 1
                if v not in ex or len(C) < len(ex[v][0]): ex[v] = (C, x, b)
    print(f"LEMQ-variants n={n} {mode} classes={cnt}: (FREE,W1,W2) counts {stats}")
    for v, e in ex.items():
        if not all(v): print("   smallest for", v, e)
```
