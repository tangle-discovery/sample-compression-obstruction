# runx.py

Script for pf/notes2.md. Needs python-sat; put with core.py and robust.py (pages under pf/) in one directory.

```python
import sys, time
from cegar import *
nm, x = sys.argv[1], int(sys.argv[2])
n, C = CLASSES[nm]
t = time.time()
ok, it, rp = robust_cegar(n, C, x, maxit=int(sys.argv[3]) if len(sys.argv) > 3 else 10**6, verbose=True)
print(f"{nm} x={x}: {'ROBUST (exhaustive)' if ok else 'UNDECIDED' if ok is None else 'NOT robust'} iters={it} {time.time()-t:.1f}s", flush=True)
if rp is not None: print("witness r':", sorted(rp.items()), flush=True)
```
