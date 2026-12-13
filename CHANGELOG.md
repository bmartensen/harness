# Changelog

Changes by released version, newest first, as an adopting repository sees them. Each entry names what an update requires beyond copying the harness-owned files. How to adopt and update: [harness](.agents/harness.md).

## 2.1

- The `grill-me` skill is renamed to `decide` across all clients (`.agents/skills/decide` and `.claude/skills/decide`), so the three skills form a uniform verb set (`start`, `decide`, `wrap`) and no longer collide with Antigravity's built-in `/grill-me` slash command.
- [Publication checks](.wiki/publication-checks.md) explicitly lists `.claude/settings.json` among the harness files that may be published, so project-specific release audits can allow it without guessing.
- **Project action:** remove the replaced skill directories (`git rm -r .agents/skills/grill-me .claude/skills/grill-me`), and update project-specific publication audit scripts to allow `.claude/settings.json` if they reject client config files outside skill entrypoints.

## 2.0

- `develop` is the default branch, so visitors see the current state, and issues close when their work reaches `develop`; their milestone names the release. `develop` is protected against force pushes and deletion.
- `main` holds released versions only: besides release pull requests it takes only `Follow-up <version>: <change>` pull requests for content published from `main` that needs the finished release. Documentation and wiki changes stay on `develop`.
- Every project has a version, websites included.
- Private repositories are covered by the rules: branch protection by convention where the plan offers none, and optional push owners. Both go into the new Repository section of `PROJECT_GUIDE.md` instead of a deviation.
- New project-owned starter `.claude/settings.json`: turns off Claude Code's commit and pull request attribution, which `AGENTS_GUIDE.md` forbids.
- **Project action:** set `develop` as default branch and protect it ([repository settings](.wiki/repository-rules.md#repository-settings)). Add the Repository section from `skeleton/PROJECT_GUIDE.md` and move deviations about branch protection or a push allowlist into it. Copy `skeleton/.claude/settings.json`, or merge its `attribution` into an existing `.claude/settings.json`. A project without versions introduces one.

## 1.1

- A uniform label set: `bug`, `enhancement`, `documentation`, `development` and `accessibility`, each with a fixed color and description, and a label sync that creates or corrects them without deleting anything ([repository rules](.wiki/repository-rules.md#label-sync)).
- Project labels are listed in `PROJECT_GUIDE.md` with color and description and synced the same way.
- **Project action:** run the label sync once; list existing project labels in `PROJECT_GUIDE.md` as a table.

## 1.0

- First version, extracted from My Audio: `AGENTS_GUIDE.md` with the pointer files `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`, the skills `start`, `wrap` and `grill-me` with Claude Code adapters, and the wiki rule pages collaboration, interface text, repository rules, publication checks and store listings.
- Project specifics live in the project-owned `PROJECT_GUIDE.md` and `.wiki/development.md`; `skeleton/` provides starters for them, the wiki, the changelog, issue forms and Microsoft Store and Google Play pages.
- Open work is GitHub Issues only; a backlog page in the wiki moves to issues on adoption.
