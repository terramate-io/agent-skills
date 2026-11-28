# cli-orchestration-parallel

**Priority:** HIGH  
**Category:** CLI Orchestration

## Why It Matters

By default Terramate runs one stack at a time. With `--parallel`, stacks that have no ordering relationship run concurrently while ordered stacks still wait for their predecessors. This cuts the duration of `init`, `plan` and drift detection across many stacks. Parallelism is only safe when the order of execution is declared correctly.

## Incorrect

```bash
# 40 changed stacks planned one after another
terramate run --changed -- terraform plan -lock=false

# Backgrounding stacks by hand: no ordering, interleaved output, lost exit codes
for dir in stacks/prod/*/; do
  (cd "$dir" && terraform plan) &
done
wait

# Parallel init with a shared provider cache
export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"
terramate run --parallel 8 -- terraform init
```

**Problem:** Sequential runs waste time on independent stacks. Shell backgrounding ignores `after`/`before` and hides failures. Terraform does not support concurrent `terraform init` against one `TF_PLUGIN_CACHE_DIR`, so the last command is not supported and can fail.

## Correct

```hcl
# stacks/prod/eks/stack.tm.hcl
stack {
  name  = "prod-eks"
  id    = "prod-eks"
  tags  = ["prod", "kubernetes"]
  after = ["tag:prod:networking"]
}
```

```bash
# Check the order first: stacks without a relationship may run together
terramate list --run-order

# Run up to 5 stacks at a time (-j is short for --parallel)
terramate run --parallel 5 -- terraform init
terramate run --changed -j 5 -- terraform plan -lock=false

# Scripts accept the same flag
terramate script run --changed --parallel 5 deploy
```

**Benefits:**
- Independent stacks run concurrently, ordered stacks still run in order
- `prod-eks` starts only after every stack tagged `prod` and `networking` has finished
- Output is buffered per line, so lines from different stacks interleave without being cut mid-line
- One exit code for the whole run

## Additional Context

### Ordering is the safety mechanism

Terramate only knows about relationships that are declared: parent stacks run before nested child stacks, and `after`/`before` add explicit ordering. Two stacks with no declared relationship are treated as independent and may run at the same time. If one stack reads the state or outputs of another, declare `after` before enabling parallel applies (see `cli-orchestration-dependencies`).

### Choosing a value

- Start with a small number such as 4 to 8 and raise it while watching CI runner CPU and memory, and cloud provider API rate limits
- Read-only commands (`init`, `validate`, `plan`) are the best candidates
- Keep applies sequential, or use a low value, when stacks share quotas or rate-limited APIs

### Failure behavior

Without `--continue-on-error`, the run is aborted when a command fails. With it, the remaining stacks still run, including stacks ordered after the failed one, and the command exits non-zero at the end. Never use it with `apply` or `destroy`. Combine both for plans:

```bash
terramate run --changed --parallel 5 --continue-on-error -- terraform plan -lock=false
```

### When not to parallelize

- `terraform init` with `TF_PLUGIN_CACHE_DIR` set. Run init sequentially, or without the shared cache
- Commands that prompt for input. Interactive prompts are only supported in sequential runs that do not sync to Terramate Cloud
- Runs that are sensitive to state lock contention on stacks sharing one state

### Code generation

`terramate generate` is parallel by default and is controlled separately with `terramate generate --parallel <n>`.

## References

- [Parallel Execution](https://terramate.io/docs/cli/orchestration/parallel-execution)
- [Run Commands in Stacks](https://terramate.io/docs/cli/orchestration/run-commands-in-stacks)
- [Order of Execution](https://terramate.io/docs/cli/orchestration/order-of-execution)
- [terramate run](https://terramate.io/docs/cli/reference/cmdline/run)
