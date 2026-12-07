# j8macros

## Introduction

j8's procedural macros (`crates/macros`, published as `j8macros`). They generate the bytecode tables, j8's own heap structs and their tracing, and the Rust ⇄ JS bindings. Users reach the binding macros only through [[j8]] (`#[j8::class]` …), never by depending on `j8macros` directly.

| Macro | Generates | Used by |
|---|---|---|
| `bytecodes!("v8.json")` | Ignition tables | [[j8bytecode]] |
| `wasm_bytecodes!("wasm.json")` | wasm register bytecode tables | [[j8bytecode]] |
| `#[heap]` | heap structs with `#[mutable]` fields in the right cell + getters / setters | [[j8framework]] |
| `#[derive(Collect)]` / `Trace` | paragc tracing | everything on the heap |
| `#[class]` / `#[object]` / `#[function]` / `#[module]` | bindings | users, via [[j8binding]] |

## Architecture

One file per macro, `lib.rs` only declares modules and the `#[proc_macro*]` entry points that forward to them:

| File | Macro |
|---|---|
| `bytecodes.rs` | `bytecodes!`, `wasm_bytecodes!` |
| `heap.rs` | `#[heap]` |
| `trace.rs` | `#[derive(Collect)]` / `Trace` |
| `class.rs`, `object.rs`, `function.rs` | the binding macros |
| `method.rs` | shared: parsing `#[js(…)]`, analysing signatures, generating conversion wrappers |

## Extending

- **A new macro**: a new file with its implementation, plus one entry function in `lib.rs` that only calls it.
- **A new `#[js(…)]` attribute**: parse it in `method.rs`, generate code in the macro that uses it, add the runtime support in [[j8binding]], document it in `crates/macros/USAGE.md`.
- **A new JSON key for the bytecode tables**: extend the Python generator in `tools/` first, then `bytecodes.rs`.
- Generated code must name paths through the facade (`::j8::…`) for binding macros, and must not introduce `static`s.

## Design philosophy

- **Generate what is mechanical.** Tables from V8's headers, cell plumbing for heap fields, conversion wrappers for bindings — hand-written copies would drift.
- **Macros are a front door, not a hiding place.** The generated code calls ordinary [[j8binding]] / [[j8framework]] APIs; anything a macro does can be written by hand.
- **One macro, one file.** Easy to find, easy to review.
