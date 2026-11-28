# catalyst-components

**Priority:** MEDIUM  
**Category:** Terramate Catalyst

## Why It Matters

A component packages one infrastructure capability, such as a bucket, a VPC or a queue, behind a typed input contract. Bundles and stacks reference it by `source`, and `terramate generate` renders its code into every stack that uses it. Without components the same module wiring is copied from stack to stack and drifts apart. Components require Terramate 0.16.0 or later.

## Incorrect

```hcl
# stacks/prod/s3/app-assets/main.tf (hand-written, then copied to every bucket stack)
module "s3_bucket" {
  source  = "terraform-aws-modules/s3-bucket/aws"
  version = "~> 5.0"

  bucket = "acme-app-assets"

  versioning = {
    enabled = true
  }
}
```

```hcl
# stacks/dev/s3/app-logs/main.tf (a copy that has already drifted)
module "s3_bucket" {
  source  = "terraform-aws-modules/s3-bucket/aws"
  version = "4.1.0"

  bucket = "acme-app-logs"
}
```

**Problem:** Each stack owns a private copy of the module wiring. Module versions and security defaults diverge, nothing validates the values, and a bundle has no definition it could reference.

## Correct

Define the component once. Use one directory per component, with the major version in the path and in the class.

```hcl
# components/example.com/aws-s3-bucket/v1/component.tm.hcl
define component metadata {
  class        = "example.com/aws-s3-bucket/v1"
  version      = "1.0.0"
  name         = "AWS S3 Bucket"
  description  = "Private, versioned S3 bucket that follows the platform defaults."
  technologies = ["terraform", "aws"]
}

define component {
  input "name" {
    type        = string
    description = "Name of the S3 bucket"
  }

  input "versioning" {
    type        = bool
    description = "Enable object versioning"
    default     = true
  }

  input "tags" {
    type        = map(string)
    description = "Tags applied to the bucket"
    default     = {}
  }
}
```

```hcl
# components/example.com/aws-s3-bucket/v1/main.tm.hcl
generate_hcl "main.tf" {
  content {
    module "s3_bucket" {
      source  = "terraform-aws-modules/s3-bucket/aws"
      version = "~> 5.0"

      bucket = component.input.name.value

      versioning = {
        enabled = component.input.versioning.value
      }

      tags = component.input.tags.value
    }
  }
}
```

Instantiate it with a `component` block. This normally happens inside a bundle stack (see `catalyst-bundles`), but a stack can also use a component directly:

```hcl
# stacks/prod/s3/acme-audit-logs/stack.tm.hcl
stack {
  id   = "prod-s3-acme-audit-logs"
  name = "S3 bucket acme-audit-logs"
}

component "bucket" {
  source = "/components/example.com/aws-s3-bucket/v1"

  inputs {
    name = "acme-audit-logs"
    tags = {
      environment = "prod"
    }
  }
}
```

`terramate generate` renders the code into the stack. Files from `generate_hcl` blocks are prefixed with `component_<component name>_`:

```hcl
# stacks/prod/s3/acme-audit-logs/component_bucket_main.tf
// TERRAMATE: GENERATED AUTOMATICALLY DO NOT EDIT

module "s3_bucket" {
  bucket = "acme-audit-logs"
  source = "terraform-aws-modules/s3-bucket/aws"
  tags = {
    environment = "prod"
  }
  version = "~> 5.0"
  versioning = {
    enabled = true
  }
}
```

**Benefits:**
- Module wiring, versions and defaults live in one reviewed definition
- Inputs are typed, so a wrong value fails at `terramate generate`, before any plan
- Bundles compose the component without knowing its internals
- Upgrading every consumer is one change to the component plus `terramate generate`

## Additional Context

Metadata and inputs:
- `class`, `version` and `name` are required in `define component metadata`. `description` and `technologies` are optional.
- An input without `default` is required. A missing value fails generation with `input 'name' is neither provided, nor has a default`.
- Read values as `component.input.<name>.value`. Keep component code dependent on its own inputs only, and let the bundle pass values through the `inputs` of its `component` block. A component that reads `bundle.*` breaks silently outside a bundle: the expression is copied unevaluated into the generated file (`bucket = bundle.uuid`) and only Terraform reports the error.
- Supported types are `string`, `number`, `bool`, `any`, `list(<type>)`, `set(<type>)`, `map(<type>)`, `tuple(<type>, ...)` and `object`. `list` and `map` need an element type. The Terraform form `object({ fifo = bool })` is rejected. Describe object fields with `attribute` blocks instead:

```hcl
# components/example.com/aws-sns-topic/v1/inputs.tm.hcl
define component {
  input "settings" {
    type        = object
    description = "Topic settings"
    default     = { fifo = false }

    attribute "fifo" {
      type        = bool
      description = "Create a FIFO topic"
    }
  }
}
```

Component code:
- Every `generate_hcl` and `generate_file` block in the component directory is rendered into the consuming stack.
- For a Terraform module in the same repository, wrap the path in `tm_source()`. `source = tm_source(".")` in `/modules/sns-topic` becomes `../../../../modules/sns-topic` in the stack `/stacks/prod/sns/alerts`. Registry and git sources need no wrapper.

Sources:
- Use a path from the repository root (`/components/example.com/aws-s3-bucket/v1`) or a remote source such as `github.com/acme/infra-catalog//components/aws-s3-bucket/v1?ref=v1.2.0`.
- A relative path works for a `component` block inside a bundle stack, where it is resolved from the bundle directory. A `component` block placed directly in a stack rejects relative paths with `invalid source string`.
- Terramate 0.17.0 and later find component definitions anywhere in the repository. Earlier versions require them under `/components`.

Bootstrap a component from an existing module:

```bash
# Infers inputs from the module's variables and writes component.tm.hcl next to them
terramate component create modules/sns-topic
```

- The command needs a git remote named `origin`.
- Review the result before use. Set `class` to a namespaced, versioned value, rename the generated `module "name"` label, replace the generated `source` (`//modules/...`) with `tm_source(".")` or a pinned remote source, and rewrite every `object({...})`, `optional(...)` or other Terraform-only type to `object` plus `attribute` blocks. `terramate generate` rejects the generated component only when an input has a Terraform-only type. With simple types it succeeds and writes `source = "//modules/..."` into the stack, which Terraform cannot resolve, so do not treat a passing generate as proof that the component is ready.

## References

- [Components](https://terramate.io/docs/catalyst/concepts/components)
- [Component Definition](https://terramate.io/docs/cli/reference/blocks/define-component)
- [Component Instantiation](https://terramate.io/docs/cli/reference/blocks/component)
- [Convert a Terraform Module to a Component](https://terramate.io/docs/catalyst/how-to/convert-module-to-component)
- [tm_source](https://terramate.io/docs/catalyst/reference/functions/tm_source)
- [terramate component create](https://terramate.io/docs/cli/reference/cmdline/component/component-create)
