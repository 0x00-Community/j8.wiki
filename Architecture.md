# Architecture

```
source ──oxc──▶ j8compiler ──▶ j8bytecode (Ignition / wasm register bytecode)
                                   │
                                   ▼
                              j8executor ──hot──▶ j8jit (x86-64, AArch64)
                                   │
            j8framework (Isolate, Scope, Context, Value, Platform, Intrinsics)
                 ▲            ▲              ▲
           j8builtins    j8platform     j8binding / j8macros, j8napi
                                   │
                     j8taskqueue / j8lockfree (scheduling, event loops)
```

| crate | Role |
|---|---|
| `j8` | Root package: re-exports the crates below by feature, plus the binding macros |
| `j8framework` | Core types and traits: `Isolate`, `Scope`, `Context`, `Value`, `Platform`, `Intrinsics`, JS operation semantics |
| `j8bytecode` | V8 Ignition bytecode byte for byte, plus WebAssembly 3.0 as register bytecode; the dependency root |
| `j8compiler` | JS (and wasm) ⇒ bytecode, parsing with oxc |
| `j8executor` | Bytecode executor, event loops, debugger, interrupts, heap limit |
| `j8jit` | Bytecode ⇒ speculative graph ⇒ machine code, emitted directly or stitched from stencils |
| `j8builtins` | Built-in objects; `Intl` on ICU4X behind the `intl` feature |
| `j8platform` | `DefaultPlatform`: thread pool, clock |
| `j8binding` / `j8macros` | Rust ⇄ JS bindings: `#[j8::class]`, `#[j8::object]`, `#[j8::function]` |
| `j8napi` | Node-API: the C ABI native addons and napi-rs modules link against |
| `j8taskqueue` | Lock-free dataflow scheduling on the host's thread pool |
| `j8lockfree` | `no_std` lock-free building blocks |

## Cargo features of `j8`

| feature | adds |
|---|---|
| default | executor + builtins + standard platform |
| `jit` | the JIT tier |
| `intl` | `Intl` and the host time zone for `Date` (about 7 MB of ICU4X data) |
| `crossheap` | Linux: share heap objects across processes |
| `compiler` (no default features) | JS ⇒ bytecode only |

## Rules that hold everywhere

- No `static` / `'static` and no global state (except `&'static str` in enums).
- Private `mod`s, flat `pub use` exports; no `pub mod`.
- No comments in source files; documentation lives in the READMEs and the book.
