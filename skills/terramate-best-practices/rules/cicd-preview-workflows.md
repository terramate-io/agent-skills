# cicd-preview-workflows

**Priority:** MEDIUM  
**Category:** CI/CD Integration

## Why It Matters

A preview workflow plans every stack changed in a pull request and shows reviewers what will happen on merge. Synchronizing the plans to Terramate Cloud gives each stack a rendered, reviewable preview. Posting raw plan text as a comment is capped by GitHub at 65536 characters.

## Incorrect

```yaml
# .github/workflows/preview.yml
name: Preview
on:
  pull_request:

jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: terramate-io/terramate-action@v3
      - uses: hashicorp/setup-terraform@v4
      - run: terramate run -- terraform init
      - run: terramate run --sync-preview -- terraform plan
```

**Problem:** Every stack is planned on every pull request instead of only the changed ones. `--sync-preview` is used without a plan file, which it requires. The plan takes the state lock and can block a running deployment. The first failing stack stops the run, so reviewers see no result for the remaining stacks. Unformatted code is not caught, and outdated generated code only surfaces as a failed init step. The Terraform wrapper is left enabled and no permissions are granted for OIDC.

## Correct

```yaml
# .github/workflows/preview.yml
name: Terraform Preview

on:
  pull_request:

concurrency:
  group: preview-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  preview:
    name: Plan Terraform changes in changed Terramate stacks
    runs-on: ubuntu-latest

    permissions:
      id-token: write
      contents: read
      pull-requests: write
      checks: read

    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          ref: ${{ github.head_ref }}
          fetch-depth: 0

      - name: Install Terramate
        uses: terramate-io/terramate-action@v3 # reads the version from .tool-versions, see cicd-github-actions

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2
          terraform_wrapper: false

      - name: Check Terramate formatting
        run: terramate fmt --detailed-exit-code

      - name: Check generated code is up to date
        run: terramate generate --detailed-exit-code

      - name: Check Terraform formatting
        run: terraform fmt -recursive -check -diff

      - name: List changed stacks
        id: list
        run: terramate list --changed

      - name: Configure AWS credentials via OIDC
        if: steps.list.outputs.stdout
        uses: aws-actions/configure-aws-credentials@v6
        with:
          aws-region: CHANGEME_AWS_REGION
          role-to-assume: CHANGEME_IAM_ROLE_ARN

      - name: Initialize Terraform in changed stacks
        if: steps.list.outputs.stdout
        run: |
          terramate run \
            --parallel 1 \
            --changed \
            -- \
            terraform init -lock-timeout=5m

      - name: Validate Terraform configuration in changed stacks
        if: steps.list.outputs.stdout
        run: |
          terramate run \
            --parallel 5 \
            --changed \
            -- \
            terraform validate

      - name: Plan Terraform changes in changed stacks
        if: steps.list.outputs.stdout
        run: |
          terramate run \
            --parallel 5 \
            --changed \
            --sync-preview \
            --terraform-plan-file=out.tfplan \
            --continue-on-error \
            -- \
            terraform plan -out out.tfplan -detailed-exitcode -lock=false
        env:
          GITHUB_TOKEN: ${{ github.token }}
```

**Benefits:**
- Only stacks changed in the pull request are planned
- Each stack gets its own preview in Terramate Cloud, including plan details and logs
- `--continue-on-error` delivers a result for every changed stack, even when one fails
- `-lock=false` keeps previews from blocking deployments
- A newer push cancels the outdated preview run of the same pull request

## Additional Context

How the preview reaches reviewers:
- `--sync-preview` with a plan file creates one preview per stack in Terramate Cloud.
- With the Terramate App for GitHub installed, a rendered version of each plan appears in the pull request and highlights destructive changes.
- `GITHUB_TOKEN` is required for `--sync-preview`. Without it the CLI cannot identify the pull request, warns `unable to create preview` and runs the plans unsynchronized.

Checks before planning:
- `terramate fmt --detailed-exit-code` reformats files and exits `2` when it changed one, which fails the step. `terramate fmt --check` only lists unformatted files and exits `1`. It still works but is hidden from `terramate fmt --help`.
- `terramate generate --detailed-exit-code` exits `2` when generated files in the branch are out of date, which fails the step.
- The safeguards of `terramate run` also refuse to run when generated code is outdated.

Variants:

```bash
# OpenTofu
terramate run --parallel 5 --changed --sync-preview --tofu-plan-file=out.otplan --continue-on-error \
  -- tofu plan -out out.otplan -detailed-exitcode -lock=false

# Terragrunt
terramate run --parallel 5 --changed --sync-preview --terraform-plan-file=out.tfplan --terragrunt --continue-on-error \
  -- terragrunt plan -out out.tfplan -detailed-exitcode -lock=false
```

Guidance:
- Keep the plan command identical to the one used for deployment, apart from `-lock=false` and `-detailed-exitcode`, so the preview shows what the merge will apply.
- Add `--include-all-dependents` to the list and run steps when dependent stacks must be planned together with the changed ones. This requires Terramate 0.15.0 or later.
- Use `--layer` when the same stack is planned more than once in a pull request, for example per workspace.
- `--sync-preview` works only in GitHub Actions, GitLab CI/CD and Bitbucket Cloud Pipelines. Anywhere else the CLI warns and disables the sync.
- Without Terramate Cloud, drop `--sync-preview`, `--terraform-plan-file` and `-detailed-exitcode`, and keep `-out out.tfplan`. Publish the output of `terramate run --changed -- terraform show -no-color out.tfplan` as a sticky pull request comment. Without a sync flag Terramate treats exit code `2` as a failed stack.
- `terramate run` refuses to start with `repository has untracked files` when an earlier step left files behind. The `.gitignore` conventions are in `cicd-github-actions`.
- `terramate run` stops with `current HEAD is out-of-date with the remote base branch` when the pull request branch does not contain the latest `main`. Require branches to be up to date before merging, or update the branch and rerun.
- The shared setup steps are explained in `cicd-github-actions`.

## References

- [Preview Workflow for GitHub Actions](https://terramate.io/docs/cli/automation/github-actions/preview-workflow)
- [Automating Terramate in GitHub Actions](https://terramate.io/docs/cli/automation/github-actions)
- [Pull Request Previews](https://terramate.io/docs/cloud/previews)
- [Synchronize Previews in Automation](https://terramate.io/docs/cloud/previews/synchronization-in-automation)
- [Integration with GitHub](https://terramate.io/docs/cloud/integrations/github)
- [terramate run](https://terramate.io/docs/cli/reference/cmdline/run)
