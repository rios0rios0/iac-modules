# Contributing

Contributions are welcome. By participating, you agree to maintain a respectful and constructive environment.

For coding standards, testing patterns, architecture guidelines, commit conventions, and all
development practices, refer to the **[Development Guide](https://github.com/rios0rios0/guide/wiki)**.

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) 1.0+
- [chlog](https://github.com/luizjhonata/chlog) (`go install github.com/luizjhonata/chlog@latest`)

## Development Workflow

1. Fork and clone the repository
2. Create a branch: `git checkout -b feat/my-change`
3. Make your changes to the relevant module under the module directory
4. Validate:
   ```bash
   terraform fmt -recursive                    # from the repository root
   cd modules/<name> && terraform init -backend=false && terraform validate  # inside each touched module; the root has no .tf files
   ```
5. Add a changelog fragment — never edit `CHANGELOG.md`, which is generated from them:
   ```bash
   chlog new --kind Added --body 'added the thing that was not there before'
   ```
6. Commit following the [commit conventions](https://github.com/rios0rios0/guide/wiki/Git-Flow)
7. Open a pull request against `main`
