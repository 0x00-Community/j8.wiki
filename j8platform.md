# j8platform

## Introduction

`DefaultPlatform`, the standard-library implementation of `j8framework::Platform`: what the host lends the engine — a thread pool, clocks, where `console.log` goes, module loading, locale and time zone.

```rust
let platform = j8platform::DefaultPlatform::default();            // one worker per CPU
let small = j8platform::DefaultPlatform::from(NonZeroUsize::MIN);  // one thread
```

## Architecture

One file (`lib.rs`, ~100 lines):

| Concern | Implementation |
|---|---|
| thread pool (`Pool`) | a moremath `ThreadMulti`, started once; tasks may borrow the caller's data |
| clocks | `Instant` (monotonic), `SystemTime` (`Date`) |
| modules | relative specifiers resolved against the referrer's directory, read from disk (no `node_modules`) |
| `console.log` | standard output |
| locale / time zone | read once: `LC_ALL` / `LC_MESSAGES` / `LANG`, `TZ` or `/etc/localtime` |

The GC heap has its own collector threads; the pool runs background tasks and parallel built-ins.

## Extending

You rarely change this crate; you **wrap** it. A platform holds no async work, so platforms stack:

```rust
struct MyPlatform<P: Platform>(P);
impl<P: Platform> Platform for MyPlatform<P> {
    fn load_module(&self, scope: &mut Scope, referrer: &str, specifier: &str) -> Result<(String, String), Error> {
        if let Some(src) = virtual_fs(specifier) { return Ok((specifier.into(), src)); }
        self.0.load_module(scope, referrer, specifier)
    }
    // forward the rest to self.0
}
```

Worth overriding: `print` (redirect `console.log`), `now` / `wall_clock` (fake clocks in tests), `locale` / `time_zone`, `load_module` (packages, URLs, virtual files), `unhandled_rejection`. dune's `NodePlatform` wraps `DefaultPlatform` to answer `node:` specifiers. Exact signatures: `crates/j8framework/src/platform.rs`.

## Design philosophy

- **The host owns the world.** Threads, time, I/O and module resolution are lent by the embedder, never grabbed by the engine; there is no global runtime.
- **Small and replaceable.** The default is deliberately minimal; real hosts compose their own on top.
- **Borrowing pools.** Tasks borrow instead of requiring `'static`, so parallel built-ins work on the caller's data without copies.
