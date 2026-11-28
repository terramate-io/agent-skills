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

resource "aws_subnet" "subnets" {
  count      = length(var.subnet_cidrs)
  vpc_id     = aws_vpc.main.id
  cidr_block = var.subnet_cidrs[count.index]

  tags = {
    Name = "subnet-${count.index}"
  }
}
```

**Problem:** If you remove `"10.0.2.0/24"` from the middle:
- `aws_subnet.subnets[1]` (was 10.0.2.0/24) gets the CIDR 10.0.3.0/24, which forces its replacement
- `aws_subnet.subnets[2]` (was 10.0.3.0/24) is destroyed
- Everything deployed in both subnets is disrupted, although only one subnet was removed

## Correct

```hcl
variable "subnets" {
  type = map(string)
  default = {
    "public-a" = "10.0.1.0/24"
    "public-b" = "10.0.2.0/24"
    "public-c" = "10.0.3.0/24"
  }
}

resource "aws_subnet" "subnets" {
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
  value       = aws_subnet.subnets["public-a"].id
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
  type    = list(string)
  default = ["alice", "bob", "carol"]
}

resource "aws_iam_user" "this" {
  for_each = toset(var.user_names)

  name = each.value
}
```

Do not compute a value from the position of a key, for example `cidrsubnet(..., index(var.availability_zones, each.value))`. The key is stable but the computed value still changes when an earlier item is removed, which forces replacement.

`for_each` keys must be known at plan time, so do not derive them from resource attributes that are only known after apply. Sensitive values cannot be used as `for_each` keys.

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
