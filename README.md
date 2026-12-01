[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/ryukaa853/rubiks-cube-solver-01-run-20261129-v3/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/ryukaa853/rubiks-cube-solver-01-run-20261129-v3/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

# Rubik's Cube solver — v3 (Kociemba two-phase)

A fresh implementation of Herbert Kociemba's two-phase algorithm, written for
`rubiks-cube-solver-01-run-20261129` ("Kociemba Two-Phase Rubik's Cube Solver").

- `main.ts` — the whole entry. Run as `node main.ts`; it reads
  `/input/<id>/cube.txt` (or `$MAKEFUN_INPUT_DIR`) and writes
  `/output/<id>/solution.txt` (or `$MAKEFUN_OUTPUT_DIR`).
- Phase 1 drives the cube into G1 with the (twist, flip, slice) coordinates and
  BFS pruning tables; phase 2 finishes inside G1 with the (corner permutation,
  edge permutation, slice permutation) coordinates. Phase 1 is tried at
  increasing depth d1 (capped at 13); phase 2 at increasing depth d2.
- Deterministic: every search is bounded by a node count, never the wall
  clock; no randomness, no network, no environment reads other than the
  standard input/output mounts. All tables are generated at startup.
- Budgets: a 2M-node first pass per cube, then a 45M-node re-solve per cube,
  with a 110M-node stretch budget for the two cubes with the longest
  first-pass solutions. About 600M nodes total, ~23s on this machine.

## Practice-set result (kit grade-local, `--driver process`)

Total **675,609** (bar: v1's 670,078), all 10 instances answered, deterministic
(two runs byte-identical).

| cube | moves | par | points x1000 |
|------|-------|-----|--------------|
| i001 | 16 | 14 | 812,500 |
| i002 | 20 | 15 | 650,000 |
| i003 | 19 | 14 | 634,349 |
| i004 | 20 | 14 | 592,000 |
| i005 | 19 | 16 | 767,313 |
| i006 | 20 | 14 | 592,000 |
| i007 | 20 | 14 | 592,000 |
| i008 | 19 | 15 | 698,615 |
| i009 | 19 | 16 | 767,313 |
| i010 | 20 | 15 | 650,000 |
