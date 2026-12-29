---
type: Runbook
title: Development
description: Setup, checks, release and publish runbooks.
---

# Development

Project runbooks for setup, checks, releases and publishing of <product>. Rules for branches, releases and verification are in [repository rules](repository-rules.md). The `ticket`, `wrap` and `release` skills read the sections below directly.

## Setup

<Prerequisites, how missing tools are found or installed (explicitly, never silently), and what a fresh checkout or worktree needs before it builds.>

## Checks

Run by `ticket` after a change, by `wrap` before committing and by `release` before cutting a version. The secret scan is part of `wrap` and `release` ([publication checks](publication-checks.md)):

```sh
<build command>
<test command>
```

<What each check covers; where outputs and logs go (ignored folders only).>

## Release

Steps run on `develop` by `release` before opening `Release <version>` (version bump, artifact build, release verification; uploads belong under Publish):

1. Raise the version in `<version file>` and update `CHANGELOG.md` and [current work](current-work.md).
2. <Build or export the release artifact(s) into an ignored output folder, e.g. package, static site bundle or master files.>
3. <Optional: update store *What's new* pages if using the `store-listings` module, or run project-specific release audit scripts.>
4. Complete the [publication audit](publication-checks.md#audit).

## Publish

Targets that `release` offers after tagging `v<version>` (each needs explicit confirmation):

### `<target-a, e.g. github>` (automated)
- **Artifacts:** `<built files or none>`
- **Command:**
  ```sh
  <publish or deploy command for v<version>>
  ```
- **Post-publish check:** `<how to verify the published result>`

### `<target-b, e.g. website / store / distributor>` (automated or manual checklist)
- **Artifacts & metadata:** `<files, listing page or metadata checklist>`
- **Steps:**
  1. `<exact deploy command or manual upload step>`
  2. `<optional Follow-up <version> PR if main needs post-release links>`
- **Post-publish check:** `<how to verify the published result>`

## Signing

<Only when using the `signing-and-devices` module: how release signing is configured with developer-owned keys outside the checkout, without any secrets. Delete this section otherwise.>
