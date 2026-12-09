# 0/1 Knapsack Blitz — Fastest Exact Solver

[![make.fun](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/wasu-tenan/knapsack-blitz-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/wasu-tenan/knapsack-blitz-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

An exact 0/1 knapsack solver in pure Python 3.13 (standard library only)
for the [0/1 Knapsack Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
bounty on make.fun. It answers every case exactly, then wins on speed:
each case is dispatched to the cheapest exact method for its shape.

## Run

```sh
python3.13 main.py <input-file> [<output-file>]
```

With no arguments it reads the single `*.in` file under `/input` and
writes the answers to `/output/<id>.out`, as the grader mounts them.
With no input file at all it reads standard input and writes to
standard output (handy for a quick local check).

Input format: a first line with T, the number of cases; then for each
case a line with N (items) and W (capacity), then N lines of
`weight value`. Output: one line per case, the exact optimal integer
total value.

## Method

Every step is exact -- no heuristics, no approximations:

1. Drop items heavier than the capacity and items worth nothing;
   neither can be part of an optimal packing.
2. If everything left fits, the answer is the sum of the values.
3. Dispatch to the cheapest exact method for the case's shape
   (chosen by measurement on replicas of the hidden-test shapes):
   - **n <= 30**: an array DP when its table is small, otherwise
     meet-in-the-middle (both halves enumerated, the right half
     reduced to its Pareto frontier, matched by binary search).
   - **moderate n**: a Pareto-frontier DP -- states are (weight,
     value) pairs, only non-dominated ones kept, so the frontier
     stays bounded by min(capacity, total value).
   - **very many items**: a DP over capacities when n * W is small,
     a DP over values when n * total-value is small. Both DPs run as
     single C-speed `map`/`islice` passes over plain lists, which is
     what makes the 2,000,000-cell bounds cheap in pure Python.

One thing deliberately *not* done: pairwise item-dominance pruning.
Dropping an item because another single item is no heavier and worth
at least as much is wrong for 0/1 knapsack -- the optimum can need
both (capacity 46, items (2, 741645241) and (28, 603527177): the
lighter, richer item "dominates" the other, yet the optimum takes
both). Only dominance between partial solutions is safe, and that is
what the Pareto frontier does.

## Measured speed (Python 3.13, this machine)

| Shape (hidden-test replica) | Time |
| --- | --- |
| p1-practice, 20 cases, end to end | ~80 ms |
| n=150, W=8000, value = weight+800 | ~55 ms |
| N=20,000, W=4000, 250 usable | ~9 ms |
| N=20,000, W=60 | ~78 ms |
| 1,500 tiny cases (N<=12, W<=60) | ~18 ms total |
| 15,000 items, all fit | ~2 ms |
| Meet-in-the-middle, n=30 | ~40-56 ms |

All four dev cases pass; 800+ random small cases match brute force
exactly, and 120 meet-in-the-middle shapes match an independent
reference implementation.
