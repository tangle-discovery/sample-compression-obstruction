# core.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Core tools: VC dimension, maximal classes, stars, proper size-<=2 schemes (SAT), definition check.
A class: list of int masks on n points (bit i = label of point i)."""
import itertools, random, sys, os
from pysat.solvers import Solver

def pts(m): return [i for i in range(m.bit_length()) if m >> i & 1]
def pc(m): return bin(m).count("1")

def vc(n, C):
    d = 0
    for k in range(1, n + 1):
        if not any(len({c & D for c in C}) == 1 << k for D in masks_of_size(n, k)):
            break
        d = k
    return d

def masks_of_size(n, k):
    for s in itertools.combinations(range(n), k):
        yield sum(1 << p for p in s)

TRIPLES = {}
def triples(n):
    if n not in TRIPLES: TRIPLES[n] = list(masks_of_size(n, 3))
    return TRIPLES[n]

def maximal(n, rng, start=(0,)):
    """Random maximal VC<=2 class containing start."""
    C = list(start); seen = {D: {c & D for c in C} for D in triples(n)}
    order = [w for w in range(1 << n) if w not in C]; rng.shuffle(order)
    for w in order:
        if all(len(seen[D]) < 7 or (w & D) in seen[D] for D in triples(n)):
            C.append(w)
            for D in triples(n): seen[D].add(w & D)
    return sorted(C)

def is_maximal(n, C):
    S = set(C); seen = {D: {c & D for c in C} for D in triples(n)}
    return all(w in S or any(len(seen[D]) == 7 and (w & D) not in seen[D] for D in triples(n)) for w in range(1 << n))

def stars(n, C, minsize=3):
    for D in range(1 << n):
        P = pts(D)
        if len(P) < minsize: continue
        pats = {c & D for c in C}
        for p in pats:
            if all(p ^ (1 << w) in pats for w in P):
                yield D, p

def subsets_upto(P, k):
    for r in range(k + 1):
        for s in itertools.combinations(P, r):
            yield sum(1 << q for q in s)

def proper_scheme(n, C, sizes=(0, 1, 2), all_samples=False, solver="cadical153", extra=None):
    """Return dict (A, v) -> concept, or None. Compression sets: labeled sets on A, |A| in sizes.
    Constraints: every star (or every sample if all_samples) on >=3 points is served."""
    var = {}; clauses = []; groups = {}
    for A in range(1 << n):
        if pc(A) not in sizes: continue
        for i, c in enumerate(C):
            var[(A, c & A, i)] = len(var) + 1
            groups.setdefault((A, c & A), []).append(var[(A, c & A, i)])
    for g in groups.values():
        for a, b in itertools.combinations(g, 2): clauses.append([-a, -b])
    if all_samples:
        samp = ((D, p) for D in range(1 << n) if pc(D) >= 3 for p in {c & D for c in C})
    else:
        samp = stars(n, C)
    for D, p in samp:
        fiber = [i for i, c in enumerate(C) if c & D == p]
        cl = [var[(A, p & A, i)] for A in subsets_upto(pts(D), 2) if pc(A) in sizes for i in fiber]
        clauses.append(cl)
    if extra: clauses += extra(var)
    with Solver(name=solver, bootstrap_with=clauses) as s:
        if not s.solve(): return None
        m = set(x for x in s.get_model() if x > 0)
    r = {}
    for (A, v, i), x in var.items():
        if x in m: r[(A, v)] = C[i]
    for (A, v, i) in var:   # unconstrained labeled sets: any concept containing them (keeps r proper and total)
        r.setdefault((A, v), C[i])
    return r

def check_scheme(n, C, r):
    """Definition check: every realizable sample (any size) contains a labeled set T (|T|<=2) whose
    hypothesis agrees with it. Missing hypotheses for sets of size <=2 default to the set itself being
    realized by any extension (a sample of <=2 points is its own compression set)."""
    full = (1 << n) - 1
    for D in range(1 << n):
        P = pts(D)
        for p in {c & D for c in C}:
            if len(P) <= 2:
                continue
            ok = False
            for A in subsets_upto(P, 2):
                h = r.get((A, p & A))
                if h is not None and h & D == p: ok = True; break
            if not ok: return (D, p)
    return True
```
