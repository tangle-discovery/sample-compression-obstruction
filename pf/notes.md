# Proper size-two schemes for classes of VC dimension at most two

Status labels: PROVED (proof written here), MACHINE-CHECKED (scope + script), CONJECTURE, REFUTED (class given).
Scripts: pf/<name>.py.md (core.py = SAT encoding + check from the definition; put all scripts in one directory).
Masks: concept c as integer, bit i = label of point i; strings: character i = point i.

## Definitions
C: set of 0/1 words on finite X, VC(C) <= 2. A *proper choice* r gives every labeled set T (|T| <= 2) realized by C a concept r(T) in C that extends T. r *serves* a sample S on D if some T inside S has r(T)|D = S. A *star* of C on D is a pattern p in C|D whose |D| single flips are all in C|D.

## L1 Extended star lemma (PROVED)
r serves every sample iff it serves every star on >= 3 points (sets of size 0, 1 and 2 allowed).
Proof: induction on |D|. If |D| <= 2, take T = S; r(S) extends S. If |D| >= 3 and S is not a star, some flip S+w is not in C|D. The sample S-w on D-w is served by some T inside S-w, hence inside S. r(T) is in C, so r(T)|D lies in {S, S+w} intersected with C|D, which is {S}. QED.
Machine check: core.proper_scheme solves on stars only and core.check_scheme verifies every sample from the definition (t1.py: random maximal classes, n=5..7).

## L2 Point-removal reduction (PROVED)
Fix x. Call (x,b) *good* if there is q_b with the following property. q_b maps the empty set and each labeled point (y:l), y != x (only those T with T+(x:b) realized by C), to a concept of C with x = b that extends T. Every star S of C on D, with x in D, |D| >= 3 and S(x) = b, contains some T (|T| <= 1, x not in T) with q_b(T)|D = S. Call x *good* if (x,0) and (x,1) are both good.
Theorem L2. If C-x has a proper choice r' and x is good, then C has a proper choice.
Proof. For x-free T let r(T) be any extension in C of r'(T); one exists because r'(T) is in C-x. Let r(T+(x:b)) := q_b(T). Then r is a proper choice on every realized labeled set of size <= 2. By L1 it suffices to serve the stars S on D with |D| >= 3. (a) x not in D: C|D = (C-x)|D, so S is a star of C-x and r' serves it by some T inside S, giving r(T)|D = r'(T)|D = S. (b) x in D: goodness of (x, S(x)) gives T with r(T+(x:S(x)))|D = S. QED.
Corollary. If every VC<=2 class had a good point, every VC<=2 class would have a proper scheme of size 2 (induction on |X|; C-x has VC <= 2).

## Lemma Q 'every (x,b) good' (REFUTED, though true on 4 points)
MACHINE-CHECKED true for every (x,b) of all 49,540 VC<=2 classes on 4 points (lemq4.py 4 all), and on random maximal classes n=4..8 (lemq.py, lemq4.py).
REFUTED by Q10 (7 points, 10 concepts, VC 2): 1000000 0001000 0000100 0000001 1000011 0010011 1110011 0101011 0000111 0110111. (3,0) is not good (cex.py); points 0,1,2,4,5,6 are good.

## GOOD-POINT CONJECTURE 'some point is good' (REFUTED)
The hill-climb on the number of bad points (hunt.py) finds classes with no good point within a minute on 7 and 8 points. Minimised by deleting concepts (verify_nogood.py). Rechecked with a second encoding (explicit tuple stars, glucose4): VC 2 by brute force, no good point, yet a proper scheme exists, pairs-only too.
- N10, 7 points, 10 concepts: 1110000 1101000 0111100 1011010 1100001 0011001 0101101 1001011 0111011 1111111 (masks 7,11,30,45,67,76,90,105,110,127). Bad (x,b): (0,1),(1,1),(2,1),(3,1),(4,0),(5,0),(6,1).
- N11, 7 points: 0110000 0101000 1100100 0011100 0000010 1011010 0101110 1000001 1011001 1001101 0011011.
- N12 (7 points) and N12' (8 points): see out of verify_nogood.py.
So the route 'serve all stars through x by compression sets containing x, and take any scheme of C-x' is closed. **This is the exact obstruction to the Floyd-Warmuth / Kuzmin-Warmuth point-peeling route: N10.**

## ROBUST-POINT CONJECTURE (current open goal; CONJECTURE)
x is *robust* if EVERY proper choice r' of C-x extends: there is a proper choice r of C with r(T)-x = r'(T) for all x-free T (the only freedom is the x-value of r(T) when r'(T) is in C^x, plus everything on sets containing x).
Conjecture: every VC<=2 class has a robust point (sampled evidence: every point is robust).
By the argument of L2, this would also give the theorem by induction, since C-x needs only some proper scheme.
Evidence (robust.py, sampled, NOT exhaustive over r'): 200 random proper choices per point for N10 and 100 per point for N11, N12 and Q10 all extend at every point (each extension verified from the definition).
Good implies robust, so the gap between the two is the 'epsilon-choices': stars through x served by x-free T whose r'(T) lies in C^x with the right x-value.

## Variants REFUTED (with classes)
- R1 'regular point', i.e. (C|D)^x = C^x|(D-x) for all D containing x (the Floyd-Warmuth maximum-class property): a maximal class on 4 points with no regular point, masks [0,2,4,5,6,7,8,11,12,13] (t5.py).
- Lemma Q abstract (any P, Q on Y with no jointly shattered pair, G = S(P) intersect S(Q)): 13/2000 failures on 5 points, e.g. P=[5,6,8,15,23,25,26], Q=[3,19,21,23,30,31] (lemq2.py V1). So VC(C) <= 2 on the whole of C is needed.
- ROOT rule (q(empty) = p0, q(y:l) = a concept with y=l nearest to p0): fails for every root, e.g. masks [1,6,13,20] with n=5, x=1, b=0 (lemq3.py).
- W1 (no empty set) and W2 (empty set fixed to an arbitrary root): fail for some (x,b), e.g. W1 on [0,2,4,5,16,32,54,58] with n=6, x=2, b=0; on 4 points W1 fails for [0,3,5,6,9,10,12] with x=0, b=0 (lemq4.py).

## Tests using pairs only
All of these have pairs-only proper schemes (t2.py, t4.py): all 49,524 VC<=2 classes with >= 2 concepts on 4 points; 2000 and 1000 random maximal classes on 6 and 7 points; about 9000 random subclasses on 6 and 7 points; 460,000 random 8-18-concept subclasses on 5-6 points; two-point sets n=4..8; Warmuth's class; all no-good-point classes above. The main statements allow sizes 0, 1 and 2.
