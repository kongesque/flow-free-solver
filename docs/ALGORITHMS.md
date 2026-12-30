# Algorithms

| Solver                   | Boards                              | Method                         |
| ------------------------ | ----------------------------------- | ------------------------------ |
| **Pruned DFS** (default) | All modes                           | Path search in C, run as Wasm  |
| **Z3 SAT**               | All modes                           | Exact constraint solving       |
| **A\***                  | Classic square boards without walls | Heuristic search in TypeScript |

All three support blocks. They run in background workers, so the editor stays responsive.

## Pruned DFS

**Classic, walls and blocks.** The search moves diagonally across the grid and tracks the open ends of unfinished paths. It makes forced moves first, and rejects cycles and mismatched colors early. Corner rules remove impossible turns. Open rectangles use precomputed patterns, and large boards with many blocks first use component and contact checks. A Classic path cannot touch itself.

**Bridges and Warps.** The board becomes a graph. A bridge has two separate lanes, and a warp adds an edge between opposite sides. Forced moves, degree checks, endpoint colors and crossing rules reject bad choices early. The search first tries paths that do not touch themselves, then allows it. Search frames are kept on the heap, because long paths overflowed the stack on mobile Safari.

The C core is adapted from [Matt Zucker's flow_solver](https://github.com/mzucker/flow_solver). The frontier search is written independently, with ideas from [Thomas Ahle's Numberlink](https://github.com/thomasahle/numberlink#how-it-works).

## When the search limit is reached

- **A puzzle you entered:** Z3 tries it for up to 30 seconds.
- **A generated puzzle:** the app shows the solution it was made from. Editing the puzzle discards that solution.

Each solver returns one solution and does not check if there are others.

## More

[Flow Free Is NP-Complete. I Built Three Solvers for It](https://www.kongesque.com/blog/flow-free-solver) explains why the puzzle is hard. It was written in 2025, so its part about the C solver describes an older version.
