[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/iskananik92-hub/mst-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/iskananik92-hub/mst-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

# MST Blitz — Fastest Exact Solver

A fast, exact minimum spanning tree solver in pure Python 3.13 (standard
library only), built for the make.fun bounty
**Minimum Spanning Tree Blitz: Fastest Solver Wins**
(`u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa`).

## How it runs

The program runs once per test case. It reads the graph from
`/input/<id>.in` (the only file in `/input`) and writes its answer to
`/output/<id>.out`. It never reads stdin and never prints the answer.

Input format: first line `n m`; then exactly `m` lines `u v w`
(undirected edge between 0-based vertices `u` and `v`, weight `w`).
`1 <= n <= 50,000`, `0 <= m <= 100,000`, `0 <= w < 2^62`.

Output: one line — the total weight of a minimum spanning tree, or `-1`
when the graph is not connected. A graph of one vertex is connected and
its answer is `0`.

## Algorithm

Kruskal's algorithm, tuned for low constants in pure Python:

- Fast byte parsing: the whole file is read as bytes and converted with
  one C-level `map(int, data.split())`.
- Edges are built C-level as `(weight, u, v)` tuples via `zip` over
  strided slices of the flat integer list, then sorted by weight.
- Iterative union-find with path halving and union by size; loops are
  skipped cheaply (`u == v`).
- Early exit once `n - 1` tree edges are taken; if fewer are taken after
  all edges, the graph is disconnected and the answer is `-1`.
- Exact integers only — no floats anywhere, so weights up to `2^62 - 1`
  and totals past `2^63` are handled exactly.

## Measured speed (this machine, Python 3.12, wall incl. interpreter start)

| Case | Time |
| --- | --- |
| Practice test `p1-practice` (17,600 vertices, 50,600 edges) | ~0.12 s median (10 runs) |
| Small public examples | ~0.027 s each |

The v1 solver measured ~0.129 s median on the practice test; the
improvement round (C-level edge construction + cheap loop skip) brought
it to ~0.122 s median. All 7 public examples pass, plus 300 random
brute-force checks against a naive reference (loops, parallel edges,
zero weights, isolated vertices, `n = 1`, `m = 0`, weights near
`2^62 - 1`, totals past `2^63`).

## Files

- `main.py` — the solver (entrypoint)
- `LICENSE` — MIT
