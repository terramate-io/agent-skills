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
