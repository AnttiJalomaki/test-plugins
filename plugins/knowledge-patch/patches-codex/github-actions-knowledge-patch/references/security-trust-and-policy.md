# Security, Trust, and Policy

## Automatic holds for potentially malicious workflows

On the hosted service, workflow runs flagged as potentially malicious in
public repositories are automatically held before they start. A repository
collaborator with write access must review and approve the run through an
authenticated web session for it to proceed. (2026-07-28)

## Pull request execution refs and environment rules

Since December 8, 2025, `pull_request_target` takes the workflow file and
default checkout from the repository's default branch regardless of the
pull request's base branch. `GITHUB_REF` points to the default branch and
`GITHUB_SHA` to its latest commit. (platform-hardening-2025-2026)

Environment branch rules now match the execution ref in `GITHUB_REF`.
Update environment filters to match `refs/pull/<number>/merge` for
`pull_request`, `pull_request_review`, and `pull_request_review_comment`,
or the repository's default branch for `pull_request_target`.

## Cache access and default-branch write restrictions

Actions cache access is read-only for untrusted triggers. Runner 2.336.0
exposes the effective cache mode to steps through `ACTIONS_CACHE_MODE`.
(platform-2026)

The read-only rule applies when a non-collaborator can trigger the event
and both execution and cache scope use the shared default-branch SHA, as
in `pull_request_target`, `issue_comment`, and fork-PR `workflow_run`
cascades. Restores still work, and `actions/cache` logs a warning and
continues the job when a save is denied. (platform-hardening-2025-2026)

Populate the shared cache from a write-enabled trigger such as `push`,
`schedule`, `workflow_dispatch`, `repository_dispatch`, `delete`,
`registry_package`, or `page_build`. Events using other cache scopes,
such as `pull_request` and `release`, retain read-write access.

## Fork checkout guard

`actions/checkout@v7` refuses to fetch fork PR code on
`pull_request_target` and on `workflow_run` when the originating event
matches `pull_request*`. The guard checks whether `repository` points
to the fork or `ref` resolves to the PR head or merge ref or SHA.
The `allow-unsafe-pr-checkout` step input is an explicit opt-out for
reviewed exceptions. (platform-hardening-2025-2026)

### Backports and version pins

The revised enforcement date for the checkout backports was July 20,
2026, covering supported major versions above v1. Floating major tags
pick up the fix automatically, while commit SHA and minor or patch
version pins require an explicit upgrade.

## Action allowlisting

Repository administrators on all plans can restrict which actions and
reusable workflows are allowed to run. (platform-2026)

## Workflow execution protections

Public-preview rulesets allowlist workflow actors and events at
enterprise, organization, or repository scope and are evaluated before
a run. Under **Actions > Policies**, configure rules for actors such as
users, repository roles, apps, and bots or for events such as
`workflow_dispatch`. Use custom properties to target organization
rulesets and evaluate mode to see what would be blocked before
enforcing the rules. (platform-hardening-2025-2026)

## Copilot coding agent policy

Organizations can now use Copilot coding agent with Actions disabled.
(platform-hardening-2025-2026)

## OIDC job identity

Actions OIDC tokens now include `check_run_id` alongside `run_id` and
`run_attempt`. Use the claim to associate an external authorization
decision or audit record with the specific job that requested the token.
(platform-hardening-2025-2026)
