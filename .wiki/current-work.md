# Current work

The current state of the harness. Open work is in [GitHub Issues](https://github.com/bmartensen/harness/issues), version history in the [changelog](../CHANGELOG.md).

## Release

**Harness 3.1**, tag `v3.1` on `main`. `develop` holds the changes for [3.2](https://github.com/bmartensen/harness/milestone/7): the `ticket` skill, optional worktrees, a secret scan before every public push, and `release` with publishing.

## Implemented state

The harness-owned Core files (`AGENTS.md`, `CLAUDE.md`, four canonical skills with Claude Code adapters, Core wiki rule pages and `.agents/harness.md`) and optional module files (`.wiki/interface-text.md`, `.wiki/store-listings.md`, `.wiki/signing-and-devices.md`) sit at the root at their target paths and are used by this repository itself. `skeleton/` holds Core project-owned starters and `skeleton-modules/` holds optional module starters. Adoption and updates are pure Git steps in [.agents/harness.md](../.agents/harness.md).

## Verification

The checks in [development](development.md) (Windows PowerShell and POSIX): every Core and module path exists, the adoption checkout command matches the Core list, Claude Code adapters match all four canonical skills, only `release` is blocked from automatic starts, Gitleaks scans pass, and a trial adoption into a scratch repository succeeds.

## Known limits

- Skill discovery and the start block of `release` were observed in Claude Code. For Codex and Antigravity they rest on the client documentation.
- Antigravity documents no setting that blocks automatic skill starts; the rule in `AGENTS.md` applies there.
- GNU `tar` reports each project file it keeps during adoption as an error and exits with status 2; the result is still correct. Windows `tar` keeps them silently.
