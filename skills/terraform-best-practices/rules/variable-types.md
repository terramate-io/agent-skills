# variable-types

**Priority:** MEDIUM  
**Category:** Variable & Output Patterns

## Why It Matters

Explicit type constraints make `terraform validate` and `terraform plan` reject wrong values at the variable, provide documentation, and enable better IDE support. Using `any` or omitting types loses these benefits and makes modules harder to use correctly.

## Incorrect

```hcl
# No type - accepts anything
variable "instance_count" {}

# Using 'any' when specific type is known
variable "tags" {
  type = any
}

# Overly permissive
variable "port" {
  type = any
}
```

**Problem:** Without a type constraint, Terraform accepts any value for the variable. A wrong value fails later, in an expression or a provider argument far from the variable, or is converted silently.

## Correct

```hcl
# Explicit primitive types
variable "instance_count" {
  type        = number
  description = "Number of instances to create"
}

variable "environment" {
  type        = string
  description = "Deployment environment"
}

variable "enable_monitoring" {
  type        = bool
  description = "Enable CloudWatch monitoring"
  default     = true
}

# Explicit collection types
variable "tags" {
  type        = map(string)
  description = "Resource tags"
  default     = {}
}

variable "subnet_ids" {
  type        = list(string)
  description = "List of subnet IDs"
}

variable "availability_zones" {
  type        = set(string)
  description = "Set of availability zones"
}
```

## Complex Types with Objects

The `optional()` modifier with a default value requires Terraform 1.3 or later and is available in all OpenTofu versions.

```hcl
# Object with required fields
variable "database_config" {
  type = object({
    engine         = string
    engine_version = string
    instance_class = string
    storage_gb     = number
  })
  description = "Database configuration"
}

# Object with optional fields and defaults
variable "scaling_config" {
  type = object({
    min_size         = optional(number, 1)
    max_size         = optional(number, 10)
    desired_capacity = optional(number, 2)
    cooldown         = optional(number, 300)
  })
  description = "Auto-scaling configuration"
  default     = {}
}
```

Attributes the caller omits get the `optional()` default. With `default = {}` the caller can omit the whole variable and every attribute takes its default.

## Use Positive Variable Names

Avoid double negatives by using positive names:

```hcl
# Incorrect - double negative when set to false
variable "disable_encryption" {
  type    = bool
  default = false  # !disable = enable... confusing
}

# Correct - clear intent
variable "encryption_enabled" {
  type        = bool
  description = "Enable encryption at rest"
  default     = true
}

# Incorrect
variable "no_public_ip" {
  type = bool
}

# Correct
variable "associate_public_ip" {
  type        = bool
  description = "Associate a public IP address"
  default     = false
}
```

## Use `nullable = false` Where Appropriate

`nullable` requires Terraform 1.1 or later and is available in all OpenTofu versions. The default is `nullable = true`: a caller can pass `null` explicitly, and the variable is then `null` even if it has a default. With `nullable = false`, an explicit `null` falls back to the default, and is an error if the variable has no default.

```hcl
# Prevent null values for collections
variable "subnet_cidrs" {
  type        = list(string)
  description = "List of subnet CIDR blocks"
  default     = []
  nullable    = false
}

variable "tags" {
  type        = map(string)
  description = "Resource tags"
  default     = {}
  nullable    = false
}

# Required string: passing null is an error
variable "environment" {
  type        = string
  nullable    = false
  description = "Deployment environment (required)"
}
```

## When to Use `any`

Reserve `type = any` for exceptional cases:

```hcl
# Acceptable: highly variable structure from external source
variable "datadog_monitor_config" {
  type        = any
  description = "Monitor configuration matching Datadog API schema"
}

# Acceptable: pass-through to dynamic resource
variable "container_definitions" {
  type        = any
  description = "ECS container definitions JSON"
}
```

## References

- [Type Constraints](https://developer.hashicorp.com/terraform/language/expressions/type-constraints)
- [Optional Object Type Attributes](https://developer.hashicorp.com/terraform/language/expressions/type-constraints#optional-object-type-attributes)
- [Variable Block: type](https://developer.hashicorp.com/terraform/language/block/variable#type)
- [Variable Block: nullable](https://developer.hashicorp.com/terraform/language/block/variable#nullable)
