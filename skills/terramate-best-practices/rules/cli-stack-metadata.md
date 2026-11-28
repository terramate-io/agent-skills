# cli-stack-metadata

**Priority:** CRITICAL  
**Category:** CLI Fundamentals

## Why It Matters

`id`, `name`, `description` and `tags` in the `stack` block are how stacks are identified and selected. Tags drive `--tags` and `--no-tags` on every command and tag filters in `after` and `before`. The `id` is the key Terramate Cloud uses to track a stack. Without consistent metadata, the only way to select stacks is by directory.

## Incorrect

```hcl
# stacks/prod/vpc/stack.tm.hcl
stack {
  name = "vpc"
}
```

```hcl
# stacks/dev/vpc/stack.tm.hcl
stack {
  name = "vpc"
}
```

```bash
# Selection by path only, one command per directory
terramate -C stacks/prod/vpc run -- terraform plan
terramate -C stacks/prod/vpc/subnets run -- terraform plan
```

**Problem:** No `id`, so the stacks cannot be tracked across renames or synced to Terramate Cloud. Both stacks share the same name, so they are indistinguishable in lists and dashboards. No tags, so there is no way to select "all production networking stacks" in one command.

## Correct

```hcl
# stacks/prod/vpc/stack.tm.hcl
stack {
  id          = "168f8f0f-e687-42a5-9274-9884a814b5d6"
  name        = "prod-vpc"
  description = "Production VPC"
  tags        = ["aws", "prod", "networking"]
}
```

```hcl
# stacks/prod/eks/stack.tm.hcl
stack {
  id          = "cdce8d0c-b501-4320-9048-3a2839aff8ec"
  name        = "prod-eks"
  description = "Production EKS cluster"
  tags        = ["aws", "prod", "kubernetes"]
  after       = ["tag:prod:networking"]
}
```

```bash
# AND: stacks tagged prod and networking
terramate list --tags prod:networking

# OR: stacks tagged kubernetes or networking
terramate list --tags kubernetes,networking

# Exclude: stacks not tagged prod
terramate list --no-tags prod

# Combine: aws stacks that are not networking stacks
terramate run --tags aws --no-tags networking -- terraform plan
```

**Benefits:**
- One command selects stacks across the whole tree by purpose, not by path
- Stable ids keep history intact when directories are renamed
- Unique names and descriptions make lists, logs and Terramate Cloud readable
- The same tags work in `after` and `before` as `tag:` filters

## Additional Context

Tag filter syntax:
- `:` is AND, `,` is OR. `--tags app:k8s,app:nomad` selects stacks with `app` and `k8s`, or `app` and `nomad`.
- No grouping with parentheses.
- `--no-tags` supports only `,` (OR): `--no-tags a,b` drops stacks tagged `a` or `b`.
- `--tags` and `--no-tags` work on `list`, `run`, `script run` and `debug show` commands, and combine with `--changed` and `-C <dir>`.
- `terramate generate` ignores tag filters and always generates for every stack below the working directory. Scope it with `-C <dir>`.

Tag rules:
- Lowercase letters, digits, `-`, `_`, `.` and `/`. Must start and end with a lowercase letter or digit. `"Prod"` and `"prod_"` are rejected.
- Pick a small fixed vocabulary per dimension: environment (`dev`, `prod`), layer (`networking`, `kubernetes`, `data`), provider (`aws`).
- Add a tag only when you filter or order by it. Tags nobody selects on are noise.

Inspecting metadata:

```bash
# Show the metadata of every stack, or of one subtree
terramate debug show metadata
terramate -C stacks/prod/vpc debug show metadata
```

```text
stack "/stacks/prod/vpc/subnets":
	terramate.stack.id="764c5cba-5200-474e-943a-0c04177089b9"
	terramate.stack.name="subnets"
	terramate.stack.description="subnets"
	terramate.stack.tags=["aws","prod","networking"]
	terramate.stack.before=[]
	terramate.stack.after=[]
	terramate.stack.wants=[]
	terramate.stack.wanted_by=[]
	terramate.stack.path.absolute="/stacks/prod/vpc/subnets"
	terramate.stack.path.basename="subnets"
	terramate.stack.path.relative="stacks/prod/vpc/subnets"
	terramate.stack.path.to_root="../../../.."
```

Id rules:
- Letters, digits, `-` and `_`, at most 64 characters, case insensitive, unique in the project.
- `terramate create` generates a UUIDv4. `terramate create --ensure-stack-ids` fills in missing ids.
- Never change an id after it is committed.

Stack metadata is read in Terramate configuration through the `terramate.stack.*` variables. See `cli-config-metadata`. `before`, `after`, `wants` and `wanted_by` are printed by `debug show metadata` only. They cannot be read as `terramate.stack.*` in configuration. These variables are not available in hand-written `.tf` files.

## References

- [Configure Stacks](https://terramate.io/docs/cli/stacks/configuration)
- [Tag Filter](https://terramate.io/docs/cli/orchestration/tag-filter)
- [terramate list](https://terramate.io/docs/cli/reference/cmdline/list)
- [terramate debug show metadata](https://terramate.io/docs/cli/reference/cmdline/debug/show/debug-show-metadata)
