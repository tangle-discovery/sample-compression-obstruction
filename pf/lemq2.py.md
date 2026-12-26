# lemq2.py

Script for pf/notes.md. Needs python-sat (pip install python-sat) and the sibling scripts (core.py, cex.py, lemq3.py) in one directory.

```python
"""Abstract Lemma Q variants.
V1: P, Q random classes on m points with NO jointly shattered pair (no {y,z} with all 4 patterns in both P and Q);
    no VC bound on P or Q themselves.  Need q: labeled sets size<=1 -> P serving G = S(P) cap S(Q) (|E|>=2).
V3: G an arbitrary down-closed family of samples of P (|E|>=2 samples chosen at random, closed downward)
    with no full pair; need q into P serving G."""
import random, sys, itertools
from core import *
def solve_q(m, P, G):
    var = {}; cl = []; groups = {}
    for A in [0] + [1 << y for y in range(m)]:
        for i, c in enumerate(P):
            var[(A, c & A, i)] = len(var) + 1; groups.setdefault((A, c & A), []).append(var[(A, c & A, i)])
    for g in groups.values():
        for a1, a2 in itertools.combinations(g, 2): cl.append([-a1, -a2])
    for E, s in G:
        if pc(E) >= 2:
            cl.append([var[(A, s & A, i)] for A in [0] + [1 << y for y in pts(E)] for i, c in enumerate(P) if c & E == s])
    with Solver(name="cadical153", bootstrap_with=cl) as S:
        return S.solve()
def joint_ok(m, P, Q):
    for y, z in itertools.combinations(range(m), 2):
        E = (1 << y) | (1 << z)
        if len({c & E for c in P}) == 4 and len({c & E for c in Q}) == 4: return False
    return True
def G_of(m, P, Q):
    return [(E, s) for E in range(1 << m) for s in {c & E for c in P} & {c & E for c in Q}]
mode, m, N = sys.argv[1], int(sys.argv[2]), int(sys.argv[3])
rng = random.Random(5); fails = 0; done = 0; ex = None
while done < N:
    if mode == "V1":
        # grow P and Q randomly keeping the joint condition
        words = list(range(1 << m)); P = []; Q = []
        for _ in range(rng.randint(2, 4 * m)):
            side = P if rng.random() < 0.5 else Q; w = rng.choice(words)
            if w in side: continue
            side.append(w)
            if not joint_ok(m, P, Q): side.pop()
        if not P or not Q: continue
        G = G_of(m, P, Q)
    else:
        P = sorted(set(rng.sample(range(1 << m), rng.randint(2, min(1 << m, 3 * m)))))
        cand = [(E, s) for E in range(1 << m) if pc(E) >= 2 for s in {c & E for c in P}]
        rng.shuffle(cand); Gs = set()
        def closure(E, s):
            out = set()
            for F in range(1 << m):
                if F & ~E == 0: out.add((F, s & F))
            return out
        for E, s in cand[: rng.randint(1, len(cand))]:
            new = Gs | closure(E, s)
            bad = any(len({t for (F, t) in new if F == ((1 << y) | (1 << z))}) == 4 for y, z in itertools.combinations(range(m), 2))
            if not bad: Gs = new
        G = sorted(Gs)
    done += 1
    if not solve_q(m, P, G):
        fails += 1
        if ex is None or len(P) < len(ex[0]): ex = (sorted(P), sorted(Q) if mode == "V1" else None, [g for g in G if pc(g[0]) >= 2])
print(f"{mode} m={m} N={N}: fails {fails}; smallest {ex}")
```
