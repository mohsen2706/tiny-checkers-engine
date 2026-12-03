# tiny-checkers

A checkers (English draughts) engine in a single packed Python file, built for
the make.fun competition `tiny-checkers-01-run-20261201`.

`main.py` (2,980 bytes) is the packed entrypoint, produced from the readable
source `engine.py` with the kit's `makefun compress`. It plays 8x8 English
draughts (OpenSpiel dialect: compulsory captures, multi-jumps, man crowned
ends the move) with a bitboard move generator, alpha-beta search with a
transposition table, killers + history move ordering, capture extension, and
iterative deepening under a fixed 12,000-node budget per move. The evaluation
is material (man 100, king 130) plus piece-square terms and a king-phase
endgame term. Deterministic: no clock reads, no randomness.

Practice trials (local, vs the house ladder): Elo ~1174-1240 across trials
0-2, beating depth-6 and depth-8 house engines.
