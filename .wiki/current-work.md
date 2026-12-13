# Current work

The current state of the harness. Open work is in [GitHub Issues](https://github.com/bmartensen/harness/issues), version history in the [changelog](../CHANGELOG.md).

## Release

**Harness 2.1**, tag `v2.1` on `main` (milestone [2.1](https://github.com/bmartensen/harness/milestone/4)): renames the `grill-me` skill to `decide` across all clients to avoid colliding with Antigravity's built-in `/grill-me` ([#11](https://github.com/bmartensen/harness/issues/11)) and clarifies `.claude/settings.json` in publication checks ([#10](https://github.com/bmartensen/harness/issues/10)). **2.0** (milestone [2.0](https://github.com/bmartensen/harness/milestone/3)): `develop` as default branch with `main` for releases only ([#6](https://github.com/bmartensen/harness/issues/6)), private repositories in the rules ([#7](https://github.com/bmartensen/harness/issues/7)) and Claude Code attribution turned off by a settings starter ([#8](https://github.com/bmartensen/harness/issues/8)). 1.1 added the uniform label set ([#3](https://github.com/bmartensen/harness/issues/3)); 1.0 was the first version, extracted from My Audio ([#1](https://github.com/bmartensen/harness/issues/1)).

## Implemented state

The harness-owned files (policy, pointer files, skills with Claude Code adapters, the wiki rule pages and `.agents/harness.md`) are at the root and used by this repository itself. `skeleton/` holds the starters for project-owned files. Adoption and updates are the Git steps in [.agents/harness.md](../.agents/harness.md).

## Verification

The checks in [development](development.md): the harness-owned paths exist, the Claude Code adapters match the canonical skills, the skeleton holds only placeholders, a Gitleaks scan and an adoption into a scratch copy of a repository.

## Known limits

- Client discovery paths were verified against the client documentation, not by an interactive run in every client.
- GNU tar reports each project file it keeps during adoption as an error and exits with status 2; the result is still correct. The `tar` of Windows keeps them silently.
