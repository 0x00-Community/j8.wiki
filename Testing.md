# Testing

Conformance suites are checked against baselines kept in the repository. A baseline may only grow: any drop fails the test.

```sh
git submodule update --init
```

## test262 (`tests/test262.passing`)

```sh
cargo test --release --test test262                            # the baseline
cargo test --release --test test262 -- built-ins/Math          # some directories
J8_TEST262_JIT=1      cargo test --release --test test262      # JIT on every function
J8_TEST262_VERBOSE=1  cargo test --release --test test262 -- <path>   # why each test failed
J8_TEST262_UPDATE=1   cargo test --release --test test262 -- <path>   # write results back
```

## WebAssembly spec tests (`tests/wasmspec.passing`)

```sh
cargo test --release --test wasmspec
J8_WASMSPEC_VERBOSE=1 cargo test --release --test wasmspec     # failing directives
J8_WASMSPEC_UPDATE=1  cargo test --release --test wasmspec
J8_WASMSPEC_COLLECT=1 cargo test --release --test wasmspec     # full GC after each directive
J8_WASMSPEC_JIT=1     cargo test --release --test wasmspec
```

## WebAssembly JS API (`tests/wasmjsapi.passing`)

```sh
cargo test --release --test wasmjsapi
J8_WASMJSAPI_VERBOSE=1 cargo test --release --test wasmjsapi
J8_WASMJSAPI_UPDATE=1  cargo test --release --test wasmjsapi
J8_WASMJSAPI_JIT=1     cargo test --release --test wasmjsapi
```

## Updating a baseline

When a change makes more tests pass, run the `*_UPDATE=1` form and commit the new baseline in its own `test(test262): ...` / `test(wasm): ...` commit.

## Benchmarks

```sh
cd samples/benchv8 && cargo run --release      # against V8, results in samples/benchv8/benchmark.md
```
