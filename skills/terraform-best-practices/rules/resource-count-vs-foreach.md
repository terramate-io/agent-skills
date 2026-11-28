# resource-count-vs-foreach

**Priority:** MEDIUM-HIGH  
**Category:** Resource Organization

## Why It Matters

Using `count` with lists causes resources to be identified by index. Removing an item from the middle of the list shifts every later index, so Terraform updates or replaces resources that did not change. `for_each` identifies each instance by a key, and removing one key affects only that instance.

## Incorrect

```hcl
variable "subnet_cidrs" {
  type    = list(string)
  default = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
}

resource "aws_subnet" "public" {
  count      = length(var.subnet_cidrs)
  vpc_id     = aws_vpc.main.id
  cidr_block = var.subnet_cidrs[count.index]

  tags = {
    Name = "subnet-${count.index}"
  }
}
```

**Problem:** If you remove `"10.0.2.0/24"` from the middle:
- `aws_subnet.public[1]` (was 10.0.2.0/24) gets the CIDR 10.0.3.0/24, which forces its replacement
- `aws_subnet.public[2]` (was 10.0.3.0/24) is destroyed
- Everything deployed in both subnets is disrupted, although only one subnet was removed

## Correct

```hcl
variable "subnets" {
  type        = map(string)
  description = "CIDR block of each public subnet, keyed by subnet name"
  default = {
    "public-a" = "10.0.1.0/24"
    "public-b" = "10.0.2.0/24"
    "public-c" = "10.0.3.0/24"
  }
}

resource "aws_subnet" "public" {
  for_each   = var.subnets
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value

  tags = {
    Name = each.key
  }
}

# Reference specific subnet
output "public_a_id" {
  description = "ID of the public-a subnet"
  value       = aws_subnet.public["public-a"].id
}
```

## Converting List to Map

When the input is a list of objects, build a map keyed by an attribute that is unique and does not change. Every value the resource needs comes from the object itself, never from its position in the list.

```hcl
variable "subnets" {
  type = list(object({
    name              = string
    availability_zone = string
    cidr_block        = string
  }))
  description = "Private subnets. The name is the for_each key and must be unique and stable"
  default = [
    { name = "private-a", availability_zone = "us-east-1a", cidr_block = "10.0.0.0/24" },
    { name = "private-b", availability_zone = "us-east-1b", cidr_block = "10.0.1.0/24" },
    { name = "private-c", availability_zone = "us-east-1c", cidr_block = "10.0.2.0/24" },
  ]
}

resource "aws_subnet" "private" {
  for_each = { for subnet in var.subnets : subnet.name => subnet }

  vpc_id            = aws_vpc.main.id
  availability_zone = each.value.availability_zone
  cidr_block        = each.value.cidr_block

  tags = {
    Name = each.key
  }
}
```

For a list of plain strings where the string is all the resource needs, use `toset()`:

```hcl
variable "user_names" {
  type        = list(string)
  description = "Names of the IAM users to create"
  default     = ["alice", "bob", "carol"]
}

resource "aws_iam_user" "this" {
  for_each = toset(var.user_names)

  name = each.value
}
```

Do not compute a value from the position of a key, for example `cidrsubnet(..., index(var.availability_zones, each.value))`. The key is stable but the computed value still changes when an earlier item is removed, which forces replacement.

`for_each` keys must be known at plan time, so do not derive them from resource attributes that are only known after apply. Sensitive values cannot be used as `for_each` keys.

## Changing the Address of Existing Resources

Converting `count` to `for_each`, renaming a resource and moving a resource into a module all change the resource address. For resources that already exist, Terraform then plans to destroy the object at the old address and to create one at the new address. For the conversion above the plan ends with `Plan: 3 to add, 0 to change, 3 to destroy`.

A `moved` block records the change, and Terraform updates the address in the state instead. `moved` requires Terraform 1.1 or later and is available in all OpenTofu versions.

```hcl
# count to for_each: one block per instance
moved {
  from = aws_subnet.public[0]
  to   = aws_subnet.public["public-a"]
}

moved {
  from = aws_subnet.public[1]
  to   = aws_subnet.public["public-b"]
}

moved {
  from = aws_subnet.public[2]
  to   = aws_subnet.public["public-c"]
}

# Rename
moved {
  from = aws_instance.server
  to   = aws_instance.web
}

# Move into a module
moved {
  from = aws_security_group.web
  to   = module.web_service.aws_security_group.main
}
```

Review the plan before applying. It lists each object as `# aws_subnet.public[0] has moved to aws_subnet.public["public-a"]`, and the summary must show `0 to destroy`. Keep the `moved` blocks until every state that uses the configuration has been applied. In a shared module, keep them as long as callers can still upgrade from the old version.

To stop managing an object without destroying it, replace its `resource` block with a `removed` block. `removed` requires Terraform 1.7 or later, OpenTofu 1.7 or later. The `lifecycle` block inside it requires OpenTofu 1.10 or later.

```hcl
removed {
  from = aws_instance.legacy

  lifecycle {
    destroy = false
  }
}
```

Terraform plans this as `aws_instance.legacy will no longer be managed by Terraform, but will not be destroyed`. OpenTofu counts it in the summary as `1 to forget`. Always write `destroy = false`: without the `lifecycle` block, Terraform 1.17 plans to destroy the object, and OpenTofu 1.13 removes it from the state only and prints the warning `Missing lifecycle from the removed block`.

`terraform state mv` and `terraform state rm` make the same changes directly in one state. Prefer the blocks: they are reviewed in the pull request, they show up in the plan, and the normal workflow applies them to every environment.

## When to Use Count

`count` is still appropriate for:

```hcl
# Boolean conditional - create or not
resource "aws_internet_gateway" "this" {
  count = var.create_internet_gateway ? 1 : 0

  vpc_id = aws_vpc.main.id
}

# Fixed number of identical resources
resource "aws_eip" "nat" {
  count = var.nat_gateway_count # e.g., 3

  domain = "vpc"
}
```

## Quick Reference

| Use Case | Use |
|----------|-----|
| Create 0 or 1 resource | `count` |
| Fixed number of identical resources | `count` |
| Resources identified by name/key | `for_each` with a map |
| List of unique strings | `for_each` with `toset()` |
| List of objects | `for_each` with a map built by a `for` expression, keyed by a unique attribute |

## References

- [for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)
- [count](https://developer.hashicorp.com/terraform/language/meta-arguments/count)
- [Refactor Modules: moved Blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- [removed Block](https://developer.hashicorp.com/terraform/language/block/removed)
- [OpenTofu: Removing Resources](https://opentofu.org/docs/language/resources/syntax/#removing-resources)
