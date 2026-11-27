# cli-config-metadata

**Priority:** MEDIUM-HIGH  
**Category:** CLI Configuration

## Why It Matters

Terramate exposes facts about the current stack and the project in the `terramate` namespace: stack id, name, tags, and its path in several forms. Reading these in globals and code generation removes hardcoded paths and names, so one shared block produces correct output for every stack and keeps doing so when stacks are moved or cloned.

## Incorrect

```hcl
# stacks/prod/vpc/backend.tf (hand-written in every stack)
terraform {
  backend "s3" {
    bucket = "acme-terraform-state"
    key    = "stacks/prod/vpc/terraform.tfstate"
    region = "eu-central-1"
  }
}
```

```hcl
# stacks/prod/vpc/main.tf
module "vpc" {
  source = "../../../modules/vpc" # breaks when the stack moves one level
  name   = "prod-vpc"             # repeats the stack name
}
```

**Problem:** The state key and module path repeat the stack's location by hand. Copying the stack to `stacks/dev/vpc` without editing the key makes two stacks share one state. Terramate variables cannot fix this inside these files, because `terramate.*` is only available in Terramate configuration.

## Correct

```hcl
# backend.tm.hcl (project root)
generate_hcl "_backend.tf" {
  content {
    terraform {
      backend "s3" {
        bucket = "${global.org}-terraform-state"
        key    = "${terramate.stack.path.relative}/terraform.tfstate"
        region = global.region
      }
    }
  }
}
```

Generated `stacks/prod/vpc/subnets/_backend.tf` after `terramate generate`:

```hcl
// TERRAMATE: GENERATED AUTOMATICALLY DO NOT EDIT

terraform {
  backend "s3" {
    bucket = "acme-terraform-state"
    key    = "stacks/prod/vpc/subnets/terraform.tfstate"
    region = "eu-central-1"
  }
}
```

**Benefits:**
- One block serves every stack, each with a unique state key
- Moving or cloning a stack regenerates the correct values
- Names and tags come from the `stack` block, the single source of truth

## Additional Context

Stack metadata, with the values for the stack at `stacks/prod/vpc/subnets`:

| Variable | Example value |
|----------|---------------|
| `terramate.stack.id` | `"764c5cba-5200-474e-943a-0c04177089b9"` |
| `terramate.stack.name` | `"subnets"` |
| `terramate.stack.description` | `"subnets"` |
| `terramate.stack.tags` | `["aws", "prod", "networking"]` |
| `terramate.stack.path.absolute` | `"/stacks/prod/vpc/subnets"` (from the project root) |
| `terramate.stack.path.relative` | `"stacks/prod/vpc/subnets"` |
| `terramate.stack.path.basename` | `"subnets"` |
| `terramate.stack.path.to_root` | `"../../../.."` |
| `terramate.stack.parent.id` | id of the parent stack `stacks/prod/vpc` |
| `terramate.stack.parent.tags` | tags of the parent stack (Terramate 0.17.0 or later) |

Project metadata, the same for every stack:

| Variable | Value |
|----------|-------|
| `terramate.version` | Terramate version, for example `"0.17.4"` |
| `terramate.root.path.fs.absolute` | Absolute filesystem path of the project root on the current machine |
| `terramate.root.path.fs.basename` | Directory name of the project root |
| `terramate.stacks.list` | Sorted list of all stack paths, for example `["/stacks/dev/vpc", "/stacks/prod/eks"]` |

Common patterns:

```hcl
# globals.tm.hcl (project root)
globals {
  # Path to a local module that stays correct at any depth
  vpc_module_source = "${terramate.stack.path.to_root}/modules/vpc"

  # State key that survives directory moves, because the id never changes
  state_key = "stacks/by-id/${terramate.stack.id}/terraform.tfstate"

  # Switch on tags
  is_prod = tm_contains(terramate.stack.tags, "prod")

  # Parent metadata exists only in nested stacks, so guard it
  parent_id = tm_try(terramate.stack.parent.id, null)
}
```

Guidelines:
- `terramate.stack.*` is available wherever an expression is evaluated for a stack: `globals`, `lets`, `generate_hcl`, `generate_file` with the default stack context, `script`, and `terramate.config.run.env`.
- `terramate.stack.parent` is not defined for a stack without a parent stack. Wrap access in `tm_try`.
- `terramate.stack.id` is an error when the stack has no `id`. Give every stack an id.
- Do not write `terramate.root.path.fs.absolute` into generated files. It differs per machine and causes generation diffs between developers and CI. Use `terramate.stack.path.to_root` for relative references.
- Changing a state key moves the state. Choose between `path.relative` (readable) and `id` (stable across moves) before the first apply.
- Metadata variables are not available in hand-written `.tf` files. Generate a `locals` block if Terraform code needs them.

```bash
# Print the stack metadata Terramate sees
terramate debug show metadata
terramate -C stacks/prod/vpc debug show metadata
```

Setting the metadata in the `stack` block and selecting stacks by it is covered in `cli-stack-metadata`.

## References

- [Metadata Variables](https://terramate.io/docs/cli/reference/variables/metadata)
- [stack Block Reference](https://terramate.io/docs/cli/reference/blocks/stack)
- [generate_hcl](https://terramate.io/docs/cli/code-generation/generate-hcl)
- [terramate debug show metadata](https://terramate.io/docs/cli/reference/cmdline/debug/show/debug-show-metadata)
