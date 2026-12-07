# j8executor

## Introduction

The bytecode executor and everything that drives it: `Executor<'p>` (`eval`, `eval_module`, resumable `start` / `resume`), inline caches, the JIT hook (`Tier`), ES module loading, the `CodeCache`, the debugger, interrupts, the event loops (`EventLoop`, `EventLoopSet`) and WebAssembly (`WasmStore`, the `WebAssembly` JS namespace).

## Architecture

| File | Contents |
|---|---|
| `lib.rs` | `Executor`, frames, the register file, `Executor::step` (the general instruction implementation), sliced execution |
| `threaded.rs` | threaded code: each decoded instruction carries its `Handler`; handlers tail-call each other (`become` on nightly) |
| `ic.rs` | inline caches for named get / set / define, keyed by shape; also the JIT's type feedback |
| `jit.rs` | the `Tier` trait and what a JIT sees: `Function`, `Entry`, `DeoptFrame`, `Tiered` |
| `module.rs` | module loading and linking through `Platform::load_module` |
| `cache.rs` | `CodeCache`: compile shared sources once (keyed by name, length, 128-bit keyed SipHash) |
| `debug.rs` | the embedder debugger (breakpoints by swapping a handler, stepping, scopes, evaluation) |
| `interrupt.rs`, `event_loop.rs` | `Interrupter`, `EventLoop` / `EventLoopSet` on [[j8taskqueue]] |
| `wasm.rs`, `wasm/` | wasm store, instantiation, GC objects, SIMD, the JS API, the wasm tier hook |

How a run works:

- **Explicit frame stack** — JS calling JS never recurses on the Rust stack; depth limit 10,000. A separate byte-based host-stack check (`Scope::check_stack`, default 984 KiB) guards host recursion.
- **One register file** shared by all frames; V8 frame slots are mapped onto it at load time.
- **Threaded code** — decode once; hot bytecodes have their own handler, the rest go through `slow` ⇒ `step`.
- **Slices** — at most ~10,000 instructions per slice; between slices the state is rooted and the heap may collect. Every 1024 instructions: budget, termination, interrupts, the task queue.
- **Tier hook** — `enter` (hot call), `osr` (hot `JumpLoop`), `resume` (continue mid-frame), `call` (compiled ⇒ compiled).

## Extending

- **Implementing a bytecode the executor doesn't run yet**: add its arm to `Executor::step` in `lib.rs`; use `Scope` operations from [[j8framework]] instead of re-implementing semantics.
- **Making a bytecode fast**: give it a handler in `threaded.rs`; fall back to `slow` off the fast path. Measure with `samples/benchv8`.
- **A new inline cache**: `ic.rs`. Key on `ShapeKey` (handle id), never an object address; never cache dictionary shapes.
- **A different JIT or a profiler tier**: implement `Tier` (`jit.rs`) and attach it with `Executor::with_tier`.
- **Module resolution** is the platform's job (`Platform::load_module`); the executor only links and evaluates.
- **Event-loop work**: tasks are `ITask`s on the loop's queue; host futures settle promises through settlements (see the book's *Async and promises*).
- Pin exact semantics in the `javascript_semantics` test table; run test262 and, for wasm, `wasmspec` / `wasmjsapi`.

## Design philosophy

- **Interpreter first, done well.** Threaded code, inline caches and feedback make the interpreter fast on its own (≈0.4× V8 jitless time) and give the JIT good data.
- **Never trust the host stack.** Explicit frames and a byte-based stack guard turn deep recursion into `RangeError`, not a crash.
- **Pausable everywhere.** Slicing, termination, interrupts and the heap limit all use the same checkpoints, so the embedder stays in control of long-running JS.
- **The GC moves things.** Caches key on stable handles and hold `Weak`s; no raw object addresses survive a safe point.
- **One executor per isolate**, compiled code shared through `CodeCache` — sharing without global state.
