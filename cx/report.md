# Search for a class with no size-two compression scheme

**No counterexample was found.** The search reports size-two schemes for classes of VC dimension at most two on up to sixteen points. It checked each successful reconstruction table on the realizable samples, allowing zero, one or two labelled examples and arbitrary hypotheses. The six-word class {0000, 1100, 1010, 0101, 0011, 1111} tested the proof checker. It has no size-one scheme, but its VC dimension is two, so this test cannot settle the size-two question.

Per-class results are in `cx/ledger.md`. Some trials timed out. The external solver and generating scripts are not included.

## What was tried (all VC ≤ 2 by brute force; real size-2 question)

| family | n | verdict |
|---|---|---|
| Lines of PG(2,2), AG(2,3), PG(2,3), AG(2,4), plus points/∅, plus greedy maximal extensions. Adding complements, pairs or {∅, V} gives VC 3–4, so those variants were skipped. | 7–16 | SCHEME, 0.3–203 s |
| {∅, V} ∪ cyclic arcs of length 1..L on Z_m. This generalizes X, which is {∅, V} ∪ arcs of length 2 on Z_4. VC ≤ 2 exactly when m > 3L − 3; the extreme cases (m, L) = (10, 4), (13, 5), (16, 6) are maximal classes. | 5–16 | SCHEME (Z_16, L=6: 98 concepts, 86 s) |
| Cyclic Z_n and dihedral D_n maximal orbit unions, random greedy, a few hundred classes | 9–14 | SCHEME |
| Orbit unions of PGL(2,p) (p = 5, 7, 11), AGL(1,p) (p = 7, 11), GL(3,2) on the Fano points | 6–12 | SCHEME |
| S_n-invariant classes (all maximal unions of weight layers) | 6–11 | SCHEME |
| Lifts of the size-1 obstruction X and of Warmuth's C5: classes on A + B whose trace on A is X (or C5), maximal | 7–12 | SCHEME |
| Pairs-only screen on 120 X- and C5-lifts (n = 8..11). This is a necessary condition: no size-2 scheme implies no pairs-only scheme. | 8–11 | every one has a **pairs-only** scheme (arbitrary hypotheses), so there is large slack |
| Hill climbs on maximal classes, objective = samples lazy.py needs | 9–10 | SCHEME throughout |

## Attempted exhaustive search on seven points

This is a CEGAR over all classes. An outer SAT problem proposes a VC ≤ 2 class on n points that contains the zero word (wlog, by translation). The proposed class must contain, for every table found so far, a word that the table does not serve. The class is maximalized and decided. If it has a scheme, the table T gives the cut "contains a word outside served(T)". Cuts are valid for every coordinate permutation and translation of T, and are applied in three ways:
- lazily: the program finds a symmetry that maps the proposed class inside a known served set;
- eagerly: all 645k images per table;
- as lex-leader constraints on transpositions.

- n = 6: the outer problem is UNSAT after 8 classes and one table (8 s). This independently confirms "no counterexample on ≤ 6 points".
- n = 7: **incomplete.** With lazy symmetric cuts, two runs handled about 11,000 and 9,400 proposed classes with only 5 and 4 tables: every other class was mapped by a symmetry inside a known served set. In both runs the outer problem was still SAT when stopped. The full-closure run had 5 tables (about 3.2 million cuts) and was still SAT. No proposed class lacked a scheme. Remaining work: run to outer UNSAT (lazy-symmetric mode makes about 8 classes/s with no sign of slowing). Speeding it up needs stronger lex-leader breaking, for example lex over translations by words of the class.

## Lessons for the next researcher

1. **lazy.py's run time depends on orientation.** The complement of arcs Z_13 L=5 (relabelled i → 2i) stalled at 26k samples, while the class itself was decided in 6 s. Complementing every label preserves scheme existence. The same happened with an X-lift on 12 points: TIMEOUT at 60 s in one orientation, 0.9 s in the complement. Retry the complement before reading a TIMEOUT as hardness. Sample counts are a noisy hardness proxy for the same reason.
2. A scheme that always uses two examples when available also qualifies as a scheme using at most two. Some structured classes passed this more restrictive test. This observation gives no guarantee for an untested class.
3. The separate proof checker builds a formula over all 2^n subsets of the domain. This limited certificate checking in the search to about eleven points.
