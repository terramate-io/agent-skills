---
name: terramate-best-practices
description: Terramate CLI, Cloud, and Catalyst best practices and usage guides. This skill should be used when working with Terramate stacks, orchestration, code generation, Cloud integration, or Catalyst components and bundles.
license: MIT
metadata:
  author: terramate
  version: "1.1.0"
---

# Terramate Best Practices

Comprehensive guide for Terramate CLI, Cloud, and Catalyst, maintained by Terramate. Contains best practices and usage patterns for stack management, orchestration, code generation, Cloud integration, and Catalyst components/bundles.

## When to Apply

Reference these guidelines when:
- Creating and organizing Terramate stacks
- Orchestrating commands across multiple stacks
- Using code generation to keep configurations DRY
- Integrating with Terramate Cloud for observability
- Creating Catalyst components and bundles
- Setting up CI/CD workflows with Terramate
- Managing stack dependencies and execution order

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | CLI Fundamentals | CRITICAL | `cli-` |
| 2 | CLI Orchestration | HIGH | `cli-orchestration-` |
| 3 | CLI Code Generation | HIGH | `cli-codegen-` |
| 4 | CLI Configuration | MEDIUM-HIGH | `cli-config-` |
| 5 | Terramate Cloud | MEDIUM-HIGH | `cloud-` |
| 6 | Terramate Catalyst | MEDIUM | `catalyst-` |
| 7 | CI/CD Integration | MEDIUM | `cicd-` |
| 8 | Advanced Patterns | LOW-MEDIUM | `advanced-` |

## Quick Reference

### 1. CLI Fundamentals (CRITICAL)

- `cli-stack-structure` - Organize stacks in a clear directory tree with one state per stack
- `cli-stack-config` - Configure identity, ordering and change triggers in the stack block
- `cli-stack-metadata` - Give stacks stable ids and tags and select stacks with tag filters

### 2. CLI Orchestration (HIGH)

- `cli-orchestration-run` - Run commands across stacks with scoped selections and safeguards
- `cli-orchestration-change-detection` - Limit execution to changed stacks with change detection, watch and triggers
- `cli-orchestration-parallel` - Run independent stacks in parallel while keeping the order of execution
- `cli-orchestration-dependencies` - Declare order with after/before and select dependencies and dependents with the dependency flags

### 3. CLI Code Generation (HIGH)

- `cli-codegen-hcl` - Generate backend and shared Terraform config with generate_hcl
- `cli-codegen-file` - Generate JSON, YAML and text files with generate_file
- `cli-codegen-provider` - Generate provider and required_providers blocks from globals

### 4. CLI Configuration (MEDIUM-HIGH)

- `cli-config-globals` - Define shared values once with hierarchical globals
- `cli-config-lets` - Use lets for block-local computed values instead of globals
- `cli-config-metadata` - Read `terramate.*` metadata variables instead of hardcoding paths and names

### 5. Terramate Cloud (MEDIUM-HIGH)

- `cloud-integration` - Connect a repository to Terramate Cloud with OIDC and stack ids
- `cloud-drift-management` - Detect drift on a schedule and reconcile drifted stacks
- `cloud-observability` - Synchronize previews, deployments and drift so Cloud reflects every stack

### 6. Terramate Catalyst (MEDIUM)

- `catalyst-components` - Package one infrastructure capability behind typed inputs
- `catalyst-bundles` - Compose components into bundles with inputs, stacks and environments
- `catalyst-instantiation` - Create and change infrastructure through bundle instance files

### 7. CI/CD Integration (MEDIUM)

- `cicd-github-actions` - Shared GitHub Actions setup: checkout depth, action, permissions, OIDC
- `cicd-preview-workflows` - Plan changed stacks in pull requests and sync previews
- `cicd-deployment-workflows` - Apply changed stacks on merge, sync deployments, check drift

### 8. Advanced Patterns (LOW-MEDIUM)

- `advanced-workflows` - Define multi-step workflows with Terramate Scripts
- `advanced-codegen-patterns` - tm_dynamic, imports, assertions, stack filters, partial evaluation and .tmgen

## Core Facts

These hold for every rule and are the most common sources of invalid Terramate code:

- Terramate expressions (`global.*`, `terramate.*`, `let.*`, `tm_*` functions) are valid only in Terramate configuration: `*.tm`, `*.tm.hcl`, `generate_hcl`, `generate_file` and `*.tmgen`. They are never valid in a hand-written `.tf` file. Pass values to Terraform through code generation.
- Every Terramate function carries the `tm_` prefix, for example `tm_merge`, `tm_try`, `tm_jsonencode` and `tm_templatefile`.
- Stack metadata is read from variables such as `terramate.stack.id`, `terramate.stack.name`, `terramate.stack.tags` and `terramate.stack.path.relative`. There is no metadata function.
- The `stack` block accepts `id`, `name`, `description`, `tags`, `after`, `before`, `wants`, `wanted_by` and `watch`. Reruns of unchanged stacks use the `terramate trigger` command.
- Generated files are written into the stack directory and committed. Never edit them. Change the Terramate configuration and run `terramate generate`.
- Data reaches Terramate Cloud only through `terramate run` with `--sync-preview`, `--sync-deployment` or `--sync-drift-status`, or through `terramate script run` on a script whose command sets `sync_preview`, `sync_deployment` or `sync_drift_status`.
- Check work with `terramate fmt --detailed-exit-code`, `terramate generate`, `terramate list` and `terramate run --dry-run -- <command>` before proposing it.

## Compatibility

The rules are verified against Terramate CLI 0.17.4. A rule states the minimum version when a feature needs one, for example the dependency flags (0.15.0), bundles and components (0.16.0), and `terramate ui` and bundle references (0.17.0).

## How to Use

Read individual rule files for detailed explanations and code examples:

```
rules/cli-stack-structure.md
rules/cli-orchestration-run.md
rules/cli-codegen-hcl.md
rules/cloud-integration.md
rules/catalyst-components.md
```

Each rule file contains:
- Brief explanation of why it matters
- Incorrect/anti-pattern example with explanation
- Correct/best practice example with explanation
- Additional context and references

## Full Compiled Document

For the complete guide with all rules expanded: `AGENTS.md`
