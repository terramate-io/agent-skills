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
