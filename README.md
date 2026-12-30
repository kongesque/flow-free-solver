# Flow Free Solver

Solves Flow Free and Numberlink puzzles in your browser, usually in milliseconds.

**[Open the solver](https://flow.kongesque.com/)**

<p align="center">
  <img src="./assets/demos/bridges-19x19.gif" alt="Solving a 19×19 Flow Free Bridges puzzle" width="800">
  <br>
  <sub>A 19×19 Bridges board with 14 colors, solved in 44 ms.</sub>
</p>

## What it solves

| Mode                     | Rules                                                      |
| ------------------------ | ---------------------------------------------------------- |
| **Classic / Numberlink** | Connect the matching dots and fill every cell              |
| **Walls / Courtyard**    | Paths cannot cross the walls between cells                 |
| **Bridges**              | Two colors can cross on a bridge                           |
| **Warps**                | Paths can leave one edge and come back on the opposite one |

Boards go from 5×5 to 19×19, square or rectangular, with up to 16 colors. Every mode can have blocked cells, for boards with holes or odd shapes. Hex boards, and Bridges and Warps on one board, are not supported.

## How to use it

1. Choose a mode and a board size.
2. Place two dots for each color, then any walls, blocks, bridges or warps.
3. Press **Solve**.

With a keyboard, move with the arrows and place with Enter. Shift and an arrow edits a wall or warp, and Ctrl+Z (⌘Z on a Mac) undoes.

No puzzle at hand? **Generate** makes one that can be solved, but it may have more than one solution.

## How it works

The solver is written in C and runs as WebAssembly. It tries paths and gives up early on boards that can no longer be finished. If it reaches its search limit on a puzzle you entered, the Z3 solver tries for up to 30 seconds. Some hard puzzles still end without an answer.

All 28 Classic test puzzles together take about 0.2 ms on Apple Silicon, without loading and drawing. See [algorithms](docs/ALGORITHMS.md) and [benchmarks](docs/BENCHMARKS.md).

## Run it yourself

You need Node 24.

```sh
git clone https://github.com/kongesque/flow-free-solver.git
cd flow-free-solver
npm ci
npm run dev
```

To change the C solver or run the tests, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

**The C solver is for non-commercial use only.** It is adapted from [Matt Zucker's flow_solver](https://github.com/mzucker/flow_solver) and uses [CC BY-NC 2.0](https://creativecommons.org/licenses/by-nc/2.0/). For commercial use, leave out these files or ask the original author for a license:

- Everything in `native/`
- `public/wasm/flow_solver_c.mjs` and `public/wasm/flow_solver_c.wasm`
- `src/solver/logic/heuristic-solver.ts`

The rest is [MIT](LICENSE).

Some search ideas come from [Thomas Ahle's Numberlink](https://github.com/thomasahle/numberlink#how-it-works).
