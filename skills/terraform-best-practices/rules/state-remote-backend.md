# state-remote-backend

**Priority:** CRITICAL  
**Category:** State Management

## Why It Matters

Local state files are a single point of failure and make collaboration impossible. Remote backends provide durability, locking, and team access to state.

## Incorrect

```hcl
# No backend configuration - state stored locally
terraform {
  required_version = "~> 1.11"
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
}
```

**Problem:** State stored in `terraform.tfstate` locally. If lost, Terraform loses track of all managed resources.

## Correct

```hcl
terraform {
  required_version = "~> 1.11"

  backend "s3" {
    bucket       = "my-terraform-state"
    key          = "prod/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # Requires Terraform 1.11 or later (experimental in 1.10), OpenTofu 1.10 or later
  }
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
}
```

**Benefits:**
- State persisted durably in S3
- State locking via an S3 lock file prevents concurrent modifications
- Encryption at rest for sensitive data
- Team members can access shared state

## Additional Context

Common remote backend options:
- **S3** (`backend "s3"`) - locking with a lock file in the bucket via `use_lockfile` (Terraform 1.11 or later, OpenTofu 1.10 or later). DynamoDB locking (`dynamodb_table`) is deprecated in Terraform and still supported in OpenTofu, see `state-locking`.
- **GCS** (`backend "gcs"`) - Google Cloud Storage with built-in locking
- **Azure Blob Storage** (`backend "azurerm"`) - built-in locking through blob leases
- **HCP Terraform / Terraform Enterprise** (`cloud` block) - managed state, locking and remote runs.

Terramate Cloud is not a state backend. It does not store state and does not need access to it. It adds orchestration and observability on top of whichever backend holds the state.

To move existing local state into a backend, add the `backend` block and run `terraform init -migrate-state`.

A `backend` block cannot use variables, locals or data sources. Supply values that differ per environment with `terraform init -backend-config=<file>`. OpenTofu 1.8 or later also accepts variables and locals in the `backend` block.

## References

- [Terraform Backend Configuration](https://developer.hashicorp.com/terraform/language/backend)
- [S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [OpenTofu S3 Backend](https://opentofu.org/docs/language/settings/backends/s3/)
