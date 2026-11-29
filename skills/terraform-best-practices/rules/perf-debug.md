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
