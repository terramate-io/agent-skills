# cli-codegen-hcl

**Priority:** HIGH  
**Category:** CLI Code Generation

## Why It Matters

Backend, version and other boilerplate Terraform configuration is identical in every stack except for a few values. Defining it once in a `generate_hcl` block and letting Terramate render it per stack removes copy-paste drift, keeps state keys unique, and makes a repository-wide change a one-line edit.

## Incorrect

```hcl
# stacks/prod/vpc/backend.tf (hand-written, copied into every stack)
terraform {
  required_version = "~> 1.11"

  backend "s3" {
    bucket = "acme-terraform-state"
    region = "eu-central-1"
    key    = "stacks/prod/vpc/terraform.tfstate"
  }
}
```

```hcl
# stacks/prod/eks/backend.tf (copied from vpc, key not updated)
terraform {
  required_version = "~> 1.8"

  backend "s3" {
    bucket = "acme-terraform-state"
    region = "eu-central-1"
    key    = "stacks/prod/vpc/terraform.tfstate"
  }
}
```

**Problem:** Every stack carries its own copy. The copies drift (different `required_version`), and a forgotten `key` makes two stacks share one state file. Terramate variables such as `global.*` or `terramate.*` cannot fix this in place, because they are not valid in hand-written `.tf` files.

## Correct

```hcl
# config.tm.hcl (project root)
globals "terraform" {
  version = "~> 1.11"
}

globals "terraform" "backend" {
  bucket = "acme-terraform-state"
  region = "eu-central-1"
}
```

```hcl
# backend.tm.hcl (project root)
generate_hcl "_terramate_generated_backend.tf" {
  # Only stacks tagged "terraform" get a backend.
  condition = tm_contains(terramate.stack.tags, "terraform")

  lets {
    state_key = "stacks/by-id/${terramate.stack.id}/terraform.tfstate"
  }

  content {
    terraform {
      required_version = global.terraform.version

      backend "s3" {
        bucket       = global.terraform.backend.bucket
        region       = global.terraform.backend.region
        key          = let.state_key
        encrypt      = true
        use_lockfile = true
      }
    }
  }
}
```

```bash
terramate generate
git add -A && git commit -m "chore: regenerate backend configuration"
```

Result for the stack with `id = "3271f37c-0e08-4b59-b205-0ee61082ff26"`:

```hcl
# stacks/prod/vpc/_terramate_generated_backend.tf
// TERRAMATE: GENERATED AUTOMATICALLY DO NOT EDIT

terraform {
  required_version = "~> 1.11"
  backend "s3" {
    bucket       = "acme-terraform-state"
    encrypt      = true
    key          = "stacks/by-id/3271f37c-0e08-4b59-b205-0ee61082ff26/terraform.tfstate"
    region       = "eu-central-1"
    use_lockfile = true
  }
}
```

**Benefits:**
- One definition at the root is inherited by every stack below it
- The state key is derived from `terramate.stack.id`, so it is unique and survives moving or renaming the stack directory
- Values come from globals, so an environment directory can override them without touching the block
- Generated files are written into the stack directory next to `stack.tm.hcl` and are reviewed like any other code

## Additional Context

Rules for the block:
- The label is the file name, relative to the stack directory. It cannot contain `../`, start with `./`, or point into a dot directory.
- `generate_hcl` always runs in stack context. `content` can use `global.*`, `terramate.*`, `let.*` and `tm_*` functions. Everything else (`var.*`, `local.*`, resource references, Terraform functions) is copied to the output unchanged.
- Two blocks that are both active for a stack and share a label fail generation with `conflicting config detected`. There is no merging or overriding of generate blocks, so vary the output through globals, not by redefining the block lower in the tree.
- Prefix generated files, for example `_terramate_generated_`, so they are easy to tell apart.

Limit where a block applies:

```hcl
# stacks/prod/flowlogs.tm.hcl
generate_hcl "_terramate_generated_flow_logs.tf" {
  # Path filter: evaluated first and cheaper than condition
  stack_filter {
    project_paths = ["/stacks/*/vpc"]
  }

  content {
    resource "aws_flow_log" "vpc" {
      vpc_id               = aws_vpc.main.id
      traffic_type         = "ALL"
      log_destination_type = "s3"
      log_destination      = "arn:aws:s3:::acme-flow-logs/${terramate.stack.path.relative}"
    }
  }
}
```

```hcl
# stacks/prod/eks/stack.tm.hcl
generate_hcl "_terramate_generated_locals.tf" {
  # Generate in this stack only, not in nested child stacks
  inherit = false

  content {
    locals {
      cluster_name = "acme-${terramate.stack.path.basename}"
    }
  }
}
```

- `stack_filter` accepts `project_paths` and `repository_paths` with `*` and `**` globs. It takes no variables or functions.
- `condition` accepts any boolean expression. When it is `false` the file is not generated, and a previously generated file is deleted.
- Declare a block with `inherit = false` inside a stack directory. It then generates for that stack only, not for its child stacks. Declared in a directory that is not a stack, it generates nothing.

Working with generated files:
- Never edit a file that starts with `// TERRAMATE: GENERATED AUTOMATICALLY DO NOT EDIT`. Change the `generate_hcl` block or the globals, then run `terramate generate`.
- Commit generated files so reviewers see the rendered result.
- `terramate run` refuses to run when generated files are outdated. In CI, fail early with:

```bash
terramate generate --detailed-exit-code
# exit code 0: nothing changed, 1: error, 2: files were changed
```

- `terramate debug show generate-origins` lists every generated file with the block that produced it.

## References

- [Code Generation](https://terramate.io/docs/cli/code-generation)
- [HCL Code Generation](https://terramate.io/docs/cli/code-generation/generate-hcl)
- [generate_hcl Block Reference](https://terramate.io/docs/cli/reference/blocks/generate-hcl)
- [terramate generate](https://terramate.io/docs/cli/reference/cmdline/generate)
- [Metadata Variables](https://terramate.io/docs/cli/reference/variables/metadata)
