# language-dynamic-blocks

**Priority:** MEDIUM  
**Category:** Language Best Practices

## Why It Matters

A `dynamic` block generates nested blocks from a collection. It is the way to let the caller of a reusable module decide how many nested blocks a resource gets. It also hides what the resource looks like, so the Terraform documentation limits its use: "Overuse of dynamic blocks can make configuration hard to read and maintain, so we recommend using them only when you need to hide details in order to build a clean user interface for a re-usable module. Always write nested blocks out literally where possible."

Many repeatable nested blocks also exist as a standalone resource, for example `aws_vpc_security_group_ingress_rule` for security group rules. A standalone resource with `for_each` gives every element its own address in the plan and in state, and is the better choice where it exists.

## Incorrect

```hcl
locals {
  ingress_rules = [
    { port = 80, cidr = "0.0.0.0/0" },
    { port = 443, cidr = "0.0.0.0/0" },
  ]
}

resource "aws_security_group" "web" {
  name   = "web-sg"
  vpc_id = var.vpc_id

  # A dynamic block over a fixed list: two rules hidden behind an indirection
  dynamic "ingress" {
    for_each = local.ingress_rules
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = [ingress.value.cidr]
    }
  }
}
```

**Problems:**
- The rules never vary, so the dynamic block adds indirection without adding flexibility
- The AWS provider documentation says to avoid inline `ingress` and `egress` blocks and to use `aws_vpc_security_group_ingress_rule` and `aws_vpc_security_group_egress_rule` with one CIDR block per rule
- Inline rules have no address of their own, so a change to one rule shows up as a change to the whole security group

## Correct

### Fixed Configuration: Write It Out

```hcl
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Web server security group"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  description       = "HTTP"
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_ingress_rule" "https" {
  security_group_id = aws_security_group.web.id
  description       = "HTTPS"
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.web.id
  description       = "All outbound traffic"
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}
```

Trivy reports the egress rule as AWS-0104 (CRITICAL, unrestricted egress). Restrict the destination, or list `AWS-0104` in `.trivyignore` with the reason (see `test-policy-as-code`).

### Variable Number of Rules: `for_each` on the Standalone Resource

```hcl
variable "ingress_rules" {
  type = map(object({
    description = string
    cidr_ipv4   = string
    port        = number
  }))
  description = "Ingress rules keyed by a stable name. One CIDR block per rule."
  default = {
    http = {
      description = "HTTP"
      cidr_ipv4   = "0.0.0.0/0"
      port        = 80
    }
    https = {
      description = "HTTPS"
      cidr_ipv4   = "0.0.0.0/0"
      port        = 443
    }
  }
}

resource "aws_vpc_security_group_ingress_rule" "web" {
  for_each = var.ingress_rules

  security_group_id = aws_security_group.web.id
  description       = each.value.description
  cidr_ipv4         = each.value.cidr_ipv4
  from_port         = each.value.port
  to_port           = each.value.port
  ip_protocol       = "tcp"
}
```

### Variable Number of Nested Blocks in a Reusable Module: `dynamic`

Use a `dynamic` block when the nested block has no standalone resource and the caller of the module decides how many there are. The `tag` blocks of `aws_autoscaling_group` are the second accepted case, also in a root module: iterate the map of common tags (see "Iterating Over a Map" below and `language-locals`).

```hcl
variable "data_volumes" {
  type = list(object({
    device_name = string
    size_gb     = number
  }))
  description = "Additional EBS volumes to attach to each instance."
  default     = []
}

resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = var.ami_id
  instance_type = var.instance_type

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  dynamic "block_device_mappings" {
    for_each = var.data_volumes
    content {
      device_name = block_device_mappings.value.device_name

      ebs {
        volume_size = block_device_mappings.value.size_gb
        volume_type = "gp3"
        encrypted   = true
      }
    }
  }
}
```

## Additional Context

### Iterating Over a Map

Inside `content`, the iterator object is named after the block type. It has a `key` (map key or list index) and a `value`. Set the `iterator` argument to use a different name, which helps when dynamic blocks are nested.

```hcl
variable "tags" {
  type        = map(string)
  description = "Tags to set on the Auto Scaling group and its instances."
  default     = {}
}

resource "aws_autoscaling_group" "app" {
  name_prefix         = "app-"
  min_size            = 1
  max_size            = 3
  vpc_zone_identifier = var.subnet_ids

  launch_template {
    id      = aws_launch_template.app.id
    version = aws_launch_template.app.latest_version
  }

  # The provider's default_tags do not apply to Auto Scaling group tag blocks
  dynamic "tag" {
    for_each = var.tags
    content {
      key                 = tag.key
      value               = tag.value
      propagate_at_launch = true
    }
  }
}
```

The TFLint rule `aws_resource_missing_tags` expands a `dynamic "tag"` block only if it knows the value of `for_each`. The `resource-tagging` rule describes when it reports such an Auto Scaling group.

### Optional Single Block

A nested block that appears zero or one time can be driven by a variable that defaults to `null`. The splat expression `var.x[*]` returns an empty list for `null` and a one-element list otherwise.

```hcl
variable "point_in_time_restore" {
  type = object({
    source_db_instance_identifier = string
    restore_time                  = string
  })
  description = "Restore the instance from another instance at a point in time. Null creates an empty instance."
  default     = null
}

resource "aws_db_instance" "main" {
  identifier     = "mydb"
  instance_class = "db.t4g.micro"
  # ...

  dynamic "restore_to_point_in_time" {
    for_each = var.point_in_time_restore[*]
    content {
      source_db_instance_identifier = restore_to_point_in_time.value.source_db_instance_identifier
      restore_time                  = restore_to_point_in_time.value.restore_time
    }
  }
}
```

### Required Blocks Cannot Be Made Optional

A `dynamic` block that produces zero blocks fails when the resource requires at least one. `aws_s3_bucket_server_side_encryption_configuration` requires a `rule` block, so an empty `for_each` ends in the error `At least 1 "rule" blocks are required`. Make the whole resource conditional instead.

```hcl
variable "kms_key_id" {
  type        = string
  description = "KMS key for bucket encryption. Null keeps the S3 default (SSE-S3)."
  default     = null
}

resource "aws_s3_bucket_server_side_encryption_configuration" "main" {
  count  = var.kms_key_id != null ? 1 : 0
  bucket = aws_s3_bucket.main.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = var.kms_key_id
    }
  }
}
```

### Limits

- A `dynamic` block can only generate nested blocks that belong to the resource type, data source, provider or provisioner being configured. It cannot generate meta-argument blocks such as `lifecycle` and `provisioner`.
- If most arguments and nested blocks of a resource are passed through from one input variable, the module adds no abstraction. Let the caller use the resource directly.

## References

- [Dynamic Blocks](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks)
- [for_each Meta-Argument](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)
- [Splat Expressions](https://developer.hashicorp.com/terraform/language/expressions/splat)
- [aws_security_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group)
- [aws_vpc_security_group_ingress_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_security_group_ingress_rule)
