# choose-runner

Reusable GitHub Actions workflow that decides where a job runs: the
homelab's on-demand runners (via **runner-dispatcher**) or a GitHub-hosted
fallback.

> **v2 (branch `v2`, not yet tagged)** — no PAT, no per-repo secret. It
> reads the dispatcher's public `GET /status` (`{"linux":"up","macos":"up"}`)
> and outputs `["self-hosted","cmaks-linux"]` / `["self-hosted","cmaks-macos"]`
> when the pool is up, else `ubuntu-latest` / `macos-15` (also when the
> endpoint is unreachable: 5 s timeout, one retry). The dispatcher starts a
> fresh ephemeral JIT runner for each queued job, so there is nothing to
> keep online. The v1 notes are kept at the bottom; `@v1` keeps working.

## Usage (v2)

```yaml
jobs:
  choose-runner:
    uses: claymaks/choose-runner/.github/workflows/choose.yml@v2
    with:
      status_url: https://runners.cmks.cc/status
      kind: linux            # or macos
      # extra_labels: dind   # docker-in-docker (Linux runners always have it)
      # fallback: ubuntu-latest

  build:
    needs: choose-runner
    runs-on: ${{ fromJSON(needs.choose-runner.outputs.runner) }}
    steps:
      - run: echo hello
```

| Input | Default | Meaning |
|-------|---------|---------|
| `status_url` | (required) | dispatcher `/status` URL |
| `kind` | `linux` | `linux` or `macos` pool |
| `extra_labels` | `` | extra runs-on labels (dispatcher allow-list: dind, cmaks-amd64, cmaks-arm64, xcode, linux, macos, x64, arm64) |
| `fallback` | `ubuntu-latest` / `macos-15` | runs-on when down or unreachable |
| `timeout_seconds` | `5` | status request timeout |

Outputs: `runner` (JSON for `fromJSON()`), `self_hosted` (`"true"`/`"false"`).

Notes:
- The chooser job itself runs on `ubuntu-latest` (about 1 billable minute
  per workflow run). Call it once per workflow, not once per job.
- `cmaks-amd64` pins a Linux job to persephone (x86_64); if persephone is
  down it stays queued — don't combine it with a hosted fallback you need.
- Public repos can call this; private repos under other owners need the
  caller's owner to allow the reusable workflow.

## v1 notes (kept for reference)

Reusable GitHub Actions workflow that picks where a job runs: the first
self-hosted runner label in a priority list that has an **online** runner,
else a GitHub-hosted fallback.

Default order: `persephone` → `hestia` → `ubuntu-latest`.

## Usage

```yaml
jobs:
  choose-runner:
    uses: claymaks/choose-runner/.github/workflows/choose.yml@v1
    secrets:
      RUNNER_STATUS_PAT: ${{ secrets.RUNNER_STATUS_PAT }}
    # with:
    #   order: persephone,hestia     # most preferred first
    #   fallback: ubuntu-latest      # label or JSON array
    #   extra_labels: dind           # runner must carry these too

  build:
    needs: choose-runner
    runs-on: ${{ fromJSON(needs.choose-runner.outputs.runner) }}
    timeout-minutes: 60
    steps:
      - run: echo hello
```

The `runner` output is JSON, so always wrap it in `fromJSON()`:

- a self-hosted match: `["self-hosted","persephone","dind"]`
- no match: `"ubuntu-latest"` (or the `fallback` you passed)

## Inputs

| Input | Default | Meaning |
|-------|---------|---------|
| `order` | `persephone,hestia` | Labels to try, most preferred first |
| `fallback` | `ubuntu-latest` | `runs-on` when nothing in `order` is online |
| `extra_labels` | `dind` | Labels the runner must also carry; added to `runs-on` |

## How it decides

It lists the **calling** repo's self-hosted runners
(`GET /repos/{owner}/{repo}/actions/runners`) and, for each label in
`order`, counts runners that are `online` and carry that label plus every
`extra_labels` label. The first label with at least one wins. Matching is
by label, never by runner name, because ephemeral runners get a new random
name every job.

Online is not idle: if every matching runner is busy, the job queues for
that label instead of falling through. Missing PAT or an API error means
the fallback.

## The PAT

`GITHUB_TOKEN` cannot list self-hosted runners (403). Pass a fine-grained
PAT as `RUNNER_STATUS_PAT` with **Administration: read** on the calling
repo (the repo whose runners you want to see).

Pass the secret explicitly as shown. `secrets: inherit` only works when the
caller is in the same org/owner as this repo.

This repo is public so repos under any owner can call it; a private
reusable workflow is only callable within its own owner.

## Versioning

Callers pin a major tag. `@v1` (PAT + runner-list check) is unchanged; v2 is
a breaking change (new inputs, no secret) and gets its own `v2` tag when Clay
approves it.
