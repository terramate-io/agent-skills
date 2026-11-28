# state-locking

**Priority:** CRITICAL  
**Category:** State Management

## Why It Matters

Without state locking, concurrent Terraform operations can corrupt state or cause race conditions. Enable locking so that only one user or CI job can modify a state at a time.

## Incorrect

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
    # No use_lockfile: the S3 backend does not lock state unless you enable it
  }
}
```

**Problem:** Two engineers running `terraform apply` simultaneously can corrupt state.

## Correct

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state"
    key          = "prod/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # Requires Terraform 1.11 or later (experimental in 1.10), OpenTofu 1.10 or later
  }
}
```

`use_lockfile` is experimental in Terraform 1.10 and generally available from Terraform 1.11. With `use_lockfile = true` the backend writes a lock object next to the state object (`prod/terraform.tfstate.tflock`) with an S3 conditional write. The identity that runs Terraform needs `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on the lock object.

**For GCS:**

```hcl
terraform {
  backend "gcs" {
    bucket = "my-terraform-state"
    prefix = "prod"
    # GCS has built-in locking, no additional config needed
  }
}
```

## Additional Context

### DynamoDB Locking

Before `use_lockfile` existed, the S3 backend locked state through a DynamoDB table set with `dynamodb_table`. Terraform marks `dynamodb_table` as deprecated and will remove it in a future minor version. OpenTofu supports both mechanisms and has no plans to deprecate either one. Use `use_lockfile` for new configurations in both tools.

### Migrating from DynamoDB to S3 Locking

1. Set both arguments. Terraform then acquires both locks, so runs on the old and on the changed configuration exclude each other.

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
    use_lockfile   = true
  }
}
```

2. Run `terraform init -reconfigure` everywhere the configuration is used (workstations and CI). The state stays where it is, so there is nothing to migrate.
3. Grant the permissions on the `.tflock` object listed above.
4. When every user and pipeline runs the changed configuration, remove `dynamodb_table`, run `terraform init -reconfigure` again and delete the DynamoDB table.

## References

- [State Locking](https://developer.hashicorp.com/terraform/language/state/locking)
- [S3 Backend: State Locking](https://developer.hashicorp.com/terraform/language/backend/s3#state-locking)
- [OpenTofu S3 Backend: State Locking](https://opentofu.org/docs/language/settings/backends/s3/#s3-state-locking)
