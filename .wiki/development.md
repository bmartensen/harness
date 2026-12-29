---
type: Runbook
title: Development
description: Commands to check, release and publish the harness.
---

# Development

How to verify, release and publish the harness. Rules for branches, releases and verification are in [repository rules](repository-rules.md). There is nothing to build.

## Checks

Run at the repository root after a change (`ticket`), before committing (`wrap`) and before cutting a release (`release`).

### Windows PowerShell

```powershell
# 1. Core list and optional module paths exist
$harness = Get-Content .agents/harness.md -Raw
$coreLine = ([regex]::Match($harness, '(?ms)```text\r?\n([^\r\n]+)')).Groups[1].Value.Trim()
$corePaths = $coreLine -split '\s+'
$modulePaths = @('.wiki/interface-text.md', '.wiki/store-listings.md', '.wiki/signing-and-devices.md', 'skeleton-modules/store-listings/.wiki/microsoft-store.md', 'skeleton-modules/store-listings/.wiki/google-play.md')
($corePaths + $modulePaths) | Where-Object { -not (Test-Path $_) } | ForEach-Object { "missing: $_" }

# 2. Adoption checkout command matches the Core list exactly (expected: 1)
([regex]::Matches($harness, [regex]::Escape("git checkout FETCH_HEAD -- $coreLine"))).Count

# 3. Claude Code adapters match canonical name and description; only release blocks automatic starts
@('ticket', 'decide', 'wrap', 'release') | ForEach-Object {
  $a = (Get-Content ".agents/skills/$_/SKILL.md" -TotalCount 3) -join "`n"
  $c = (Get-Content ".claude/skills/$_/SKILL.md" -TotalCount 3) -join "`n"
  if ($a -ne $c) { "adapter differs: $_" }
}
Select-String -Path .claude/skills/*/SKILL.md -Pattern "^disable-model-invocation: true" | ForEach-Object { $_.Path }
Get-Content .agents/skills/release/agents/openai.yaml

# 4. Wiki pages and starters have type, title and description and are listed in their index
Get-ChildItem .wiki/*.md, skeleton/.wiki/*.md, skeleton-modules/*/.wiki/*.md | Where-Object Name -ne 'index.md' | ForEach-Object {
  $front = [regex]::Match((Get-Content $_ -Raw), '\A---\r?\n(.*?\n)---\r?\n', 'Singleline').Groups[1].Value
  foreach ($key in 'type', 'title', 'description') { if ($front -notmatch "(?m)^${key}: \S") { "missing ${key}: $_" } }
  $index = Join-Path $_.DirectoryName 'index.md'
  if ((Test-Path $index) -and -not (Select-String -Path $index -SimpleMatch -Pattern "]($($_.Name))" -Quiet)) { "not in index: $_" }
}

# 5. No secrets in history or tree
gitleaks git --redact .
gitleaks dir --redact .
```

### POSIX shell (Git Bash, Linux, macOS)

```sh
# 1. Core list and optional module paths exist
list=$(sed -n '/^```text$/{n;p;q}' .agents/harness.md)
for p in $list .wiki/interface-text.md .wiki/store-listings.md .wiki/signing-and-devices.md skeleton-modules/store-listings/.wiki/microsoft-store.md skeleton-modules/store-listings/.wiki/google-play.md; do
  test -e "$p" || echo "missing: $p"
done

# 2. Adoption checkout command matches the Core list exactly (expected: 1)
grep -cF "git checkout FETCH_HEAD -- $list" .agents/harness.md

# 3. Claude Code adapters match canonical name and description; only release blocks automatic starts
for s in ticket decide wrap release; do
  diff <(sed -n '1,3p' ".agents/skills/$s/SKILL.md") <(sed -n '1,3p' ".claude/skills/$s/SKILL.md") || echo "adapter differs: $s"
done
grep -l "^disable-model-invocation: true" .claude/skills/*/SKILL.md
cat .agents/skills/release/agents/openai.yaml

# 4. Wiki pages and starters have type, title and description and are listed in their index
for p in .wiki/*.md skeleton/.wiki/*.md skeleton-modules/*/.wiki/*.md; do
  test "${p##*/}" = index.md && continue
  front=$(tr -d '\r' < "$p" | awk 'NR==1 && $0!="---" {exit} NR>1 && $0=="---" {exit} NR>1')
  for k in type title description; do
    echo "$front" | grep -q "^$k: ." || echo "missing $k: $p"
  done
  index="${p%/*}/index.md"
  test ! -e "$index" || grep -qF "](${p##*/})" "$index" || echo "not in index: $p"
done

# 5. No secrets in history or tree
gitleaks git --redact .
gitleaks dir --redact .
```

Expected results: check 1 prints nothing, check 2 prints `1`, check 3 prints only the `release` adapter and `allow_implicit_invocation: false`, check 4 prints nothing, and both Gitleaks scans report no leaks. Also review changed files to ensure `skeleton/`, `skeleton-modules/` and harness-owned files contain no product, person or workstation specifics (see [PROJECT_GUIDE.md](../PROJECT_GUIDE.md)).

## Release

Steps run on `develop` by `release` before opening `Release <version>`:

1. Raise `Harness version` in [.agents/harness.md](../.agents/harness.md) and update [CHANGELOG.md](../CHANGELOG.md) (naming every project action) and [current work](current-work.md).
2. Run all commands in [Checks](#checks).
3. **Trial adoption:** adopt the candidate into a scratch copy of a repository (a temporary folder outside any working checkout) using the steps in [.agents/harness.md](../.agents/harness.md) with `git fetch <path of this checkout> develop`. Verify Core files, optional module checkout, kept project files, wiki front matter and index, and `git diff --staged`.
4. Complete the [publication audit](publication-checks.md#audit).

## Publish

### `github` (automated)
- **Artifacts:** none (tagged source release `v<version>` on `main`)
- **Command:**
  ```sh
  gh release create v<version> --verify-tag --title "Harness <version>" --notes "<changelog entry>"
  ```
- **Post-publish check:** Verify the release page and tag on GitHub (`gh release view v<version>`).
