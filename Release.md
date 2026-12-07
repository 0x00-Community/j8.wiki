# Release

## Rules

- **Every release goes through a PR and a tag.** No `cargo publish` by hand, no pushing to `main`, no tag without a merged release PR.
- **All crates share one version.** `j8` and every crate under `crates/` take `version.workspace = true`; a release changes only `[workspace.package].version`, the `j8*` entries of `[workspace.dependencies]` and `Cargo.lock`. Never give one crate a version of its own. This is enforced: `tools/check-versions.sh` (every crate at one version, `version.workspace = true`, internal dependencies at that version) runs in the `versions` workflow on every PR that touches a manifest, and in the release workflow against the tag — the release fails before publishing anything if a crate differs.
- Versions follow SemVer while < 1.0: new features or API changes bump the minor (0.6 ⇒ 0.7), fixes only bump the patch (0.6.1 ⇒ 0.6.2).

## Steps

1. **Draft the release**: create a draft GitHub release `vX.Y.Z` on `main` with notes generated from the previous tag. A draft creates no tag.
2. **Release PR**: `chore(release): prepare j8 X.Y.Z` bumps the workspace version and the `j8*` workspace dependencies, plus `Cargo.lock` (example: #149 for 0.7.0, #142 for 0.6.2). Link the draft in the PR.
3. **Merge** the release PR once everything meant for the version is in; regenerate the draft notes if more PRs landed.
4. **Publish the draft** on the merge commit. That creates the tag `vX.Y.Z`; the `j8 release` workflow (`.github/workflows/j8-release.yml`) checks that the tag matches the workspace version and publishes every crate to crates.io with the `CRATE_TOKEN` secret (versions already there are skipped).
5. To republish an existing tag, run the workflow by hand (`workflow_dispatch`) with the tag.

dune (j8dune, its GitHub release and npm packages) is released from its own repository, [0x00-Community/dune](https://github.com/0x00-Community/dune). `samples/*` depend on the published `j8` by version, so bump them in a follow-up PR after the release.
