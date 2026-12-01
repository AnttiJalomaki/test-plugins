# Workflow Semantics and Limits

## Default-branch execution for pull request targets

Since December 8, 2025, `pull_request_target` takes the workflow file and default
checkout from the repository's default branch regardless of the pull request's
base branch. `GITHUB_REF` points to the default branch and `GITHUB_SHA` to its
latest commit.

## Environment branch rules for pull requests

Environment branch rules match the execution ref in `GITHUB_REF`. Update
environment filters to match `refs/pull/<number>/merge` for `pull_request`,
`pull_request_review`, and `pull_request_review_comment`, or the repository's
default branch for `pull_request_target`.

## Self-repository action and reusable workflow references

On the hosted service, `uses: $/<path>` resolves an action or reusable workflow
in the same repository at the exact commit being run, so internal references
follow a caller's pinned SHA without a checkout (2026-07-30).
The syntax works in workflow steps, composite action steps, nested composition,
and reusable workflow calls, and requires runner version `2.336.0` or later.

```yaml
on: workflow_dispatch
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: $/.github/actions/build
  test:
    uses: $/.github/workflows/test.yml
```

## Concurrent steps in a job

Set `background: true` to start a step asynchronously and continue to the next
step while keeping separate logs.

| Operation | Behavior |
| --- | --- |
| `wait` | Join selected background steps |
| `wait-all` | Join all prior background steps |
| `cancel` | Stop a background step gracefully |
| `parallel` | Run a group concurrently and wait for it |

```yaml
on: workflow_dispatch
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Background work
        run: sleep 5
        background: true
      - run: echo "Foreground work"
```

In runner `2.336.0`, canceling a background step leaves the overall job result
unaffected.

## Reusable workflow limits

A single workflow run can use up to 10 nested reusable workflows and call up
to 50 workflows in total.

## Manual dispatch input limit

`workflow_dispatch` accepts up to 25 inputs for manual and API-triggered runs,
up from 10.

## Artifact environment file

Runner `2.336.0` adds support for the `$GITHUB_ARTIFACTS` environment file.

## Lockfile reporting during job setup

Runner `2.336.0` reports lockfile use in the job setup log when running with
locked dependencies.
