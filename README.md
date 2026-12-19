<p align="center"><img src=".github/harness-flow.svg" alt="Claude Code, OpenAI Codex, Gemini CLI and Antigravity enter through CLAUDE.md, AGENTS.md and GEMINI.md into one harness, which provides the Core policy, five shared skills (start, decide, wrap, release, publish), optional modules, the wiki, GitHub Issues and the release flow develop, pull request, main and version tag." width="100%"></p>

# harness

Shared assistant harness for Claude Code, OpenAI Codex, Gemini CLI and Antigravity: a lean Core policy, five canonical skills, optional domain modules, update-safe project extensibility, wiki rules, GitHub conventions and a separated release/publish workflow. A repository adopts it by copying a tagged version and records which version it uses.

## What it sets up

- **One lean Core policy for every client.** `AGENTS.md` holds the shared Core rules directly (loaded immediately by Antigravity and Codex); `CLAUDE.md` and `GEMINI.md` import it alongside the project's own `PROJECT_GUIDE.md`.
- **Five canonical skills.** `start` gives a delta briefing, `decide` settles decisions and opens execution-ready issues, `wrap` verifies and saves work on `develop` (proportionally or as a checkpoint), `release` prepares and tags a version on `main` without going live, and `publish` distributes a tagged release to project-defined channels. They live in `.agents/skills/`; Claude Code adapters in `.claude/skills/` delegate to them.
- **Optional modules & update-safe extensibility.** Domain rules (`interface-text`, `store-listings`, `signing-and-devices`) are opt-in modules rather than Core ballast. Each repository defines its own `Checks`, `Release` and `Publish` runbooks in `.wiki/development.md` and optional per-skill hooks in `.agents/extensions/<skill>.md`, untouched by updates.
- **A public wiki as the only project memory.** `.wiki/` holds current state, requirements and decisions (newest first), never personal state. Open work is GitHub Issues only.
- **Releases through pull requests.** `develop` is the default branch and shows the current state; `main` holds released versions only. A release is a pull request `develop` → `main`, merged with a merge commit and tagged.

## Adopt or update

See [.agents/harness.md](.agents/harness.md): Core vs. optional module files, project-owned files, and the pure Git steps to adopt a version or update to a newer one. Adoption needs only Git and shows every change before anything is committed. Forks work the same way with their own URL.

This repository uses the harness itself: the harness-owned Core and module files at the root are the ones a project copies, `skeleton/` and `skeleton-modules/` hold starters for project-owned files, and [.wiki](.wiki/README.md) records the harness's own decisions.

## Credits and license

The harness was extracted from [My Audio](https://github.com/bmartensen/my-audio), where it grew. MIT license, see [LICENSE](LICENSE).
