# climb.py

Script for pf/notes2.md. Needs python-sat; put with core.py and robust.py (pages under pf/) in one directory.

```python
"""Adversarial hill-climb over proper choices r' of C-x: maximise the MaxSAT optimum
(min #stars of C left unserved by an extension of r'). A positive optimum = non-extendable r' (re-verified)."""
import sys, random, itertools, time
from cegar import *
from robust import project, random_scheme, extends
from pysat.examples.rc2 import RC2
from pysat.formula import WCNF

def inner_cost(n, C, x, rp):
    bx = 1 << x
    var = {}; groups = {}
    for A in range(1 << n):
        if pc(A) > 2: continue
        for i, c in enumerate(C):
            if not A & bx and rp[(squeeze(A, x), squeeze(c & A, x))] != squeeze(c, x): continue
            var[(A, c & A, i)] = len(var) + 1
            groups.setdefault((A, c & A), []).append(var[(A, c & A, i)])
    w = WCNF()
    for g in groups.values():
        for a, b in itertools.combinations(g, 2): w.append([-a, -b])
    for D, p in stars(n, C):
        if not D & bx: continue      # x-free stars are served via r' (L2 case (a))
        fib = [i for i, c in enumerate(C) if c & D == p]
        cl = [var[k] for A in subsets_upto(pts(D), 2) for i in fib for k in [(A, p & A, i)] if k in var]
        w.append(cl, weight=1)
    with RC2(w) as r: r.compute(); return r.cost

def climb(n, C, x, seed, steps=3000):
    rng = random.Random(seed); Cx = project(n, C, x)
    rp = random_scheme(n - 1, Cx, rng); cost = inner_cost(n, C, x, rp)
    keys = list(rp)
    for s in range(steps):
        if cost > 0: return rp, cost, s
        k = rng.choice(keys); A, v = k
        opts = [c for c in Cx if c & A == v and c != rp[k]]
        if not opts: continue
        old = rp[k]; rp[k] = rng.choice(opts)
        if check_scheme(n - 1, Cx, rp) is not True: rp[k] = old; continue
        c2 = inner_cost(n, C, x, rp)
        if c2 >= cost or rng.random() < 0.05: cost = c2
        else: rp[k] = old
    return None, cost, steps

if __name__ == "__main__":
    nm, x, seed = sys.argv[1], int(sys.argv[2]), int(sys.argv[3])
    n, C = CLASSES[nm]
    t = time.time()
    rp, cost, s = climb(n, C, x, seed)
    if rp is not None:
        Cx = project(n, C, x)
        assert check_scheme(n - 1, Cx, rp) is True and not extends(n, C, x, rp)
        print(f"{nm} x={x}: NOT robust (verified) step {s} {time.time()-t:.0f}s witness {sorted(rp.items())}", flush=True)
    else:
        print(f"{nm} x={x}: climb found nothing in {s} steps", flush=True)
```
