# resource-naming

**Priority:** MEDIUM-HIGH  
**Category:** Resource Organization

## Why It Matters

Consistent naming conventions improve readability, make resources easier to find, and help with cost allocation and compliance. Establish naming patterns early and enforce them across your infrastructure.

## Incorrect

```hcl
resource "aws_instance" "my_server" {
  # ...
}

resource "aws_instance" "WebServer1" {
  # ...
}

resource "aws_s3_bucket" "Data_Bucket" {
  bucket = "mycompany-stuff"
}

resource "aws_lambda_function" "func" {
  function_name = "DoTheThing"
}
```

**Problems:**
- Inconsistent casing (snake_case, PascalCase, mixed)
- Generic names don't convey purpose
- Cloud resource names (`mycompany-stuff`, `DoTheThing`) follow no pattern

## Correct

```hcl
# Terraform resource names: snake_case, descriptive, without the resource type
resource "aws_instance" "web_server" {
  # ...

  tags = {
    Name = "myapp-prod-web-server-001" # Cloud name: project-environment-purpose-instance
  }
}

resource "aws_s3_bucket" "application_data" {
  bucket = "myapp-prod-application-data-us-east-1" # project-environment-purpose-region
}

resource "aws_lambda_function" "order_processor" {
  function_name = "myapp-prod-order-processor"
  # ...
}

resource "aws_security_group" "web_server" {
  name        = "myapp-prod-web-server"
  description = "Security group for production web servers"
}
```

Do not repeat the resource type in the Terraform name (`web_server`, not `web_server_sg`): the resource address `aws_security_group.web_server` already contains it.

## Recommended Naming Pattern

```text
{project}-{environment}-{purpose}-{region}-{instance}
```

| Component | Examples | Required |
|-----------|----------|----------|
| project | myapp, billing | Yes |
| environment | prod, staging, dev | Yes |
| purpose | web, api, db, cache | Yes |
| region | use1, usw2, euw1 | Situational |
| instance | 001, blue, primary | Situational |

The other rules of this skill use the same prefix, `"${var.project}-${var.environment}"`. For names that must be globally unique, such as S3 bucket names, put an organization prefix in front (`acme-myapp-prod-logs-us-east-1`).

## Terraform Resource Names

```hcl
# Use snake_case for Terraform names
resource "aws_vpc" "main" {
  # Simple name for a single VPC
  # ...
}

resource "aws_vpc" "application" {
  # Descriptive purpose
  # ...
}

resource "aws_subnet" "public_a" {
  # Include zone/purpose
  # ...
}

resource "aws_subnet" "private_database" {
  # ...
}
```

Avoid these names:

| Name | Problem |
|------|---------|
| `aws_vpc.VPC` | Repeats the resource type, not snake_case |
| `aws_subnet.subnet1` | Repeats the resource type, does not describe the purpose |
| `aws_security_group.web_server_sg` | Repeats the resource type as a suffix |

## Using Locals for Consistency

```hcl
locals {
  name_prefix = "${var.project}-${var.environment}"

  common_tags = {
    Environment = var.environment
    Project     = var.project
    ManagedBy   = "terraform"
  }
}

resource "aws_instance" "web" {
  # ...

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-web-server"
  })
}

resource "aws_s3_bucket" "logs" {
  bucket = "${local.name_prefix}-logs-${data.aws_region.current.region}"
  tags   = local.common_tags
}
```

`data.aws_region.current.region` requires AWS provider 6.0 or later; the `name` attribute it replaces is deprecated. For tags that apply to every resource, prefer the provider `default_tags` block described in `resource-tagging`.

## References

- [Tagging AWS Resources](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html)
- [Terraform Style Guide](https://developer.hashicorp.com/terraform/language/style)
