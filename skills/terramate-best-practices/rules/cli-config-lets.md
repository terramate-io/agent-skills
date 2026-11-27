# cli-config-lets

**Priority:** MEDIUM-HIGH  
**Category:** CLI Configuration

## Why It Matters

A `lets` block defines variables that exist only inside the `generate_hcl`, `generate_file` or `script` block that contains it. They are read through the `let` namespace. Use them for intermediate values that one block needs. Putting such helpers in `globals` exposes them to every stack, invites name clashes, and hides which values are real project configuration.

## Incorrect

```hcl
# globals.tm.hcl (project root)
globals {
  org    = "acme"
  region = "eu-central-1"

  # Helpers used by exactly one generate block
  provider_is_prod      = tm_contains(terramate.stack.tags, "prod")
  provider_default_tags = tm_merge(global.tags, { stack_id = terramate.stack.id })
  tmp_account           = global.provider_is_prod ? "111111111111" : "222222222222"
}
```

**Problem:** One-off helpers sit next to real configuration. They are evaluated for every stack, appear in `terramate debug show globals`, can be overridden by accident in any child directory, and must be given defensive prefixes like `tmp_` to avoid clashes.

## Correct

```hcl
# provider.tm.hcl (project root)
generate_hcl "_provider.tf" {
  lets {
    # Only visible inside this generate_hcl block
    default_tags = tm_merge(global.tags, {
      stack_id   = terramate.stack.id
      stack_path = terramate.stack.path.absolute
    })
    is_prod = tm_contains(terramate.stack.tags, "prod")
  }

  content {
    provider "aws" {
      region              = global.region
      allowed_account_ids = [let.is_prod ? "111111111111" : "222222222222"]

      default_tags {
        tags = let.default_tags
      }
    }
  }
}
```

Generated `stacks/prod/vpc/subnets/_provider.tf`:

```hcl
// TERRAMATE: GENERATED AUTOMATICALLY DO NOT EDIT

provider "aws" {
  allowed_account_ids = [
    "111111111111",
  ]
  region = "eu-central-1"
  default_tags {
    tags = {
      environment = "prod"
      managed_by  = "terramate"
      stack_id    = "764c5cba-5200-474e-943a-0c04177089b9"
      stack_path  = "/stacks/prod/vpc/subnets"
    }
  }
}
```

**Benefits:**
- Helpers live next to the only code that uses them
- The `global` namespace holds only shared configuration
- No name clashes: two blocks can both define `let.name`
- Child directories cannot override a `let` by accident

## Additional Context

Where `lets` is allowed:
- inside `generate_hcl`
- inside `generate_file`
- inside `script`
- inside a bundle definition as `define bundle lets` (Terramate 0.17.1 or later), where the rest of the bundle reads the values as `bundle.let.<name>`. See `catalyst-bundles`.

Rules:
- `lets` expressions may use `global.*`, `terramate.*`, other `let.*` values and `tm_*` functions.
- `lets` are not inherited and not visible outside their parent block.
- `lets` blocks do not support labels. Build maps with a normal object expression.
- Access is always through `let.<name>`. `lets` is the block name, `let` is the namespace.

In `generate_file`:

```hcl
# stack-info.tm.hcl (project root)
generate_file "stack.json" {
  lets {
    info = {
      id   = terramate.stack.id
      path = terramate.stack.path.absolute
      env  = global.environment
    }
  }

  content = tm_jsonencode(let.info)
}
```

In `script` (requires `experiments = ["scripts"]` in `terramate.config`):

```hcl
# scripts.tm.hcl (project root)
script "show" {
  description = "Print stack identity"

  lets {
    label = "${terramate.stack.name} (${global.environment})"
  }

  job {
    commands = [
      ["echo", let.label],
    ]
  }
}
```

```bash
terramate script run show
```

Choosing between the two:

| Use | When |
|-----|------|
| `globals` | The value is configuration that several blocks or stacks share, or that child directories should be able to override |
| `lets` | The value is an intermediate result needed by one block |

## References

- [Lets](https://terramate.io/docs/cli/reference/variables/lets)
- [lets Block Reference](https://terramate.io/docs/cli/reference/blocks/lets)
- [Globals](https://terramate.io/docs/cli/reference/variables/globals)
- [Scripts](https://terramate.io/docs/cli/orchestration/scripts)
