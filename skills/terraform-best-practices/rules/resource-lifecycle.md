# resource-lifecycle

**Priority:** MEDIUM  
**Category:** Resource Organization

## Why It Matters

Lifecycle blocks control how Terraform creates, updates, and destroys resources. Used correctly they block plans that would destroy critical resources, create a replacement before the old object is removed, and handle attributes that are changed outside Terraform.

## Incorrect

```hcl
# No lifecycle rules - risky for critical resources
resource "aws_db_instance" "production" {
  identifier     = "production-db"
  engine         = "postgres"
  instance_class = "db.r5.large"
  # Can be accidentally destroyed with terraform destroy!
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  # Default: destroy then create = downtime
}
```

## Correct

```hcl
resource "aws_db_instance" "production" {
  identifier        = "production-db"
  engine            = "postgres"
  instance_class    = "db.r5.large"
  storage_encrypted = true
  # ...

  deletion_protection = true # Enforced by AWS, also outside Terraform

  lifecycle {
    prevent_destroy = true # Terraform rejects any plan that destroys this resource
  }
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true # Replacement exists before the old instance is destroyed
  }
}
```

## Lifecycle Arguments

| Argument | Purpose |
|----------|---------|
| `create_before_destroy` | Create replacement before destroying original |
| `prevent_destroy` | Reject plans that destroy the resource while the argument is in the configuration |
| `ignore_changes` | Ignore changes to specific attributes |
| `replace_triggered_by` | Force replacement when another managed resource changes |
| `precondition` / `postcondition` | Check assumptions before and guarantees after a resource is planned or applied |

## create_before_destroy

### Problem

```hcl
# Default behavior: destroy then create
# Causes downtime when replacing resources

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
}

# When AMI changes:
# 1. Destroy old instance (downtime starts)
# 2. Create new instance (downtime ends)
```

### Solution

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}

# When AMI changes:
# 1. Create new instance
# 2. Update resources that reference it (target group attachment, DNS record)
# 3. Destroy old instance
```

`create_before_destroy` only changes the order of operations. It avoids downtime only if traffic is moved to the replacement, for example by a load balancer or a DNS record. Because both objects exist at the same time, a resource with a fixed unique name cannot be replaced this way: use `name_prefix` or another generated name.

### Common Use Cases

```hcl
# Security groups (referenced by instances)
resource "aws_security_group" "web" {
  name_prefix = "web-"
  # ...

  lifecycle {
    create_before_destroy = true
  }
}

# IAM roles (referenced by services)
resource "aws_iam_role" "app" {
  name_prefix        = "app-role-"
  assume_role_policy = data.aws_iam_policy_document.assume_role.json

  lifecycle {
    create_before_destroy = true
  }
}

# Launch templates (referenced by ASGs)
resource "aws_launch_template" "web" {
  name_prefix = "web-lt-"
  # ...

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

## prevent_destroy

### Protect Critical Resources

```hcl
# Prevent accidental deletion of production database
resource "aws_db_instance" "production" {
  identifier        = "production-db"
  engine            = "postgres"
  instance_class    = "db.r5.large"
  storage_encrypted = true
  # ...

  deletion_protection = true

  lifecycle {
    prevent_destroy = true
  }
}

# Prevent deletion of state bucket
resource "aws_s3_bucket" "terraform_state" {
  bucket = "my-terraform-state"

  lifecycle {
    prevent_destroy = true
  }
}

# Prevent deletion of encryption keys
resource "aws_kms_key" "main" {
  description = "Main encryption key"

  lifecycle {
    prevent_destroy = true
  }
}
```

### terraform destroy Behavior

```bash
# With prevent_destroy = true
terraform destroy
```

```text
Error: Instance cannot be destroyed

Resource aws_db_instance.production has lifecycle.prevent_destroy set, but the plan
calls for this resource to be destroyed. To avoid this error and continue
with the plan, either disable lifecycle.prevent_destroy or reduce the scope
of the plan using the -target option.
```

OpenTofu titles the error `Resource instance cannot be destroyed` and suggests `-exclude` instead of `-target`. The same error stops a plan that replaces the resource, because a replacement destroys the old object.

### Limits of prevent_destroy

`prevent_destroy` only works while the resource block is in the configuration. If the whole `resource` block is removed, Terraform plans to destroy the object and reports no error. To take an object out of the configuration without destroying it, use a `removed` block with `destroy = false`; to rename or move it, use a `moved` block (see `resource-count-vs-foreach`). It also does not stop deletion outside Terraform, for example in the AWS console.

Combine it with protection that the provider enforces, such as `deletion_protection = true` on `aws_db_instance`, and review every plan for unexpected `destroy` actions.

In Terraform, `prevent_destroy` must be a literal `true` or `false`; an expression such as `var.environment == "prod"` fails with "Variables not allowed". OpenTofu 1.12 and later accepts expressions that refer to other values in the same module, such as input variables.

## ignore_changes

### Ignore External Modifications

```hcl
# Ignore tags managed by external automation
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }

  lifecycle {
    ignore_changes = [
      tags["LastBackup"],     # Updated by backup system
      tags["CostAllocation"], # Updated by cost tool
    ]
  }
}

# Ignore ASG desired capacity (managed by auto-scaling)
resource "aws_autoscaling_group" "web" {
  name             = "web-asg"
  min_size         = 2
  max_size         = 10
  desired_capacity = 2 # Initial value
  # ...

  lifecycle {
    ignore_changes = [desired_capacity]
  }
}
```

### Ignore All Changes

```hcl
# Terraform creates and destroys the resource but never updates it
resource "aws_instance" "legacy" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  lifecycle {
    ignore_changes = all
  }
}
```

### Common ignore_changes Patterns

```hcl
# EKS cluster version (upgraded via console/CLI)
resource "aws_eks_cluster" "main" {
  name    = "main"
  version = var.initial_kubernetes_version
  # ...

  lifecycle {
    ignore_changes = [version]
  }
}

# Lambda function code (deployed separately)
resource "aws_lambda_function" "app" {
  function_name = "app"
  filename      = "placeholder.zip"
  # ...

  lifecycle {
    ignore_changes = [
      filename,
      source_code_hash,
    ]
  }
}
```

Do not combine a placeholder `password` with `ignore_changes = [password]` to hand a database password over to another system. The placeholder is in the code and in the state. Let RDS manage the password instead:

```hcl
resource "aws_db_instance" "main" {
  identifier        = "main"
  storage_encrypted = true
  # ...

  manage_master_user_password = true
}
```

## replace_triggered_by

`replace_triggered_by` accepts only managed resources, resource instances, or their attributes. Terraform replaces the resource when any of the referenced items is planned for an update or a replacement (OpenTofu before 1.12: update only).

### Force Replacement on Dependency Change

```hcl
# Replace the scaling target whenever the ECS service is replaced
resource "aws_appautoscaling_target" "ecs" {
  max_capacity       = 4
  min_capacity       = 1
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.app.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"

  lifecycle {
    replace_triggered_by = [
      aws_ecs_service.app.id
    ]
  }
}
```

### Replace on a Value That Is Not a Resource

Module outputs, variables, and locals are not valid in `replace_triggered_by`. Wrap the value in the built-in `terraform_data` resource and reference that resource. `terraform_data` requires Terraform 1.4 or later and is available in all OpenTofu versions; it replaces `null_resource` for this purpose and needs no provider.

```hcl
resource "terraform_data" "config_revision" {
  input = module.app_config.revision
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    replace_triggered_by = [
      terraform_data.config_revision
    ]
  }
}
```

Use a provider argument when one exists. For example, `user_data_replace_on_change = true` on `aws_instance` replaces the instance when user data changes, without a trigger resource.

## Combining Lifecycle Rules

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }

  lifecycle {
    create_before_destroy = true

    ignore_changes = [
      tags["LastBackup"],
    ]

    replace_triggered_by = [
      terraform_data.config_revision
    ]
  }
}
```

Do not combine `prevent_destroy = true` with `replace_triggered_by` or `create_before_destroy` on the same resource: `prevent_destroy` rejects every replacement, so the other arguments never take effect.

## Preconditions and Postconditions

`precondition` and `postcondition` blocks require Terraform 1.2 or later and are available in all OpenTofu versions.

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = var.environment != "prod" || var.instance_type != "t3.micro"
      error_message = "Production instances must be larger than t3.micro."
    }

    postcondition {
      condition     = self.public_dns != ""
      error_message = "Instance must have a public DNS hostname."
    }
  }
}
```

## References

- [Lifecycle Meta-Argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [Preconditions and Postconditions](https://developer.hashicorp.com/terraform/language/validate)
- [terraform_data Resource](https://developer.hashicorp.com/terraform/language/resources/terraform-data)
- [OpenTofu Resource Behavior](https://opentofu.org/docs/language/resources/behavior/)
