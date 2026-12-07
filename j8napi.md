# j8napi

## Introduction

[Node-API](https://nodejs.org/api/n-api.html) on j8: the C ABI native addons (including [napi-rs](https://napi.rs) modules) link against. `napi_*` functions are exported unmangled (`NAPI_VERSION` = 9); an embedder links them in statically or exports them from its executable for addons loaded at run time. Enabled in the facade with feature `napi` (`j8::napi`).

```rust
let exports = j8napi::Env::open(&mut scope, napi_register_module_v1)?;
scope.set_named(scope.context.global.into(), "addon", exports)?;
```

## Architecture

| File | Contents |
|---|---|
| `env.rs` | `Env`: the addon environment (lives as long as the context's global), handle stack, pending exception, finalizers |
| `abi/` | the exported functions by area: `value.rs`, `object.rs`, `function.rs`, `buffer.rs`, `error.rs`, `node.rs` |
| `callback.rs` | `CallbackInfo` for addon functions |
| `convert.rs` | FFI helpers (`Ffi::put` …) |
| `types.rs` | `Status`, `ValueType`, `PropertyDescriptor`, `TypedArrayType` … (the C enums) |

Mapping: `napi_value` = a slot on the env's handle stack holding the raw value word (valid for one isolate entry, nothing is collected meanwhile); addon functions are constructible `NativeClosure`s; `napi_wrap` and type tags live in private members; refs, deferreds and the pending exception are persistent handles.

## Extending

New Node-API functions are written inside a `napi! { … }` block in the matching `abi/*.rs` file:

```rust
napi! {
    fn napi_get_value_bool(env, value: Handle, result: *mut bool) {
        match env.value(value)?.kind() {
            ValueKind::Bool(b) => Ffi::put(result, b),
            _ => Err(Status::BooleanExpected),
        }
    }
}
```

The macro adds `#[unsafe(no_mangle)] pub unsafe extern "C"`, checks the `env` pointer, and turns `Result<(), Status>` into the status plus the last-error info. Return `Err(Status::…)` exactly where Node returns that status. Use `env.value` / `env.number` / `env.out` / `env.scope()` and [[j8framework]] `Scope` operations rather than re-implementing semantics. Test against real addons (napi-rs modules, dune's Node tests).

Known differences from Node to keep in mind (or fix): a `napi_ref` at count 0 stays strong; Buffers are plain `Uint8Array`s; async work and thread-safe functions need an `EventLoopSet`; there is no libuv loop.

## Design philosophy

- **Binary compatibility over novelty.** Existing addons should load unchanged; the C ABI is the spec.
- **Thin shim.** Every `napi_*` is a few lines over j8's own API — no second object model.
- **Safe by construction where possible.** One macro owns the unsafe boundary (null checks, status, error info), so each function body is ordinary Rust.
