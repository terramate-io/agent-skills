# variable-sensitive

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Sensitive values like passwords and API keys can leak through CLI output, logs, and CI/CD pipelines. Mark them as sensitive and never provide default values for required secrets.

`sensitive = true` only redacts the value in CLI output. The value is still written in plaintext to the state and to saved plan files. To keep a secret out of state and plan files, pass it as an ephemeral value to a write-only argument.

## Incorrect

```hcl
variable "database_password" {
  type    = string
  default = "" # Empty default allows skipping required secret
}

variable "api_key" {
  type = string
  # Not marked sensitive - will show in plan output
}

# In terraform plan output:
# + password = "actual-secret-value"  # LEAKED!
```

**Problem:** Secrets are visible in plan and apply output and in CI logs, and a required secret can be left empty without an error.

## Correct

```hcl
variable "database_password" {
  type        = string
  description = "Database master password. Set via TF_VAR_database_password."
  sensitive   = true
  # No default - forces user to provide value
}

variable "api_key" {
  type        = string
  description = "API key for external service."
  sensitive   = true
}

# Optional secret with auto-generation
variable "random_password" {
  type        = string
  description = "Password. If not provided, one will be generated."
  default     = null
  sensitive   = true
}

resource "random_password" "generated" {
  count   = var.random_password == null ? 1 : 0
  length  = 32
  special = true
}

locals {
  actual_password = coalesce(var.random_password, try(random_password.generated[0].result, null))
}
```

These values are redacted in CLI output but are still stored in the state: a sensitive variable is stored through every resource argument it is assigned to, and `random_password` stores its result. See "Keep Secrets Out of State" below.

## Terraform Output with Sensitive Values

```text
  # aws_db_instance.main will be created
  + resource "aws_db_instance" "main" {
      ...
      + password = (sensitive value)
      ...
    }
```

## Keep Secrets Out of State

An ephemeral value exists only during a single plan or apply and is never written to state or plan files. A write-only argument (suffix `_wo`) accepts an ephemeral value, sends it to the provider, and stores nothing.

Version requirements:

- Ephemeral variables, outputs, and `ephemeral` resource blocks require Terraform 1.10 or later, or OpenTofu 1.11 or later.
- Write-only arguments require Terraform 1.11 or later, or OpenTofu 1.11 or later, and a provider that implements them. The arguments below exist in AWS provider 6.x.

```hcl
variable "database_password" {
  type        = string
  description = "Database master password. Set via TF_VAR_database_password."
  sensitive   = true
  ephemeral   = true
}

variable "database_password_version" {
  type        = number
  description = "Increase this number to send a changed database_password to the database."
  default     = 1
}

resource "aws_db_instance" "main" {
  identifier        = "main"
  engine            = "postgres"
  instance_class    = "db.t4g.micro"
  allocated_storage = 20
  storage_encrypted = true
  username          = "app"
  # ...

  password_wo         = var.database_password
  password_wo_version = var.database_password_version
}
```

An ephemeral variable can only be referenced where its value is not persisted: write-only arguments, `provider` blocks, `ephemeral` resource blocks, provisioner and connection blocks, and other ephemeral variables, locals, and outputs. Assigning it to an ordinary resource argument fails with "Invalid use of ephemeral value" (OpenTofu: "Ephemeral value used in non-ephemeral context").

Because the write-only value is not stored, Terraform cannot detect that it changed. The provider sends the value again only when the matching `_wo_version` argument changes.

An ephemeral variable is not saved in a plan file. Set it for `terraform plan -out=tfplan` and again, with the same value, for `terraform apply tfplan`. Otherwise the apply fails with `No value for required variable`. In a pipeline that plans and applies in separate jobs, such as the workflows in `org-change-workflow`, pass the secret to both jobs.

When the database only needs a password that nobody has to supply, let RDS create and rotate it with `manage_master_user_password = true`.

## Passing Sensitive Values

### Environment Variables

```bash
# Read the value from a secret store so it does not end up in the shell history
export TF_VAR_database_password="$(aws secretsmanager get-secret-value \
  --secret-id prod/database/password --query SecretString --output text)"
terraform apply
```

Do not put secrets in `.tfvars` files, also not in ignored ones.

### HCP Terraform and Terraform Enterprise Variables

Mark variables as "Sensitive" in the UI or API.

### From Secret Stores

A `data` source reads the secret during plan and stores it in the state. An `ephemeral` resource reads it on every run and stores nothing:

```hcl
# Read from AWS Secrets Manager without storing the value in state
ephemeral "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/database/password"
}

resource "aws_db_instance" "main" {
  identifier        = "main"
  engine            = "postgres"
  instance_class    = "db.t4g.micro"
  allocated_storage = 20
  storage_encrypted = true
  username          = "app"
  # ...

  password_wo         = ephemeral.aws_secretsmanager_secret_version.db.secret_string
  password_wo_version = 1
}
```

On versions without ephemeral resources, the `data "aws_secretsmanager_secret_version"` data source with the `password` argument works. The value is marked sensitive but is stored in the state twice, once by the data source and once by the resource.

## Sensitive Outputs

`terraform plan` rejects a root module output that contains a sensitive value unless the output is marked sensitive. Marking it only redacts the CLI output; the value is stored in the state and `terraform output -json` prints it. Prefer not to output secrets at all (see `output-no-secrets`).

```hcl
# Mark outputs containing secrets as sensitive
output "database_connection_string" {
  description = "Database connection string (contains credentials)"
  value       = "postgres://${var.db_user}:${var.db_password}@${aws_db_instance.main.endpoint}/mydb"
  sensitive   = true
}
```

## Warning About State Files

Even with `sensitive = true`, secret values are stored in plaintext in the Terraform state file and in saved plan files. Only ephemeral values and write-only arguments are not stored. Protect state files by:

1. Using remote backends that encrypt at rest
2. Restricting access to state storage
3. Never committing state files to version control
4. Treating saved plan files (`terraform plan -out`) and CI artifacts that contain them like state

HCP Terraform encrypts state at rest. OpenTofu 1.7 and later can also encrypt state and plan files on the client before they are written; Terraform has no client-side state encryption.

```hcl
terraform {
  backend "s3" {
    bucket  = "terraform-state"
    key     = "prod/terraform.tfstate"
    region  = "us-east-1"
    encrypt = true # Enable server-side encryption
  }
}
```

## References

- [Variable Block: sensitive](https://developer.hashicorp.com/terraform/language/block/variable#sensitive)
- [Variable Block: ephemeral](https://developer.hashicorp.com/terraform/language/block/variable#ephemeral)
- [Output Block: sensitive](https://developer.hashicorp.com/terraform/language/block/output#sensitive)
- [Write-only Arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only)
- [Ephemeral Resources](https://developer.hashicorp.com/terraform/language/block/ephemeral)
- [OpenTofu Ephemerality](https://opentofu.org/docs/language/ephemerality/)
- [OpenTofu State and Plan Encryption](https://opentofu.org/docs/language/state/encryption/)
