# state-import

**Priority:** MEDIUM-HIGH  
**Category:** State Management

## Why It Matters

Most organizations have existing infrastructure created manually or by other tools. Import brings these resources under Terraform management, providing a single source of truth and preventing configuration drift.

## Incorrect

```bash
# Infrastructure exists but Terraform doesn't know about it
terraform plan
# Plan: 5 to add, 0 to change, 0 to destroy

# Terraform wants to CREATE resources that already exist!
# This will fail or create duplicates
```

## Correct

Use `import` blocks. The import is part of the plan, so it is reviewed in a pull request and applied by CI like any other change. Import blocks require Terraform 1.5 or later and work in every OpenTofu release.

### Step 1: Declare the Import and Write the Configuration

```hcl
import {
  to = aws_instance.web
  id = "i-1234567890abcdef0"
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
  subnet_id     = "subnet-abc123"

  tags = {
    Name = "production-web-server"
  }
}
```

### Step 2: Plan, Adjust, Apply

```bash
terraform plan
# Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.

# If the plan also shows changes, update the configuration to match the
# real resource and plan again. Apply when only the import is left.
terraform apply
```

After the apply the `import` block has no further effect. Remove it, or keep it as a record.

### Generating the Configuration

If the `resource` block does not exist yet, Terraform can write it. Declare only the `import` block and run:

```bash
# generated.tf must not exist yet
terraform plan -generate-config-out=generated.tf
```

Configuration generation is marked experimental. Treat the generated file as a draft: it contains literal values only, so remove arguments that repeat provider defaults, replace literals with references and variables, then plan again.

### Bulk Import with for_each (Terraform 1.7+, OpenTofu 1.7+)

```hcl
locals {
  existing_instances = {
    "web-1" = "i-0aaaaaaaaaaaaaaa1"
    "web-2" = "i-0aaaaaaaaaaaaaaa2"
    "web-3" = "i-0aaaaaaaaaaaaaaa3"
  }
}

import {
  for_each = local.existing_instances
  to       = aws_instance.web[each.key]
  id       = each.value
}

resource "aws_instance" "web" {
  for_each      = local.existing_instances
  ami           = "ami-12345678"
  instance_type = "t3.micro"
}
```

`-generate-config-out` does not work with `for_each` imports. Write the `resource` block yourself.

### Import IDs

Each resource type defines its own import ID format. It is documented in the "Import" section of the resource's provider documentation.

```hcl
import {
  to = aws_s3_bucket.data
  id = "my-bucket-name"
}

# Resource inside a module
import {
  to = module.vpc.aws_vpc.this
  id = "vpc-abc123"
}

# Composite ID: zone ID, record name, record type
import {
  to = aws_route53_record.www
  id = "Z123456_example.com_A"
}
```

### Import Strategy for Large Environments

1. Inventory the existing resources, for example with `aws ec2 describe-instances --query 'Reservations[].Instances[].InstanceId'`.
2. Write `import` blocks for them.
3. Run `terraform plan -generate-config-out=generated.tf` to draft the `resource` blocks.
4. Review and refactor the generated code until the plan shows imports only.
5. Apply.
6. Remove the `import` blocks.

Terraform 1.14 or later can do steps 1 to 3 with `terraform query`: `list` blocks in a `.tfquery.hcl` file search the provider for existing resources, and `terraform query -generate-config-out=generated.tf` writes `import` and `resource` blocks for the results. The provider must support list resources for the resource type. OpenTofu has no `query` command.

### Fallback: the import Command

`terraform import` imports one resource per invocation. It writes to the state immediately, without a plan to review, and it cannot read HCP Terraform workspace variables. Use it only where import blocks are not available.

```bash
# The resource block must already exist in the configuration
terraform import aws_instance.web i-1234567890abcdef0
terraform import module.vpc.aws_vpc.this vpc-abc123

# Quote addresses that contain brackets
terraform import 'aws_instance.web["web-1"]' i-0aaaaaaaaaaaaaaa1

# Verify
terraform state show aws_instance.web
terraform plan
```

### Handling Import Errors

```text
Error: Cannot import non-existent remote object
```

The ID does not match an existing object. Check the ID format in the provider documentation, and the account and region of the provider configuration.

```text
Error: Resource already managed by Terraform
```

The address is already in state (OpenTofu: `Resource already managed by OpenTofu`). Only the `terraform import` command reports this. An `import` block whose `to` address is already in state is skipped without an error, also when its `id` differs from the managed object. Check with `terraform state list`.

### Post-Import Checklist

- [ ] `terraform plan` shows no changes
- [ ] Generated configuration is refactored (no hardcoded IDs where references exist)
- [ ] Sensitive values are not hardcoded in the configuration
- [ ] Tags and naming conventions applied
- [ ] `import` blocks removed or kept deliberately as a record
- [ ] Team notified of newly managed resources

### Renaming or Releasing Imported Resources

Changing the address of an imported resource (a rename, `count` to `for_each`, a move into a module) plans a destroy and a create unless a `moved` block records the change. To hand a resource back to manual management without destroying it, use a `removed` block with `destroy = false`. Both are described in `resource-count-vs-foreach`.

### Preventing Accidental Destruction

```hcl
# Protect imported resources during transition
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
  # ...

  lifecycle {
    prevent_destroy = true # Remove after confirming import is correct
  }
}
```

## References

- [Import Existing Resources](https://developer.hashicorp.com/terraform/language/import)
- [Generating Configuration](https://developer.hashicorp.com/terraform/language/import/generating-configuration)
- [terraform import Command](https://developer.hashicorp.com/terraform/cli/commands/import)
- [terraform query Command](https://developer.hashicorp.com/terraform/cli/commands/query)
