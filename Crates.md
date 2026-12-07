# Crates

Each page has four parts: **Introduction**, **Architecture**, **Extending** (how to develop on it) and **Design philosophy**.

| Crate | Layer | One line |
|---|---|---|
| [[j8]] | facade | re-exports by feature, binding macros, `Runtime` |
| [[j8framework]] | core | `Isolate`, `Scope`, `Value`, object model, GC layer, the traits every layer implements |
| [[j8bytecode]] | root | V8 Ignition bytecode byte for byte + wasm register bytecode |
| [[j8compiler]] | front end | JS (oxc) and wasm ⇒ bytecode |
| [[j8executor]] | execution | threaded interpreter, inline caches, modules, event loops, wasm, debugger |
| [[j8jit]] | execution | speculative optimizing JIT, x86-64 and AArch64 |
| [[j8builtins]] | library | the ECMAScript built-ins and `Intl` |
| [[j8platform]] | host | `DefaultPlatform`: threads, clocks, modules |
| [[j8binding]] | host | `FromJs` / `IntoJs`, host objects, classes |
| [[j8macros]] | tooling | bytecode tables, `#[heap]`, `Collect`, binding macros |
| [[j8napi]] | host | Node-API C ABI |
| [[j8taskqueue]] | scheduling | lock-free dataflow task queue |
| [[j8lockfree]] | scheduling | hand-written lock-free structures |

Dependency rule: every layer depends only on [[j8framework]] (the executor also on the compiler and bytecode, the JIT on the executor); `j8framework` depends on no layer; [[j8bytecode]] depends on no j8 crate.

## Principles shared by all crates

- **Follow V8** where V8 has an answer (bytecode, generator, frames, IC, JIT entries, embedding API), so V8 is always a reference to diff against.
- **The spec is the judge**: test262 (and the wasm suites) baselines may only grow.
- **No `'static`, no globals**: all state belongs to something the host owns.
- **Private modules, flat `pub use`**, no `pub mod`.
- **No comments in source**: documentation lives in READMEs, the book and this wiki.
- **Generate the mechanical parts** (tables, heap plumbing, bindings) instead of hand-writing them.
