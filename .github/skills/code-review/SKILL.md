---
name: code-review
description: "Review pull requests and diffs in iac-modules — the reusable Terraform modules, stacks and Terragrunt runner images — against the rios0rios0/guide standards, with extra weight on module interface stability, state and secret handling, and provider version pinning. Use when reviewing a PR, a branch, or staged changes here."
---

# Code review — `iac-modules`

`iac-modules` holds reusable Terraform modules (`azm_app_service`, `azm_container_registry`, `azm_storage_container`), pre-composed stacks for direct Terragrunt use, and the Terragrunt runner Dockerfiles published to GitHub Packages. Module inputs and outputs are a public interface consumed by live infrastructure.

## When to use this skill

Use it whenever you are asked to review a pull request, a diff, a branch, or staged changes
in this repository — and before opening a pull request of your own, as a self-check. It is a
**review** skill: it produces findings, not commits.

## Source of truth

The canonical engineering standards live in the
**[rios0rios0/guide wiki](https://github.com/rios0rios0/guide/wiki)**. This file is a
repo-tailored index into that guide plus the rules that only apply here. Precedence, highest
first:

1. This repository's `.github/copilot-instructions.md`, `AGENTS.md`, and `CONTRIBUTING.md` —
   they describe *this* codebase and its load-bearing invariants.
2. The **rios0rios0/guide** wiki — the shared standard.
3. General language idiom.

When the guide and a general convention disagree, the guide wins. When this file and the
guide disagree, the guide wins and this file should be corrected in the same pull request.

### Guide pages that apply here

| Topic | Page |
|-------|------|
| YAML Conventions — `.yaml`, single quotes, unquoted scalars | [YAML](https://github.com/rios0rios0/guide/wiki/YAML) |
| Git Flow — branches, commits, SemVer, breaking changes | [Git-Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) |
| Documentation & Change Control — changelog and docs discipline | [Documentation-&-Change-Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) |
| CHANGELOG Formatting — capitalisation and backticks | [CHANGELOG-Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting) |
| Security — OWASP checklist, secret hygiene, SAST | [Security](https://github.com/rios0rios0/guide/wiki/Security) |
| CI & CD — pipeline stages and the local quality gates | [CI-&-CD](https://github.com/rios0rios0/guide/wiki/CI-&-CD) |
| Code Style — baseline naming and the operations vocabulary | [Code-Style](https://github.com/rios0rios0/guide/wiki/Code-Style) |

## How to run the review

1. **Establish the range.** Resolve the default branch with
   `git symbolic-ref refs/remotes/origin/HEAD` (strip `refs/remotes/origin/`; fall back to `main`),
   then read the diff with `git diff <default>...HEAD` and the file list with
   `git diff <default>...HEAD --name-only`.
2. **Read whole files, not just hunks.** A hunk cannot show a force-new attribute change, a
   variable a stack still passes, or an output another module consumes. Open every changed
   file in full, plus the modules and stacks that reference it.
3. **Check the change set as a unit** — not only the code. A change that alters behaviour,
   configuration, or architecture is incomplete without its changelog entry and its
   documentation update, and that omission is a finding in its own right.
4. **Map every finding to a rule.** Each finding must name the rule it breaks and link the
   guide page (or the repository file) that states it. A comment that cannot be traced to a
   rule is a suggestion, not a defect — label it as such.
5. **Report, do not rewrite.** Produce the review in the output format below. Only edit files
   when the request explicitly asks for fixes.

## What matters most in `iac-modules`

These are the checks that catch real defects in this repository. Work through
them before the generic ones.

- **A variable or output change is a breaking change.** Renaming, removing, or re-typing anything in `variables.tf` or `outputs.tf` breaks every consumer's plan. It needs the three-place breaking-change flag and a MAJOR bump — and a deprecation path where one is possible.
- **Watch for silent destroy-and-recreate.** A change to a `name`, a location, or another force-new attribute replaces live infrastructure. Say so explicitly in the review; a storage account or registry recreated in production is data loss.
- **Secrets never become Terraform outputs or defaults.** Sensitive values are marked `sensitive = true`, and a credential in a variable default is a **Critical** finding — state files are frequently readable.
- **Provider and module versions are pinned.** An unpinned `required_providers` constraint makes every plan non-reproducible and can pull a breaking major on a quiet day.
- **`azm_` is Azure and `aws_` is AWS.** A new module follows that prefix convention and is self-contained: `main.tf`, `variables.tf`, `outputs.tf`.
- **Stacks compose modules, they do not duplicate them.** Logic copied from a module into `stacks/` will drift.
- **Every variable has a `description` and, where it is safe, a `type` and a default.** An undescribed variable becomes an undocumented interface.
- **`terraform fmt -recursive` runs from the repository root; `terraform validate` runs inside a module directory** — there are no root-level `.tf` files, so validating from the root proves nothing.
- **The runner Dockerfiles pin Terraform and Terragrunt, and the AWS CLI is hash-locked in `containers/requirements.txt`**; the Azure CLI is not pinned (it is installed from `aka.ms/InstallAzureCLIDeb`). Images are published on release; `entrypoint.sh` supports both directory and command invocation modes — keep both working.
- `scm_integration.ps1` runs with deployment credentials; parameters must be quoted and never interpolated from untrusted input.

### Commands a reviewer should be able to quote

```bash
terraform fmt -recursive                 # from the repository root
cd modules/<name> && terraform init -backend=false && terraform validate
docker build -f containers/terragrunt-azm.Dockerfile containers/  # context is containers/, not the repo root
```

### YAML

See [YAML Conventions](https://github.com/rios0rios0/guide/wiki/YAML). The extension is `.yaml`, never `.yml`. String values are
single-quoted; double quotes appear only where interpolation or an escape needs them;
booleans and numbers are never quoted. This applies to workflows, compose files, manifests,
and YAML blocks inside Markdown.

## Tests

There is no automated test suite. Verification is `terraform fmt`, `terraform validate` inside each touched module, and a `terraform plan` against a scratch subscription — with the plan output read for replacements before merging.

## Documentation and change control

See [Documentation & Change Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) and
[CHANGELOG Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting).

This repository uses **chlog fragments**. `CHANGELOG.md` is generated and is never edited by
hand.

- Every change ships a fragment created with `chlog new --kind <Kind> --body '…'`, staged in
  the **same commit** as the code. Kinds: `Added`, `Changed`, `Deprecated`, `Removed`,
  `Fixed`, `Security`.
- A backward-incompatible change to the public interface additionally carries `--breaking`.
  The kind alone never triggers a major bump.
- A hand-edited `CHANGELOG.md`, or a code change with no fragment under
  `.changes/unreleased/`, is a **Critical** finding — `chlog check` fails the build for it.
- Fragment bodies start with a lowercase verb in simple past tense, capitalise proper nouns
  (GitHub, Go, Docker), and wrap code identifiers and versions in backticks.
- `README.md` is updated whenever usage, setup, configuration, or architecture changes;
  `.github/copilot-instructions.md` and `AGENTS.md` whenever the workflow, commands, or
  structure changes (`CLAUDE.md` holds only the `@AGENTS.md` import). Documentation and code
  ship in one commit.

## Git Flow and pull-request hygiene

See [Git Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) and [Merge Guide](https://github.com/rios0rios0/guide/wiki/Merge-Guide).

- Branch names are `feat/`, `fix/`, `refactor/`, `chore/`, `test/`, or `docs/` followed by a
  ticket ID or a short slug — `feat/TICKET-000`, `fix/input-mask`.
- Commit subjects are `type(SCOPE): message`: simple past tense (`added`, `fixed`, `changed`,
  `removed`), lowercase first word, no trailing period, code identifiers in backticks.
- Branches are synchronised with `git rebase`, never `git merge`. A merge commit from the
  default branch inside a feature branch is a finding.
- Breaking changes are flagged in **three** places: the commit footer
  (`**BREAKING CHANGE:** …`), the changelog, and the pull-request description. One or two of
  the three is not enough.
- Versions follow [SemVer](https://semver.org/): MAJOR for incompatible changes, MINOR for
  features, PATCH for fixes.

## Security

See [Security](https://github.com/rios0rios0/guide/wiki/Security).

- **No hard-coded secrets.** API keys, tokens, passwords, and private keys belong in
  environment variables or a secret manager — never in source, tests, fixtures, or the
  changelog. A secret that reaches a commit must be rotated, not merely deleted.
- **Never write a PEM header sentinel or a realistic key shape into a fixture**
  (GitHub `ghp_` prefixes, OpenAI `sk-` prefixes, AWS `AKIA` prefixes, Slack `xoxb`
  prefixes, JWT-shaped strings, or the dashed `BEGIN …` banners). Gitleaks matches
  the shape, not the value, so a placeholder that merely *looks* like a credential
  fails the pipeline. Use inert placeholders such as `fixture-token-placeholder`.
- **Suppressions must be justified.** Entries in `.gitleaksignore`, `.trivyignore`,
  `.semgrepignore`, or `.codeql-false-positives` need a fingerprint, a dated comment, and a
  reason. A suppression added to silence a real finding is a Critical.
- Validate and sanitise every external input; use parameterised queries; apply least
  privilege; keep secrets out of logs.
- Dependency manifest changes are reviewed for new transitive vulnerabilities. When a fix
  exists, bump the version rather than suppressing the finding.

## What not to flag

A review that raises noise gets ignored. Do not report these:

- The three modules looking structurally identical — that is the module contract.
- The absence of `make` targets; this repository uses the Terraform CLI directly.
- Anything the guide does not require and this file does not list, unless it is a genuine correctness or security defect — say so plainly and label it a Suggestion.

## Review output format

```
## Code review: <branch or PR>

### Critical (must fix before merge)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule> (<guide page or repo file>)

### Warning (should fix)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule>

### Suggestion (optional)
- `path/to/file.ext:LINE` — <improvement>

### Change-control checklist
- [ ] Changelog entry present for every behavioural change
- [ ] `README.md` updated if usage, setup, or architecture changed
- [ ] `.github/copilot-instructions.md` and `AGENTS.md` updated if the workflow, commands, or structure changed
- [ ] Commit messages follow `type(SCOPE): message` in simple past tense
- [ ] Breaking changes flagged in the commit footer, the changelog, and the PR description

### Verdict: APPROVE / REQUEST CHANGES
<one paragraph: the blocking findings, or why the change is ready>
```

## Severity

| Severity       | Use for                                                                                                                            |
|----------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Critical**   | A leaked secret or a credential in a variable default, an injection or authentication flaw (including in `scm_integration.ps1`), a missing changelog fragment, a breaking variable or output change without the three-place flag, an unannounced destroy-and-recreate of stateful infrastructure, a load-bearing invariant broken. |
| **Warning**    | Naming that departs from the guide, a variable or output without a `description`, an unexplained magic value, a stale `README.md` or instructions file. |
| **Suggestion** | Readability, consistency with neighbouring modules, and performance ideas that no rule mandates.                                     |

Rank findings most severe first, and state plainly when nothing blocks the merge — an empty
Critical section is a valid, useful review.
