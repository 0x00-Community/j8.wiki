# j8builtins

## Introduction

The ECMAScript standard library: the global object and every built-in constructor, prototype and method, plus `Intl` (ECMA-402 on ICU4X) behind the `intl` feature. It is the default implementation of `j8framework::Intrinsics`:

```rust
let cx = isolate.create_context(&j8builtins::Builtins);
```

## Architecture

`Builtins::install` builds an `Installer { mc, context }` and calls one installer method per area (`global`, `object`, `array`, `string`, `math`, `promise`, `regexp`, `collections`, `typed_arrays`, `intl` …).

Every built-in is a host function with one signature:

```rust
fn(&mut Scope<'scope, '_>, this: Value<'scope>, args: &[Value<'scope>]) -> Result<Value<'scope>, Error>
```

It depends only on [[j8framework]]: spec steps use `Scope` operations, calls back into JS go through `Invoke` (or `scope.callback(f, this)` for loops, which the JIT can short-circuit).

| File | Built-ins |
|---|---|
| `global.rs` | global object, `parseInt`, `eval`, URI functions |
| `object.rs`, `function.rs`, `reflect.rs` | `Object`, `Function`, `Reflect`, `Proxy` |
| `array.rs`, `typed.rs`, `buffer.rs` | `Array`, TypedArrays (incl. Float16, base64), `ArrayBuffer`, `SharedArrayBuffer`, `DataView`, `Atomics` |
| `string.rs`, `text.rs` | `String`, `Symbol` |
| `regexp.rs`, `dfa.rs` | `RegExp` on regress + a DFA fast path for patterns that provably match the same |
| `json.rs`, `math.rs`, `bigint.rs`, `date.rs` | `JSON`, `Math`, `BigInt`, `Date` |
| `collections.rs`, `weak.rs` | `Map`, `Set`, weak collections, `WeakRef`, `FinalizationRegistry` |
| `promise.rs`, `asyncgen.rs`, `iter.rs` | promises, async generators, iterators and helpers |
| `error.rs`, `helpers.rs` | the `Error` family, shared spec steps |
| `intl/` | `Collator`, `NumberFormat`, `DateTimeFormat`, `PluralRules`, `ListFormat`, `Segmenter`, `Locale`, `RelativeTimeFormat`, `DisplayNames`, `DurationFormat` |

## Extending

1. **A new method**: write the host function in the file of its area, following the spec step by step; register it in that area's installer with `self.method(target, "name", f, length)`.
2. **A new constructor**: `self.constructor("Name", f, proto, length)`; take the prototype from `new.target` so subclassing (`class X extends Name`) works.
3. **A new area**: add `mod xxx;`, an installer method, and call it from `Builtins::install`.
4. **Fast paths** (`self.direct(f, FastCall, FastOut)` lets the executor / JIT call a built-in directly): only when **no observable behaviour can differ** — e.g. the pristine `RegExp.prototype` check, appending to a dense array.
5. **Heavy pure computation** on large inputs can be split on the platform pool with `j8framework::Par`.
6. **Intl**: put new services under `intl/`, built on ICU4X compiled data; read options in spec order (test262 checks getter order).
7. Run test262 on the directory (`cargo test --release --test test262 -- built-ins/Xxx`), then the whole suite; update the baseline in a separate commit.

## Design philosophy

- **The spec is the code.** Methods follow the algorithm steps; test262 is the judge.
- **Built-ins don't know the engine.** No dependency on the executor, so they are reusable and replaceable (`Intrinsics` can be trimmed or swapped by an embedder).
- **Fast only when invisible.** Shortcuts are allowed exactly where JS cannot tell the difference.
- **Optional weight is optional.** `Intl` (≈7 MB of data) is a feature; without it the locale methods fall back to the plain ones.
