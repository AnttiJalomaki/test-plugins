# Self-Hosted Runners

## Registration and version enforcement

On the hosted service, self-hosted runners need version `2.329.0` or
later to register or re-register. To keep receiving jobs, runners must
apply available releases within 30 days, including patch releases. A
critical security update pauses job queuing until the update is
installed. (platform-2026)

Full enforcement began July 31, 2026 for Enterprise Cloud with Data
Residency and September 25, 2026 for Enterprise Cloud.

Runners with auto-update enabled need access to the update service.
For manually updated fleets, refresh installation scripts, deployment
automation, and runner images as releases become available, and
recreate runners built from stale templates.

## Runner version inventory

The self-hosted runners REST API exposes runner versions for upgrade
audits. Enterprise owners can also find the version recorded at
registration time in the `org.register_self_hosted_runner`,
`repo.register_self_hosted_runner`, and
`enterprise.register_self_hosted_runner` audit events. (platform-2026)

## Standalone runner scale set client

The standalone Go client is in public preview for building self-hosted
runner autoscalers outside Kubernetes, with support for multiple labels
per scale set. The client handles scale set API interactions, while
your automation implements provisioning, teardown, and scaling
decisions. Multi-label support was also planned for Actions Runner
Controller 0.14.0. (platform-2026)

## Ephemeral runner exit on missing jobs

In runner 2.336.0, an ephemeral runner exits if the broker returns
`job-not-found` when the runner acknowledges a job. (platform-2026)

## Node.js runtime for runner operations

Starting in runner `2.338.0`, `hashFiles()`, `./run.sh --check`, and the
`runsvc.sh` service wrapper use Node.js 24.
(2026-10-actions-runner-release-notes)

To temporarily use Node.js 20 for `hashFiles()` and `./run.sh --check`
only, set the following in the runner's environment, for example in
its `.env` file:

```dotenv
ACTIONS_RUNNER_FORCED_INTERNAL_NODE_VERSION=node20
```
