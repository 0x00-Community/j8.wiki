# Release

The workspace crates are published to crates.io by the `j8 release` workflow (`.github/workflows/j8-release.yml`).

1. Open a `chore(release): prepare j8 X.Y.Z` PR that bumps the workspace version (see #142 for an example) and merge it.
2. Tag the merge commit `vX.Y.Z` (it must match the workspace version) and push the tag.
3. The workflow publishes every workspace crate with the `CRATE_TOKEN` secret; versions already on crates.io are skipped.
4. To republish an existing tag, run the workflow by hand (`workflow_dispatch`) with the tag.

dune (j8dune, its GitHub release and npm packages) is released from its own repository, [0x00-Community/dune](https://github.com/0x00-Community/dune). `samples/*` depend on the published `j8`, so bump them after the release.
