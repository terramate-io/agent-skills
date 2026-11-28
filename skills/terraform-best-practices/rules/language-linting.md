# language-linting

**Priority:** MEDIUM  
**Category:** Language Best Practices

## Why It Matters

Consistent formatting improves readability and reduces merge conflicts. `terraform validate` and TFLint catch errors before a plan runs. Run these checks in pre-commit hooks and in CI so that they do not depend on individual habits.

## Incorrect

```hcl
# Inconsistent formatting, no linting
resource "aws_instance" "web" {
ami           = var.ami_id
  instance_type="t3.micro"
    tags={Name="web"}
}

# No pre-commit hooks
# No CI checks
# Errors are found during apply
```

## Correct

```bash
# Format, validate and lint before every commit
terraform fmt -recursive
terraform init -backend=false
terraform validate
tflint --init
# Every directory: all rules except the tag rule, without entering remote modules
tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags
# The root module and the modules it calls: all rules, including the tag rule
tflint --config "$(pwd)/.tflint.hcl"
```

## Additional Context

### terraform fmt

```bash
# Format the current directory
terraform fmt

# Format the current directory and all subdirectories
terraform fmt -recursive

# Check formatting without changing files (for CI); exits non-zero if a file needs formatting
terraform fmt -check -recursive

# Show the changes as a diff
terraform fmt -diff
```

### terraform validate

`terraform validate` checks syntax and internal consistency of one root module: references, argument names and types. It needs an initialized working directory, and `-backend=false` initializes without accessing the state backend. It does not contact the cloud provider, so it does not catch values the provider rejects at apply time, such as an instance type that does not exist.

```bash
terraform init -backend=false
terraform validate
```

OpenTofu provides the same commands and flags as `tofu fmt` and `tofu validate`.

### TFLint

TFLint finds problems that `terraform validate` does not, such as invalid instance types, unused declarations and missing version constraints.

```bash
# macOS
brew install --cask terraform-linters/tap/tflint

# Linux
curl -sSLO https://github.com/terraform-linters/tflint/releases/latest/download/tflint_linux_amd64.zip
unzip tflint_linux_amd64.zip
sudo install -c -v tflint /usr/local/bin/

# Install the plugins declared in .tflint.hcl, then lint the current directory
tflint --init
tflint
```

```hcl
# .tflint.hcl
tflint {
  required_version = ">= 0.66"
}

config {
  # Also inspect remote modules. A directory that calls a remote module must be
  # initialized (`terraform init`) before TFLint runs there with this setting.
  # The default "local" inspects only modules with a relative source path.
  call_module_type = "all"
}

# Rules for the Terraform language, bundled with TFLint
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

# AWS-specific rules
plugin "aws" {
  enabled = true
  version = "0.50.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}

# Rules below are not part of the "recommended" preset

# Enforce snake_case names
rule "terraform_naming_convention" {
  enabled = true
}

# Require descriptions
rule "terraform_documented_variables" {
  enabled = true
}

rule "terraform_documented_outputs" {
  enabled = true
}

# Enforce the standard module structure (main.tf, variables.tf, outputs.tf)
rule "terraform_standard_module_structure" {
  enabled = true
}

# Require the standard tags (see `resource-tagging`)
rule "aws_resource_missing_tags" {
  enabled = true
  tags    = ["Environment", "Project", "Owner", "CostCenter"]
}
```

This is the only `.tflint.hcl` of the repository. The `resource-tagging` and `test-strategies` rules refer to it.

Commonly used rules:

| Rule | Enabled by | Flags |
|------|------------|-------|
| `terraform_typed_variables` | `recommended` preset | Variables without a `type` |
| `terraform_deprecated_interpolation` | `recommended` preset | Interpolation-only expressions such as `"${var.x}"` |
| `terraform_unused_declarations` | `recommended` preset | Variables, locals and data sources that are never used |
| `terraform_required_version` | `recommended` preset | Missing `required_version` |
| `terraform_required_providers` | `recommended` preset | Providers without a version constraint |
| `terraform_naming_convention` | `rule` block | Names that are not snake_case |
| `terraform_documented_variables`, `terraform_documented_outputs` | `rule` block | Missing descriptions |
| `terraform_standard_module_structure` | `rule` block | Variables outside `variables.tf`, outputs outside `outputs.tf` |
| `aws_instance_invalid_type` | AWS plugin default | Instance types that do not exist |
| `aws_resource_missing_tags` | `rule` block | Taggable AWS resources without one of the listed tags |

### Two TFLint Passes

Lint a repository that contains root modules and reusable modules in two passes. Both commands run from the repository root.

```bash
# Pass 1: every directory on its own
tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags

# Pass 2: each root module together with the modules it calls
terraform init -backend=false
tflint --config "$(pwd)/.tflint.hcl"
```

Pass 1 uses `--recursive`, which runs TFLint in the current directory and in every subdirectory.

- `--config "$(pwd)/.tflint.hcl"`: with `--recursive`, TFLint resolves the configuration file relative to each directory it visits. A `.tflint.hcl` in the repository root is ignored in subdirectories unless it is passed as an absolute path.
- `--call-module-type=local` overrides `call_module_type = "all"` for this pass. With `"all"`, TFLint fails with `"vpc" module is not found. Did you run "terraform init"?` in every directory that calls a registry or Git module and is not initialized. Reusable modules under `modules/` are normally not initialized.
- `--disable-rule=aws_resource_missing_tags`: a reusable module takes its tags from a variable with the default `{}`. Linted on its own, each of its taggable resources has no tags and the rule reports it.

Pass 2 runs in a root module, where the provider `default_tags` and the values passed to the modules are known. With `call_module_type = "all"` it also inspects the resources of the called modules, including registry and Git modules, so the directory must be initialized first. The `resource-tagging` rule describes what the tag rule counts as present.

For a root module in a subdirectory, run pass 2 with `--chdir`:

```bash
terraform -chdir=envs/dev init -backend=false
tflint --chdir=envs/dev --config "$(pwd)/.tflint.hcl"
```

### Pre-commit Hook

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.109.5
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
        args:
          - --args=--config=__GIT_WORKING_DIR__/.tflint.hcl
          - --args=--call-module-type=local
          - --args=--disable-rule=aws_resource_missing_tags
```

The `terraform_tflint` hook runs TFLint separately in every directory that contains a changed file, which is pass 1 for those directories. The tag rule (pass 2) runs in CI and in `make lint`.

Install and run:

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

### CI Workflow

```yaml
# .github/workflows/terraform-lint.yml
name: Terraform Lint

on:
  pull_request:
    paths:
      - '**.tf'
      - '**.tfvars'
      - '**.tftest.hcl'
      - '.tflint.hcl'
      - '.github/workflows/terraform-lint.yml'

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2

      - name: Terraform Format
        run: terraform fmt -check -recursive -diff

      - name: Terraform Init
        run: terraform init -backend=false

      - name: Terraform Validate
        run: terraform validate

      - name: Setup TFLint
        uses: terraform-linters/setup-tflint@v6
        with:
          tflint_version: v0.66.0

      - name: Init TFLint
        run: tflint --init
        env:
          # Avoids GitHub API rate limits when downloading plugins
          GITHUB_TOKEN: ${{ github.token }}

      - name: TFLint, every directory
        run: tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags

      - name: TFLint, root module with tag rule
        run: tflint --config "$(pwd)/.tflint.hcl"
```

The `Terraform Init`, `Terraform Validate` and `TFLint, root module with tag rule` steps cover the root module in the repository root. Repeat them for every other root module, with `-chdir=<dir>` for `terraform` and `--chdir=<dir>` for `tflint`. For OpenTofu, replace `hashicorp/setup-terraform@v4` with `opentofu/setup-opentofu@v2` and `terraform` with `tofu`.

### Makefile for Local Development

```makefile
.PHONY: fmt fmt-check init validate lint check

fmt:
	terraform fmt -recursive

fmt-check:
	terraform fmt -check -recursive -diff

init:
	terraform init -backend=false -input=false

validate: init
	terraform validate

lint: init
	tflint --init
	tflint --recursive --config "$(CURDIR)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags
	tflint --config "$(CURDIR)/.tflint.hcl"

check: fmt-check validate lint
	@echo "All checks passed"
```

### .editorconfig

Keeps whitespace consistent across editors:

```ini
# .editorconfig
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.md]
trim_trailing_whitespace = false

[Makefile]
indent_style = tab
```

## References

- [terraform fmt](https://developer.hashicorp.com/terraform/cli/commands/fmt)
- [terraform validate](https://developer.hashicorp.com/terraform/cli/commands/validate)
- [TFLint](https://github.com/terraform-linters/tflint)
- [TFLint Configuration](https://github.com/terraform-linters/tflint/blob/master/docs/user-guide/config.md)
- [TFLint Ruleset for Terraform Language](https://github.com/terraform-linters/tflint-ruleset-terraform/blob/main/docs/rules/README.md)
- [TFLint Ruleset for AWS](https://github.com/terraform-linters/tflint-ruleset-aws)
- [pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform)
