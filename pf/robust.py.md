# robust.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Robust point test. x is robust if EVERY proper choice r' of C-x extends to a proper choice r of C with
r(T) an extension of r'(T) for every x-free labeled set T (|T| <= 2).  We sample random proper choices r' of C-x
(random solver phases + random filling of unconstrained sets) and test extension by SAT.  A non-extendable r'
is a certificate that x is not robust (checked: r' is verified as a scheme of C-x from the definition)."""
import itertools, random, sys
from core import *
from pysat.solvers import Solver


def project(n, C, x):
    """C-x as masks on n-1 points (points renumbered: y -> y if y < x else y-1)."""
    lo = (1 << x) - 1
    return sorted({(c & lo) | ((c >> (x + 1)) << x) for c in C})


def lift_mask(m, x):
    lo = (1 << x) - 1
    return (m & lo) | ((m & ~lo) << 1)


def random_scheme(n, C, rng):
    var = {}; cl = []; groups = {}
    for A in range(1 << n):
        if pc(A) > 2: continue
        for i, c in enumerate(C):
            var[(A, c & A, i)] = len(var) + 1
            groups.setdefault((A, c & A), []).append(var[(A, c & A, i)])
    for g in groups.values():
        cl += [[-a, -b] for a, b in itertools.combinations(g, 2)]
    for D, p in stars(n, C):
        fib = [i for i, c in enumerate(C) if c & D == p]
        cl.append([var[(A, p & A, i)] for A in subsets_upto(pts(D), 2) for i in fib])
    with Solver(name="m22", bootstrap_with=cl) as S:
        S.set_phases([v if rng.random() < 0.5 else -v for v in range(1, len(var) + 1)])
        assert S.solve()
        m = set(v for v in S.get_model() if v > 0)
    r = {}
    for (A, v, i), x in var.items():
        if x in m: r[(A, v)] = C[i]
    for key, g in groups.items():
        if key not in r:
            r[key] = C[[i for (A, v, i) in var if (A, v) == key][rng.randrange(len(g))]]
    return r


def extends(n, C, x, rp):
    """Is there a proper choice r of C (sizes <= 2) with r(T)-x = r'(T) on x-free T, serving all stars of C?"""
    bx = 1 << x
    var = {}; cl = []; groups = {}
    for A in range(1 << n):
        if pc(A) > 2: continue
        for i, c in enumerate(C):
            if not A & bx:
                # r(T) must extend r'(T): compare on X - x
                Ap = (A & ((1 << x) - 1)) | ((A >> (x + 1)) << x)
                vp = (c & A & ((1 << x) - 1)) | (((c & A) >> (x + 1)) << x)
                cp = (c & ((1 << x) - 1)) | ((c >> (x + 1)) << x)
                if rp[(Ap, vp)] != cp: continue
            var[(A, c & A, i)] = len(var) + 1
            groups.setdefault((A, c & A), []).append(var[(A, c & A, i)])
    for g in groups.values():
        cl += [[-a, -b] for a, b in itertools.combinations(g, 2)]
    for D, p in stars(n, C):
        fib = [i for i, c in enumerate(C) if c & D == p]
        cl.append([var[k] for A in subsets_upto(pts(D), 2) for i in fib for k in [(A, p & A, i)] if k in var])
    with Solver(name="cadical153", bootstrap_with=cl) as S:
        if not S.solve(): return False
        m = set(v for v in S.get_model() if v > 0)
    r = {}
    for (A, v, i), k in var.items():
        if k in m: r[(A, v)] = C[i]
    for (A, v, i), k in var.items(): r.setdefault((A, v), C[i])
    assert check_scheme(n, C, r) is True   # extension verified from the definition
    return True


if __name__ == "__main__":
    n = int(sys.argv[1]); C = [int(t) for t in sys.argv[2].split(",")]; tries = int(sys.argv[3])
    rng = random.Random(1)
    for x in range(n):
        Cx = project(n, C, x)
        bad = None
        for t in range(tries):
            rp = random_scheme(n - 1, Cx, rng)
            assert check_scheme(n - 1, Cx, rp) is True
            if not extends(n, C, x, rp):
                bad = t; break
        print(f"x={x}: {'NOT robust: non-extendable scheme of C-x found at try ' + str(bad) if bad is not None else 'all ' + str(tries) + ' sampled schemes extend'}", flush=True)
```
