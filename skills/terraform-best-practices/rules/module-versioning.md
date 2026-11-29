# module-versioning

**Priority:** HIGH  
**Category:** Module Design

## Why It Matters

Unpinned module versions can break deployments when upstream changes occur. Always pin module versions for reproducibility and controlled upgrades.

## Incorrect

```hcl
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  # No version constraint - uses latest

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}

module "internal_module" {
  source = "git::https://github.com/org/modules.git//vpc"
  # No ref - uses HEAD of default branch
}
```

**Problem:** Module behavior can change unexpectedly between runs. The dependency lock file does not help here: it records provider versions only, so Terraform selects the newest module version that the constraint allows on every `terraform init` in a fresh working directory.

## Correct

```hcl
# Registry modules - pin the exact version
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.9.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}

# Git modules - pin a tag
module "internal_module" {
  source = "git::https://github.com/org/modules.git//vpc?ref=v1.2.3"
}

# Git with a full commit SHA (a tag can be moved, a commit cannot)
module "internal_module_sha" {
  source = "git::https://github.com/org/modules.git//vpc?ref=0123456789abcdef0123456789abcdef01234567"
}
```

The `version` argument works only for modules from a registry. For Git sources the `ref` in the source address is the only way to select a version.

### Recommended Strategy

- **Third-party modules:** exact `version`, or a commit SHA for Git sources. Nothing else makes the selection reproducible, because module versions are not recorded in the lock file.
- **In-house modules with reliable semantic versioning:** a range is acceptable where automatic patch updates are wanted.

```hcl
# In-house module from a private registry - allow patch updates (2.3.x)
module "service" {
  source  = "app.terraform.io/my-org/service/aws"
  version = "~> 2.3.0"
}
```

Use the same constraint in every environment. To roll a new module version out step by step, promote the version change from one environment to the next instead of keeping a looser constraint in development.

## Additional Context

### Version Constraint Operators

| Operator | Example | Meaning |
|----------|---------|---------|
| `=` | `= 1.2.3` | Exact version |
| `!=` | `!= 1.2.3` | Exclude version |
| `>`, `>=`, `<`, `<=` | `>= 1.2.0` | Comparison |
| `~>` | `~> 1.2.0` | Pessimistic (allows 1.2.x, not 1.3.0) |
| `~>` | `~> 1.2` | Pessimistic (allows 1.x from 1.2, not 2.0) |

### Updating Versions

`.terraform.lock.hcl` records provider versions only. Module versions are fixed only by an exact `version` or by a `?ref=` in the source address.

Use Renovate or Dependabot to raise pinned versions through pull requests. To update by hand, change the version (or the `?ref=`) in the configuration and run:

```bash
# Download the module versions that the configuration now selects; providers stay as locked
terraform init
```

Only a range constraint needs `terraform init -upgrade` to move to a newer matching version, and that command also upgrades providers within their constraints and changes the lock file. `terraform get -update` moves modules only and leaves providers and the lock file alone.

## References

- [Module Sources](https://developer.hashicorp.com/terraform/language/modules/configuration)
- [Version Constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints)
- [Dependency Lock File](https://developer.hashicorp.com/terraform/language/files/dependency-lock)
