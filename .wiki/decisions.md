# Durable decisions

Newest dated group first. Entries describe choices that currently govern the harness, each with its reason; detailed rules belong in the pages they govern. A superseded decision is folded into its replacement.

## 2026-11-28

- **A small, uniform label set:** every repository has `bug`, `enhancement`, `documentation`, `development` and `accessibility` with fixed colors and descriptions, so issues look and filter the same everywhere; the set is the one my-audio and this repository already used. GitHub's other default labels are neither required nor removed. The sync uses `gh label create --force` per label, which creates or corrects and never deletes, so it is safe to run again; project labels are listed in `PROJECT_GUIDE.md` and synced the same way (#3).

- **A versioned copy, not a template:** repositories adopt a tagged version of the harness by copying it and record the version in `.agents/harness.md`. A GitHub template repository was rejected because it is a one-time copy with neither a version nor an update path (#1).
- **The root is the harness:** harness-owned files sit at the root at the same paths as in an adopting repository, and this repository uses them itself, so there is no second copy to drift. Starters for project-owned files live in `skeleton/` and are copied once; a `template/` folder with a separate root copy was rejected for that drift (#1).
- **Separate files for harness and project:** harness-owned files contain only generic rules; product direction, labels, extra rules and deviations go to the project-owned `PROJECT_GUIDE.md`, and build, test and publishing commands to `.wiki/development.md`. An update therefore replaces whole files and never merges around marked project sections (#1).
- **Adoption by documented Git steps:** `git fetch` of the tag, `git checkout` of the harness-owned paths and review with `git diff --staged` before any commit. Git is the only requirement on every platform; a script would need a runtime and maintenance, and a skill would make the result depend on the assistant following it. Skeleton starters are extracted with `tar -k`, so existing project files are kept (#1).
- **Publication checks without a harness script:** `publication-checks.md` describes the inventory and review and uses Gitleaks as the secret scanner. Audit scripts with project-specific patterns, like My Audio's, stay project tooling (#1).
- **GitHub Issues instead of a wiki backlog:** open work lives only in issues, so the wiki stays a description of the current state and does not grow with lists of open items. Adopting the harness moves an existing wiki backlog into issues and deletes the page (#1).
- **Store pages:** a project keeps every store console field in page order, the localized listing texts and a short *What's new* in one wiki page per store, modelled on My Audio's Microsoft Store page, and updates it in every release; the harness owns the rules, the project the pages (#1).
