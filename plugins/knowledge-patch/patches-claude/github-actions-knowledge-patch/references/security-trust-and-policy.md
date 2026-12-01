# Security, Trust, and Policy

## Automatic holds for potentially malicious workflows

On the hosted service, workflow runs flagged as potentially malicious in public
repositories are automatically held before they start (2026-07-28).
A repository collaborator with write access must review and approve the run
through an authenticated web session for it to proceed.

## Default-branch cache write restrictions

Actions cache access is read-only for untrusted triggers. The default-branch
read-only rule applies when a non-collaborator can trigger the event and both
execution and cache scope use the shared default-branch SHA, as in
`pull_request_target`, `issue_comment`, and fork-PR `workflow_run` cascades.

Restores still work, and `actions/cache` logs a warning and continues the job
when a save is denied.

Populate the shared cache from a write-enabled trigger such as `push`,
`schedule`, `workflow_dispatch`, `repository_dispatch`, `delete`,
`registry_package`, or `page_build`. Events using other cache scopes, such as
`pull_request` and `release`, retain read-write access.

Runner `2.336.0` exposes the effective cache mode to steps through
`ACTIONS_CACHE_MODE`.

## Fork checkout guard

`actions/checkout@v7` refuses to fetch fork PR code on `pull_request_target` and
on `workflow_run` when the originating event matches `pull_request*`.
The guard checks whether `repository` points to the fork or `ref` resolves to
the PR head or merge ref or SHA. The `allow-unsafe-pr-checkout` step input is
an explicit opt-out for reviewed exceptions.

### Backports and version pins

The revised enforcement date for the checkout backports was July 20, 2026,
covering supported major versions above v1. Floating major tags pick up the
fix automatically, while commit SHA and minor or patch version pins require
an explicit upgrade.

## Action and reusable workflow allowlisting

Repository administrators on all plans can restrict which actions and reusable
workflows are allowed to run.

## Workflow execution protections

Public-preview rulesets allowlist workflow actors and events at enterprise,
organization, or repository scope and are evaluated before a run.
Under **Actions > Policies**, configure rules for actors such as users,
repository roles, apps, and bots or for events such as `workflow_dispatch`.
Use custom properties to target organization rulesets and evaluate mode to
see what would be blocked before enforcing the rules.

## OIDC job identity

Actions OIDC tokens include `check_run_id` alongside `run_id` and `run_attempt`.
Use the claim to associate an external authorization decision or audit record
with the specific job that requested the token.

## Organization policy for Copilot coding agent

Organizations can use Copilot coding agent with Actions disabled.
