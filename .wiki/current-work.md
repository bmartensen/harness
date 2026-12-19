# Current work

The current state of the harness. Open work is in [GitHub Issues](https://github.com/bmartensen/harness/issues), version history in the [changelog](../CHANGELOG.md).

## Release

**Harness 3.1**, tag `v3.1` on `main` (milestone [3.1](https://github.com/bmartensen/harness/milestone/6)): adds documentation discipline and direct-engineering rules to `AGENTS.md` and updates `README.md` with adaptive Light/Dark geometric SVGs ([#18](https://github.com/bmartensen/harness/issues/18)). **3.0**: folded `AGENTS_GUIDE.md` into `AGENTS.md`, split optional modules (`interface-text`, `store-listings`, `signing-and-devices`), added `.agents/extensions/` hooks, streamlined `start`/`decide`/`wrap`, and added `release` and `publish` ([#13](https://github.com/bmartensen/harness/issues/13)–[#16](https://github.com/bmartensen/harness/issues/16)). **2.1**: renamed `grill-me` to `decide` (#11) and clarified `.claude/settings.json` (#10). **2.0**: `develop` as default branch (#6), private repositories (#7), Claude Code attribution off (#8). **1.1**: uniform label set (#3). **1.0**: initial extraction from My Audio (#1).

## Implemented state

The harness-owned Core files (lean `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, five canonical skills with Claude Code adapters, Core wiki rule pages and `.agents/harness.md`) and optional module files (`.wiki/interface-text.md`, `.wiki/store-listings.md`, `.wiki/signing-and-devices.md`) sit at the root at their target paths and are used by this repository itself. `skeleton/` holds Core project-owned starters and `skeleton-modules/` holds optional module starters. Adoption and updates are pure Git steps in [.agents/harness.md](../.agents/harness.md).

## Verification

The checks in [development](development.md) (Windows PowerShell and POSIX): every Core and module path exists, the adoption checkout command matches the Core list, Claude Code adapters match all five canonical skills, Gitleaks scans pass, and a trial adoption into a scratch repository succeeds.

## Known limits

- Client discovery paths were verified against the client documentation, not by an interactive run in every client.
- GNU `tar` reports each project file it keeps during adoption as an error and exits with status 2; the result is still correct. Windows `tar` keeps them silently.
