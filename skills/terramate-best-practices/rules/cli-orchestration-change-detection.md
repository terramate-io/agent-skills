# cli-orchestration-change-detection

**Priority:** HIGH  
**Category:** CLI Orchestration

## Why It Matters

Change detection limits `list`, `run` and `script run` to the stacks affected by the current branch or commit. Plans and applies finish faster and unrelated stacks are never touched. It only works well when Terramate can see every input of a stack, so files that live outside the stack directory have to be declared.

## Incorrect

```hcl
# stacks/prod/eks/stack.tm.hcl
stack {
  name = "prod-eks"
  id   = "prod-eks"
}
```

```bash
# The stack reads config/prod/eks-versions.yaml with yamldecode(file(...)).
# A change to that file does not mark the stack as changed.
terramate run --changed -- terraform apply -auto-approve

# Working around it by running everything
terramate run -- terraform apply -auto-approve

# Forcing a rerun of an unchanged stack with a whitespace commit
echo "" >> stacks/prod/rds/main.tf
```

**Problem:** Terramate does not know that the stack depends on a file outside its directory, so the change is skipped. Running all stacks removes the benefit of change detection. Fake edits pollute history when `terramate trigger` exists for exactly this purpose.

## Correct

```hcl
# stacks/prod/eks/stack.tm.hcl
stack {
  name  = "prod-eks"
  id    = "prod-eks"
  tags  = ["prod", "kubernetes"]
  after = ["tag:prod:networking"]

  watch = [
    "/config/prod/eks-versions.yaml",
  ]
}
```

```bash
# List changed stacks and the reason each one was selected
terramate list --changed --why

# Plan and apply only what changed
terramate run --changed -- terraform plan -lock=false
terramate run --changed -- terraform apply -auto-approve

# Rerun an unchanged stack, for example after a failed deployment
terramate trigger stacks/prod/rds --reason "rerun failed deployment"
git add .tmtriggers
git commit -m "chore: trigger prod-rds"
```

Output of `terramate list --changed --why` for this setup:

```text
stacks/prod/eks - stack changed because watched file "/config/prod/eks-versions.yaml" changed
stacks/prod/rds - stack has been triggered by: /.tmtriggers/stacks/prod/rds/changed-a0f248f4-b005-419a-a820-b28454f8d89f.tm.hcl
stacks/prod/vpc - stack changed because "../../../modules/vpc" changed because module "../../../modules/vpc" has unmerged changes
```

**Benefits:**
- Only affected stacks are planned and applied
- External inputs are tracked explicitly through `watch`
- Reruns are recorded as committed trigger files instead of fake edits
- `--why` explains every selection, which makes surprises easy to debug

## Additional Context

### What marks a stack as changed

- Any file inside the stack directory changed, including generated files
- A local Terraform or OpenTofu module used by the stack changed, directly or through nested modules. `.tf` files are scanned, and `.tofu` files as well with Terramate 0.15.4 or later
- For Terragrunt stacks: included files, `dependency`/`dependencies` blocks, files read by Terragrunt functions and local `terraform.source` paths
- A file listed in `stack.watch` changed. Paths are project-absolute (`/config/...`) or relative to the stack
- A change trigger for the stack was committed
- Untracked and uncommitted files inside a stack (Terramate 0.11.0 or later)

### Base reference

Changes are computed with `git diff` against a base ref. On a feature branch the default is the remote default branch (`origin/main`). On the default branch it is `HEAD^` when HEAD is the same commit as the local `origin/main` ref, which is the case in a CI checkout of a push to `main` and fits merge commits created by pull requests. When the two differ, the base is `git merge-base HEAD origin/main`: on a `main` with unpushed commits all of them count as changed, and a `main` that is behind `origin/main` selects nothing. With Terramate 0.15.5 or later, a branch that is behind the default branch is compared against the `git merge-base` instead of the tip of the default branch. A `run` on such a branch is still stopped by the `git-out-of-sync` safeguard unless that safeguard is disabled.

Override the base with `-B`/`--git-change-base` when the defaults do not fit, for example after a rebase or squash merge of several commits:

```bash
terramate run --changed --git-change-base HEAD~3 -- terraform plan
```

In CI, fetch enough history for the base ref to exist (`fetch-depth: 0` in `actions/checkout`).

### Triggers

`terramate trigger` writes a file below `/.tmtriggers`. Commit the trigger file so CI and other checkouts see it. Locally an uncommitted trigger already takes effect, because untracked files count as changes by default (Terramate 0.11.0 or later). Do not add `.tmtriggers` to `.gitignore`.

```bash
terramate trigger stacks/prod/rds                        # mark one stack as changed (--change is the default)
terramate trigger stacks/prod --recursive                # mark all stacks below a path
terramate trigger stacks/prod/eks --ignore-change        # exclude a stack from change detection for this changeset
terramate trigger --status=drifted                       # mark all drifted stacks (requires Terramate Cloud)
```

`--ignore-change` is meant for cosmetic edits that do not affect resources. `--status` also accepts `ok`, `failed`, `unhealthy` and `healthy`.

### Tuning what counts as a change

```hcl
# terramate.tm.hcl
terramate {
  config {
    change_detection {
      git {
        untracked   = "off"
        uncommitted = "off"
      }
    }
  }
}
```

Override per invocation with `--enable-change-detection` and `--disable-change-detection`, which accept `git-untracked` and `git-uncommitted`. CI checkouts start clean, but files written by earlier steps (plan files, `.terraform.lock.hcl` when it is not committed) are untracked and mark their stack as changed. Add them to `.gitignore`, commit the lock files, or pass `--disable-change-detection=git-untracked,git-uncommitted` in CI.

### Related selections

`--changed` selects only stacks that changed themselves. To add stacks that consume outputs of changed stacks, combine it with `--include-all-dependents` (see `cli-orchestration-dependencies`).

## References

- [Change Detection](https://terramate.io/docs/cli/change-detection)
- [Git Integration](https://terramate.io/docs/cli/change-detection/integrations/git)
- [Terraform Integration](https://terramate.io/docs/cli/change-detection/integrations/terraform)
- [OpenTofu Integration](https://terramate.io/docs/cli/change-detection/integrations/opentofu)
- [Terragrunt Integration](https://terramate.io/docs/cli/change-detection/integrations/terragrunt)
- [File Watchers](https://terramate.io/docs/cli/change-detection/file-watchers)
- [Stack Triggers](https://terramate.io/docs/how-to/change-detection/stack-triggers)
- [terramate trigger](https://terramate.io/docs/cli/reference/cmdline/trigger)
