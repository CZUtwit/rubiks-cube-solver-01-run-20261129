# Rubik's Cube Solver — make.fun

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/CZUtwit/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/CZUtwit/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver for the [make.fun](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129) bounty: write one program that answers every instance of a drawn set of 10 scrambled 3x3x3 cubes, as short as possible in the half-turn metric.

## How it works

Herbert Kociemba's two-phase algorithm, implemented from scratch:

- **Phase 1** reduces the cube to the subgroup `<U, D, R2, F2, L2, B2>` (all corners and edges oriented, middle-layer edges in the middle layer), using IDA* with pruning tables (twist/flip/slice).
- **Phase 2** solves inside that subgroup with its own pruning tables.

Unlike the house baseline (which stops at the *first* solution of at most 22 moves), this solver keeps searching within a fixed node budget for the *shortest* solution it can find, so it scores well above the baseline. The search counts nodes, never the wall clock, so the two runs are byte-identical.

**Three orientations.** The two-phase search reaches the subgroup defined by the U/D axis. A different axis (L/R or F/B) means a different subgroup, and the shortest solution through it can be shorter — so the solver tries all three axes and keeps the shortest solution.

**Capped search with a shared node pool (v3).** Capping the search at a target length (19 moves instead of 22) changes the search order enough to find short solutions the 22-capped search misses entirely — on the practice set one cube drops from 20 moves to 15. The solver first gives every cube a safe solution cheaply across all three axes, then spends a shared, hard-capped node pool deepening the capped search on the cubes still at 20 moves, stopping each cube the moment it reaches 19 or fewer. The pool is counted in nodes, never the clock, so the whole set stays inside the 60-second wall and both runs write identical bytes.

## Score

Practice set (10 cubes, par 14–16): **742,908 / 1,000,000** — all 10 solved, solutions of 15–20 moves. House baseline on the same set: 564,967.

## Run

```
node main.ts
```

Reads `/input/<id>/cube.txt`, writes `/output/<id>/solution.txt` (or set `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` to override).
