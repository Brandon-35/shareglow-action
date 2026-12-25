# Shareglow GitHub Action

Fail the pull request when a page's link preview is broken. This action has [Shareglow](https://getshareglow.com) scan the pages you list with `POST /v1/scan`, fails the job when a page has Open Graph errors (a missing `og:title`, `og:image`, ...), and keeps **one** preview comment on the pull request, edited in place on every re-run. It is for teams who want to catch this before a link is shared.

**Free plan:** $0, with GitHub Action use up to 100 API calls a day (one call per page scanned). Paid plans are Starter $29, Growth $59 and Scale $199 a month; see [pricing](https://app.getshareglow.com/pricing).

## Setup

1. [Sign up](https://app.getshareglow.com/sign-up) and create an API key at https://app.getshareglow.com/developer.
2. Add it to your repository as the secret `SHAREGLOW_API_KEY`.
3. Save this as `.github/workflows/og-preview.yml` and replace the URL with your own pages:

```yaml
name: Link preview check
on: pull_request
permissions:
  pull-requests: write
jobs:
  og-preview:
    runs-on: ubuntu-latest
    steps:
      - uses: Brandon-35/shareglow-action@v1
        with:
          api-key: ${{ secrets.SHAREGLOW_API_KEY }}
          urls: |
            https://preview-${{ github.event.pull_request.number }}.example.com/
```

The pages must be publicly reachable and already deployed when the job runs. No checkout step is needed. Pull requests from forks do not receive repository secrets, so the job fails there with a missing `api-key`.

## Inputs and outputs

**Pin a release tag** (for example `@v1`, or a full commit SHA) rather than `main`, so a change on the default branch cannot alter your CI.

| Input          | Default                        | Meaning                                                                                     |
| -------------- | ------------------------------ | ------------------------------------------------------------------------------------------- |
| `api-key`      | required                       | `sk_live_...` key, from a repository secret. Never printed in the log.                      |
| `urls`         | required                       | One URL per line, at most 20 (every scan is a metered API call).                            |
| `fail-on`      | `error`                        | `error`, `warning` or `never`. A page that cannot be scanned always fails (unless `never`). |
| `comment`      | `true`                         | Set `false` to skip the PR comment (the step summary is still written).                     |
| `github-token` | `${{ github.token }}`          | Needs `pull-requests: write`.                                                               |
| `api-url`      | `https://app.getshareglow.com` | Shareglow API origin.                                                                       |

Output `result` is `pass` or `fail`. Outside a `pull_request` event no comment is posted.

## How it runs

The action has no dependencies: it runs `src/main.ts` on Node 22 (type stripping). It sets up Node 22 with `actions/setup-node`, so later steps in the same job use Node 22 too. The pages you list are fetched
by the Shareglow scanner, which blocks private IPs, caps redirects and size; the action only talks to the Shareglow
and GitHub APIs, with a timeout, a response size cap and no redirects.

Source of truth: the Shareglow monorepo (`packages/github-action`); this repo is a published mirror. MIT licensed.
