<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/harness-flow-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/harness-flow-light.svg">
    <img src=".github/harness-flow-light.svg" alt="Claude Code, OpenAI Codex and Antigravity share one setup. Work flows through four skills: decide and ticket work locally, wrap saves to develop, release publishes a tagged version from main." width="100%">
  </picture>
</p>

# harness

Shared rules, skills and release workflow for Claude Code, OpenAI Codex and Antigravity. A repository copies a tagged version with Git and records that version in `.agents/harness.md`.

| Part | Files | Role |
|---|---|---|
| Rules | `AGENTS.md`, `CLAUDE.md` | Shared Git, wiki, issue, safety and writing rules |
| Skills | `.agents/skills/`, `.claude/skills/` | `ticket`, `decide`, `wrap`, `release` |
| Wiki & Issues | `.wiki/`, GitHub Issues | Product state, requirements and decisions in `.wiki/`, an [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) bundle; open work in Issues |
| Optional modules | `.wiki/interface-text.md`, `.wiki/store-listings.md`, `.wiki/signing-and-devices.md` | Opt-in rules enabled in `PROJECT_GUIDE.md` |
| Project files | `PROJECT_GUIDE.md`, `.wiki/development.md`, `.agents/extensions/` | Project rules, `Checks`/`Release`/`Publish` steps and skill hooks kept on updates |

## Adopt or update

See [.agents/harness.md](.agents/harness.md) for file ownership and the Git steps to adopt a version or update to a newer tag. Forks use the same steps with their own URL.

This repository uses the harness itself: harness files sit at their target paths at the root, `skeleton/` and `skeleton-modules/` hold starters for project files, and [.wiki](.wiki/index.md) records the harness's own decisions.

## License

Extracted from [My Audio](https://github.com/bmartensen/my-audio). MIT license, see [LICENSE](LICENSE).
