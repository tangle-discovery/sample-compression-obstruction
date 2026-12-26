# verify_nogood.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Verify classes with no good point; minimise by concept deletion; independent recheck of goodness
via a second encoding (explicit star enumeration over tuples, different solver)."""
import itertools, sys
from core import *
from cex import lq, goodx


def bits(n, c): return "".join(str(c >> i & 1) for i in range(n))


def brute_vc(n, C):
    return max([k for k in range(0, n + 1) for P in itertools.combinations(range(n), k)
                if len({tuple(c >> p & 1 for p in P) for c in C}) == 1 << k] or [0])


def good_pair_2(n, C, x, b):
    from pysat.solvers import Solver
    Pc = [c for c in C if (c >> x & 1) == b]
    if not Pc: return True
    Y = [y for y in range(n) if y != x]
    keys = [()] + [((y, l),) for y in Y for l in (0, 1)]
    var = {}
    for T in keys:
        for i, c in enumerate(Pc):
            if all(c >> y & 1 == l for y, l in T): var[(T, i)] = len(var) + 1
    cl = []
    for T in keys:
        vs = [v for (T2, i), v in var.items() if T2 == T]
        cl += [[-a, -bb] for a, bb in itertools.combinations(vs, 2)]
    for k in range(2, n):
        for E in itertools.combinations(Y, k):
            D = (x,) + E
            pats = {tuple(c >> p & 1 for p in D) for c in C}
            for p in pats:
                if p[0] != b: continue
                if not all(tuple(p[j] ^ (j == i) for j in range(len(D))) in pats for i in range(len(D))): continue
                lab = dict(zip(D, p))
                lits = [v for (T, i), v in var.items()
                        if all(lab.get(y) == l for y, l in T) and tuple(Pc[i] >> q & 1 for q in D) == p]
                cl.append(lits)
    with Solver(name="glucose4", bootstrap_with=cl) as S:
        return S.solve()


def good2(n, C): return [x for x in range(n) if good_pair_2(n, C, x, 0) and good_pair_2(n, C, x, 1)]


if __name__ == "__main__":
    for n, C in [(7, [6, 10, 19, 28, 32, 45, 58, 65, 77, 78, 89, 108]), (7, [2, 7, 14, 20, 54, 65, 70, 80, 93, 110, 114, 116, 119]),
                 (7, [7, 11, 30, 45, 65, 67, 70, 76, 86, 89, 90, 95, 105, 110, 127]),
                 (8, [27, 39, 50, 65, 69, 95, 118, 127, 130, 139, 144, 151, 177])]:
        r = proper_scheme(n, C)
        print(n, len(C), "vc", brute_vc(n, C), "good points", goodx(n, C), "good2", good2(n, C),
              "proper scheme", r is not None and check_scheme(n, C, r) is True,
              "pairs-only", proper_scheme(n, C, sizes=(2,)) is not None, flush=True)
        cur = list(C)
        ch = True
        while ch:
            ch = False
            for c in list(cur):
                t = [d for d in cur if d != c]
                if len(t) >= 2 and not goodx(n, t): cur = t; ch = True
        used = [p for p in range(n) if len({c >> p & 1 for c in cur}) == 2]
        r = proper_scheme(n, cur)
        print("   minimal:", len(cur), cur, [bits(n, c) for c in cur], "nonconstant points", used,
              "vc", brute_vc(n, cur), "good2", good2(n, cur),
              "bad (x,b):", [(x, b) for x in range(n) for b in (0, 1) if not good_pair_2(n, cur, x, b)],
              "proper scheme", r is not None and check_scheme(n, cur, r) is True, flush=True)
```
