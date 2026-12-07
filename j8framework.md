# j8framework

## Introduction

The core layer. It defines the traits every other layer implements and the types they all share: `Isolate`, `Scope`, `Context`, `Value`, the object model, strings, shapes, promises, modules, the GC layer over paragc. All JS operation semantics (ToNumber, `+`, property access, calls) are methods on `Scope`. It **depends on no other j8 layer**: only paragc, `j8lockfree`, `j8taskqueue` and `j8macros`.

## Architecture

### Seams (traits other crates implement)

| trait | implemented by | purpose |
|---|---|---|
| `Platform` (+ `Pool`) | [[j8platform]] or the host | threads, clocks, `console.log`, module loading, locale / time zone, unhandled rejections |
| `Intrinsics` | [[j8builtins]] | `fn install(&self, mc, context)`: put globals and built-ins into a new `Context` |
| `Invoke` | [[j8executor]] | built-ins calling back into JS (`map` callbacks, getters, `then`) |
| `HostObject` | binding code | a Rust value inside a JS object, traced by the GC |

### Main types

| Type | Role (V8 equivalent) |
|---|---|
| `Isolate<'p>` | one JS world: a paragc heap + profiler (`v8::Isolate`) |
| `Scope<'scope, '_>` | one entry into an isolate; carries the context, allocator `mc`, `Invoke`, pending exception (`HandleScope` + `Context::Scope`) |
| `Value<'scope>` | one NaN-boxed 64-bit word; cannot leave its entry (`Local<Value>`) |
| `ScopeGlobal<'p, B>` | a root surviving entries; `B` = `ValueBrand`, `ContextBrand` … (`Global<T>`) |
| `Context` | global object + built-in prototypes (a Realm) |
| `Error` | `Exception` (value in the pending slot), `Parked`, `Syntax`, `Unsupported`, `Terminated` |
| `IsolateHandle` / `Termination` | stop JS from another thread |

### Files

| File | Contents |
|---|---|
| `isolate.rs`, `scope.rs`, `handle.rs` | entering, brands, roots, heap limit |
| `value.rs`, `object.rs`, `property.rs` | values, object kinds, spec internal methods (10.1 / 10.4) |
| `shape.rs`, `store.rs`, `layout.rs` | hidden classes, value stores (128-ary trees), field offsets the JIT uses |
| `ops.rs` | abstract operations and operators |
| `text.rs` | strings: inline short strings, shared slices, ropes |
| `gc.rs` | `GcCell`, `ValueCell`, `Cow`, `GcQueue`, `Static`, `Collect` |
| `promise.rs`, `module.rs`, `evaluation.rs` | promises / microtasks, module records, cyclic module evaluation + TLA |
| `proxy.rs`, `private.rs`, `lazy.rs`, `typed.rs`, `backing.rs`, `parallel.rs` | Proxy, `#x`, lazy properties, TypedArray elements, ArrayBuffer storage (incl. shared / waiters), fork-join built-ins |
| `platform.rs`, `terminate.rs`, `stack.rs`, `profiler.rs` | the Platform trait, termination / interrupts, call sites, counters |

## Extending

- **A new abstract operation** (a spec step several layers need): add a method on `Scope` in `ops.rs` (or the file of its area), so the executor, built-ins and bindings share one implementation.
- **A new heap type**: declare it with `#[j8framework::heap]`; `#[mutable]` fields get the right cell (`Value` ⇒ `ValueCell`, `ScopeLocal` ⇒ `Slot`, scalars ⇒ atomics) with getter / setter. Derive `Collect`; mark untraced fields `#[collect(require_static)]`; a type with GC edges must not implement `Drop`.
- **A new object kind**: add a variant to `ObjectKind` and handle it in the internal methods in `property.rs` if it is exotic.
- **A new seam**: add the trait here and implement it in the layer; never make `j8framework` depend on a layer.
- **Anything the JIT reads directly** (a new field it loads) gets an offset in `layout.rs`.

GC rules you must keep (breaking them corrupts the heap):

1. Collection happens only outside `enter`, and objects move: never store a `ScopeLocal` or an address where `Trace` doesn't look; address-hashed indexes are fixed up in `relocate`.
2. Allocate first, then write slots (the barrier records the slot address).
3. Stop-the-world collection only; no `mark_concurrently`.
4. Young collection keeps `YoungEvacuation::SkipRemembered`.
5. Heap types are `Send + Sync`; an isolate runs on one thread at a time, so plain loads / stores (`IsoCell`) instead of atomic RMW, except paragc `Slot`s.

## Design philosophy

- **V8's model in Rust's type system.** `HandleScope` becomes the `'scope` brand: a `Value` escaping its entry is a compile error, not a crash.
- **Semantics are written once.** Everything that is "how JS behaves" lives on `Scope`; layers only call it.
- **Layers meet at traits.** The built-ins don't know the executor, the platform doesn't know the built-ins; the host wires them together.
- **One word per value.** NaN-boxing makes registers, environment slots, property slots and JIT code all share the same 64-bit representation.
- **No `'static`, no globals.** Every piece of state belongs to an isolate, a context or a platform object the host owns.
