# cicd-github-actions

**Priority:** MEDIUM  
**Category:** CI/CD Integration

## Why It Matters

Every Terramate workflow in GitHub Actions needs the same foundation: full git history for change detection, the Terramate action, tool installs without their wrappers, the right token permissions, and OIDC authentication. Getting one of these wrong makes change detection fail or silently drops the synchronization to Terramate Cloud.

## Incorrect

```yaml
# .github/workflows/plan.yml
name: Plan
on:
  pull_request:

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: hashicorp/setup-terraform@v4
      - run: curl -sL https://example.com/install-terramate.sh | sh
      - run: terramate run --changed -- terraform init
      - run: terramate run --changed -- terraform plan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

**Problem:** The default shallow checkout has no history, so `--changed` cannot compute the changed stacks. The Terraform wrapper is left enabled, which hides the detailed exit code and produces conflicting step outputs when Terraform runs in several stacks. Terramate is installed by an unpinned script instead of the action. Static AWS keys are stored as secrets. No `permissions` block exists, so no OIDC token can be issued. AWS credentials are set up even when no stack changed.

## Correct

```yaml
# .github/workflows/preview.yml (shared foundation)
name: Terraform Preview

on:
  pull_request:

jobs:
  preview:
    runs-on: ubuntu-latest

    permissions:
      id-token: write
      contents: read
      pull-requests: read
      checks: read

    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          ref: ${{ github.head_ref }}
          fetch-depth: 0

      - name: Install Terramate
        uses: terramate-io/terramate-action@v3

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2
          terraform_wrapper: false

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
        run: terramate run --parallel 1 --changed -- terraform init -lock-timeout=5m
```

```text
# .tool-versions
terramate 0.17.4
```

**Benefits:**
- `fetch-depth: 0` gives change detection the history it needs
- The Terramate wrapper exposes `stdout`, `stderr` and `exitcode` as step outputs, so later steps run only when stacks changed
- No long-lived cloud or Terramate Cloud credentials are stored in the repository
- One version pin in `.tool-versions` is shared by CI and local `asdf` users

## Additional Context

Inputs of `terramate-io/terramate-action@v3`:

| Input | Default | Purpose |
|-------|---------|---------|
| `version` | `detect` | Version to install. `detect` reads `.tool-versions` |
| `use_wrapper` | `true` | Install the wrapper that sets step outputs |
| `cloud_organization` | unset | Sets `TM_CLOUD_ORGANIZATION` for all later steps |
| `bindir` | `/usr/local/bin` | Install location |
| `use_catalyst` | `false` | Install the separate Catalyst build. Not needed with Terramate 0.16.0 or later, which includes bundles and components |

The action supports `ubuntu` and `macos` runners.

Permissions:
- `id-token: write` issues the OIDC token used for the cloud provider and for Terramate Cloud
- `contents: read` checks out the code
- `pull-requests: read` and `checks: read` let the CLI collect pull request and workflow metadata when it syncs. The preview workflow uses `pull-requests: write`
- Without Terramate Cloud, `id-token: write` and `contents: read` are enough, plus `pull-requests: write` in the preview workflow if it posts the plan as a comment

Conventions:
- Commit a `.gitignore` that covers everything the pipeline creates: `.terraform/`, `*.tfplan` and `*.otplan`. Commit `.terraform.lock.hcl`. `terramate run` refuses to start with `repository has untracked files` when a previous step left untracked files behind, and untracked files also mark their stack as changed. Do not work around this with `--disable-safeguards`. The only safeguard the workflows disable is `git-out-of-sync` in the deployment workflow, see `cicd-deployment-workflows`.
- Set `terraform_wrapper: false` on `hashicorp/setup-terraform@v4` and `tofu_wrapper: false` on `opentofu/setup-opentofu@v2`.
- Pass `GITHUB_TOKEN: ${{ github.token }}` as `env` to every step that uses `--sync-preview`, `--sync-deployment` or `--sync-drift-status`.
- Run `terraform init` with `--parallel 1`, as the blueprints do. Validate, plan and apply can use a higher value.
- Guard every step after the list step with `if: steps.list.outputs.stdout`. Scheduled drift checks run on all stacks and skip the list step.
- Configure the GitHub trust in the Terramate Cloud organization settings and install the Terramate App for GitHub for rendered plan previews.
- The workflows assume pull requests from branches of the same repository. For a fork, `ref: ${{ github.head_ref }}` names a branch that does not exist in the base repository, and no OIDC token is issued.
- The workflows read the Terramate Cloud organization from `terramate.config.cloud.organization`, see `cloud-integration`. Alternatively set the `cloud_organization` input of the action.
- The blueprints deploy when a pull request is merged into `main`. Use one workflow file each for preview, deployment and drift detection.
- For Google Cloud use `google-github-actions/auth@v3` with a workload identity provider, for Azure use `azure/login@v3`.

## References

- [Automating Terramate in GitHub Actions](https://terramate.io/docs/cli/automation/github-actions)
- [Preview Workflow](https://terramate.io/docs/cli/automation/github-actions/preview-workflow)
- [Deployment Workflow](https://terramate.io/docs/cli/automation/github-actions/deployment-workflow)
- [Drift Check Workflow](https://terramate.io/docs/cli/automation/github-actions/drift-check-workflow)
- [CLI Authentication](https://terramate.io/docs/cli/reference/cmdline/cloud)
- [terramate-action](https://github.com/terramate-io/terramate-action)
