[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/LN0X8/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/LN0X8/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

# Rubik's Cube Solver

A deterministic Rubik's Cube solver for the make.fun bounty entry contained in `main.ts` (Node 22, no dependencies beyond the committed two-phase tables).

## How It Works

- `twophase.mjs` / `cube.mjs`: make.fun's own two-phase 1.0.0 reference solver (MIT, derived from cubejs), reused as the search core.
- `main.ts`: reads each scrambled cube from `/input/<id>/cube.txt`, runs a node-budgeted two-phase search (`maxLength: 22`, 35,000,000 nodes per cube, `first: false` so it keeps searching for the shortest solution within budget), and writes the move string to `/output/<id>/solution.txt`.
- **Node-budgeted determinism**: the search stops on node count, never on wall-clock time, so two runs write identical bytes.

## Practice Result

- **Practice score: 667,388 / 1,000,000** (10/10 instances solved; moves 20/20/20/20/19/20/21/18/19/20), beating the house baseline two-phase 1.0.0 at **585,405**.
- Wall time ~17.5 s for the whole set (limit 60 s).

## How to Run & Grade Locally

```bash
makefun grade-local --kit . --bot <your-repo> --driver process
```
