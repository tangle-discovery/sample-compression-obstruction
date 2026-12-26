# Extending a reconstruction table after removing a point

Continues pf/notes.md (L1, L2 PROVED there; good-point conjecture REFUTED by N10). Labels: PROVED / MACHINE-CHECKED (scope + script) / CONJECTURE.
Scripts (one directory with core.py, robust.py from session 1): cegar.py, runx.py, small.py, climb.py.

## Exact robust-point test (cegar.py)
x is robust iff the 2QBF  forall r' (proper choice of C-x, all stars of C-x served)  exists r (proper choice of C, all stars of C served, r(T)-x = r'(T) on x-free T)  holds.
CEGAR: outer SAT enumerates r'; inner SAT (restrictions passed as assumptions) tries to extend.
- inner UNSAT: r' is a counterexample; it is re-verified as a scheme of C-x from the definition (core.check_scheme) and non-extendability re-confirmed by an independent encoding (robust.extends). Not yet observed.
- inner SAT with model r: for every star of C not served by a set containing x, pick the x-free T that serves it (greedy); learned outer clause = OR over those T of [r'(T) not in J_T], where J_T = values of r'(T) having an extension in C that agrees with every star assigned to T. Soundness: if r'(T) in J_T for all chosen T, replace r(T) by that extension, set the other x-free sets arbitrarily (allowed), keep r on sets containing x; every star is still served and at-most-one is preserved. The clause blocks the current r' (its value lies in J_T).
- outer UNSAT: x robust, EXHAUSTIVELY (over all proper choices r' of C-x).

## Results so far
- 5 points, random subclasses of random maximal classes (small.py 5 20 1 3000): 13/16 classes certified robust at a point (exhaustive); class [1,2,3,7,9,11,14,15,23,24,25] needed 5557 CEGAR iterations (6.6 s) to certify x=0 robust (MACHINE-CHECKED, cegar.py + one-off driver). Larger runs in progress.
- N10 (7 points): CEGAR does NOT converge in 100k iterations per point (first version) nor 10k+ with the generalised clauses; no counterexample r' found either. Status: UNDECIDED (not refuted, not certified). The 2QBF is large: for each x about 33-44 relevant x-free labeled sets (inside a star through x), 50-73 stars through x, 56-58 multi-valued sets of C-x.
- Adversarial hill-climb (climb.py: local moves on r' keeping it proper, objective = MaxSAT min number of unserved stars of C through x): 3000 steps on N10 x=0 found nothing; objective is identically 0 (no gradient), so this is weak evidence only.

## Structural remark (PROVED)
Let S be a star of C on D with x in D, |D| >= 4. Then S-x is a star of C-x on D-x (each flip at w != x of S is in C|D, its restriction lies in (C-x)|(D-x)), so any proper scheme r' of C-x serves S-x by some x-free T inside S with r'(T)|(D-x) = S-x. Hence for |D| >= 4 an extension can only fail on the x-BIT: T is usable for S iff r'(T) has an extension in C with x-value S(x). Failures come from (i) r'(T) in C-x minus C^x with the wrong forced x-bit, or (ii) one T in C^x needed with both x-bits (by S and by its x-flip S^x, which is in C|D and may also be a star). Sets containing x are free and absorb the rest.
