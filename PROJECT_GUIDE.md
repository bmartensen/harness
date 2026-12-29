# Project Guide

What is specific to the harness repository. The shared policy is `AGENTS.md`; this guide adds to it and states deliberate deviations with their reason. Knowledge belongs in `.wiki/`, open work in GitHub Issues.

## Product Direction
- The harness is a shared assistant setup for Claude Code, OpenAI Codex and Antigravity: a lean Core policy, four canonical skills (`ticket`, `decide`, `wrap`, `release`), a wiki in the Open Knowledge Format, optional harness modules, update-safe project extensibility, GitHub conventions and a release workflow. Repositories adopt it by copying a tagged version ([harness](.agents/harness.md)); it is not a GitHub template repository, because a template has neither a version nor an update path.
- It stays generic: nothing in a harness-owned file, `skeleton/` or `skeleton-modules/` may name a product, a person's devices or workstation, or a path outside the repository. Project content belongs in the adopting repository's project-owned files.
- It stays small. A rule earns its place in the Core when it applies to every repository; domain rules belong in optional modules, and project specifics belong in `PROJECT_GUIDE.md`, `.wiki/development.md` or `.agents/extensions/`.
- No runtime and no script: adoption and updates are documented Git steps, so the harness works wherever Git runs.

## Harness
- Enabled optional modules: none (the harness repository hosts the module files at their target paths so adopting repositories can check them out directly).

## Issue Labels
- Harness labels only (`.wiki/repository-rules.md#issues`); no project labels.

## Repository
- Visibility: public. Branch protection: enforced as in `.wiki/repository-rules.md#repository-settings`.
- Push owners: any, so forks work.

## Builds and Releases
- There is nothing to build. Checks, release and publish steps are in `.wiki/development.md`.
- The version is the `Harness version` line in `.agents/harness.md`, raised on `develop` together with the `CHANGELOG.md` entry. Tags are `v<major>.<minor>` (e.g. `v3.0`); a minor version may add, rename or remove harness-owned files when the changelog names the steps; a major version changes how projects work or the format of project-owned files.

## Additional Rules
- `skeleton/` (Core) and `skeleton-modules/` (optional modules) hold starters with `<placeholder>` values only, never content of a real project.
- Every change an adopting repository has to act on (a new, renamed or removed harness file, a new skeleton page, a new required setting) is named in the `CHANGELOG.md` entry of its version.
- The harness was extracted from My Audio (MIT); keep that credit in `README.md` and `.agents/harness.md`.

## Deviations from AGENTS.md
- Harness-owned files are edited directly here, because this repository is their source. `AGENTS.md` forbids local edits only in adopting repositories, where an update would discard them.
