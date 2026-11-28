# security-no-hardcoded-secrets

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Hardcoded secrets in Terraform code get committed to version control, logged in CI outputs, and stored in state files. This creates serious security vulnerabilities.

Moving a secret out of the code is only half of the fix. Any value assigned to an ordinary resource argument is written to the state and the plan file in clear text, also when it comes from a variable or a data source and also when it is marked `sensitive`. Prefer the options that keep the secret out of state.

## Incorrect

```hcl
resource "aws_db_instance" "database" {
  identifier        = "myapp-prod-database"
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  allocated_storage = 20

  # NEVER DO THIS
  username = "dbadmin"
  password = "SuperSecret123!"
}

provider "aws" {
  region = "us-east-1"
  # NEVER DO THIS
  access_key = "AKIAIOSFODNN7EXAMPLE"
  secret_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
}
```

**Problem:** Credentials exposed in code, state file, and git history.

## Correct

**Option 1: Let the Service Manage the Secret (preferred)**

RDS creates the password, stores it in Secrets Manager and can rotate it. Terraform never sees the value, so it is not in the state.

```hcl
resource "aws_db_instance" "database" {
  identifier                  = "myapp-prod-database"
  engine                      = "postgres"
  instance_class              = "db.t3.micro"
  allocated_storage           = 20
  storage_encrypted           = true
  username                    = "dbadmin"
  manage_master_user_password = true
}

output "db_secret_arn" {
  description = "ARN of the Secrets Manager secret that holds the master password"
  value       = aws_db_instance.database.master_user_secret[0].secret_arn
}
```

**Option 2: Ephemeral Value and Write-Only Argument**

Ephemeral resources and write-only arguments (`*_wo`) are never written to the state or the plan. Write-only arguments require Terraform 1.11 or later, OpenTofu 1.11 or later, and a provider version that offers the argument. Ephemeral resources require Terraform 1.10 or later, OpenTofu 1.11 or later.

```hcl
# Generate a password that exists only during the run
ephemeral "random_password" "db" {
  length = 32
}

resource "aws_secretsmanager_secret" "db_password" {
  name = "prod/database/password"
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id                = aws_secretsmanager_secret.db_password.id
  secret_string_wo         = ephemeral.random_password.db.result
  secret_string_wo_version = 1
}

# Read the stored password back without writing it to state
ephemeral "aws_secretsmanager_secret_version" "db_password" {
  secret_id = aws_secretsmanager_secret_version.db_password.secret_id
}

resource "aws_db_instance" "database" {
  identifier          = "myapp-prod-database"
  engine              = "postgres"
  instance_class      = "db.t3.micro"
  allocated_storage   = 20
  storage_encrypted   = true
  username            = "dbadmin"
  password_wo         = ephemeral.aws_secretsmanager_secret_version.db_password.secret_string
  password_wo_version = aws_secretsmanager_secret_version.db_password.secret_string_wo_version
}
```

Terraform cannot detect a change of a write-only value. Increase the `*_wo_version` argument to send a new value. Here, raising `secret_string_wo_version` generates and stores a new password and updates the database.

**Option 3: Ephemeral Input Variable**

For a secret that is supplied from outside, for example by the CI system through `TF_VAR_db_password`. Requires Terraform 1.11 or later, OpenTofu 1.11 or later.

```hcl
variable "db_password" {
  type        = string
  description = "Database password - set via TF_VAR_db_password"
  sensitive   = true
  ephemeral   = true
}

resource "aws_db_instance" "database" {
  identifier          = "myapp-prod-database"
  engine              = "postgres"
  instance_class      = "db.t3.micro"
  allocated_storage   = 20
  storage_encrypted   = true
  username            = "dbadmin"
  password_wo         = var.db_password
  password_wo_version = 1
}
```

An ephemeral variable is not saved in a plan file. Set it for `terraform plan -out=tfplan` and again, with the same value, for `terraform apply tfplan`. Otherwise the apply fails with `No value for required variable`. In a pipeline that plans and applies in separate jobs, such as the workflows in `org-change-workflow`, pass the secret to both jobs.

**Fallback: Versions Without Write-Only Arguments**

With older Terraform or OpenTofu versions, or a resource that has no write-only argument, keep the secret out of the code and accept that it is in the state.

```hcl
variable "db_password" {
  type        = string
  description = "Database password - set via TF_VAR_db_password"
  sensitive   = true
}

resource "aws_db_instance" "database" {
  identifier        = "myapp-prod-database"
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  allocated_storage = 20
  storage_encrypted = true
  username          = "dbadmin"
  password          = var.db_password # stored in state in clear text
}
```

The same applies to a `random_password` resource and to the `aws_secretsmanager_secret_version` data source: their values are stored in the state. With this fallback the state itself is a secret, so the backend must encrypt it and restrict read access to it.

## Additional Context

- `sensitive = true` redacts a value in CLI output. It does not keep the value out of the state or the plan file.
- Treat saved plan files (`terraform plan -out`) like state: they contain the same values.
- OpenTofu can encrypt state and plan files on the client with the `encryption` block. Terraform has no equivalent and relies on encryption by the backend.
- Do not put secrets in `.tfvars` files, also not in ignored ones. Supply them through the environment or a secrets manager.
- SOPS can keep encrypted values in the repository. A value decrypted through a data source is still written to the state. Use an ephemeral resource where the provider offers one.

## References

- [Manage Sensitive Data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)
- [Write-Only Arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only)
- [OpenTofu Ephemerality](https://opentofu.org/docs/language/ephemerality/)
- [OpenTofu State and Plan Encryption](https://opentofu.org/docs/language/state/encryption/)
- [aws_db_instance: manage_master_user_password](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)
