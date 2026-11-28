# cli-orchestration-dependencies

**Priority:** HIGH  
**Category:** CLI Orchestration

## Why It Matters

Stacks rarely stand alone: a cluster needs its VPC, an application needs its database. Terramate has three separate mechanisms for these relationships: order of execution, forced execution, and data dependencies used by selection flags. Mixing them up leads to stacks that run in the wrong order or are missing from a run.

## Incorrect

```hcl
# stacks/prod/eks/stack.tm.hcl
stack {
  name = "prod-eks"
  id   = "prod-eks"
  tags = ["prod", "kubernetes"]
}
```

```bash
# Order encoded in a script instead of in the stacks
terramate run -C stacks/prod/vpc -- terraform apply -auto-approve
terramate run -C stacks/prod/eks -- terraform apply -auto-approve
terramate run -C stacks/prod/rds -- terraform apply -auto-approve

# Expecting ordering-only relationships to widen the selection
terramate run --changed --include-all-dependents -- terraform plan
```

**Problem:** The order lives in a pipeline file that every new stack has to be added to, and it is lost when someone runs `terramate run` directly or in parallel. The dependency flags do not follow `after`/`before`, so the last command selects nothing extra unless stacks share data through outputs sharing or Terragrunt `dependency` blocks.

## Correct

```hcl
# stacks/prod/vpc/stack.tm.hcl
stack {
  name = "prod-vpc"
  id   = "prod-vpc"
  tags = ["prod", "networking"]
}
```

```hcl
# stacks/prod/eks/stack.tm.hcl
stack {
  name  = "prod-eks"
  id    = "prod-eks"
  tags  = ["prod", "kubernetes"]
  after = ["tag:prod:networking"]
}
```

```hcl
# stacks/prod/rds/stack.tm.hcl
stack {
  name  = "prod-rds"
  id    = "prod-rds"
  tags  = ["prod", "database"]
  after = ["../vpc"]
}
```

```bash
# Inspect the resulting order
terramate list --run-order

# One command, correct order, also with --changed or --parallel
terramate run -C stacks/prod -- terraform apply -auto-approve

# Destroy in the opposite order
terramate run -C stacks/prod --reverse -- terraform destroy
```

**Benefits:**
- Order is declared next to the stack and applies to every `run` and `script run`
- Tag filters keep working when stacks are added, moved or renamed
- `--reverse` derives the destroy order from the same declarations
- Independent stacks can run in parallel safely

## Additional Context

### Order of execution: `after` and `before`

- Nested stacks are ordered implicitly: a parent stack runs before its child stacks. `stacks/prod/eks/addons` needs no `after` to run after `stacks/prod/eks`
- `after` and `before` accept project-absolute paths (`/stacks/prod/vpc`), paths relative to the stack (`../vpc`), directories (all stacks below them) and tag filters (`tag:prod:networking`, where `:` is AND and `,` is OR)
- Prefer tag filters over paths. A tag filter that matches no stack is not reported and a path that does not exist only produces a warning, so check the result with `terramate list --run-order` after every change
- Ordering only sorts the stacks that are already selected. It never adds a stack to a run. With `--changed`, an unchanged `prod-vpc` is not executed just because `prod-eks` lists it in `after`

### Forced execution: `wants` and `wanted_by`

`wants` pulls other stacks into the selection whenever this stack is selected. `wanted_by` is the inverse. Both accept the same values as `after`. Neither defines order, so add `after`/`before` when order matters.

```hcl
# stacks/prod/dns/stack.tm.hcl
stack {
  name      = "prod-dns"
  id        = "prod-dns"
  tags      = ["prod", "dns"]
  before    = ["/stacks/prod/eks"]
  wants     = ["/stacks/prod/vpc"]
  wanted_by = ["/stacks/prod/rds"]
}
```

`terramate run -C stacks/prod/dns` also runs `prod-vpc` and every stack nested below it, because a path selects all stacks under that directory. `terramate run -C stacks/prod/rds` also runs `prod-dns`, and through it `prod-vpc`. Forced execution widens every run, including `--changed` runs, and increases the blast radius. Ordering with `after` is sufficient in most cases. Consider merging stacks that always have to run together.

### Data dependencies and the selection flags

Requires Terramate 0.15.0 or later. These flags for `list`, `run` and `script run` follow data dependencies only:

- Terramate outputs sharing: a stack with an `input` block whose `from_stack_id` points at another stack
- Terragrunt `dependency` blocks

They ignore `after`, `before`, `wants`, `wanted_by` and Terragrunt `dependencies.paths`.

| Flag | Effect on the selection |
|------|-------------------------|
| `--include-all-dependencies` | Add everything the selected stacks depend on, transitively |
| `--include-direct-dependencies` | Add only direct dependencies |
| `--only-all-dependencies` | Replace the selection with all dependencies |
| `--only-direct-dependencies` | Replace the selection with direct dependencies |
| `--exclude-all-dependencies` | Remove dependencies from the selection |
| `--include-all-dependents` | Add everything that depends on the selected stacks, transitively |
| `--include-direct-dependents` | Add only direct dependents |
| `--only-all-dependents` | Replace the selection with all dependents |
| `--only-direct-dependents` | Replace the selection with direct dependents |
| `--exclude-all-dependents` | Remove dependents from the selection |

Only one `--only-*` flag can be used per command. `--include-output-dependencies` and `--only-output-dependencies` are deprecated in favor of these flags.

Outputs sharing requires the `outputs-sharing` experiment, a `sharing_backend` block visible to both stacks, an `output` block in the producing stack and an `input` block in the consuming stack. `terramate generate` then writes the `filename` of the sharing backend into both stacks, with an `output` in the producer and a `variable` in the consumer. `experiments` can be set only once in the project, so add `"outputs-sharing"` to the existing list.

```hcl
# sharing.tm.hcl (project root)
sharing_backend "default" {
  type     = terraform
  filename = "_sharing_generated.tf"
  command  = ["terraform", "output", "-json"]
}
```

```hcl
# stacks/prod/vpc/outputs.tm.hcl
output "vpc_id" {
  backend = "default"
  value   = module.vpc.vpc_id
}
```

```hcl
# stacks/prod/eks/inputs.tm.hcl
input "vpc_id" {
  backend       = "default"
  from_stack_id = "prod-vpc"
  value         = outputs.vpc_id.value
}
```

```bash
# prod-vpc changed: also plan prod-eks, which consumes its outputs
terramate run --changed --include-all-dependents -- terraform plan -lock=false

# Running one stack: include the stacks whose outputs it needs
terramate run -C stacks/prod/eks --include-all-dependencies --enable-sharing -- terraform plan
```

### Debugging

- `terramate list --run-order` prints the selected stacks in execution order, without stacks added by `wants`/`wanted_by`
- `terramate run --dry-run -- <cmd>` shows what would run, including stacks added by `wants`/`wanted_by`
- `terramate debug show metadata` prints `before`, `after`, `wants` and `wanted_by` per stack (Terramate 0.16.0 or later)
- Cycles in `after`/`before` are reported as an error

## References

- [Order of Execution](https://terramate.io/docs/cli/orchestration/order-of-execution)
- [Stack Configuration](https://terramate.io/docs/cli/stacks/configuration)
- [Tag Filter](https://terramate.io/docs/cli/orchestration/tag-filter)
- [Change Detection: Dependency Filters](https://terramate.io/docs/cli/change-detection)
- [Outputs Sharing](https://terramate.io/docs/cli/orchestration/outputs-sharing)
- [terramate list](https://terramate.io/docs/cli/reference/cmdline/list)
