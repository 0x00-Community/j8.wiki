# j8jit

## Introduction

The speculative optimizing JIT (x86-64 Unix and Windows, AArch64). It implements the executor's `Tier`: hot functions and loops become a speculative SSA graph built from inline-cache feedback, optimized, and emitted as machine code that runs on the interpreter's frames; failed speculation deoptimizes back. It also contains `WasmJit`, the tier for WebAssembly.

```rust
let executor = j8executor::Executor::default().with_tier(Rc::new(j8jit::Jit::default()));
```

## Architecture

```
hot function / loop ─ build.rs ─▶ IR (ir.rs) ─ opt.rs ─┬─ codegen.rs ─ asm/x64.rs | asm/a64.rs ─▶ machine code (default)
                                                       └─ stitch.rs: copy stencils, patch holes ─▶ machine code (J8_JIT_MLIR=1)
templates ─ mlirpass + x86_64.rs / aarch64.rs (once per process) ─▶ stencils
guard fails ─▶ j8_deopt (runtime.rs) rebuilds interpreter frames, leaves a hint for the next compile
```

| File | Contents |
|---|---|
| `build.rs` | abstract interpretation of bytecode ⇒ speculative graph: int32 first, inlining (depth ≤ 4, ≤ 80 instructions), escape analysis, OSR peeling |
| `cfg.rs`, `live.rs` | blocks, loops, liveness |
| `ir.rs` | SSA IR: `Op`, `Rep`, `FrameState` on every guard |
| `opt.rs` | dead phis / code removal and friends |
| `codegen.rs` | linear-scan register allocation + instruction selection, written against x86-64 register roles |
| `asm.rs`, `asm/x64.rs`, `asm/a64.rs` | encoders; AArch64 maps the roles to AAPCS64 and emulates flag conditions |
| `stitch.rs`, `compile.rs`, `x86_64.rs`, `aarch64.rs` | the stencil path through mlirpass (no LLVM) |
| `runtime.rs`, `helper.rs` | `Ctx` layout, `j8_helper`, `j8_poll`, `j8_deopt`, executable memory |
| `wasm.rs` | `WasmJit` |

Entries: `Enter` (hot call), `Osr(at)` (hot loop header), `Native(n)` (compiled ⇒ compiled through a per-function trampoline, no interpreter frame).

## Extending

- **Compiling a new bytecode**: handle it in `build.rs`. If it needs a new operation, add an `Op` in `ir.rs`, lower it in `codegen.rs` and make sure **both** encoders (`asm/x64.rs`, `asm/a64.rs`) can emit it. Anything with a speculative assumption needs a guard with a `FrameState`.
- **Slow paths** are runtime helpers called through `Call(helper, …)` (`runtime.rs` / `helper.rs`); keep machine code small.
- **Reading a new heap field** in machine code: take the offset from `j8framework::Layout`, never hard-code it.
- **A new deopt reason**: decide the hint it leaves (`HINT_FLOAT`, `HINT_GENERIC`, `HINT_NO_INLINE` …) so the next compile doesn't fail the same way.
- **A new stencil**: add its template in `stitch.rs`; it goes through the mlirpass pipeline once per process.
- Debug with `J8_JIT_LOG` (compiles and deopts), `J8_JIT_IR` (graph), `J8_JIT_BIN=<dir>` (machine code); test with `J8_TEST262_JIT=1` and `Jit::from(0)` (compile everything on first call).

## Design philosophy

- **Skip the baseline tier.** Go straight from the interpreter to a speculative optimizing tier (inlining, escape analysis, OSR, deopt) — the goal is to match V8 with its JIT.
- **Speculate, guard, learn.** Every assumption is a guard; every failed guard leaves a hint; after 24 deopts a function stays interpreted.
- **Share the interpreter's frames.** Machine code runs on the same frames and value words, so entering and leaving is cheap and deopt is exact.
- **No LLVM.** Direct code generation for the hot path; the MLIR/stencil path uses mlirpass with j8's own back ends.
- **Interruptible like the interpreter.** `j8_poll` on back edges handles budget, termination and interrupts by deoptimizing at the check.
