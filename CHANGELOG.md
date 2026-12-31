# Changelog

Changes by released version, newest first, as an adopting repository sees them. Each entry names what an update requires beyond copying the harness-owned files. How to adopt and update: [harness](.agents/harness.md).

## 4.1

- **Local ticket drafts stay out of Git:** `.tickets/` holds drafts that a person or a tool writes as Markdown files and an assistant picks up when pointed to them. The new starter `skeleton/.gitignore` ignores `.ticket/` and `.tickets/`, and [issues](.wiki/repository-rules.md#issues) describes the rule. Open work still lives only in GitHub Issues.
- **Project action:**
  - Add the lines `.ticket/` and `.tickets/` to the project's `.gitignore`, or create it from the starter (`git show FETCH_HEAD:skeleton/.gitignore`).
  - Check with `git ls-files .ticket .tickets` that nothing in these folders is already tracked. Ignoring does not affect tracked files.

## 4.0

- **The wiki uses the [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) (OKF) 0.3:** every page starts with `type`, `title` and `description`, so assistants and viewers can choose pages without opening each one. Drafts and outdated pages are marked with `status`.
- **New index `.wiki/index.md`:** it replaces `.wiki/README.md`, declares the format and lists every page with its description.
- [Wiki pages](.wiki/repository-rules.md#wiki-pages) describes the fields and page types. `ticket`, `decide` and `wrap` follow it when they change the wiki.
- **Project action:**
  - Rename the index with `git mv .wiki/README.md .wiki/index.md`. Give it the front matter and list format of `skeleton/.wiki/index.md` (`git show FETCH_HEAD:skeleton/.wiki/index.md`).
  - Add front matter to every project-owned wiki page: `current-work.md` (`Status`), `app-requirements.md` (`Requirements`), `decisions.md` (`Decisions`), `development.md` (`Runbook`), store pages (`Store Listing`) and all other pages (usually `Reference`). The harness-owned pages already have it.
  - Replace `.wiki/README.md` in `README.md`, `CHANGELOG.md`, `PROJECT_GUIDE.md`, `.github/`, `.agents/extensions/`, wiki pages and project scripts, and update links to it from outside the repository. `git grep -nE "wiki/README|\(README\.md"` finds them.
  - Adjust project scripts that read wiki pages and expect the heading in the first line.

## 3.2

- **New `ticket` skill:** creates a GitHub issue for a bug or feature and implements it locally (`ticket <description>`), works on existing issues (`ticket #<n>`) or lists open work (`ticket`). It stops before the commit.
- **Optional worktrees:** tickets may be developed in Git worktrees so that several can run in parallel. `wrap` merges a ticket worktree into `develop` and removes it with its branch; `wrap all` does so for every ticket worktree.
- **Safer `wrap`:** a Gitleaks scan and a review for private content run before every push. In a public repository a finding or a missing scanner stops the push.
- **`release` includes publishing:** after the tag it offers the targets in `.wiki/development.md#publish`, each with its own confirmation. `release publish` distributes an existing tag. Claude Code and Codex no longer start `release` on their own.
- **Shorter rules:** `AGENTS.md` is about a third smaller, says when each skill applies and replaces the `start` skill. Procedures are described once.
- `decisions.md` keeps only decisions still in force; Git history is the archive.
- Supported clients are Claude Code, OpenAI Codex and Antigravity.
- **Project action:**
  - Remove the replaced files: `git rm -r .agents/skills/start .claude/skills/start .agents/skills/publish .claude/skills/publish GEMINI.md`.
  - If they exist, move `.agents/extensions/start.md` into `ticket.md` where still useful, and `.agents/extensions/publish.md` into `release.md`.
  - Replace mentions of `start`, `publish` and `GEMINI.md` in `PROJECT_GUIDE.md`, `.wiki/` and project scripts. `Publish` sections in `.wiki/development.md` keep working unchanged.
  - Install [Gitleaks](https://github.com/gitleaks/gitleaks) where a public repository is pushed from.
  - If tickets will run in worktrees, note under `Setup` in `.wiki/development.md` what a fresh checkout needs before it builds.

## 3.1

- Add documentation discipline and direct-engineering rules to `AGENTS.md`: write short, complete prose at the reader's level, describe what is present, and omit minor polish or detail implications that belong in code.
- Rewrite `README.md` concisely and replace the repository graphics with adaptive Light/Dark SVGs (`.github/harness-flow-dark.svg`, `.github/harness-flow-light.svg`) and the geometric mark (`.github/harness-mark.svg`).
- **Project action:** copy the updated Core files.

## 3.0

- **Lean Core policy in `AGENTS.md`:** `AGENTS_GUIDE.md` is folded directly into a concise, non-redundant `AGENTS.md` (~30 lines) covering universal Core rules only; `CLAUDE.md` and `GEMINI.md` import `@AGENTS.md` and `@PROJECT_GUIDE.md`. Antigravity and OpenAI Codex load the Core policy immediately without an extra file read.
- **Core plus optional harness modules:** `interface-text` (`.wiki/interface-text.md`), `store-listings` (`.wiki/store-listings.md` plus starters moved to `skeleton-modules/store-listings/.wiki/`) and `signing-and-devices` (`.wiki/signing-and-devices.md`, extracted from the former policy) are now opt-in harness modules listed in `PROJECT_GUIDE.md` under `## Harness` instead of mandatory Core ballast.
- **Update-safe project extensibility:** `.wiki/development.md` defines standardized `Checks`, `Release` and `Publish` runbooks, and each harness skill reads optional project-owned hooks from `.agents/extensions/<skill>.md` (never overwritten by updates).
- **Streamlined `start`, `decide` and `wrap`:** `start` gives a compact delta-only briefing with an optional `#issue`/topic focus argument; `decide` trims boilerplate, scopes web research and produces execution-ready issues (scope, non-goals, acceptance criteria); `wrap` scales proportionally, adds `/wrap checkpoint`, treats missing tickets at commit time as a brief note and fixes the stale v2.0 report wording (`Closes #<n>` closes on push to `develop`).
- **New `release` and `publish` skills:** `release` prepares version, changelog, wiki and artifacts on `develop`, runs checks, merges `Release <version>` into `main`, tags `v<version>` and syncs back into `develop` without going live; `publish` distributes an already-tagged `v<version>` to project-defined targets in `.wiki/development.md#publish` (automated CLI commands or guided manual checklists) with explicit confirmation before every external action.
- **Project action:** remove `AGENTS_GUIDE.md` (`git rm AGENTS_GUIDE.md`); check out the new 3.0 Core list (including `release` and `publish` skills and adapters); add the `## Harness` section from `skeleton/PROJECT_GUIDE.md` listing only the optional modules this repository needs (`interface-text`, `store-listings`, `signing-and-devices`), remove unused module files (`git rm` any unenabled `.wiki/interface-text.md` or `.wiki/store-listings.md`), and check out `.wiki/signing-and-devices.md` if needed; update `PROJECT_GUIDE.md` and `.wiki/README.md` references from `AGENTS_GUIDE.md` to `AGENTS.md`; structure `.wiki/development.md` into `Checks`, `Release` and `Publish` sections.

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
