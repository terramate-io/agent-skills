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
