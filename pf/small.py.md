# small.py

Script for pf/notes2.md. Needs python-sat; put with core.py and robust.py (pages under pf/) in one directory.

```python
"""Exact robust-point test (CEGAR) on random VC<=2 classes on n points; report classes with no robust point."""
import sys, random, time
from cegar import *
n, N, seed, maxit = int(sys.argv[1]), int(sys.argv[2]), int(sys.argv[3]), int(sys.argv[4])
rng = random.Random(seed)
for t in range(N):
    M = maximal(n, rng, start=(rng.randrange(1 << n),))
    k = rng.randint(4, len(M)); C = sorted(rng.sample(M, k))
    res = []; its = []
    for x in range(n):
        ok, it, rp = robust_cegar(n, C, x, maxit=maxit); res.append(ok); its.append(it)
        if ok: break
    tag = "ROBUST at %d" % res.index(True) if True in res else ("NO ROBUST POINT" if all(r is False for r in res) else "undecided")
    print(t, C, tag, its, flush=True)
```
