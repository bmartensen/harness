# Requirements

What the harness provides; open work is tracked in [issues](https://github.com/bmartensen/harness/issues).

## Purpose

One assistant setup for every repository of the maintainer and anyone who adopts it, instead of drifting copies. It works the same in Claude Code, OpenAI Codex, Gemini CLI and Antigravity, and in forks and repositories of other owners.

## Contents

- **Policy:** `AGENTS_GUIDE.md` (generic), the pointer files `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`, and the project-owned `PROJECT_GUIDE.md` for product direction, labels, builds and deviations.
- **Skills:** `start`, `wrap` and `grill-me` in `.agents/skills/`, Claude Code adapters in `.claude/skills/`, and `.agents/README.md` with the client matrix and discovery paths.
- **Wiki rules:** the harness-owned pages collaboration, interface text, repository rules (branches and releases, issues, ticket first, changelog, verification, repository settings), publication checks and store listings. The wiki is public and holds no personal state.
- **Skeleton:** starters for `PROJECT_GUIDE.md`, `CHANGELOG.md`, the wiki index, current work, requirements, decisions (reverse-chronological, dated groups), development, issue forms, Microsoft Store and Google Play pages, and a Claude Code `.claude/settings.json` that turns off commit and pull request attribution (from 2.0).
- **GitHub conventions:** issue forms, the labels `bug`, `enhancement`, `documentation`, `development` and `accessibility` with fixed colors and descriptions and a sync that never deletes, project labels in `PROJECT_GUIDE.md`, a milestone per planned version and merge commits only.
- **Branch model (from 2.0):** `develop` is the default branch: all work lands there, visitors see the current state, contributor pull requests target it, and `Closes #<n>` closes an issue when its work reaches `develop`; the milestone shows the release that ships it. `develop` is protected against force pushes and deletion. `main` holds released versions only: it changes through a release pull request `Release <version>`, or through a `Follow-up <version>: <change>` pull request for content published from `main` that can only be completed after the release (such as download links to the GitHub release), never for documentation or wiki changes. `main` is protected (pull requests only, admins included, no required approval).
- **Every project is versioned:** each release has a version, a tag and a changelog entry, websites included; there are no date-named releases.
- **Private repositories (from 2.0):** where the GitHub plan offers no branch protection for a private repository, the protection rules apply by convention. A project may restrict pushes to named repository owners in `PROJECT_GUIDE.md`; both are settings of the project, not deviations.

## Adoption and updates

- `.agents/harness.md` lists the harness-owned files and records the version in use; it is itself harness-owned, so copying a version records it.
- Adoption and updates are documented Git steps (`git fetch` of the tag, `git checkout` of the harness-owned paths, review with `git diff --staged`). They need no script, no runtime and no remote.
- Adoption never overwrites a project-owned file: skeleton starters are copied only where the file is missing. An update never touches project-owned files; the changelog names project actions.
- Forks and other owners use the same steps with their URL; the harness itself has no owner or remote allowlist (a private project may name one, see above).

## Exclusions

- Project-specific build, signing and site tooling, including audit scripts with project patterns.
- Moving existing repositories onto the harness; that happens in issues of those repositories.
- A GitHub template repository, because a template has no version or update path.
