# BreachSAFE Organization Configurations

Organization-wide GitHub configurations, reusable workflows, and security policies.

## Reusable Workflows

### Secret & PII Scanning (Gitleaks)

Call from any BreachSAFE repo:

```yaml
# .github/workflows/secret-scanning.yml
name: Secret Scanning

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  gitleaks:
    uses: BreachSAFE/.github/.github/workflows/gitleaks.yml@main
```

To use a repo-specific config instead of the shared one:

```yaml
jobs:
  gitleaks:
    uses: BreachSAFE/.github/.github/workflows/gitleaks.yml@main
    with:
      config-path: .gitleaks.toml
```

## Security

- `security/.gitleaks.toml` - Shared secret and PII detection rules
