# cegar.py

Script for pf/notes2.md. Needs python-sat; put with core.py and robust.py (pages under pf/) in one directory. Run single points with runx.py <CLASS> <x>.

```python
"""Exact (adversarial) robust-point test by CEGAR.
x is robust in C iff EVERY proper choice r' of C-x (sizes 0,1,2; serving all stars of C-x, hence all samples by L1)
extends to a proper choice r of C with r(T)-x = r'(T) for every x-free T.
Outer SAT: variables y[T',j] = "r'(T') = j-th concept of C-x" (exactly one per realized labeled set T' of C-x,
           j must extend T'), + every star of C-x served.
Inner SAT: proper choice of C serving all stars of C; for x-free T and concept c of C, var(T,c) may be true only
           if c-x = r'(T'); these restrictions are passed as assumptions (-var(T,c)), so an UNSAT core is a set of
           (T,c) pairs; learned outer clause: OR_{(T,c) in core} y[T', c-x].
Terminates: either outer UNSAT (x robust, exhaustively) or an r' whose inner is UNSAT (x not robust; r' is then
re-verified as a scheme of C-x from the definition and non-extendability re-confirmed by a fresh SAT call)."""
import itertools, sys
from core import *
from robust import project, extends
from pysat.solvers import Solver
from pysat.card import CardEnc


def scheme_vars(n, C):
    var = {}; groups = {}
    for A in range(1 << n):
        if pc(A) > 2: continue
        for i, c in enumerate(C):
            var[(A, c & A, i)] = len(var) + 1
            groups.setdefault((A, c & A), []).append(var[(A, c & A, i)])
    cl = []
    for g in groups.values():
        cl += [[-a, -b] for a, b in itertools.combinations(g, 2)]
    for D, p in stars(n, C):
        fib = [i for i, c in enumerate(C) if c & D == p]
        cl.append([var[(A, p & A, i)] for A in subsets_upto(pts(D), 2) for i in fib])
    return var, groups, cl


def squeeze(m, x):
    lo = (1 << x) - 1
    return (m & lo) | ((m >> (x + 1)) << x)


def robust_cegar(n, C, x, maxit=100000, verbose=False):
    Cx = project(n, C, x)
    jx = {c: j for j, c in enumerate(Cx)}
    ovar, ogroups, ocl = scheme_vars(n - 1, Cx)
    top = len(ovar)
    for g in ogroups.values():   # exactly one (at least one added)
        ocl.append(list(g))
    ivar, igroups, icl = scheme_vars(n, C)
    star_list = list(stars(n, C))
    star_clauses = [c for c in icl if c[0] > 0]
    assert len(star_list) == len(star_clauses)
    ikey = {k: key for key, k in ivar.items()}
    bx = 1 << x
    # map inner restricted var -> outer var that permits it
    restr = {}
    for (A, v, i), k in ivar.items():
        if A & bx: continue
        restr[k] = ovar[(squeeze(A, x), squeeze(v, x), jx[squeeze(C[i], x)])]
    outer = Solver(name="cadical153", bootstrap_with=ocl)
    inner = Solver(name="glucose4", bootstrap_with=icl)
    inner.set_phases([(-k if k in restr else k) for k in range(1, len(ivar) + 1)])
    it = 0
    while True:
        it += 1
        if not outer.solve():
            outer.delete(); inner.delete()
            return True, it, None
        m = set(v for v in outer.get_model() if v > 0)
        assum = [-k for k, o in restr.items() if o not in m]
        if inner.solve(assumptions=assum):
            core = inner.get_core()
            # model found -> r' extends; block nothing? we must exclude this r' class: learn nothing from SAT.
            # Instead block exactly this r' on the sets it USES: add clause "some y differs" restricted to y used
            # by the inner model is unsound; so block the full assignment (generalised below).
            im = set(v for v in inner.get_model() if v > 0)
            # Sound generalisation: inner model im stays valid for any r'' that permits every restricted var true in im.
            # greedy: keep only restricted true vars needed to satisfy star clauses not already satisfied
            # by unrestricted true vars; the remaining true restricted vars can be dropped (set false) safely,
            # since the at-most-one clauses stay satisfied when a var is turned off.
            chosen = {}
            for (D, S), clause in zip(star_list, star_clauses):
                tv = [k for k in clause if k in im]
                if any(k not in restr for k in tv): continue
                hit = [k for k in tv if k in chosen]
                k = hit[0] if hit else tv[0]
                chosen.setdefault(k, []).append((D, S))
            # generalise: r'(T') may be any j having an extension in C agreeing with every star served via T
            lits = []
            for k, served in chosen.items():
                A, v, i = ikey[k]
                Ap, vp = squeeze(A, x), squeeze(v, x)
                for j, cj in enumerate(Cx):
                    o = ovar.get((Ap, vp, j))
                    if o is None: continue
                    okj = any(squeeze(c, x) == cj and all(c & D == S for D, S in served) for c in C)
                    if not okj: lits.append(o)
            outer.add_clause(lits)
        else:
            core = inner.get_core()
            lits = sorted({restr[-a] for a in core})
            # verify
            rp = {}
            for (A, v, j), k in ovar.items():
                if k in m: rp[(A, v)] = Cx[j]
            outer.delete(); inner.delete()
            assert check_scheme(n - 1, Cx, rp) is True
            assert not extends(n, C, x, rp)
            return False, it, rp
        if verbose and it % 200 == 0: print("  it", it, flush=True)
        if it > maxit: return None, it, None


def s2m(s): return sum(1 << i for i, ch in enumerate(s) if ch == "1")


CLASSES = {
    "P15": (5, [1, 3, 11, 14, 15, 17, 19, 21, 22, 23, 27, 28, 29, 30, 31]),
    "N10": (7, [7, 11, 30, 45, 67, 76, 90, 105, 110, 127]),
    "N11": (7, [s2m(t) for t in "0110000 0101000 1100100 0011100 0000010 1011010 0101110 1000001 1011001 1001101 0011011".split()]),
    "Q10": (7, [s2m(t) for t in "1000000 0001000 0000100 0000001 1000011 0010011 1110011 0101011 0000111 0110111".split()]),
    "NG12a": (7, [6, 10, 19, 28, 32, 45, 58, 65, 77, 78, 89, 108]),
    "NG13": (7, [2, 7, 14, 20, 54, 65, 70, 80, 93, 110, 114, 116, 119]),
    "NG15": (7, [7, 11, 30, 45, 65, 67, 70, 76, 86, 89, 90, 95, 105, 110, 127]),
    "NG13b": (8, [27, 39, 50, 65, 69, 95, 118, 127, 130, 139, 144, 151, 177]),
}

if __name__ == "__main__":
    import time
    names = sys.argv[1:] or list(CLASSES)
    for nm in names:
        n, C = CLASSES[nm]
        assert vc(n, C) <= 2
        res = []
        for x in range(n):
            t = time.time()
            ok, it, rp = robust_cegar(n, C, x)
            res.append(ok)
            print(f"{nm} x={x}: {'ROBUST (exhaustive)' if ok else 'UNDECIDED' if ok is None else 'NOT robust'} iters={it} {time.time()-t:.1f}s", flush=True)
            if rp is not None: print("   witness r':", sorted(rp.items()))
        print(nm, "robust points:", [x for x in range(n) if res[x]], 'undecided:', [x for x in range(n) if res[x] is None], flush=True)
```
