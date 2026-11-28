# catalyst-bundles

**Priority:** MEDIUM  
**Category:** Terramate Catalyst

## Why It Matters

A bundle is the unit that developers and agents consume. It declares a small input contract, the stacks to create, and the components each stack contains. A well-designed bundle derives its alias and stack paths from its inputs and environment, so every instance lands in its own stacks and the generated code never needs manual edits. Bundles require Terramate 0.16.0 or later.

## Incorrect

```hcl
# bundles/s3/bundle.tm.hcl
define bundle metadata {
  class   = "s3"
  version = "1.0.0"
  name    = "S3"
}

define bundle {
  input "name" {
    type = string
  }
}

define bundle stack "bucket" {
  metadata {
    path = "/stacks/prod/s3/bucket"
  }

  component "bucket" {
    source = "/components/example.com/aws-s3-bucket/v1"
    inputs = {
      name = bundle.input.name.value
    }
  }
}
```

**Problem:** The stack path is fixed, so every instance targets the same stack. Terramate does not report the collision. Only one instance takes effect and the others are silently ignored. The class has no namespace or version, and the input has no `description` and no `prompt` block with a `text`, so `terramate ui` does not offer it.

## Correct

```hcl
# bundles/example.com/s3-bucket/v1/bundle.tm.hcl
define bundle metadata {
  class       = "example.com/s3-bucket/v1"
  version     = "1.0.0"
  name        = "S3 Bucket"
  description = "A private, versioned S3 bucket per environment."
}

define bundle {
  alias = bundle.let.slug

  environments {
    required = true
  }

  input "name" {
    type        = string
    description = "Bucket name without the environment suffix"
    immutable   = true

    prompt {
      text = "Bucket name"
    }
  }

  input "versioning" {
    type        = bool
    description = "Keep previous object versions"
    default     = true

    prompt {
      text = "Enable versioning"
    }
  }

  lets {
    slug        = tm_slug(bundle.input.name.value)
    bucket_name = "${let.slug}-${bundle.environment.id}"
  }

  scaffolding {
    path = "/config/buckets/${bundle.let.slug}.tm.yml"
    name = bundle.let.slug
  }

  export "bucket_name" {
    value = bundle.let.bucket_name
  }
}

define bundle stack "bucket" {
  metadata {
    path        = "/stacks/${bundle.environment.id}/s3/${bundle.let.slug}"
    name        = "S3 bucket ${bundle.let.bucket_name}"
    description = "S3 bucket ${bundle.let.bucket_name} in ${bundle.environment.name}"
    tags        = [bundle.class, "s3", "environment/${bundle.environment.id}"]
  }

  component "bucket" {
    source = "/components/example.com/aws-s3-bucket/v1"

    inputs = {
      name       = bundle.let.bucket_name
      versioning = bundle.input.versioning.value
      tags = {
        environment = bundle.environment.id
        bundle-uuid = bundle.uuid
      }
    }
  }
}
```

The environments the bundle can target are declared in a file in the repository root directory. `environment` blocks in subdirectories are ignored:

```hcl
# environments.tm.hcl
environment {
  id          = "dev"
  name        = "Development"
  description = "Development environment"
}

environment {
  id           = "prod"
  name         = "Production"
  description  = "Production environment"
  promote_from = "dev"
}
```

**Benefits:**
- Each instance and environment gets its own stack, for example `/stacks/prod/s3/acme-app-assets`
- Consumers answer two questions instead of learning the module
- Naming, tagging and stack layout are decided once by the bundle author
- Other bundles can read `bucket_name` through the export instead of duplicating the naming rule

## Additional Context

Structure:
- Use one bundle per directory. `define bundle metadata` requires `class`, `version` and `name`.
- `alias`, `input`, `lets`, `scaffolding`, `environments` and `export` go inside `define bundle { }`. The label forms `define bundle lets { }`, `define bundle scaffolding { }` and `define bundle export "<name>" { }` are equivalent, which allows splitting a large bundle across files such as `inputs.tm.hcl` and `lets.tm.hcl`.
- Available values are `bundle.input.<name>.value`, `bundle.let.<name>`, `bundle.class`, `bundle.uuid`, `bundle.file.path.absolute|relative|basename` (the instance file) and `bundle.environment.available`. When the instance has environments, `bundle.environment.id`, `.name`, `.description` and `.promote_from` are set as well. `bundle.alias` and `bundle.export` cannot be read inside the definition. `bundle.uuid` is `null` when the instance sets no `uuid`.
- `lets` requires Terramate 0.17.1 or later. Inside the `lets` block refer to a sibling value as `let.<name>`.

Inputs:
- Give every input a `type` and a `description`. An input without `default` is required.
- `terramate ui` only shows inputs whose `prompt` block sets `text`. The block accepts `text`, `options`, `multiselect`, `multiline` and `condition`. The attribute form `prompt = "..."` is deprecated since Terramate 0.17.0 and prints a warning.
- Mark inputs that feed the alias or a stack path as `immutable = true`. Changing them would move the instance to a new stack. `immutable` is enforced by `terramate ui` only. Editing the value in the instance file is not blocked.
- Types follow the same rules as component inputs, see `catalyst-components`.

Stacks:
- `metadata` accepts `path`, `name`, `description`, `tags`, `after`, `before`, `wants`, `wanted_by` and `watch`. A `path` starting with `/` is resolved from the repository root. Any other path is relative to the instance file.
- `terramate generate` creates missing stacks and writes only the stack `id` to `stack.tm.hcl`. Name, description and tags come from the bundle on every run, so `terramate list --tags s3` selects all bundle stacks.
- Add `condition = <bool expression>` to a `define bundle stack` block to create a stack only for some inputs.

References between bundles:

```hcl
# bundles/example.com/worker/v1/inputs.tm.hcl (excerpt)
define bundle {
  input "queue" {
    type        = bundle("example.com/sqs-queue/v1")
    description = "Queue the worker consumes"

    prompt {
      text = "Queue"
    }
  }
}
```

- `type = bundle("<class>")` requires Terramate 0.17.0 or later, and `list(bundle("<class>"))` requires 0.17.3 or later. The instance supplies the alias of the referenced instance.
- Read the referenced instance as `bundle.input.queue.value.alias`, `bundle.input.queue.value.input.<name>.value` and `bundle.input.queue.value.export.<name>.value`.
- A reference is resolved inside the same environment. The referenced instance must exist in every environment of the referencing instance, otherwise generation fails with `could not be resolved - either missing, or circular dependency`.
- Prefer a typed input over a `tm_bundle("<class>", "<alias>")` lookup, because the dependency is then explicit. Inside a bundle definition only `tm_bundle` is available, and a lookup that matches nothing fails with `could not be resolved - either missing, or circular dependency`. In `generate_hcl`, `generate_file` and component code `tm_bundle` returns `null` when nothing matches and `tm_bundles("<class>")` lists the instances of a class. Wrap either lookup in `tm_try`. In a generate block outside a component there is no current environment, so pass the environment id as third argument: `tm_bundle("<class>", "<alias>", "dev")`.

Environments:
- A bundle accepts environments only when it declares `environments { required = true }`. Every instance of such a bundle must then list at least one environment, otherwise generation fails with `requires an environment but none was specified`. Without the block, or with `required = false`, an instance that sets environments fails with `does not support environments`.
- Environment ids in instances must match an `environment` block. `promote_from` defines the promotion order used by `terramate ui`.

Distribution:

```bash
# Write bundles, components and a terramate_packages.json manifest to dist/catalog
terramate package create dist/catalog --name "Platform catalog"
```

- Consumers list the published location in `scaffold { package_sources = ["github.com/acme/infra-catalog?ref=v1.2.0"] }` in their root configuration.
- Terramate 0.17.0 and later find bundle definitions anywhere in the repository. Earlier versions require them under `/bundles`.

## References

- [Bundles](https://terramate.io/docs/catalyst/concepts/bundles)
- [Bundle Definition](https://terramate.io/docs/cli/reference/blocks/define-bundle)
- [The environment block](https://terramate.io/docs/cli/reference/blocks/environment)
- [Collections](https://terramate.io/docs/catalyst/concepts/collections)
- [tm_bundle](https://terramate.io/docs/catalyst/reference/functions/tm_bundle)
- [tm_bundles](https://terramate.io/docs/catalyst/reference/functions/tm_bundles)
- [terramate package create](https://terramate.io/docs/cli/reference/cmdline/package/package-create)
