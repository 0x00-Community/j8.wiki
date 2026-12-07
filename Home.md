# j8 Wiki

j8 is a JavaScript engine in Rust, layered like V8: V8 Ignition bytecode byte for byte, a speculative JIT for x86-64 and AArch64, the [paragc](https://crates.io/crates/paragc) heap and the oxc parser.

| Page | What's there |
|---|---|
| [[Architecture]] | The crates and how a script flows through them |
| [[Crates]] | One page per crate: introduction, architecture, extending, design philosophy |
| [[Testing]] | test262, WebAssembly spec and JS API baselines |
| [[Contributing]] | Commit convention, branches, pull requests |
| [[Labels]] | What each issue / PR label means |
| [[Release]] | How a version is published to crates.io |

Elsewhere:

- [README](https://github.com/0x00-Community/j8#readme): install and quick start
- [EMBEDDING.md](https://github.com/0x00-Community/j8/blob/main/EMBEDDING.md): writing a host
- [The j8 book](https://j8.app238.com): internals (English and 简体中文)
- [PLAN.md](https://github.com/0x00-Community/j8/blob/main/PLAN.md): scope and what is left out
- [dune](https://github.com/0x00-Community/dune): the Node-compatible runtime built on j8
