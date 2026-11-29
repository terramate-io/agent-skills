# output-descriptions

**Priority:** MEDIUM  
**Category:** Variable & Output Patterns

## Why It Matters

Output descriptions document what data is available from a module and how to use it. They appear in generated documentation and help users understand module interfaces. Descriptions must be literal strings; references and interpolation are not allowed.

## Incorrect

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_ids" {
  value = aws_subnet.private[*].id
}

output "endpoint" {
  value = aws_db_instance.main.endpoint
}
```

**Problem:** Users must read source code to understand what each output provides.

## Correct

```hcl
# Argument order from the Terraform style guide: description, value, sensitive.
# The guide also lists an output `type` first. OpenTofu 1.13 rejects that argument,
# so leave it out of code that both tools read.
output "vpc_id" {
  description = "The ID of the VPC"
  value       = aws_vpc.main.id
}

output "subnet_ids" {
  description = "List of private subnet IDs"
  value       = [for subnet in aws_subnet.private : subnet.id]
}

output "endpoint" {
  description = "The connection endpoint in address:port format"
  value       = aws_db_instance.main.endpoint
}
```

## Use Symmetrical Names

Name outputs after the attribute they expose, and use one convention per module:

- A module that manages several resources uses `<resource>_<attribute>`, for example `user_arn` and `role_arn`.
- A module that wraps a single resource can use the bare attribute name, for example `arn` and `name`.

```hcl
# Good - <resource>_<attribute>, using the attribute names of aws_iam_user
output "user_arn" {
  description = "The ARN of the IAM user"
  value       = aws_iam_user.this.arn
}

output "user_name" {
  description = "The name of the IAM user"
  value       = aws_iam_user.this.name
}

output "user_unique_id" {
  description = "The unique ID assigned by AWS"
  value       = aws_iam_user.this.unique_id
}
```

```hcl
# Bad - mixes conventions and renames attributes
output "arn" { # Bare attribute name next to prefixed outputs
  value = aws_iam_user.this.arn
}

output "username" { # Doesn't match the 'name' attribute
  value = aws_iam_user.this.name
}

output "user_id" { # Doesn't match the 'unique_id' attribute
  value = aws_iam_user.this.unique_id
}
```

## Export Full Resource Objects

A module can export an entire resource alongside specific attributes, so callers can reach attributes the module author did not anticipate:

```hcl
# Specific commonly-used outputs
output "instance_id" {
  description = "The ID of the EC2 instance"
  value       = aws_instance.web.id
}

output "instance_public_ip" {
  description = "The public IP address of the instance"
  value       = aws_instance.web.public_ip
}

# Full resource for advanced use cases
output "instance" {
  description = "All attributes of the EC2 instance. See https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance#attribute-reference"
  value       = aws_instance.web
}
```

Use this sparingly:

- Every attribute of the provider schema becomes part of the module interface. A provider upgrade that renames or removes an attribute breaks callers of the module, and deprecated attributes of the resource produce "Deprecated value used" warnings for the output (OpenTofu: "Value derived from a deprecated source").
- If the resource has sensitive attributes, for example `aws_db_instance` (`password`) or `random_password` (`result`), `terraform plan` rejects the output in a root module with "Output refers to sensitive values" unless the output is marked `sensitive = true`. In a child module no error is raised and the sensitive attributes stay marked sensitive for the caller.
- The object is written to the state of every configuration that outputs it. Do not export resources that hold secrets (see `output-no-secrets`).

## Document Complex Outputs

```hcl
output "load_balancer" {
  description = <<-EOT
    Load balancer attributes:
    - arn: ARN of the load balancer
    - dns_name: DNS name for the load balancer
    - zone_id: Route 53 zone ID for alias records
  EOT
  value = {
    arn      = aws_lb.main.arn
    dns_name = aws_lb.main.dns_name
    zone_id  = aws_lb.main.zone_id
  }
}

output "subnets" {
  description = "Map of subnet objects keyed by subnet name"
  value = {
    for k, v in aws_subnet.this : k => {
      id         = v.id
      arn        = v.arn
      cidr_block = v.cidr_block
    }
  }
}
```

## Use Snake Case

```hcl
# Correct - snake_case
output "security_group_id" {
  description = "The ID of the security group"
  value       = aws_security_group.main.id
}

# Incorrect - other conventions
output "securityGroupId" { # camelCase
  value = aws_security_group.main.id
}

output "SecurityGroupID" { # PascalCase
  value = aws_security_group.main.id
}
```

## References

- [Output Block: description](https://developer.hashicorp.com/terraform/language/block/output#description)
- [Terraform Style Guide](https://developer.hashicorp.com/terraform/language/style)
