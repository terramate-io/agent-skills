# cli-codegen-file

**Priority:** HIGH  
**Category:** CLI Code Generation

## Why It Matters

Stacks need more than HCL: tool configuration, JSON or YAML manifests, READMEs. `generate_file` renders any text file from the same globals and metadata that drive the Terraform code, so these files stay consistent across stacks without being maintained by hand.

## Incorrect

```hcl
# generate_files.tm.hcl (project root)
generate_file "stack.json" {
  content = <<-EOT
    {
      "name": "${terramate.stack.name}",
      "environment": "${global.environment}",
      "owner": "${global.owner}"
    }
  EOT
}

generate_file "/stacks/owners.txt" {
  context = root
  content = "Owner: ${global.owner}"
}
```

**Problem:** JSON built by string interpolation breaks as soon as a value contains a quote or a newline, and the same applies to YAML. The second block fails with `There is no variable named "global"`, because root context has no access to globals or `terramate.stack.*`.

## Correct

```hcl
# generate_files.tm.hcl (project root)

# JSON: one metadata file per stack
generate_file "stack.json" {
  content = tm_jsonencode({
    id          = terramate.stack.id
    name        = terramate.stack.name
    path        = terramate.stack.path.absolute
    environment = global.environment
    owner       = global.owner
  })
}

# YAML: only for stacks tagged "terraform"
generate_file "infracost.yml" {
  condition = tm_contains(terramate.stack.tags, "terraform")

  lets {
    project = {
      path = "."
      name = "${global.environment}-${terramate.stack.name}"
    }
  }

  content = tm_yamlencode({
    version  = "0.1"
    projects = [let.project]
  })
}

# Template with variables: tm_templatefile(path, vars)
generate_file "README.md" {
  content = tm_templatefile("${terramate.root.path.fs.absolute}/templates/README.md.tftpl", {
    name        = terramate.stack.name
    environment = global.environment
    owner       = global.owner
    path        = terramate.stack.path.absolute
  })
}

# Verbatim copy of a file: tm_file(path)
generate_file ".tflint.hcl" {
  content = tm_file("${terramate.root.path.fs.absolute}/templates/tflint.hcl")
}

# Root context: one file for the whole project, written outside of stacks
generate_file "/stacks.json" {
  context = root
  content = tm_jsonencode({
    stacks = terramate.stacks.list
  })
}
```

```text
# templates/README.md.tftpl
# ${name}

Environment: ${environment}
Owner: ${owner}
Path: ${path}
```

Output of `terramate generate` for `stacks/dev/vpc`:

```text
# stacks/dev/vpc/stack.json
{"environment":"dev","id":"dev-vpc","name":"vpc","owner":"platform-team","path":"/stacks/dev/vpc"}

# stacks/dev/vpc/infracost.yml
"projects":
- "name": "dev-vpc"
  "path": "."
"version": "0.1"

# stacks.json (project root)
{"stacks":["/stacks/dev/vpc","/stacks/prod/eks","/stacks/prod/vpc"]}
```

**Benefits:**
- `tm_jsonencode` and `tm_yamlencode` always produce valid, correctly escaped output
- Templates live in real files that editors can highlight, and values are passed in explicitly
- `condition` and `lets` keep targeting logic and helper values inside the block
- Root context produces project-wide files such as a stack inventory exactly once

## Additional Context

`content` must evaluate to a string. Wrap objects in an encoding function.

Contexts:

| | `context = stack` (default) | `context = root` |
|---|---|---|
| Label | Relative path inside the stack, `stack.json` | Absolute project path, `/stacks.json` |
| Written | Once per matching stack | Once per project |
| `terramate.stack.*`, `global.*` | Available | Not available |
| `terramate.root.*`, `terramate.stacks.list`, `tm_*` functions, `let.*` | Available | Available |

File functions:
- `tm_file(path)` takes exactly one argument and returns the file content unchanged.
- `tm_templatefile(path, vars)` renders `${...}` and `%{...}` template sequences using only the variables in `vars`. The template cannot read `global.*` or `terramate.*` directly, so pass what it needs.
- Build paths from `terramate.root.path.fs.absolute` so they resolve the same way for every stack.

Other notes:
- `generate_file` writes the content as is. It adds no "generated" header, so add one yourself in formats that support comments.
- Without a header Terramate cannot recognise these files later. When you delete a `generate_file` block its files stay behind. Set `condition = false` first, run `terramate generate` to remove them, then delete the block.
- A root-context label must not point into a stack directory. Use a stack-context block for files inside stacks.
- In stack context `generate_file` supports the same `stack_filter`, `inherit` and `assert` options as `generate_hcl`. In root context `stack_filter` and `inherit` are schema errors. Do not use `assert` in a root-context block: it is accepted, but a failed assertion does not stop generation and an empty file is written. Validate in a stack-context block or a top-level `assert` instead.
- Use `generate_hcl` for Terraform and other HCL files. It formats the output and keeps Terraform expressions intact.
- Commit generated files, and never edit them by hand. `terramate generate` overwrites them.

## References

- [File Code Generation](https://terramate.io/docs/cli/code-generation/generate-file)
- [generate_file Block Reference](https://terramate.io/docs/cli/reference/blocks/generate-file)
- [Generation Context and Labels](https://terramate.io/docs/cli/code-generation)
- [tm_templatefile](https://terramate.io/docs/cli/reference/functions/tm_templatefile)
- [tm_file](https://terramate.io/docs/cli/reference/functions/tm_file)
- [Metadata Variables](https://terramate.io/docs/cli/reference/variables/metadata)
