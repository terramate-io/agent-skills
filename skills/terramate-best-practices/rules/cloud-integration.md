# cloud-integration

**Priority:** MEDIUM-HIGH  
**Category:** Terramate Cloud

## Why It Matters

Terramate Cloud only receives data that Terramate CLI sends while it runs your commands. The repository has to name the organization and region, every stack needs a stable `id`, and the CLI needs a credential. In CI that credential should be a short-lived OIDC token, not a stored secret.

## Incorrect

```yaml
# .github/workflows/deploy.yml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: terramate-io/terramate-action@v3
      - run: terramate run --changed --sync-deployment -- terraform apply -auto-approve
        env:
          TMC_TOKEN: ${{ secrets.TMC_TOKEN }}
```

```hcl
# stacks/prod/vpc/stack.tm.hcl
stack {
  name = "prod-vpc"
}
```

**Problem:** A long-lived organization API key is stored as a secret although GitHub OIDC is available. No cloud organization is configured. The organization is mandatory for all cloud features (Terramate 0.13.0 or later), so in CI the sync is disabled with a warning and locally the command fails. The stack has no `id`. In CI this disables the sync with a warning and the apply runs unrecorded. Locally it is an error. The checkout has no history, so `--changed` cannot compare against the base.

## Correct

```hcl
# terramate.tm.hcl
terramate {
  config {
    cloud {
      organization = "acme" # organization short name
      location     = "eu"   # "eu" (default) or "us", must match where you signed up
    }
  }
}
```

```hcl
# stacks/prod/vpc/stack.tm.hcl
stack {
  id          = "3b6f1c2e-9a47-4d0b-8c55-1f2e7a9d4c10"
  name        = "prod-vpc"
  description = "Production VPC"
  tags        = ["prod", "networking"]
}
```

```bash
# Give every existing stack an id, then commit the result
terramate create --ensure-stack-ids

# Local machine: browser login, then check the session
terramate cloud login            # or --google, --github, --sso
terramate cloud info
```

```yaml
# .github/workflows/deploy.yml (excerpt)
permissions:
  id-token: write      # OIDC token for Terramate Cloud and the cloud provider
  contents: read
  pull-requests: read
  checks: read
```

**Benefits:**
- CI authenticates with a token that is valid only for the workflow run
- No secret to rotate, leak, or share between repositories
- Stack ids keep cloud history attached to a stack when it is moved or renamed
- The same repository config works locally and in CI

## Additional Context

Credential detection order in the CLI:

1. `TMC_TOKEN` environment variable holding an organization API key
2. GitHub Actions OIDC (needs `id-token: write`)
3. GitLab OIDC through an ID token named `TM_GITLAB_ID_TOKEN` with audience `api.terramate.io` (`us.api.terramate.io` for the US location)
4. The user session written by `terramate cloud login` to `~/.terramate.d/credentials.tmrc.json`

If none is found, the result depends on where the CLI runs. With the `CI` environment variable set, as in all common CI systems, the CLI prints the warning `disabling the cloud features` and still runs the wrapped command, unsynchronized. On a local machine the command fails before anything runs.

Guidance:
- For GitHub and GitLab OIDC, the organization must trust the repository. Configure the trust in the organization's general settings in Terramate Cloud.
- Use `TMC_TOKEN` only where OIDC is unavailable, such as Bitbucket Pipelines or a container isolated from the runner. API keys are created by organization admins and shown once.
- Never use a personal `terramate cloud login` session in automation.
- `TM_CLOUD_ORGANIZATION` overrides `terramate.config.cloud.organization`. The `cloud_organization` input of `terramate-io/terramate-action` sets this variable.
- Expose `GITHUB_TOKEN` to commands that sync, so the CLI can attach pull request and commit metadata. `--sync-preview` does not work without it.
- Stack ids are case-insensitive and must be unique in the repository. `terramate create` generates a UUID for new stacks.
- In CI, a Terramate Cloud problem (unreachable API, missing credential, a stack without `id`) does not fail the job. The CLI warns `disabling the cloud features` and runs the command without syncing. Search the job log for that warning when data is missing. Locally the same problems are errors, and `terramate cloud info` shows the session.
- Data reaches Terramate Cloud through `terramate run --sync-deployment`, `--sync-preview` and `--sync-drift-status`, or through the matching `sync_*` command options in a script. There is no separate upload command.

## References

- [Connect Terramate CLI to Terramate Cloud](https://terramate.io/docs/cloud/on-boarding)
- [CLI Authentication](https://terramate.io/docs/cli/reference/cmdline/cloud)
- [terramate cloud login](https://terramate.io/docs/cli/reference/cmdline/cloud/cloud-login)
- [Project Configuration](https://terramate.io/docs/cli/projects/configuration)
- [API Keys](https://terramate.io/docs/cloud/organization/api-keys)
- [Organization Settings](https://terramate.io/docs/cloud/organization/settings)
