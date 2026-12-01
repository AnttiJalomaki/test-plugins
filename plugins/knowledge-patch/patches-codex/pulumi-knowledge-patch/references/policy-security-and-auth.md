# Policy, Security, and Authentication

## Policy authoring, installation, and analysis

### Go policy authoring (3.160.0-3.181.0)

Version 3.176.0 adds an experimental Go SDK for authoring policy packs.

### Policy pack installation (3.214.1-3.228.0)

Use `pulumi policy install` from 3.219.0 to install policy-pack dependencies. Policy commands automatically install missing analyzer plugins from 3.227.0.

### Runtime options for new policy packs (3.254.0)

Pass `--runtime-options` to `pulumi policy new` to set language runtime options when creating a policy pack.

### Executable policy packs (3.255.0-3.258.0)

From 3.255.0, a policy pack can point directly to an executable binary.

### Stack-wide Go policy validation (3.255.0-3.258.0)

From 3.258.0, Go policy packs can use `policyx.NewStackValidationPolicy` to validate the full stack through the analyzer's `AnalyzeStack` RPC.

### Go policy remediation and validation arguments (2026-09-pulumi-pulumi-release-notes)

From 3.264.0, Go policy remediations run only at the `remediate` enforcement level. Update validators to remove references to `policyx.ResourceValidationArgs.DryRun`, which is removed in the same release.

### Stack-wide policy analysis during targeted deployments (3.181.0)

Stack-wide policy analysis receives resources outside the target set during targeted deployments.

### Policy plugin context (3.182.0-3.198.0)

The engine supplies stack tags at policy plugin startup from 3.186.0. In 3.198.0, the experimental Go policy SDK gains access to a `pulumi.Context`.

### Policy applicability (3.182.0-3.198.0)

From 3.196.0, analyzer plugins can use the protocol to indicate that a policy is inapplicable.

### Policy violation severity (3.199.0-3.214.0)

The CLI displays severity on policy violations from 3.203.0. From 3.204.0, individual violations can override the policy's severity.

### Existing-state policy analysis (3.229.0-3.248.0)

Use `pulumi policy analyze` from 3.229.0 to evaluate a policy pack against existing state. Policy packs can resolve ESC environments from 3.230.0, with support for local packs from 3.231.0.

### Policy analysis from an exported state file (3.249.0-3.254.0)

From 3.249.0, `pulumi policy analyze --file` accepts a file produced by `pulumi stack export` and needs neither a stack selection nor backend login.

```sh
pulumi policy analyze --file state.json
```

## Policy groups, discovered resources, issues, and exceptions

### Discovered-resource policies and supported accounts (release-notes-117; release-notes-117-update-2)

Link Insights accounts to a Policy Group to evaluate discovered resources against that group's policies. Policy violations are reported centrally, including for resources created outside your IaC stacks.

Discovered-resource policy evaluation supports AWS, Azure, OCI, and Kubernetes accounts.

### Policy group membership rules (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, set match rules with `--stack-rule` and `--account-rule` on `pulumi policy group new` or `edit`, inspect the groups and packs that apply to a stack with `pulumi stack policy ls`, and read `mode` and `numAccounts` from the JSON output of `pulumi policy group ls`. From 3.275.0, `pulumi policy group get` accepts `--stacks` or `--accounts` to include rule-matched members and `--show-config` to list configured policies.

### Policy pack inspection and configuration (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, `pulumi policy get` shows a pack's policies, and `publish`, `enable`, `disable`, `rm`, and `validate-config` accept `--output json`. The console output for `enable` and `disable` shows the updated group, and from 3.274.1, `enable --config` attaches the ESC environments listed in the configuration file.

### Policy issue management and JSON output (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, `pulumi policy issue edit` can set status, priority, and assignee, `issue ls` supports filtering, sorting, and `--closed`, and `issue export` is available. The console view adds priority, assignee, group, and remediation details, and scripts can read the issue under `policyIssue` from `pulumi policy issue get --output json`.

### Policy-pack configuration and exceptions (2026-10-pulumi-pulumi-release-notes)

For version 2 of `--policy-pack-config` in 3.271.0, put per-policy settings under `policies` and define exemptions in `exceptions`. From 3.272.0, `pulumi preview --show-policy-exceptions` and `pulumi up --show-policy-exceptions` list exempt violations with their exceptions in place of the default summary by policy.

### Hosted policy exceptions (2026-11-pulumi-pulumi-release-notes)

From 3.274.1, set `PULUMI_EXPERIMENTAL=true` to use `pulumi policy exception new`, `list`, `get`, and `remove` for hosted policy exceptions.

## OIDC authentication and cloud trust

### Native OIDC login, claims, lifetime, and scope (native-oidc; 3.214.1-3.228.0)

Use `pulumi login --oidc-token` with `--oidc-org` to exchange a workload OIDC token for a short-lived Pulumi Cloud access token that the CLI uses for subsequent operations. Register the OIDC issuer in the organization settings, configure an authorization policy that allows the exchange and sets its permissions, and have the issuer supply a token with the required audience.

```sh
pulumi login --oidc-token "$OIDC_TOKEN" --oidc-org my-org
```

The `--oidc-token` flag also accepts a path prefixed with `file://`, such as `file:///var/run/secrets/eks.amazonaws.com/serviceaccount/token` for an EKS workload with a projected service account token. The access token expires after two hours by default. Use `--oidc-expiration` to change its lifetime and `--oidc-team <team>` or `--oidc-user <user>` to scope it to a team or user.

OIDC token login defaults to Pulumi Cloud from 3.216.0. From 3.217.0, `pulumi login --oidc-token "$OIDC_TOKEN"` can infer the organization, team, and user from JWT claims when present.

### ESC cloud OIDC setup and organization selection (cli-changelog-part-001; 2026-10-pulumi-pulumi-release-notes)

From 3.261.0, `pulumi env setup aws`, `pulumi env setup azure`, and `pulumi env setup gcp` configure cloud OIDC trust and create the ESC environments that use it.

From 3.272.0, select the organization for `pulumi env setup` with `--organization` or `-o`.

### Export SDK credentials from ESC provider login (3.255.0-3.258.0)

From 3.256.0, `pulumi env provider aws-login`, `azure-login`, and `gcp-login` accept `--export-env-vars` to set standard cloud SDK environment variables that reference the login outputs. These commands write a new environment revision only when the definition changes.

## Credential selection, storage, and agent accounts

### Backend and access-token overrides (cli-changelog-part-002)

From 3.130.0, the service backend prefers `PULUMI_ACCESS_TOKEN` over a different stored token. From 3.132.0, using `PULUMI_BACKEND_URL` selects a backend without updating `credentials.json`.

### Login, logout, and provider credentials (3.229.0-3.248.0)

From 3.246.0, `pulumi logout` deletes all backend configuration. From 3.247.0, providers receive the active login's `PULUMI_API` and `PULUMI_ACCESS_TOKEN`, and the CLI refreshes an expired or rejected access token on HTTP 401 and retries once when `credentials.json` contains an OAuth refresh token.

### Operating-system-backed credential encryption and key deletion (3.255.0-3.258.0; 2026-09-pulumi-pulumi-release-notes)

From 3.258.0, `PULUMI_CREDENTIAL_STORE` selects opt-in encryption for stored CLI credentials using a key protected by the operating system.

From 3.265.0, `pulumi logout --all --delete-credentials-key` deletes the encryption key from the OS credential store. Ordinary `pulumi logout --all` and `pulumi login` preserve access to encrypted credentials in other `PULUMI_HOME` directories.

### Go workspace credential format (2026-09-pulumi-pulumi-release-notes)

Version 3.266.0 removes `workspace.Credentials.AccessTokens`. Read stored logins from the `accounts` object in `credentials.json`.

### Claimable agent accounts and opt-in signup (cli-changelog-part-001; 2026-10-pulumi-pulumi-release-notes)

From 3.243.0, unauthenticated coding agents can create claimable temporary accounts. From 3.261.0, the CLI prints the account's claim URL in place of the usual View Live link when using ephemeral agent credentials.

From 3.273.0, automatic Cloud account signup for agents is opt-in via `PULUMI_ENABLE_AUTOMATIC_AGENT_SIGNUP`, and `pulumi whoami` no longer creates an agent account. An explicit `pulumi login` in agent mode opens the browser even when shared agent credentials are valid.

### TLS configuration for self-hosted backends (cli-changelog-part-001)

From 3.256.0, `pulumi login --insecure` is reflected in the stack's service secrets manager state, so operations through that secrets manager honor the setting for self-hosted endpoints.

## ESC rotation, approvals, exports, and environment editing

### ESC secret rotation and consumer access (release-notes-117; release-notes-117-update-2)

Configure rotation in an ESC environment definition to rotate AWS IAM user access keys on a schedule or on demand. Rotation uses two secrets to support the transition, and webhooks can automate credential updates in downstream systems.

Grant consumers access to a rotated secret separately from permission to administer its rotation.

### ESC open requests, change requests, and approvals (3.249.0-3.254.0; 2026-10-pulumi-pulumi-release-notes; 2026-11-pulumi-pulumi-release-notes)

From 3.252.0, `pulumi env open-request` submits the request so it is pending approval. Use `--reason` to explain the request to approvers.

From 3.272.0, the CLI provides a `pulumi env change-request` command group for working with ESC change requests.

From 3.278.0, use `pulumi env approval` in place of the deprecated `pulumi env change-request` command group. The new group also handles environment open requests, and `pulumi env edit` offers to submit a change request when approval is required.

### ESC file exports (3.255.0-3.258.0)

From 3.255.0, opening an ESC environment writes its file exports to disk and exposes their paths as environment variables in every output format.

### ESC environment revision output (cli-changelog-part-001)

From 3.251.0, commands that change an environment definition report its new revision number, including `pulumi env edit`, `pulumi env provider`, and `pulumi env version rollback`.

### Concurrent ESC environment edits (2026-10-pulumi-pulumi-release-notes)

From 3.270.0, `pulumi env edit`, `env set`, `env rm`, and `env provider` detect intervening edits before writing. On a conflict, `env edit` reopens the editor with your changes and the current definition, and the other commands fail.

### ESC boolean schemas over JSON (2026-09-pulumi-pulumi-release-notes)

From 3.264.0, the Go SDK serializes ESC schemas for always and never as `{}` and `{"not":{}}`, respectively. Code consuming these schema payloads should handle the object forms.

### Stack-managed ESC environments in Go (2026-10-pulumi-pulumi-release-notes)

From 3.273.0, `workspace.Environment.DefinitionNode` exposes the definition node for a stack-managed ESC environment.

## Secret handling and encryption

### Showing secrets in deployment output (3.145.0-3.159.0)

From 3.151.0, both `pulumi preview --show-secrets` and `pulumi up --show-secrets` display secret values in CLI output.

### Boolean values in CLI secret filtering (3.214.1-3.228.0)

From 3.228.0, the CLI secret filter exempts `true` and `false` regardless of case.

### Access tokens in diagnostic output (3.228.0)

`pulumi about` no longer includes the access token in cleartext in its diagnostic output.

### Passphrase-free stack reads (3.249.0-3.254.0)

From 3.252.0, reading non-secret outputs and running `pulumi about` can proceed without supplying the passphrase for a passphrase-encrypted stack.

### Per-run cloud secrets provider override (cli-changelog-part-003)

From 3.40.2, set `PULUMI_CLOUD_SECRET_OVERRIDE` to a cloud secrets provider URL for one invocation. It leaves stack configuration intact and applies only to stacks using a cloud key provider.

### Cloud KMS credentials (cli-changelog-part-003)

From 3.33.1, an AWS KMS secrets provider URL can specify an AWS profile with AWS SDK v2, for example `awskms://alias/pulumi?awssdk=v2&region=eu-west-1&profile=aws-prod`. From 3.34.0, `gcpkms://` uses the same credential resolution as the state backend, including `GOOGLE_CREDENTIALS`.

### Passphrase source precedence (cli-changelog-part-003)

From 2.10.1, the CLI checks `PULUMI_CONFIG_PASSPHRASE` before reading the file named in `PULUMI_CONFIG_PASSPHRASE_FILE`, with an interactive prompt as the final fallback. From 3.33.1, an explicitly empty passphrase environment variable is accepted as an empty passphrase.

### Separate encryption keys for local stacks (cli-changelog-part-004)

Version 0.9.11 gives each local stack its own encryption key and lets stacks use different passphrases. To reuse a secret in another stack, set it through `pulumi config set --secret` in that stack.

### Secret redaction in diagnostics and JSON (2026-10-pulumi-pulumi-release-notes)

From 3.271.0, invalid-input diagnostics redact secret values unless `--show-secrets` is passed. From 3.273.0, JSON preview and update output redact secret maps and arrays.

## Audit logs, Insights scans, and signed binaries

### Organization audit-log filters (2026-10-pulumi-pulumi-release-notes)

From 3.271.0, `pulumi org audit-log` uses the v2 audit-log API, applies `--user` and `--event-type` filters, and accepts `--end-time`.

### Insights scan logs (cli-changelog-part-001)

From 3.242.0, `pulumi insights account scan list <account>` discovers scan IDs for `pulumi insights account scan log`. The log command follows the server's pagination cursor through the end with `--all` and emits structured lines in `--job` and `--step` mode.

### Windows binary signatures (2026-09-pulumi-pulumi-release-notes)

From 3.265.0, Windows CLI and language host binaries carry Authenticode signatures.
