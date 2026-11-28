# cloud-observability

**Priority:** MEDIUM-HIGH  
**Category:** Terramate Cloud

## Why It Matters

Stack health, alerts, the resource inventory, policy checks and DORA metrics in Terramate Cloud are all derived from three kinds of synchronized runs: previews, deployments and drift checks. A run that is not synchronized is invisible, and a run synchronized without a plan file carries no resource detail.

## Incorrect

```bash
# Pull request
terramate run --changed -- terraform plan

# Merge to main
terramate run --changed --sync-deployment -- terraform apply -auto-approve

# Hotfix from a laptop
terramate run -C stacks/prod/vpc -- terraform apply
```

**Problem:** The preview is not synchronized, so reviewers see no plan in Terramate Cloud or in the pull request. The deployment is synchronized without a plan file, so Terramate Cloud knows the status but not which resources changed. The manual apply is not synchronized at all, so the stack status no longer reflects reality. Nothing runs a drift check, so stacks never leave or enter the `drifted` state.

## Correct

```bash
# Preview in pull requests
terramate run \
  --changed \
  --sync-preview \
  --terraform-plan-file=out.tfplan \
  --continue-on-error \
  -- \
  terraform plan -out out.tfplan -detailed-exitcode -lock=false

# Deployment on merge, applying a plan file created in the previous step
terramate run \
  --changed \
  --sync-deployment \
  --terraform-plan-file=out.tfplan \
  -- \
  terraform apply -input=false -auto-approve -lock-timeout=5m out.tfplan

# Drift check after each deployment and on a schedule
terramate run \
  --sync-drift-status \
  --terraform-plan-file=drift.tfplan \
  --continue-on-error \
  -- \
  terraform plan -out drift.tfplan -detailed-exitcode -lock=false
```

**Benefits:**
- Each stack has a current status: `healthy`, `drifted` or `failed`
- Plan details feed the resource inventory and the policy checks
- Failed deployments raise alerts for the pull request author and approvers, new drift for the author of the last deployed pull request
- Deployment history feeds the dashboard and its DORA metrics

## Additional Context

Use the synchronized status to select stacks:

```bash
terramate list --status=unhealthy
terramate list --status=drifted --tags prod
terramate list --deployment-status=failed
terramate list --drift-status=drifted
terramate run --status=failed -- terraform plan -lock=false
terramate -C stacks/prod/vpc cloud drift show
```

Status filter values:

| Flag | Values |
|------|--------|
| `--status` | `ok`, `drifted`, `failed`, `healthy`, `unhealthy` |
| `--deployment-status` | `ok`, `pending`, `running`, `failed`, `canceled`, `healthy`, `unhealthy` |
| `--drift-status` | `ok`, `unknown`, `drifted`, `failed`, `running`, `healthy`, `unhealthy` |

`unhealthy` matches any undesirable state. The filters are available on `terramate list`, `terramate run`, `terramate script run`, `terramate trigger` and the `terramate debug show` commands, and they need a Terramate Cloud credential.

Wrap synchronized commands in a script so local and CI runs sync the same way. Scripts require `terramate.config.experiments = ["scripts"]`:

```hcl
# scripts.tm.hcl
script "terraform" "deploy" {
  name        = "Terraform Deployment"
  description = "Plan and apply, synchronizing the result to Terramate Cloud."

  job {
    commands = [
      ["terraform", "init", "-lock-timeout=5m"],
      ["terraform", "plan", "-out", "out.tfplan", "-lock-timeout=5m"],
      ["terraform", "apply", "-input=false", "-auto-approve", "-lock-timeout=5m", "out.tfplan", {
        sync_deployment     = true
        terraform_plan_file = "out.tfplan"
      }],
    ]
  }
}
```

```bash
terramate script run --changed terraform deploy
```

Guidance:
- Use `--tofu-plan-file` for OpenTofu and add `--terragrunt` for Terragrunt. `--sync-preview` requires a plan file.
- Synchronize deployments to all environments, including manual ones, so history and alerts are complete.
- Expose `GITHUB_TOKEN` to synchronizing commands. The CLI uses it to link runs to pull requests, authors and reviewers, and previews cannot be created without it.
- Team members should link their GitHub, GitLab and Slack accounts in their Terramate Cloud profile. Alerts cannot be assigned to an unmapped user.
- Install the Terramate App for Slack to deliver alerts as direct messages. A Slack webhook in the organization settings sends deployment and drift notifications to a channel.
- Alerts resolve on their own when the stack becomes healthy again.
- Policies based on the CIS Benchmarks are evaluated from synchronized plans and drift checks. Keep the scheduled drift check running so the resource inventory and policy results stay current.
- Use `--layer` with `--sync-preview` when one stack is planned several times in a pull request, for example once per workspace.

## References

- [Stack Status](https://terramate.io/docs/cloud/stacks/status)
- [Synchronize Deployments from CLI](https://terramate.io/docs/cloud/deployments/synchronization-from-cli)
- [Synchronize Deployments with Scripts](https://terramate.io/docs/cloud/deployments/synchronization-with-scripts)
- [Pull Request Previews](https://terramate.io/docs/cloud/previews)
- [Alerts](https://terramate.io/docs/cloud/alerts)
- [Dashboard](https://terramate.io/docs/cloud/dashboard)
- [Resources](https://terramate.io/docs/cloud/resources)
- [Policies](https://terramate.io/docs/cloud/policies)
- [Slack Integration](https://terramate.io/docs/cloud/integrations/slack)
- [terramate run](https://terramate.io/docs/cli/reference/cmdline/run)
