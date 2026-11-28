# cli-stack-structure

**Priority:** CRITICAL  
**Category:** CLI Fundamentals

## Why It Matters

A stack is a directory that holds infrastructure code, its own state, and a `stack {}` block. The directory tree is the data model for everything else in Terramate: globals are inherited down the tree, parent stacks run before child stacks, and change detection works per stack. A clear tree with small stacks gives short plans, a small blast radius, and parallel execution.

## Incorrect

```text
infrastructure/
├── main.tf          # VPC, EKS, RDS, IAM for dev and prod
├── variables.tf
├── dev.tfvars
└── prod.tfvars
```

```bash
# Every change plans every resource in every environment
terraform plan -var-file=prod.tfvars
```

**Problem:** One root module and one state hold everything. No directory contains a `stack {}` block, so Terramate has nothing to orchestrate. Every change plans all resources, environments share a blast radius, and nothing can run in parallel.

## Correct

```text
.
├── terramate.tm.hcl          # project config
├── globals.tm.hcl            # globals inherited by all stacks
├── modules/                  # local Terraform modules, no stack block
│   └── vpc/
└── stacks/
    ├── dev/
    │   ├── globals.tm.hcl    # environment = "dev"
    │   └── vpc/
    │       ├── stack.tm.hcl
    │       └── main.tf
    └── prod/
        ├── globals.tm.hcl    # environment = "prod"
        ├── vpc/
        │   ├── stack.tm.hcl
        │   ├── main.tf
        │   └── subnets/      # child stack, runs after its parent
        │       ├── stack.tm.hcl
        │       └── main.tf
        └── eks/
            ├── stack.tm.hcl
            └── main.tf
```

```bash
# Create a stack: makes the directory and a stack.tm.hcl with a generated UUID as id
terramate create stacks/prod/vpc \
  --name "prod-vpc" \
  --description "Production VPC" \
  --tags aws,prod,networking

# Child stack nested in its parent
terramate create stacks/prod/vpc/subnets

# List all stacks, and list them in execution order
terramate list
terramate list --run-order
```

`terramate list --run-order` prints parents before their children. `eks` comes last here because its stack block orders it after the networking stacks (see `cli-stack-config`):

```text
stacks/dev/vpc
stacks/prod/vpc
stacks/prod/vpc/subnets
stacks/prod/eks
```

**Benefits:**
- Each stack has its own state, so plans are short and failures stay contained
- Directories like `stacks/prod` carry configuration that all stacks below inherit
- Nesting gives ordering for free: `vpc` runs before `vpc/subnets`
- `terramate -C stacks/prod list` scopes any command to a subtree. With `-C`, `list` prints paths relative to that directory
- Sibling stacks without ordering between them can run in parallel

## Additional Context

Onboarding existing code:

```bash
# Add a stack.tm.hcl to every Terraform or OpenTofu root module
# (directories that define a backend or provider block). Modules are skipped.
terramate create --all-terraform

# Same for Terragrunt modules
terramate create --all-terragrunt

# Add a UUID to existing stacks that have no id
terramate create --ensure-stack-ids
```

Layout guidelines:
- A stack is detected by the `stack {}` block, not by the file name. `stack.tm.hcl` is the convention. Only one `stack` block is allowed per directory.
- Keep one state per stack. Do not share a backend key between stacks. Derive the key from the stack path or id through code generation.
- Group by what changes together and who owns it: environment first (`stacks/<env>/<service>`), or service first (`stacks/<service>/<env>`). Pick one and keep it consistent.
- Nest a stack only when it truly depends on its parent. Nesting implies order of execution.
- Keep reusable Terraform modules outside the stack tree (for example `modules/`). Stacks that use a local module are marked as changed when the module changes.
- `terramate create` runs code generation after creating the stack. Pass `--no-generate` to skip it.
- A file named `.tmskip` in a directory makes Terramate ignore that directory and everything below it.

## References

- [Stacks](https://terramate.io/docs/cli/stacks)
- [Create Stacks](https://terramate.io/docs/cli/stacks/create)
- [Nesting Stacks](https://terramate.io/docs/cli/stacks/nesting)
- [terramate create](https://terramate.io/docs/cli/reference/cmdline/create)
- [Import existing Terraform](https://terramate.io/docs/get-started/terraform)
