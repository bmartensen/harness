# Current work

The current state of the harness. Open work is in [GitHub Issues](https://github.com/bmartensen/harness/issues), version history in the [changelog](../CHANGELOG.md).

## Release

**Harness 3.0**, tag `v3.0` on `main` (milestone [3.0](https://github.com/bmartensen/harness/milestone/5)): folds `AGENTS_GUIDE.md` into a lean Core `AGENTS.md` and splits app-specific guidance into optional modules (`interface-text`, `store-listings`, `signing-and-devices`) ([#13](https://github.com/bmartensen/harness/issues/13)), streamlines `start`, `decide` and `wrap` with project-owned `.agents/extensions/<skill>.md` hooks ([#14](https://github.com/bmartensen/harness/issues/14)), adds generic `release` and `publish` skills backed by `.wiki/development.md` runbooks ([#15](https://github.com/bmartensen/harness/issues/15)), and updates self-checks for 3.0 and PowerShell ([#16](https://github.com/bmartensen/harness/issues/16)). **2.1**: renamed `grill-me` to `decide` (#11) and clarified `.claude/settings.json` (#10). **2.0**: `develop` as default branch (#6), private repositories (#7), Claude Code attribution off (#8). **1.1**: uniform label set (#3). **1.0**: initial extraction from My Audio (#1).

## Implemented state

The harness-owned Core files (lean `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, five canonical skills with Claude Code adapters, Core wiki rule pages and `.agents/harness.md`) and optional module files (`.wiki/interface-text.md`, `.wiki/store-listings.md`, `.wiki/signing-and-devices.md`) sit at the root at their target paths and are used by this repository itself. `skeleton/` holds Core project-owned starters and `skeleton-modules/` holds optional module starters. Adoption and updates are pure Git steps in [.agents/harness.md](../.agents/harness.md).

## Verification

The checks in [development](development.md) (Windows PowerShell and POSIX): every Core and module path exists, the adoption checkout command matches the Core list, Claude Code adapters match all five canonical skills, Gitleaks scans pass, and a trial adoption into a scratch repository succeeds.

## Known limits

- Client discovery paths were verified against the client documentation, not by an interactive run in every client.
- GNU `tar` reports each project file it keeps during adoption as an error and exits with status 2; the result is still correct. Windows `tar` keeps them silently.
