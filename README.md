# Rubik's Cube Solver

A two-phase (Kociemba-style) Rubik's Cube solver for make.fun's
rubiks-cube-solver-01 bounty. It reads every scrambled cube under
`/input/<id>/cube.txt` and writes a short move string to
`/output/<id>/solution.txt`.

## How it works

The solver works in cubie form (corner/edge permutation and orientation)
and searches in two phases:

- **Phase 1** walks the cube into the subgroup H — every edge and corner
  oriented, the middle-slice edges in the middle slice — by iterative
  deepening on the (flip, twist, slice) coordinates, guided by pruning
  tables.
- **Phase 2** solves inside H using only U, U2, U', R2, F2, D, D2, D',
  L2, B2, by iterative deepening on the (corner permutation, edge
  permutation, middle-slice permutation, parity) coordinates.

Unlike a solver that stops at the first solution it meets, this one keeps
the shortest total it finds and only accepts strictly shorter ones, within
a fixed node budget per cube. It counts nodes, never the clock, so two
runs on the same set agree byte for byte. All pruning and move tables are
built at startup from the cube's own rules — the repository ships only
code, no lookup tables.

## Run it

```sh
node main.ts
```

It runs on Node.js 22 or later, standard library only, no network. It
answers a set of 10 cubes in one run, well inside the 60-second wall
(about 11 seconds on the practice set on this machine).

## Practice result

On the kit's practice set (10 cubes, scrambles of 16–18 moves) it scores
**667,388** — average 19.7 moves per cube, all 10 solved:

| cube | moves | points |
| ---- | ----- | ------ |
| i001 | 20 | 712.0 |
| i002 | 20 | 592.0 |
| i003 | 20 | 650.0 |
| i004 | 20 | 592.0 |
| i005 | 19 | 767.3 |
| i006 | 20 | 592.0 |
| i007 | 21 | 664.4 |
| i008 | 18 | 755.6 |
| i009 | 19 | 698.6 |
| i010 | 20 | 650.0 |

The house baseline (two-phase 1.0.0, first solution of at most 22 moves)
scores 585,405 on the same set.
