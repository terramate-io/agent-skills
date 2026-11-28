# language-locals

**Priority:** MEDIUM  
**Category:** Language Best Practices

## Why It Matters

A local value gives a name to an expression. Using `locals` for expressions that are repeated or hard to read removes duplication, documents intent, and leaves one place to change a computed value.

## Incorrect

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name        = "${var.project}-${var.environment}-web"
    Environment = var.environment
    Project     = var.project
    ManagedBy   = "terraform"
  }
}

resource "aws_security_group" "web" {
  name = "${var.project}-${var.environment}-web-sg"

  tags = {
    Name        = "${var.project}-${var.environment}-web-sg"
    Environment = var.environment
    Project     = var.project
    ManagedBy   = "terraform"
  }
}

resource "aws_lb" "web" {
  name    = "${var.project}-${var.environment}-alb"
  subnets = var.public_subnet_ids

  tags = {
    Name        = "${var.project}-${var.environment}-alb"
    Environment = var.environment
    Project     = var.project
    ManagedBy   = "terraform"
  }
}
```

**Problems:**
- Duplicated tag blocks across resources
- Name pattern repeated multiple times
- Changes require updating many places

## Correct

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
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-web"
  })
}

resource "aws_security_group" "web" {
  name = "${local.name_prefix}-web-sg"

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-web-sg"
  })
}

resource "aws_lb" "web" {
  name    = "${local.name_prefix}-alb"
  subnets = var.public_subnet_ids

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-alb"
  })
}
```

## Additional Context

### Common Tags and Provider `default_tags`

In a root module that configures the AWS provider, pass the common tags to the provider's `default_tags` block once instead of merging them on every resource (see the `resource-tagging` rule). Resources then set only their own tags, such as `Name`.

```hcl
provider "aws" {
  region = var.region

  default_tags {
    tags = local.common_tags
  }
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = "${local.name_prefix}-web"
  }
}
```

`local.common_tags` is still needed where `default_tags` does not apply: `aws_autoscaling_group` (iterate the map with a `dynamic "tag"` block), and reusable modules that must not rely on the caller's provider configuration (`merge(local.common_tags, { ... })`).

### Name Complex Expressions

```hcl
data "aws_region" "current" {}

data "aws_caller_identity" "current" {}

locals {
  # Name a condition instead of repeating it
  is_production = var.environment == "prod" || var.environment == "production"

  # Calculate subnet CIDRs
  subnet_cidrs = [for i in range(var.subnet_count) : cidrsubnet(var.vpc_cidr, 8, i)]

  # Build an ARN pattern (`region` requires AWS provider 6.0 or later; `name` is deprecated)
  log_group_arn = "arn:aws:logs:${data.aws_region.current.region}:${data.aws_caller_identity.current.account_id}:log-group:/aws/lambda/${var.function_name}:*"
}

resource "aws_lambda_function" "main" {
  function_name = var.function_name
  role          = var.lambda_role_arn
  # ...

  environment {
    variables = {
      LOG_LEVEL = local.is_production ? "INFO" : "DEBUG"
    }
  }
}
```

### Centralize Computed Values

```hcl
data "aws_region" "current" {}

data "aws_caller_identity" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id
  region     = data.aws_region.current.region

  # Build resource ARNs
  bucket_arn = "arn:aws:s3:::${var.bucket_name}"
  table_arn  = "arn:aws:dynamodb:${local.region}:${local.account_id}:table/${var.table_name}"
}
```

### Transform Input Data

```hcl
variable "users" {
  type = list(object({
    name  = string
    email = string
    role  = string
  }))
}

locals {
  # Create lookup maps (`...` groups users that share a role into a list)
  users_by_name = { for user in var.users : user.name => user }
  users_by_role = { for user in var.users : user.role => user... }

  # Filter lists
  admin_users = [for user in var.users : user if user.role == "admin"]

  # Extract values
  all_emails = [for user in var.users : user.email]
}
```

### Conditional Logic

```hcl
variable "enable_https" {
  type    = bool
  default = true
}

variable "custom_domain" {
  type    = string
  default = null
}

locals {
  # Compute derived values
  protocol     = var.enable_https ? "https" : "http"
  default_port = var.enable_https ? 443 : 80

  # Fall back to a default when the optional value is null
  domain = coalesce(var.custom_domain, "${var.app_name}.example.com")

  # Build URLs
  app_url = "${local.protocol}://${local.domain}"
}
```

### Organize Locals

A module can contain several `locals` blocks. Group related values and keep each block next to the resources that use it.

```hcl
locals {
  # Naming
  name_prefix = "${var.project}-${var.environment}"

  # Tags
  common_tags = {
    Environment = var.environment
    Project     = var.project
    ManagedBy   = "terraform"
  }
}

locals {
  # Network calculations
  public_subnets  = [for i in range(3) : cidrsubnet(var.vpc_cidr, 4, i)]
  private_subnets = [for i in range(3) : cidrsubnet(var.vpc_cidr, 4, i + 3)]
}

locals {
  # Feature flags
  is_production     = var.environment == "prod"
  enable_monitoring = local.is_production
  enable_backups    = local.is_production
}
```

Do not wrap a variable in a local without changing it (`vpc_cidr = var.vpc_cidr`). The extra name adds a level of indirection and no information.

## References

- [Local Values](https://developer.hashicorp.com/terraform/language/values/locals)
- [Expressions](https://developer.hashicorp.com/terraform/language/expressions)
- [AWS Provider default_tags](https://registry.terraform.io/providers/hashicorp/aws/latest/docs#default_tags-configuration-block)
