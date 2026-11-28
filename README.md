# github-actions

Reusable GitHub Actions workflows.

## `trivy.yml` (reusable workflow)

Trivy scan for Kubernetes/Helm misconfigurations and secrets. Reports in the run
summary and as a PR comment. Outputs: `total`, `critical`, `outcome`.

Inputs: `scan-ref` (default `.`), `severity` (default `HIGH,CRITICAL`).

## `telegram-notify` (action)

Generic Telegram message. Inputs: `bot-token`, `chat-id`, `message` (HTML),
optional `thread-id` and `link-text` (link to the run, default `Report`).
Skips quietly when token or chat id are empty.

## `renovate.yml` (reusable workflow)

Self-hosted Renovate, run with `npx` on the runner (not in Docker) so
`postUpgradeTasks` can use toolchains installed by the workflow, for example Go
for `go mod tidy` across a monorepo. The caller owns the triggers.

Inputs: `renovate-version` (default `44`), `go-version-file` (empty skips Go),
`allowed-post-upgrade-commands` (JSON array of regexes), `log-level`.
Secret `token` (required): GitHub App token or PAT with contents, pull requests,
issues and workflows write. Disable the Mend Renovate app on the repo.

```yaml
name: Renovate
on:
  schedule:
    - cron: "0 3 * * 1"
  workflow_dispatch:
  issues:
    types: [edited]          # Dependency Dashboard checkboxes
  pull_request:
    types: [edited]          # rebase/retry checkbox in Renovate PRs

concurrency:
  group: renovate
  cancel-in-progress: false

jobs:
  renovate:
    if: >-
      github.event_name == 'schedule' || github.event_name == 'workflow_dispatch' ||
      (github.event_name == 'issues' && github.event.issue.title == 'Dependency Dashboard' && github.actor != 'renovate[bot]') ||
      (github.event_name == 'pull_request' && startsWith(github.head_ref, 'renovate/') && github.actor != 'renovate[bot]')
    uses: petretiandrea/github-actions/.github/workflows/renovate.yml@v1
    with:
      go-version-file: core/go.mod
      allowed-post-upgrade-commands: '["^\\./scripts/go-tidy-all\\.sh$"]'
    secrets:
      token: ${{ secrets.RENOVATE_TOKEN }}
```

## Example

```yaml
name: Trivy
on:
  pull_request:
  schedule:
    - cron: '0 3 * * 1'
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: write

jobs:
  trivy:
    uses: petretiandrea/github-actions/.github/workflows/trivy.yml@v1

  notify:
    needs: trivy
    if: always() && (github.event_name == 'schedule' || github.event_name == 'workflow_dispatch')
    runs-on: ubuntu-24.04
    steps:
      - uses: petretiandrea/github-actions/telegram-notify@v1
        with:
          bot-token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          chat-id: ${{ secrets.TELEGRAM_CHAT_ID }}
          thread-id: ${{ secrets.TELEGRAM_THREAD_ID }}
          message: >-
            ${{ needs.trivy.outputs.outcome == 'success'
            && format('🔐 <b>Trivy</b> {0}: {1} findings ({2} critical)', github.repository, needs.trivy.outputs.total, needs.trivy.outputs.critical)
            || format('⚠️ <b>Trivy</b> {0}: scan did not complete', github.repository) }}
```

Secrets are set per repository or per organization.
