# lemq.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Lemma Q test. C on n points, point x, side b. P = C_b, Q = C_{1-b} (on all n points, x ignored).
G = samples s on E (x not in E, |E|>=2) realized by both P and Q. Want q: labeled sets of size <=1 on X-x -> P
(consistent) such that every s in G contains T, |T|<=1, with q(T)|E = s."""
import random, sys, itertools
from core import *
def lemma_q(n, C, x, b):
    bx = 1 << x
    P = [c & ~bx for c in C if (c >> x & 1) == b]; Q = [c & ~bx for c in C if (c >> x & 1) != b]
    Y = [y for y in range(n) if y != x]
    var = {}; cl = []; groups = {}
    for A in [0] + [1 << y for y in Y]:
        for i, c in enumerate(P):
            var[(A, c & A, i)] = len(var) + 1; groups.setdefault((A, c & A), []).append(var[(A, c & A, i)])
    for g in groups.values():
        for a1, a2 in itertools.combinations(g, 2): cl.append([-a1, -a2])
    nG = 0
    for E in range(1 << n):
        if E & bx or pc(E) < 2: continue
        both = {c & E for c in P} & {c & E for c in Q}
        for s in both:
            nG += 1
            cl.append([var[(A, s & A, i)] for A in [0] + [1 << y for y in pts(E)] for i, c in enumerate(P) if c & E == s])
    if not P: return True, 0
    with Solver(name="cadical153", bootstrap_with=cl) as S:
        return S.solve(), nG
if __name__ == "__main__":
    n, N, mode = int(sys.argv[1]), int(sys.argv[2]), sys.argv[3]
    rng = random.Random(11); fails = 0; nox = 0; ex = None; tot = 0
    for t in range(N):
        C = maximal(n, rng)
        if mode == "sub":
            k = rng.uniform(0.3, 0.95); C = [c for c in C if rng.random() < k] or C
        good = []
        for x in range(n):
            okx = True
            for b in (0, 1):
                ok, _ = lemma_q(n, C, x, b); tot += 1
                if not ok:
                    fails += 1; okx = False
                    if ex is None or len(C) < len(ex[0]): ex = (C, x, b)
            if okx: good.append(x)
        if not good: nox += 1
    print(f"LEMMA-Q n={n} {mode} N={N}: (x,b) failing {fails}/{tot}; classes with no good x {nox}; smallest fail {ex}", flush=True)
```
