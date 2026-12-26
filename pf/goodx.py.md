# goodx.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Does every VC<=2 class have a point x at which Lemma Q holds for both labels ('good point')?"""
import random, sys
from core import *
from cex import goodx
n, N, mode, seed = int(sys.argv[1]), int(sys.argv[2]), sys.argv[3], int(sys.argv[4])
rng = random.Random(seed); bad = []; partial = 0
for t in range(N):
    C = maximal(n, rng)
    if mode == "sub":
        k = rng.uniform(0.2, 0.95); C = [c for c in C if rng.random() < k] or C
    g = goodx(n, C)
    if len(g) < n: partial += 1
    if not g:
        bad.append(C); print("NO GOOD POINT", n, C, flush=True)
print(f"GOODX n={n} {mode} N={N} seed={seed}: classes with some bad point {partial}, with no good point {len(bad)}", flush=True)
```
