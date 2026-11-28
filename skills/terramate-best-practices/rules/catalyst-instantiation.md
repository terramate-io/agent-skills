# catalyst-instantiation

**Priority:** MEDIUM  
**Category:** Terramate Catalyst

## Why It Matters

A bundle instance file is the source of truth for the infrastructure it describes. `terramate generate` derives the stacks and the Terraform code from it. Editing generated files, or copying a generated stack to get one more bucket or environment, breaks that link. The next generate run removes the edits, and the bundle knows nothing about the copy.

## Incorrect

```bash
# Create a second bucket by copying a generated stack and editing the result
cp -r stacks/prod/s3/acme-app-assets stacks/prod/s3/acme-app-logs
sed -i 's/acme-app-assets/acme-app-logs/' stacks/prod/s3/acme-app-logs/component_bucket_main.tf
```

**Problem:** The copy carries the stack `id` of the original, so Terramate stops with `duplicated ID found on stacks`. The edited file is generated code that no bundle instance owns, and `terramate generate` deletes it.

## Correct

Describe the instance in a file and let Terramate generate everything else. The bundle's `scaffolding.path` is where `terramate ui` and `terramate scaffold` write instance files. Use the same location for hand-written ones. Terramate loads an instance file from any directory.

```yaml
# config/buckets/acme-app-assets.tm.yml
apiVersion: terramate.io/cli/v1
kind: BundleInstance
metadata:
  name: acme-app-assets
  uuid: 3f2b1c9e-8a4d-4c57-9d2e-6b1f0a7c5e11
spec:
  source: /bundles/example.com/s3-bucket/v1
  inputs:
    name: acme-app-assets
environments:
  dev:
    inputs:
      versioning: false
  prod: {}
```

```bash
# Create the stacks and render the component code
terramate generate

# Review, then commit the instance file together with the generated stacks
terramate list
git add config/ stacks/
git commit -m "feat: add acme-app-assets bucket"

# Deploy with the normal workflow
terramate run --changed -- terraform init
terramate run --changed -- terraform plan
```

`terramate generate` reports one stack per environment:

```text
- /stacks/dev/s3/acme-app-assets
	[+] component_bucket_main.tf
	[+] stack.tm.hcl

- /stacks/prod/s3/acme-app-assets
	[+] component_bucket_main.tf
	[+] stack.tm.hcl
```

**Benefits:**
- One reviewed file describes the bucket in every environment
- Changing an input is an edit to the instance file followed by `terramate generate`
- Generated stacks stay reproducible and never contain manual edits
- Bundle upgrades reach every instance through the next generate run

## Additional Context

Creating instances:
- `terramate ui` (Terramate 0.17.0 or later) creates, reconfigures and promotes instances between environments. `terramate scaffold` creates instances, and `terramate scaffold --generate` also runs code generation. Both are interactive terminal programs.
- In automation, or when acting as an agent without a terminal, write the instance file directly and run `terramate generate`. The result is the same.
- Run `terramate generate --detailed-exit-code` in CI. Exit code 2 means an instance changed without regenerating.

Instance rules:
- `metadata.name` must start with a lowercase letter, end with a lowercase letter or digit, and contain only lowercase letters, digits, `-` and `_`. The label of an HCL `bundle` block is not validated, so follow the same rule there. Two instances with the same name fail with `is already defined`.
- Set a `uuid` and never change it. Bundles read it as `bundle.uuid`, typically for resource tags. It is `null` when omitted.
- `source` is a path from the repository root starting with `/`, or a remote source such as `github.com/acme/infra-catalog//bundles/example.com/s3-bucket/v1?ref=v1.2.0`. Relative paths are rejected with `invalid source string`.
- A missing required input fails with `input 'name' is neither provided, nor has a default`. A value of the wrong type fails as well.
- Unknown input names are ignored without a warning in `spec.inputs` (YAML) and in the `inputs = { }` attribute (HCL). A misspelled optional input silently falls back to its default there, so compare the generated code with the intent. Per-environment inputs and the HCL `inputs { }` block form reject them with `unknown input '<name>' in inputs block`.
- Two instances of one bundle must not resolve to the same alias or stack path. Terramate does not report the collision and only one of them takes effect.

Environments:
- Shared values go in `spec.inputs`. Per-environment overrides go under `environments.<id>.inputs`. An environment without overrides is written as `{}`.
- Every environment id must match an `environment` block in the repository, and the bundle must declare `environments { required = true }` (see `catalyst-bundles`).
- Keys placed directly under an environment are rejected with `unexpected attribute`. Only `inputs` and `source` are allowed there.

HCL instances are equivalent. When `environment` blocks are present, shared values must use the `inputs = { }` attribute. A top-level `inputs { }` block is then not applied to the environments. Inside an `environment` block only the block form `inputs { }` is valid.

```hcl
# config/buckets/acme-app-logs.tm.hcl
bundle "acme-app-logs" {
  uuid   = "7c1d9a52-0e3b-4f6a-b8c4-2d5e9f1a3b70"
  source = "/bundles/example.com/s3-bucket/v1"

  inputs = {
    name = "acme-app-logs"
  }

  environment "dev" {}

  environment "prod" {
    inputs {
      versioning = false
    }
  }
}
```

Changing and removing instances:
- To reconfigure, edit the inputs and run `terramate generate`. Stacks are updated in place and keep their `id`.
- Removing an instance file and running `terramate generate` deletes the generated code but keeps `stack.tm.hcl`. Destroy the resources first, then remove the instance, regenerate, and delete the empty stack directory.

```bash
terramate run -C stacks/dev/s3/acme-app-logs -- terraform destroy
terramate run -C stacks/prod/s3/acme-app-logs -- terraform destroy
git rm config/buckets/acme-app-logs.tm.hcl
terramate generate
```

## References

- [Bundle Instantiation](https://terramate.io/docs/cli/reference/blocks/bundle)
- [Instantiate a Bundle via CLI](https://terramate.io/docs/catalyst/how-to/instantiate-bundle-cli)
- [Reconfigure a Bundle](https://terramate.io/docs/catalyst/how-to/reconfigure-bundle)
- [Scaffolding and Code Generation](https://terramate.io/docs/catalyst/concepts/scaffolding-and-generation)
- [terramate scaffold](https://terramate.io/docs/cli/reference/cmdline/scaffold)
- [terramate generate](https://terramate.io/docs/cli/reference/cmdline/generate)
