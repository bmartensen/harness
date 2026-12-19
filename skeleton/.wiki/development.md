# Development

Project runbooks for setup, checks, releases and publishing of <product>. Rules for branches, releases and verification are in [repository rules](repository-rules.md). The `wrap`, `release` and `publish` skills read the sections below directly.

## Setup

<Prerequisites and how missing tools are found or installed (explicitly, never silently).>

## Checks

Run before committing (`wrap`) and before cutting a release (`release`):

```sh
<build command>
<test command>
```

<What each check covers; where outputs and logs go (ignored folders only).>

## Release

Steps run on `develop` by `release` before opening `Release <version>` (version bump, artifact build, release verification — **no external uploads**):

1. Raise the version in `<version file>` and update `CHANGELOG.md` and [current work](current-work.md).
2. <Build or export the release artifact(s) into an ignored output folder, e.g. package, static site bundle or master files.>
3. <Optional: update store *What's new* pages if using the `store-listings` module, or run project-specific release audit scripts.>
4. Complete [publication checks](publication-checks.md) (`gitleaks git --redact .` and `gitleaks dir --redact .`).

## Publish

Targets distributed from an already-tagged `v<version>` by `publish` (each target requires explicit confirmation):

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
