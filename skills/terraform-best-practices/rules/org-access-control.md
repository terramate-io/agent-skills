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
