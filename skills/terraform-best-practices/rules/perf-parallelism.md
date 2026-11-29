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
