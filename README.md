<p align="center"><img src=".github/harness.png" alt="Harness icon: a glowing heart inside a protective cage" width="160"></p>

# harness

Shared assistant harness for Claude Code, OpenAI Codex, Gemini CLI and Antigravity: one policy, canonical skills, wiki rules, GitHub conventions and a release workflow. A repository adopts it by copying a tagged version and records which version it uses.

## What it sets up

- **One policy for every client.** `AGENTS_GUIDE.md` holds the shared rules; `AGENTS.md`, `CLAUDE.md` and `GEMINI.md` only point to it and to the project's own `PROJECT_GUIDE.md`.
- **Three skills.** `start` orients a session, `grill-me` settles decisions and opens issues, `wrap` verifies and saves work on `develop`. They live in `.agents/skills/`; Claude Code adapters in `.claude/skills/` delegate to them.
- **A public wiki as the only project memory.** `.wiki/` holds current state, requirements and decisions (newest first), never personal state. Open work is GitHub Issues only.
- **Releases through pull requests.** `main` is protected and holds the latest release; work happens on `develop`; a release is a pull request `develop` → `main`, merged with a merge commit and tagged.
- **Store listings** for the Microsoft Store and Google Play, kept field by field in the wiki and updated with every release.

## Adopt or update

See [.agents/harness.md](.agents/harness.md): which files the harness owns, which the project owns, and the Git steps to adopt a version or update to a newer one. Adoption needs only Git and shows every change before anything is committed. Forks work the same way with their own URL.

This repository uses the harness itself: the harness-owned files at the root are the ones a project copies, `skeleton/` holds the starters for project-owned files, and [.wiki](.wiki/README.md) records the harness's own decisions.

## Credits and license

The harness was extracted from [My Audio](https://github.com/bmartensen/my-audio), where it grew. MIT license, see [LICENSE](LICENSE).
