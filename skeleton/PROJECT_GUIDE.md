# Project Guide

What is specific to <product>. The shared Core policy is `AGENTS.md`; this guide adds to it, enables optional harness modules and states deliberate deviations with their reason. Keep it short: knowledge belongs in `.wiki/`, open work in GitHub Issues.

## Product Direction
- <What the product is, for whom, and what it deliberately is not.>
- <Priorities: what comes first when goals conflict.>
- <Platforms, channels and technology: primary and secondary targets, frameworks, what is undecided.>

## Harness
- Enabled optional modules: <none, or any of `interface-text`, `store-listings`, `signing-and-devices` (see `.agents/harness.md`)>.
- Skill extensions: <none, or list project-owned `.agents/extensions/<skill>.md` files and custom skills in `.agents/skills/`>.

## Issue Labels
The harness labels are in `.wiki/repository-rules.md#issues`. Project labels, synced the same way (`.wiki/repository-rules.md#label-sync`):

| Label | Color | Description |
|---|---|---|
| <e.g. `android`> | <e.g. `3ddc84`> | <e.g. Android only> |

## Repository
- Visibility: <public, or private>. Branch protection: <enforced as in `.wiki/repository-rules.md#repository-settings`, or by convention because the plan offers none for private repositories>.
- Push owners: <any, so forks work; or the GitHub owners every push URL must belong to, e.g. `https://github.com/<owner>/` and `git@github.com:<owner>/`>.

## Builds, Releases and Publishing
- Checks, release and publish runbooks: `.wiki/development.md`.
- <Where the version is kept and how it is raised, e.g. a build properties file or manifest. Every project has one, websites and media projects included.>

## Additional Rules
- <Project rules beyond the harness, or "None".>

## Deviations from AGENTS.md
- <A rule of the harness this project does not follow, the rule that applies instead, and why; or "None".>
