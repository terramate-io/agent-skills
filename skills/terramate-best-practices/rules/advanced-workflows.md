# advanced-workflows

**Priority:** LOW-MEDIUM  
**Category:** Advanced Patterns

## Why It Matters

A deployment is a sequence: init, validate, plan, apply. Running each step as a separate `terramate run` executes step one in all stacks before step two starts anywhere, and every developer and pipeline has to remember the same flags. Terramate Scripts define the sequence once in configuration, run it stack by stack, and produce the same behavior locally and in CI.

## Incorrect

```bash
# Each step runs across ALL stacks before the next step begins
terramate run --changed -- terraform init
terramate run --changed -- terraform validate
terramate run --changed -- terraform plan -out out.tfplan -lock=false
terramate run --changed --sync-deployment --terraform-plan-file=out.tfplan \
  -- terraform apply -input=false -auto-approve out.tfplan

# Or a shell one-liner copied between pipelines
terramate run --changed -- sh -c 'terraform init && terraform validate && terraform apply -auto-approve'
```

**Problem:** The sequence and its flags are duplicated in every workflow file and in people's shell history, so they drift apart. The `sh -c` variant hides the individual commands from Terramate, which means no per-command Terramate Cloud sync and no `--dry-run` preview of the steps.

## Correct

```hcl
# terramate.tm.hcl
terramate {
  config {
    experiments = ["scripts"]
  }
}
```

`experiments` can be set only once in the project. List all experiments in one attribute, for example `experiments = ["scripts", "tmgen"]`.

```hcl
# scripts.tm.hcl
globals {
  tf_bin = "tofu"
}

script "preview" {
  name        = "Preview"
  description = "Plan changes and sync the preview to Terramate Cloud"

  job {
    name = "plan"
    commands = [
      [global.tf_bin, "init", "-lock-timeout=5m"],
      [global.tf_bin, "validate"],
      [global.tf_bin, "plan", "-out", "out.tfplan", "-detailed-exitcode", "-lock=false", {
        sync_preview   = true
        tofu_plan_file = "out.tfplan"
      }],
    ]
  }
}

script "deploy" {
  name        = "Deploy"
  description = "Plan and apply changes and sync the deployment to Terramate Cloud"

  lets {
    plan_file = "out.tfplan"
  }

  job {
    name = "plan"
    commands = [
      [global.tf_bin, "init", "-lock-timeout=5m"],
      [global.tf_bin, "validate"],
      [global.tf_bin, "plan", "-out", let.plan_file, "-lock-timeout=5m"],
    ]
  }

  job {
    name = "apply"
    commands = [
      [global.tf_bin, "apply", "-input=false", "-auto-approve", "-lock-timeout=5m", let.plan_file, {
        sync_deployment = true
        tofu_plan_file  = let.plan_file
      }],
    ]
  }
}

script "drift" "detect" {
  name        = "Drift detection"
  description = "Detect drift and sync the result to Terramate Cloud"

  job {
    commands = [
      [global.tf_bin, "init", "-lock-timeout=5m"],
      [global.tf_bin, "plan", "-out", "drift.tfplan", "-detailed-exitcode", "-lock=false", {
        sync_drift_status = true
        tofu_plan_file    = "drift.tfplan"
      }],
    ]
  }
}
```

```bash
# The block labels are the arguments of "script run"
terramate script run --changed preview
terramate script run --changed deploy
terramate script run --parallel 5 drift detect
```

**Benefits:**
- All commands of a script finish in one stack before the next stack starts
- One definition for laptops and every CI system
- Cloud sync options sit on the exact command they belong to
- `script run` accepts the same filters as `run`: `-C`, `--changed`, `--tags`, `--no-tags`, `--parallel`, `--reverse`, `--continue-on-error`, `--dry-run` and the dependency flags

## Additional Context

### Enabling scripts

In Terramate 0.17.4 scripts are still gated behind `experiments = ["scripts"]`. Without it, any `script` block makes the whole configuration fail to parse with `unrecognized block "script"`.

### Block structure

- Labels are required and form the command: `script "drift" "detect"` runs as `terramate script run drift detect`. Any number of labels is allowed
- `name` (up to 128 characters) and `description` (up to 1000 characters) are optional attributes of both `script` and `job`
- `lets` defines script-local variables, read as `let.<name>`
- One or more `job` blocks run in the order they are defined. Each has `commands`, a list of `[command, arg, ...]` lists. For a single command, `command = [...]` can be used instead
- Commands can use `global.*`, `terramate.*`, `env.*`, `let.*` and `tm_*` functions, evaluated per stack
- A command may end with an object of Terramate options

### Command options

| Option | Type | Purpose |
|--------|------|---------|
| `sync_preview` | bool | Sync this command as a pull request preview |
| `sync_deployment` | bool | Sync this command as a deployment |
| `sync_drift_status` | bool | Sync this command as a drift check |
| `terraform_plan_file` | string | Plan file to send with the sync (Terraform) |
| `tofu_plan_file` | string | Plan file to send with the sync (OpenTofu) |
| `terragrunt` | bool | Use Terragrunt to render the plan file |
| `layer` | string | Preview layer name |
| `plan_render_timeout` | number | Seconds allowed for rendering the plan file |
| `enable_sharing` | bool | Enable outputs sharing for this command |
| `mock_on_fail` | bool | Use the `mock` value of `input` blocks when outputs of a dependency cannot be read |

Set `sync_deployment` or `sync_preview` on one command per script. The plan file options only take effect together with one of the `sync_*` options. The sync options need Terramate Cloud credentials (`terramate cloud login` locally, OIDC in CI).

### Scope and overrides

A script is available to all stacks below the directory where it is defined, and it can be called from any parent directory. Define shared scripts at the repository root. Redefine a script with the same labels in a subdirectory to override it for the stacks below, or override only a global it uses:

```hcl
# stacks/legacy/config.tm.hcl
globals {
  tf_bin = "terraform"
}
```

Stacks outside a script's scope are skipped without an error or warning, so confirm the selection before relying on a run.

### Inspecting scripts

```bash
terramate script list             # scripts visible from the current directory
terramate script info deploy      # definition, jobs and the stacks it applies to
terramate script tree             # where scripts are defined and inherited
terramate script run --dry-run deploy
```

After two header lines, dry-run output shows one line per evaluated command:

```text
/stacks/prod/vpc (script:0 job:0.0)> tofu init -lock-timeout=5m
/stacks/prod/vpc (script:0 job:0.1)> tofu validate
/stacks/prod/vpc (script:0 job:0.2)> tofu plan -out out.tfplan -lock-timeout=5m
/stacks/prod/vpc (script:0 job:1.0)> tofu apply -input=false -auto-approve -lock-timeout=5m out.tfplan
```

### Guidelines

- Keep jobs focused: one script per workflow (`preview`, `deploy`, `drift detect`), not one script with switches
- Do not wrap commands in `sh -c` unless a shell feature is needed. Separate list items let Terramate attach sync options and report the failing command
- Scripts honor the same safeguards as `terramate run`

## References

- [Terramate Scripts](https://terramate.io/docs/cli/orchestration/scripts)
- [script block](https://terramate.io/docs/cli/reference/blocks/script)
- [terramate script run](https://terramate.io/docs/cli/reference/cmdline/script/script-run)
- [Synchronize Deployments via Scripts](https://terramate.io/docs/cloud/deployments/synchronization-with-scripts)
- [Synchronize Previews via Scripts](https://terramate.io/docs/cloud/previews/synchronization-with-scripts)
- [Synchronize Drift via Scripts](https://terramate.io/docs/cloud/drift/synchronization-with-scripts)
