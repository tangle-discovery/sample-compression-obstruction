# Counterexample hunt ledger (VC<=2, no size-2 labeled scheme)

Verdicts from lazy.py (real size-2 question: compression sets of size 0, 1, 2; arbitrary hypotheses; final table checked from the definition). One line per class: family | n | concepts | VC (brute force) | verdict, time, samples used. 'skipped' = VC>2. TIMEOUT = lazy.py did not finish within the budget (not a verdict).

Lesson recorded: lazy.py run time depends on orientation (complementing all labels, which preserves scheme existence): the complement of arcs Z_13 len 1..5 +0,V stalled (26k samples) while the class itself took 6 s. Retry the complement before reading a TIMEOUT as hardness.

Updated: 2026-12-14T17:59Z. No NO SCHEME class found so far.

```text
PG(2,2) lines | n=7 | 7 concepts | VC 2 | SCHEME 0.3s samples=128
PG(2,2) lines+compl | n=7 | 14 concepts | VC 3 | skipped
PG(2,2) lines+points+empty | n=7 | 15 concepts | VC 2 | SCHEME 0.3s samples=149
PG(2,2) lines+compl+points+copoints+empty+full | n=7 | 30 concepts | VC 4 | skipped
PG(2,2) lines+pairs | n=7 | 28 concepts | VC 3 | skipped
PG(2,2) lines+empty+full | n=7 | 9 concepts | VC 3 | skipped
PG(2,2) compl lines+empty+full | n=7 | 9 concepts | VC 3 | skipped
PG(2,2) lines(+compl) maximalized seed0 | n=7 | 29 concepts | VC 2 | SCHEME 0.3s samples=180
PG(2,2) lines(+compl) maximalized seed1 | n=7 | 29 concepts | VC 2 | SCHEME 0.3s samples=193
AG(2,3) lines | n=9 | 12 concepts | VC 2 | SCHEME 0.4s samples=492
AG(2,3) lines+compl | n=9 | 24 concepts | VC 4 | skipped
AG(2,3) lines+points+empty | n=9 | 22 concepts | VC 2 | SCHEME 0.4s samples=446
AG(2,3) lines+compl+points+copoints+empty+full | n=9 | 44 concepts | VC 4 | skipped
AG(2,3) lines+pairs | n=9 | 48 concepts | VC 3 | skipped
AG(2,3) lines+empty+full | n=9 | 14 concepts | VC 3 | skipped
AG(2,3) compl lines+empty+full | n=9 | 14 concepts | VC 3 | skipped
AG(2,3) lines(+compl) maximalized seed0 | n=9 | 46 concepts | VC 2 | SCHEME 0.6s samples=563
AG(2,3) lines(+compl) maximalized seed1 | n=9 | 46 concepts | VC 2 | SCHEME 0.7s samples=552
PG(2,3) lines | n=13 | 13 concepts | VC 2 | SCHEME 3.2s samples=1872
PG(2,3) lines+compl | n=13 | 26 concepts | VC 4 | skipped
PG(2,3) lines+points+empty | n=13 | 27 concepts | VC 2 | SCHEME 4.5s samples=1646
PG(2,3) lines+compl+points+copoints+empty+full | n=13 | 54 concepts | VC 4 | skipped
PG(2,3) lines+pairs | n=13 | 91 concepts | VC 3 | skipped
PG(2,3) lines+empty+full | n=13 | 15 concepts | VC 3 | skipped
PG(2,3) compl lines+empty+full | n=13 | 15 concepts | VC 3 | skipped
PG(2,3) lines(+compl) maximalized seed0 | n=13 | 92 concepts | VC 2 | SCHEME 7.6s samples=2068
cyclic maximal-orbit-union tr0 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 0.9s samples=672
cyclic maximal-orbit-union tr1 | n=10 | 56 concepts | VC 2 | SCHEME 0.9s samples=806
cyclic maximal-orbit-union tr2 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 0.8s samples=672
cyclic maximal-orbit-union tr3 | n=10 | 46 concepts | VC 2 | SCHEME 0.3s samples=83
PG(2,3) lines(+compl) maximalized seed1 | n=13 | 92 concepts | VC 2 | SCHEME 8.3s samples=2141
cyclic maximal-orbit-union tr0 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 42.2s samples=11182
cyclic maximal-orbit-union tr1 | n=11 | 67 concepts | VC 2 | SCHEME 1.8s samples=1105
cyclic maximal-orbit-union tr2 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.3s samples=897
cyclic maximal-orbit-union tr3 | n=11 | 67 concepts | VC 2 | SCHEME 1.7s samples=1186
AG(2,4) lines | n=16 | 20 concepts | VC 2 | SCHEME 46.3s samples=4278
AG(2,4) lines+compl | n=16 | 40 concepts | VC 5 | skipped
cyclic maximal-orbit-union tr0 +0,1 | n=12 | 50 concepts | VC 2 | SCHEME 2.3s samples=1159
cyclic maximal-orbit-union tr1 | n=12 | 34 concepts | VC 2 | SCHEME 1.9s samples=1184
cyclic maximal-orbit-union tr2 +0,1 | n=12 | 50 concepts | VC 2 | SCHEME 2.2s samples=1158
AG(2,4) lines+points+empty | n=16 | 37 concepts | VC 2 | SCHEME 56.2s samples=3568
AG(2,4) lines+compl+points+copoints+empty+full | n=16 | 74 concepts | VC 5 | skipped
AG(2,4) lines+pairs | n=16 | 140 concepts | VC 3 | skipped
AG(2,4) lines+empty+full | n=16 | 22 concepts | VC 3 | skipped
AG(2,4) compl lines+empty+full | n=16 | 22 concepts | VC 3 | skipped
cyclic maximal-orbit-union tr3 | n=12 | 22 concepts | VC 2 | SCHEME 58.9s samples=13283
AG(2,4) lines(+compl) maximalized seed0 | n=16 | 136 concepts | VC 2 | TIMEOUT 120.0s samples=?
cyclic maximal-orbit-union tr0 +0,1 | n=13 | 67 concepts | VC 2 | TIMEOUT 200.0s samples=?
cyclic maximal-orbit-union tr1 | n=13 | 92 concepts | VC 2 | SCHEME 1.6s samples=124
cyclic maximal-orbit-union tr2 +0,1 | n=13 | 67 concepts | VC 2 | SCHEME 5.0s samples=1652
cyclic maximal-orbit-union tr3 | n=13 | 92 concepts | VC 2 | SCHEME 7.9s samples=2189
AG(2,4) lines(+compl) maximalized seed1 | n=16 | 136 concepts | VC 2 | TIMEOUT 120.0s samples=?
cyclic maximal-orbit-union tr0 +0,1 | n=14 | 58 concepts | VC 2 | SCHEME 12.6s samples=1850
cyclic maximal-orbit-union tr1 | n=14 | 106 concepts | VC 2 | SCHEME 3.5s samples=136
cyclic maximal-orbit-union tr2 +0,1 | n=14 | 51 concepts | VC 2 | SCHEME 10.4s samples=1678
cyclic maximal-orbit-union tr3 | n=14 | 106 concepts | VC 2 | SCHEME 3.4s samples=129
arcs Z_5 len 1..1 +0,V | n=5 | 7 concepts | VC 2 | SCHEME 0.2s samples=29
arcs Z_5 len 1..2 +0,V | n=5 | 12 concepts | VC 2 | SCHEME 0.2s samples=34
arcs Z_6 len 1..1 +0,V | n=6 | 8 concepts | VC 2 | SCHEME 0.2s samples=55
arcs Z_6 len 1..2 +0,V | n=6 | 14 concepts | VC 2 | SCHEME 0.2s samples=70
arcs Z_7 len 1..1 +0,V | n=7 | 9 concepts | VC 2 | SCHEME 0.2s samples=102
arcs Z_7 len 1..2 +0,V | n=7 | 16 concepts | VC 2 | SCHEME 0.2s samples=132
arcs Z_7 len 1..3 +0,V | n=7 | 23 concepts | VC 2 | SCHEME 0.2s samples=154
arcs Z_8 len 1..1 +0,V | n=8 | 10 concepts | VC 2 | SCHEME 0.2s samples=165
arcs Z_8 len 1..2 +0,V | n=8 | 18 concepts | VC 2 | SCHEME 0.3s samples=214
arcs Z_8 len 1..3 +0,V | n=8 | 26 concepts | VC 2 | SCHEME 0.3s samples=258
arcs Z_9 len 1..1 +0,V | n=9 | 11 concepts | VC 2 | SCHEME 0.3s samples=250
arcs Z_9 len 1..2 +0,V | n=9 | 20 concepts | VC 2 | SCHEME 0.4s samples=325
arcs Z_9 len 1..3 +0,V | n=9 | 29 concepts | VC 2 | SCHEME 0.4s samples=382
arcs Z_10 len 1..1 +0,V | n=10 | 12 concepts | VC 2 | SCHEME 0.4s samples=358
arcs Z_10 len 1..2 +0,V | n=10 | 22 concepts | VC 2 | SCHEME 0.6s samples=470
arcs Z_10 len 1..3 +0,V | n=10 | 32 concepts | VC 2 | SCHEME 0.7s samples=554
arcs Z_10 len 1..4 +0,V | n=10 | 42 concepts | VC 2 | SCHEME 0.7s samples=644
arcs Z_11 len 1..1 +0,V | n=11 | 13 concepts | VC 2 | SCHEME 0.5s samples=494
arcs Z_11 len 1..2 +0,V | n=11 | 24 concepts | VC 2 | SCHEME 0.7s samples=646
arcs Z_11 len 1..3 +0,V | n=11 | 35 concepts | VC 2 | SCHEME 1.1s samples=756
arcs Z_11 len 1..4 +0,V | n=11 | 46 concepts | VC 2 | SCHEME 1.3s samples=869
arcs Z_12 len 1..1 +0,V | n=12 | 14 concepts | VC 2 | SCHEME 1.0s samples=661
arcs Z_12 len 1..2 +0,V | n=12 | 26 concepts | VC 2 | SCHEME 1.2s samples=864
arcs Z_12 len 1..3 +0,V | n=12 | 38 concepts | VC 2 | SCHEME 1.8s samples=993
arcs Z_12 len 1..4 +0,V | n=12 | 50 concepts | VC 2 | SCHEME 2.3s samples=1158
arcs Z_15 len 1..6 +0,V | n=15 | 92 concepts | VC 3 | skipped
arcs Z_13 len 1..5 +0,V | n=13 | 67 concepts | VC 2 | SCHEME 6.0s samples=1652
arcs Z_14 len 1..5 +0,V | n=14 | 72 concepts | VC 2 | SCHEME 12.9s samples=2070
cyclic orbit-union tr0 n=13 = complement of arcs Z_13 len1..5 +0,V (relabel i->2i) | n=13 | 67 concepts | VC 2 | lazy stalls (26k samples, killed 120s) in this orientation; isomorphic arcs Z_13 orientation: SCHEME 6.0s -> lazy time depends on complementation
arcs Z_16 len 1..6 +0,V | n=16 | 98 concepts | VC 2 | SCHEME 85.7s samples=3451
agl7 orbit-union tr0 reps=[31, 63, 127] | n=7 | 29 concepts | VC 2 | SCHEME 0.5s samples=20
fano orbit-union tr0 reps=[31, 63, 127] | n=7 | 29 concepts | VC 2 | SCHEME 0.4s samples=20
pgl5 orbit-union tr0 reps=[15, 31, 63] | n=6 | 22 concepts | VC 2 | SCHEME 0.5s samples=20
pgl7 orbit-union tr0 reps=[63, 127, 255] | n=8 | 37 concepts | VC 2 | SCHEME 0.5s samples=20
fano orbit-union tr1 reps=[30, 63, 127] | n=7 | 15 concepts | VC 2 | SCHEME 0.5s samples=37
agl7 orbit-union tr3 reps=[0, 1, 127] | n=7 | 9 concepts | VC 2 | SCHEME 0.6s samples=102
pgl5 orbit-union tr1 reps=[0, 31, 63] | n=6 | 8 concepts | VC 2 | SCHEME 0.5s samples=30
pgl7 orbit-union tr3 reps=[0, 1, 255] | n=8 | 10 concepts | VC 2 | SCHEME 0.7s samples=165
pgl5 orbit-union tr2 reps=[0, 1, 3] | n=6 | 22 concepts | VC 2 | SCHEME 0.5s samples=0
fano orbit-union tr3 reps=[0, 1, 127] | n=7 | 9 concepts | VC 2 | SCHEME 0.6s samples=102
agl7 orbit-union tr4 reps=[0, 63, 127] | n=7 | 9 concepts | VC 2 | SCHEME 0.5s samples=45
pgl7 orbit-union tr4 reps=[0, 127, 255] | n=8 | 10 concepts | VC 2 | SCHEME 0.6s samples=66
pgl5 orbit-union tr5 reps=[0, 1, 63] | n=6 | 8 concepts | VC 2 | SCHEME 0.5s samples=55
fano orbit-union tr4 reps=[0, 63, 127] | n=7 | 9 concepts | VC 2 | SCHEME 0.5s samples=45
agl7 orbit-union tr5 reps=[0, 1, 3] | n=7 | 29 concepts | VC 2 | SCHEME 0.6s samples=0
pgl7 orbit-union tr5 reps=[0, 1, 3] | n=8 | 37 concepts | VC 2 | SCHEME 0.5s samples=0
fano orbit-union tr5 reps=[0, 1, 3] | n=7 | 29 concepts | VC 2 | SCHEME 0.4s samples=0
agl11 orbit-union tr0 reps=[0, 1023, 2047] | n=11 | 13 concepts | VC 2 | SCHEME 2.3s samples=175
fano orbit-union tr13 reps=[0, 1, 7] | n=7 | 15 concepts | VC 2 | SCHEME 0.4s samples=149
agl11 orbit-union tr1 reps=[0, 1, 2047] | n=11 | 13 concepts | VC 2 | SCHEME 0.8s samples=494
pgl11 orbit-union tr0 reps=[0, 2047, 4095] | n=12 | 14 concepts | VC 2 | SCHEME 2.7s samples=230
agl11 orbit-union tr4 reps=[511, 1023, 2047] | n=11 | 67 concepts | VC 2 | SCHEME 0.5s samples=20
pgl11 orbit-union tr1 reps=[1023, 2047, 4095] | n=12 | 79 concepts | VC 2 | SCHEME 0.7s samples=20
agl11 orbit-union tr5 reps=[0, 1, 3] | n=11 | 67 concepts | VC 2 | SCHEME 0.4s samples=0
pgl11 orbit-union tr3 reps=[0, 1, 3] | n=12 | 79 concepts | VC 2 | SCHEME 0.3s samples=0
pgl11 orbit-union tr16 reps=[0, 1, 4095] | n=12 | 14 concepts | VC 2 | SCHEME 1.3s samples=661
lift X4 + 3 pts, maximal within base x cube, tr0 | n=7 | 18 concepts | VC 2 | SCHEME 0.2s samples=63
lift X4 + 3 pts, maximal within base x cube, tr1 | n=7 | 17 concepts | VC 2 | SCHEME 0.2s samples=164
lift X4 + 3 pts, maximal within base x cube, tr2 | n=7 | 15 concepts | VC 2 | SCHEME 0.2s samples=114
lift X4 + 3 pts, maximal within base x cube, tr3 | n=7 | 15 concepts | VC 2 | SCHEME 0.2s samples=118
lift X4 + 3 pts, maximal within base x cube, tr4 | n=7 | 18 concepts | VC 2 | SCHEME 0.2s samples=140
lift X4 + 3 pts, maximal within base x cube, tr5 | n=7 | 18 concepts | VC 2 | SCHEME 0.3s samples=142
lift X4 + 4 pts, maximal within base x cube, tr0 | n=8 | 23 concepts | VC 2 | SCHEME 0.3s samples=145
lift X4 + 4 pts, maximal within base x cube, tr1 | n=8 | 20 concepts | VC 2 | SCHEME 0.3s samples=241
lift X4 + 4 pts, maximal within base x cube, tr2 | n=8 | 19 concepts | VC 2 | SCHEME 0.3s samples=203
lift X4 + 4 pts, maximal within base x cube, tr3 | n=8 | 22 concepts | VC 2 | SCHEME 0.3s samples=213
lift X4 + 4 pts, maximal within base x cube, tr4 | n=8 | 24 concepts | VC 2 | SCHEME 0.2s samples=128
lift X4 + 4 pts, maximal within base x cube, tr5 | n=8 | 22 concepts | VC 2 | SCHEME 0.2s samples=141
lift X4 + 5 pts, maximal within base x cube, tr0 | n=9 | 28 concepts | VC 2 | SCHEME 0.3s samples=239
lift X4 + 5 pts, maximal within base x cube, tr1 | n=9 | 28 concepts | VC 2 | SCHEME 0.4s samples=313
lift X4 + 5 pts, maximal within base x cube, tr2 | n=9 | 29 concepts | VC 2 | SCHEME 0.5s samples=422
lift X4 + 5 pts, maximal within base x cube, tr3 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=893
lift X4 + 5 pts, maximal within base x cube, tr4 | n=9 | 26 concepts | VC 2 | SCHEME 2.7s samples=1903
lift X4 + 5 pts, maximal within base x cube, tr5 | n=9 | 28 concepts | VC 2 | SCHEME 0.4s samples=253
lift X4 + 6 pts, maximal within base x cube, tr0 | n=10 | 36 concepts | VC 2 | SCHEME 0.6s samples=331
lift X4 + 6 pts, maximal within base x cube, tr1 | n=10 | 29 concepts | VC 2 | SCHEME 9.8s samples=4864
lift X4 + 6 pts, maximal within base x cube, tr2 | n=10 | 36 concepts | VC 2 | SCHEME 0.4s samples=225
lift X4 + 6 pts, maximal within base x cube, tr3 | n=10 | 29 concepts | VC 2 | SCHEME 8.5s samples=4143
lift X4 + 6 pts, maximal within base x cube, tr4 | n=10 | 35 concepts | VC 2 | SCHEME 0.4s samples=191
lift X4 + 6 pts, maximal within base x cube, tr5 | n=10 | 38 concepts | VC 2 | SCHEME 0.4s samples=292
lift X4 + 7 pts, maximal within base x cube, tr0 | n=11 | 41 concepts | VC 2 | SCHEME 43.2s samples=10912
lift X4 + 7 pts, maximal within base x cube, tr1 | n=11 | 41 concepts | VC 2 | SCHEME 0.8s samples=468
lift X4 + 7 pts, maximal within base x cube, tr2 | n=11 | 38 concepts | VC 2 | SCHEME 3.1s samples=2664
lift X4 + 7 pts, maximal within base x cube, tr3 | n=11 | 34 concepts | VC 2 | SCHEME 25.5s samples=8268
lift X4 + 7 pts, maximal within base x cube, tr4 | n=11 | 43 concepts | VC 2 | SCHEME 0.8s samples=446
lift X4 + 7 pts, maximal within base x cube, tr5 | n=11 | 38 concepts | VC 2 | SCHEME 1.4s samples=958
lift X4 + 8 pts, maximal within base x cube, tr0 | n=12 | 45 concepts | VC 2 | SCHEME 50.7s samples=13007
CEGAR-bins n=6 seed=0 | outer UNSAT after 8 classes, 8 cuts, 1 bins, 8s: every VC<=2 class on 6 points has a size-2 scheme (complete search)
lift X4 + 8 pts, maximal within base x cube, tr1 | n=12 | 46 concepts | VC 2 | TIMEOUT 60.0s samples=?
lift X4 + 8 tr1 COMPLEMENT | n=12 | 46 concepts | VC 2 | SCHEME 5.7s samples=2632
climb n=9 seed=1 start=X4 steps=400 | n=9 | 46 concepts | VC 2 | SCHEME, final min-samples=310 | ["000010000", "100010000", "110010000", "000011000", "000011100", "010100010", "110100010", "000010010", "100010010", "010010010", "110010010", "100110010", "010110010", "110110010", "011110010", "111110010", "010101010", "000011010", "010011010", "010111010", "011111010", "010001110", "010101110", "000011110", "010011110", "011011110", "010111110", "011111110", "111100001", "110010001", "110110001", "111110001", "110100011", "101100011", "111100011", "010010011", "110010011", "100110011", "110110011", "101110011", "111110011", "010011011", "010010111", "110010111", "010011111", "110011111"]
lift X4 + 8 pts, maximal within base x cube, tr2 | n=12 | 43 concepts | VC 2 | TIMEOUT 60.0s samples=?
lift X4 + 8 tr2 COMPLEMENT | n=12 | 43 concepts | VC 2 | SCHEME 1.5s samples=550
lift X4 + 8 pts, maximal within base x cube, tr3 | n=12 | 50 concepts | VC 2 | SCHEME 2.2s samples=1164
lift X4 + 8 pts, maximal within base x cube, tr4 | n=12 | 53 concepts | VC 2 | TIMEOUT 60.0s samples=?
lift X4 + 8 tr4 COMPLEMENT | n=12 | 53 concepts | VC 2 | SCHEME 53.5s samples=16658
lift X4 + 8 pts, maximal within base x cube, tr5 | n=12 | 48 concepts | VC 2 | TIMEOUT 60.0s samples=?
lift X4 + 8 tr5 COMPLEMENT | n=12 | 48 concepts | VC 2 | SCHEME 0.9s samples=425
layers K=[0, 1, 2] | n=6 | 22 concepts | VC 2 | SCHEME 0.5s samples=0
layers K=[0, 1, 6] | n=6 | 8 concepts | VC 2 | SCHEME 0.6s samples=55
layers K=[0, 5, 6] | n=6 | 8 concepts | VC 2 | SCHEME 0.4s samples=30
layers K=[4, 5, 6] | n=6 | 22 concepts | VC 2 | SCHEME 0.5s samples=20
layers K=[0, 1, 2] | n=7 | 29 concepts | VC 2 | SCHEME 0.5s samples=0
layers K=[0, 1, 7] | n=7 | 9 concepts | VC 2 | SCHEME 0.5s samples=102
layers K=[0, 6, 7] | n=7 | 9 concepts | VC 2 | SCHEME 0.5s samples=45
layers K=[5, 6, 7] | n=7 | 29 concepts | VC 2 | SCHEME 0.6s samples=20
layers K=[0, 1, 2] | n=8 | 37 concepts | VC 2 | SCHEME 0.5s samples=0
layers K=[0, 1, 8] | n=8 | 10 concepts | VC 2 | SCHEME 0.5s samples=165
layers K=[0, 7, 8] | n=8 | 10 concepts | VC 2 | SCHEME 0.6s samples=66
layers K=[6, 7, 8] | n=8 | 37 concepts | VC 2 | SCHEME 0.3s samples=20
layers K=[0, 1, 2] | n=9 | 46 concepts | VC 2 | SCHEME 0.4s samples=0
layers K=[0, 1, 9] | n=9 | 11 concepts | VC 2 | SCHEME 0.7s samples=250
layers K=[0, 8, 9] | n=9 | 11 concepts | VC 2 | SCHEME 0.6s samples=94
layers K=[7, 8, 9] | n=9 | 46 concepts | VC 2 | SCHEME 0.5s samples=20
layers K=[0, 1, 2] | n=10 | 56 concepts | VC 2 | SCHEME 0.4s samples=0
layers K=[0, 1, 10] | n=10 | 12 concepts | VC 2 | SCHEME 0.7s samples=358
layers K=[0, 9, 10] | n=10 | 12 concepts | VC 2 | SCHEME 0.9s samples=130
layers K=[8, 9, 10] | n=10 | 56 concepts | VC 2 | SCHEME 0.4s samples=20
layers K=[0, 1, 2] | n=11 | 67 concepts | VC 2 | SCHEME 0.5s samples=0
layers K=[0, 1, 11] | n=11 | 13 concepts | VC 2 | SCHEME 1.2s samples=494
layers K=[0, 10, 11] | n=11 | 13 concepts | VC 2 | SCHEME 1.3s samples=175
layers K=[9, 10, 11] | n=11 | 67 concepts | VC 2 | SCHEME 0.7s samples=20
pairs-only screen (necessary condition: no size-2 scheme => no pairs-only scheme): X4-lifts n=8..11, 60 classes | 26..43 concepts | VC 2 | all 60 have a pairs-only scheme (arbitrary hypotheses) -> all have size-2 schemes
pairs-only screen: C5(Warmuth)-lifts n=8..11, 60 classes | VC 2 | all 60 have a pairs-only scheme -> size-2 schemes
S_n-invariant (unions of weight layers), all maximal layer unions n=6..11 | 8..67 concepts | VC 2 | all SCHEME <1.5s
CEGAR-bins n=6 (complete search over all VC<=2 classes on 6 points containing 0): outer UNSAT after 8 classes, 1 bin, 8s -> reproduces 'no counterexample on <=6 points'
climb n=10 seed=2 (objective = lazy samples, min over class/complement; noisy proxy) | n=10 | ~51 concepts | VC 2 | SCHEME at every step, best min-samples=365 after 240 steps, stopped
CEGAR-bins n=7 seed2 maxbin=85: bin decisions too slow (stalled at it=3), stopped
cyclic maximal-orbit-union tr0 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=396
cyclicD maximal-orbit-union tr0 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.2s samples=172
cyclic maximal-orbit-union tr1 | n=9 | 31 concepts | VC 2 | SCHEME 0.5s samples=74
cyclicD maximal-orbit-union tr1 | n=9 | 37 concepts | VC 2 | SCHEME 0.6s samples=83
cyclic maximal-orbit-union tr2 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.8s samples=396
cyclicD maximal-orbit-union tr2 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 0.7s samples=376
cyclic maximal-orbit-union tr3 | n=9 | 22 concepts | VC 2 | SCHEME 0.5s samples=86
cyclicD maximal-orbit-union tr3 | n=9 | 40 concepts | VC 2 | SCHEME 0.4s samples=42
cyclic maximal-orbit-union tr4 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.8s samples=402
cyclicD maximal-orbit-union tr4 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=180
cyclic maximal-orbit-union tr5 | n=9 | 37 concepts | VC 2 | SCHEME 0.5s samples=79
cyclicD maximal-orbit-union tr5 | n=9 | 46 concepts | VC 2 | SCHEME 0.7s samples=137
cyclic maximal-orbit-union tr6 +0,1 | n=9 | 14 concepts | VC 2 | SCHEME 0.6s samples=127
cyclicD maximal-orbit-union tr6 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.7s samples=382
cyclicD maximal-orbit-union tr7 | n=9 | 46 concepts | VC 2 | SCHEME 0.4s samples=35
cyclic maximal-orbit-union tr7 | n=9 | 29 concepts | VC 2 | SCHEME 1.2s samples=180
cyclicD maximal-orbit-union tr8 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=172
cyclic maximal-orbit-union tr8 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.0s samples=176
cyclicD maximal-orbit-union tr9 | n=9 | 46 concepts | VC 2 | SCHEME 1.0s samples=536
cyclic maximal-orbit-union tr9 | n=9 | 46 concepts | VC 2 | SCHEME 1.0s samples=533
cyclicD maximal-orbit-union tr10 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 0.8s samples=379
cyclic maximal-orbit-union tr10 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.0s samples=172
cyclicD maximal-orbit-union tr11 | n=9 | 46 concepts | VC 2 | SCHEME 0.7s samples=136
cyclicD maximal-orbit-union tr12 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.7s samples=396
cyclic maximal-orbit-union tr11 | n=9 | 46 concepts | VC 2 | SCHEME 0.9s samples=561
cyclicD maximal-orbit-union tr13 | n=9 | 40 concepts | VC 2 | SCHEME 1.0s samples=525
cyclic maximal-orbit-union tr12 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.0s samples=172
cyclicD maximal-orbit-union tr14 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=172
cyclic maximal-orbit-union tr13 | n=9 | 46 concepts | VC 2 | SCHEME 0.9s samples=555
cyclicD maximal-orbit-union tr15 | n=9 | 46 concepts | VC 2 | SCHEME 1.1s samples=550
cyclic maximal-orbit-union tr14 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 0.9s samples=159
cyclicD maximal-orbit-union tr16 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.8s samples=382
cyclic maximal-orbit-union tr15 | n=9 | 46 concepts | VC 2 | SCHEME 1.0s samples=545
cyclicD maximal-orbit-union tr17 | n=9 | 40 concepts | VC 2 | SCHEME 0.9s samples=525
cyclic maximal-orbit-union tr16 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=176
cyclicD maximal-orbit-union tr18 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 0.8s samples=366
cyclic maximal-orbit-union tr17 | n=9 | 46 concepts | VC 2 | SCHEME 0.4s samples=60
cyclic maximal-orbit-union tr18 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.7s samples=396
cyclicD maximal-orbit-union tr19 | n=9 | 25 concepts | VC 2 | SCHEME 0.8s samples=416
cyclicD maximal-orbit-union tr20 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.8s samples=382
cyclic maximal-orbit-union tr19 | n=9 | 46 concepts | VC 2 | SCHEME 1.0s samples=533
cyclicD maximal-orbit-union tr21 | n=9 | 37 concepts | VC 2 | SCHEME 0.6s samples=82
cyclic maximal-orbit-union tr20 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.7s samples=402
cyclicD maximal-orbit-union tr22 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.8s samples=396
cyclic maximal-orbit-union tr21 | n=9 | 46 concepts | VC 2 | SCHEME 0.9s samples=542
cyclicD maximal-orbit-union tr23 | n=9 | 37 concepts | VC 2 | SCHEME 0.7s samples=526
cyclic maximal-orbit-union tr22 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=176
cyclicD maximal-orbit-union tr24 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.0s samples=176
cyclic maximal-orbit-union tr23 | n=9 | 46 concepts | VC 2 | SCHEME 1.0s samples=542
cyclicD maximal-orbit-union tr25 | n=9 | 46 concepts | VC 2 | SCHEME 0.6s samples=137
cyclic maximal-orbit-union tr24 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 0.8s samples=159
cyclicD maximal-orbit-union tr26 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.0s samples=176
cyclic maximal-orbit-union tr25 | n=9 | 46 concepts | VC 2 | SCHEME 0.9s samples=558
cyclicD maximal-orbit-union tr27 | n=9 | 46 concepts | VC 2 | SCHEME 0.8s samples=533
cyclic maximal-orbit-union tr26 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.0s samples=402
cyclicD maximal-orbit-union tr28 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.1s samples=180
cyclic maximal-orbit-union tr27 | n=9 | 46 concepts | VC 2 | SCHEME 0.5s samples=49
cyclicD maximal-orbit-union tr29 | n=9 | 37 concepts | VC 2 | SCHEME 0.5s samples=82
cyclic maximal-orbit-union tr28 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=172
cyclicD maximal-orbit-union tr30 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 0.7s samples=159
cyclic maximal-orbit-union tr29 | n=9 | 46 concepts | VC 2 | SCHEME 0.5s samples=56
cyclicD maximal-orbit-union tr31 | n=9 | 46 concepts | VC 2 | SCHEME 0.6s samples=136
cyclic maximal-orbit-union tr30 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.8s samples=396
cyclicD maximal-orbit-union tr32 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.1s samples=180
cyclicD maximal-orbit-union tr33 | n=9 | 22 concepts | VC 2 | SCHEME 0.4s samples=86
cyclic maximal-orbit-union tr31 | n=9 | 37 concepts | VC 2 | SCHEME 1.0s samples=544
cyclicD maximal-orbit-union tr34 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=382
cyclic maximal-orbit-union tr32 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.7s samples=382
cyclicD maximal-orbit-union tr35 | n=9 | 22 concepts | VC 2 | SCHEME 0.5s samples=88
cyclic maximal-orbit-union tr33 | n=9 | 14 concepts | VC 2 | SCHEME 0.6s samples=127
cyclicD maximal-orbit-union tr36 +0,1 | n=9 | 14 concepts | VC 2 | SCHEME 0.6s samples=127
cyclic maximal-orbit-union tr34 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.9s samples=176
cyclicD maximal-orbit-union tr37 | n=9 | 16 concepts | VC 2 | SCHEME 0.5s samples=89
cyclic maximal-orbit-union tr35 | n=9 | 46 concepts | VC 2 | SCHEME 0.6s samples=137
cyclicD maximal-orbit-union tr38 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.7s samples=396
cyclic maximal-orbit-union tr36 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 0.8s samples=176
cyclicD maximal-orbit-union tr39 | n=9 | 23 concepts | VC 2 | SCHEME 0.6s samples=366
cyclic maximal-orbit-union tr37 | n=9 | 46 concepts | VC 2 | SCHEME 0.6s samples=70
cyclic maximal-orbit-union tr38 +0,1 | n=9 | 14 concepts | VC 2 | SCHEME 0.6s samples=127
cyclic maximal-orbit-union tr39 | n=9 | 46 concepts | VC 2 | SCHEME 1.2s samples=530
cyclic maximal-orbit-union tr40 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.2s samples=396
cyclicD maximal-orbit-union tr0 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 4.8s samples=1698
cyclic maximal-orbit-union tr41 | n=9 | 37 concepts | VC 2 | SCHEME 1.0s samples=510
cyclicD maximal-orbit-union tr1 | n=10 | 21 concepts | VC 2 | SCHEME 0.8s samples=307
cyclic maximal-orbit-union tr42 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.4s samples=180
cyclic maximal-orbit-union tr43 | n=9 | 46 concepts | VC 2 | SCHEME 1.3s samples=537
cyclic maximal-orbit-union tr44 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.2s samples=172
cyclic maximal-orbit-union tr45 | n=9 | 16 concepts | VC 2 | SCHEME 0.7s samples=277
cyclic maximal-orbit-union tr46 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.1s samples=396
cyclic maximal-orbit-union tr47 | n=9 | 46 concepts | VC 2 | SCHEME 1.2s samples=521
cyclic maximal-orbit-union tr48 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.4s samples=172
cyclic maximal-orbit-union tr49 | n=9 | 46 concepts | VC 2 | SCHEME 0.7s samples=59
cyclic maximal-orbit-union tr50 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 1.0s samples=159
cyclic maximal-orbit-union tr51 | n=9 | 46 concepts | VC 2 | SCHEME 1.2s samples=540
cyclic maximal-orbit-union tr52 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 1.2s samples=170
cyclic maximal-orbit-union tr53 | n=9 | 46 concepts | VC 2 | SCHEME 0.6s samples=40
cyclic maximal-orbit-union tr54 +0,1 | n=9 | 29 concepts | VC 2 | SCHEME 1.2s samples=176
cyclic maximal-orbit-union tr55 | n=9 | 31 concepts | VC 2 | SCHEME 1.2s samples=498
cyclic maximal-orbit-union tr56 +0,1 | n=9 | 23 concepts | VC 2 | SCHEME 0.8s samples=379
cyclicD maximal-orbit-union tr2 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 16.7s samples=3656
cyclic maximal-orbit-union tr57 | n=9 | 37 concepts | VC 2 | SCHEME 1.3s samples=526
cyclic maximal-orbit-union tr58 +0,1 | n=9 | 14 concepts | VC 2 | SCHEME 0.9s samples=127
cyclicD maximal-orbit-union tr3 | n=10 | 56 concepts | VC 2 | SCHEME 2.4s samples=822
cyclic maximal-orbit-union tr59 | n=9 | 46 concepts | VC 2 | SCHEME 0.8s samples=52
cyclic maximal-orbit-union tr0 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 1.0s samples=492
cyclicD maximal-orbit-union tr4 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 2.0s samples=614
cyclic maximal-orbit-union tr1 | n=10 | 56 concepts | VC 2 | SCHEME 0.9s samples=40
cyclic maximal-orbit-union tr2 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 1.1s samples=492
cyclicD maximal-orbit-union tr5 | n=10 | 56 concepts | VC 2 | SCHEME 2.3s samples=735
cyclicD maximal-orbit-union tr6 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 21.7s samples=5001
AG(2,4) lines maximalized seed1 | n=16 | 136 concepts | VC 2 | SCHEME 203.2s samples=4456
cyclic maximal-orbit-union tr3 | n=10 | 31 concepts | VC 2 | SCHEME 35.4s samples=6855
cyclicD maximal-orbit-union tr7 | n=10 | 42 concepts | VC 2 | SCHEME 21.4s samples=5001
cyclicD maximal-orbit-union tr8 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 1.1s samples=491
cyclicD maximal-orbit-union tr9 | n=10 | 56 concepts | VC 2 | SCHEME 2.0s samples=735
cyclicD maximal-orbit-union tr10 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 2.0s samples=605
cyclic maximal-orbit-union tr4 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 15.1s samples=3656
cyclicD maximal-orbit-union tr11 | n=10 | 29 concepts | VC 2 | SCHEME 2.0s samples=551
cyclic maximal-orbit-union tr5 | n=10 | 51 concepts | VC 2 | SCHEME 2.7s samples=814
cyclicD maximal-orbit-union tr12 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 2.2s samples=672
cyclic maximal-orbit-union tr6 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 2.1s samples=605
cyclicD maximal-orbit-union tr13 | n=10 | 51 concepts | VC 2 | SCHEME 2.5s samples=845
cyclic maximal-orbit-union tr7 | n=10 | 56 concepts | VC 2 | SCHEME 2.6s samples=785
cyclic maximal-orbit-union tr8 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 2.5s samples=672
cyclic maximal-orbit-union tr9 | n=10 | 56 concepts | VC 2 | SCHEME 2.6s samples=785
cyclicD maximal-orbit-union tr14 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 7.9s samples=1698
cyclic maximal-orbit-union tr10 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 2.3s samples=491
cyclic maximal-orbit-union tr11 | n=10 | 31 concepts | VC 2 | SCHEME 2.9s samples=819
cyclicD maximal-orbit-union tr15 | n=10 | 56 concepts | VC 2 | SCHEME 4.3s samples=840
cyclicD maximal-orbit-union tr16 +0,1 | n=10 | 37 concepts | VC 2 | SCHEME 1.6s samples=618
cyclicD maximal-orbit-union tr17 | n=10 | 51 concepts | VC 2 | SCHEME 1.8s samples=814
cyclicD maximal-orbit-union tr18 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 2.4s samples=272
cyclicD maximal-orbit-union tr19 | n=10 | 56 concepts | VC 2 | SCHEME 0.9s samples=57
cyclic maximal-orbit-union tr12 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 18.0s samples=3830
cyclic maximal-orbit-union tr13 | n=10 | 56 concepts | VC 2 | SCHEME 1.9s samples=812
cyclic maximal-orbit-union tr14 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 1.3s samples=599
cyclic maximal-orbit-union tr15 | n=10 | 24 concepts | VC 2 | SCHEME 13.3s samples=3656
cyclic maximal-orbit-union tr16 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 1.1s samples=481
cyclicD maximal-orbit-union tr20 +0,1 | n=10 | 37 concepts | VC 2 | SCHEME 28.7s samples=5442
cyclic maximal-orbit-union tr17 | n=10 | 56 concepts | VC 2 | SCHEME 0.8s samples=57
cyclic maximal-orbit-union tr18 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 1.0s samples=481
cyclic maximal-orbit-union tr19 | n=10 | 56 concepts | VC 2 | SCHEME 0.8s samples=53
cyclicD maximal-orbit-union tr21 | n=10 | 24 concepts | VC 2 | SCHEME 4.9s samples=1698
cyclic maximal-orbit-union tr20 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 4.9s samples=1698
cyclic maximal-orbit-union tr21 | n=10 | 46 concepts | VC 2 | SCHEME 0.7s samples=91
cyclic maximal-orbit-union tr22 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 1.5s samples=249
cyclic maximal-orbit-union tr23 | n=10 | 51 concepts | VC 2 | SCHEME 2.3s samples=812
cyclicD maximal-orbit-union tr22 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 15.2s samples=3656
cyclicD maximal-orbit-union tr23 | n=10 | 56 concepts | VC 2 | SCHEME 2.4s samples=822
cyclicD maximal-orbit-union tr24 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 1.4s samples=558
cyclicD maximal-orbit-union tr25 | n=10 | 36 concepts | VC 2 | SCHEME 1.1s samples=177
cyclicD maximal-orbit-union tr26 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 1.6s samples=272
cyclicD maximal-orbit-union tr27 | n=10 | 51 concepts | VC 2 | SCHEME 2.0s samples=833
cyclicD maximal-orbit-union tr28 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 1.6s samples=614
cyclicD maximal-orbit-union tr29 | n=10 | 46 concepts | VC 2 | SCHEME 0.6s samples=83
cyclic maximal-orbit-union tr24 +0,1 | n=10 | 37 concepts | VC 2 | SCHEME 23.1s samples=5035
cyclic maximal-orbit-union tr25 | n=10 | 56 concepts | VC 2 | SCHEME 2.0s samples=856
cyclic maximal-orbit-union tr26 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 1.5s samples=644
cyclic maximal-orbit-union tr27 | n=10 | 46 concepts | VC 2 | SCHEME 0.8s samples=83
cyclicD maximal-orbit-union tr30 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 24.4s samples=5001
cyclicD maximal-orbit-union tr31 | n=10 | 42 concepts | VC 2 | SCHEME 2.2s samples=644
cyclic maximal-orbit-union tr28 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 20.6s samples=3656
cyclicD maximal-orbit-union tr32 +0,1 | n=10 | 29 concepts | VC 2 | SCHEME 2.7s samples=561
cyclic maximal-orbit-union tr29 | n=10 | 31 concepts | VC 2 | SCHEME 2.3s samples=637
cyclicD maximal-orbit-union tr33 | n=10 | 24 concepts | VC 2 | SCHEME 1.8s samples=491
cyclic maximal-orbit-union tr30 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 2.5s samples=644
cyclic maximal-orbit-union tr31 | n=10 | 56 concepts | VC 2 | SCHEME 2.9s samples=856
cyclic maximal-orbit-union tr32 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 2.8s samples=272
cyclic maximal-orbit-union tr33 | n=10 | 56 concepts | VC 2 | SCHEME 1.2s samples=58
cyclic maximal-orbit-union tr34 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 2.1s samples=644
cyclic maximal-orbit-union tr35 | n=10 | 56 concepts | VC 2 | SCHEME 3.5s samples=795
cyclic maximal-orbit-union tr36 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 8.6s samples=1698
cyclic maximal-orbit-union tr37 | n=10 | 46 concepts | VC 2 | SCHEME 3.6s samples=799
cyclic maximal-orbit-union tr38 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 3.2s samples=272
cyclic maximal-orbit-union tr39 | n=10 | 56 concepts | VC 2 | SCHEME 3.2s samples=847
cyclic maximal-orbit-union tr40 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 2.1s samples=485
cyclic maximal-orbit-union tr41 | n=10 | 56 concepts | VC 2 | SCHEME 1.9s samples=93
CEGAR-bins n=7 without full symmetry (seeds 0,1,3; 0/30 random perms x 128 translations per table): 85 bins at it=325 / 39 bins at it=225 / 14 bins at it=50, new-bin rate ~0.2 per class, stopped in favour of the full-symmetry version
cyclicD maximal-orbit-union tr34 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 57.6s samples=6429
cyclicD maximal-orbit-union tr35 | n=10 | 56 concepts | VC 2 | SCHEME 0.5s samples=143
cyclic maximal-orbit-union tr42 +0,1 | n=10 | 29 concepts | VC 2 | SCHEME 19.8s samples=5116
cyclic maximal-orbit-union tr43 | n=10 | 20 concepts | VC 2 | SCHEME 4.2s samples=2691
cyclicD maximal-orbit-union tr36 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 7.1s samples=3656
cyclic maximal-orbit-union tr44 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 1.0s samples=672
cyclicD maximal-orbit-union tr37 | n=10 | 46 concepts | VC 2 | SCHEME 0.5s samples=98
cyclic maximal-orbit-union tr45 | n=10 | 56 concepts | VC 2 | SCHEME 1.1s samples=812
cyclicD maximal-orbit-union tr38 +0,1 | n=10 | 32 concepts | VC 2 | SCHEME 0.6s samples=558
cyclic maximal-orbit-union tr46 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 0.8s samples=265
cyclicD maximal-orbit-union tr39 | n=10 | 51 concepts | VC 2 | SCHEME 1.1s samples=833
cyclic maximal-orbit-union tr47 | n=10 | 56 concepts | VC 2 | SCHEME 0.5s samples=100
cyclicD maximal-orbit-union tr0 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.4s samples=878
cyclicD maximal-orbit-union tr1 | n=11 | 67 concepts | VC 2 | SCHEME 0.5s samples=34
cyclicD maximal-orbit-union tr2 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.4s samples=897
cyclicD maximal-orbit-union tr3 | n=11 | 67 concepts | VC 2 | SCHEME 0.8s samples=237
cyclicD maximal-orbit-union tr4 +0,1 | n=11 | 35 concepts | VC 2 | SCHEME 1.2s samples=745
cyclicD maximal-orbit-union tr5 | n=11 | 56 concepts | VC 2 | SCHEME 1.4s samples=1136
cyclic maximal-orbit-union tr48 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 20.8s samples=6429
cyclic maximal-orbit-union tr49 | n=10 | 26 concepts | VC 2 | SCHEME 0.4s samples=172
cyclic maximal-orbit-union tr50 +0,1 | n=10 | 24 concepts | VC 2 | SCHEME 2.5s samples=1698
cyclic maximal-orbit-union tr51 | n=10 | 20 concepts | VC 2 | SCHEME 0.8s samples=810
cyclic maximal-orbit-union tr52 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 0.9s samples=672
cyclic maximal-orbit-union tr53 | n=10 | 56 concepts | VC 2 | SCHEME 1.1s samples=801
cyclic maximal-orbit-union tr54 +0,1 | n=10 | 37 concepts | VC 2 | SCHEME 9.8s samples=5035
cyclic maximal-orbit-union tr55 | n=10 | 56 concepts | VC 2 | SCHEME 0.4s samples=55
cyclic maximal-orbit-union tr56 +0,1 | n=10 | 22 concepts | VC 2 | SCHEME 0.6s samples=485
cyclic maximal-orbit-union tr57 | n=10 | 31 concepts | VC 2 | SCHEME 0.9s samples=848
cyclic maximal-orbit-union tr58 +0,1 | n=10 | 42 concepts | VC 2 | SCHEME 0.9s samples=672
cyclic maximal-orbit-union tr59 | n=10 | 46 concepts | VC 2 | SCHEME 0.4s samples=83
cyclicD maximal-orbit-union tr6 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 44.8s samples=11182
cyclicD maximal-orbit-union tr7 | n=11 | 56 concepts | VC 2 | SCHEME 0.5s samples=92
cyclicD maximal-orbit-union tr8 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.3s samples=897
cyclicD maximal-orbit-union tr9 | n=11 | 56 concepts | VC 2 | SCHEME 0.5s samples=87
cyclic maximal-orbit-union tr0 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 56.4s samples=11319
cyclic maximal-orbit-union tr1 | n=11 | 67 concepts | VC 2 | SCHEME 0.9s samples=87
cyclic maximal-orbit-union tr2 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 2.1s samples=897
cyclic maximal-orbit-union tr3 | n=11 | 67 concepts | VC 2 | SCHEME 2.9s samples=1170
cyclicD maximal-orbit-union tr10 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 64.3s samples=11182
cyclicD maximal-orbit-union tr11 | n=11 | 67 concepts | VC 2 | SCHEME 1.4s samples=256
cyclicD maximal-orbit-union tr12 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 2.0s samples=918
cyclicD maximal-orbit-union tr13 | n=11 | 67 concepts | VC 2 | SCHEME 1.0s samples=69
cyclicD maximal-orbit-union tr14 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 2.1s samples=897
cyclicD maximal-orbit-union tr15 | n=11 | 67 concepts | VC 2 | SCHEME 1.3s samples=237
cyclicD maximal-orbit-union tr16 +0,1 | n=11 | 35 concepts | VC 2 | SCHEME 1.5s samples=788
cyclicD maximal-orbit-union tr17 | n=11 | 67 concepts | VC 2 | SCHEME 2.3s samples=1021
cyclicD maximal-orbit-union tr18 +0,1 | n=11 | 35 concepts | VC 2 | SCHEME 1.5s samples=745
cyclicD maximal-orbit-union tr19 | n=11 | 67 concepts | VC 2 | SCHEME 2.3s samples=1108
cyclic maximal-orbit-union tr4 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 85.1s samples=11366
cyclic maximal-orbit-union tr5 | n=11 | 56 concepts | VC 2 | SCHEME 2.3s samples=1127
cyclicD maximal-orbit-union tr20 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 63.0s samples=9721
cyclicD maximal-orbit-union tr21 | n=11 | 67 concepts | VC 2 | SCHEME 1.4s samples=146
cyclicD maximal-orbit-union tr22 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 2.2s samples=918
cyclicD maximal-orbit-union tr23 | n=11 | 67 concepts | VC 2 | SCHEME 1.1s samples=147
cyclicD maximal-orbit-union tr24 +0,1 | n=11 | 35 concepts | VC 2 | SCHEME 1.7s samples=739
cyclicD maximal-orbit-union tr25 | n=11 | 67 concepts | VC 2 | SCHEME 2.7s samples=1169
cyclicD maximal-orbit-union tr26 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.9s samples=897
cyclicD maximal-orbit-union tr27 | n=11 | 67 concepts | VC 2 | SCHEME 0.8s samples=56
cyclicD maximal-orbit-union tr28 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 51.1s samples=9721
cyclicD maximal-orbit-union tr29 | n=11 | 67 concepts | VC 2 | SCHEME 0.8s samples=237
cyclicD maximal-orbit-union tr30 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.4s samples=897
cyclicD maximal-orbit-union tr31 | n=11 | 67 concepts | VC 2 | SCHEME 0.6s samples=32
cyclic maximal-orbit-union tr6 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 80.4s samples=11833
cyclic maximal-orbit-union tr7 | n=11 | 67 concepts | VC 2 | SCHEME 0.6s samples=62
cyclic maximal-orbit-union tr8 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.9s samples=918
cyclic maximal-orbit-union tr9 | n=11 | 67 concepts | VC 2 | SCHEME 0.7s samples=103
cyclicD maximal-orbit-union tr32 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 63.0s samples=11366
cyclicD maximal-orbit-union tr33 | n=11 | 67 concepts | VC 2 | SCHEME 1.9s samples=1177
cyclicD maximal-orbit-union tr34 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.5s samples=897
cyclicD maximal-orbit-union tr35 | n=11 | 35 concepts | VC 2 | SCHEME 1.2s samples=747
cyclicD maximal-orbit-union tr36 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.6s samples=918
cyclicD maximal-orbit-union tr37 | n=11 | 67 concepts | VC 2 | SCHEME 0.6s samples=84
cyclic (Z_n) maximal orbit unions, random greedy, n=9..11, 60 trials each (seed 500): 130 classes so far | VC 2 | all SCHEME, no TIMEOUT
dihedral (D_n) maximal orbit unions, n=9..11, 40 trials each (seed 900): 118 classes so far | VC 2 | all SCHEME
AG(2,4) lines maximalized seed1 | n=16 | 136 concepts | VC 2 | SCHEME 203s samples=4456 (seed0 earlier TIMEOUT at 120s was budget only)
CEGAR n=7 with full symmetry (lazy symmetric-image cuts over all 5040 perms x 128 translations, lex-leader on transpositions, seed table = weight<=3 ball): running; at it=1900 only 5 tables were needed, all other classes fell inside a symmetric image of a served set
cyclic maximal-orbit-union tr10 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 69.2s samples=11833
cyclic maximal-orbit-union tr11 | n=11 | 67 concepts | VC 2 | SCHEME 0.5s samples=72
cyclic maximal-orbit-union tr12 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 56.0s samples=11366
cyclicD maximal-orbit-union tr38 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 61.5s samples=11833
cyclicD maximal-orbit-union tr39 | n=11 | 67 concepts | VC 2 | SCHEME 1.8s samples=1179
cyclic maximal-orbit-union tr13 | n=11 | 67 concepts | VC 2 | SCHEME 1.9s samples=1193
cyclic maximal-orbit-union tr14 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.3s samples=918
cyclic maximal-orbit-union tr15 | n=11 | 67 concepts | VC 2 | SCHEME 1.5s samples=1145
cyclic maximal-orbit-union tr16 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.3s samples=897
cyclic maximal-orbit-union tr17 | n=11 | 67 concepts | VC 2 | SCHEME 0.7s samples=147
cyclic maximal-orbit-union tr18 +0,1 | n=11 | 35 concepts | VC 2 | SCHEME 1.8s samples=300
cyclic maximal-orbit-union tr19 | n=11 | 67 concepts | VC 2 | SCHEME 4.6s samples=2714
cyclic maximal-orbit-union tr20 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.3s samples=869
cyclic maximal-orbit-union tr21 | n=11 | 67 concepts | VC 2 | SCHEME 0.5s samples=59
cyclic maximal-orbit-union tr22 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 43.3s samples=11319
cyclic maximal-orbit-union tr23 | n=11 | 67 concepts | VC 2 | SCHEME 2.4s samples=1133
cyclic maximal-orbit-union tr24 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.7s samples=897
cyclic maximal-orbit-union tr25 | n=11 | 67 concepts | VC 2 | SCHEME 0.9s samples=124
cyclic maximal-orbit-union tr26 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 53.8s samples=11182
cyclic maximal-orbit-union tr27 | n=11 | 67 concepts | VC 2 | SCHEME 1.8s samples=1174
cyclic maximal-orbit-union tr28 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 51.0s samples=11319
cyclic maximal-orbit-union tr29 | n=11 | 67 concepts | VC 2 | SCHEME 0.7s samples=118
cyclic maximal-orbit-union tr30 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.5s samples=897
cyclic maximal-orbit-union tr31 | n=11 | 67 concepts | VC 2 | SCHEME 0.7s samples=108
cyclic maximal-orbit-union tr32 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.3s samples=878
cyclic maximal-orbit-union tr33 | n=11 | 46 concepts | VC 2 | SCHEME 47.4s samples=11319
cyclic maximal-orbit-union tr34 +0,1 | n=11 | 35 concepts | VC 2 | SCHEME 41.9s samples=8384
cyclic maximal-orbit-union tr35 | n=11 | 56 concepts | VC 2 | SCHEME 1.2s samples=105
cyclic maximal-orbit-union tr36 +0,1 | n=11 | 35 concepts | VC 2 | SCHEME 1.3s samples=747
cyclic maximal-orbit-union tr37 | n=11 | 67 concepts | VC 2 | SCHEME 1.0s samples=260
cyclic maximal-orbit-union tr38 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 50.7s samples=11319
cyclic maximal-orbit-union tr39 | n=11 | 67 concepts | VC 2 | SCHEME 0.5s samples=59
cyclic maximal-orbit-union tr40 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.7s samples=897
cyclic maximal-orbit-union tr41 | n=11 | 67 concepts | VC 2 | SCHEME 2.2s samples=1166
cyclic maximal-orbit-union tr42 +0,1 | n=11 | 35 concepts | VC 2 | SCHEME 31.6s samples=8384
cyclic maximal-orbit-union tr43 | n=11 | 67 concepts | VC 2 | SCHEME 2.2s samples=1159
cyclic maximal-orbit-union tr44 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 66.0s samples=11319
cyclic maximal-orbit-union tr45 | n=11 | 67 concepts | VC 2 | SCHEME 0.8s samples=125
cyclic maximal-orbit-union tr46 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.7s samples=897
cyclic maximal-orbit-union tr47 | n=11 | 67 concepts | VC 2 | SCHEME 0.9s samples=147
cyclic maximal-orbit-union tr48 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 56.9s samples=11319
cyclic maximal-orbit-union tr49 | n=11 | 67 concepts | VC 2 | SCHEME 2.3s samples=1021
cyclic maximal-orbit-union tr50 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.7s samples=918
cyclic maximal-orbit-union tr51 | n=11 | 67 concepts | VC 2 | SCHEME 2.3s samples=1168
cyclic maximal-orbit-union tr52 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.6s samples=897
cyclic maximal-orbit-union tr53 | n=11 | 67 concepts | VC 2 | SCHEME 1.9s samples=1139
cyclic maximal-orbit-union tr54 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.5s samples=869
cyclic maximal-orbit-union tr55 | n=11 | 67 concepts | VC 2 | SCHEME 0.7s samples=92
cyclic maximal-orbit-union tr56 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 1.6s samples=878
cyclic maximal-orbit-union tr57 | n=11 | 56 concepts | VC 2 | SCHEME 0.7s samples=105
cyclic maximal-orbit-union tr58 +0,1 | n=11 | 46 concepts | VC 2 | SCHEME 52.1s samples=9721
cyclic maximal-orbit-union tr59 | n=11 | 67 concepts | VC 2 | SCHEME 0.6s samples=58
cyclic Z_n/D_n orbit-union runs (n=9..11): 180 + 120 classes, all SCHEME, no TIMEOUT; stopped at 17:51 to free CPU
CEGAR n=7 status at 17:59 (INCOMPLETE): lex+lazy-symmetric runs: seed6 it=11025 classes, 5 tables, outer still SAT; seed7 it=9475 classes, 4 tables, outer still SAT. Full-closure run (all 645k images per table): it=12 bins=5 tables, outer still SAT. No class without a scheme found among any proposed class.
```
