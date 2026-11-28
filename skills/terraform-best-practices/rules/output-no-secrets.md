# output-no-secrets

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Outputs are printed at the end of every apply, displayed in CI/CD pipelines, stored in state, and readable by other configurations through `terraform_remote_state`. Secrets in outputs can easily leak to unauthorized parties.

`sensitive = true` on an output only redacts the value in CLI output. The value is still stored in plaintext in the state, and `terraform output -json` and `terraform output <name>` print it.

## Incorrect

```hcl
variable "client_secret" {
  type = string
  # Not marked sensitive
}

variable "db_password" {
  type = string
  # Not marked sensitive
}

output "api_credentials" {
  value = {
    client_id     = var.client_id
    client_secret = var.client_secret # Secret printed after every apply!
  }
}

output "connection_string" {
  value = "postgres://admin:${var.db_password}@${aws_db_instance.main.endpoint}/mydb"
  # Password embedded in output!
}

output "database_password" {
  value = nonsensitive(random_password.db.result)
  # nonsensitive() removes the protection and prints the password!
}
```

**Problem:** `terraform plan` rejects a root module output that contains a value it knows to be sensitive ("Output refers to sensitive values"), unless the output is marked `sensitive = true`. It cannot protect a secret that is not marked sensitive: a plain variable, a provider attribute that is not flagged as sensitive, or a value passed through `nonsensitive()`. Those values are printed by `terraform apply`, `terraform output`, and in CI logs.

## Correct

### Store Secrets in Secret Managers

Generate the secret as an ephemeral value and write it through a write-only argument. Neither the generated password nor the secret version content is stored in state. Output the location of the secret, not its value.

Requires Terraform 1.11 or later, or OpenTofu 1.11 or later, random provider 3.7 or later, and AWS provider 5.88 or later (all 6.x versions).

```hcl
# Generate password without storing it in state
ephemeral "random_password" "db" {
  length  = 32
  special = true
}

# Store in AWS Secrets Manager
resource "aws_secretsmanager_secret" "db_password" {
  name = "${var.environment}/database/password"
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id                = aws_secretsmanager_secret.db_password.id
  secret_string_wo         = ephemeral.random_password.db.result
  secret_string_wo_version = 1 # Increase to generate and store a new password
}

# Output the location, not the value
output "database_password_secret_arn" {
  description = "ARN of the Secrets Manager secret containing the database password"
  value       = aws_secretsmanager_secret.db_password.arn
}

output "database_password_secret_name" {
  description = "Name of the Secrets Manager secret containing the database password"
  value       = aws_secretsmanager_secret.db_password.name
}
```

The ephemeral resource produces a different password on every run. The provider writes it to the secret only when `secret_string_wo_version` changes.

On versions without ephemeral resources and write-only arguments, use `resource "random_password"` with the `secret_string` argument. Both store the password in the state, so the state must be encrypted and access to it restricted.

### Store in SSM Parameter Store

```hcl
ephemeral "random_password" "db" {
  length  = 32
  special = true
}

resource "aws_ssm_parameter" "db_password" {
  name             = "/${var.environment}/database/password"
  description      = "Database master password"
  type             = "SecureString"
  value_wo         = ephemeral.random_password.db.result
  value_wo_version = 1

  tags = var.tags
}

output "database_password_parameter_name" {
  description = "SSM parameter name for the database password. Retrieve it with: aws ssm get-parameter --name <name> --with-decryption"
  value       = aws_ssm_parameter.db_password.name
}
```

A `description` must be a literal string. References and interpolation such as `${aws_ssm_parameter.db_password.name}` are not allowed in it.

### Provide Instructions Instead

```hcl
output "database_credentials_info" {
  description = "Location of database credentials in SSM Parameter Store"
  value       = "Database credentials stored in SSM at /${var.environment}/database/*"
}

output "retrieve_password_command" {
  description = "AWS CLI command to retrieve the database password"
  value       = "aws ssm get-parameter --name '/${var.environment}/database/password' --with-decryption --query 'Parameter.Value' --output text"
}
```

## If You Must Output Secrets

In rare cases where secrets must be output (e.g., bootstrap scenarios), always mark as sensitive:

```hcl
output "initial_admin_password" {
  description = "Initial admin password. Change immediately after first login."
  value       = random_password.admin.result
  sensitive   = true
}
```

**Note:** Even with `sensitive = true`:
- Value is still in the state file in plaintext
- Can be retrieved with `terraform output -json`, `terraform output -raw initial_admin_password`, or `terraform output initial_admin_password`
- Any configuration that reads this state with `terraform_remote_state` can read it
- Better to avoid entirely

## Root Modules vs Reusable Modules

- **Root modules (components):** Never output secrets
- **Reusable modules:** May output secrets if needed for composition. Mark the output `ephemeral = true` when the value is ephemeral, otherwise `sensitive = true`

An ephemeral output passes a secret from a child module to its caller without storing it in state. Ephemeral outputs require Terraform 1.10 or later, or OpenTofu 1.11 or later, and are only allowed in child modules, not in root modules.

```hcl
# In a reusable module (modules/database)
ephemeral "random_password" "this" {
  length = 32
}

output "generated_password" {
  description = "Generated password for use by parent module"
  value       = ephemeral.random_password.this.result
  sensitive   = true
  ephemeral   = true
}
```

```hcl
# In root module - store instead of output
module "database" {
  source = "./modules/database"
}

resource "aws_ssm_parameter" "password" {
  name             = "/app/password"
  type             = "SecureString"
  value_wo         = module.database.generated_password
  value_wo_version = 1
}
```

A module output that is `sensitive = true` but not ephemeral is redacted in CLI output and still stored in the state of every root module that uses it in a resource argument.

## References

- [Output Block: sensitive](https://developer.hashicorp.com/terraform/language/block/output#sensitive)
- [Output Block: ephemeral](https://developer.hashicorp.com/terraform/language/block/output#ephemeral)
- [Write-only Arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only)
- [OpenTofu Ephemerality](https://opentofu.org/docs/language/ephemerality/)
- [AWS Secrets Manager](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret)
- [AWS SSM Parameter Store](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_parameter)
