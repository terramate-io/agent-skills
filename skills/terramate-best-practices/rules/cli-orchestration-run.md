# cli-orchestration-run

**Priority:** HIGH  
**Category:** CLI Orchestration

## Why It Matters

`terramate run` executes any command in every selected stack, in the configured order of execution. Scoping the selection with a directory, tags, or change detection keeps runs fast and limits the blast radius. Running unscoped commands, or bypassing the safeguards, applies changes to stacks nobody intended to touch.

## Incorrect

```bash
# Loop over directories by hand: no ordering, no filters, no safeguards
for dir in stacks/prod/*/; do
  (cd "$dir" && terraform init && terraform apply -auto-approve)
done

# Apply to every stack in the repository when only prod networking changed
terramate run terraform apply -auto-approve

# Silence the safeguards instead of fixing the cause
terramate run -X -- terraform apply -auto-approve
```

**Problem:** The shell loop ignores `after`/`before` ordering and stops validating that generated code is current. The unscoped run touches every environment. `-X` (`--disable-safeguards=all`) lets a run proceed with uncommitted files, a branch that is behind the remote, and outdated generated code. Omitting `--` is not a parsing error (everything after the first command word is passed through to the command), but it hides where Terramate flags end.

## Correct

```bash
# Separate Terramate flags from the command with --
terramate run -- terraform init

# Scope to a directory subtree (-C is short for --chdir)
terramate run -C stacks/prod -- terraform plan

# Scope to exactly one stack, without its nested child stacks
terramate run -C stacks/prod/eks --no-recursive -- terraform plan

# Scope by tags: "," is OR, ":" is AND
terramate run --tags prod:networking -- terraform plan
terramate run --tags kubernetes,database -- terraform plan
terramate run --no-tags experimental -- terraform plan

# Scope to stacks changed in the current branch
terramate run --changed -- terraform plan -lock=false

# Preview which stacks run and in which order, without executing
terramate run --changed --dry-run -- terraform apply -auto-approve

# Destroy in reverse order so dependents go first
terramate run -C stacks/staging --reverse -- terraform destroy
```

**Benefits:**
- Stacks run in the configured order of execution
- Filters combine, so `-C stacks/prod --tags networking --changed` narrows the selection further
- `--dry-run` shows the selection and order before anything is executed
- Safeguards stop runs against a dirty working tree or outdated generated code

## Additional Context

### Global flags and `run` flags

`-C`/`--chdir`, `--tags`, `--no-tags`, `-c`/`--changed` and `-B`/`--git-change-base` are global flags. They work before or after the subcommand and also apply to `terramate list` and `terramate script run`. Check a selection with `terramate run --dry-run -- <command>` using the same filters before running a command. `terramate list` shows the same stacks except those pulled in by `wants`/`wanted_by`.

### Failure handling

By default a run stops at the first stack whose command fails. Use `--continue-on-error` for read-only commands such as `plan` or `validate` where a full picture is more useful than an early stop. Terramate still exits with a non-zero status if any stack failed. Stacks ordered after a failed stack are not skipped, so never use `--continue-on-error` with `apply` or `destroy`.

```bash
terramate run --changed --continue-on-error -- terraform validate
```

### Environment variables

Set environment variables for commands in `terramate.config.run.env`. The block is hierarchical like globals, is evaluated per stack, and can use `global.*`, `terramate.*`, `tm_*` functions and the read-only `env.*` namespace.

```hcl
# terramate.tm.hcl
terramate {
  config {
    run {
      env {
        TF_IN_AUTOMATION = "true"
        TF_VAR_stack_id  = terramate.stack.id
      }
    }
  }
}
```

### Interpolating stack values into the command

`--eval` evaluates the command arguments as HCL strings per stack. Use single quotes so the shell does not expand `${...}`.

```bash
terramate run --eval -- terraform plan -var-file '${terramate.root.path.fs.absolute}/config/${terramate.stack.path.basename}.tfvars'
```

### Safeguards

`terramate run` refuses to run when the repository has untracked files, uncommitted changes, is out of sync with the remote default branch, or has outdated generated code. Fix the cause (`git add`/`git commit`, `git pull`, `terramate generate`). `--no-recursive` and `--dry-run` do not check for untracked or uncommitted files. If one check has to be skipped, disable only that check and only for that invocation:

```bash
terramate run --disable-safeguards=git-untracked -- terraform plan
```

Valid keywords are `all`, `none`, `git`, `git-untracked`, `git-uncommitted`, `git-out-of-sync` and `outdated-code`. The same list is accepted by the `TM_DISABLE_SAFEGUARDS` environment variable and by `terramate.config.disable_safeguards`. Do not disable `outdated-code` for commands that change infrastructure.

## References

- [Run Commands in Stacks](https://terramate.io/docs/cli/orchestration/run-commands-in-stacks)
- [terramate run](https://terramate.io/docs/cli/reference/cmdline/run)
- [Tag Filter](https://terramate.io/docs/cli/orchestration/tag-filter)
- [Environment Variables](https://terramate.io/docs/cli/orchestration/runtime-configuration)
- [Safeguards](https://terramate.io/docs/cli/orchestration/safeguards)
