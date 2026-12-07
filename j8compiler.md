# j8compiler

## Introduction

JavaScript ⇒ j8 bytecode (`j8bytecode::Module`), parsed with [oxc](https://oxc.rs); WebAssembly binaries ⇒ wasm register bytecode, validated with wasmparser. **Every piece of JS goes through it** — scripts, modules, `eval`, `Function`; there is no AST interpreter. Code generation follows V8's `BytecodeGenerator`.

## Architecture

```
source ─ oxc parse + oxc_semantic early errors ─▶ AST ─ scope resolution ─▶ codegen ─ builder (+ peephole fusion) ─▶ Module
```

| File | Contents | V8 counterpart |
|---|---|---|
| `scope.rs` | which names each scope declares (`Decls`), what inner functions capture (`Resolver`) | scope analysis |
| `compiler.rs` | functions, scopes, statements | `BytecodeGenerator` |
| `expr.rs` | expressions (result always in the accumulator) | `BytecodeGenerator` |
| `builder.rs` | one function's bytecode: registers, constants, handler table, feedback slots, jump patching | `BytecodeArrayBuilder` & co. |
| `eval.rs` | direct eval against the call site's scope table | |
| `wasm.rs` | wasm ⇒ register bytecode (`CompileWasm::compile_wasm`) | |

Where variables live: uncaptured locals in registers; captured ones in context slots; top-level `var` / functions on the global object; top-level `let` / `const` / `class` in the shared script context; names under `with` or sloppy direct eval by name lookup.

Entry points: `Compile::compile` (script / function / eval kinds), `compile_module` (returns import / export info), `compile_direct` (direct eval), `DebugInfo::Record` (statement positions and local names for the debugger).

## Extending

1. **New syntax**: find the oxc AST node, emit it in `compiler.rs` (statements) or `expr.rs` (expressions) the way V8's `BytecodeGenerator` does. Look at what V8 emits first: `d8 --print-bytecode` vs. `cargo run` in `samples/j8bcdbg -- compile -e '…'`.
2. Until it is supported, report `Error::Unsupported` (with `file:line:column`), never silently miscompile.
3. **New scoping rules** go through `Decls` in `scope.rs`: the pre-scan and code generation must share it so name resolution agrees.
4. **Instruction selection** lives in `builder.rs` (short `Star`, `LdaZero`, `LdaSmi`, call forms by argument count, `JumpConstant` when an offset doesn't fit).
5. Early errors come from `oxc_semantic`; add missing ones as `SyntaxError` at compile time.
6. Run test262 (interpreter and `J8_TEST262_JIT=1`); new passes go into the baseline in a separate `test(test262)` commit.

## Design philosophy

- **One execution path.** Everything is bytecode, so the executor, inline caches and the JIT see all code, including `eval`.
- **Follow V8's generator.** Same variable placement, same instruction choices, same feedback slot order — so the JIT's speculation and V8's documentation both apply.
- **Correctness at compile time.** Early errors, TDZ checks that can be proven away are removed, everything else is checked at run time.
- **Reuse the best parser.** oxc does parsing and semantic checks; j8 spends its effort on code generation.
