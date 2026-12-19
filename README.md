<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/harness-flow-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/harness-flow-light.svg">
    <img src=".github/harness-flow-light.svg" alt="Claude Code, OpenAI Codex, Gemini CLI and Antigravity share one Git-versioned setup split into harness-owned files (AGENTS.md, five skills, optional modules) and project-owned files (PROJECT_GUIDE.md, development runbooks, skill extensions, wiki and issues), flowing through start, decide, wrap, release and publish." width="100%">
  </picture>
</p>

# harness

Shared rules, skills and release workflow for Claude Code, OpenAI Codex, Gemini CLI and Antigravity. A repository copies a tagged version with Git and records that version in `.agents/harness.md`.

| Part | Files | Role |
|---|---|---|
| Rules | `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` | Shared Git, wiki, issue, safety and writing rules |
| Skills | `.agents/skills/`, `.claude/skills/` | `start`, `decide`, `wrap`, `release`, `publish` |
| Wiki & Issues | `.wiki/`, GitHub Issues | Product state, requirements and decisions in `.wiki/`; open work in Issues |
| Optional modules | `.wiki/interface-text.md`, `.wiki/store-listings.md`, `.wiki/signing-and-devices.md` | Opt-in rules enabled in `PROJECT_GUIDE.md` |
| Project files | `PROJECT_GUIDE.md`, `.wiki/development.md`, `.agents/extensions/` | Project rules, `Checks`/`Release`/`Publish` steps and skill hooks kept on updates |

## Adopt or update

See [.agents/harness.md](.agents/harness.md) for file ownership and the Git steps to adopt a version or update to a newer tag. Forks use the same steps with their own URL.

This repository uses the harness itself: harness files sit at their target paths at the root, `skeleton/` and `skeleton-modules/` hold starters for project files, and [.wiki](.wiki/README.md) records the harness's own decisions.

## License

Extracted from [My Audio](https://github.com/bmartensen/my-audio). MIT license, see [LICENSE](LICENSE).
