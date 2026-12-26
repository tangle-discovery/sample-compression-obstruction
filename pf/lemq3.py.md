# lemq3.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Lemma Q with structure: stars of C through x (only these need serving, by the star reduction).
Variant ROOT: q(empty) = p0 fixed, q(y:l) restricted to concepts of P with y=l at minimum Hamming distance from p0.
Report per (C,x,b): Lemma Q holds (free); number of roots p0 for which ROOT variant holds."""
import random, sys, itertools
from core import *
def kstars(n, C, x, b):
    bx = 1 << x; out = []
    for D in range(1 << n):
        if not D & bx or pc(D) < 3: continue
        pats = {c & D for c in C}
        for p in pats:
            if (p >> x & 1) == b and all(p ^ (1 << w) in pats for w in pts(D)): out.append((D & ~bx, p & ~bx))
    return out
def solve(n, x, P, K, dom=None):
    Y = [y for y in range(n) if y != x]
    var = {}; cl = []; groups = {}
    for A in [0] + [1 << y for y in Y]:
        for i, c in enumerate(P):
            if dom is not None and i not in dom(A, c & A): continue
            var[(A, c & A, i)] = len(var) + 1; groups.setdefault((A, c & A), []).append(var[(A, c & A, i)])
    for g in groups.values():
        for a1, a2 in itertools.combinations(g, 2): cl.append([-a1, -a2])
    for E, s in K:
        cl.append([var[(A, s & A, i)] for A in [0] + [1 << y for y in pts(E)] for i, c in enumerate(P) if c & E == s and (A, s & A, i) in var])
    with Solver(name="cadical153", bootstrap_with=cl) as S:
        return S.solve()
if __name__ == "__main__":
    n, N, mode = int(sys.argv[1]), int(sys.argv[2]), sys.argv[3]
    rng = random.Random(13); stats = {}; worst = None
    for t in range(N):
        C = maximal(n, rng)
        if mode == "sub":
            k = rng.uniform(0.3, 0.95); C = [c for c in C if rng.random() < k] or C
        for x in range(n):
            for b in (0, 1):
                bx = 1 << x; P = [c & ~bx for c in C if (c >> x & 1) == b]
                if not P: continue
                K = kstars(n, C, x, b)
                free = solve(n, x, P, K)
                good = 0
                for p0 in P:
                    def dom(A, v, p0=p0):
                        if A == 0: return {P.index(p0)}
                        cand = [i for i, c in enumerate(P) if c & A == v]
                        md = min(pc(P[i] ^ p0) for i in cand)
                        return {i for i in cand if pc(P[i] ^ p0) == md}
                    good += solve(n, x, P, K, dom)
                key = (free, good > 0, good == len(P)); stats[key] = stats.get(key, 0) + 1
                if free and good == 0 and (worst is None or len(C) < len(worst[0])): worst = (C, x, b)
    print(f"ROOT n={n} {mode} N={N}: (free ok, some root ok, all roots ok) -> {stats}; smallest no-root {worst}")
```
