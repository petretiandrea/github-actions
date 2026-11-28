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

## `go-mod-tidy.yml` (reusable workflow)

Runs `go mod tidy` in every `go.mod` and pushes a commit to the Renovate PR.
For Go monorepos where a core module is consumed via `replace`: Renovate only
tidies the module it updates. Runs only for same-repo PRs opened by `actor`
(default `renovate[bot]`). The caller must use `pull_request_target` and grant
`contents: write`.

Inputs: `go-version-file` (default `go.mod`), `actor`, `commit-message`.
Optional secret `token`: pushes with the default `GITHUB_TOKEN` do not retrigger
CI, so pass a GitHub App token or fine-grained PAT if checks must run on the
tidy commit. Pair it with `gitIgnoredAuthors` in `renovate.json` (see below).

```yaml
name: Renovate Go tidy
on:
  pull_request_target:
    types: [opened, reopened, synchronize]
    paths: ["**/go.mod", "**/go.sum"]

permissions:
  contents: write

jobs:
  tidy:
    uses: petretiandrea/github-actions/.github/workflows/go-mod-tidy.yml@v1
    with:
      go-version-file: core/go.mod
    secrets:
      token: ${{ secrets.RENOVATE_TIDY_TOKEN }} # optional
```

Renovate stops rebasing a PR that has commits from other authors. Add
`"gitIgnoredAuthors": ["41898282+github-actions[bot]@users.noreply.github.com"]`
to `renovate.json` so the tidy commit does not block rebases.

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
