# cli-stack-config

**Priority:** CRITICAL  
**Category:** CLI Fundamentals

## Why It Matters

The `stack` block turns a directory into a stack and defines its identity, its order of execution, and what marks it as changed. A missing `id`, hardcoded path dependencies, or overuse of forced execution cause broken Terramate Cloud history, wrong run order, and a larger blast radius.

## Incorrect

```hcl
# stacks/prod/eks/stack.tm.hcl
stack {
  name = "eks"

  # Path-based ordering breaks when directories move
  after = ["../vpc", "../vpc/subnets", "../../shared/dns"]

  # Forces the VPC stacks to run every time this stack runs
  wants = ["../vpc"]
}
```

**Problem:** The stack has no `id`. The id is not derived from the name, it is simply unset, so the stack cannot be synced to Terramate Cloud and cannot be tracked when the directory is renamed. Relative paths in `after` must be edited on every refactoring. `wants` pulls extra stacks into every run even though ordering alone was needed.

## Correct

```hcl
# stacks/prod/eks/stack.tm.hcl
stack {
  id          = "cdce8d0c-b501-4320-9048-3a2839aff8ec"
  name        = "prod-eks"
  description = "Production EKS cluster"

  tags = ["aws", "prod", "kubernetes"]

  # Run after every stack tagged prod AND networking
  after = ["tag:prod:networking"]
}
```

```hcl
# stacks/prod/iam/stack.tm.hcl
stack {
  id          = "prod-iam"
  name        = "prod-iam"
  description = "IAM roles"

  tags = ["aws", "prod", "iam"]

  after  = ["tag:prod:networking"]
  before = ["/stacks/prod/eks"]

  # Mark this stack as changed when a file outside the stack changes
  watch = ["/policies/boundary.json"]
}
```

**Benefits:**
- A stable `id` identifies the stack in Terramate Cloud and survives directory moves
- Tag filters in `after` and `before` keep working when stacks are added or moved
- `watch` makes change detection aware of external files
- `terramate list --run-order` shows the resulting order: `vpc`, `vpc/subnets`, `iam`, `eks`

## Additional Context

Attributes of the `stack` block (all optional):

| Attribute | Purpose |
|-----------|---------|
| `id` | Unique identifier. Letters, digits, `-` and `_`, at most 64 characters, case insensitive, unique in the project. Required for Terramate Cloud. |
| `name` | Human-readable name. Defaults to the directory basename. |
| `description` | Free text. Empty when not set. |
| `tags` | List of tags. Lowercase letters, digits, `-`, `_`, `.`, `/`. Must start and end with a lowercase letter or digit. |
| `after` | Run this stack after the listed stacks. |
| `before` | Run this stack before the listed stacks. |
| `wants` | Always run the listed stacks when this stack is selected. |
| `wanted_by` | Always run this stack when one of the listed stacks is selected. |
| `watch` | Files outside the stack that mark it as changed. |

Rules:
- `terramate create` writes a UUIDv4 as `id`. Pass `--id` to choose one. Run `terramate create --ensure-stack-ids` to add ids to stacks that have none.
- Never change an `id` after it is committed. Duplicate ids fail `list`, `run` and `debug show` with `duplicated ID found on stacks`.
- `after`, `before`, `wants` and `wanted_by` accept project-absolute paths (`/stacks/prod/vpc`), paths relative to the stack (`../vpc`), directories (all stacks below), and tag filters (`tag:prod:networking`). In a tag filter `:` means AND and `,` means OR.
- A tag filter that matches no stack is not reported, and a path that does not exist only produces a warning. Check the result with `terramate list --run-order` after every change to `after` or `before`.
- Parent stacks always run before their child stacks. Do not repeat that with `after`.
- `after` and `before` only define order. They do not add stacks to the selection.
- `wants` and `wanted_by` only add stacks to the selection. They do not define order. Treat them as a last resort because they widen every run.
- `watch` takes file paths. A directory is an error. A glob or a path that does not exist is accepted without a message and never matches.

```bash
terramate create stacks/prod/eks --after "tag:prod:networking" --tags aws,prod,kubernetes
terramate list --run-order
terramate debug show metadata
```

## References

- [Configure Stacks](https://terramate.io/docs/cli/stacks/configuration)
- [stack Block Reference](https://terramate.io/docs/cli/reference/blocks/stack)
- [Tag Filter](https://terramate.io/docs/cli/orchestration/tag-filter)
- [terramate create](https://terramate.io/docs/cli/reference/cmdline/create)
