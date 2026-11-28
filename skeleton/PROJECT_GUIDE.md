# Project Guide

What is specific to <product>. The shared policy is `AGENTS_GUIDE.md`; this guide adds to it and states deliberate deviations with their reason. Keep it short: knowledge belongs in `.wiki/`, open work in GitHub Issues.

## Product Direction
- <What the product is, for whom, and what it deliberately is not.>
- <Priorities: what comes first when goals conflict.>
- <Platforms and technology: primary and secondary targets, frameworks, what is undecided.>

## Issue Labels
The harness labels are in `.wiki/repository-rules.md#issues`. Project labels, synced the same way (`.wiki/repository-rules.md#label-sync`):

| Label | Color | Description |
|---|---|---|
| <e.g. `android`> | <e.g. `3ddc84`> | <e.g. Android only> |

## Repository
- Visibility: <public, or private>. Branch protection: <enforced as in `.wiki/repository-rules.md#repository-settings`, or by convention because the plan offers none for private repositories>.
- Push owners: <any, so forks work; or the GitHub owners every push URL must belong to, e.g. `https://github.com/<owner>/` and `git@github.com:<owner>/`>.

## Builds and Releases
- Build, test and publishing commands: `.wiki/development.md`.
- <Where the version is kept and how it is raised, e.g. a build properties file. Every project has one, websites included.>

## Additional Rules
- <Project rules beyond the harness, or "None".>

## Deviations from AGENTS_GUIDE.md
- <A rule of the harness this project does not follow, the rule that applies instead, and why; or "None".>
