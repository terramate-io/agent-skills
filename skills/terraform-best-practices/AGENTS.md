# Terraform Best Practices - Full Reference

Comprehensive optimization guide for Terraform and Infrastructure as Code, maintained by Terramate.

---

# language-data-sources

**Priority:** MEDIUM  
**Category:** Language Best Practices

## Why It Matters

Data sources read values from the provider at plan time instead of hardcoding them. A configuration that looks up its account ID, region, AMI and subnets works unchanged in another account or region, and the lookup documents where each value comes from.

## Incorrect

```hcl
# Hardcoded values that are only valid in one account and one region
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0" # Which region? Which OS? Still published?
  instance_type = "t3.micro"
  subnet_id     = "subnet-0abc123def4567890" # Breaks when the subnet is recreated
}

resource "aws_iam_role_policy" "app" {
  name = "consume-orders"
  role = aws_iam_role.app.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["sqs:ReceiveMessage", "sqs:DeleteMessage"]
      Resource = "arn:aws:sqs:us-east-1:123456789012:orders" # Hardcoded region and account ID
    }]
  })
}
```

**Problems:**
- AMI IDs differ per region and are deregistered over time
- The policy grants access in the wrong account when the configuration is applied elsewhere
- Copy-pasted IDs are easy to get wrong and impossible to review

## Correct

```hcl
data "aws_partition" "current" {}

data "aws_caller_identity" "current" {}

data "aws_region" "current" {}

# Amazon Linux 2023 AMI for the current region
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

data "aws_vpc" "main" {
  filter {
    name   = "tag:Name"
    values = ["production-vpc"]
  }
}

# Exactly one subnet: the lookup fails if the arguments match none or several
data "aws_subnet" "private_a" {
  vpc_id            = data.aws_vpc.main.id
  availability_zone = "${data.aws_region.current.region}a"

  tags = {
    Tier = "private"
  }
}

locals {
  partition  = data.aws_partition.current.partition # aws, aws-cn or aws-us-gov
  account_id = data.aws_caller_identity.current.account_id
  region     = data.aws_region.current.region # AWS provider 6.0 or later; `name` is deprecated
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  subnet_id     = data.aws_subnet.private_a.id
}

resource "aws_iam_role_policy" "app" {
  name = "consume-orders"
  role = aws_iam_role.app.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["sqs:ReceiveMessage", "sqs:DeleteMessage"]
      Resource = "arn:${local.partition}:sqs:${local.region}:${local.account_id}:orders"
    }]
  })
}
```

## Additional Context

### Pin AMIs in Production

`most_recent = true` returns a different AMI as soon as a newer one is published, and the next plan then replaces every instance that uses it. Use `most_recent` only where automatic replacement is intended.

For production, pin the AMI by ID and pass the ID as a variable. An ID keeps working after the AMI is deprecated.

```hcl
variable "app_ami_id" {
  type        = string
  description = "ID of the AMI for the application servers. Changed deliberately, per region and environment."

  validation {
    condition     = startswith(var.app_ami_id, "ami-")
    error_message = "The AMI ID must start with \"ami-\"."
  }
}

resource "aws_instance" "app" {
  ami           = var.app_ami_id
  instance_type = "t3.micro"
}
```

The alternative is to pin by exact name and set `include_deprecated = true`. Public AMIs get a deprecation date of two years after creation by default, and a deprecated AMI is not returned by a name filter unless `include_deprecated` is set: without it the lookup fails with "Your query returned no results" and blocks every plan. The name below is an example, not an existing AMI.

```hcl
data "aws_ami" "app" {
  owners             = ["123456789012"] # Account that publishes the AMI
  include_deprecated = true             # A pinned AMI must still be found after its deprecation date

  filter {
    name   = "name"
    values = ["example-app-image-2026.11.01-x86_64"] # Example name: replace with the exact name of the AMI you tested
  }
}
```

### Availability Zones

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

variable "private_subnets" {
  type = map(object({
    availability_zone = string
    cidr_block        = string
  }))
  description = "Private subnets keyed by name, each with its availability zone and CIDR block"
}

# Each subnet names its zone and CIDR block. The data source checks the input.
resource "aws_subnet" "private" {
  for_each = var.private_subnets

  vpc_id            = aws_vpc.main.id
  availability_zone = each.value.availability_zone
  cidr_block        = each.value.cidr_block

  lifecycle {
    precondition {
      condition     = contains(data.aws_availability_zones.available.names, each.value.availability_zone)
      error_message = "Availability zone ${each.value.availability_zone} is not available in this region."
    }
  }
}
```

Do not assign zones and CIDR blocks by position (`names[count.index]`, `cidrsubnet(..., count.index)`): the list of zones can change, and every later subnet is then replaced (see `resource-count-vs-foreach`).

### Reference Existing Resources

Scope every lookup to its VPC. A tag filter alone searches the whole account and region and can return subnets of another VPC. Where one result is needed, use the singular data source (`aws_subnet`, `aws_vpc`), which fails when the arguments match none or several. Do not pick an element of `aws_subnets.ids` by index: its position changes when subnets are added or removed, and the resource that uses it is then replaced.

```hcl
# Look up an existing VPC by tag
data "aws_vpc" "main" {
  filter {
    name   = "tag:Name"
    values = ["production-vpc"]
  }
}

# Look up its private subnets
data "aws_subnets" "private" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }

  filter {
    name   = "tag:Tier"
    values = ["private"]
  }
}
```

### IAM Policy Documents

```hcl
# Build the policy JSON with a data source instead of a JSON string
data "aws_iam_policy_document" "s3_read" {
  statement {
    effect = "Allow"

    actions = [
      "s3:GetObject",
      "s3:ListBucket",
    ]

    resources = [
      aws_s3_bucket.data.arn,
      "${aws_s3_bucket.data.arn}/*",
    ]
  }
}

resource "aws_iam_role_policy" "app" {
  name   = "s3-read-policy"
  role   = aws_iam_role.app.id
  policy = data.aws_iam_policy_document.s3_read.json
}
```

### Other Accounts and Other States

```hcl
# Read a resource from another account through an aliased provider
data "aws_secretsmanager_secret" "shared" {
  provider = aws.shared_services
  name     = "shared/api-key"
}

# Read outputs from another Terraform state
data "terraform_remote_state" "networking" {
  backend = "s3"

  config = {
    bucket = "terraform-state"
    key    = "networking/terraform.tfstate"
    region = "us-east-1"
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  subnet_id     = data.terraform_remote_state.networking.outputs.app_subnet_id
}
```

`terraform_remote_state` only returns root module outputs, but the reader needs read access to the whole state object, including any secrets stored in it. Where a provider data source (for example `aws_subnets`) or a published value (for example an SSM parameter read with `aws_ssm_parameter`) can supply the same value, prefer it.

### Common Data Sources

| Use Case | Data Source |
|----------|-------------|
| Current account | `aws_caller_identity` |
| Current region | `aws_region` |
| Current partition | `aws_partition` |
| Availability zones | `aws_availability_zones` |
| AMI lookup | `aws_ami` |
| Existing VPC | `aws_vpc` |
| Existing subnets | `aws_subnets` |
| IAM policy | `aws_iam_policy_document` |
| Secrets | `aws_secretsmanager_secret_version` (the value is stored in state) |
| SSM parameters | `aws_ssm_parameter` |
| Route53 zone | `aws_route53_zone` |
| ACM certificate | `aws_acm_certificate` |

### GCP Data Sources

```hcl
data "google_project" "current" {}

data "google_compute_zones" "available" {
  region = var.region
}

data "google_compute_image" "debian" {
  family  = "debian-12"
  project = "debian-cloud"
}
```

### Azure Data Sources

```hcl
data "azurerm_subscription" "current" {}

data "azurerm_client_config" "current" {}

data "azurerm_resource_group" "existing" {
  name = "my-resource-group"
}
```

## References

- [Data Sources](https://developer.hashicorp.com/terraform/language/data-sources)
- [AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [aws_region Data Source](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region)
- [terraform_remote_state Data Source](https://developer.hashicorp.com/terraform/language/state/remote-state-data)


---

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


---

# language-linting

**Priority:** MEDIUM  
**Category:** Language Best Practices

## Why It Matters

Consistent formatting improves readability and reduces merge conflicts. `terraform validate` and TFLint catch errors before a plan runs. Run these checks in pre-commit hooks and in CI so that they do not depend on individual habits.

## Incorrect

```hcl
# Inconsistent formatting, no linting
resource "aws_instance" "web" {
ami           = var.ami_id
  instance_type="t3.micro"
    tags={Name="web"}
}

# No pre-commit hooks
# No CI checks
# Errors are found during apply
```

## Correct

```bash
# Format, validate and lint before every commit
terraform fmt -recursive
terraform init -backend=false
terraform validate
tflint --init
# Every directory: all rules except the tag rule, without entering remote modules
tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags
# The root module and the modules it calls: all rules, including the tag rule
tflint --config "$(pwd)/.tflint.hcl"
```

## Additional Context

### terraform fmt

```bash
# Format the current directory
terraform fmt

# Format the current directory and all subdirectories
terraform fmt -recursive

# Check formatting without changing files (for CI); exits non-zero if a file needs formatting
terraform fmt -check -recursive

# Show the changes as a diff
terraform fmt -diff
```

### terraform validate

`terraform validate` checks syntax and internal consistency of one root module: references, argument names and types. It needs an initialized working directory, and `-backend=false` initializes without accessing the state backend. It does not contact the cloud provider, so it does not catch values the provider rejects at apply time, such as an instance type that does not exist.

```bash
terraform init -backend=false
terraform validate
```

OpenTofu provides the same commands and flags as `tofu fmt` and `tofu validate`.

### TFLint

TFLint finds problems that `terraform validate` does not, such as invalid instance types, unused declarations and missing version constraints.

```bash
# macOS
brew install --cask terraform-linters/tap/tflint

# Linux
curl -sSLO https://github.com/terraform-linters/tflint/releases/latest/download/tflint_linux_amd64.zip
unzip tflint_linux_amd64.zip
sudo install -c -v tflint /usr/local/bin/

# Install the plugins declared in .tflint.hcl, then lint the current directory
tflint --init
tflint
```

```hcl
# .tflint.hcl
tflint {
  required_version = ">= 0.66"
}

config {
  # Also inspect remote modules. A directory that calls a remote module must be
  # initialized (`terraform init`) before TFLint runs there with this setting.
  # The default "local" inspects only modules with a relative source path.
  call_module_type = "all"
}

# Rules for the Terraform language, bundled with TFLint
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

# AWS-specific rules
plugin "aws" {
  enabled = true
  version = "0.50.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}

# Rules below are not part of the "recommended" preset

# Enforce snake_case names
rule "terraform_naming_convention" {
  enabled = true
}

# Require descriptions
rule "terraform_documented_variables" {
  enabled = true
}

rule "terraform_documented_outputs" {
  enabled = true
}

# Enforce the standard module structure (main.tf, variables.tf, outputs.tf)
rule "terraform_standard_module_structure" {
  enabled = true
}

# Require the standard tags (see `resource-tagging`)
rule "aws_resource_missing_tags" {
  enabled = true
  tags    = ["Environment", "Project", "Owner", "CostCenter"]
}
```

This is the only `.tflint.hcl` of the repository. The `resource-tagging` and `test-strategies` rules refer to it.

Commonly used rules:

| Rule | Enabled by | Flags |
|------|------------|-------|
| `terraform_typed_variables` | `recommended` preset | Variables without a `type` |
| `terraform_deprecated_interpolation` | `recommended` preset | Interpolation-only expressions such as `"${var.x}"` |
| `terraform_unused_declarations` | `recommended` preset | Variables, locals and data sources that are never used |
| `terraform_required_version` | `recommended` preset | Missing `required_version` |
| `terraform_required_providers` | `recommended` preset | Providers without a version constraint |
| `terraform_naming_convention` | `rule` block | Names that are not snake_case |
| `terraform_documented_variables`, `terraform_documented_outputs` | `rule` block | Missing descriptions |
| `terraform_standard_module_structure` | `rule` block | Variables outside `variables.tf`, outputs outside `outputs.tf` |
| `aws_instance_invalid_type` | AWS plugin default | Instance types that do not exist |
| `aws_resource_missing_tags` | `rule` block | Taggable AWS resources without one of the listed tags |

### Two TFLint Passes

Lint a repository that contains root modules and reusable modules in two passes. Both commands run from the repository root.

```bash
# Pass 1: every directory on its own
tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags

# Pass 2: each root module together with the modules it calls
terraform init -backend=false
tflint --config "$(pwd)/.tflint.hcl"
```

Pass 1 uses `--recursive`, which runs TFLint in the current directory and in every subdirectory.

- `--config "$(pwd)/.tflint.hcl"`: with `--recursive`, TFLint resolves the configuration file relative to each directory it visits. A `.tflint.hcl` in the repository root is ignored in subdirectories unless it is passed as an absolute path.
- `--call-module-type=local` overrides `call_module_type = "all"` for this pass. With `"all"`, TFLint fails with `"vpc" module is not found. Did you run "terraform init"?` in every directory that calls a registry or Git module and is not initialized. Reusable modules under `modules/` are normally not initialized.
- `--disable-rule=aws_resource_missing_tags`: a reusable module takes its tags from a variable with the default `{}`. Linted on its own, each of its taggable resources has no tags and the rule reports it.

Pass 2 runs in a root module, where the provider `default_tags` and the values passed to the modules are known. With `call_module_type = "all"` it also inspects the resources of the called modules, including registry and Git modules, so the directory must be initialized first. The `resource-tagging` rule describes what the tag rule counts as present.

For a root module in a subdirectory, run pass 2 with `--chdir`:

```bash
terraform -chdir=envs/dev init -backend=false
tflint --chdir=envs/dev --config "$(pwd)/.tflint.hcl"
```

### Pre-commit Hook

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.109.5
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
        args:
          - --args=--config=__GIT_WORKING_DIR__/.tflint.hcl
          - --args=--call-module-type=local
          - --args=--disable-rule=aws_resource_missing_tags
```

The `terraform_tflint` hook runs TFLint separately in every directory that contains a changed file, which is pass 1 for those directories. The tag rule (pass 2) runs in CI and in `make lint`.

Install and run:

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

### CI Workflow

```yaml
# .github/workflows/terraform-lint.yml
name: Terraform Lint

on:
  pull_request:
    paths:
      - '**.tf'
      - '**.tfvars'
      - '**.tftest.hcl'
      - '.tflint.hcl'
      - '.github/workflows/terraform-lint.yml'

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2

      - name: Terraform Format
        run: terraform fmt -check -recursive -diff

      - name: Terraform Init
        run: terraform init -backend=false

      - name: Terraform Validate
        run: terraform validate

      - name: Setup TFLint
        uses: terraform-linters/setup-tflint@v6
        with:
          tflint_version: v0.66.0

      - name: Init TFLint
        run: tflint --init
        env:
          # Avoids GitHub API rate limits when downloading plugins
          GITHUB_TOKEN: ${{ github.token }}

      - name: TFLint, every directory
        run: tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags

      - name: TFLint, root module with tag rule
        run: tflint --config "$(pwd)/.tflint.hcl"
```

The `Terraform Init`, `Terraform Validate` and `TFLint, root module with tag rule` steps cover the root module in the repository root. Repeat them for every other root module, with `-chdir=<dir>` for `terraform` and `--chdir=<dir>` for `tflint`. For OpenTofu, replace `hashicorp/setup-terraform@v4` with `opentofu/setup-opentofu@v2` and `terraform` with `tofu`.

### Makefile for Local Development

```makefile
.PHONY: fmt fmt-check init validate lint check

fmt:
	terraform fmt -recursive

fmt-check:
	terraform fmt -check -recursive -diff

init:
	terraform init -backend=false -input=false

validate: init
	terraform validate

lint: init
	tflint --init
	tflint --recursive --config "$(CURDIR)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags
	tflint --config "$(CURDIR)/.tflint.hcl"

check: fmt-check validate lint
	@echo "All checks passed"
```

### .editorconfig

Keeps whitespace consistent across editors:

```ini
# .editorconfig
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.md]
trim_trailing_whitespace = false

[Makefile]
indent_style = tab
```

## References

- [terraform fmt](https://developer.hashicorp.com/terraform/cli/commands/fmt)
- [terraform validate](https://developer.hashicorp.com/terraform/cli/commands/validate)
- [TFLint](https://github.com/terraform-linters/tflint)
- [TFLint Configuration](https://github.com/terraform-linters/tflint/blob/master/docs/user-guide/config.md)
- [TFLint Ruleset for Terraform Language](https://github.com/terraform-linters/tflint-ruleset-terraform/blob/main/docs/rules/README.md)
- [TFLint Ruleset for AWS](https://github.com/terraform-linters/tflint-ruleset-aws)
- [pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform)


---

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
  name                       = "${local.name_prefix}-alb"
  subnets                    = var.public_subnet_ids
  drop_invalid_header_fields = true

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

`local.common_tags` is still needed where `default_tags` does not apply: `aws_autoscaling_group` (iterate the map with a `dynamic "tag"` block, see `language-dynamic-blocks`), and reusable modules, which must not rely on the caller's provider configuration. Pass the map to the module (`tags = local.common_tags`); the module merges its own tags into it (`merge(var.tags, { ... })`). The TFLint tag check also needs the tags passed to modules (see `resource-tagging`).

### Name Complex Expressions

```hcl
data "aws_partition" "current" {}

data "aws_region" "current" {}

data "aws_caller_identity" "current" {}

locals {
  # Name a condition instead of repeating it
  debug_enabled = var.log_level == "DEBUG"

  # Calculate subnet CIDRs
  subnet_cidrs = [for i in range(var.subnet_count) : cidrsubnet(var.vpc_cidr, 8, i)]

  # Build an ARN pattern (`region` requires AWS provider 6.0 or later; `name` is deprecated)
  log_group_arn = "arn:${data.aws_partition.current.partition}:logs:${data.aws_region.current.region}:${data.aws_caller_identity.current.account_id}:log-group:/aws/lambda/${var.function_name}:*"
}

resource "aws_lambda_function" "main" {
  function_name = var.function_name
  role          = var.lambda_role_arn
  # ...

  timeout = local.debug_enabled ? 60 : 30

  environment {
    variables = {
      LOG_LEVEL = var.log_level
    }
  }

  tracing_config {
    mode = local.debug_enabled ? "Active" : "PassThrough"
  }
}
```

### Centralize Computed Values

```hcl
data "aws_partition" "current" {}

data "aws_region" "current" {}

data "aws_caller_identity" "current" {}

locals {
  partition  = data.aws_partition.current.partition
  account_id = data.aws_caller_identity.current.account_id
  region     = data.aws_region.current.region

  # Build resource ARNs
  bucket_arn = "arn:${local.partition}:s3:::${var.bucket_name}"
  table_arn  = "arn:${local.partition}:dynamodb:${local.region}:${local.account_id}:table/${var.table_name}"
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
  description = "Users to create, with their email address and role"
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
  type        = bool
  description = "Serve the application over HTTPS"
  default     = true
}

variable "custom_domain" {
  type        = string
  description = "Domain name of the application. Null uses <app_name>.example.com"
  default     = null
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
  # Feature flags, derived from input variables and not from the environment name
  enable_monitoring = var.alarm_topic_arn != null
  enable_backups    = var.backup_retention_days > 0
}
```

Do not derive feature flags from the environment name (`var.environment == "prod"`). Differences between environments are variable values (see `org-workspaces`).

Do not wrap a variable in a local without changing it (`vpc_cidr = var.vpc_cidr`). The extra name adds a level of indirection and no information.

## References

- [Local Values](https://developer.hashicorp.com/terraform/language/values/locals)
- [Expressions](https://developer.hashicorp.com/terraform/language/expressions)
- [AWS Provider default_tags](https://registry.terraform.io/providers/hashicorp/aws/latest/docs#default_tags-configuration-block)


---

# language-no-heredoc-json

**Priority:** MEDIUM  
**Category:** Language Best Practices

## Why It Matters

A JSON or YAML document written as a heredoc string is opaque to Terraform: it is not parsed, not formatted by `terraform fmt`, and interpolated values are inserted without escaping. Build structured documents from HCL values with `jsonencode()`, `yamlencode()` or a data source such as `aws_iam_policy_document`.

## Incorrect

```hcl
resource "aws_iam_role_policy" "lambda" {
  name = "lambda-policy"
  role = aws_iam_role.lambda.id

  # Heredoc JSON: Terraform treats the document as an opaque string
  policy = <<-EOF
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": [
            "s3:GetObject",
            "s3:PutObject"
          ],
          "Resource": "arn:aws:s3:::${var.bucket_name}/*"
        }
      ]
    }
  EOF
}

resource "kubernetes_config_map_v1" "config" {
  metadata {
    name = "app-config"
  }

  # Heredoc YAML: indentation and quoting are left to the author
  data = {
    "config.yaml" = <<-EOF
      database:
        host: ${var.db_host}
        port: 5432
      logging:
        level: info
    EOF
  }
}
```

**Problems:**
- Terraform does not parse the document. A syntax error is reported only if the provider validates that argument, otherwise by the remote API during apply or by the application that reads the file
- Interpolated values are not escaped, so a quote, colon or newline in a variable breaks the document or changes its meaning
- `terraform fmt` and editors cannot format or check the structure
- Where the provider does not normalize the document (for example a ConfigMap value), whitespace changes in the string show up as resource changes in the plan

## Correct

### Use jsonencode() for JSON

```hcl
data "aws_partition" "current" {}

resource "aws_iam_role_policy" "lambda" {
  name = "lambda-policy"
  role = aws_iam_role.lambda.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:PutObject",
        ]
        Resource = "arn:${data.aws_partition.current.partition}:s3:::${var.bucket_name}/*"
      }
    ]
  })
}
```

### Use the IAM Policy Document Data Source

```hcl
data "aws_partition" "current" {}

data "aws_iam_policy_document" "lambda" {
  statement {
    effect = "Allow"
    actions = [
      "s3:GetObject",
      "s3:PutObject",
    ]
    resources = ["arn:${data.aws_partition.current.partition}:s3:::${var.bucket_name}/*"]
  }

  statement {
    effect = "Allow"
    actions = [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents",
    ]
    resources = ["arn:aws:logs:*:*:*"]
  }
}

resource "aws_iam_role_policy" "lambda" {
  name   = "lambda-policy"
  role   = aws_iam_role.lambda.id
  policy = data.aws_iam_policy_document.lambda.json
}
```

### Use yamlencode() for YAML

```hcl
resource "kubernetes_config_map_v1" "config" {
  metadata {
    name = "app-config"
  }

  data = {
    "config.yaml" = yamlencode({
      database = {
        host = var.db_host
        port = 5432
      }
      logging = {
        level = "info"
      }
    })
  }
}
```

### Use templatefile() for Text Templates

Keep longer scripts and configuration files in a separate template file. The recommended file name pattern is `*.tftpl`.

```bash
#!/bin/bash
# templates/user-data.sh.tftpl
echo "Environment: ${environment}"
echo "Region: ${region}"
dnf install -y ${packages}
```

```hcl
# main.tf
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  user_data = templatefile("${path.module}/templates/user-data.sh.tftpl", {
    environment = var.environment
    region      = var.region
    packages    = join(" ", var.packages)
  })
}
```

In a template file `${...}` and `%{...}` are template sequences. Write `$${...}` and `%%{...}` to get a literal `${...}` or `%{...}`, for example for a shell variable expansion. To produce JSON or YAML from a template, call `jsonencode()` or `yamlencode()` inside the template instead of writing the syntax by hand.

## Additional Context

### When a Heredoc Is Acceptable

Use an indented heredoc (`<<-EOT`) for multi-line text that has no structure to validate:
- Plain text such as descriptions and usage instructions
- Short shell scripts that do not justify a separate template file

```hcl
resource "aws_sns_topic" "alerts" {
  name = "alerts"
}

output "usage_instructions" {
  description = "Instructions for subscribing to alerts"
  value       = <<-EOT
    To subscribe to alerts:
    1. Go to the AWS Console
    2. Navigate to SNS
    3. Subscribe to topic: ${aws_sns_topic.alerts.arn}
  EOT
}
```

### Kubernetes Resource Names

The Kubernetes provider marks the unversioned resource names as deprecated. Use `kubernetes_config_map_v1` in place of `kubernetes_config_map`.

## References

- [jsonencode Function](https://developer.hashicorp.com/terraform/language/functions/jsonencode)
- [yamlencode Function](https://developer.hashicorp.com/terraform/language/functions/yamlencode)
- [templatefile Function](https://developer.hashicorp.com/terraform/language/functions/templatefile)
- [Strings and Templates](https://developer.hashicorp.com/terraform/language/expressions/strings)
- [aws_iam_policy_document](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document)


---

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


---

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
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}

output "vpc_cidr_block" {
  description = "CIDR block of the VPC"
  value       = aws_vpc.main.cidr_block
}

output "public_subnet_ids" {
  description = "List of public subnet IDs"
  value       = [for subnet in aws_subnet.public : subnet.id]
}
```

### Terraform Resource Names

Within modules, use consistent resource naming:

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.cidr
}

resource "aws_subnet" "public" {
  for_each   = toset(var.public_subnets)
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value
}

resource "aws_subnet" "private" {
  for_each   = toset(var.private_subnets)
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value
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


---

# module-registry

**Priority:** HIGH  
**Category:** Module Design

## Why It Matters

Widely used community and shared modules already handle the common patterns and many edge cases, and other people maintain them. Use existing modules for common patterns and spend your effort on infrastructure that is specific to your organization.

## Incorrect

```hcl
# Writing VPC from scratch when well-maintained modules exist
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
}

resource "aws_subnet" "public" {
  count             = 3
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone = data.aws_availability_zones.available.names[count.index]
  # ... 200 more lines of networking code
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}

# ... NAT gateways, route tables, NACLs, etc.
```

**Problems:**
- Time spent on solved problems
- Missing edge cases the community has already handled
- Maintenance burden on your team
- Potential security gaps

## Correct

### Use Terraform Registry Modules

```hcl
# Maintained community VPC module, pinned to an exact version
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.9.0"

  name = "${var.project}-${var.environment}"
  cidr = var.vpc_cidr

  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = var.single_nat_gateway # true in dev.tfvars, false in prod.tfvars

  tags = local.common_tags
}
```

### Popular Community Modules

| Use Case | Module |
|----------|--------|
| AWS VPC | `terraform-aws-modules/vpc/aws` |
| AWS EKS | `terraform-aws-modules/eks/aws` |
| AWS RDS | `terraform-aws-modules/rds/aws` |
| AWS Lambda | `terraform-aws-modules/lambda/aws` |
| AWS S3 | `terraform-aws-modules/s3-bucket/aws` |
| GCP Network | `terraform-google-modules/network/google` |
| GCP GKE | `terraform-google-modules/kubernetes-engine/google` |
| Azure VNet | `Azure/avm-res-network-virtualnetwork/azurerm` |
| Azure AKS | `Azure/avm-res-containerservice-managedcluster/azurerm` |

### Evaluate Before Using

A community module runs with the permissions of your Terraform run. Before adopting one, check:

1. Maintenance: recent releases, and no deprecation notice in the README
2. Usage: downloads on the registry, stars on the repository
3. Open issues and how they are handled
4. Documentation and examples
5. Tests in the repository
6. Provider requirements: the module must support the provider major version you use
7. The source code of the version you pin

Pin an exact version (see `module-versioning`) and review the changes before raising it.

### When to Write Your Own

Write custom modules when:
- No existing module fits your use case
- Security requirements prevent external dependencies
- You need tight control over implementation
- The community module is unmaintained

```hcl
# Custom module for organization-specific patterns
module "company_standard_app" {
  source = "./modules/standard-app"

  name        = "billing-service"
  environment = var.environment

  # Company-specific defaults baked in
}
```

### Private Module Registry

For internal modules, use a private registry or a Git source:

```hcl
# HCP Terraform / Terraform Enterprise private registry
module "internal_vpc" {
  source  = "app.terraform.io/my-org/vpc/aws"
  version = "1.0.0"
}
```

```hcl
# Git source, pinned to a tag or, stricter, to a full commit SHA
module "internal_vpc" {
  source = "git::https://github.com/my-org/terraform-modules.git//vpc?ref=v1.0.0"
}
```

```hcl
# S3 source (no version selection: the object key is the version)
module "internal_vpc" {
  source = "s3::https://s3-us-east-1.amazonaws.com/my-modules/vpc-1.0.0.zip"
}
```

### Wrapping Community Modules

Add organization defaults on top of community modules:

```hcl
# Thin wrapper module that enforces company standards
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.9.0"

  name = var.name
  cidr = var.cidr

  # Company standard: always enable DNS
  enable_dns_hostnames = true
  enable_dns_support   = true

  # Company standard: flow logs required
  enable_flow_log                      = true
  create_flow_log_cloudwatch_log_group = true
  create_flow_log_cloudwatch_iam_role  = true

  # Pass through other variables
  azs             = var.azs
  private_subnets = var.private_subnets
  public_subnets  = var.public_subnets

  tags = merge(var.tags, {
    ManagedBy = "terraform"
  })
}
```

## References

- [Terraform Registry](https://registry.terraform.io/)
- [AWS Modules](https://registry.terraform.io/namespaces/terraform-aws-modules)
- [Google Modules](https://registry.terraform.io/namespaces/terraform-google-modules)
- [Azure Modules](https://registry.terraform.io/namespaces/Azure)


---

# module-single-responsibility

**Priority:** HIGH  
**Category:** Module Design

## Why It Matters

Modules that do too much become difficult to understand, test, and reuse. Each module should have a single, well-defined purpose.

## Incorrect

```hcl
# modules/everything/main.tf
# This module does too much

resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr
}

resource "aws_subnet" "public" {
  count  = 3
  vpc_id = aws_vpc.main.id
  # ...
}

resource "aws_eks_cluster" "main" {
  name = var.cluster_name
  # ...
}

resource "aws_rds_cluster" "database" {
  cluster_identifier = var.db_name
  # ...
}

resource "aws_elasticache_cluster" "cache" {
  cluster_id = var.cache_name
  # ...
}

resource "aws_lambda_function" "api" {
  function_name = var.lambda_name
  # ...
}
```

**Problem:** This "god module" handles networking, compute, databases, caching, and serverless. Changes to any component affect the entire module.

## Correct

```hcl
# modules/networking - does ONE thing: creates VPC and subnets
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr
  tags       = var.tags
}

# for_each over the CIDR blocks: removing one block removes only that subnet
resource "aws_subnet" "public" {
  for_each   = toset(var.public_subnet_cidrs)
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value
}

resource "aws_subnet" "private" {
  for_each   = toset(var.private_subnet_cidrs)
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value
}

output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}

output "public_subnet_ids" {
  description = "IDs of the public subnets"
  value       = [for subnet in aws_subnet.public : subnet.id]
}

output "private_subnet_ids" {
  description = "IDs of the private subnets"
  value       = [for subnet in aws_subnet.private : subnet.id]
}
```

```hcl
# modules/eks - does ONE thing: creates Kubernetes cluster
resource "aws_eks_cluster" "main" {
  name     = var.cluster_name
  role_arn = var.cluster_role_arn

  vpc_config {
    subnet_ids = var.subnet_ids
  }
}
```

```hcl
# Root module - composes focused modules together
module "networking" {
  source = "./modules/networking"

  vpc_cidr             = "10.0.0.0/16"
  public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnet_cidrs = ["10.0.11.0/24", "10.0.12.0/24"]
}

module "iam" {
  source = "./modules/iam"

  cluster_name = "myapp-prod"
}

module "eks" {
  source = "./modules/eks"

  cluster_name     = "myapp-prod"
  subnet_ids       = module.networking.private_subnet_ids
  cluster_role_arn = module.iam.eks_cluster_role_arn
}

module "database" {
  source = "./modules/rds"

  db_name    = "myapp-prod"
  vpc_id     = module.networking.vpc_id
  subnet_ids = module.networking.private_subnet_ids
}
```

### Guidelines

1. **One logical component per module** - VPC, EKS cluster, RDS database
2. **Clear inputs and outputs** - Module interface should be obvious
3. **Composable** - Modules should work together via outputs/inputs
4. **Testable** - Each module can be tested independently
5. **Reusable** - Same module works across environments

### Splitting an Existing Module

Moving a resource from one module into another changes its address, and Terraform plans to destroy and recreate it. Add a `moved` block for every resource that moves, and check that the plan shows `has moved to` and `0 to destroy` (see `resource-count-vs-foreach`).

## Additional Context

### Module Size Heuristics

There is no correct number of resources per module. Judge by purpose:

- **Too small:** a thin wrapper around a single resource type that adds no logic. Use the resource directly.
- **Right size:** the resources that together form one component and change together.
- **Too large:** unrelated components, or parts that are owned by different teams or change at different rates.

## References

- [Module Composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition)
- [When to Write a Module](https://developer.hashicorp.com/terraform/language/modules/develop#when-to-write-a-module)


---

# module-versioning

**Priority:** HIGH  
**Category:** Module Design

## Why It Matters

Unpinned module versions can break deployments when upstream changes occur. Always pin module versions for reproducibility and controlled upgrades.

## Incorrect

```hcl
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  # No version constraint - uses latest

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}

module "internal_module" {
  source = "git::https://github.com/org/modules.git//vpc"
  # No ref - uses HEAD of default branch
}
```

**Problem:** Module behavior can change unexpectedly between runs. The dependency lock file does not help here: it records provider versions only, so Terraform selects the newest module version that the constraint allows on every `terraform init` in a fresh working directory.

## Correct

```hcl
# Registry modules - pin the exact version
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.9.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}

# Git modules - pin a tag
module "internal_module" {
  source = "git::https://github.com/org/modules.git//vpc?ref=v1.2.3"
}

# Git with a full commit SHA (a tag can be moved, a commit cannot)
module "internal_module_sha" {
  source = "git::https://github.com/org/modules.git//vpc?ref=0123456789abcdef0123456789abcdef01234567"
}
```

The `version` argument works only for modules from a registry. For Git sources the `ref` in the source address is the only way to select a version.

### Recommended Strategy

- **Third-party modules:** exact `version`, or a commit SHA for Git sources. Nothing else makes the selection reproducible, because module versions are not recorded in the lock file.
- **In-house modules with reliable semantic versioning:** a range is acceptable where automatic patch updates are wanted.

```hcl
# In-house module from a private registry - allow patch updates (2.3.x)
module "service" {
  source  = "app.terraform.io/my-org/service/aws"
  version = "~> 2.3.0"
}
```

Use the same constraint in every environment. To roll a new module version out step by step, promote the version change from one environment to the next instead of keeping a looser constraint in development.

## Additional Context

### Version Constraint Operators

| Operator | Example | Meaning |
|----------|---------|---------|
| `=` | `= 1.2.3` | Exact version |
| `!=` | `!= 1.2.3` | Exclude version |
| `>`, `>=`, `<`, `<=` | `>= 1.2.0` | Comparison |
| `~>` | `~> 1.2.0` | Pessimistic (allows 1.2.x, not 1.3.0) |
| `~>` | `~> 1.2` | Pessimistic (allows 1.x from 1.2, not 2.0) |

### Updating Versions

`.terraform.lock.hcl` records provider versions only. Module versions are fixed only by an exact `version` or by a `?ref=` in the source address.

Use Renovate or Dependabot to raise pinned versions through pull requests. To update by hand, change the version (or the `?ref=`) in the configuration and run:

```bash
# Download the module versions that the configuration now selects; providers stay as locked
terraform init
```

Only a range constraint needs `terraform init -upgrade` to move to a newer matching version, and that command also upgrades providers within their constraints and changes the lock file. `terraform get -update` moves modules only and leaves providers and the lock file alone.

## References

- [Module Sources](https://developer.hashicorp.com/terraform/language/modules/configuration)
- [Version Constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints)
- [Dependency Lock File](https://developer.hashicorp.com/terraform/language/files/dependency-lock)


---

# org-access-control

**Priority:** HIGH  
**Category:** Organization & Workflow

## Why It Matters

Not everyone should be able to modify all infrastructure. Access control ensures changes are made by authorized personnel, protects production environments, and creates accountability.

## Incorrect

```text
# Everyone has admin access to everything
# Shared AWS credentials in wiki
# No distinction between dev and prod access
# Anyone can run terraform apply in production
```

**Problems:**
- No accountability for changes
- Accidental production modifications
- No separation of duties
- Compliance violations

## Correct

### Principle of Least Privilege

Grant minimum permissions required for each role:

| Role | Dev | Staging | Prod |
|------|-----|---------|------|
| Junior Engineer | Apply | Plan only | Read only |
| Senior Engineer | Apply | Apply | Plan + Review |
| Tech Lead | Admin | Admin | Apply |
| Platform Team | Admin | Admin | Admin |

### Separate Credentials Per Environment

```hcl
# dev account
provider "aws" {
  alias   = "dev"
  region  = "us-east-1"
  profile = "company-dev" # Limited permissions
}

# prod account
provider "aws" {
  alias   = "prod"
  region  = "us-east-1"
  profile = "company-prod" # Requires MFA, stricter controls
}
```

### Use IAM Roles, Not Long-Lived Keys

```hcl
# CI/CD assumes role with limited permissions
provider "aws" {
  region = "us-east-1"

  assume_role {
    role_arn     = "arn:aws:iam::123456789012:role/TerraformDeployRole"
    session_name = "terraform-ci"
  }
}
```

### Environment-Specific IAM Policies

```hcl
data "aws_partition" "current" {}

# Role for dev environment - broader permissions
resource "aws_iam_role" "terraform_dev" {
  name = "terraform-dev-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { AWS = "arn:${data.aws_partition.current.partition}:iam::${var.dev_account_id}:root" }
      Action    = "sts:AssumeRole"
    }]
  })
}

# Role for prod environment - restricted permissions
resource "aws_iam_role" "terraform_prod" {
  name = "terraform-prod-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { AWS = "arn:${data.aws_partition.current.partition}:iam::${var.prod_account_id}:root" }
      Action    = "sts:AssumeRole"
      Condition = {
        Bool = { "aws:MultiFactorAuthPresent" = "true" } # Require MFA
      }
    }]
  })
}
```

### Restrict Direct Console/CLI Access

Once Terraform manages infrastructure:

1. Remove direct console access for most users
2. Use Terraform as the single workflow for changes
3. Enable read-only console access for troubleshooting
4. Audit any manual changes

```hcl
# Read-only policy for console access
data "aws_iam_policy_document" "readonly" {
  statement {
    effect = "Allow"
    actions = [
      "ec2:Describe*",
      "rds:Describe*",
      "s3:GetBucket*",
      "s3:List*"
    ]
    resources = ["*"]
  }
}
```

IAM denies everything that is not allowed, so a read-only policy needs no `Deny` statement. An explicit `Deny` on `ec2:*` would override the `Allow` on `ec2:Describe*` and block the reads as well. The AWS managed policy `arn:aws:iam::aws:policy/ReadOnlyAccess` covers all services, but it also allows reading S3 objects, which includes Terraform state.

### Git Branch Protection

```text
# .github/CODEOWNERS
# Require review from the platform team for production changes
*prod* @myorg/platform-team
# Require review for shared modules
**/modules/** @myorg/platform-team @myorg/senior-engineers
```

Teams are written as `@org/team-name` and need write access to the repository. GitHub enforces these reviews only when the branch protection rule "Require review from Code Owners" is enabled.

### CI/CD Access Control

```yaml
# Excerpt from a GitHub Actions workflow: each job is bound to an environment.
# Protection rules (required reviewers, allowed branches) and the secrets and
# variables of an environment are configured in the repository settings.
jobs:
  deploy-dev:
    environment: dev # no protection rules
    runs-on: ubuntu-latest
    steps:
      - run: echo "plan and apply dev" # ...

  deploy-prod:
    needs: deploy-dev
    environment: prod # required reviewers must approve before the job starts
    runs-on: ubuntu-latest
    steps:
      - run: echo "plan and apply prod" # ...
```

Required reviewers on a private repository need GitHub Enterprise. On GitHub Free, Pro and Team they are available only for public repositories, and without them the `deploy-prod` job starts without approval.

See `org-change-workflow` for a complete workflow.

### Multi-Account Strategy

```text
Organization
├── Management Account (billing, organization policies)
├── Security Account (audit logs, security tools)
├── Shared Services Account (CI/CD, artifact storage)
├── Dev Account (development workloads)
├── Staging Account (pre-production testing)
└── Prod Account (production workloads)
```

## Additional Context

### Backend Options with Access Control

Restrict who can read and write state. State contains every attribute of every resource, including secrets.

- **S3 + IAM** - AWS-native, use IAM policies
- **GCS + IAM** - GCP-native, use IAM policies
- **Azure Blob + RBAC** - Azure-native
- **HCP Terraform / Terraform Enterprise** - Built-in team permissions per workspace

## References

- [AWS Multi-Account Strategy](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices.html)
- [HashiCorp Access Control Recommendations](https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices/part1#personas-responsibilities-and-desired-user-experiences)


---

# org-audit-logging

**Priority:** MEDIUM-HIGH  
**Category:** Organization & Workflow

## Why It Matters

Audit logs provide accountability, support troubleshooting, enable compliance, and help with security investigations. Track all infrastructure changes and who made them.

## Incorrect

```text
# No logging in place
# "Who changed the security group last week?"
# "I don't know, check with everyone on the team"

# Manual changelog
# Shared doc that nobody updates consistently
```

**Problems:**
- Can't determine who made changes
- Can't troubleshoot issues
- Compliance violations
- Security blind spots

## Correct

### Layer 1: Version Control History

```bash
# Git log shows who changed infrastructure code
git log --oneline --all -- '*.tf'

# Show changes for specific file
git log -p -- modules/networking/main.tf

# Find who introduced a specific change
git blame main.tf
```

### Layer 2: Cloud Provider Audit Logs

```hcl
# AWS CloudTrail
resource "aws_cloudtrail" "main" {
  name                          = "infrastructure-audit"
  s3_bucket_name                = aws_s3_bucket.cloudtrail.id
  include_global_service_events = true
  is_multi_region_trail         = true
  enable_log_file_validation    = true

  event_selector {
    read_write_type           = "All"
    include_management_events = true
  }
}

# GCP Cloud Audit Logs: Admin Activity logs are always on.
# Data Access logs are off by default; this enables them for all services.
resource "google_project_iam_audit_config" "all" {
  project = var.project_id
  service = "allServices"

  audit_log_config {
    log_type = "ADMIN_READ"
  }
  audit_log_config {
    log_type = "DATA_READ"
  }
  audit_log_config {
    log_type = "DATA_WRITE"
  }
}

# Azure Activity Log
resource "azurerm_monitor_diagnostic_setting" "activity_log" {
  name               = "activity-log-to-storage"
  target_resource_id = data.azurerm_subscription.current.id
  storage_account_id = azurerm_storage_account.audit.id

  enabled_log {
    category = "Administrative"
  }
  enabled_log {
    category = "Security"
  }
}
```

### Layer 3: Terraform State Changes

```hcl
# Enable versioning on state bucket
resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.terraform_state.id

  versioning_configuration {
    status = "Enabled"
  }
}

# Log access to state bucket
resource "aws_s3_bucket_logging" "state" {
  bucket = aws_s3_bucket.terraform_state.id

  target_bucket = aws_s3_bucket.logs.id
  target_prefix = "state-access-logs/"
}
```

### Layer 4: CI/CD Pipeline Logs

```yaml
# Excerpt from the steps of a GitHub Actions apply job.
# The run log records who triggered the run, the commit, and the full output.
- name: Log deployment info
  run: |
    echo "Deployer: ${{ github.actor }}"
    echo "Commit: ${{ github.sha }}"
    echo "Ref: ${{ github.ref }}"
    echo "Timestamp: $(date -u +%Y-%m-%dT%H:%M:%SZ)"

- name: Terraform Apply
  run: terraform apply -input=false tfplan
```

The CI run log and the cloud provider audit log are the audit record of an apply. Do not build one inside the configuration with `null_resource` and `local-exec`: a `timestamp()` trigger produces a change on every plan, and the file is written to the disk of a runner that is discarded.

### Centralized Logging

```hcl
# Send CloudTrail to CloudWatch Logs
resource "aws_cloudtrail" "main" {
  enable_log_file_validation = true
  # ...
  cloud_watch_logs_group_arn = "${aws_cloudwatch_log_group.cloudtrail.arn}:*"
  cloud_watch_logs_role_arn  = aws_iam_role.cloudtrail.arn
}

# The alarm needs a metric. This filter creates it from the CloudTrail log group.
resource "aws_cloudwatch_log_metric_filter" "unauthorized_api_calls" {
  name           = "unauthorized-api-calls"
  log_group_name = aws_cloudwatch_log_group.cloudtrail.name
  pattern        = "{ ($.errorCode = \"*UnauthorizedOperation\") || ($.errorCode = \"AccessDenied*\") }"

  metric_transformation {
    name      = "UnauthorizedAPICalls"
    namespace = "CloudTrailMetrics"
    value     = "1"
  }
}

# Create alerts for important events
resource "aws_cloudwatch_metric_alarm" "unauthorized_api_calls" {
  alarm_name          = "unauthorized-api-calls"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = aws_cloudwatch_log_metric_filter.unauthorized_api_calls.metric_transformation[0].name
  namespace           = aws_cloudwatch_log_metric_filter.unauthorized_api_calls.metric_transformation[0].namespace
  period              = 300
  statistic           = "Sum"
  threshold           = 0
  treat_missing_data  = "notBreaching"
  alarm_description   = "Unauthorized API calls detected"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

### Log Retention

```hcl
# Retain logs for compliance
resource "aws_cloudwatch_log_group" "terraform" {
  name              = "/terraform/deployments"
  retention_in_days = 365 # Adjust based on compliance requirements
}

resource "aws_s3_bucket_lifecycle_configuration" "audit_logs" {
  bucket = aws_s3_bucket.audit_logs.id

  rule {
    id     = "archive-old-logs"
    status = "Enabled"

    transition {
      days          = 90
      storage_class = "GLACIER"
    }

    expiration {
      days = 2555 # 7 years for compliance
    }
  }
}
```

### Query Audit Logs

```bash
# AWS CloudTrail - find who added security group ingress rules in the last 7 days
# (GNU date; on macOS use: date -u -v-7d +%Y-%m-%dT%H:%M:%SZ)
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
  --start-time "$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --query 'Events[].[EventTime,Username,EventName]' \
  --output table

# Find EC2 changes of the last 7 days that were made through Terraform or OpenTofu
# (write events only, selected by user agent)
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=ec2.amazonaws.com \
  --start-time "$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --output json \
  | jq '.Events[] | select((.CloudTrailEvent | fromjson) as $e | $e.readOnly == false and (($e.userAgent // "") | test("terraform-provider-aws")))'
```

The first command finds `AuthorizeSecurityGroupIngress` only. Rules are also changed by `RevokeSecurityGroupIngress`, `AuthorizeSecurityGroupEgress`, `RevokeSecurityGroupEgress` and `ModifySecurityGroupRules`: run the lookup once per event name. Without `--start-time`, `lookup-events` pages through all 90 days at two requests per second.

`lookup-events` searches management events of the last 90 days in one Region. For older events, query the trail's S3 bucket with Athena or use CloudTrail Lake.

## Additional Context

### What to Track

| Event | Source | Retention |
|-------|--------|-----------|
| Code changes | Git | Forever |
| API calls | CloudTrail / Cloud Audit Logs / Azure Activity Log | 1-7 years |
| State changes | S3 versioning | 1 year |
| Pipeline runs | CI/CD logs | 90 days |
| Access attempts | CloudTrail | 1 year |

## References

- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/)
- [GCP Audit Logs](https://docs.cloud.google.com/logging/docs/audit)
- [Azure Activity Logs](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log)


---

# org-change-workflow

**Priority:** HIGH  
**Category:** Organization & Workflow

## Why It Matters

A formal change workflow minimizes disruption, enables rollbacks, prevents conflicts, and creates audit trails. Changes to infrastructure should follow a predictable, reviewable process.

## Incorrect

```bash
# Edit and apply from a laptop, straight to production
cd terraform/
vim main.tf
terraform apply -auto-approve
```

**Problems:**
- No review before changes
- No record of what changed
- Can't roll back easily
- Conflicts between team members

## Correct

Every change goes through the same steps: branch, pull request, automated checks, a plan that reviewers read, approval, merge, and an apply that runs in CI with the plan that was reviewed.

### Branch and Pull Request

```bash
# 1. Create a branch
git switch -c feature/add-redis-cache

# 2. Edit, then format and validate
terraform fmt -recursive
terraform validate

# 3. Commit only the files you changed and push
git add main.tf variables.tf
git commit -m "Add Redis cache for session storage"
git push -u origin feature/add-redis-cache

# 4. Open a pull request. CI posts the plan as a comment.
# 5. Reviewers read the plan and approve. Merge to main.
# 6. CI applies on main after approval of the production environment.
```

Do not commit saved plan files (`tfplan`): they contain resolved values, including secrets. See `org-version-control` for the `.gitignore`.

### Pull Request Template

```markdown
<!-- .github/pull_request_template.md -->
## Description
<!-- What infrastructure changes does this PR make? -->

## Motivation
<!-- Why are these changes needed? -->

## Checklist
- [ ] The plan comment posted by CI has been reviewed
- [ ] No secrets in code or tfvars
- [ ] Documentation updated (if needed)
- [ ] Applied in dev first

## Rollback Plan
<!-- How to revert if something goes wrong -->
```

### GitHub Actions

One workflow covers pull requests and merges. On a pull request it validates, scans, plans, and posts the plan. On a push to `main` it plans again, waits for approval of the `production` environment, and applies the plan file produced in that run.

```yaml
# .github/workflows/terraform.yml
#
# Assumptions:
# - The root module is at the repository root and uses a remote backend (S3 here).
# - .terraform.lock.hcl and prod.tfvars are committed.
# - AWS_PLAN_ROLE_ARN and AWS_APPLY_ROLE_ARN are Actions variables that hold the
#   ARNs of two IAM roles which trust GitHub's OIDC provider.
# - The "production" environment has required reviewers. On a private repository
#   this needs GitHub Enterprise (see the notes below the workflow).
name: Terraform

on:
  pull_request:
    paths:
      - '**.tf'
      - '**.tfvars'
      - '**.tftpl'
      - '**.tftest.hcl'
      - '**.terraform.lock.hcl'
      - 'policy/**'
      - '.trivyignore'
      - '.github/workflows/terraform.yml'
  push:
    branches: [main]
    paths: # same list as for pull_request
      - '**.tf'
      - '**.tfvars'
      - '**.tftpl'
      - '**.tftest.hcl'
      - '**.terraform.lock.hcl'
      - 'policy/**'
      - '.trivyignore'
      - '.github/workflows/terraform.yml'

permissions:
  contents: read

concurrency:
  group: terraform-${{ github.ref }}
  cancel-in-progress: false

env:
  TF_VERSION: "1.17.2"
  TF_IN_AUTOMATION: "true"
  AWS_REGION: us-east-1

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Check formatting
        run: terraform fmt -check -recursive -diff

      - name: Init without backend
        run: terraform init -backend=false -input=false

      - name: Validate
        run: terraform validate

  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Scan configuration with Trivy
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          scan-type: config
          version: v0.76.2   # Trivy release that the action installs
          scan-ref: .
          tf-vars: prod.tfvars
          severity: HIGH,CRITICAL
          exit-code: '1'

  plan:
    needs: [validate, scan]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write        # request the OIDC token for AWS
      pull-requests: write   # post the plan comment
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: ${{ env.TF_VERSION }}
          terraform_wrapper: false

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_PLAN_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Init
        run: terraform init -input=false

      - name: Plan
        run: terraform plan -input=false -var-file=prod.tfvars -out=tfplan

      - name: Render plan as text
        run: terraform show -no-color tfplan > plan.txt

      - name: Comment plan on pull request
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v9
        with:
          script: |
            const fs = require('fs');
            const fence = '`'.repeat(3);
            let plan = fs.readFileSync('plan.txt', 'utf8');
            if (plan.length > 60000) {
              plan = plan.slice(0, 60000) + '\n... truncated, see the workflow run for the full plan';
            }
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `#### Terraform plan\n\n${fence}text\n${plan}\n${fence}`,
            });

      - name: Upload plan file
        if: github.event_name == 'push'
        uses: actions/upload-artifact@v7
        with:
          name: tfplan
          path: tfplan
          if-no-files-found: error
          retention-days: 1

  apply:
    if: github.event_name == 'push'
    needs: plan
    runs-on: ubuntu-latest
    environment: production   # the job waits here for a required reviewer
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: ${{ env.TF_VERSION }}
          terraform_wrapper: false

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_APPLY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - uses: actions/download-artifact@v8
        with:
          name: tfplan

      - name: Init
        run: terraform init -input=false

      - name: Apply the reviewed plan
        run: terraform apply -input=false tfplan
```

Notes on this workflow:

- Required reviewers on a private repository need GitHub Enterprise. On GitHub Free, Pro and Team they are available only for public repositories. Without them the `apply` job starts as soon as `plan` has finished, without approval. On those plans, remove the `apply` job from this workflow and apply from a separate workflow that is started by hand (`on: workflow_dispatch`) and creates its own plan.
- The `paths` filters list every file type that changes the plan or the checks: Terraform files, variable files, templates read with `templatefile()` (`*.tftpl`), test files, the lock file, the Conftest policies and `.trivyignore`. Add other files that the configuration reads with `file()`. A change to a file that no pattern matches gets no plan and no apply.
- `permissions: id-token: write` is required for `role-to-assume`. Without it the OIDC token request fails.
- `terraform_wrapper: false` makes `terraform show` write only the plan to `plan.txt`. The comment step reads that file; it does not depend on step outputs.
- The plan role needs read access to the infrastructure and read/write access to the state lock. Its trust policy must accept two subjects, because the `plan` job runs for pull requests and for pushes to `main`: `repo:myorg/myrepo:pull_request` and `repo:myorg/myrepo:ref:refs/heads/main` (use `StringEquals` with a list of both). Only the apply role can change infrastructure, and its trust policy accepts only `repo:myorg/myrepo:environment:production`. Repositories created, renamed or transferred after 2026-07-15 send `repo:myorg@<owner id>/myrepo@<repo id>:...` instead. See `security-credentials` for the format and both trust policies.
- The reviewer of the `production` environment reads the plan in the log of the `plan` job of the same run. `apply` applies that exact file. If the state changed in between, Terraform rejects the plan as stale and the run must be repeated.
- A saved plan contains resolved values in clear text, and everyone with read access to the repository can download workflow artifacts. Keep the retention short, and do not use this pattern in a public repository.
- The plan artifact expires after one day. Approve within that time, or re-run the workflow to get a fresh plan. While a run waits for approval, the newest later run on `main` waits in the concurrency group and older waiting runs are cancelled. Set `queue: max` in the `concurrency` block to keep up to 100 waiting runs.
- Enable "Require branches to be up to date before merging" on `main` so that the plan reviewed in the pull request matches the plan produced after the merge. This setting needs required status checks. If the jobs of this workflow are required status checks, remove the `paths` filters, otherwise pull requests that change no Terraform file cannot be merged.
- Pull requests from forks get a read-only token without OIDC: the `plan` job fails for them. Plan such changes from a branch in the repository.
- For OpenTofu, replace the setup step with `opentofu/setup-opentofu@v2` (inputs `tofu_version` and `tofu_wrapper`) and call `tofu` instead of `terraform`.
- A tag of a third-party action can be moved to another commit. In repositories with deploy credentials, pin third-party actions to the commit SHA of the release and let Dependabot or Renovate update it.

### GitLab CI

```yaml
# .gitlab-ci.yml
#
# Assumptions:
# - The root module is at the repository root and uses a remote backend (S3 here).
# - .terraform.lock.hcl and prod.tfvars are committed.
# - AWS_PLAN_ROLE_ARN and AWS_APPLY_ROLE_ARN are CI/CD variables that hold the
#   ARNs of two IAM roles which trust the GitLab OIDC provider. AWS_REGION is
#   set as a CI/CD variable too.
# - "production" is a protected environment (GitLab Premium or Ultimate, see below).
stages:
  - validate
  - plan
  - apply

default:
  image:
    name: hashicorp/terraform:1.17.2
    entrypoint: [""]   # the image's entrypoint is "terraform"; GitLab needs a shell

variables:
  TF_IN_AUTOMATION: "true"
  AWS_WEB_IDENTITY_TOKEN_FILE: /tmp/web-identity-token

.aws_oidc:
  id_tokens:
    AWS_ID_TOKEN:
      aud: https://gitlab.com   # must match the audience of the IAM OIDC provider
  before_script:
    - echo "$AWS_ID_TOKEN" > "$AWS_WEB_IDENTITY_TOKEN_FILE"
    - terraform init -input=false

validate:
  stage: validate
  script:
    - terraform fmt -check -recursive -diff
    - terraform init -backend=false -input=false
    - terraform validate
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

scan:
  stage: validate
  image:
    name: aquasec/trivy:0.76.2
    entrypoint: [""]
  script:
    - trivy config --severity HIGH,CRITICAL --exit-code 1 --tf-vars prod.tfvars .
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

plan:
  stage: plan
  extends: .aws_oidc
  variables:
    AWS_ROLE_ARN: $AWS_PLAN_ROLE_ARN   # read-only role
  script:
    - terraform plan -input=false -var-file=prod.tfvars -out=plan.cache
  artifacts:
    paths:
      - plan.cache
    expire_in: 1 day
    access: developer
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

apply:
  stage: apply
  extends: .aws_oidc
  needs: [plan]   # downloads plan.cache from the plan job of the same pipeline
  variables:
    AWS_ROLE_ARN: $AWS_APPLY_ROLE_ARN   # the only role that can change infrastructure
  script:
    - terraform apply -input=false plan.cache
  environment:
    name: production
  resource_group: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

`plan` runs in merge request pipelines and on the default branch. `apply` exists only on the default branch, so the `plan.cache` it applies always comes from the same pipeline. The AWS provider and the S3 backend read `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE` from the environment and assume the role with the ID token.

Each job sets `AWS_ROLE_ARN` to its own role. The subject of the ID token is `project_path:mygroup/myproject:ref_type:branch:ref:<branch>`. The `apply` job runs on the default branch (`$CI_DEFAULT_BRANCH`), so the branch in the apply role's trust policy must be that branch. The examples assume it is `main`; with another default branch the job starts and then fails at `sts:AssumeRoleWithWebIdentity`. The apply role's trust policy accepts only `project_path:mygroup/myproject:ref_type:branch:ref:main`. The plan role is read-only (plus read/write access to the state lock) and can accept any branch of the project. With one shared role, everyone who can push a branch could change `.gitlab-ci.yml` and apply with it: the protected environment protects the job, not the role.

The IAM OIDC provider and the two trust policies. The condition keys are `gitlab.com:aud` and `gitlab.com:sub`; for a self-managed instance the prefix is the host name of the instance.

```hcl
resource "aws_iam_openid_connect_provider" "gitlab" {
  url            = "https://gitlab.com"
  client_id_list = ["https://gitlab.com"] # the aud of id_tokens in .gitlab-ci.yml
}

# Apply role: only pipelines on the main branch
resource "aws_iam_role" "gitlab_apply" {
  name = "GitLabApply"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.gitlab.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "gitlab.com:aud" = "https://gitlab.com"
          # The branch must be the project's default branch, which is what the apply job runs on
          "gitlab.com:sub" = "project_path:mygroup/myproject:ref_type:branch:ref:main"
        }
      }
    }]
  })
}

# Plan role: any branch of the project, attach read-only permissions only
resource "aws_iam_role" "gitlab_plan" {
  name = "GitLabPlan"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.gitlab.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "gitlab.com:aud" = "https://gitlab.com"
        }
        StringLike = {
          "gitlab.com:sub" = "project_path:mygroup/myproject:ref_type:branch:ref:*"
        }
      }
    }]
  })
}
```

On GitLab.com, AWS also supports the condition keys `gitlab.com:namespace_id` and `gitlab.com:project_id`. Add them to both policies: the numeric IDs do not change when the group or project is renamed.

Protected environments need GitLab Premium or Ultimate. On GitLab Free, protect the default branch instead: only users who are allowed to merge or push to a protected branch can run the manual `apply` job on it.

For OpenTofu, replace `terraform` with `tofu` in all jobs and use an image that contains the `tofu` binary. OpenTofu publishes no image for direct use since version 1.10: build one that copies `/usr/local/bin/tofu` from `ghcr.io/opentofu/opentofu:1.13.10-minimal`.

### Atlantis

Atlantis plans when a pull request is opened or updated and applies when someone comments `atlantis apply`, before the merge.

```yaml
# atlantis.yaml (repository root)
version: 3
projects:
  - name: infrastructure
    dir: .
    workflow: prod
    autoplan:
      enabled: true
      # Relative to dir. "*.tf*" also matches .tfvars, .tftpl and .tftest.hcl
      when_modified: ["**/*.tf*", "**/.terraform.lock.hcl"]
    apply_requirements: [approved, mergeable]

workflows:
  prod:
    plan:
      steps:
        - init
        - plan:
            extra_args: ["-var-file=prod.tfvars"]
    apply:
      steps:
        - apply
```

`workflow`, `workflows` and `apply_requirements` are restricted keys. Atlantis rejects them in `atlantis.yaml` unless the server-side repo config allows them:

```yaml
# repos.yaml (server side, passed with --repo-config)
repos:
  - id: github.com/myorg/infrastructure
    allowed_overrides: [workflow, apply_requirements]
    allow_custom_workflows: true
```

A custom `run` step that needs the plan must use the paths Atlantis provides, for example `terraform show -json $PLANFILE > $SHOWFILE`.

`when_modified` uses `.dockerignore` syntax, and its paths are relative to the project directory. A pattern without `**/`, such as `*.tf`, matches only files directly in that directory and skips `modules/web-service/main.tf`.

For OpenTofu, set `terraform_distribution: opentofu` in the project (Atlantis 0.33.0 or later), or start the server with `--default-tf-distribution=opentofu`.

## Additional Context

### Cost Estimate on Pull Requests

Optional job for the GitHub Actions workflow above. It needs an `INFRACOST_API_KEY` secret. The `diff` action compares two checkouts and posts a comment; it does not need a Terraform plan or cloud credentials.

```yaml
# Add under "jobs:" in .github/workflows/terraform.yml
cost:
  if: github.event_name == 'pull_request'
  runs-on: ubuntu-latest
  permissions:
    contents: read
    pull-requests: write
  steps:
    - uses: actions/checkout@v7
      with:
        path: head

    - uses: actions/checkout@v7
      with:
        ref: ${{ github.event.pull_request.base.ref }}
        path: base

    - uses: infracost/actions/diff@v5
      with:
        api-key: ${{ secrets.INFRACOST_API_KEY }}
        base-path: base
        head-path: head
```

### Environment Promotion

Apply the same commit to dev, then staging, then production. Each environment has its own state, its own tfvars file, and its own credentials. Dev and staging can apply without approval; production requires a reviewer. Required reviewers (GitHub) and protected environments (GitLab) are not available on every plan, as described above. With several environments, run the `plan` and `apply` jobs once per environment (a job matrix or one workflow per environment) and make production depend on staging.

### Rollback

```bash
# Revert the commit and send the revert through the same workflow
git switch -c revert/add-redis-cache
git revert "$COMMIT_SHA"   # for a merge commit add: -m 1
git push -u origin revert/add-redis-cache
# Open a pull request, review the plan, merge. CI applies the previous configuration.
```

Never roll back by restoring an old state file. State records what exists; restoring an old copy does not change the infrastructure and makes Terraform lose track of resources created since. Restore state from bucket versioning only to repair a corrupted state. A revert cannot bring back destroyed data: restore databases and volumes from backups.

### Four Levels of Maturity

| Level | Practice |
|-------|----------|
| Manual | Changes via console/CLI, no tracking |
| Semi-automated | Some IaC, inconsistent processes |
| Infrastructure as Code | All changes via Terraform, VCS, reviews |
| Collaborative IaC | Delegation, access control, automated promotion |

## References

- [HashiCorp Change Workflow](https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices/part2#your-current-change-control-workflow)
- [GitHub Actions: OpenID Connect in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [GitLab CI/CD: OpenID Connect in AWS](https://docs.gitlab.com/ci/cloud_services/aws/)
- [Atlantis Repo Level atlantis.yaml](https://www.runatlantis.io/docs/repo-level-atlantis-yaml)
- [GitOps Principles](https://opengitops.dev/)


---

# org-version-control

**Priority:** CRITICAL  
**Category:** Organization & Workflow

## Why It Matters

Version control provides a complete history of infrastructure changes, enables collaboration, supports code review, and allows rollback to previous states. All Terraform code should be in version control.

## Incorrect

```text
# Terraform code stored locally or on shared drives
/shared-drive/terraform/
├── main.tf
├── main-backup.tf
├── main-old.tf
└── main-DONT-USE.tf

# Code shared via email or chat
# No history of who changed what and when
```

**Problems:**
- No audit trail of changes
- No way to roll back
- Conflicts when multiple people edit
- No code review process

## Correct

### Use Git for All Terraform Code

```bash
# Every configuration in version control
git init -b main
git add .gitignore main.tf variables.tf outputs.tf versions.tf .terraform.lock.hcl
git commit -m "Initial infrastructure configuration"
git remote add origin git@github.com:myorg/infrastructure.git
git push -u origin main
```

### Repository Organization

There are multiple valid approaches to organizing Terraform repositories:

- **Monorepo** - All infrastructure in one repository
- **Polyrepo** - Separate repositories per component or team
- **Hybrid** - Shared modules in one repo, configurations in separate repos

Choose the approach that fits your organization's needs. The key principles are:
- Code is versioned and auditable
- Teams can collaborate with code review
- Changes can be rolled back

### Branch Strategy

```bash
# Feature branch workflow
git checkout -b feature/add-cache-layer
# Make changes, then stage only the files you changed
git add main.tf variables.tf
git commit -m "Add ElastiCache for session storage"
git push origin feature/add-cache-layer
# Create pull request for review
```

### Protect Main Branch

Configure branch protection rules:
- Require pull request reviews before merging
- Require status checks to pass (CI/CD)
- Require conversation resolution
- Do not allow force pushes

### Commit Message Guidelines

```bash
# Good commit messages
git commit -m "Add RDS read replica for reporting queries

- Creates read replica in us-east-1b
- Configures security group for app servers
- Updates outputs for connection string

Refs: INFRA-1234"

# Bad commit messages
git commit -m "updates"
git commit -m "fix"
git commit -m "wip"
```

## Additional Context

### .gitignore for Terraform

Ignore local working files, state, saved plans and their renderings, debug logs, credentials, and variable files that Terraform loads automatically. Create the `.gitignore` before the first commit, and stage files by name instead of with `git add .`: plan files, logs and pulled state are easy to commit by accident. Commit non-secret per-environment variable files such as `dev.tfvars` and `prod.tfvars`: CI passes them with `-var-file`. Never put secrets in tfvars files.

```gitignore
# Local .terraform directories
**/.terraform/*

# State files and the local state lock
*.tfstate
*.tfstate.*
.terraform.tfstate.lock.info

# Saved plan files and their text or JSON renderings
# (contain resolved values, including secrets)
tfplan
*.tfplan
tfplan.json
*.tfplan.json
plan.cache
plan.txt

# Debug logs and pulled state (can contain secrets)
*.log
state.json

# Override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# CLI config files
.terraformrc
terraform.rc

# Variable files that Terraform loads automatically, and local secret files.
# Per-environment files such as dev.tfvars and prod.tfvars are committed.
terraform.tfvars
terraform.tfvars.json
*.auto.tfvars
*.auto.tfvars.json
secret*.tfvars

# Credentials and keys
.env
.env.*
!.env.example
credentials
!credentials/
credentials.json
credentials.ini
*.pem
*.key

# Do NOT ignore .terraform.lock.hcl: the lock file is committed.
```

### Lock File Management

```bash
# Commit the lock file for reproducibility
git add .terraform.lock.hcl
git commit -m "Update provider lock file"

# When updating providers
terraform init -upgrade
git add .terraform.lock.hcl
git commit -m "Upgrade AWS provider to 6.74.0"
```

## References

- [Part 3.2: Move from semi-automation to infrastructure as code](https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices/part3.2)
- [Git Workflow Strategies](https://www.atlassian.com/git/tutorials/comparing-workflows)


---

# org-workspaces

**Priority:** HIGH  
**Category:** Organization & Workflow

## Why It Matters

Organizing infrastructure into workspaces enables delegation, controls blast radius, and supports environment promotion. Each workspace should represent one environment of one infrastructure component.

In this rule, "workspace" means one independent state: an HCP Terraform workspace, a root module with its own backend key, or a Terramate stack. It does not mean a Terraform CLI workspace (`terraform workspace`), which is a different feature (see below).

```text
Terraform configurations × environments = workspaces
```

## Incorrect

```hcl
# One giant workspace managing everything
# terraform-monolith/
#   - VPC
#   - EKS cluster
#   - RDS database
#   - ElastiCache
#   - Lambda functions
#   - S3 buckets
#   - IAM roles
#   All in one state file for all environments
```

**Problems:**
- Single point of failure
- Long plan/apply times
- Can't delegate ownership
- Risk of accidental destruction
- State file conflicts

## Correct

### Split by Component and Environment

```text
# Workspace naming: {component}-{environment}
networking-dev
networking-staging
networking-prod

eks-cluster-dev
eks-cluster-staging
eks-cluster-prod

database-dev
database-staging
database-prod

app-frontend-dev
app-frontend-staging
app-frontend-prod
```

### Same Code, Different Variables

Differences between environments are variable values, not conditions on the environment name.

```hcl
# variables.tf
variable "environment" {
  type        = string
  description = "Environment name (dev, staging, prod)"
}

variable "instance_count" {
  type        = number
  description = "Number of instances"
}

variable "instance_type" {
  type        = string
  description = "EC2 instance type"
}

variable "ami_id" {
  type        = string
  description = "AMI for the application instances"
}

# main.tf - same code for all environments
resource "aws_instance" "app" {
  count         = var.instance_count
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Environment = var.environment
  }
}
```

```hcl
# dev.tfvars
environment    = "dev"
instance_count = 1
instance_type  = "t3.micro"
ami_id         = "ami-0123456789abcdef0"
```

```hcl
# prod.tfvars
environment    = "prod"
instance_count = 3
instance_type  = "m5.large"
ami_id         = "ami-0123456789abcdef0"
```

Commit these per-environment files and pass one with `-var-file`. They must not contain secrets.

### State Backend Per Workspace

Every workspace has its own state key. The simplest layout is one root module directory per component and environment, each with a literal key, that calls shared modules:

```hcl
# networking/dev/backend.tf
terraform {
  backend "s3" {
    bucket       = "my-terraform-state"
    key          = "networking-dev/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
  }
}
```

To share one directory between environments, leave the key out of the backend block and pass it at init time (partial configuration):

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state"
    region       = "us-east-1"
    use_lockfile = true
    # key is set with -backend-config
  }
}
```

```bash
terraform init -reconfigure -backend-config="key=networking-dev/terraform.tfstate"
terraform plan -var-file=dev.tfvars
```

In Terraform, a backend block cannot refer to variables, locals, or data sources, so `key = "networking-${var.environment}/..."` is an error. OpenTofu 1.8 or later accepts variables and locals in the backend block, as long as they do not depend on state.

### Dependencies Between Workspaces

Prefer looking up the other workspace's resources with data sources, or reading values it published for consumers (for example SSM parameters). The reader then needs access only to those values.

```hcl
# In the eks-cluster configuration: find the subnets created by the networking workspace
data "aws_vpc" "main" {
  filter {
    name   = "tag:Name"
    values = ["${var.project}-${var.environment}"]
  }
}

data "aws_subnets" "private" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }

  filter {
    name   = "tag:Tier"
    values = ["private"]
  }
}

resource "aws_eks_cluster" "main" {
  name     = "${var.project}-${var.environment}"
  role_arn = var.cluster_role_arn

  vpc_config {
    subnet_ids = data.aws_subnets.private.ids
  }
}
```

`terraform_remote_state` also works, but it has a cost: only root-level outputs are exposed, and whoever runs the consuming configuration needs read access to the entire state snapshot of the other workspace, which often contains sensitive values.

```hcl
data "terraform_remote_state" "networking" {
  backend = "s3"

  config = {
    bucket = "my-terraform-state"
    key    = "networking-${var.environment}/terraform.tfstate"
    region = "us-east-1"
  }
}

# Use as: data.terraform_remote_state.networking.outputs.private_subnet_ids
```

On HCP Terraform, use the `tfe_outputs` data source instead. It does not require full access to the other workspace's state.

## Additional Context

### Terraform CLI Workspaces Are Not a Substitute

`terraform workspace new dev` creates a second state for the same directory in the same backend, with the same credentials and access controls. HashiCorp documents CLI workspaces as different from HCP Terraform workspaces and as not appropriate for system decomposition or for deployments that require separate credentials and access controls. Do not use them to separate dev, staging, and prod. They fit short-lived copies of one configuration, for example a temporary test deployment of a feature branch.

### Workspace Sizing

Split a workspace when one of these is true:

- Different teams own different parts of it
- Parts change at different rates (network and DNS rarely, applications daily)
- A failed or mistaken apply in one part must not be able to touch another part (blast radius)
- Plans take long enough that people skip reading them

Do not split down to a few resources per workspace: every boundary adds a dependency that has to be passed between workspaces and an ordering between applies.

### Benefits

1. **Blast radius** - Mistakes only affect one component/environment
2. **Delegation** - Different teams own different workspaces
3. **Parallelism** - Teams work independently
4. **Promotion** - Changes flow dev → staging → prod
5. **Auditing** - Clear history per component

## References

- [Workspace Structure](https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices/part1#the-recommended-terraform-workspace-structure)
- [Remote State](https://developer.hashicorp.com/terraform/language/state/remote-state-data)
- [Backend Configuration](https://developer.hashicorp.com/terraform/language/backend)
- [CLI Workspaces](https://developer.hashicorp.com/terraform/cli/workspaces)


---

# output-descriptions

**Priority:** MEDIUM  
**Category:** Variable & Output Patterns

## Why It Matters

Output descriptions document what data is available from a module and how to use it. They appear in generated documentation and help users understand module interfaces. Descriptions must be literal strings; references and interpolation are not allowed.

## Incorrect

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_ids" {
  value = aws_subnet.private[*].id
}

output "endpoint" {
  value = aws_db_instance.main.endpoint
}
```

**Problem:** Users must read source code to understand what each output provides.

## Correct

```hcl
# Argument order from the Terraform style guide: description, value, sensitive.
# The guide also lists an output `type` first. OpenTofu 1.13 rejects that argument,
# so leave it out of code that both tools read.
output "vpc_id" {
  description = "The ID of the VPC"
  value       = aws_vpc.main.id
}

output "subnet_ids" {
  description = "List of private subnet IDs"
  value       = [for subnet in aws_subnet.private : subnet.id]
}

output "endpoint" {
  description = "The connection endpoint in address:port format"
  value       = aws_db_instance.main.endpoint
}
```

## Use Symmetrical Names

Name outputs after the attribute they expose, and use one convention per module:

- A module that manages several resources uses `<resource>_<attribute>`, for example `user_arn` and `role_arn`.
- A module that wraps a single resource can use the bare attribute name, for example `arn` and `name`.

```hcl
# Good - <resource>_<attribute>, using the attribute names of aws_iam_user
output "user_arn" {
  description = "The ARN of the IAM user"
  value       = aws_iam_user.this.arn
}

output "user_name" {
  description = "The name of the IAM user"
  value       = aws_iam_user.this.name
}

output "user_unique_id" {
  description = "The unique ID assigned by AWS"
  value       = aws_iam_user.this.unique_id
}
```

```hcl
# Bad - mixes conventions and renames attributes
output "arn" { # Bare attribute name next to prefixed outputs
  value = aws_iam_user.this.arn
}

output "username" { # Doesn't match the 'name' attribute
  value = aws_iam_user.this.name
}

output "user_id" { # Doesn't match the 'unique_id' attribute
  value = aws_iam_user.this.unique_id
}
```

## Export Full Resource Objects

A module can export an entire resource alongside specific attributes, so callers can reach attributes the module author did not anticipate:

```hcl
# Specific commonly-used outputs
output "instance_id" {
  description = "The ID of the EC2 instance"
  value       = aws_instance.web.id
}

output "instance_public_ip" {
  description = "The public IP address of the instance"
  value       = aws_instance.web.public_ip
}

# Full resource for advanced use cases
output "instance" {
  description = "All attributes of the EC2 instance. See https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance#attribute-reference"
  value       = aws_instance.web
}
```

Use this sparingly:

- Every attribute of the provider schema becomes part of the module interface. A provider upgrade that renames or removes an attribute breaks callers of the module, and deprecated attributes of the resource produce "Deprecated value used" warnings for the output (OpenTofu: "Value derived from a deprecated source").
- If the resource has sensitive attributes, for example `aws_db_instance` (`password`) or `random_password` (`result`), `terraform plan` rejects the output in a root module with "Output refers to sensitive values" unless the output is marked `sensitive = true`. In a child module no error is raised and the sensitive attributes stay marked sensitive for the caller.
- The object is written to the state of every configuration that outputs it. Do not export resources that hold secrets (see `output-no-secrets`).

## Document Complex Outputs

```hcl
output "load_balancer" {
  description = <<-EOT
    Load balancer attributes:
    - arn: ARN of the load balancer
    - dns_name: DNS name for the load balancer
    - zone_id: Route 53 zone ID for alias records
  EOT
  value = {
    arn      = aws_lb.main.arn
    dns_name = aws_lb.main.dns_name
    zone_id  = aws_lb.main.zone_id
  }
}

output "subnets" {
  description = "Map of subnet objects keyed by subnet name"
  value = {
    for k, v in aws_subnet.this : k => {
      id         = v.id
      arn        = v.arn
      cidr_block = v.cidr_block
    }
  }
}
```

## Use Snake Case

```hcl
# Correct - snake_case
output "security_group_id" {
  description = "The ID of the security group"
  value       = aws_security_group.main.id
}

# Incorrect - other conventions
output "securityGroupId" { # camelCase
  value = aws_security_group.main.id
}

output "SecurityGroupID" { # PascalCase
  value = aws_security_group.main.id
}
```

## References

- [Output Block: description](https://developer.hashicorp.com/terraform/language/block/output#description)
- [Terraform Style Guide](https://developer.hashicorp.com/terraform/language/style)


---

# output-no-secrets

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Outputs are printed at the end of every apply, displayed in CI/CD pipelines, stored in state, and readable by other configurations through `terraform_remote_state`. Secrets in outputs can easily leak to unauthorized parties.

`sensitive = true` on an output only redacts the value in CLI output. The value is still stored in plaintext in the state, and `terraform output -json` and `terraform output <name>` print it.

## Incorrect

```hcl
variable "client_secret" {
  type = string
  # Not marked sensitive
}

variable "db_password" {
  type = string
  # Not marked sensitive
}

output "api_credentials" {
  value = {
    client_id     = var.client_id
    client_secret = var.client_secret # Secret printed after every apply!
  }
}

output "connection_string" {
  value = "postgres://admin:${var.db_password}@${aws_db_instance.main.endpoint}/mydb"
  # Password embedded in output!
}

output "database_password" {
  value = nonsensitive(random_password.db.result)
  # nonsensitive() removes the protection and prints the password!
}
```

**Problem:** `terraform plan` rejects a root module output that contains a value it knows to be sensitive ("Output refers to sensitive values"), unless the output is marked `sensitive = true`. It cannot protect a secret that is not marked sensitive: a plain variable, a provider attribute that is not flagged as sensitive, or a value passed through `nonsensitive()`. Those values are printed by `terraform apply`, `terraform output`, and in CI logs.

## Correct

### Store Secrets in Secret Managers

Generate the secret as an ephemeral value and write it through a write-only argument. Neither the generated password nor the secret version content is stored in state. Output the location of the secret, not its value.

Requires Terraform 1.11 or later, or OpenTofu 1.11 or later, random provider 3.7 or later, and AWS provider 5.88 or later (all 6.x versions).

```hcl
# Generate password without storing it in state
ephemeral "random_password" "db" {
  length  = 32
  special = true
}

# Store in AWS Secrets Manager
resource "aws_secretsmanager_secret" "db_password" {
  name = "${var.environment}/database/password"
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id                = aws_secretsmanager_secret.db_password.id
  secret_string_wo         = ephemeral.random_password.db.result
  secret_string_wo_version = 1 # Increase to generate and store a new password
}

# Output the location, not the value
output "database_password_secret_arn" {
  description = "ARN of the Secrets Manager secret containing the database password"
  value       = aws_secretsmanager_secret.db_password.arn
}

output "database_password_secret_name" {
  description = "Name of the Secrets Manager secret containing the database password"
  value       = aws_secretsmanager_secret.db_password.name
}
```

The ephemeral resource produces a different password on every run. The provider writes it to the secret only when `secret_string_wo_version` changes.

On versions without ephemeral resources and write-only arguments, use `resource "random_password"` with the `secret_string` argument. Both store the password in the state, so the state must be encrypted and access to it restricted.

### Store in SSM Parameter Store

```hcl
ephemeral "random_password" "db" {
  length  = 32
  special = true
}

resource "aws_ssm_parameter" "db_password" {
  name             = "/${var.environment}/database/password"
  description      = "Database master password"
  type             = "SecureString"
  value_wo         = ephemeral.random_password.db.result
  value_wo_version = 1

  tags = var.tags
}

output "database_password_parameter_name" {
  description = "SSM parameter name for the database password. Retrieve it with: aws ssm get-parameter --name <name> --with-decryption"
  value       = aws_ssm_parameter.db_password.name
}
```

A `description` must be a literal string. References and interpolation such as `${aws_ssm_parameter.db_password.name}` are not allowed in it.

### Provide Instructions Instead

```hcl
output "database_credentials_info" {
  description = "Location of database credentials in SSM Parameter Store"
  value       = "Database credentials stored in SSM at /${var.environment}/database/*"
}

output "retrieve_password_command" {
  description = "AWS CLI command to retrieve the database password"
  value       = "aws ssm get-parameter --name '/${var.environment}/database/password' --with-decryption --query 'Parameter.Value' --output text"
}
```

## If You Must Output Secrets

In rare cases where secrets must be output (e.g., bootstrap scenarios), always mark as sensitive:

```hcl
output "initial_admin_password" {
  description = "Initial admin password. Change immediately after first login."
  value       = random_password.admin.result
  sensitive   = true
}
```

**Note:** Even with `sensitive = true`:
- Value is still in the state file in plaintext
- Can be retrieved with `terraform output -json`, `terraform output -raw initial_admin_password`, or `terraform output initial_admin_password`
- Any configuration that reads this state with `terraform_remote_state` can read it
- Better to avoid entirely

## Root Modules vs Reusable Modules

- **Root modules (components):** Never output secrets
- **Reusable modules:** May output secrets if needed for composition. Mark the output `ephemeral = true` when the value is ephemeral, otherwise `sensitive = true`

An ephemeral output passes a secret from a child module to its caller without storing it in state. Ephemeral outputs require Terraform 1.10 or later, or OpenTofu 1.11 or later, and are only allowed in child modules, not in root modules.

```hcl
# In a reusable module (modules/database)
ephemeral "random_password" "this" {
  length = 32
}

output "generated_password" {
  description = "Generated password for use by parent module"
  value       = ephemeral.random_password.this.result
  sensitive   = true
  ephemeral   = true
}
```

```hcl
# In root module - store instead of output
module "database" {
  source = "./modules/database"
}

resource "aws_ssm_parameter" "password" {
  name             = "/app/password"
  type             = "SecureString"
  value_wo         = module.database.generated_password
  value_wo_version = 1
}
```

A module output that is `sensitive = true` but not ephemeral is redacted in CLI output and still stored in the state of every root module that uses it in a resource argument.

## References

- [Output Block: sensitive](https://developer.hashicorp.com/terraform/language/block/output#sensitive)
- [Output Block: ephemeral](https://developer.hashicorp.com/terraform/language/block/output#ephemeral)
- [Write-only Arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only)
- [OpenTofu Ephemerality](https://opentofu.org/docs/language/ephemerality/)
- [AWS Secrets Manager](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret)
- [AWS SSM Parameter Store](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_parameter)


---

# perf-debug

**Priority:** LOW-MEDIUM  
**Category:** Performance Optimization

## Why It Matters

When Terraform behaves unexpectedly, debug logs help identify the root cause. Knowing how to enable and interpret debug output speeds up troubleshooting.

## Incorrect

```bash
# Running terraform without debug info when things fail
terraform apply
# Error: something went wrong
# No idea what happened or why
```

**Problem:** The error message alone does not show which API call failed or what the provider sent, so the cause has to be guessed.

## Correct

```bash
# Enable debug logging to understand failures (logs go to stderr)
TF_LOG=DEBUG terraform apply

# Or log to a file for later analysis
export TF_LOG=DEBUG
export TF_LOG_PATH="./terraform.log"
terraform apply
```

Debug and trace logs can contain credentials, tokens and resource attributes. Do not upload them as CI artifacts and do not paste them into public issues without redacting them.

OpenTofu reads the same `TF_LOG*` variables. Replace `terraform` with `tofu` in the commands below.

### Log Levels

```bash
# Available levels: TRACE, DEBUG, INFO, WARN, ERROR
TF_LOG=DEBUG terraform plan

# Trace level (most verbose)
TF_LOG=TRACE terraform apply
```

### Persist to File

```bash
# Append the logs to a file instead of printing them to stderr
export TF_LOG=DEBUG
export TF_LOG_PATH="./terraform.log"

terraform plan

# Review logs
less terraform.log
```

### Core and Provider Logging

```bash
# Log only core Terraform
TF_LOG_CORE=DEBUG terraform plan

# Log only provider operations
TF_LOG_PROVIDER=DEBUG terraform plan

# Combine both
TF_LOG_CORE=WARN TF_LOG_PROVIDER=DEBUG terraform plan
```

### Slow Plans

```bash
# Is the refresh the slow part?
time terraform plan
time terraform plan -refresh=false

# Log lines carry timestamps: look for large gaps between provider calls
TF_LOG_PROVIDER=DEBUG TF_LOG_PATH="./plan.log" terraform plan
```

### Authentication Issues

```bash
# Which identity is in use?
aws sts get-caller-identity

# Debug credential problems
TF_LOG_PROVIDER=DEBUG terraform plan 2>&1 | grep -i "auth\|credential\|token\|401\|403"
```

### Provider Errors

```bash
# Capture API requests and responses
TF_LOG_PROVIDER=TRACE terraform apply 2>&1 | tee apply.log

# Search for errors
grep -i "error\|failed\|invalid" apply.log
```

### Plan Exit Code

```bash
# The exit code tells CI whether there is a diff (drift detection)
terraform plan -detailed-exitcode

# Exit codes:
# 0 = No changes
# 1 = Error
# 2 = Changes present
```

### Show What Changed

```bash
# JSON output for programmatic analysis
terraform plan -out=tfplan
terraform show -json tfplan | jq '.resource_changes[] | select(.change.actions != ["no-op"])'
```

### Refresh and State Issues

```bash
# Plan against the recorded state, without reading the real resources
terraform plan -refresh=false

# Show only what changed outside of Terraform
terraform plan -refresh-only

# Limit the plan to one resource and its dependencies (for diagnosis, not for routine use)
terraform plan -target=aws_instance.web
```

### State Inspection

```bash
# List all resources in state
terraform state list

# Show specific resource
terraform state show aws_instance.web

# Pull state for inspection (the file contains secrets, delete it afterwards)
terraform state pull > state.json
jq '.resources[] | select(.type == "aws_instance")' state.json
```

### Crashes

On a panic Terraform prints the stack trace to stderr. It does not write a crash log file. Run the command again with trace logging and attach the stack trace and the redacted log to the bug report:

```bash
TF_LOG=TRACE TF_LOG_PATH="./trace.log" terraform apply
```

## Additional Context

### Common Issues and Solutions

#### Stuck on "Refreshing state..."

```bash
# Likely: API rate limiting or network issues
# Lower the concurrency to stay under API rate limits (default: 10)
terraform plan -parallelism=5

# Or skip refresh temporarily
terraform plan -refresh=false
```

#### "Resource already exists"

The resource exists but is not in the state. Import it with an `import` block (see `state-import`):

```hcl
import {
  to = aws_instance.web
  id = "i-1234567890abcdef0"
}
```

```bash
# Or check whether it is in the state under another address
terraform state list | grep aws_instance
```

#### "Error acquiring the state lock"

The error message prints the lock ID and who holds the lock. Another run is usually still in progress: wait for it. Remove the lock by hand only after confirming that no run is in progress, because unlocking a state that is in use can corrupt it.

```bash
# S3 backend with use_lockfile: inspect the lock object
aws s3 ls s3://my-terraform-state/prod/terraform.tfstate.tflock

# Release a stale lock, LOCK_ID is the ID from the error message
terraform force-unlock LOCK_ID
```

#### Provider Plugin Errors

```bash
# Remove the installed providers and install the versions from the lock file again
rm -rf .terraform/providers
terraform init

# Check provider requirements
terraform providers
```

`terraform init -upgrade` does more than reinstall: it selects newer provider versions and changes the lock file.

### Debugging Script

```bash
#!/bin/bash
# debug-terraform.sh - run a terraform command with debug logging
# The log can contain secrets: do not share it without redacting it

export TF_LOG=DEBUG
export TF_LOG_PATH="./debug_$(date +%Y%m%d_%H%M%S).log"

echo "=== Terraform Debug Session ==="
echo "Timestamp: $(date)"
echo "Directory: $(pwd)"
terraform version
echo ""

echo "=== Running: terraform $* ==="
terraform "$@"
status=$?

echo ""
echo "=== Exit code: $status, debug log saved to: $TF_LOG_PATH ==="
exit "$status"
```

## References

- [Debugging Terraform](https://developer.hashicorp.com/terraform/internals/debugging)
- [Terraform Logs](https://developer.hashicorp.com/terraform/cli/config/environment-variables#tf_log)
- [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [terraform force-unlock](https://developer.hashicorp.com/terraform/cli/commands/force-unlock)


---

# perf-parallelism

**Priority:** LOW-MEDIUM  
**Category:** Performance Optimization

## Why It Matters

Terraform's default parallelism of 10 concurrent operations works for most cases, but large deployments or rate-limited APIs may benefit from tuning.

## Incorrect

```bash
# Using default parallelism when hitting API rate limits
terraform apply
# Error: Rate limit exceeded
# Error: Too many requests

# Or using default for very large deployments (slow)
terraform apply  # Takes forever with 500+ resources
```

**Problem:** The default of 10 concurrent operations is too high for an API with strict rate limits and lower than necessary for a large configuration on an API that allows more.

## Correct

```bash
# Decrease for rate-limited APIs (GitHub, Cloudflare)
terraform apply -parallelism=3

# Increase for large deployments with no rate limits
terraform apply -parallelism=20

# Sequential for debugging
terraform apply -parallelism=1
```

`-parallelism=n` limits the number of concurrent operations while Terraform walks the resource graph. The default is 10. `plan`, `apply`, `destroy` and `refresh` accept the flag.

### Increasing Parallelism

**When to increase:**
- Many independent resources (100 or more)
- No API rate limiting issues
- Resources don't have interdependencies

### Decreasing Parallelism

**When to decrease:**
- Provider API rate limits (common with GitHub, Cloudflare)
- Debugging resource creation order
- Memory-constrained environments

The right value depends on the provider API and the account limits. There is no generally correct number per provider: start from the default and change it only when you observe throttling errors or measure a gain.

### Using Environment Variables

```bash
# Set the default per command, for example in the CI environment
export TF_CLI_ARGS_plan="-parallelism=15"
export TF_CLI_ARGS_apply="-parallelism=15"

terraform apply  # Uses 15
```

### Measuring Impact

Measure with `plan`, which refreshes every resource and changes nothing. Repeated `apply` runs measure nothing, because after the first one there is nothing left to do.

```bash
time terraform plan -parallelism=5
time terraform plan -parallelism=10
time terraform plan -parallelism=20
```

## Additional Context

### Dependencies Override Parallelism

Dependent resources run sequentially regardless of parallelism:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16" # Created first
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id # Waits for the VPC
  cidr_block = "10.0.1.0/24"
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
  subnet_id     = aws_subnet.public.id # Waits for the subnet
}
```

### Split Large States First

Parallelism does not change how many resources a run has to refresh. Splitting a large configuration into smaller states (see `org-workspaces`) reduces the work per run and usually gains far more than a higher `-parallelism` value.

## References

- [terraform apply: -parallelism](https://developer.hashicorp.com/terraform/cli/commands/apply#parallelism-n)
- [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [TF_CLI_ARGS](https://developer.hashicorp.com/terraform/cli/config/environment-variables#tf_cli_args-and-tf_cli_args_name)


---

# provider-version-constraints

**Priority:** MEDIUM  
**Category:** Provider Configuration

## Why It Matters

Without a version constraint, Terraform selects the newest provider release, including a new major version with breaking changes. Constrain provider versions and commit the lock file, so that every run uses the same versions and upgrades are deliberate.

## Incorrect

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
      # No version constraint - uses latest
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

**Problem:** Without a committed lock file, running `terraform init` on different days may get different provider versions with different behavior. With a lock file, `terraform init -upgrade` can move to the next major version unnoticed.

## Correct

The constraint depends on the kind of module.

### Root Module: Bound Both Sides

A root module is applied directly. Allow one major version with `~>` and commit `.terraform.lock.hcl`, which pins the exact version.

```hcl
terraform {
  required_version = "~> 1.17" # >= 1.17, < 2.0

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0" # >= 6.0, < 7.0
    }

    random = {
      source  = "hashicorp/random"
      version = "~> 3.7"
    }

    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 3.0"
    }
  }
}
```

OpenTofu has its own version numbers (1.13 at the time of writing). OpenTofu 1.12 and later does not enforce a `required_version` that is written in a `.tf` file, because it treats that as a Terraform constraint. To constrain the OpenTofu version, add a `versions.tofu` file with `terraform { required_version = "~> 1.13" }` (enforced by OpenTofu 1.8 and later, the versions that read `.tofu` files), or with `language { compatible_with { opentofu = ">= 1.12" } }` (OpenTofu 1.12 or later). Terraform does not read `.tofu` files and rejects a `language` block. If a `versions.tofu` and a `versions.tf` both exist, OpenTofu ignores the whole `versions.tf`, so repeat `required_providers` in `versions.tofu`.

### Reusable Module: Minimum Only

A reusable module is called from other configurations. Declare the lowest versions it works with and no upper bound, so that the calling root module can choose the version.

```hcl
terraform {
  required_version = ">= 1.10"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
  }
}
```

Do not use different constraints for production and development. Environments share the same code, and the lock file is what makes their provider versions identical.

### How `~>` Works

`~>` allows only the rightmost given version component to increase.

| Constraint | Allows |
|------------|--------|
| `~> 6.0` | `>= 6.0, < 7.0` |
| `~> 6.31` | `>= 6.31, < 7.0` |
| `~> 6.31.0` | `>= 6.31.0, < 6.32.0` |
| `6.31.0` | exactly 6.31.0 |

## Additional Context

### The Lock File

`terraform init` records the selected provider versions and their checksums in `.terraform.lock.hcl`:

```hcl
# .terraform.lock.hcl (generated by terraform init, do not edit)
provider "registry.terraform.io/hashicorp/aws" {
  version     = "6.74.0"
  constraints = "~> 6.0"
  hashes = [
    # ... h1: and zh: checksums of the provider packages
  ]
}
```

- Commit `.terraform.lock.hcl` in root modules. Terraform reads the lock file of the root module only, so a reusable module does not need one.
- Review lock file changes in pull requests.
- OpenTofu uses the same file, with provider addresses under `registry.opentofu.org`.
- The lock file covers providers only. Module versions are not locked, see `module-versioning`.

### Updating Providers

```bash
# Select the newest versions allowed by the constraints and update the lock file
terraform init -upgrade

# Record checksums for every platform that runs Terraform (CI and workstations)
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
```

OpenTofu 1.12 or later records the checksums for all platforms during `tofu init`, so the `providers lock` step is usually not needed there.

To find out whether newer versions exist, use Renovate or Dependabot. `terraform version` prints the versions in use, not the available ones.

### Multiple Provider Configurations

A root module defines additional configurations with `alias` and passes them to child modules explicitly:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

module "replica" {
  source = "./modules/replica"

  providers = {
    aws      = aws
    aws.west = aws.west
  }
}
```

The child module declares the aliases it expects with `configuration_aliases`. It contains no `provider` blocks:

```hcl
# modules/replica/versions.tf
terraform {
  required_providers {
    aws = {
      source                = "hashicorp/aws"
      version               = ">= 6.0"
      configuration_aliases = [aws.west]
    }
  }
}

resource "aws_sns_topic" "replica" {
  provider = aws.west
  name     = "replica-events"
}
```

OpenTofu 1.9 or later also supports `for_each` on `provider` blocks. Terraform does not.

## References

- [Provider Requirements](https://developer.hashicorp.com/terraform/language/providers/requirements)
- [Version Constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints)
- [Dependency Lock File](https://developer.hashicorp.com/terraform/language/files/dependency-lock)
- [terraform providers lock](https://developer.hashicorp.com/terraform/cli/commands/providers/lock)
- [Providers Within Modules](https://developer.hashicorp.com/terraform/language/modules/develop/providers)


---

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


---

# resource-immutable

**Priority:** MEDIUM  
**Category:** Resource Organization

## Why It Matters

Immutable infrastructure replaces components rather than modifying them in-place. This makes deployments more predictable, rollbacks simpler, and eliminates configuration drift.

## Incorrect

```hcl
# Mutable instance - SSH in and modify
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"

  # Deploy by SSHing in and running commands
  provisioner "remote-exec" {
    inline = [
      "apt-get update",
      "apt-get install -y nginx",
      "systemctl start nginx"
    ]
  }
}

# Configuration drift over time:
# - Manual hotfixes applied
# - Different packages installed
# - Unknown state
```

**Problems:**
- Configuration drift between instances
- Rollbacks require complex state management
- Difficult to reproduce issues
- "Works on my machine" but not in prod

## Correct

### Immutable with AMIs/Images

```hcl
# Build immutable image with Packer
# packer/web-server.pkr.hcl
source "amazon-ebs" "web" {
  # AMI names cannot contain colons, so format the timestamp
  ami_name      = "web-server-${formatdate("YYYYMMDDhhmmss", timestamp())}"
  instance_type = "t3.micro"
  source_ami_filter {
    filters = {
      name = "ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"
    }
    owners      = ["099720109477"]
    most_recent = true
  }
  ssh_username = "ubuntu"
}

build {
  sources = ["source.amazon-ebs.web"]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx",
      "sudo systemctl enable nginx"
    ]
  }
}
```

```hcl
# Deploy immutable image
data "aws_ami" "web" {
  most_recent = true
  owners      = ["self"]

  filter {
    name   = "name"
    values = ["web-server-*"]
  }
}

resource "aws_launch_template" "web" {
  name_prefix   = "web-"
  image_id      = data.aws_ami.web.id
  instance_type = "t3.micro"

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  # No provisioners - image is already configured
}

resource "aws_autoscaling_group" "web" {
  desired_capacity    = 3
  max_size            = 6
  min_size            = 3
  vpc_zone_identifier = var.private_subnet_ids

  launch_template {
    id = aws_launch_template.web.id
    # Reference latest_version, not "$Latest": the version number changes when
    # the template changes, and that change starts the instance refresh
    version = aws_launch_template.web.latest_version
  }

  # Rolling replacement of instances when the launch template version changes
  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
    }
  }
}
```

With `version = "$Latest"` the Auto Scaling group configuration does not change when the launch template changes, so no instance refresh starts and running instances keep the old image.

`most_recent = true` selects whichever matching AMI is the latest at plan time. To control when a new image rolls out, pass the AMI ID as a variable instead of looking it up.

### Immutable with Containers

Build and push the image in CI. Terraform only references the resulting tag or digest; it does not run `docker build` through a provisioner.

```hcl
# Deploy immutable container
resource "aws_ecs_task_definition" "app" {
  family = "app"

  container_definitions = jsonencode([{
    name  = "app"
    image = "${var.ecr_repo}:${var.app_version}" # Specific version or digest, not :latest
    # ...
  }])
}

resource "aws_ecs_service" "app" {
  name            = "app"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 3

  # Rolling deployment: start new tasks before stopping old ones
  deployment_maximum_percent         = 200
  deployment_minimum_healthy_percent = 100

  # Roll back to the last working task definition if the deployment fails
  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }
}
```

### Blue-Green Deployments

```hcl
variable "active_color" {
  type        = string
  description = "Currently active deployment (blue or green)"
  default     = "blue"

  validation {
    condition     = contains(["blue", "green"], var.active_color)
    error_message = "active_color must be blue or green."
  }
}

resource "aws_launch_template" "blue" {
  name_prefix = "blue-"
  image_id    = var.blue_ami_id
  # ...

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }
}

resource "aws_launch_template" "green" {
  name_prefix = "green-"
  image_id    = var.green_ami_id
  # ...

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }
}

resource "aws_lb_target_group" "blue" {
  name = "blue-tg"
  # ...
}

resource "aws_lb_target_group" "green" {
  name = "green-tg"
  # ...
}

# Switch traffic by changing active color
resource "aws_lb_listener_rule" "app" {
  listener_arn = aws_lb_listener.front_end.arn

  action {
    type             = "forward"
    target_group_arn = var.active_color == "blue" ? aws_lb_target_group.blue.arn : aws_lb_target_group.green.arn
  }

  condition {
    path_pattern {
      values = ["/*"]
    }
  }
}
```

### Lifecycle Rules for Immutability

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  user_data     = file("${path.module}/user-data.sh")

  # Replace the instance when user data changes instead of a stop/start
  user_data_replace_on_change = true

  lifecycle {
    # Create the new instance before destroying the old one
    create_before_destroy = true
  }
}
```

Changing `ami` already replaces the instance, so it needs no extra trigger. `create_before_destroy` only changes the order of the two operations; moving traffic to the new instance still needs a load balancer or a DNS change.

### When Mutable is Acceptable

Some resources are inherently stateful:

```hcl
# Databases - protect and modify in place, do not replace
resource "aws_db_instance" "main" {
  identifier        = "mydb"
  storage_encrypted = true
  # ...

  # RDS stores and rotates the master password in Secrets Manager,
  # so no password appears in the configuration or in the state
  manage_master_user_password = true
  deletion_protection         = true

  lifecycle {
    prevent_destroy = true # Don't accidentally delete
  }
}

# Use snapshots for "immutable-like" database updates
resource "aws_db_instance" "restored" {
  identifier          = "mydb-restored"
  snapshot_identifier = var.restore_from_snapshot # Deploy from snapshot
  # ...
}
```

## Immutability Spectrum

| Level | Description | Example |
|-------|-------------|---------|
| Fully mutable | Modify in place | SSH and edit configs |
| Config management | Automated in-place updates | Ansible/Chef runs |
| Immutable images | Replace, don't modify | AMIs, Docker images |
| Immutable infra | Replace entire stacks | Blue-green, canary |

## References

- [HashiCorp Packer](https://developer.hashicorp.com/packer)
- [Immutable Server](https://martinfowler.com/bliki/ImmutableServer.html)
- [Blue-Green Deployments](https://martinfowler.com/bliki/BlueGreenDeployment.html)


---

# resource-lifecycle

**Priority:** MEDIUM  
**Category:** Resource Organization

## Why It Matters

Lifecycle blocks control how Terraform creates, updates, and destroys resources. Used correctly they block plans that would destroy critical resources, create a replacement before the old object is removed, and handle attributes that are changed outside Terraform.

## Incorrect

```hcl
# No lifecycle rules - risky for critical resources
resource "aws_db_instance" "production" {
  identifier     = "production-db"
  engine         = "postgres"
  instance_class = "db.r5.large"
  # Can be accidentally destroyed with terraform destroy!
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  # Default: destroy then create = downtime
}
```

## Correct

```hcl
resource "aws_db_instance" "production" {
  identifier        = "production-db"
  engine            = "postgres"
  instance_class    = "db.r5.large"
  storage_encrypted = true
  # ...

  deletion_protection = true # Enforced by AWS, also outside Terraform

  lifecycle {
    prevent_destroy = true # Terraform rejects any plan that destroys this resource
  }
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true # Replacement exists before the old instance is destroyed
  }
}
```

## Lifecycle Arguments

| Argument | Purpose |
|----------|---------|
| `create_before_destroy` | Create replacement before destroying original |
| `prevent_destroy` | Reject plans that destroy the resource while the argument is in the configuration |
| `ignore_changes` | Ignore changes to specific attributes |
| `replace_triggered_by` | Force replacement when another managed resource changes |
| `precondition` / `postcondition` | Check assumptions before and guarantees after a resource is planned or applied |

## create_before_destroy

### Problem

```hcl
# Default behavior: destroy then create
# Causes downtime when replacing resources

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
}

# When AMI changes:
# 1. Destroy old instance (downtime starts)
# 2. Create new instance (downtime ends)
```

### Solution

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}

# When AMI changes:
# 1. Create new instance
# 2. Update resources that reference it (target group attachment, DNS record)
# 3. Destroy old instance
```

`create_before_destroy` only changes the order of operations. It avoids downtime only if traffic is moved to the replacement, for example by a load balancer or a DNS record. Because both objects exist at the same time, a resource with a fixed unique name cannot be replaced this way: use `name_prefix` or another generated name.

### Common Use Cases

```hcl
# Security groups (referenced by instances)
resource "aws_security_group" "web" {
  name_prefix = "web-"
  # ...

  lifecycle {
    create_before_destroy = true
  }
}

# IAM roles (referenced by services)
resource "aws_iam_role" "app" {
  name_prefix        = "app-role-"
  assume_role_policy = data.aws_iam_policy_document.assume_role.json

  lifecycle {
    create_before_destroy = true
  }
}

# Launch templates (referenced by ASGs)
resource "aws_launch_template" "web" {
  name_prefix = "web-lt-"
  # ...

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

## prevent_destroy

### Protect Critical Resources

```hcl
# Prevent accidental deletion of production database
resource "aws_db_instance" "production" {
  identifier        = "production-db"
  engine            = "postgres"
  instance_class    = "db.r5.large"
  storage_encrypted = true
  # ...

  deletion_protection = true

  lifecycle {
    prevent_destroy = true
  }
}

# Prevent deletion of state bucket
resource "aws_s3_bucket" "terraform_state" {
  bucket = "my-terraform-state"

  lifecycle {
    prevent_destroy = true
  }
}

# Prevent deletion of encryption keys
resource "aws_kms_key" "main" {
  description = "Main encryption key"

  lifecycle {
    prevent_destroy = true
  }
}
```

### terraform destroy Behavior

```bash
# With prevent_destroy = true
terraform destroy
```

```text
Error: Instance cannot be destroyed

Resource aws_db_instance.production has lifecycle.prevent_destroy set, but the plan
calls for this resource to be destroyed. To avoid this error and continue
with the plan, either disable lifecycle.prevent_destroy or reduce the scope
of the plan using the -target option.
```

OpenTofu titles the error `Resource instance cannot be destroyed` and suggests `-exclude` instead of `-target`. The same error stops a plan that replaces the resource, because a replacement destroys the old object.

### Limits of prevent_destroy

`prevent_destroy` only works while the resource block is in the configuration. If the whole `resource` block is removed, Terraform plans to destroy the object and reports no error. To take an object out of the configuration without destroying it, use a `removed` block with `destroy = false`; to rename or move it, use a `moved` block (see `resource-count-vs-foreach`). It also does not stop deletion outside Terraform, for example in the AWS console.

Combine it with protection that the provider enforces, such as `deletion_protection = true` on `aws_db_instance`, and review every plan for unexpected `destroy` actions.

In Terraform, `prevent_destroy` must be a literal `true` or `false`; an expression such as `var.environment == "prod"` fails with "Variables not allowed". OpenTofu 1.12 and later accepts expressions that refer to other values in the same module, such as input variables.

## ignore_changes

### Ignore External Modifications

```hcl
# Ignore tags managed by external automation
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }

  lifecycle {
    ignore_changes = [
      tags["LastBackup"],     # Updated by backup system
      tags["CostAllocation"], # Updated by cost tool
    ]
  }
}

# Ignore ASG desired capacity (managed by auto-scaling)
resource "aws_autoscaling_group" "web" {
  name             = "web-asg"
  min_size         = 2
  max_size         = 10
  desired_capacity = 2 # Initial value
  # ...

  lifecycle {
    ignore_changes = [desired_capacity]
  }
}
```

### Ignore All Changes

```hcl
# Terraform creates and destroys the resource but never updates it
resource "aws_instance" "legacy" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  lifecycle {
    ignore_changes = all
  }
}
```

### Common ignore_changes Patterns

```hcl
# EKS cluster version (upgraded via console/CLI)
resource "aws_eks_cluster" "main" {
  name    = "main"
  version = var.initial_kubernetes_version
  # ...

  lifecycle {
    ignore_changes = [version]
  }
}

# Lambda function code (deployed separately)
resource "aws_lambda_function" "app" {
  function_name = "app"
  filename      = "placeholder.zip"
  # ...

  lifecycle {
    ignore_changes = [
      filename,
      source_code_hash,
    ]
  }
}
```

Do not combine a placeholder `password` with `ignore_changes = [password]` to hand a database password over to another system. The placeholder is in the code and in the state. Let RDS manage the password instead:

```hcl
resource "aws_db_instance" "main" {
  identifier        = "main"
  storage_encrypted = true
  # ...

  manage_master_user_password = true
}
```

## replace_triggered_by

`replace_triggered_by` accepts only managed resources, resource instances, or their attributes. Terraform replaces the resource when any of the referenced items is planned for an update or a replacement (OpenTofu before 1.12: update only).

### Force Replacement on Dependency Change

```hcl
# Replace the scaling target whenever the ECS service is replaced
resource "aws_appautoscaling_target" "ecs" {
  max_capacity       = 4
  min_capacity       = 1
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.app.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"

  lifecycle {
    replace_triggered_by = [
      aws_ecs_service.app.id
    ]
  }
}
```

### Replace on a Value That Is Not a Resource

Module outputs, variables, and locals are not valid in `replace_triggered_by`. Wrap the value in the built-in `terraform_data` resource and reference that resource. `terraform_data` requires Terraform 1.4 or later and is available in all OpenTofu versions; it replaces `null_resource` for this purpose and needs no provider.

```hcl
resource "terraform_data" "config_revision" {
  input = module.app_config.revision
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    replace_triggered_by = [
      terraform_data.config_revision
    ]
  }
}
```

Use a provider argument when one exists. For example, `user_data_replace_on_change = true` on `aws_instance` replaces the instance when user data changes, without a trigger resource.

## Combining Lifecycle Rules

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }

  lifecycle {
    create_before_destroy = true

    ignore_changes = [
      tags["LastBackup"],
    ]

    replace_triggered_by = [
      terraform_data.config_revision
    ]
  }
}
```

Do not combine `prevent_destroy = true` with `replace_triggered_by` or `create_before_destroy` on the same resource: `prevent_destroy` rejects every replacement, so the other arguments never take effect.

## Preconditions and Postconditions

`precondition` and `postcondition` blocks require Terraform 1.2 or later and are available in all OpenTofu versions.

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = var.environment != "prod" || var.instance_type != "t3.micro"
      error_message = "Production instances must be larger than t3.micro."
    }

    postcondition {
      condition     = self.public_dns != ""
      error_message = "Instance must have a public DNS hostname."
    }
  }
}
```

## References

- [Lifecycle Meta-Argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [Preconditions and Postconditions](https://developer.hashicorp.com/terraform/language/validate)
- [terraform_data Resource](https://developer.hashicorp.com/terraform/language/resources/terraform-data)
- [OpenTofu Resource Behavior](https://opentofu.org/docs/language/resources/behavior/)


---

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


---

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
    Name = "data" # Minimal, inconsistent tagging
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

`default_tags` applies the standard tags to every resource of the provider that supports `tags`, so resources only declare their own additional tags. Prefer it over `merge()` on every resource. The exception is `aws_autoscaling_group`, which does not receive default tags and needs its own `tag` blocks (see `language-dynamic-blocks`).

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

Use the `aws_resource_missing_tags` rule of the TFLint AWS ruleset. It reports every taggable AWS resource that lacks one of the listed tags. The rule block is part of the `.tflint.hcl` in `language-linting`:

```hcl
rule "aws_resource_missing_tags" {
  enabled = true
  tags    = ["Environment", "Project", "Owner", "CostCenter"]
}
```

Run the rule in each root module, after `terraform init`, and disable it in the recursive pass over all directories. A reusable module linted on its own has an empty `tags` variable, so the rule reports each of its resources. The commands, the CI workflow, the Makefile and the pre-commit hook arguments are in `language-linting` ("Two TFLint Passes").

```bash
# Every directory, without the tag rule
tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags

# Root module with the tag rule
terraform init -backend=false
tflint --config "$(pwd)/.tflint.hcl"
```

What the rule counts as present (TFLint 0.66.0, AWS ruleset 0.50.0):

- **Resources of the root module:** the `tags` argument and the provider `default_tags`.
- **Resources of called modules** (inspected with `call_module_type = "all"`): only the `tags` argument, evaluated with the values of the module call. The provider `default_tags` are not counted. Pass the common tags to every module (`tags = local.common_tags`), otherwise the rule reports the module's resources.
- **`aws_autoscaling_group`:** only its `tag` blocks. TFLint expands a `dynamic "tag"` block when it knows the value of `for_each`, for example a local map with literal keys, or a module variable that the root module sets from such a map. If the value depends on a variable that has no default, TFLint cannot expand the block and reports the Auto Scaling group although the tags are set at plan time.

For the last case, pass the variable values with `--var-file`, or exclude the resource type from the rule and review its tags by hand:

```bash
tflint --config "$(pwd)/.tflint.hcl" --var-file=prod.tfvars
```

```hcl
rule "aws_resource_missing_tags" {
  enabled = true
  tags    = ["Environment", "Project", "Owner", "CostCenter"]
  exclude = ["aws_autoscaling_group"]
}
```

## References

- [Best Practices for Tagging AWS Resources](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html)
- [AWS Provider: default_tags Configuration Block](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [TFLint aws_resource_missing_tags Rule](https://github.com/terraform-linters/tflint-ruleset-aws/blob/master/docs/rules/aws_resource_missing_tags.md)
- [Cost Allocation Tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)


---

# security-credentials

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Infrastructure provider credentials grant powerful access to your systems. Improper credential management leads to breaches, unauthorized access, and compliance violations.

## Incorrect

```hcl
# Hardcoded credentials in code
provider "aws" {
  access_key = "AKIAIOSFODNN7EXAMPLE"
  secret_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
}

# Credentials in terraform.tfvars committed to git
aws_access_key = "AKIAIOSFODNN7EXAMPLE"
aws_secret_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"

# Shared credentials across team
# "Just use the admin creds from the wiki"
```

**Problems:**
- Credentials in version control history forever
- No accountability (shared credentials)
- No rotation mechanism
- Broad access (everyone uses same creds)

## Correct

### Order of Preference

1. **Workload identity and OIDC federation** - the platform issues short-lived credentials to the job or machine (GitHub Actions OIDC, EC2 instance profiles, EKS Pod Identity, GKE Workload Identity). Nothing is stored.
2. **Dynamic secrets** - Vault issues short-lived credentials per run.
3. **Environment variables with short-lived session credentials** - for example from AWS IAM Identity Center.

Do not use static access keys, in code or anywhere else.

### Option 1: OIDC Federation (Recommended for CI/CD)

```yaml
# GitHub Actions with OIDC - no stored credentials
name: Deploy
on:
  push:
    branches: [main]

permissions:
  id-token: write # required to request the OIDC token
  contents: read

concurrency: production

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production # part of the OIDC subject; can require reviewers (private repositories: GitHub Enterprise only)
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsDeploy
          aws-region: us-east-1

      - run: terraform init -input=false
      - run: terraform plan -input=false -var-file=prod.tfvars -out=tfplan
      - run: terraform apply -input=false tfplan
```

The trust policy decides which workflow runs can assume the role. Match the `sub` claim exactly. A pattern such as `repo:myorg/myrepo:*` lets every branch and every pull request of the repository assume the deploy role.

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

# Deploy role: only jobs that run in the "production" environment
resource "aws_iam_role" "github_actions_deploy" {
  name = "GitHubActionsDeploy"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.github.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          # Name-only format. See below for repositories created after 2026-07-15
          "token.actions.githubusercontent.com:sub" = "repo:myorg/myrepo:environment:production"
        }
      }
    }]
  })
}

# Plan role: plan jobs for pull requests and for pushes to main,
# attach read-only permissions only
resource "aws_iam_role" "github_actions_plan" {
  name = "GitHubActionsPlan"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.github.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          # Name-only format. See below for repositories created after 2026-07-15
          "token.actions.githubusercontent.com:sub" = [
            "repo:myorg/myrepo:pull_request",
            "repo:myorg/myrepo:ref:refs/heads/main",
          ]
        }
      }
    }]
  })
}
```

The plan role accepts two subjects because the `plan` job of the workflow in `org-change-workflow` runs for pull requests and again for pushes to `main`, and a job without an environment gets `...:pull_request` in the first case and `...:ref:refs/heads/main` in the second.

The format of the `sub` claim depends on the repository:

- Repositories created before 2026-07-15 use names: `repo:myorg/myrepo:environment:production`.
- Repositories created after 2026-07-15, repositories renamed or transferred after that date, and repositories that opted in to immutable subject claims include the numeric owner ID and repository ID: `repo:myorg@123456/myrepo@456789:environment:production`. Get the IDs with `gh api repos/myorg/myrepo --jq '.owner.id, .id'`.
- GitHub Enterprise Server uses the name format only.
- Organization and repository administrators can customize which claims the subject contains. Check the claim your workflow sends before writing the condition.

The subject is `...:pull_request` only for jobs that are triggered by a pull request event and do not reference an environment. A job that is triggered by a push to a branch and does not reference an environment gets `...:ref:refs/heads/<branch>`. A job that references an environment always gets `...:environment:<name>`.

### Option 2: Instance/Workload Identity

```hcl
# Running on EC2 with an instance profile, or on EKS with Pod Identity:
# the provider finds the credentials itself
provider "aws" {
  region = "us-east-1"
}
```

The same applies to other clouds, for example the `google` provider on GKE with Workload Identity: configure project and region, no credentials.

### Option 3: Dynamic Secrets (Vault)

Read the credentials through an ephemeral resource, so they are not written to the state or the plan. The `vault_aws_access_credentials` data source returns the same values but stores them in the state. Ephemeral resources require Terraform 1.10 or later, OpenTofu 1.11 or later.

```hcl
provider "vault" {
  address = "https://vault.example.com"
}

ephemeral "vault_aws_access_credentials" "creds" {
  mount = "aws"
  role  = "terraform-role"
  type  = "sts" # Short-lived STS credentials
}

provider "aws" {
  region     = "us-east-1"
  access_key = ephemeral.vault_aws_access_credentials.creds.access_key
  secret_key = ephemeral.vault_aws_access_credentials.creds.secret_key
  token      = ephemeral.vault_aws_access_credentials.creds.security_token
}
```

### Option 4: Environment Variables

```bash
# Short-lived session through IAM Identity Center
aws sso login --profile company-prod
export AWS_PROFILE="company-prod"

terraform plan
```

```hcl
# Provider uses the environment automatically
provider "aws" {
  region = "us-east-1"
  # No credentials specified - uses AWS_PROFILE or AWS_* env vars
}
```

Where a system can only pass keys, export short-lived STS credentials (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN`), not the access key of an IAM user.

### Multi-Account with AssumeRole

```hcl
variable "prod_account_id" {
  type        = string
  description = "12-digit ID of the production account"
}

variable "external_id" {
  type        = string
  description = "External ID required by the trust policy of the target role"
}

# Central identity account, assume into target accounts
provider "aws" {
  alias  = "prod"
  region = "us-east-1"

  assume_role {
    # Literal partition: a data source of this provider cannot configure the provider itself
    role_arn     = "arn:aws:iam::${var.prod_account_id}:role/TerraformRole"
    session_name = "terraform-prod"
    external_id  = var.external_id
  }
}
```

### Never Commit Credentials

The `.gitignore` is the same as in `org-version-control`:

```text
# Local .terraform directories
**/.terraform/*

# State files and the local state lock
*.tfstate
*.tfstate.*
.terraform.tfstate.lock.info

# Saved plan files and their text or JSON renderings
# (contain resolved values, including secrets)
tfplan
*.tfplan
tfplan.json
*.tfplan.json
plan.cache
plan.txt

# Debug logs and pulled state (can contain secrets)
*.log
state.json

# Override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# CLI config files
.terraformrc
terraform.rc

# Variable files that Terraform loads automatically, and local secret files.
# Per-environment files such as dev.tfvars and prod.tfvars are committed.
terraform.tfvars
terraform.tfvars.json
*.auto.tfvars
*.auto.tfvars.json
secret*.tfvars

# Credentials and keys
.env
.env.*
!.env.example
credentials
!credentials/
credentials.json
credentials.ini
*.pem
*.key

# Do NOT ignore .terraform.lock.hcl: the lock file is committed.
```

Commit per-environment tfvars files that hold no secrets (`dev.tfvars`, `prod.tfvars`). Never put secrets in tfvars files. Saved plan files, their JSON or text renderings, debug logs and pulled state contain the values of variables and resources, so do not commit them either.

## Additional Context

- Do not create IAM user access keys with `aws_iam_access_key`. The secret key is long-lived and is stored in the state.
- Where a static credential cannot be avoided, keep it in a secrets manager with automatic rotation and read it at run time.
- A provider configuration can reference ephemeral values. A resource argument can only do so if it is a write-only argument, see `security-no-hardcoded-secrets`.

## References

- [HashiCorp Credential Management](https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices/part2#q9-how-are-infrastructure-service-provider-credentials-managed)
- [GitHub OpenID Connect Reference](https://docs.github.com/en/actions/reference/security/oidc)
- [Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [AWS OIDC Provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [Vault AWS Secrets Engine](https://developer.hashicorp.com/vault/docs/secrets/aws)


---

# security-iam-least-privilege

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Overly permissive IAM policies increase blast radius when credentials are compromised. Always grant the minimum permissions required for a resource to function.

## Incorrect

```hcl
resource "aws_iam_role_policy" "lambda" {
  name = "lambda-policy"
  role = aws_iam_role.lambda.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = "*"
        Resource = "*"
      }
    ]
  })
}
```

**Problem:** Lambda has full access to all AWS services. A compromise gives attacker complete control.

## Correct

```hcl
# Terraform creates the log group, so the function does not need logs:CreateLogGroup
resource "aws_cloudwatch_log_group" "lambda" {
  name              = "/aws/lambda/${var.function_name}"
  retention_in_days = 30
}

resource "aws_iam_role_policy" "lambda" {
  name = "lambda-policy"
  role = aws_iam_role.lambda.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "ListDataBucket"
        Effect   = "Allow"
        Action   = ["s3:ListBucket"]
        Resource = aws_s3_bucket.data.arn
      },
      {
        Sid      = "ReadDataObjects"
        Effect   = "Allow"
        Action   = ["s3:GetObject"]
        Resource = "${aws_s3_bucket.data.arn}/*"
      },
      {
        Sid      = "WriteToSQSQueue"
        Effect   = "Allow"
        Action   = ["sqs:SendMessage"]
        Resource = aws_sqs_queue.notifications.arn
      },
      {
        Sid    = "WriteLogs"
        Effect = "Allow"
        Action = [
          "logs:CreateLogStream",
          "logs:PutLogEvents"
        ]
        Resource = "${aws_cloudwatch_log_group.lambda.arn}:*"
      }
    ]
  })
}
```

### Best Practices

1. **Specific actions** - List exact API actions needed
2. **Specific resources** - Reference exact ARNs, not wildcards
3. **Use conditions** - Add conditions where applicable
4. **Separate statements** - Group by purpose with Sid
5. **Regular audits** - Review permissions periodically, for example with IAM Access Analyzer

## Additional Context

### Building ARNs

Prefer the `arn` attribute of a resource that the configuration manages, as in the example above. When the target is not managed in the same configuration, build the ARN from data sources instead of using wildcards for region and account:

```hcl
data "aws_caller_identity" "current" {}
data "aws_partition" "current" {}
data "aws_region" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id
  partition  = data.aws_partition.current.partition
  region     = data.aws_region.current.region # AWS provider 6.0 or later, "name" is deprecated
}

resource "aws_iam_role_policy" "table_access" {
  name = "table-access"
  role = aws_iam_role.app.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["dynamodb:GetItem", "dynamodb:PutItem"]
        Resource = "arn:${local.partition}:dynamodb:${local.region}:${local.account_id}:table/${var.table_name}"
      }
    ]
  })
}
```

## References

- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [aws_iam_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy)


---

# security-no-hardcoded-secrets

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Hardcoded secrets in Terraform code get committed to version control, logged in CI outputs, and stored in state files. This creates serious security vulnerabilities.

Moving a secret out of the code is only half of the fix. Any value assigned to an ordinary resource argument is written to the state and the plan file in clear text, also when it comes from a variable or a data source and also when it is marked `sensitive`. Prefer the options that keep the secret out of state.

## Incorrect

```hcl
resource "aws_db_instance" "database" {
  identifier        = "myapp-prod-database"
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  allocated_storage = 20

  # NEVER DO THIS
  username = "dbadmin"
  password = "SuperSecret123!"
}

provider "aws" {
  region = "us-east-1"
  # NEVER DO THIS
  access_key = "AKIAIOSFODNN7EXAMPLE"
  secret_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
}
```

**Problem:** Credentials exposed in code, state file, and git history.

## Correct

**Option 1: Let the Service Manage the Secret (preferred)**

RDS creates the password, stores it in Secrets Manager and can rotate it. Terraform never sees the value, so it is not in the state.

```hcl
resource "aws_db_instance" "database" {
  identifier                  = "myapp-prod-database"
  engine                      = "postgres"
  instance_class              = "db.t3.micro"
  allocated_storage           = 20
  storage_encrypted           = true
  username                    = "dbadmin"
  manage_master_user_password = true
}

output "db_secret_arn" {
  description = "ARN of the Secrets Manager secret that holds the master password"
  value       = aws_db_instance.database.master_user_secret[0].secret_arn
}
```

**Option 2: Ephemeral Value and Write-Only Argument**

Ephemeral resources and write-only arguments (`*_wo`) are never written to the state or the plan. Write-only arguments require Terraform 1.11 or later, OpenTofu 1.11 or later, and a provider version that offers the argument. Ephemeral resources require Terraform 1.10 or later, OpenTofu 1.11 or later.

```hcl
# Generate a password that exists only during the run
ephemeral "random_password" "db" {
  length = 32
}

resource "aws_secretsmanager_secret" "db_password" {
  name = "prod/database/password"
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id                = aws_secretsmanager_secret.db_password.id
  secret_string_wo         = ephemeral.random_password.db.result
  secret_string_wo_version = 1
}

# Read the stored password back without writing it to state
ephemeral "aws_secretsmanager_secret_version" "db_password" {
  secret_id = aws_secretsmanager_secret_version.db_password.secret_id
}

resource "aws_db_instance" "database" {
  identifier          = "myapp-prod-database"
  engine              = "postgres"
  instance_class      = "db.t3.micro"
  allocated_storage   = 20
  storage_encrypted   = true
  username            = "dbadmin"
  password_wo         = ephemeral.aws_secretsmanager_secret_version.db_password.secret_string
  password_wo_version = aws_secretsmanager_secret_version.db_password.secret_string_wo_version
}
```

Terraform cannot detect a change of a write-only value. Increase the `*_wo_version` argument to send a new value. Here, raising `secret_string_wo_version` generates and stores a new password and updates the database.

**Option 3: Ephemeral Input Variable**

For a secret that is supplied from outside, for example by the CI system through `TF_VAR_db_password`. Requires Terraform 1.11 or later, OpenTofu 1.11 or later.

```hcl
variable "db_password" {
  type        = string
  description = "Database password - set via TF_VAR_db_password"
  sensitive   = true
  ephemeral   = true
}

resource "aws_db_instance" "database" {
  identifier          = "myapp-prod-database"
  engine              = "postgres"
  instance_class      = "db.t3.micro"
  allocated_storage   = 20
  storage_encrypted   = true
  username            = "dbadmin"
  password_wo         = var.db_password
  password_wo_version = 1
}
```

An ephemeral variable is not saved in a plan file. Set it for `terraform plan -out=tfplan` and again, with the same value, for `terraform apply tfplan`. Otherwise the apply fails with `No value for required variable`. In a pipeline that plans and applies in separate jobs, such as the workflows in `org-change-workflow`, pass the secret to both jobs.

**Fallback: Versions Without Write-Only Arguments**

With older Terraform or OpenTofu versions, or a resource that has no write-only argument, keep the secret out of the code and accept that it is in the state.

```hcl
variable "db_password" {
  type        = string
  description = "Database password - set via TF_VAR_db_password"
  sensitive   = true
}

resource "aws_db_instance" "database" {
  identifier        = "myapp-prod-database"
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  allocated_storage = 20
  storage_encrypted = true
  username          = "dbadmin"
  password          = var.db_password # stored in state in clear text
}
```

The same applies to a `random_password` resource and to the `aws_secretsmanager_secret_version` data source: their values are stored in the state. With this fallback the state itself is a secret, so the backend must encrypt it and restrict read access to it.

## Additional Context

- `sensitive = true` redacts a value in CLI output. It does not keep the value out of the state or the plan file.
- Treat saved plan files (`terraform plan -out`) like state: they contain the same values.
- OpenTofu can encrypt state and plan files on the client with the `encryption` block. Terraform has no equivalent and relies on encryption by the backend.
- Do not put secrets in `.tfvars` files, also not in ignored ones. Supply them through the environment or a secrets manager.
- SOPS can keep encrypted values in the repository. A value decrypted through a data source is still written to the state. Use an ephemeral resource where the provider offers one.

## References

- [Manage Sensitive Data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)
- [Write-Only Arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only)
- [OpenTofu Ephemerality](https://opentofu.org/docs/language/ephemerality/)
- [OpenTofu State and Plan Encryption](https://opentofu.org/docs/language/state/encryption/)
- [aws_db_instance: manage_master_user_password](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)


---

# state-import

**Priority:** MEDIUM-HIGH  
**Category:** State Management

## Why It Matters

Most organizations have existing infrastructure created manually or by other tools. Import brings these resources under Terraform management, providing a single source of truth and preventing configuration drift.

## Incorrect

```bash
# Infrastructure exists but Terraform doesn't know about it
terraform plan
# Plan: 5 to add, 0 to change, 0 to destroy

# Terraform wants to CREATE resources that already exist!
# This will fail or create duplicates
```

## Correct

Use `import` blocks. The import is part of the plan, so it is reviewed in a pull request and applied by CI like any other change. Import blocks require Terraform 1.5 or later and work in every OpenTofu release.

### Step 1: Declare the Import and Write the Configuration

```hcl
import {
  to = aws_instance.web
  id = "i-1234567890abcdef0"
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
  subnet_id     = "subnet-abc123"

  tags = {
    Name = "production-web-server"
  }
}
```

### Step 2: Plan, Adjust, Apply

```bash
terraform plan
# Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.

# If the plan also shows changes, update the configuration to match the
# real resource and plan again. Apply when only the import is left.
terraform apply
```

After the apply the `import` block has no further effect. Remove it, or keep it as a record.

### Generating the Configuration

If the `resource` block does not exist yet, Terraform can write it. Declare only the `import` block and run:

```bash
# generated.tf must not exist yet
terraform plan -generate-config-out=generated.tf
```

Configuration generation is marked experimental. Treat the generated file as a draft: it contains literal values only, so remove arguments that repeat provider defaults, replace literals with references and variables, then plan again.

### Bulk Import with for_each (Terraform 1.7+, OpenTofu 1.7+)

```hcl
locals {
  existing_instances = {
    "web-1" = "i-0aaaaaaaaaaaaaaa1"
    "web-2" = "i-0aaaaaaaaaaaaaaa2"
    "web-3" = "i-0aaaaaaaaaaaaaaa3"
  }
}

import {
  for_each = local.existing_instances
  to       = aws_instance.web[each.key]
  id       = each.value
}

resource "aws_instance" "web" {
  for_each      = local.existing_instances
  ami           = "ami-12345678"
  instance_type = "t3.micro"
}
```

`-generate-config-out` does not work with `for_each` imports. Write the `resource` block yourself.

### Import IDs

Each resource type defines its own import ID format. It is documented in the "Import" section of the resource's provider documentation.

```hcl
import {
  to = aws_s3_bucket.data
  id = "my-bucket-name"
}

# Resource inside a module
import {
  to = module.vpc.aws_vpc.this
  id = "vpc-abc123"
}

# Composite ID: zone ID, record name, record type
import {
  to = aws_route53_record.www
  id = "Z123456_example.com_A"
}
```

### Import Strategy for Large Environments

1. Inventory the existing resources, for example with `aws ec2 describe-instances --query 'Reservations[].Instances[].InstanceId'`.
2. Write `import` blocks for them.
3. Run `terraform plan -generate-config-out=generated.tf` to draft the `resource` blocks.
4. Review and refactor the generated code until the plan shows imports only.
5. Apply.
6. Remove the `import` blocks.

Terraform 1.14 or later can do steps 1 to 3 with `terraform query`: `list` blocks in a `.tfquery.hcl` file search the provider for existing resources, and `terraform query -generate-config-out=generated.tf` writes `import` and `resource` blocks for the results. The provider must support list resources for the resource type. OpenTofu has no `query` command.

### Fallback: the import Command

`terraform import` imports one resource per invocation. It writes to the state immediately, without a plan to review, and it cannot read HCP Terraform workspace variables. Use it only where import blocks are not available.

```bash
# The resource block must already exist in the configuration
terraform import aws_instance.web i-1234567890abcdef0
terraform import module.vpc.aws_vpc.this vpc-abc123

# Quote addresses that contain brackets
terraform import 'aws_instance.web["web-1"]' i-0aaaaaaaaaaaaaaa1

# Verify
terraform state show aws_instance.web
terraform plan
```

### Handling Import Errors

```text
Error: Cannot import non-existent remote object
```

The ID does not match an existing object. Check the ID format in the provider documentation, and the account and region of the provider configuration.

```text
Error: Resource already managed by Terraform
```

The address is already in state (OpenTofu: `Resource already managed by OpenTofu`). Only the `terraform import` command reports this. An `import` block whose `to` address is already in state is skipped without an error, also when its `id` differs from the managed object. Check with `terraform state list`.

### Post-Import Checklist

- [ ] `terraform plan` shows no changes
- [ ] Generated configuration is refactored (no hardcoded IDs where references exist)
- [ ] Sensitive values are not hardcoded in the configuration
- [ ] Tags and naming conventions applied
- [ ] `import` blocks removed or kept deliberately as a record
- [ ] Team notified of newly managed resources

### Renaming or Releasing Imported Resources

Changing the address of an imported resource (a rename, `count` to `for_each`, a move into a module) plans a destroy and a create unless a `moved` block records the change. To hand a resource back to manual management without destroying it, use a `removed` block with `destroy = false`. Both are described in `resource-count-vs-foreach`.

### Preventing Accidental Destruction

```hcl
# Protect imported resources during transition
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
  # ...

  lifecycle {
    prevent_destroy = true # Remove after confirming import is correct
  }
}
```

## References

- [Import Existing Resources](https://developer.hashicorp.com/terraform/language/import)
- [Generating Configuration](https://developer.hashicorp.com/terraform/language/import/generating-configuration)
- [terraform import Command](https://developer.hashicorp.com/terraform/cli/commands/import)
- [terraform query Command](https://developer.hashicorp.com/terraform/cli/commands/query)


---

# state-locking

**Priority:** CRITICAL  
**Category:** State Management

## Why It Matters

Without state locking, concurrent Terraform operations can corrupt state or cause race conditions. Enable locking so that only one user or CI job can modify a state at a time.

## Incorrect

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
    # No use_lockfile: the S3 backend does not lock state unless you enable it
  }
}
```

**Problem:** Two engineers running `terraform apply` simultaneously can corrupt state.

## Correct

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state"
    key          = "prod/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # Requires Terraform 1.11 or later (experimental in 1.10), OpenTofu 1.10 or later
  }
}
```

`use_lockfile` is experimental in Terraform 1.10 and generally available from Terraform 1.11. With `use_lockfile = true` the backend writes a lock object next to the state object (`prod/terraform.tfstate.tflock`) with an S3 conditional write. The identity that runs Terraform needs `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on the lock object.

**For GCS:**

```hcl
terraform {
  backend "gcs" {
    bucket = "my-terraform-state"
    prefix = "prod"
    # GCS has built-in locking, no additional config needed
  }
}
```

## Additional Context

### DynamoDB Locking

Before `use_lockfile` existed, the S3 backend locked state through a DynamoDB table set with `dynamodb_table`. Terraform marks `dynamodb_table` as deprecated and will remove it in a future minor version. OpenTofu supports both mechanisms and has no plans to deprecate either one. Use `use_lockfile` for new configurations in both tools.

### Migrating from DynamoDB to S3 Locking

1. Set both arguments. Terraform then acquires both locks, so runs on the old and on the changed configuration exclude each other.

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
    use_lockfile   = true
  }
}
```

2. Run `terraform init -reconfigure` everywhere the configuration is used (workstations and CI). The state stays where it is, so there is nothing to migrate.
3. Grant the permissions on the `.tflock` object listed above.
4. When every user and pipeline runs the changed configuration, remove `dynamodb_table`, run `terraform init -reconfigure` again and delete the DynamoDB table.

## References

- [State Locking](https://developer.hashicorp.com/terraform/language/state/locking)
- [S3 Backend: State Locking](https://developer.hashicorp.com/terraform/language/backend/s3#state-locking)
- [OpenTofu S3 Backend: State Locking](https://opentofu.org/docs/language/settings/backends/s3/#s3-state-locking)


---

# state-remote-backend

**Priority:** CRITICAL  
**Category:** State Management

## Why It Matters

Local state files are a single point of failure and make collaboration impossible. Remote backends provide durability, locking, and team access to state.

## Incorrect

```hcl
# No backend configuration - state stored locally
terraform {
  required_version = "~> 1.11"
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
}
```

**Problem:** State stored in `terraform.tfstate` locally. If lost, Terraform loses track of all managed resources.

## Correct

```hcl
terraform {
  required_version = "~> 1.11"

  backend "s3" {
    bucket       = "my-terraform-state"
    key          = "prod/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # Requires Terraform 1.11 or later (experimental in 1.10), OpenTofu 1.10 or later
  }
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
}
```

**Benefits:**
- State persisted durably in S3
- State locking via an S3 lock file prevents concurrent modifications
- Encryption at rest for sensitive data
- Team members can access shared state

## Additional Context

Common remote backend options:
- **S3** (`backend "s3"`) - locking with a lock file in the bucket via `use_lockfile` (Terraform 1.11 or later, OpenTofu 1.10 or later). DynamoDB locking (`dynamodb_table`) is deprecated in Terraform and still supported in OpenTofu, see `state-locking`.
- **GCS** (`backend "gcs"`) - Google Cloud Storage with built-in locking
- **Azure Blob Storage** (`backend "azurerm"`) - built-in locking through blob leases
- **HCP Terraform / Terraform Enterprise** (`cloud` block) - managed state, locking and remote runs.

Terramate Cloud is not a state backend. It does not store state and does not need access to it. It adds orchestration and observability on top of whichever backend holds the state.

To move existing local state into a backend, add the `backend` block and run `terraform init -migrate-state`.

A `backend` block cannot use variables, locals or data sources. Supply values that differ per environment with `terraform init -backend-config=<file>`. OpenTofu 1.8 or later also accepts variables and locals in the `backend` block.

## References

- [Terraform Backend Configuration](https://developer.hashicorp.com/terraform/language/backend)
- [S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [OpenTofu S3 Backend](https://opentofu.org/docs/language/settings/backends/s3/)


---

# test-policy-as-code

**Priority:** LOW  
**Category:** Testing & Validation

## Why It Matters

Policy as code checks every change against the organization's security and compliance rules before it is applied. The rules are versioned and reviewed like other code, and violations are reported in the pull request instead of in an audit after deployment.

## Incorrect

```hcl
# No policy checks: these reach production and are found in a later audit
resource "aws_db_instance" "main" {
  identifier        = "orders"
  engine            = "postgres"
  instance_class    = "db.t4g.micro"
  allocated_storage = 20
  # storage_encrypted is not set: the storage is unencrypted
  # No tags: nobody knows who owns the database
  # ...
}

resource "aws_vpc_security_group_ingress_rule" "ssh" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0" # SSH open to the internet
  from_port         = 22
  to_port           = 22
  ip_protocol       = "tcp"
}
```

**Problem:** No automated check compares the change with the organization's rules, so the unencrypted database and the open SSH port pass review and are applied.

## Correct

```bash
# Scan the configuration (no plan and no credentials needed)
trivy config --exit-code 1 --tf-vars prod.tfvars .
checkov -d .

# Check the plan against the organization's own policies before apply
terraform plan -var-file=prod.tfvars -out=tfplan
terraform show -json tfplan > tfplan.json
conftest test tfplan.json -p policy/
```

## Additional Context

### Tools Overview

| Tool | Use Case | Integration |
|------|----------|-------------|
| OPA/Conftest | Custom policies in Rego, evaluated against the plan JSON | CI/CD, local |
| Checkov | Built-in security and compliance checks | CI/CD, local |
| Trivy | Built-in misconfiguration checks (`trivy config`, successor to tfsec) | CI/CD, local |
| Sentinel | Custom policies in the Sentinel language | HCP Terraform, Terraform Enterprise |
| Terramate | Runs the tools above in every stack or in changed stacks | CI/CD, local |

tfsec is superseded by Trivy: the tfsec maintainers moved its checks to Trivy and direct users to `trivy config`.

### OPA/Conftest

Conftest 0.60 and later and OPA 1.0 and later parse Rego v1 syntax by default: rules are written as `deny contains msg if { ... }`. The older form `deny[msg] { ... }` is rejected.

Policies read the plan JSON. Each entry of `resource_changes` has `address`, `mode`, `type`, and `change.after` with the planned attribute values. `change.after` is `null` for a resource that is deleted, and attributes whose value is not known until apply are absent from it and are `true` in `change.after_unknown`. With the AWS provider, one unknown tag value makes the whole `tags` map unknown, so a rule that only reads `change.after.tags` skips such a resource. The policy below has a separate rule for this case.

```rego
# policy/terraform.rego
package main

required_tags := {"Environment", "Owner", "Project"}

# Managed resources that exist after the change (skips data sources and deletions)
resources contains rc if {
	some rc in input.resource_changes
	rc.mode == "managed"
	rc.change.after != null
}

# Deny RDS instances without storage encryption
deny contains msg if {
	some rc in resources
	rc.type == "aws_db_instance"
	rc.change.after.storage_encrypted != true
	msg := sprintf("%s: storage_encrypted must be true", [rc.address])
}

# Deny SSH from anywhere
deny contains msg if {
	some rc in resources
	rc.type == "aws_vpc_security_group_ingress_rule"
	rc.change.after.cidr_ipv4 == "0.0.0.0/0"
	includes_port(rc.change.after, 22)
	msg := sprintf("%s: allows SSH from 0.0.0.0/0", [rc.address])
}

deny contains msg if {
	some rc in resources
	rc.type == "aws_security_group_rule"
	rc.change.after.type == "ingress"
	"0.0.0.0/0" in rc.change.after.cidr_blocks
	includes_port(rc.change.after, 22)
	msg := sprintf("%s: allows SSH from 0.0.0.0/0", [rc.address])
}

# Require tags on every resource type that has a tags argument
deny contains msg if {
	some rc in resources
	"tags" in object.keys(rc.change.after)
	missing := required_tags - tag_keys(rc.change.after)
	count(missing) > 0
	msg := sprintf("%s: missing required tags %v", [rc.address, sort(missing)])
}

# Tags that are not known until apply cannot be checked: fail instead of passing silently
deny contains msg if {
	some rc in resources
	rc.change.after_unknown.tags == true
	msg := sprintf("%s: tags are not known at plan time and cannot be checked", [rc.address])
}

includes_port(rule, port) if {
	rule.from_port <= port
	rule.to_port >= port
}

# Protocol "-1" means all protocols and all ports
includes_port(rule, _) if rule.ip_protocol == "-1"

includes_port(rule, _) if rule.protocol == "-1"

# Keys of tags and tags_all. tags_all includes the provider's default_tags and
# is absent from the plan while its value is unknown.
tag_keys(after) := {key |
	some field in ["tags", "tags_all"]
	some key, _ in after[field]
}
```

```bash
# Generate the plan JSON
terraform plan -var-file=prod.tfvars -out=tfplan
terraform show -json tfplan > tfplan.json

# Evaluate the policies; exits non-zero when a deny rule matches
conftest test tfplan.json -p policy/
```

For the two resources of the `Incorrect` example above, Conftest prints:

```text
FAIL - tfplan.json - main - aws_db_instance.main: missing required tags ["Environment", "Owner", "Project"]
FAIL - tfplan.json - main - aws_db_instance.main: storage_encrypted must be true
FAIL - tfplan.json - main - aws_vpc_security_group_ingress_rule.ssh: allows SSH from 0.0.0.0/0
FAIL - tfplan.json - main - aws_vpc_security_group_ingress_rule.ssh: missing required tags ["Environment", "Owner", "Project"]
```

The plan file and the plan JSON contain all attribute values in clear text, including values marked as sensitive. Do not publish them as build artifacts.

### Checkov

Checkov reads `.checkov.yaml` from the scanned directory. Without a `check` list it runs all checks, which is the usual setup. `skip-check` disables individual checks and `soft-fail-on` reports a check without failing the run.

```yaml
# .checkov.yaml
framework:
  - terraform

skip-check:
  - CKV_AWS_144 # S3 cross-region replication is not required

soft-fail-on:
  - CKV_AWS_7 # KMS key rotation: report, but do not fail
```

```bash
checkov -d .
```

### Trivy

`trivy config` scans Terraform files for misconfigurations. It exits with status 0 even when it finds problems unless `--exit-code` is set.

```bash
# Fail on HIGH and CRITICAL findings
trivy config --severity HIGH,CRITICAL --exit-code 1 --tf-vars prod.tfvars .
```

`--tf-vars` passes the variable file of the environment. Without it Trivy evaluates the configuration with unset variables and warns: `Variable values were not found in the environment or variable files. Evaluating may not work correctly.`

Accepted findings are listed by ID in `.trivyignore`:

```text
# .trivyignore
# Public ACLs are blocked at the account level
AWS-0086
```

### CI/CD Integration

```yaml
# .github/workflows/policy.yml
name: Terraform Policy Check

on: [pull_request]

permissions:
  contents: read

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Trivy
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          scan-type: config
          version: v0.76.2 # Trivy release that the action installs
          scan-ref: .
          tf-vars: prod.tfvars
          severity: HIGH,CRITICAL
          exit-code: '1'

      - name: Checkov
        uses: bridgecrewio/checkov-action@v12
        with:
          directory: .
          framework: terraform

  policy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # OIDC token for configure-aws-credentials, only in the job that assumes a role
    env:
      CONFTEST_VERSION: 0.71.1
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2
          # The wrapper copies stdout of every terraform call into step outputs; keep the plan JSON out of them
          terraform_wrapper: false

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/terraform-plan
          aws-region: us-east-1

      - name: Terraform Plan
        run: |
          terraform init -input=false
          terraform plan -input=false -var-file=prod.tfvars -out=tfplan
          terraform show -json tfplan > tfplan.json

      - name: Install Conftest
        run: |
          curl -sSLO "https://github.com/open-policy-agent/conftest/releases/download/v${CONFTEST_VERSION}/conftest_${CONFTEST_VERSION}_Linux_x86_64.tar.gz"
          tar xzf "conftest_${CONFTEST_VERSION}_Linux_x86_64.tar.gz" conftest
          sudo install conftest /usr/local/bin/

      - name: Conftest
        run: conftest test tfplan.json -p policy/
```

### Run the Checks per Stack with Terramate

Terramate has no policy engine of its own. A Terramate script defines the sequence of checks once, and `terramate script run` executes it in every stack, or only in changed stacks with `--changed`. Scripts are an experimental feature that must be enabled in the project configuration.

```hcl
# terramate.tm.hcl
terramate {
  config {
    experiments = ["scripts"]
  }
}

script "validate" {
  name        = "Validate"
  description = "Run validation and policy checks in a stack"

  job {
    commands = [
      ["terraform", "init", "-backend=false", "-input=false"],
      ["terraform", "validate"],
      ["trivy", "config", "--exit-code", "1", "."],
      ["checkov", "-d", "."],
    ]
  }
}
```

```bash
# Show the script and the stacks it applies to
terramate script info validate

# Run it in all stacks, or only in stacks changed in the current branch
terramate script run validate
terramate script run --changed validate
```

## References

- [OPA: Terraform](https://www.openpolicyagent.org/docs/terraform)
- [Conftest](https://www.conftest.dev/)
- [Terraform JSON Output Format](https://developer.hashicorp.com/terraform/internals/json-format)
- [Checkov](https://www.checkov.io/)
- [Trivy Misconfiguration Scanning](https://trivy.dev/docs/latest/scanner/misconfiguration/)
- [Sentinel](https://developer.hashicorp.com/sentinel)
- [Terramate Scripts](https://terramate.io/docs/cli/orchestration/scripts)


---

# test-strategies

**Priority:** MEDIUM  
**Category:** Testing & Validation

## Why It Matters

Testing catches errors before they reach production. Each layer checks something different: formatting and syntax, known misconfigurations, the planned changes, and the behavior of the created infrastructure. The cheap layers run on every commit, the expensive ones less often.

## Incorrect

```bash
# No testing: errors are found in production
vim main.tf
terraform apply -auto-approve

# Found after deployment:
# - Syntax errors
# - Security misconfigurations
# - Missing resources
# - Wrong configurations
```

**Problem:** Nothing checks the change before `apply`, so every error is found in the running infrastructure.

## Correct

```bash
# Layered checks, cheapest first
terraform fmt -check -recursive                    # Formatting
terraform init -backend=false
terraform validate                                 # Syntax and references
tflint --init                                      # Install the plugins named in .tflint.hcl
# Static analysis in two passes (see `language-linting`)
tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags
tflint --config "$(pwd)/.tflint.hcl"
trivy config --exit-code 1 --tf-vars prod.tfvars . # Misconfiguration scanning
terraform test                                     # Native tests (Terraform 1.6 or later). Needs no credentials only if every test file uses mock_provider

terraform init                                     # Needs backend access and credentials from here on
terraform plan -var-file=prod.tfvars -out=tfplan   # Plan review
terraform show -json tfplan > tfplan.json
conftest test tfplan.json -p policy/               # Policy checks on the plan
```

## Additional Context

### Testing Pyramid

```text
                    ┌─────────────┐
                    │ Integration │  Slowest, most confidence
                    │    Tests    │
                    └─────────────┘
                   ┌───────────────┐
                   │  Plan Tests   │
                   └───────────────┘
                  ┌─────────────────┐
                  │ Static Analysis │
                  └─────────────────┘
                 ┌───────────────────┐
                 │ Format & Validate │  Fastest, basic checks
                 └───────────────────┘
```

### Level 1: Format and Validate

```bash
# Format check
terraform fmt -check -recursive -diff

# Validate syntax and internal consistency
terraform init -backend=false
terraform validate
```

### Level 2: Static Analysis

Use the `.tflint.hcl` from `language-linting`. That rule also explains the two passes.

```bash
tflint --init

# Pass 1: every directory. With --recursive, the config file in the repository root must be passed as an absolute path
tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags

# Pass 2: the initialized root module, including the tag rule
tflint --config "$(pwd)/.tflint.hcl"
```

Security scanners check the configuration against built-in rules:

```bash
# Trivy: misconfiguration scanning (successor to tfsec).
# --tf-vars passes the variable file of the environment (see `test-policy-as-code`)
trivy config --exit-code 1 --tf-vars prod.tfvars .

# Checkov: security and compliance checks
checkov -d .
```

### Level 3: Plan Tests

Plan tests assert on what Terraform intends to do. They create no resources. A plan against the real provider needs credentials and access to the state backend; native tests with mocked providers need neither.

#### Policy Checks on the Plan JSON

```bash
# Create the plan and convert it to JSON
terraform plan -var-file=prod.tfvars -out=tfplan
terraform show -json tfplan > tfplan.json

# Evaluate the policies in policy/
conftest test tfplan.json -p policy/
```

Conftest 0.60 and later parses Rego v1 syntax (`deny contains msg if { ... }`) by default.

```rego
# policy/terraform.rego
package main

# Managed resources that exist after the change (skips data sources and deletions)
resources contains rc if {
	some rc in input.resource_changes
	rc.mode == "managed"
	rc.change.after != null
}

# Deny SSH from anywhere
deny contains msg if {
	some rc in resources
	rc.type == "aws_vpc_security_group_ingress_rule"
	rc.change.after.cidr_ipv4 == "0.0.0.0/0"
	rc.change.after.from_port <= 22
	rc.change.after.to_port >= 22
	msg := sprintf("%s: allows SSH from 0.0.0.0/0", [rc.address])
}
```

The `test-policy-as-code` rule has policies for tags and encryption.

#### Native Tests with `terraform test`

`terraform test` runs the `run` blocks of the `*.tftest.hcl` files in the module directory and in its `tests/` directory. It covers one module directory: tests in `modules/<name>/tests/` run only when the command is started in `modules/<name>`. It requires Terraform 1.6 or later. OpenTofu 1.6 or later provides the same command as `tofu test`.

- A `run` block without a `command` argument executes `command = apply`. With a real provider it creates the resources, and Terraform destroys them at the end of the test file. These runs need credentials and cost what the resources cost.
- Terraform ignores `prevent_destroy` during this cleanup. OpenTofu does not: if a resource of the module has `prevent_destroy = true`, `tofu test` fails the cleanup, leaves all resources of that test file in place, writes their state to `errored_test.tfstate` and still exits 0. With OpenTofu, do not run apply tests with a real provider against a module that sets `prevent_destroy`, or fail the CI job when `errored_test.tfstate` exists after the run.
- `command = plan` only creates a plan. Nothing is created. With a real provider the plan still needs credentials.
- `mock_provider` replaces a provider with a mock that needs no credentials and creates nothing. `override_resource`, `override_data` and `override_module` replace single objects. Mocks and overrides require Terraform 1.7 or later, or OpenTofu 1.8 or later.
- `expect_failures` lists objects (input variables, outputs, resources, data sources, check blocks) whose custom conditions are expected to fail. The run passes only if they do.

```hcl
# tests/basic.tftest.hcl
mock_provider "aws" {
  # The mocked data source returns generated values, so set the ones the module
  # indexes into or passes to an argument that the provider validates
  mock_data "aws_availability_zones" {
    defaults = {
      names = ["us-east-1a", "us-east-1b", "us-east-1c"]
    }
  }
}

variables {
  environment = "test"
}

run "vpc_cidr_and_tags" {
  command = plan

  assert {
    condition     = aws_vpc.main.cidr_block == "10.0.0.0/16"
    error_message = "VPC CIDR block is incorrect"
  }

  assert {
    condition     = aws_vpc.main.tags["Environment"] == var.environment
    error_message = "Environment tag not set correctly"
  }

  assert {
    condition     = length(aws_subnet.public) == 3
    error_message = "Must have 3 public subnets"
  }
}

run "rejects_unknown_environment" {
  command = plan

  variables {
    environment = "sandbox"
  }

  expect_failures = [var.environment]
}

# No command argument: this run applies the configuration (against the mock, so nothing is created)
run "outputs_after_apply" {
  assert {
    condition     = length(output.subnet_ids) == 3
    error_message = "Expected three subnet IDs"
  }
}
```

```bash
terraform test
```

In a `command = plan` run, Terraform leaves the computed attributes of mocked resources unknown, and a condition that reads one fails with `Unknown condition value`. Assert on computed attributes in an apply run. OpenTofu generates the mocked values during plan.

In Terraform 1.11 or later, `override_during = plan` makes the values of `mock_resource` defaults and of `override_resource`, `override_data` and `override_module` blocks available during plan. Set it in the `mock_provider` block or in the override block. OpenTofu rejects the argument with `Unsupported argument`.

```hcl
mock_provider "aws" {
  override_during = plan # Terraform only

  mock_resource "aws_s3_bucket" {
    defaults = {
      arn = "arn:aws:s3:::example-test-bucket"
    }
  }
}
```

A mocked provider still runs the provider's argument validation. The generated values are random strings, and computed lists, sets and nested blocks are empty. A plan or apply against the mock then fails with errors such as `"assume_role_policy" contains an invalid JSON policy` or `"iam_instance_profile.0.arn" (zgyj5ybk) is an invalid ARN: arn: invalid prefix`. Set these values with `mock_data` or `mock_resource` defaults, or with `override_data` or `override_resource`:

- the `json` attribute of every `aws_iam_policy_document` data source (a valid JSON policy)
- every ARN or prefixed ID that is passed to another resource (`arn:aws:...`, `lt-...`)
- every computed collection that the configuration indexes or checks in a postcondition, for example `master_user_secret` of `aws_db_instance`

```hcl
mock_provider "aws" {
  mock_data "aws_iam_policy_document" {
    defaults = {
      json = "{\"Version\":\"2012-10-17\",\"Statement\":[]}"
    }
  }

  mock_resource "aws_iam_instance_profile" {
    defaults = {
      arn = "arn:aws:iam::123456789012:instance-profile/app"
    }
  }
}
```

### Level 4: Integration Tests

Integration tests create real resources and check their behavior.

#### Native Tests with `command = apply`

A `run` block without `command = plan` and without `mock_provider` applies the module with the real provider. Use this to test a single module end to end when the assertions can be written against resource attributes, outputs and data sources.

#### Terratest (Go)

Use Terratest when the check happens outside Terraform: an HTTP request against a deployed endpoint, an SSH command, a cloud API call, or a workflow that involves several tools.

Terratest 2 requires Go 1.26 or later. Each package is a Go module of its own with a `/v2` import path, and every function takes a `context.Context`: `InitAndApplyContext`, `DestroyContext`, `OutputContext`. The functions without `Context` in their name, such as `InitAndApply` and `Destroy`, do not exist in v2.

```bash
cd test
go mod init example.com/vpc/test
go get github.com/gruntwork-io/terratest/modules/terraform/v2 \
  github.com/gruntwork-io/terratest/modules/aws/v2 \
  github.com/stretchr/testify
```

```go
// test/vpc_test.go
package test

import (
	"testing"

	"github.com/gruntwork-io/terratest/modules/aws/v2"
	"github.com/gruntwork-io/terratest/modules/terraform/v2"
	"github.com/stretchr/testify/assert"
)

func TestVpcModule(t *testing.T) {
	t.Parallel()

	ctx := t.Context()
	awsRegion := "us-east-1"

	terraformOptions := terraform.WithDefaultRetryableErrors(t, &terraform.Options{
		TerraformDir: "./fixtures/vpc", // Root module that calls the module under test
		Vars: map[string]any{
			"vpc_cidr":    "10.0.0.0/16",
			"environment": "test",
		},
		EnvVars: map[string]string{
			"AWS_DEFAULT_REGION": awsRegion,
		},
	})

	// Destroy the resources when the test function returns
	defer terraform.DestroyContext(t, ctx, terraformOptions)

	// Run terraform init and terraform apply
	terraform.InitAndApplyContext(t, ctx, terraformOptions)

	// Check outputs
	vpcID := terraform.OutputContext(t, ctx, terraformOptions, "vpc_id")
	assert.NotEmpty(t, vpcID)

	subnetIDs := terraform.OutputListContext(t, ctx, terraformOptions, "subnet_ids")
	assert.Len(t, subnetIDs, 3)

	// Check the VPC through the AWS API
	vpc := aws.GetVpcByIDContext(t, ctx, vpcID, awsRegion)
	assert.Equal(t, "10.0.0.0/16", *vpc.CidrBlock)
}
```

`t.Context()` is canceled before functions registered with `t.Cleanup` run. Register the destroy call with `defer`, as above, or pass a separate context to a cleanup function.

The test applies a fixture, a small root module that calls the module under test:

```hcl
# test/fixtures/vpc/main.tf
variable "vpc_cidr" {
  type        = string
  description = "CIDR block of the test VPC"
}

variable "environment" {
  type        = string
  description = "Environment name used in resource names and tags"
}

module "vpc" {
  source = "../../../" # The module under test, three levels above test/fixtures/vpc

  vpc_cidr    = var.vpc_cidr
  environment = var.environment
}

output "vpc_id" {
  description = "ID of the VPC created by the module under test"
  value       = module.vpc.vpc_id
}

output "subnet_ids" {
  description = "IDs of the subnets created by the module under test"
  value       = module.vpc.subnet_ids
}
```

```bash
cd test
go test -v -timeout 30m
```

### Choosing Between Native Tests and Terratest

| Criteria | Native tests (`terraform test`) | Terratest (Go) |
|----------|---------------------------------|----------------|
| **Language** | HCL | Go |
| **Setup** | Built in | Go module and test fixtures |
| **Speed** | `command = plan` runs and mocked runs take seconds; `apply` runs take as long as the resources need | Creates real resources in every test |
| **Cost** | None with `command = plan` or `mock_provider`; `apply` runs cost what the resources cost | Costs what the resources cost |
| **Best for** | Unit tests (plan, mocks) and integration tests of a single module | Checks outside Terraform and multi-step workflows |

```text
What does the test need?
│
├─ Values known at plan time, or mocked values
│  └─ Native tests with command = plan or mock_provider
│
├─ Real resources of one module, asserted through attributes and outputs
│  └─ Native tests with command = apply
│
└─ Checks outside Terraform (HTTP, SSH, cloud API calls, several tools)
   └─ Terratest
```

### Test Strategy by Stage

| Stage | Tests | When |
|-------|-------|------|
| Local | Format, validate, native tests with plan or mocks | Before commit |
| PR | Static analysis, security scanning, plan and policy checks | On pull request |
| Staging | Integration tests | After merge |
| Prod | Smoke tests, drift detection | After deploy |

### CI/CD Pipeline Example

```yaml
# .github/workflows/terraform-ci.yml
name: Terraform CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2

      - name: Format
        run: terraform fmt -check -recursive

      - name: Validate
        run: |
          terraform init -backend=false
          terraform validate

      - uses: terraform-linters/setup-tflint@v6
        with:
          tflint_version: v0.66.0

      - name: TFLint
        run: |
          tflint --init
          tflint --recursive --config "$(pwd)/.tflint.hcl" --call-module-type=local --disable-rule=aws_resource_missing_tags
          tflint --config "$(pwd)/.tflint.hcl"
        env:
          GITHUB_TOKEN: ${{ github.token }}

      # Runs without credentials only if every test file uses mock_provider.
      # command = plan with the real provider still needs credentials.
      # terraform test covers one module directory: repeat it for every module that has tests.
      - name: Native Tests
        run: |
          terraform test
          for dir in modules/*/; do
            if [ -d "${dir}tests" ]; then
              terraform -chdir="$dir" init -backend=false -input=false
              terraform -chdir="$dir" test
            fi
          done

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Trivy
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          scan-type: config
          version: v0.76.2 # Trivy release that the action installs
          scan-ref: .
          tf-vars: prod.tfvars
          exit-code: '1'

      - name: Checkov
        uses: bridgecrewio/checkov-action@v12
        with:
          directory: .
          framework: terraform

  plan:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    permissions:
      contents: read
      id-token: write # OIDC token for configure-aws-credentials
    env:
      CONFTEST_VERSION: 0.71.1
    steps:
      - uses: actions/checkout@v7

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2
          terraform_wrapper: false

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/terraform-plan
          aws-region: us-east-1

      - name: Plan
        run: |
          terraform init -input=false
          terraform plan -input=false -var-file=prod.tfvars -out=tfplan
          terraform show -json tfplan > tfplan.json

      - name: Install Conftest
        run: |
          curl -sSLO "https://github.com/open-policy-agent/conftest/releases/download/v${CONFTEST_VERSION}/conftest_${CONFTEST_VERSION}_Linux_x86_64.tar.gz"
          tar xzf "conftest_${CONFTEST_VERSION}_Linux_x86_64.tar.gz" conftest
          sudo install conftest /usr/local/bin/

      - name: Policy Check
        run: conftest test tfplan.json -p policy/

  integration:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: read
      id-token: write # OIDC token for configure-aws-credentials
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-go@v7
        with:
          go-version-file: test/go.mod

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.2
          terraform_wrapper: false

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/terraform-integration-test
          aws-region: us-east-1

      - name: Integration Tests
        working-directory: test
        run: go test -v -timeout 30m
```

`conftest`, `tflint`, `trivy` and `checkov` are not preinstalled on GitHub-hosted runners. The workflow installs each of them or runs it through an action.

### Quick Reference: Testing Decision Tree

```text
┌─────────────────────────────────────┐
│  What do you need to test?          │
└─────────────────────────────────────┘
              │
              ├─ Syntax/Format?
              │  └─→ terraform fmt, terraform validate
              │
              ├─ Security/Compliance?
              │  └─→ trivy config, checkov
              │
              ├─ Module logic without real resources?
              │  └─→ terraform test with command = plan or mock_provider
              │
              ├─ Real resources of one module?
              │  └─→ terraform test with command = apply
              │
              ├─ Behavior outside Terraform?
              │  └─→ Terratest (Go)
              │
              └─ Policy Enforcement?
                 └─→ conftest (OPA), Sentinel
```

### Testing Checklist

- [ ] Format check (`terraform fmt -check`)
- [ ] Syntax validation (`terraform validate`)
- [ ] Static analysis (`tflint`)
- [ ] Security scanning (`trivy config`, `checkov`)
- [ ] Plan generation (`terraform plan`)
- [ ] Policy checks (`conftest`)
- [ ] Native tests (`terraform test`), Terraform 1.6 or later
- [ ] Integration tests (native `apply` runs or Terratest), if needed
- [ ] CI/CD integration
- [ ] Pre-commit hooks

### Common Testing Patterns

#### Pattern 1: Unit Test of a Simple Module

```hcl
# modules/s3-bucket/tests/basic.tftest.hcl
mock_provider "aws" {}

variables {
  bucket_name = "example-test-bucket"
}

run "bucket_name_and_versioning" {
  command = plan

  assert {
    condition     = aws_s3_bucket.main.bucket == var.bucket_name
    error_message = "Bucket name mismatch"
  }

  assert {
    condition     = aws_s3_bucket_versioning.main.versioning_configuration[0].status == "Enabled"
    error_message = "Versioning must be enabled"
  }
}
```

#### Pattern 2: Same Module, Different Inputs

```hcl
# tests/environments.tftest.hcl
mock_provider "aws" {}

run "dev_environment" {
  command = plan

  variables {
    environment    = "dev"
    instance_count = 1
  }

  assert {
    condition     = length(aws_instance.web) == 1
    error_message = "Dev should have 1 instance"
  }
}

run "prod_environment" {
  command = plan

  variables {
    environment    = "prod"
    instance_count = 3
  }

  assert {
    condition     = length(aws_instance.web) == 3
    error_message = "Prod should have 3 instances"
  }
}
```

#### Pattern 3: Realistic Values for Computed Attributes

A mocked provider generates random strings for computed attributes. `override_resource` sets the values a test depends on.

```hcl
# modules/s3-bucket/tests/override.tftest.hcl
mock_provider "aws" {}

variables {
  bucket_name = "example-test-bucket"
}

override_resource {
  target = aws_s3_bucket.main
  values = {
    arn = "arn:aws:s3:::example-test-bucket"
  }
}

# No command argument: the run applies against the mock, so the override is in effect
run "bucket_arn_output" {
  assert {
    condition     = output.bucket_arn == "arn:aws:s3:::example-test-bucket"
    error_message = "bucket_arn output does not expose the bucket ARN"
  }
}
```

## References

- [Terraform Tests](https://developer.hashicorp.com/terraform/language/tests)
- [Terraform Test Mocking](https://developer.hashicorp.com/terraform/language/tests/mocking)
- [OpenTofu: tofu test](https://opentofu.org/docs/cli/commands/test/)
- [Terratest](https://terratest.gruntwork.io/)
- [Trivy Misconfiguration Scanning](https://trivy.dev/docs/latest/scanner/misconfiguration/)
- [Checkov](https://www.checkov.io/)
- [Conftest](https://www.conftest.dev/)


---

# variable-descriptions

**Priority:** MEDIUM  
**Category:** Variable & Output Patterns

## Why It Matters

Variables without descriptions make modules difficult to use. Descriptions serve as inline documentation and appear in generated docs, the interactive prompt for unset variables, and IDE tooltips.

## Incorrect

```hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "vpc_cidr" {
  type = string
}

variable "enable_monitoring" {
  type    = bool
  default = true
}
```

**Problem:** Users must read the code or guess what each variable does.

## Correct

```hcl
# Argument order from the Terraform style guide: type, description, default
variable "instance_type" {
  type        = string
  description = "EC2 instance type for the web servers. See https://aws.amazon.com/ec2/instance-types/"
  default     = "t3.micro"
}

variable "vpc_cidr" {
  type        = string
  description = "CIDR block for the VPC. Must be a /16 to /28 range."
}

variable "enable_monitoring" {
  type        = bool
  description = "Enable detailed CloudWatch monitoring for EC2 instances."
  default     = true
}
```

## Best Practices

### Use Upstream Provider Descriptions

When wrapping provider resources, use the same descriptions as the upstream provider documentation:

```hcl
# From AWS provider docs for aws_instance
variable "associate_public_ip_address" {
  type        = bool
  description = "Whether to associate a public IP address with an instance in a VPC."
  default     = false
}
```

### Include Constraints in Description

```hcl
variable "retention_days" {
  type        = number
  description = "Number of days to retain logs. Must be between 1 and 365."
  default     = 30

  validation {
    condition     = var.retention_days >= 1 && var.retention_days <= 365
    error_message = "Retention days must be between 1 and 365."
  }
}
```

### Document Default Behavior

```hcl
variable "tags" {
  type        = map(string)
  description = "Additional tags to apply to all resources. Merged with default tags."
  default     = {}
}

variable "subnet_ids" {
  type        = list(string)
  description = "List of subnet IDs. If not provided, subnets are created automatically."
  default     = null
}
```

Descriptions must be literal strings. References and interpolation (`${...}`) are not allowed in `description`.

## References

- [Variable Block: description](https://developer.hashicorp.com/terraform/language/block/variable#description)
- [Terraform Style Guide](https://developer.hashicorp.com/terraform/language/style)


---

# variable-sensitive

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Sensitive values like passwords and API keys can leak through CLI output, logs, and CI/CD pipelines. Mark them as sensitive and never provide default values for required secrets.

`sensitive = true` only redacts the value in CLI output. The value is still written in plaintext to the state and to saved plan files. To keep a secret out of state and plan files, pass it as an ephemeral value to a write-only argument.

## Incorrect

```hcl
variable "database_password" {
  type    = string
  default = "" # Empty default allows skipping required secret
}

variable "api_key" {
  type = string
  # Not marked sensitive - will show in plan output
}

# In terraform plan output:
# + password = "actual-secret-value"  # LEAKED!
```

**Problem:** Secrets are visible in plan and apply output and in CI logs, and a required secret can be left empty without an error.

## Correct

```hcl
variable "database_password" {
  type        = string
  description = "Database master password. Set via TF_VAR_database_password."
  sensitive   = true
  # No default - forces user to provide value
}

variable "api_key" {
  type        = string
  description = "API key for external service."
  sensitive   = true
}

# Optional secret with auto-generation
variable "random_password" {
  type        = string
  description = "Password. If not provided, one will be generated."
  default     = null
  sensitive   = true
}

resource "random_password" "generated" {
  count   = var.random_password == null ? 1 : 0
  length  = 32
  special = true
}

locals {
  actual_password = coalesce(var.random_password, try(random_password.generated[0].result, null))
}
```

These values are redacted in CLI output but are still stored in the state: a sensitive variable is stored through every resource argument it is assigned to, and `random_password` stores its result. See "Keep Secrets Out of State" below.

## Terraform Output with Sensitive Values

```text
  # aws_db_instance.main will be created
  + resource "aws_db_instance" "main" {
      ...
      + password = (sensitive value)
      ...
    }
```

## Keep Secrets Out of State

An ephemeral value exists only during a single plan or apply and is never written to state or plan files. A write-only argument (suffix `_wo`) accepts an ephemeral value, sends it to the provider, and stores nothing.

Version requirements:

- Ephemeral variables, outputs, and `ephemeral` resource blocks require Terraform 1.10 or later, or OpenTofu 1.11 or later.
- Write-only arguments require Terraform 1.11 or later, or OpenTofu 1.11 or later, and a provider that implements them. The arguments below exist in AWS provider 6.x.

```hcl
variable "database_password" {
  type        = string
  description = "Database master password. Set via TF_VAR_database_password."
  sensitive   = true
  ephemeral   = true
}

variable "database_password_version" {
  type        = number
  description = "Increase this number to send a changed database_password to the database."
  default     = 1
}

resource "aws_db_instance" "main" {
  identifier        = "main"
  engine            = "postgres"
  instance_class    = "db.t4g.micro"
  allocated_storage = 20
  storage_encrypted = true
  username          = "app"
  # ...

  password_wo         = var.database_password
  password_wo_version = var.database_password_version
}
```

An ephemeral variable can only be referenced where its value is not persisted: write-only arguments, `provider` blocks, `ephemeral` resource blocks, provisioner and connection blocks, and other ephemeral variables, locals, and outputs. Assigning it to an ordinary resource argument fails with "Invalid use of ephemeral value" (OpenTofu: "Ephemeral value used in non-ephemeral context").

Because the write-only value is not stored, Terraform cannot detect that it changed. The provider sends the value again only when the matching `_wo_version` argument changes.

An ephemeral variable is not saved in a plan file. Set it for `terraform plan -out=tfplan` and again, with the same value, for `terraform apply tfplan`. Otherwise the apply fails with `No value for required variable`. In a pipeline that plans and applies in separate jobs, such as the workflows in `org-change-workflow`, pass the secret to both jobs.

When the database only needs a password that nobody has to supply, let RDS create and rotate it with `manage_master_user_password = true`.

## Passing Sensitive Values

### Environment Variables

```bash
# Read the value from a secret store so it does not end up in the shell history
export TF_VAR_database_password="$(aws secretsmanager get-secret-value \
  --secret-id prod/database/password --query SecretString --output text)"
terraform apply
```

Do not put secrets in `.tfvars` files, also not in ignored ones.

### HCP Terraform and Terraform Enterprise Variables

Mark variables as "Sensitive" in the UI or API.

### From Secret Stores

A `data` source reads the secret during plan and stores it in the state. An `ephemeral` resource reads it on every run and stores nothing:

```hcl
# Read from AWS Secrets Manager without storing the value in state
ephemeral "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/database/password"
}

resource "aws_db_instance" "main" {
  identifier        = "main"
  engine            = "postgres"
  instance_class    = "db.t4g.micro"
  allocated_storage = 20
  storage_encrypted = true
  username          = "app"
  # ...

  password_wo         = ephemeral.aws_secretsmanager_secret_version.db.secret_string
  password_wo_version = 1
}
```

On versions without ephemeral resources, the `data "aws_secretsmanager_secret_version"` data source with the `password` argument works. The value is marked sensitive but is stored in the state twice, once by the data source and once by the resource.

## Sensitive Outputs

`terraform plan` rejects a root module output that contains a sensitive value unless the output is marked sensitive. Marking it only redacts the CLI output; the value is stored in the state and `terraform output -json` prints it. Prefer not to output secrets at all (see `output-no-secrets`).

```hcl
# Mark outputs containing secrets as sensitive
output "database_connection_string" {
  description = "Database connection string (contains credentials)"
  value       = "postgres://${var.db_user}:${var.db_password}@${aws_db_instance.main.endpoint}/mydb"
  sensitive   = true
}
```

## Warning About State Files

Even with `sensitive = true`, secret values are stored in plaintext in the Terraform state file and in saved plan files. Only ephemeral values and write-only arguments are not stored. Protect state files by:

1. Using remote backends that encrypt at rest
2. Restricting access to state storage
3. Never committing state files to version control
4. Treating saved plan files (`terraform plan -out`) and CI artifacts that contain them like state

HCP Terraform encrypts state at rest. OpenTofu 1.7 and later can also encrypt state and plan files on the client before they are written; Terraform has no client-side state encryption.

```hcl
terraform {
  backend "s3" {
    bucket  = "terraform-state"
    key     = "prod/terraform.tfstate"
    region  = "us-east-1"
    encrypt = true # Enable server-side encryption
  }
}
```

## References

- [Variable Block: sensitive](https://developer.hashicorp.com/terraform/language/block/variable#sensitive)
- [Variable Block: ephemeral](https://developer.hashicorp.com/terraform/language/block/variable#ephemeral)
- [Output Block: sensitive](https://developer.hashicorp.com/terraform/language/block/output#sensitive)
- [Write-only Arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only)
- [Ephemeral Resources](https://developer.hashicorp.com/terraform/language/block/ephemeral)
- [OpenTofu Ephemerality](https://opentofu.org/docs/language/ephemerality/)
- [OpenTofu State and Plan Encryption](https://opentofu.org/docs/language/state/encryption/)


---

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
  default = false # !disable = enable... confusing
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
  description = "Deployment environment (required)"
  nullable    = false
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


---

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


---

