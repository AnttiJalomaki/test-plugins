# Workflow Semantics and Limits

## Self-repository references

On the hosted service, `uses: $/<path>` resolves an action or reusable
workflow in the same repository at the exact commit being run, so
internal references follow a caller's pinned SHA without a checkout.
The syntax works in workflow steps, composite action steps, nested
composition, and reusable workflow calls, and requires runner version
2.336.0 or later. (2026-07-30)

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

## Reusable workflow limits

A single workflow run can now use up to 10 nested reusable workflows
and call up to 50 workflows in total. (platform-hardening-2025-2026)

## Concurrent steps in a job

Set `background: true` to start a step asynchronously and continue to
the next step while keeping separate logs. Use `wait` to join selected
background steps, `wait-all` to join all prior background steps,
`cancel` to stop a background step gracefully, or `parallel` to run a
group concurrently and wait for it. (platform-hardening-2025-2026)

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

### Canceled background steps

In runner 2.336.0, canceling a background step leaves the overall job
result unaffected. (platform-2026)

## Manual dispatch input limit

`workflow_dispatch` accepts up to 25 inputs for manual and API-triggered
runs, up from 10. (platform-hardening-2025-2026)

## Artifact environment file

Runner 2.336.0 adds support for the `$GITHUB_ARTIFACTS` environment file.
(platform-2026)

## Lockfile reporting during job setup

Runner 2.336.0 reports lockfile use in the job setup log when running
with locked dependencies. (platform-2026)
