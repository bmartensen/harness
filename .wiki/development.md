# Development

How to check and publish the harness. Rules for branches, releases and verification are in [repository rules](repository-rules.md). There is nothing to build.

## Checks

Run from Git Bash or another POSIX shell at the repository root:

```sh
# every harness-owned path exists
for p in $(sed -n '/^```text$/{n;p;q}' .agents/harness.md); do test -e "$p" || echo "missing: $p"; done

# the adoption command copies exactly the harness-owned list
list=$(sed -n '/^```text$/{n;p;q}' .agents/harness.md); grep -cF "git checkout FETCH_HEAD -- $list" .agents/harness.md

# Claude Code adapters repeat the canonical name and description
for s in start wrap grill-me; do diff <(sed -n '1,4p' .agents/skills/$s/SKILL.md) <(sed -n '1,4p' .claude/skills/$s/SKILL.md) || echo "adapter differs: $s"; done

# no secrets in history or tree
gitleaks git --redact .
gitleaks dir --redact .
```

The first command prints nothing, the second prints `1`, the third prints nothing, and both Gitleaks scans report no leaks. Also read every changed file for product, person or workstation specifics (see [PROJECT_GUIDE.md](../PROJECT_GUIDE.md)).

**Trial adoption:** before a release, adopt the candidate into a scratch copy of a real repository (a clone in a temporary folder, never the working checkout) with the steps in [.agents/harness.md](../.agents/harness.md), using `git fetch <path of this checkout> develop` instead of the tag. Check that project files were kept, skeleton starters were added only where missing, and `git diff --staged` shows the expected changes.

## Publishing a version

The release follows [branches and releases](repository-rules.md#branches-and-releases): raise `Harness version` in `.agents/harness.md`, add the `CHANGELOG.md` entry, run the checks and the trial adoption, open the release pull request, merge it with a merge commit and tag `v<version>` on the merge commit. On explicit request, publish a GitHub release from the tag with the changelog entry as notes:

```sh
gh release create v<version> --verify-tag --title "Harness <version>" --notes "<changelog entry>"
```
