# workflows

## `ci.yml` — runs on pushes to `main` and on every pull request

| Job | Runs on | What it checks |
|---|---|---|
| `lint` | ubuntu | Biome over the whole repository, and the TypeScript type check of every package. |
| `build-and-test` | ubuntu, macOS, Windows × Node 22 and 24 | `npm ci`, build, and the whole Vitest suite. |
| `launcher-e2e` | ubuntu, macOS × Node 22 and 24 | `scripts/ci-launcher-e2e.sh`: the launcher and every hook adapter from a minimal environment. |
| `vscode-extension` | ubuntu | Packages the `.vsix` (uploaded as an artifact) and runs the extension inside a real VS Code under `xvfb`. |
| `packed-smoke` | ubuntu, macOS | `scripts/smoke-test-packed.sh`: install the **packed** tarball and BLOCK a hallucinated package in each ecosystem. Also lists what would be published. |
| `windows-packed` | Windows | Installs the **packed** tarball and runs `--version`, `doctor`, `scan` and the install wrapper from cmd.exe; each must print output and exit with the documented code. |
| `precommit-framework` | ubuntu | `scripts/precommit-framework-e2e.sh`: the real pre-commit framework against this repo's hook definition. |

A push to any other branch does **not** run CI — open a pull request.

## `dco.yml`: runs on every pull request

One job, `dco`: `scripts/check-dco.sh` fails if any non-merge commit lacks a `Signed-off-by:` line
with its author's email (Developer Certificate of Origin, see `DCO.txt` and CONTRIBUTING.md). GitHub
bot commits are skipped. Make it a required
check on `main`.

## `release.yml` — manual only, from `main`

Runs only when started from the Actions tab (`workflow_dispatch`), never on a push, and only from
`main`. The version comes from a merged pull request that ran `npx changeset version`
([Changesets](https://github.com/changesets/changesets)). The workflow builds, lints, tests and
publishes that version to npm as `slopsquatshield`, then the same build as
`@agivanttechnologies/slopsquatshield`; a name that already has the version is skipped. It uses npm
trusted publishing, configured for this workflow on both package names, so there is no npm token. It
creates no GitHub release or tag: those are made by hand with a `v` tag. The VS Code extension is
published by hand.

## Status

The Windows leg of `build-and-test` doesn't run the launcher or smoke scripts, which are POSIX shell;
`windows-packed` covers the packed CLI there.
