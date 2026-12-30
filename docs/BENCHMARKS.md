# Benchmarks

Total time to solve each set of test puzzles once, on Apple Silicon. The website uses the C/Wasm version.

| Mode    | Puzzles | Native C |   C/Wasm |
| ------- | ------: | -------: | -------: |
| Classic |      28 | 0.133 ms | 0.184 ms |
| Walls   |      36 | 0.066 ms | 0.109 ms |
| Bridges |       5 | 0.031 ms | 0.061 ms |
| Warps   |       5 | 0.029 ms | 0.062 ms |

- **Compilers:** native C with Apple Clang 21.0.0 (`-O3`), Wasm in Node.js 24.21.0.
- **Method:** the median of 11 rounds after one warmup, with 64 calls per batch.
- **Included:** parsing, search, JSON output, and copying the output or the call from JavaScript.
- **Not included:** startup, file and message I/O, puzzle generation, Z3, saved solutions and drawing.

Every solution is checked outside the timer. Solving in the browser takes longer than this, and times vary by puzzle and device.

## Measure it yourself

```sh
node scripts/benchmark-wasm.mjs --batch=64 --rounds=11 --output=/tmp/benchmark.json
node scripts/stress-wasm.mjs --rounds=1 --output=/tmp/stress.jsonl
```

The second command tests large boards.
