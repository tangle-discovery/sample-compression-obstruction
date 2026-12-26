# cex.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
import sys, itertools
from core import *
from lemq3 import kstars, solve
def lq(n, C, x, b):
    bx = 1 << x; P = [c & ~bx for c in C if (c >> x & 1) == b]
    return True if not P else solve(n, x, P, kstars(n, C, x, b))
def goodx(n, C): return [x for x in range(n) if lq(n, C, x, 0) and lq(n, C, x, 1)]
if __name__ == "__main__":
    n = 7; C = [1, 8, 9, 16, 48, 50, 54, 64, 65, 71, 72, 80, 97, 100, 103, 104, 106, 108, 112, 118]
    print("vc", vc(n, C), "maximal", is_maximal(n, C))
    print("per (x,b):", {(x, b): lq(n, C, x, b) for x in range(n) for b in (0, 1)})
    print("good x:", goodx(n, C))
    # minimize: remove concepts while Lemma Q at (3,0) still fails
    cur = list(C); x, b = 3, 0
    changed = True
    while changed:
        changed = False
        for c in list(cur):
            t = [d for d in cur if d != c]
            if not lq(n, t, x, b): cur = t; changed = True
    print("minimal failing class for (3,0):", len(cur), cur, ["".join(str(c >> i & 1) for i in range(n)) for c in cur])
    print("  vc", vc(n, cur), "good x:", goodx(n, cur), "proper scheme:", proper_scheme(n, cur) is not None)
    # drop unused points? report stars through x
    print("  stars through (x:b):", [(pts(E), [s >> i & 1 for i in pts(E)]) for E, s in kstars(n, cur, x, b)])
```
