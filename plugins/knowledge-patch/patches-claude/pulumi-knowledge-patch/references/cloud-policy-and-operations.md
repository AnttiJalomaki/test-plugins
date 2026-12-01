# Cloud, Policy, and Operations

## Deployment settings, schedules, and delivery

### Local deployment settings removed

Version 3.251.0 removes `Pulumi.<stack>.deploy.yaml`, its SDK helpers, and the deployment-settings `--config-file` flag. Replace workflows using `init`, `pull`, `configure`, `env`, or `push` (also called `update` and `up`) with direct management through `pulumi deployment settings get`, `edit`, and `destroy`.

*Attribution: 3.249.0-3.254.0.*

### Deployment settings and schedules

From 3.241.0, `pulumi deployment settings edit` preserves fields omitted from the patch, and `pulumi stack schedule new` can create raw, drift, or TTL schedules. Version 3.242.0 adds a dedicated flag for each deployment setting.

*Attribution: 3.229.0-3.248.0.*

### Deployment settings JSON shape

From 3.260.0, `pulumi deployment settings get` renders every source kind and shows environment variable values. The `environmentVariables` field in `--output=json` changes from an array of names to an array of objects.

*Attribution: cli-changelog-part-001.*

### Deployment source and path filters

From 3.262.0, `pulumi deployment settings edit` uses `--branch` and `--commit` to replace one another and rejects `=false` on `--oidc-*-clear` flags. From 3.263.0, pass `--path-filter` once per filter, as in `pulumi deployment settings edit --path-filter 'infra/**' --path-filter 'app/**'`.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Deployment settings and version control integration

From 3.264.0, `pulumi deployment settings edit` can switch a stack from a repository URL to a version control integration. It can also configure Git authentication, dependency caching, template sources, drift remediation, tag triggers, and review stack labels.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Remote deployment scripts

From 3.256.0, `pulumi up --remote` can run without a local `Pulumi.yaml`. Both it and `pulumi deployment run` exit nonzero when the remote deployment fails.

*Attribution: 3.255.0-3.258.0.*

### Delivery pipeline registration

From 3.277.0, the preview command `pulumi delivery register` registers the Delivery pipeline declared by the program.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

## Cloud API calls, search, audit, and drift

### Direct Cloud API calls

From 3.238.0, use `pulumi api <op-or-path>` and `--output` in place of the earlier `pulumi cloud api` and `--format`. Use `list` to discover operations, `describe` to inspect parameters and schemas, and `--dry-run` to check a request shaped with `--field`, `--header`, `--input`, or `--body`.

```sh
pulumi api list --output json
```

*Attribution: 3.229.0-3.248.0.*

### API endpoint search

From 3.262.0, use `pulumi api list --filter stacks` to filter the endpoint list by keyword.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### API pagination and response formats

`--paginate` follows continuation cursors and collects results in one JSON envelope, and `--emit-events` sends progress to stderr. From 3.241.0, `--all` errors for endpoints without pagination support, and from 3.243.0 the CLI prefers Markdown when an endpoint offers both Markdown and JSON.

*Attribution: 3.229.0-3.248.0.*

### Repeated API headers

From 3.257.0, repeated `-H` or `--header` flags for the same header name on `pulumi api` all reach the server.

*Attribution: 3.255.0-3.258.0.*

### API query defaults

From 3.237.0, API calls made through the CLI fill in omitted `lang` and `os` query parameters for GET and HEAD requests when the matched OpenAPI operation declares them.

*Attribution: cli-changelog-part-001.*

### Rate-limited API calls

From 3.256.0, the CLI retries HTTP 429 responses for requests that are safe to retry and honors the server's `Retry-After` header.

*Attribution: cli-changelog-part-001.*

### Searching organization resources from the CLI

From 3.82.0, run `pulumi org search -q "$QUERY" -o json` to query organization resources. JSON, CSV, and YAML output omit the table’s auxiliary text, and `--web` opens the results in a browser.

*Attribution: cli-changelog-part-002.*

### Insights scan logs

From 3.242.0, `pulumi insights account scan list <account>` discovers scan IDs for `pulumi insights account scan log`. The log command follows the server's pagination cursor through the end with `--all` and emits structured lines in `--job` and `--step` mode.

*Attribution: cli-changelog-part-001.*

### Organization audit-log filters

From 3.271.0, `pulumi org audit-log` uses the v2 audit-log API, applies `--user` and `--event-type` filters, and accepts `--end-time`.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Drift status before the first detection run

From 3.270.0, `pulumi stack drift status` reports an unknown status for a stack whose drift detection has never run.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

## ESC credentials, rotation, and environment editing

### Set up ESC cloud OIDC trust

From 3.261.0, `pulumi env setup aws`, `pulumi env setup azure`, and `pulumi env setup gcp` configure cloud OIDC trust and create the ESC environments that use it.

*Attribution: cli-changelog-part-001.*

### Organization selection for ESC setup

From 3.272.0, select the organization for `pulumi env setup` with `--organization` or `-o`.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Export SDK credentials from ESC provider login

From 3.256.0, `pulumi env provider aws-login`, `azure-login`, and `gcp-login` accept `--export-env-vars` to set standard cloud SDK environment variables that reference the login outputs. These commands write a new environment revision only when the definition changes.

*Attribution: 3.255.0-3.258.0.*

### ESC secret rotation and consumer access

Configure rotation in an ESC environment definition to rotate AWS IAM user access keys on a schedule or on demand. Rotation uses two secrets to support the transition, and webhooks can automate credential updates in downstream systems.

Grant consumers access to a rotated secret separately from permission to administer its rotation.

*Attribution: release-notes-117; release-notes-117-update-2.*

### ESC file exports

From 3.255.0, opening an ESC environment writes its file exports to disk and exposes their paths as environment variables in every output format.

*Attribution: 3.255.0-3.258.0.*

### ESC environment revision output

From 3.251.0, commands that change an environment definition report its new revision number, including `pulumi env edit`, `pulumi env provider`, and `pulumi env version rollback`.

*Attribution: cli-changelog-part-001.*

### Concurrent ESC environment edits

From 3.270.0, `pulumi env edit`, `env set`, `env rm`, and `env provider` detect intervening edits before writing. On a conflict, `env edit` reopens the editor with your changes and the current definition, and the other commands fail.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### ESC boolean schemas over JSON

From 3.264.0, the Go SDK serializes ESC schemas for always and never as `{}` and `{"not":{}}`, respectively. Code consuming these schema payloads should handle the object forms.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Stack-managed ESC environments in Go

From 3.273.0, `workspace.Environment.DefinitionNode` exposes the definition node for a stack-managed ESC environment.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

## ESC approvals and change requests

### ESC environment approvals

From 3.278.0, use `pulumi env approval` in place of the deprecated `pulumi env change-request` command group. The new group also handles environment open requests, and `pulumi env edit` offers to submit a change request when approval is required.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### ESC change-request commands

From 3.272.0, the CLI provides a `pulumi env change-request` command group for working with ESC change requests.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### ESC change request submission

From 3.252.0, `pulumi env open-request` submits the request so it is pending approval. Use `--reason` to explain the request to approvers.

*Attribution: 3.249.0-3.254.0.*

## Policy packs, analysis, and Go authoring

### Policy pack installation

Use `pulumi policy install` from 3.219.0 to install policy-pack dependencies. Policy commands automatically install missing analyzer plugins from 3.227.0.

*Attribution: 3.214.1-3.228.0.*

### Existing-state policy analysis

Use `pulumi policy analyze` from 3.229.0 to evaluate a policy pack against existing state. Policy packs can resolve ESC environments from 3.230.0, with support for local packs from 3.231.0.

*Attribution: 3.229.0-3.248.0.*

### Policy analysis from an exported state file

From 3.249.0, `pulumi policy analyze --file` accepts a file produced by `pulumi stack export` and needs neither a stack selection nor backend login.

```sh
pulumi policy analyze --file state.json
```

*Attribution: 3.249.0-3.254.0.*

### Runtime options for new policy packs

Pass `--runtime-options` to `pulumi policy new` to set language runtime options when creating a policy pack.

*Attribution: 3.254.0.*

### Executable policy packs

From 3.255.0, a policy pack can point directly to an executable binary.

*Attribution: 3.255.0-3.258.0.*

### Go policy authoring

Version 3.176.0 adds an experimental Go SDK for authoring policy packs.

*Attribution: 3.160.0-3.181.0.*

### Policy plugin context

The engine supplies stack tags at policy plugin startup from 3.186.0. In 3.198.0, the experimental Go policy SDK gains access to a `pulumi.Context`.

*Attribution: 3.182.0-3.198.0.*

### Policy applicability

From 3.196.0, analyzer plugins can use the protocol to indicate that a policy is inapplicable.

*Attribution: 3.182.0-3.198.0.*

### Stack-wide policy analysis during targeted deployments

Stack-wide policy analysis receives resources outside the target set during targeted deployments.

*Attribution: 3.181.0.*

### Stack-wide Go policy validation

From 3.258.0, Go policy packs can use `policyx.NewStackValidationPolicy` to validate the full stack through the analyzer's `AnalyzeStack` RPC.

*Attribution: 3.255.0-3.258.0.*

### Go policy remediation and validation arguments

From 3.264.0, Go policy remediations run only at the `remediate` enforcement level. Update validators to remove references to `policyx.ResourceValidationArgs.DryRun`, which is removed in the same release.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Policy violation severity

The CLI displays severity on policy violations from 3.203.0. From 3.204.0, individual violations can override the policy's severity.

*Attribution: 3.199.0-3.214.0.*

### Policy-pack configuration and exceptions

For version 2 of `--policy-pack-config` in 3.271.0, put per-policy settings under `policies` and define exemptions in `exceptions`. From 3.272.0, `pulumi preview --show-policy-exceptions` and `pulumi up --show-policy-exceptions` list exempt violations with their exceptions in place of the default summary by policy.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

## Policy groups, issues, and exceptions

### Policies for discovered resources

Link Insights accounts to a Policy Group to evaluate discovered resources against that group's policies. Policy violations are reported centrally, including for resources created outside your IaC stacks.

Discovered-resource policy evaluation supports AWS, Azure, OCI, and Kubernetes accounts.

*Attribution: release-notes-117; release-notes-117-update-2.*

### Policy group membership rules

From 3.274.0, set match rules with `--stack-rule` and `--account-rule` on `pulumi policy group new` or `edit`, inspect the groups and packs that apply to a stack with `pulumi stack policy ls`, and read `mode` and `numAccounts` from the JSON output of `pulumi policy group ls`. From 3.275.0, `pulumi policy group get` accepts `--stacks` or `--accounts` to include rule-matched members and `--show-config` to list configured policies.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Policy pack inspection and configuration

From 3.274.0, `pulumi policy get` shows a pack's policies, and `publish`, `enable`, `disable`, `rm`, and `validate-config` accept `--output json`. The console output for `enable` and `disable` shows the updated group, and from 3.274.1, `enable --config` attaches the ESC environments listed in the configuration file.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Policy issue management and JSON output

From 3.274.0, `pulumi policy issue edit` can set status, priority, and assignee, `issue ls` supports filtering, sorting, and `--closed`, and `issue export` is available. The console view adds priority, assignee, group, and remediation details, and scripts can read the issue under `policyIssue` from `pulumi policy issue get --output json`.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Hosted policy exceptions

From 3.274.1, set `PULUMI_EXPERIMENTAL=true` to use `pulumi policy exception new`, `list`, `get`, and `remove` for hosted policy exceptions.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

## GitLab and GitHub Actions integrations

### Parallel GitLab jobs and CI/CD variable authentication

The GitLab integration supports multiple parallel jobs in a single pipeline on both GitLab SaaS and self-managed GitLab. Authentication can use GitLab CI/CD variables without a GitLab personal access token.

*Attribution: release-notes-117; release-notes-117-update-2.*

### ESC in GitHub Actions

The ESC action injects environment values into a workflow and can run ESC commands. Pair it with `pulumi/auth-actions` to authenticate to Pulumi Cloud through OIDC.

*Attribution: release-notes-117.*

## Kubernetes Operator 2.0

### Kubernetes Operator 2.0 stack operations

Version 2.0 automatically retries temporary failures. It also supports idempotent stack updates and finer control over when stacks refresh.

*Attribution: release-notes-117.*

### Per-Stack Workspace pods

Each `Stack` runs in a dedicated pod whose lifecycle is managed by a `Workspace` custom resource. The operator coordinates stack operations through `Update` custom resources and retains `pulumi.com/v1` `Stack` as the primary API.

*Attribution: kubernetes-operator-2.0.*

### Workspace service account, image, and credentials

Set `serviceAccountName` to select the Workspace pod's service account and `workspaceTemplate.spec.image` to select its CLI image. This Git-backed Stack assumes that the `random-yaml` service account has a ClusterRoleBinding to `system:auth-delegator` and that the `random-yaml` Secret in the Stack's namespace contains an `accessToken` key.

```yaml
apiVersion: pulumi.com/v1
kind: Stack
metadata:
  name: random-yaml
spec:
  serviceAccountName: random-yaml
  projectRepo: https://github.com/pulumi/examples
  repoDir: random-yaml/
  branch: master
  shallow: true
  stack: pulumi-ts
  envRefs:
    PULUMI_ACCESS_TOKEN:
      type: Secret
      secret:
        name: random-yaml
        key: accessToken
  workspaceTemplate:
    spec:
      image: pulumi/pulumi:3.147.0-nonroot
```

*Attribution: kubernetes-operator-2.0.*

### Workspace reclaim policy

The default `Retain` keeps the Workspace and its resources after deployment. Set `spec.workspaceReclaimPolicy` to `Delete` on a Stack to remove its Workspace once the stack is fully deployed.

```yaml
spec:
  workspaceReclaimPolicy: Delete
```

*Attribution: kubernetes-operator-2.0.*

### CLI log verbosity

The operator supports setting CLI log verbosity for an individual Stack or Workspace.

*Attribution: kubernetes-operator-2.0.*

### Controller event reasons

During an initial deployment, watch the Stack for `StackUpdateDetected` and the Workspace for `Initialized`, which signals Workspace pod initialization. A successful operation emits `UpdateSucceeded` on the Update and `StackCreated` on the Stack.

*Attribution: kubernetes-operator-2.0.*
