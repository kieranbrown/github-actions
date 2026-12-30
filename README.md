# GitHub Actions

This repository contains shared actions and workflows.

## Using a workflow

You can call one workflow from within another workflow.
This allows you to reuse workflows, avoiding duplication and making your
workflows easier to maintain. For more information, see
[Reusing workflows.](https://docs.github.com/en/actions/learn-github-actions/reusing-workflows).

### Example Workflow

```yaml
name: Digger Workflow

on:
  issue_comment:
    types: [created]
  pull_request:
    branches: [ "main" ]
    types: [ opened, synchronize, closed ]
  schedule: ## 5am every week on Saturday
    - cron: '0 5 * * 6'

jobs:
  digger-job:
    uses: kieranbrown/github-actions/.github/workflows/digger-workflow.yaml@v1
    secrets:
      env: | # variables for digger.yaml and Terraform, one per line
        CLOUDFLARE_API_TOKEN=${{ secrets.CLOUDFLARE_API_TOKEN }}
      slack-webhook-url: ${{ secrets.DIGGER_SLACK_WEBHOOK_URL }}
    permissions:
      actions: write       # required for plan persistence
      contents: write      # required to merge PRs
      id-token: write      # required for workload-identity-federation
      pull-requests: write # required to post PR comments
      statuses: write      # required to validate combined PR status
```

### Saving Digger's plans

Give Digger a bucket in R2 or other S3-compatible storage, and `digger apply`
runs the exact plan it saved. Without these settings, it makes a fresh plan.

```yaml
    secrets:
      plan-storage-access-key: ${{ secrets.CLOUDFLARE_S3_ACCESS_KEY }}
      plan-storage-secret-key: ${{ secrets.CLOUDFLARE_S3_SECRET_KEY }}
    with:
      plan-storage-bucket: my-bucket
      plan-storage-endpoint: https://<account-id>.r2.cloudflarestorage.com
```

Terraform doesn't get these keys. To give it AWS keys of its own, add them to
`env` or set `aws-role-to-assume`.

## Contributing

Please ensure you have [pre-commit framework](https://pre-commit.com)
installed and configured before submitting your Pull Request.

The included [Brewfile](./Brewfile) includes all dependencies necessary
to run this project. You can install these dependencies with `brew bundle`.
