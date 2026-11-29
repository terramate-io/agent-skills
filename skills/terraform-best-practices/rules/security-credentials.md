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
