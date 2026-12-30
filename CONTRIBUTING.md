# Contributing

You need Node 24 and npm. The web app is React, TypeScript and Vite.

| Command              | What it does                                        |
| -------------------- | --------------------------------------------------- |
| `npm run dev`        | Start the app                                       |
| `npm test`           | Run the unit tests                                  |
| `npm run build`      | Check types and build the app                       |
| `npm run preview`    | Serve the build                                     |
| `npm run build:wasm` | Compile the C solver                                |
| `npm run watch:wasm` | Compile the C solver after each change              |
| `npm run sync:wasm`  | Copy the Z3 files from the installed package        |
| `npm run check`      | Compile the C solver, then run every test and build |

## Change the C solver

The compiled files are in the repo, so you only need Emscripten if you change the C code. Install the version in `.emscripten-version` with [emsdk](https://github.com/emscripten-core/emsdk), or set `EMCC` to your compiler.

After a change, run `npm run build:wasm` and commit both files, `flow_solver_c.mjs` and `flow_solver_c.wasm`. Never edit them by hand.

Boards are `[x][y]` in TypeScript. The C code reads rows of text, with `.` for an empty cell and `#` for a block, and returns the board row by row. Keep the conversion in `src/solver/logic/heuristic-solver.ts`.

## Before a pull request

```sh
npx playwright install chromium webkit
npm run check
```

If you changed workers or public files, also test the development server and hosting in a subfolder:

```sh
E2E_SERVER=dev npm run test:e2e
VITE_BASE_PATH=/flow-free-solver/ npm run build
VITE_BASE_PATH=/flow-free-solver/ npm run test:e2e
```

Load public files with `import.meta.env.BASE_URL`. Z3 needs cross-origin isolation, so keep the COOP and COEP headers in `vite.config.js` and `vercel.json`.
