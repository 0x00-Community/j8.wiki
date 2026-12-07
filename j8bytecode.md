# j8bytecode

## Introduction

The bytecode definitions: **V8's Ignition bytecode, byte for byte** (V8 15.2.124, the V8 inside rusty_v8 152.2.0), plus j8's own **WebAssembly 3.0 register bytecode**. It only defines bytecode, encoders and decoders; producing it is [[j8compiler]]. It is the dependency root of j8 (only `j8macros` for table generation).

## Architecture

```
V8 checkout ─ tools/v8bytecodes.py ─▶ v8.json ─ j8macros::bytecodes! ─▶ Bytecode, OperandType, ImplicitRegisterUse, runtime ids …
V8 checkout ─ tools/wasmbytecodes.py ─▶ wasm.json ─ j8macros::wasm_bytecodes! ─▶ WasmBytecode, WasmOperandType
```

| File | Contents |
|---|---|
| `v8.rs` | the generated Ignition tables (215 bytecodes in V8's numbering) and V8 enums (function kinds, feedback slot kinds, scope types …) |
| `codec.rs` | `Encoder` / `Decoder`, `OperandScale` (`Wide` / `ExtraWide`), V8's scale selection |
| `function.rs` | `Module`, `SharedFunction` (≈ `SharedFunctionInfo`), `BytecodeArray`, `Constant`, `HandlerEntry` |
| `wasm.rs`, `wasm_module.rs` | the wasm register bytecode table and `WasmModule` |

Encoding is V8's: opcode byte, then little-endian operands; scalable operands are 1 byte or 2 / 4 after a prefix. Register operands are frame-pointer slots of V8's x64 interpreter frame (r0 = −7, receiver = +2, context = −1, closure = −2).

## Extending

- **Moving to a new V8 version**: run `tools/v8bytecodes.py <v8 checkout>` (and `tools/wasmbytecodes.py`), commit the regenerated JSON, then fix [[j8compiler]] / [[j8executor]] / [[j8jit]] for added or renumbered bytecodes. Re-record `tests/v8.rs` from `d8 --print-bytecode` of that version.
- ⛔ Never edit `v8.json`, `wasm.json` or the generated tables by hand.
- **A new constant pool entry kind or function metadata**: `function.rs`; keep the V8 name in mind so listings stay comparable.
- **Flag operands** (`CreateClosureFlags` …) follow V8's `bytecode-flags-and-tokens.h`.
- Check your change with `tests/v8.rs` (738 instructions printed by V8, compared by name, length and register operands).

## Design philosophy

- **Adopt, don't reinvent.** Ignition is the result of years of tuning (accumulator machine, short `Star`s, call forms by argument count, feedback slots). j8 dropped its own bytecode for it.
- **Comparable with V8 at every step.** `j8bcdbg compile` prints the same listing as `d8 --print-bytecode`, and feedback slot numbering matches, so V8 is a reference implementation you can diff against.
- **Generated, not written.** Tables come from V8's headers through a script and a macro; there is nothing to keep in sync by hand.
- **Wasm in the same pipeline.** WebAssembly becomes register bytecode next to JS so the same executor and JIT machinery runs both.
