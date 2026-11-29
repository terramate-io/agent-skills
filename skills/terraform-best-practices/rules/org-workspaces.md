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
