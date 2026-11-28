# cicd-deployment-workflows

**Priority:** MEDIUM  
**Category:** CI/CD Integration

## Why It Matters

The deployment workflow applies the stacks changed by a merge to `main`. It has to apply only those stacks, in dependency order, never overlap with another deployment, and report the result to Terramate Cloud. A drift check right after the apply confirms the deployment is stable and exposes partially applied plans.

## Incorrect

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: terramate-io/terramate-action@v3
      - uses: hashicorp/setup-terraform@v4
      - run: terramate run -- terraform init
      - run: terramate run --parallel 10 --continue-on-error -- terraform apply -auto-approve
```

**Problem:** Every stack is applied on every merge, which widens the blast radius and slows the pipeline. `--continue-on-error` on an apply keeps deploying after a failure. Two merges in quick succession run two deployments at the same time. Nothing is synchronized to Terramate Cloud, so failures raise no alert and stack status is unknown. The shallow checkout would break `--changed` if it were added.

## Correct

```yaml
# .github/workflows/deploy.yml
name: Terraform Deployment

on:
  push:
    branches:
      - main

concurrency:
  group: deploy-main
  cancel-in-progress: false
  queue: max

jobs:
  deploy:
    name: Deploy Terraform changes in changed Terramate stacks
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

      - name: List changed stacks
        id: list
        run: terramate list --changed

      - name: Configure AWS credentials via OIDC
        if: steps.list.outputs.stdout
        uses: aws-actions/configure-aws-credentials@v6
        with:
          aws-region: CHANGEME_AWS_REGION
          role-to-assume: CHANGEME_IAM_ROLE_ARN

      - name: Run Terraform init in each changed stack
        if: steps.list.outputs.stdout
        run: |
          terramate run \
            --parallel 1 \
            --changed \
            --disable-safeguards=git-out-of-sync \
            -- \
            terraform init

      - name: Create Terraform plan on changed stacks
        if: steps.list.outputs.stdout
        run: |
          terramate run \
            --parallel 5 \
            --changed \
            --disable-safeguards=git-out-of-sync \
            -- \
            terraform plan -lock-timeout=5m -out out.tfplan

      - name: Apply planned changes on changed stacks
        if: steps.list.outputs.stdout
        id: apply
        run: |
          terramate run \
            --parallel 5 \
            --changed \
            --disable-safeguards=git-out-of-sync \
            --sync-deployment \
            --terraform-plan-file=out.tfplan \
            -- \
            terraform apply -input=false -auto-approve -lock-timeout=5m out.tfplan
        env:
          GITHUB_TOKEN: ${{ github.token }}

      - name: Run drift detection
        if: steps.list.outputs.stdout && ! cancelled() && steps.apply.outcome != 'skipped'
        run: |
          terramate run \
            --parallel 5 \
            --changed \
            --disable-safeguards=git-out-of-sync \
            --continue-on-error \
            --sync-drift-status \
            --terraform-plan-file=drift.tfplan \
            -- \
            terraform plan -out drift.tfplan -detailed-exitcode
        env:
          GITHUB_TOKEN: ${{ github.token }}
```

**Benefits:**
- Only stacks changed by the merge are deployed. On `main`, changes are computed against the previous commit
- The applied plan file is the one synchronized, so Terramate Cloud shows the exact resource changes
- Deployments never overlap. `queue: max` keeps up to 100 pending deployments instead of cancelling them, and each one deploys its own commit in merge order
- The drift check runs even when the apply failed and records what was actually applied
- A failed deployment raises an alert for the pull request author and approvers

## Additional Context

Ordering and parallelism:
- Execution order comes from stack configuration: nested stacks run after their parents, and `after` and `before` add explicit ordering. Never encode order in workflow steps.
- `--parallel` runs only stacks that are independent of each other at the same time and keeps the configured order. Use it only when all ordering between stacks is declared.
- Without `--continue-on-error`, a failed stack stops stacks that have not started. Keep it off for apply and on for the drift check.
- Preview the order with `terramate list --changed --run-order`.

Variants. Use the plan file flag that matches the tool:

```bash
# OpenTofu
terramate run --parallel 5 --changed --sync-deployment --tofu-plan-file=out.otplan \
  -- tofu apply -input=false -auto-approve -lock-timeout=5m out.otplan

# Terragrunt
terramate run --parallel 5 --changed --sync-deployment --terraform-plan-file=out.tfplan --terragrunt \
  -- terragrunt apply -input=false -auto-approve -lock-timeout=5m out.tfplan
```

Guidance:
- Deploy on merge to `main`. Review happens in the pull request through the preview workflow, see `cicd-preview-workflows`.
- Set `cancel-in-progress: false` for deployments. Cancelling a running apply can leave a stack partially applied.
- Set `queue: max`. Without it GitHub keeps only one pending run per concurrency group and cancels older pending deployments without a trace. Older GitHub Enterprise Server versions do not know the key, and actionlint 1.7 reports it as unexpected.
- A run is pinned to the commit that triggered it. When a newer commit reaches `main` before or while it runs, `terramate run` would stop with `current HEAD is out-of-date with the remote base branch`, and the stacks of that run would never be applied, because each run only deploys the stacks changed by its own commit. The deployment workflow therefore passes `--disable-safeguards=git-out-of-sync` to its init, plan, apply and drift steps. This is safe here because the concurrency group runs deployments one at a time in merge order. Disable only this safeguard and only in this workflow. The preview workflow keeps it, so a pull request branch must contain the latest `main`.
- Do not run `git fetch` or `git pull` before the list step. If `origin/main` is ahead of the checked-out commit, `terramate list --changed` returns nothing and all guarded steps are skipped without an error.
- On `main`, changes are computed against `HEAD^`. Use squash or merge commits so that one merge is one commit on `main`. If a push can contain several commits, pass `--git-change-base ${{ github.event.before }}` to the list, init, plan, apply and drift steps.
- Synchronize deployments to every environment, so history and failure notifications are complete.
- To redeploy a stack whose deployment failed, mark it as changed with `terramate trigger <stack-path>` or `terramate trigger --status=failed`, commit the trigger file and merge it.
- Add `--include-all-dependents` when stacks that depend on a changed stack must be redeployed too. This requires Terramate 0.15.0 or later.
- Destroying stacks needs reverse order: `terramate run --reverse -- terraform destroy`.
- `terramate run` refuses to start with `repository has untracked files` when an earlier step left files behind. The `.gitignore` conventions are in `cicd-github-actions`.
- Scheduled drift detection lives in its own workflow, see `cloud-drift-management`. Shared setup is explained in `cicd-github-actions`.

## References

- [Deployment Workflow for GitHub Actions](https://terramate.io/docs/cli/automation/github-actions/deployment-workflow)
- [Automating Terramate in GitHub Actions](https://terramate.io/docs/cli/automation/github-actions)
- [Synchronize Deployments in Automation](https://terramate.io/docs/cloud/deployments/synchronization-in-automation)
- [Synchronize Deployments from CLI](https://terramate.io/docs/cloud/deployments/synchronization-from-cli)
- [Order of Execution](https://terramate.io/docs/cli/orchestration/order-of-execution)
- [Parallel Execution](https://terramate.io/docs/cli/orchestration/parallel-execution)
- [terramate trigger](https://terramate.io/docs/cli/reference/cmdline/trigger)
