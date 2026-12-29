# repo-template: what every change passes

Run everything: there is no single check command yet.
`plans/01-quality-gates.md` lands `make check` and CI that runs it on every
pull request. Until then a change passes when the checks below are clean.

Recorded on 22/10/2026 from what the repository already runs; nothing here
is new.

## Toolchain

| What | Version | Pinned in |
| --- | --- | --- |
| pre-commit hooks | gitleaks v8.30.1, pre-commit-hooks v6.0.0, ruff-pre-commit v0.16.3 | `.pre-commit-config.yaml` |
| Shared security gate | `izam-mohammed/.github`, by commit SHA | `.github/workflows/security.yml` and `release.yml` |

## Checks

| Check | Tool | Config | Command | Passing means |
| --- | --- | --- | --- | --- |
| Secret scan (local) | gitleaks via pre-commit | `.pre-commit-config.yaml` | `pre-commit run --all-files` | no findings |
| Hygiene (local) | pre-commit-hooks | `.pre-commit-config.yaml` | `pre-commit run --all-files` | no findings |
| Python lint and format (for repos made from it) | ruff via pre-commit | `.pre-commit-config.yaml` | `pre-commit run --all-files` | no findings (no Python files here) |
| Security gate (release and by hand) | gitleaks (blocking), osv-scanner, semgrep, zizmor (reporting) | `.github/workflows/release.yml`, `security.yml` | push a `v*` tag, or `gh workflow run security.yml` | stage 1 green; last run by hand green on 29/12/2026 |
| Workflow security | zizmor | none | `zizmor .github/workflows` (by hand) | 0 findings, 1 suppressed, zizmor 1.31.1 on 22/10/2026 |
| Updates | Dependabot | `.github/dependabot.yml` | weekly | the `uv` job fails here ("No files found in /", run of 15/10/2026), as the template has no `uv.lock` |

## Tests

None. Coverage: not applicable to the template itself, which holds
configuration and no code. What it must prove is that a repository made
from it passes its own check in each language: that test is planned in
`plans/01-quality-gates.md`.

## Constraints

- A GitHub template repository: every file here is copied into each new
  repository, so anything added must be right for the new repository, or
  removed by its setup step.
- Two values must be edited by hand after creation today: `ecosystem` in
  `.github/workflows/security.yml` and `release.yml`, and
  `package-ecosystem` in `.github/dependabot.yml` (`README.md`).
- The runner is not edited by hand. Both workflows ask for the laptop
  (`self-hosted, linux, izam-linux`) only when the repository is private and
  belongs to `izam-mohammed`, and for `ubuntu-latest` in every other case, a
  missing field included. A public repository must never use the laptop:
  anyone who opens a pull request could run code on it.
- A private repository needs its laptop runner before the first tag:
  `ghrunner add <name>`, from the owner's dotfiles.

## Conventions

- Commits: lowercase Conventional Commits (`ci: ...`, `docs: ...`); no
  attribution lines.
- README voice: casual, first person, `~` asides (`README.md`); keep it in
  README-facing text.

## CI

`.github/workflows/release.yml` calls the shared gate when a `v*` tag is
pushed, and creates the GitHub release if the gate passes.
`.github/workflows/security.yml` runs the same gate by hand. Nothing runs on
a pull request. No lint or test job. This repository is public, so its own
runs are on `ubuntu-latest`.

## Decided

- The shared gate over a local copy of it (`6afe3ec`).
- The runner follows the repository's visibility and owner, over a value set
  by hand (29/12/2026): GitHub refuses hosted jobs on the owner's private
  repositories.
- ruff in pre-commit as the Python default (`6afe3ec`).
