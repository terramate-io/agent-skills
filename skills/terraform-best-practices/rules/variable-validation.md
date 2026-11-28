# variable-validation

**Priority:** MEDIUM  
**Category:** Variable & Output Patterns

## Why It Matters

Validation rules catch configuration errors during `terraform plan`, before Terraform attempts to create resources. This prevents failed deployments and provides clear error messages.

## Incorrect

```hcl
variable "environment" {
  type = string
  # No validation - any string accepted
}

variable "instance_type" {
  type = string
}

variable "cidr_block" {
  type = string
}

# Errors only discovered during apply when AWS rejects values
```

## Correct

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "instance_type" {
  type        = string
  description = "EC2 instance type"

  # Checks the shape only (family.size). Whether the type exists in the
  # region is checked by the AWS API, not by this rule.
  validation {
    condition     = can(regex("^[a-z][a-z0-9-]*\\.[a-z0-9-]+$", var.instance_type))
    error_message = "Instance type must have the form <family>.<size>, for example t3.micro or m7i-flex.large."
  }
}

variable "cidr_block" {
  type        = string
  description = "IPv4 CIDR block for the VPC"

  # cidrnetmask() only accepts IPv4, so this also rejects IPv6 CIDR blocks
  validation {
    condition     = can(cidrnetmask(var.cidr_block))
    error_message = "Must be a valid IPv4 CIDR block, for example 10.0.0.0/16."
  }

  # try() returns false instead of failing when the value has no numeric prefix length
  validation {
    condition     = try(tonumber(split("/", var.cidr_block)[1]) >= 16 && tonumber(split("/", var.cidr_block)[1]) <= 28, false)
    error_message = "CIDR prefix length must be between /16 and /28."
  }
}
```

A `condition` must evaluate to `true` or `false` for every input. If the expression itself fails, for example by indexing a list element that does not exist, Terraform reports an "Invalid index" error instead of the `error_message`. Wrap expressions that can fail in `can()` or `try()`.

## Common Validation Patterns

### String Length

```hcl
variable "bucket_name" {
  type        = string
  description = "Name of the S3 bucket"

  validation {
    condition     = length(var.bucket_name) >= 3 && length(var.bucket_name) <= 63
    error_message = "Bucket name must be between 3 and 63 characters."
  }
}
```

### Numeric Ranges

```hcl
variable "port" {
  type        = number
  description = "Port the application listens on"

  validation {
    condition     = var.port >= 1 && var.port <= 65535
    error_message = "Port must be between 1 and 65535."
  }
}

variable "instance_count" {
  type        = number
  description = "Number of instances to create"

  validation {
    condition     = var.instance_count > 0 && var.instance_count <= 10
    error_message = "Instance count must be between 1 and 10."
  }
}
```

### List Validation

```hcl
variable "availability_zones" {
  type        = list(string)
  description = "Availability zones to deploy into"

  validation {
    condition     = length(var.availability_zones) >= 2
    error_message = "At least 2 availability zones required for high availability."
  }
}
```

### Map Validation

```hcl
variable "tags" {
  type        = map(string)
  description = "Tags to apply to all resources"

  validation {
    condition     = contains(keys(var.tags), "Environment")
    error_message = "Tags must include 'Environment' key."
  }
}
```

### Multiple Validations

```hcl
variable "db_name" {
  type        = string
  description = "Name of the database"

  validation {
    condition     = length(var.db_name) >= 1 && length(var.db_name) <= 63
    error_message = "Database name must be 1-63 characters."
  }

  validation {
    condition     = can(regex("^[a-zA-Z][a-zA-Z0-9_]*$", var.db_name))
    error_message = "Database name must start with a letter and contain only alphanumeric characters and underscores."
  }
}
```

### Cross-Variable Validation

A `condition` can refer to other input variables, and to locals and data sources. This requires Terraform 1.9 or later, or OpenTofu 1.9 or later. On earlier versions a condition can only refer to the variable it belongs to.

```hcl
variable "min_size" {
  type        = number
  description = "Minimum number of instances"
}

variable "max_size" {
  type        = number
  description = "Maximum number of instances"

  validation {
    condition     = var.max_size >= var.min_size
    error_message = "max_size must be greater than or equal to min_size."
  }
}
```

## References

- [Variable Block: validation](https://developer.hashicorp.com/terraform/language/block/variable#validation)
- [Validate Your Configuration](https://developer.hashicorp.com/terraform/language/validate)
