# Contributing

The full guide is [CONTRIBUTING.md](https://github.com/0x00-Community/j8/blob/main/CONTRIBUTING.md) ([简体中文](https://github.com/0x00-Community/j8/blob/main/CONTRIBUTING.zh-CN.md)). In short:

## Commit messages: Conventional Commits

```
<type>(<scope>): <summary>

<body>

Fixes #123
```

| type | use for | label |
|---|---|---|
| `feat` | new feature or API | `enhancement` |
| `fix` | bug, spec deviation, crash | `bug` |
| `perf` | faster or smaller, same behaviour | `perf` |
| `refactor` | restructuring, same behaviour | `enhancement` |
| `test` | tests and baselines | — |
| `docs` | READMEs, book, `EMBEDDING.md` | `documentation` |
| `build` / `ci` / `chore` | manifests, workflows, releases | — |

Scope = the crate without `j8` (`executor`, `jit`, `napi`, …) or a feature (`atomics`, `module`, `wasm`, `test262`, …).
Breaking API change: `feat(executor)!: ...` plus a `BREAKING CHANGE:` footer.

## Pull requests

1. Branch from `main` as `<type>/<topic>`.
2. One topic per PR; the title follows the commit format.
3. `Fixes #N` in the description, so the issue is linked and closed on merge.
4. One label from [[Labels]].
5. Baselines hold (see [[Testing]]); every commit builds on its own.
