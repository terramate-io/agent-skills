# cli-config-globals

**Priority:** MEDIUM-HIGH  
**Category:** CLI Configuration

## Why It Matters

Globals are variables defined in `globals` blocks at any directory level and inherited by every stack below. They give each value a single place of definition. Stacks read the merged result through the `global` namespace and pass it to Terraform through code generation. Without globals the same region, account id or tag map is copied into every stack and drifts.

## Incorrect

```hcl
# stacks/prod/vpc/main.tf
locals {
  environment = "prod"
  region      = "eu-central-1"
  name_prefix = "acme-prod"
  tags = {
    environment = "prod"
    managed_by  = "terramate"
  }
}
```

```hcl
# stacks/prod/eks/main.tf
locals {
  environment = "prod"
  region      = "eu-central-1" # must match the VPC stack by convention
  name_prefix = "acme-prod"
  tags = {
    environment = "prod"
    managed_by  = "terramate"
  }
}
```

**Problem:** Every stack repeats the same values by hand. Changing the region or a tag means editing every stack, and a missed file goes unnoticed. Writing `global.region` in these files does not help: the `global` namespace exists only in Terramate configuration, not in hand-written `.tf` files.

## Correct

```hcl
# globals.tm.hcl (project root)
globals {
  org    = "acme"
  region = "eu-central-1"

  # Evaluated per stack: global.environment is defined further down the tree
  name_prefix = "${global.org}-${global.environment}"
}

globals "tags" {
  managed_by = "terramate"
}
```

```hcl
# stacks/prod/globals.tm.hcl
globals {
  environment = "prod"
}

# Adds one key to global.tags without redefining the map
globals "tags" {
  environment = "prod"
}
```

```hcl
# stacks/dev/globals.tm.hcl
globals {
  environment = "dev"
  region      = "eu-west-1" # overrides the root value for all dev stacks
}

globals "tags" {
  environment = "dev"
}
```

```hcl
# locals.tm.hcl (project root): hand the values to Terraform
generate_hcl "_locals.tf" {
  content {
    locals {
      name_prefix = global.name_prefix
      environment = global.environment
      region      = global.region
      tags        = global.tags
    }
  }
}
```

Generated `stacks/dev/vpc/_locals.tf` after `terramate generate`:

```hcl
// TERRAMATE: GENERATED AUTOMATICALLY DO NOT EDIT

locals {
  environment = "dev"
  name_prefix = "acme-dev"
  region      = "eu-west-1"
  tags = {
    environment = "dev"
    managed_by  = "terramate"
  }
}
```

**Benefits:**
- Each value is defined once, at the level where it applies
- A more specific directory overrides a value for its whole subtree
- Labeled globals merge map keys across levels instead of replacing the map
- Terraform code stays plain: it reads `local.region`, not a Terramate expression

## Additional Context

Evaluation rules:
- All `globals` blocks from the project root down to the stack are merged, then evaluated in the context of that stack. A global may reference a global or `terramate.stack.*` value that is only known further down.
- The same name in a more specific directory replaces the value from the parent. For maps that means the whole map, unless labeled globals are used.
- A name can be defined only once per directory. A second definition in the same directory is an error.
- `globals "a" "b" { key = value }` sets `global.a.b.key`. Missing maps are created.
- Expressions may use `global.*`, `terramate.*` and `tm_*` functions.

Remove an inherited global for a subtree with `unset`:

```hcl
# stacks/prod/iam/globals.tm.hcl
globals {
  region = unset
}
```

Any later access to `global.region` in that subtree fails as if it was never defined. Use `tm_try(global.region, "default")` where a global is optional. In this project the root `_locals.tf` block reads `global.region`, so it must use `tm_try` before a stack unsets it.

Inspect the evaluated result per stack:

```bash
terramate debug show globals
terramate -C stacks/dev debug show globals
```

```text
stack "/stacks/dev/vpc":
	environment = "dev"
	name_prefix = "acme-dev"
	org         = "acme"
	region      = "eu-west-1"
	tags = {
	  environment = "dev"
	  managed_by  = "terramate"
	}
```

Guidelines:
- Define a global at the highest level where it is true for everything below.
- Keep intermediate values that only one `generate_*` or `script` block needs in a `lets` block. See `cli-config-lets`.
- Share definitions between unrelated subtrees with an `import { source = "/imports/shared.tm.hcl" }` block.
- Globals are not secrets storage. Values end up in generated files in git.

## References

- [Globals](https://terramate.io/docs/cli/reference/variables/globals)
- [globals Block Reference](https://terramate.io/docs/cli/reference/blocks/globals)
- [terramate debug show globals](https://terramate.io/docs/cli/reference/cmdline/debug/show/debug-show-globals)
- [Code Generation](https://terramate.io/docs/cli/code-generation)
