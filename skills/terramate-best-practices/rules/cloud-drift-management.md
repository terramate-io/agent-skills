# cloud-drift-management

**Priority:** MEDIUM-HIGH  
**Category:** Terramate Cloud

## Why It Matters

Drift means the deployed infrastructure no longer matches the code. Terramate detects it by running a plan in every stack and reading the exit code. A stack is marked `drifted` in Terramate Cloud when the synchronized command exits with code `2`, so the plan command and its flags have to be exact.

## Incorrect

```bash
# Scheduled job
terramate run --changed --sync-drift-status -- terraform plan
```

**Problem:** `--changed` limits the check to stacks touched by the last commit, while drift happens in stacks nobody touched. Without `-detailed-exitcode` the plan exits `0` even when it finds a difference, so no stack is ever marked as drifted. Without a plan file, Terramate Cloud receives no resource-level detail. Without `--continue-on-error` the run stops at the first failing stack and the remaining stacks are not checked.

## Correct

```bash
# Scheduled drift check over all stacks
terramate run \
  --sync-drift-status \
  --terraform-plan-file=drift.tfplan \
  --continue-on-error \
  --parallel 5 \
  -- \
  terraform plan -out drift.tfplan -detailed-exitcode -lock=false
```

```yaml
# .github/workflows/drift.yml
name: Scheduled Terraform Drift Detection

on:
  schedule:
    - cron: '0 2 * * *'

jobs:
  drift-detection:
    name: Check Drift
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
          fetch-depth: 0

      - name: Install Terramate
        uses: terramate-io/terramate-action@v3 # reads the version from .tool-versions, see cicd-github-actions

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2
          terraform_wrapper: false

      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v6
        with:
          aws-region: CHANGEME_AWS_REGION
          role-to-assume: CHANGEME_IAM_ROLE_ARN

      - name: Initialize Terraform
        run: terramate run --parallel 1 -- terraform init -lock-timeout=5m

      - name: Run drift detection
        run: |
          terramate run \
            --sync-drift-status \
            --terraform-plan-file=drift.tfplan \
            --continue-on-error \
            --parallel 5 \
            -- \
            terraform plan -out drift.tfplan -detailed-exitcode -lock=false
        env:
          GITHUB_TOKEN: ${{ github.token }}
```

**Benefits:**
- Every stack is checked, including stacks with no recent commits
- Exit code `2` marks the stack as drifted, exit code `1` records a failed check
- The plan file lets Terramate Cloud show which resources drifted, without giving the team access to state
- `-lock=false` keeps the read-only check from blocking deployments

## Additional Context

Tool variants. The plan file flag must match the tool, and the file name must match the `-out` argument:

```bash
# OpenTofu
terramate run --sync-drift-status --tofu-plan-file=drift.otplan --continue-on-error \
  -- tofu plan -out drift.otplan -detailed-exitcode -lock=false

# Terragrunt
terramate run --sync-drift-status --terraform-plan-file=drift.tfplan --terragrunt --continue-on-error \
  -- terragrunt plan -out drift.tfplan -detailed-exitcode -lock=false
```

Inspect and act on drift:

```bash
# Show the drift plan Terramate Cloud holds for one stack
terramate -C stacks/prod/vpc cloud drift show

# List drifted stacks
terramate list --status=drifted

# Reconcile only stacks that opted in through a tag
terramate run \
  --status=drifted \
  --tags reconcile \
  --sync-deployment \
  --terraform-plan-file=drift.tfplan \
  -- \
  terraform apply -input=false -auto-approve -lock-timeout=5m drift.tfplan

# Or mark drifted stacks as changed and let the normal pull request flow handle them
terramate trigger --status=drifted
```

Guidance:
- Run a drift check at least every 24 hours, and once right after each deployment to catch partially applied plans.
- Reconciliation applies the plan created by the drift check in the same job. Limit it with a tag such as `reconcile`, since applying reverts manual changes.
- Synchronize the reconciliation with `--sync-deployment` so the stack returns to `healthy`.
- A `failed` stack is not moved to `drifted` by a drift check. A drift check that finds no difference sets it back to `healthy`.
- Run the initial drift check before enabling Slack notifications. A notification is sent for each stack that newly drifts.
- `terramate run` and `terramate script run` send the command logs of drift checks to Terramate Cloud. This requires Terramate 0.15.0 or later.
- In a script, set `sync_drift_status = true` and `terraform_plan_file` on the plan command instead of passing flags.
- `terramate run` refuses to start with `repository has untracked files` when an earlier step left files behind. The `.gitignore` conventions are in `cicd-github-actions`.
- Disable the wrapper of `hashicorp/setup-terraform` and `opentofu/setup-opentofu`. It hides the detailed exit code.

## References

- [Drift Management](https://terramate.io/docs/cloud/drift)
- [Synchronize Drift Checks from CLI](https://terramate.io/docs/cloud/drift/synchronization-from-cli)
- [Synchronize Drift Checks in Automation](https://terramate.io/docs/cloud/drift/synchronization-in-automation)
- [Drift Check Workflow for GitHub Actions](https://terramate.io/docs/cli/automation/github-actions/drift-check-workflow)
- [terramate cloud drift show](https://terramate.io/docs/cli/reference/cmdline/cloud/drift/cloud-drift-show)
- [Stack Status](https://terramate.io/docs/cloud/stacks/status)
- [Drift Notifications](https://terramate.io/docs/cloud/drift/notifications)
