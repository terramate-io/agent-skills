# resource-tagging

**Priority:** MEDIUM-HIGH  
**Category:** Resource Organization

## Why It Matters

Tags enable cost allocation, resource organization, automation, and compliance. Without consistent tagging, you cannot track costs by team, identify resource owners, or automate operations.

## Incorrect

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  # No tags - impossible to track ownership or costs
}

resource "aws_s3_bucket" "data" {
  bucket = "my-data-bucket"

  tags = {
    Name = "data"  # Minimal, inconsistent tagging
  }
}
```

**Problems:**
- Cannot determine resource owner
- Cannot allocate costs to teams/projects
- Cannot identify resources for automation
- Compliance violations

## Correct

### Define Standard Tags

```hcl
locals {
  required_tags = {
    Environment = var.environment
    Project     = var.project
    Owner       = var.owner
    ManagedBy   = "terraform"
    CostCenter  = var.cost_center
  }
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = merge(local.required_tags, {
    Name = "${var.project}-${var.environment}-web"
    Role = "webserver"
  })
}

resource "aws_s3_bucket" "data" {
  bucket = "${var.project}-${var.environment}-data"

  tags = merge(local.required_tags, {
    Name      = "${var.project}-${var.environment}-data"
    DataClass = "internal"
    Backup    = "daily"
  })
}
```

### Standard Tag Schema

| Tag | Required | Description | Example |
|-----|----------|-------------|---------|
| Environment | Yes | Deployment environment | prod, staging, dev |
| Project | Yes | Project or application name | myapp |
| Owner | Yes | Team or individual owner | platform-team |
| ManagedBy | Yes | How resource is managed | terraform |
| CostCenter | Yes | Cost allocation code | CC-12345 |
| Name | Recommended | Human-readable name | myapp-prod-web |

### Use Default Tags (AWS Provider 3.38+)

`default_tags` applies the standard tags to every resource of the provider that supports `tags`, so resources only declare their own additional tags. Prefer it over `merge()` on every resource. The exception is `aws_autoscaling_group`, which does not receive default tags and needs its own `tag` blocks.

```hcl
provider "aws" {
  region = "us-east-1"

  default_tags {
    tags = {
      Environment = var.environment
      Project     = var.project
      Owner       = var.owner
      ManagedBy   = "terraform"
      CostCenter  = var.cost_center
    }
  }
}

# Resource tags are merged with the default tags; on a key conflict the resource tag wins
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "${var.project}-${var.environment}-web"
    Role = "webserver"
  }
}
```

### Tag Module Pattern

For providers without a default tags feature, or for several provider configurations that must share one tag set, create a reusable module for consistent tags:

```hcl
# Variables for the tags module
variable "environment" {
  type        = string
  description = "Environment name"
}

variable "project" {
  type        = string
  description = "Project name"
}

variable "owner" {
  type        = string
  description = "Resource owner"
}

variable "cost_center" {
  type        = string
  description = "Cost center code"
}

variable "additional_tags" {
  type        = map(string)
  description = "Additional tags to apply"
  default     = {}
}

# Output the merged tags
output "tags" {
  description = "Standard tags merged with the additional tags"
  value = merge({
    Environment = var.environment
    Project     = var.project
    Owner       = var.owner
    ManagedBy   = "terraform"
    CostCenter  = var.cost_center
  }, var.additional_tags)
}
```

### Use in Root Module

```hcl
module "tags" {
  source = "./modules/tags"

  environment = "prod"
  project     = "myapp"
  owner       = "platform-team"
  cost_center = "CC-12345"
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = merge(module.tags.tags, {
    Name = "myapp-prod-web"
  })
}
```

### Enforce Tagging with Policies

```hcl
# AWS Config rule that reports resources without the required tags.
# Requires an AWS Config configuration recorder in the account and region.
resource "aws_config_config_rule" "required_tags" {
  name = "required-tags"

  source {
    owner             = "AWS"
    source_identifier = "REQUIRED_TAGS"
  }

  input_parameters = jsonencode({
    tag1Key = "Environment"
    tag2Key = "Project"
    tag3Key = "Owner"
    tag4Key = "CostCenter"
  })
}
```

### Validate Tags in CI

Use the `aws_resource_missing_tags` rule of the TFLint AWS ruleset. It reports every taggable AWS resource that lacks one of the listed tags. Tags set through the provider `default_tags` block count as present.

```hcl
# .tflint.hcl
plugin "aws" {
  enabled = true
  version = "0.50.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}

rule "aws_resource_missing_tags" {
  enabled = true
  tags    = ["Environment", "Project", "Owner", "CostCenter"]
}
```

```yaml
# Steps of the lint job in .github/workflows/terraform-lint.yml (see `language-linting`)
- uses: terraform-linters/setup-tflint@v6
  with:
    tflint_version: v0.66.0

- name: Check Required Tags
  run: |
    tflint --init
    tflint --recursive --config "$(pwd)/.tflint.hcl"
```

With `--recursive`, TFLint reads `.tflint.hcl` from each directory it visits. Pass the root configuration with an absolute `--config` path, otherwise the rule is not loaded in subdirectories and the step passes without checking tags.

## References

- [Best Practices for Tagging AWS Resources](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html)
- [AWS Provider: default_tags Configuration Block](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [TFLint aws_resource_missing_tags Rule](https://github.com/terraform-linters/tflint-ruleset-aws/blob/master/docs/rules/aws_resource_missing_tags.md)
- [Cost Allocation Tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
