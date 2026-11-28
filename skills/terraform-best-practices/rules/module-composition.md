# module-composition

**Priority:** HIGH  
**Category:** Module Design

## Why It Matters

Composable modules can be combined like building blocks to create complex infrastructure. This enables reuse, reduces duplication, and makes infrastructure easier to understand and maintain.

## Incorrect

```hcl
# monolithic module that does everything
module "infrastructure" {
  source = "./modules/infrastructure"

  # VPC settings
  vpc_cidr = "10.0.0.0/16"

  # EKS settings
  cluster_name = "prod"
  node_count   = 3

  # RDS settings
  db_name           = "myapp"
  db_instance_class = "db.t3.medium"

  # ElastiCache settings
  cache_node_type = "cache.t3.micro"

  # ... 50 more variables
}
```

**Problems:**
- Cannot use VPC without also creating EKS, RDS, etc.
- Changes to any component affect the entire module
- Testing requires provisioning everything
- Difficult to understand and maintain

## Correct

### Design Modules with Clear Outputs

Each module should expose outputs that other modules can consume:

```hcl
# Networking module exposes IDs for composition
output "vpc_id" {
  description = "VPC ID for use by other modules"
  value       = aws_vpc.main.id
}

output "public_subnet_ids" {
  description = "Public subnet IDs"
  value       = [for s in aws_subnet.public : s.id]
}

output "private_subnet_ids" {
  description = "Private subnet IDs"
  value       = [for s in aws_subnet.private : s.id]
}
```

### Compose Modules via Outputs

```hcl
# Root module wires modules together via outputs
module "networking" {
  source = "./modules/networking"

  vpc_cidr           = "10.0.0.0/16"
  availability_zones = var.availability_zones
}

module "eks" {
  source = "./modules/eks"

  cluster_name = "${var.project}-${var.environment}"
  vpc_id       = module.networking.vpc_id # Output → Input
  subnet_ids   = module.networking.private_subnet_ids
}

module "database" {
  source = "./modules/rds"

  identifier = "${var.project}-${var.environment}"
  vpc_id     = module.networking.vpc_id
  subnet_ids = module.networking.private_subnet_ids

  # Cross-module reference
  allowed_security_groups = [module.eks.node_security_group_id]
}
```

### Use Shared Data via Locals

```hcl
locals {
  common_tags = {
    Environment = var.environment
    Project     = var.project
  }
}

module "vpc" {
  source = "./modules/vpc"
  tags   = local.common_tags
}

module "eks" {
  source = "./modules/eks"
  tags   = local.common_tags
}
```

### Optional Components with count

```hcl
module "monitoring" {
  source = "./modules/monitoring"
  count  = var.enable_monitoring ? 1 : 0

  vpc_id = module.vpc.vpc_id
}
```

## Additional Context

### Module Interface Design

Keep interfaces minimal: expose what callers need and hide implementation details.

```hcl
# Focused interface with sensible defaults
module "s3_bucket" {
  source = "./modules/s3"

  name       = "my-bucket"
  versioning = true
}
```

Avoid a module that passes every argument of the underlying resources through as a variable (lifecycle rules, CORS rules, replication configuration and so on). Such a module adds no abstraction over the resources it wraps.

## References

- [Module Composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition)
- [Module Structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
