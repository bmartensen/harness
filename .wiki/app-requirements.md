# Requirements

What the harness provides; open work is tracked in [issues](https://github.com/bmartensen/harness/issues).

## Purpose

One assistant setup for every repository of the maintainer and anyone who adopts it, instead of drifting copies. It works the same in Claude Code, OpenAI Codex, Gemini CLI and Antigravity, and in forks and repositories of other owners.

## Contents

- **Policy (Core, from 3.0):** a concise `AGENTS.md` (generic core rules only, folding in the former `AGENTS_GUIDE.md`), thin client entrypoints `CLAUDE.md` and `GEMINI.md` importing `@AGENTS.md` and `@PROJECT_GUIDE.md`, and the project-owned `PROJECT_GUIDE.md` for product direction, enabled harness modules, labels, builds, extra rules and deviations.
- **Skills (Core, from 3.0):** `start`, `decide`, `wrap`, `release` and `publish` in `.agents/skills/`, Claude Code adapters in `.claude/skills/`, and `.agents/README.md` with the client matrix and discovery paths.
  - `start` gives a compact delta-only briefing and accepts an optional `#issue` or topic focus.
  - `decide` interviews concisely, scopes web research to external UX/tech choices, records decisions in `.wiki/` and opens execution-ready GitHub issues (scope, non-goals, acceptance criteria).
  - `wrap` scales proportionally between quick fixes/checkpoints (`/wrap checkpoint`) and full feature wraps, keeping commit/push safety intact.
  - `release` prepares a version on `develop` (version bump, changelog, wiki, project release build steps from `.wiki/development.md#release`, publication checks), opens and merges `Release <version>` into `main`, tags `v<version>` and syncs `main` back into `develop` — without publishing externally.
  - `publish` distributes an already-tagged `v<version>` to one or more project-defined targets in `.wiki/development.md#publish` (automated commands or guided manual checklists), requiring explicit confirmation before every external or irreversible action.
- **Extensibility (from 3.0):** public project runbooks (`Checks`, `Release`, `Publish`) live in `.wiki/development.md`; optional assistant-only per-skill extensions live in project-owned `.agents/extensions/<skill>.md` files read automatically by the matching harness skill; projects may also keep their own custom skills under `.agents/skills/`. None of these are touched by harness updates.
- **Wiki rules (Core):** the harness-owned pages collaboration, repository rules (branches and releases, issues, ticket first, changelog, verification, repository settings) and publication checks. The wiki is public and holds no personal state.
- **Optional harness modules (from 3.0):** `interface-text` (`.wiki/interface-text.md`), `store-listings` (`.wiki/store-listings.md` plus store page starters) and `signing-and-devices` (`.wiki/signing-and-devices.md`). Stored at their target paths so adopting and updating opted-in modules stays pure `git diff`/`git checkout`; opted-in modules are recorded in `PROJECT_GUIDE.md`.
- **Skeleton:** starters for `PROJECT_GUIDE.md`, `CHANGELOG.md`, the wiki index, current work, requirements, decisions (reverse-chronological, dated groups), development (with `Checks`, `Release` and `Publish` sections), issue forms, `.claude/settings.json` (turning off commit and pull request attribution), and optional store page starters (`microsoft-store.md`, `google-play.md`) for the `store-listings` module.
- **GitHub conventions:** issue forms, the labels `bug`, `enhancement`, `documentation`, `development` and `accessibility` with fixed colors and descriptions and a sync that never deletes, project labels in `PROJECT_GUIDE.md`, a milestone per planned version and merge commits only.
- **Branch model (from 2.0):** `develop` is the default branch: all work lands there, visitors see the current state, contributor pull requests target it, and `Closes #<n>` closes an issue when its work reaches `develop`; the milestone shows the release that ships it. `develop` is protected against force pushes and deletion. `main` holds released versions only: it changes through a release pull request `Release <version>`, or through a `Follow-up <version>: <change>` pull request for content published from `main` that can only be completed after the release (such as download links to the GitHub release), never for documentation or wiki changes. `main` is protected (pull requests only, admins included, no required approval).
- **Every project is versioned:** each release has a version, a tag and a changelog entry, websites included; there are no date-named releases.
- **Private repositories (from 2.0):** where the GitHub plan offers no branch protection for a private repository, the protection rules apply by convention. A project may restrict pushes to named repository owners in `PROJECT_GUIDE.md`; both are settings of the project, not deviations.

## Agreed for 3.2

The sections above describe 3.1. [Milestone 3.2](https://github.com/bmartensen/harness/milestone/7) changes the following:

- **Skills:** `ticket`, `decide`, `wrap` and `release`. `AGENTS.md` says when each applies and how to orient in a repository, which replaces `start`.
- **`ticket`:** `ticket <description>` creates an issue and implements it locally, `ticket #<n>` works on an existing one, and `ticket` alone lists open issues and suggests one. It ends with verified, uncommitted changes.
- **`wrap`:** scans for secrets and reviews for private content before every push to a public repository; a finding stops the push.
- **`release`:** starts only on explicit request and, after the tag, offers the targets in `.wiki/development.md#publish`, each with its own confirmation. This replaces `publish`.
- **Clients:** Claude Code, OpenAI Codex and Antigravity.

## Adoption and updates

- `.agents/harness.md` lists the harness-owned files and records the version in use; it is itself harness-owned, so copying a version records it.
- Adoption and updates are documented Git steps (`git fetch` of the tag, `git checkout` of the harness-owned paths, review with `git diff --staged`). They need no script, no runtime and no remote.
- Adoption never overwrites a project-owned file: skeleton starters are copied only where the file is missing. An update never touches project-owned files; the changelog names project actions.
- Forks and other owners use the same steps with their URL; the harness itself has no owner or remote allowlist (a private project may name one, see above).

## Exclusions

- Project-specific build, signing and site tooling, including audit scripts with project patterns.
- Moving existing repositories onto the harness; that happens in issues of those repositories.
- A GitHub template repository, because a template has no version or update path.
