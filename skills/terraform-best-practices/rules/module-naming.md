# module-naming

**Priority:** HIGH  
**Category:** Module Design

## Why It Matters

Consistent naming conventions make modules discoverable, indicate their purpose, and follow community standards. Well-named modules are easier to find, understand, and reuse.

## Incorrect

```hcl
# Inconsistent naming patterns
module "vpc" {
  source = "./modules/vpc-module"
}

module "s3" {
  source = "./modules/storage"
}

module "db" {
  source = "./modules/database-module"
}

# Or worse - no clear pattern
module "infra1" {
  source = "./modules/module1"
}
```

**Problem:** Inconsistent naming makes modules hard to discover and understand. The names do not say what the modules manage.

## Correct

### Module Repositories

A module that lives in its own repository is named:

```text
terraform-<PROVIDER>-<NAME>
```

The Terraform Registry requires this three-part name for published modules. `<NAME>` can contain further hyphens. Use the same convention for private module repositories.

**Examples:**
- `terraform-aws-vpc` - AWS VPC module
- `terraform-aws-eks` - AWS EKS cluster module
- `terraform-aws-rds` - AWS RDS database module
- `terraform-google-network` - GCP network module
- `terraform-azurerm-aks` - Azure AKS module

```hcl
# Registry module: the repository terraform-aws-vpc is addressed as <NAMESPACE>/vpc/aws
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.9.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}
```

```hcl
# Git module
module "vpc" {
  source = "git::https://github.com/myorg/terraform-aws-vpc.git?ref=v1.0.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}
```

### Local Modules

The repository naming convention does not apply to directories. Modules inside a repository live in `modules/<name>/`, named after what they manage:

```text
modules/
├── vpc/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── versions.tf
│   └── README.md
└── eks/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    ├── versions.tf
    └── README.md
```

```hcl
module "vpc" {
  source = "./modules/vpc"

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}
```

If a repository holds modules for several providers, add the provider to the directory name consistently (`modules/aws-vpc`, `modules/google-network`).

### Naming Guidelines

1. **Use kebab-case for repositories and directories** - `terraform-aws-vpc`, not `terraform_aws_vpc` or `terraformAwsVpc`
2. **Name the module after what it manages** - `terraform-aws-vpc` is better than `terraform-aws-networking`
3. **Use singular** - `terraform-aws-instance` not `terraform-aws-instances`
4. **Use one pattern for all modules** - no `-module` suffix on some directories and not on others

### Module Variable Naming

Inside a single-purpose module the module already provides the context, so short names are fine. `terraform-aws-modules/vpc/aws` uses `name` and `cidr`:

```hcl
variable "name" {
  type        = string
  description = "Name of the VPC"
}

variable "cidr" {
  type        = string
  description = "CIDR block for the VPC"
}
```

Add a prefix when a module configures more than one kind of object, so that it is clear which one a variable belongs to (`cluster_name`, `node_group_name`). Use snake_case for variables, outputs, locals and resource names.

### Module Output Naming

```hcl
# Name outputs after the object and the attribute
output "vpc_id" {
  value       = aws_vpc.main.id
  description = "ID of the VPC"
}

output "vpc_cidr_block" {
  value       = aws_vpc.main.cidr_block
  description = "CIDR block of the VPC"
}

output "public_subnet_ids" {
  value       = aws_subnet.public[*].id
  description = "List of public subnet IDs"
}
```

### Terraform Resource Names

Within modules, use consistent resource naming:

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.cidr
}

resource "aws_subnet" "public" {
  count      = length(var.public_subnets)
  vpc_id     = aws_vpc.main.id
  cidr_block = var.public_subnets[count.index]
}

resource "aws_subnet" "private" {
  count      = length(var.private_subnets)
  vpc_id     = aws_vpc.main.id
  cidr_block = var.private_subnets[count.index]
}
```

Do not repeat the resource type in the name (`aws_vpc.vpc`) and do not number resources (`aws_subnet.subnet1`).

## Additional Context

### Registry Module Naming

When publishing to the Terraform Registry:
- The repository must be a public GitHub repository named `terraform-<PROVIDER>-<NAME>`
- Releases are Git tags in the form `x.y.z`, optionally prefixed with `v`
- Check for naming conflicts in your namespace

### Module Documentation

Name the module in the README the way callers address it:

````text
# terraform-aws-vpc

Terraform module for creating AWS VPC infrastructure.

## Usage

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.9.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}
```
````

## References

- [Publishing Modules](https://developer.hashicorp.com/terraform/registry/modules/publish)
- [Standard Module Structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
- [terraform-aws-modules](https://github.com/terraform-aws-modules)
