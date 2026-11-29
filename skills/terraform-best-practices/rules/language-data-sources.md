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
