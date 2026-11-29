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
