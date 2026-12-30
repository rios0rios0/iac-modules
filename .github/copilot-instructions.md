# Copilot Instructions

## Project Overview

`iac-modules` is a collection of reusable Terraform modules, Terragrunt container images, and pre-composed infrastructure stack templates targeting Azure and AWS. The repository provides standardized, production-ready building blocks so that teams can provision cloud resources consistently without duplicating configuration across projects.

## Repository Structure

```
iac-modules/
├── .changes/
│   └── unreleased/                    # chlog fragments; CHANGELOG.md is generated from them
├── .github/
│   ├── copilot-instructions.md
│   ├── skills/code-review/SKILL.md    # Repo-tailored pull-request review skill
│   └── workflows/
│       ├── checks.yaml                # Runs shared checks on pull requests targeting main via rios0rios0/pipelines
│       ├── claude-mention.yaml        # Responds to @claude mentions via rios0rios0/pipelines
│       ├── claude-review.yaml         # Reviews every pull request via rios0rios0/pipelines
│       ├── publish_docker_images.yml  # CI/CD: builds and publishes Docker images on release
│       └── release.yaml               # CI/CD: tags releases via rios0rios0/pipelines on push to main
├── containers/
│   ├── entrypoint.sh                  # Flexible entrypoint (directory or command invocation mode)
│   ├── requirements.txt               # Hash-locked AWS CLI wheel set for terragrunt-aws
│   ├── terragrunt-aws.Dockerfile      # Terraform + Terragrunt + AWS CLI runner image
│   └── terragrunt-azm.Dockerfile      # Terraform + Terragrunt + Azure CLI runner image
├── modules/
│   ├── azm_app_service/               # Azure App Service with GitHub SCM deployment
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── scripts/
│   │       └── scm_integration.ps1    # PowerShell script for GitHub source control integration
│   ├── azm_container_registry/        # Azure Container Registry with token auth and webhooks
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── azm_storage_container/         # Azure Storage Account + Container (e.g., remote state)
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── stacks/
│   └── azm_app_service/               # Pre-composed App Service stack for direct Terragrunt use
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── AGENTS.md                          # Shared agent instructions; CLAUDE.md imports it
├── CHANGELOG.md
├── CLAUDE.md                          # Only the `@AGENTS.md` import
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

### Key Directories

- **`modules/`** — Reusable Terraform modules. Each module is a self-contained directory with `main.tf`, `variables.tf`, and `outputs.tf`. Add new modules here following the `azm_` (Azure) or `aws_` (AWS) naming prefix convention.
- **`stacks/`** — Pre-composed templates that wire one or more modules together with all required variables. Designed for direct use with Terragrunt.
- **`containers/`** — Dockerfiles and the shared `entrypoint.sh` for Terragrunt runner images. Images are published to GitHub Packages on every release.

## Technology Stack

| Component | Version / Details |
|---|---|
| Terraform | Pinned per image: the `FROM hashicorp/terraform:<ver>` tag in `terragrunt-aws.Dockerfile`, `TERRAFORM_VER` in `terragrunt-azm.Dockerfile` (the two differ) |
| Terragrunt | `TERRAGRUNT_VER` in each Dockerfile |
| Azure Provider | `azurerm` (latest) |
| PowerShell Core | `pwsh` — used for SCM integration scripts |
| Docker | `hashicorp/terraform` base (AWS), `azurestack/powershell` base (Azure) |
| Azure CLI | Installed in `terragrunt-azm` image |
| AWS CLI | Hash-locked in `containers/requirements.txt` (`terragrunt-aws` image) |

## Development Workflow

1. Fork and clone the repository.
2. Create a feature branch: `git checkout -b feat/my-change`
3. Make changes to the relevant module or stack.
4. **Format and validate:**
   ```bash
   terraform fmt -recursive   # auto-format all .tf files (run from repo root)
   cd modules/<name> && terraform init -backend=false && terraform validate   # validate from within the module directory
   ```
   `terraform validate` must run inside an initialised module directory — the repo has no root-level `.tf` files.
5. Add a changelog fragment: `chlog new --kind <Kind> --body '...'`. Never edit `CHANGELOG.md` — it is generated from the fragments.
6. Commit following the [commit conventions](https://github.com/rios0rios0/guide/wiki/Git-Flow): `type(scope): message` in simple past tense (e.g. `fix(ci): restricted the image publishing token`).
7. Open a pull request against `main`.

## Build Commands

### Docker images (Terragrunt runners)

```bash
# Azure variant
docker build -t terragrunt-azm -f containers/terragrunt-azm.Dockerfile containers/

# AWS variant
docker build -t terragrunt-aws -f containers/terragrunt-aws.Dockerfile containers/
```

### Run a container against a local Terragrunt project

```bash
# Directory-based invocation (entrypoint receives the working directory as first arg)
docker run --rm -v "$(pwd):/app" terragrunt-azm /app terragrunt plan

# Command-based invocation (entrypoint receives a raw command)
docker run --rm -v "$(pwd):/app" terragrunt-aws terraform init
```

## Architecture and Design Patterns

### Module composition pattern

- **Modules** define a single Azure/AWS resource or a tightly related group of resources with standardized `variables.tf` inputs and `outputs.tf` outputs.
- **Stacks** compose modules and hard-wire sensible defaults, providing a ready-to-consume configuration for Terragrunt deployments.
- **Containers** package the execution environment so that no local Terraform/Terragrunt installation is required.

### Naming conventions

- Module directories use the cloud prefix followed by a snake_case resource name: `azm_<resource>` (Azure), `aws_<resource>` (AWS).
- Terraform resources inside modules use descriptive, lowercase names consistent with the module's purpose.
- Variables and outputs follow Terraform community style: `snake_case` names; variables always carry `type` and `description`, outputs carry `description` (Terraform `output` blocks do not accept `type`).

### Module structure

Every module must contain:
- `main.tf` — resource definitions
- `variables.tf` — all input variables with `type`, `description`, and `default` (where applicable)
- `outputs.tf` — exported values

### PowerShell provisioners

The `azm_app_service` module uses a PowerShell `local-exec` provisioner (`scripts/scm_integration.ps1`) to configure GitHub SCM integration after the App Service is created. Ensure `pwsh` is available in the execution environment (it is pre-installed in the `terragrunt-azm` image).

## CI/CD Pipeline

**Workflow:** `.github/workflows/publish_docker_images.yml`

- **Trigger:** GitHub release published
- **Action:** Builds both `terragrunt-aws` and `terragrunt-azm` Docker images, tagged with the release version and `latest`, and pushes only the release-version tag to GitHub Packages.
- **Registry:** `docker.pkg.github.com/rios0rios0/iac-modules/<image-name>`, the legacy GitHub Packages endpoint (a move to `ghcr.io` is planned, not done).

**Workflow:** `.github/workflows/release.yaml`

- **Trigger:** Push to `main`
- **Action:** Calls the reusable release workflow from `rios0rios0/pipelines` to create version tags.

**Workflow:** `.github/workflows/checks.yaml`

- **Trigger:** Pull request against `main`
- **Action:** Calls the reusable `checks.yaml` from `rios0rios0/pipelines`, granting `contents: read` per job. Runs the shared checks; it does not run `terraform validate`.

No Terraform validation workflow runs on pull requests at present; validation is done locally by the developer before opening a PR. The `checks.yaml` workflow runs on pull requests targeting `main` and `claude-review.yaml` runs on every pull request, but they run the shared checks and review the change rather than validating the modules.

## Coding Conventions

- Follow the [Development Guide](https://github.com/rios0rios0/guide/wiki) for commit messages, branching strategy, and coding standards.
- Always run `terraform fmt -recursive` before committing; unformatted code should not be merged.
- Always run `terraform validate` from the module directory to catch syntax errors before committing.
- Keep modules focused: one module = one logical resource or tightly coupled resource group.
- Document every variable and output with a `description` attribute.
- Record every change as a [chlog](https://github.com/luizjhonata/chlog) fragment (`chlog new --kind <Kind> --body '...'`); `CHANGELOG.md` is generated from them at release time.

## Common Tasks

### Add a new Terraform module

1. Create a directory under `modules/` with the appropriate prefix (e.g., `modules/azm_my_resource/`).
2. Add `main.tf`, `variables.tf`, and `outputs.tf`.
3. Document variables and outputs with `description` attributes.
4. Run `terraform fmt -recursive`, then `terraform init -backend=false && terraform validate` inside the new directory.
5. Add a changelog fragment: `chlog new --kind Added --body 'added the <module> module'`.

### Add a new stack

1. Create a directory under `stacks/` (e.g., `stacks/azm_my_stack/`).
2. Reference the relevant module(s) with a repo-relative `source` (e.g., `source = "../../modules/<module_name>"`), as `stacks/azm_app_service/main.tf` does — not the external `github.com/...` path. This keeps a local module edit visible to the stack without cutting a release. (External consumers use the GitHub source path; stacks in this repo do not.)
3. Wire all required variables in `main.tf` and expose key values in `outputs.tf`. Existing stacks symlink `variables.tf` to the composed module's `variables.tf` instead of re-declaring inputs.

### Update the Terragrunt runner images

1. Modify the relevant Dockerfile in `containers/`.
2. To bump the AWS CLI, regenerate `containers/requirements.txt` with the new exact versions and `--hash` values (the file header shows the `pip download` / `pip hash` commands). The image installs with `--only-binary :all: --require-hashes`, so an unhashed or sdist-only dependency fails the build.
3. Rebuild and test locally (see Build Commands above).
4. Changes are published automatically when a new GitHub release is created.

## Troubleshooting

- **`terraform validate` fails after `fmt`:** Ensure you are running `validate` from within the module directory, not the repository root (which has no root-level `.tf` files), and that the directory was initialised with `terraform init -backend=false`.
- **Docker image build fails:** Check that the `containers/` context path is provided correctly — the build context must be `containers/`, not the repo root.
- **PowerShell provisioner fails:** Verify that `pwsh` (PowerShell Core) is installed in the execution environment or use the `terragrunt-azm` Docker image which includes it.

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
