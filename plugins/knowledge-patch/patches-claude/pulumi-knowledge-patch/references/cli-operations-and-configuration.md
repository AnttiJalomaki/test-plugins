# CLI Operations and Configuration

## Command compatibility, selection, and scripting

### Query command removal

The CLI removes `pulumi query` in 3.157.0.

*Attribution: 3.145.0-3.159.0.*

### Removed CLI commands

Version 3.273.0 removes `pulumi watch` and bare `pulumi logs`.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Canonical command names

In 3.253.0, use `env list` (`ls`), `env remove` (`rm` or `delete`), and `env move` (`mv`). From 3.254.0, `state remove` and `package remove` become canonical, with `delete` retained as an alias.

*Attribution: 3.249.0-3.254.0.*

### Stack creation command

From 3.245.0, `pulumi stack new` is the canonical name for `pulumi stack init`.

*Attribution: cli-changelog-part-001.*

### Edit and new command aliases

The CLI adds `update` and `modify` aliases for edit commands and `create` and `setup` aliases for new commands.

*Attribution: 3.254.0.*

### Suggestions for unknown commands

When you enter an unknown command, the CLI looks for close matches across the entire command tree.

*Attribution: 3.254.0.*

### CLI error exit codes

From 3.227.0, different CLI failure categories return distinct exit codes. Scripts that handle failures together can test for any nonzero status.

*Attribution: 3.214.1-3.228.0.*

### Command group exit status

From 3.252.0, a group invoked with a missing or unknown subcommand returns a nonzero exit status. From 3.254.0, bare `pulumi` prints help and also returns a nonzero status.

*Attribution: 3.249.0-3.254.0.*

### CLI import failures

`pulumi import` now returns an error when an import fails, so scripts can detect the failure from the command result.

*Attribution: 3.207.0.*

### Stack selection from the environment

From 3.154.0, `PULUMI_STACK` can select the stack for config and state commands. The CLI also saves stack selections as if made with `pulumi stack select`.

*Attribution: 3.145.0-3.159.0.*

### Backend-scoped stack selection

From 3.256.0, the CLI tracks the current stack separately for each backend.

*Attribution: 3.255.0-3.258.0.*

### Default organization from the environment

From 3.259.0, set `PULUMI_DEFAULT_ORGANIZATION` to choose the CLI's default organization. `pulumi policy group ls` honors the default organization from the same release.

*Attribution: cli-changelog-part-001.*

### Options for `pulumi stack get`

`pulumi stack get` accepts the same options as bare `pulumi stack`.

*Attribution: 3.248.0.*

### Confirmation in scripts

From 3.243.0, pass `--yes` for non-interactive deployment cancellation, schedule removal, and organization or stack webhook removal. From 3.247.0, every CLI confirmation prompt honors `PULUMI_SKIP_CONFIRMATIONS`.

*Attribution: 3.229.0-3.248.0.*

### Graceful cancellation

Node.js Automation API operations can take an abort signal from 3.134.0. From 3.136.0, the CLI handles `SIGTERM` as a request to cancel a running operation.

*Attribution: cli-changelog-part-002.*

### Stack initialization with copied config

From 3.274.0, `pulumi stack init --copy-config-from` checks the source stack before creating the destination, so a missing source leaves no empty stack behind.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Approval when skipping preview

In 0.16.4, `pulumi up --skip-preview` applies the update immediately. This flag also skips the interactive approval prompt in that release.

*Attribution: cli-changelog-part-004.*

### Preview and approval flags in 0.12.x

Version 0.12.0 replaces `pulumi preview` with `pulumi up --preview` for preview-only runs. Version 0.12.1 restores `pulumi preview`, removes `--preview` from `pulumi up`, and switches automatic approval from `--force` to `--yes`.

*Attribution: cli-changelog-part-004.*

### Connecting older stacks after upgrading to 0.12.0

Version 0.12.0 removes the `pulumi init` requirement for new stacks, while projects connecting to a stack created with an older SDK still run `pulumi init` in the project directory. Run `pulumi stack select` after upgrading because the CLI changed where it stores the stack selection.

*Attribution: cli-changelog-part-004.*

### Selecting a backend for early stack commands

In 0.11.0, `pulumi stack init` defaults to a managed stack when logged in and a local stack otherwise. The `--local` and `--remote` flags override that choice. Version 0.11.2 requires `pulumi login` before backend-dependent commands.

*Attribution: cli-changelog-part-004.*

### Windows script resolution

From 3.200.0, executable lookup on Windows also checks `.cmd` and `.ps1` files.

*Attribution: 3.199.0-3.214.0.*

## Preview, refresh, targeting, and parallelism

### Running the program during refresh and destroy

Starting in CLI 3.160.0, pass `--run-program` to run the stack program before refreshing or destroying resources. Opt in when the program needs to obtain short-lived credentials or configure dynamic providers.

```sh
pulumi refresh --run-program
pulumi destroy --run-program
```

Set `PULUMI_RUN_PROGRAM=true` to default `--run-program` on, or pass the flag alongside `--refresh` on `pulumi preview` or `pulumi up`. The Go, Node.js, and Python Automation APIs expose the run-program option for refresh and destroy, and 3.181.0 supports the option for Automation API preview and update as well as running inline programs during refresh and destroy.

```sh
pulumi up --refresh --run-program
```

*Attribution: release-notes-117; 3.160.0-3.181.0.*

### Excluding targets

From 3.158.0, `--exclude` omits a resource from an engine operation and `--exclude-dependents` also omits its children. For example, `pulumi preview --exclude "$RESOURCE_URN" --exclude-dependents` previews the remaining changes.

*Attribution: 3.145.0-3.159.0.*

### Including dependents in targeted refreshes

From 3.158.0, `pulumi refresh` honors `--target-dependents`.

*Attribution: 3.145.0-3.159.0.*

### Engine and DIY backend parallelism

From 3.154.0, `PULUMI_PARALLEL` supplies the `--parallel` value, and 3.155.0 accounts for cgroup limits. From 3.157.0, `PULUMI_PARALLEL_DIFF` enables concurrent diffs and `PULUMI_DIY_BACKEND_PARALLEL` configures parallel stack fetching for DIY object-storage backends.

*Attribution: 3.145.0-3.159.0.*

### Refresh diff baseline

From 3.120.0, `pulumi refresh` reports differences relative to desired state. Set `PULUMI_ENABLE_LEGACY_REFRESH_DIFF=1` to compare output changes only.

*Attribution: cli-changelog-part-002.*

### Continuing after resource errors

`pulumi destroy` supports `--continue-on-error` from 3.112.0 and `pulumi up` from 3.114.0. Go, Node.js, and Python Automation APIs add the corresponding destroy and update options in 3.113.0 and 3.114.0. From 3.122.0, `PULUMI_CONTINUE_ON_ERROR` can set the CLI flag.

*Attribution: cli-changelog-part-002.*

### Interactive resolution of pending creates

From 3.39.0, `pulumi refresh` can resolve pending resource creates interactively.

*Attribution: cli-changelog-part-003.*

### Project-wide refresh default

From 3.14.0, set `options: {refresh: always}` in `Pulumi.yaml` to enable refresh by default for the project's stacks. Version 3.40.2 fixes validation of this setting.

*Attribution: cli-changelog-part-003.*

### Early resource parallelism defaults

Version 0.15.0 parallelizes dependency-ordered creates and updates in Node.js and Go, with a default limit of 10 and `-p=1` for serial execution. Version 0.16.0 extends parallelism to deletes, 0.16.1 allows as many concurrent operations as possible by default, and 0.16.4 supports parallelism in Python programs.

*Attribution: cli-changelog-part-004.*

## Project creation and templates

### Runtime-free projects

From 3.243.0, `pulumi project new -y` writes a minimal project file without applying a template, and `pulumi new` becomes an alias for `pulumi project new`. From 3.246.0, both CLI operations and Automation API project settings support projects whose `Pulumi.yaml` omits `runtime`.

*Attribution: 3.229.0-3.248.0.*

### Hosted project templates

Starting in 3.159.0, `pulumi new` can use project templates defined in the hosted service.

*Attribution: 3.145.0-3.159.0.*

### Private Registry templates

`pulumi new` includes templates published to the Private Registry from 3.183.0 and accepts qualified Registry template names from 3.187.0. From 3.194.0, publishing and resolving these templates work without `PULUMI_EXPERIMENTAL`, and `PULUMI_DISABLE_REGISTRY_RESOLVE=true pulumi new` disables Registry lookup.

*Attribution: 3.182.0-3.198.0.*

### Non-interactive project creation

From 3.191.0, `pulumi new --yes` skips the AI or template selection prompt. From 3.193.0, non-interactive `pulumi new` accepts `--language` only with `--ai`.

*Attribution: 3.182.0-3.198.0.*

### Project creation and the retired AI flags

From 3.256.0, `pulumi new` resolves and installs the program's packages and removes its AI mode and the `--ai` and `--language` flags. From 3.258.0, interactive `pulumi new` asks for a cloud provider and language to narrow the template choices.

*Attribution: 3.255.0-3.258.0.*

### Interactive project defaults

From 3.259.0, interactive `pulumi new` asks for a single confirmation of the project, stack, and config defaults together.

*Attribution: cli-changelog-part-001.*

### Guided project creation

From 3.275.0, `pulumi new` collects the stack name, template configuration, and package manager before writing project files, so cancelling those prompts leaves no project files. From 3.278.0, it can offer to run a provider-suggested sign-in command when credentials are missing or expired.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Provider credential checks during project creation

From 3.262.0, providers can opt into missing or invalid credential warnings during interactive `pulumi new` through the `validateCredentialsOnNew` schema field and supply a help link with `configurationDocsUrl`. The preflight also runs for parameterized providers from 3.264.0.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### TLS verification for external templates

From 3.262.0, the CLI verifies TLS certificates when downloading a project template from a URL outside the configured service.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Template repository overrides

From 3.199.0, set `PULUMI_TEMPLATE_GIT_REPOSITORY` and `PULUMI_TEMPLATE_BRANCH` for project templates. Set `PULUMI_POLICY_TEMPLATE_GIT_REPOSITORY` and `PULUMI_POLICY_TEMPLATE_BRANCH` for policy pack templates.

*Attribution: 3.199.0-3.214.0.*

### Azure DevOps project templates

From 3.40.2, `pulumi new` accepts Azure DevOps repository templates at the root of the `main` or `master` branch.

*Attribution: cli-changelog-part-003.*

### Deploying directly from a template

From 0.15.2, `pulumi up <git-url> -c aws:region=us-east-1` configures and deploys a Git template in a temporary directory that is removed after the update. Version 0.16.4 also accepts a template name as the positional argument.

*Attribution: cli-changelog-part-004.*

### Project creation and the initial deployment prompt

In 0.15.2, `pulumi new` requires an empty destination directory, including when `--dir` sets the destination. It previews the first update and asks whether to apply it.

*Attribution: cli-changelog-part-004.*

### Upload root for managed deployments

From 0.9.13, `context` in `Pulumi.yaml` sets the upload root relative to the project file. For example, `context: ..` uploads from the parent directory so the deployment can use sibling code.

*Attribution: cli-changelog-part-004.*

### Container build configuration

Version 0.9.13 accepts a directory string or an object for the container's `build` setting. For example, `build: { context: '.', dockerfile: 'Dockerfile.prod' }` selects a custom Dockerfile. The object also accepts `args` for build arguments.

*Attribution: cli-changelog-part-004.*

## Configuration values, files, and environments

### Config value types

From 3.148.0, `pulumi config set --type` lets you specify the value's type explicitly. For example, `pulumi config set --type string accountCode 0123` stores a numeric-looking code as a string.

*Attribution: 3.145.0-3.159.0.*

### JSON bulk configuration

From 3.202.0, `pulumi config set-all --json` accepts JSON input, and Automation API workspaces expose a bulk JSON config setter (`SetAllConfigJson` in Go).

*Attribution: 3.199.0-3.214.0.*

### Preserving newlines in config input

From 3.247.0, use `pulumi config set --raw` to preserve newlines in a value piped through stdin.

```sh
printf 'line\n' | pulumi config set --raw note
```

*Attribution: 3.229.0-3.248.0.*

### YAML null in configuration

From 3.172.0, the CLI warns when it reads a YAML `null` config value as an empty string. The automatic preservation of YAML config types introduced in 3.170.0 was reverted in 3.174.0.

*Attribution: 3.160.0-3.181.0.*

### Object-typed YAML configuration

Pulumi YAML can parse a config value declared with `type: object` from 3.187.0.

```yaml
name: object-config
runtime: yaml
config:
  settings:
    type: object
    default:
      enabled: true
```

*Attribution: 3.182.0-3.198.0.*

### Config overrides for refresh and destroy

From 3.214.0, both commands accept `--config` overrides. Use `--config-path` to interpret override keys as paths into structured config, as in `pulumi refresh --config-path --config 'app:settings.region=us-west-2'`.

*Attribution: 3.199.0-3.214.0.*

### Environment variables for CLI flags

From 3.208.0, CLI flags can be set through `PULUMI_OPTION_*` environment variables. For example, `PULUMI_OPTION_REFRESH=true pulumi preview` enables `--refresh`.

*Attribution: 3.199.0-3.214.0.*

### Per-run stack configuration controls

Use `--skip-config-validation` from 3.249.0 to bypass validation against the project config schema on `preview`, `up`, `refresh`, and `destroy`. From 3.254.0, those commands also accept `--override-env` to replace the imported ESC environments for one run while preserving the saved stack config.

```sh
pulumi preview --skip-config-validation
```

*Attribution: 3.249.0-3.254.0.*

### Environment-backed config refresh

From 3.226.0, `pulumi config refresh` includes the environments used by the stack.

*Attribution: 3.214.1-3.228.0.*

### Listing and resolving stack environments

Use `pulumi config env ls` from 3.99.0 to list the ESC imports declared in a stack’s config. From 3.107.0, `pulumi config --open` resolves the environment referenced by that config.

*Attribution: cli-changelog-part-002.*

### Stack configuration directory

From 3.27.0, use the top-level `stackConfigDir` key in `Pulumi.yaml` to set the directory for stack configuration files. That release still accepts the old `config` key for this purpose.

*Attribution: cli-changelog-part-003.*

### Copying nested stack configuration

From 3.37.0, `pulumi config cp --path` can copy a value at a nested property path between stack configuration objects.

*Attribution: cli-changelog-part-003.*

### Recovering config and secrets settings from state

From 3.76.0, config resolution failures stop the operation, with an exception for `pulumi destroy --stack <stack-name>`. `pulumi config refresh` restores the secrets provider configuration from the last deployment from 3.94.0. From 3.134.0, set `PULUMI_FALLBACK_TO_STATE_SECRETS_MANAGER=1` to permit fallback to the snapshot’s secrets manager.

*Attribution: cli-changelog-part-002.*

### Go stack-config coercion

From 3.274.0, Go's `config.Value.ToCoercedObject()` applies the same type coercion that `config.Map.Set` uses below the top level of a `--path` key.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Project configuration named secret

From 3.274.1, a project may declare a configuration key named `secret` in `Pulumi.yaml`.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Migration to per-stack configuration files

Version 0.11.0 migrates existing settings on first run to `Pulumi.<stack-name>.yaml` files beside `Pulumi.yaml`. Commands lose the `--all` and `--save` switches, so set shared values on each stack that needs them.

*Attribution: cli-changelog-part-004.*

### Configuration key namespaces

In 0.11.0, use `aws:region` in place of `aws:config:region`. The legacy `:config` segment still works in that release, and using it through Node.js `Config` triggers deprecation warnings during preview and update.

*Attribution: cli-changelog-part-004.*

## Login, credentials, and secrets providers

### Native OIDC login, defaults, and claims

Use `pulumi login --oidc-token` with `--oidc-org` to exchange a workload OIDC token for a short-lived Pulumi Cloud access token that the CLI uses for subsequent operations. Register the OIDC issuer in the organization settings, configure an authorization policy that allows the exchange and sets its permissions, and have the issuer supply a token with the required audience.

```sh
pulumi login --oidc-token "$OIDC_TOKEN" --oidc-org my-org
```

The `--oidc-token` flag also accepts a path prefixed with `file://`, such as `file:///var/run/secrets/eks.amazonaws.com/serviceaccount/token` for an EKS workload with a projected service account token. The access token expires after two hours by default. Use `--oidc-expiration` to change its lifetime and `--oidc-team <team>` or `--oidc-user <user>` to scope it to a team or user.

OIDC token login defaults to Pulumi Cloud from 3.216.0. From 3.217.0, `pulumi login --oidc-token "$OIDC_TOKEN"` can infer the organization, team, and user from JWT claims when present.

*Attribution: native-oidc; 3.214.1-3.228.0.*

### Login, logout, and provider credentials

From 3.246.0, `pulumi logout` deletes all backend configuration. From 3.247.0, providers receive the active login's `PULUMI_API` and `PULUMI_ACCESS_TOKEN`, and the CLI refreshes an expired or rejected access token on HTTP 401 and retries once when `credentials.json` contains an OAuth refresh token.

*Attribution: 3.229.0-3.248.0.*

### Backend and access-token overrides

From 3.130.0, the service backend prefers `PULUMI_ACCESS_TOKEN` over a different stored token. From 3.132.0, using `PULUMI_BACKEND_URL` selects a backend without updating `credentials.json`.

*Attribution: cli-changelog-part-002.*

### Operating-system-backed credential encryption

From 3.258.0, `PULUMI_CREDENTIAL_STORE` selects opt-in encryption for stored CLI credentials using a key protected by the operating system.

*Attribution: 3.255.0-3.258.0.*

### Credential encryption key deletion

From 3.265.0, `pulumi logout --all --delete-credentials-key` deletes the encryption key from the OS credential store. Ordinary `pulumi logout --all` and `pulumi login` preserve access to encrypted credentials in other `PULUMI_HOME` directories.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Go workspace credential format

Version 3.266.0 removes `workspace.Credentials.AccessTokens`. Read stored logins from the `accounts` object in `credentials.json`.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### TLS configuration for self-hosted backends

From 3.256.0, `pulumi login --insecure` is reflected in the stack's service secrets manager state, so operations through that secrets manager honor the setting for self-hosted endpoints.

*Attribution: cli-changelog-part-001.*

### Claimable temporary accounts

From 3.243.0, unauthenticated coding agents can create claimable temporary accounts. From 3.261.0, the CLI prints the account's claim URL in place of the usual View Live link when using ephemeral agent credentials.

*Attribution: cli-changelog-part-001.*

### Agent-mode login and account creation

From 3.273.0, automatic Cloud account signup for agents is opt-in via `PULUMI_ENABLE_AUTOMATIC_AGENT_SIGNUP`, and `pulumi whoami` no longer creates an agent account. An explicit `pulumi login` in agent mode opens the browser even when shared agent credentials are valid.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Cloud CLI authentication results

From 3.275.0, `pulumi api` returns exit code 3 when its access token is rejected. With a team token, `pulumi whoami` reports the team's service principal login.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Passphrase-free stack reads

From 3.252.0, reading non-secret outputs and running `pulumi about` can proceed without supplying the passphrase for a passphrase-encrypted stack.

*Attribution: 3.249.0-3.254.0.*

### Per-run cloud secrets provider override

From 3.40.2, set `PULUMI_CLOUD_SECRET_OVERRIDE` to a cloud secrets provider URL for one invocation. It leaves stack configuration intact and applies only to stacks using a cloud key provider.

*Attribution: cli-changelog-part-003.*

### Cloud KMS credentials

From 3.33.1, an AWS KMS secrets provider URL can specify an AWS profile with AWS SDK v2, for example `awskms://alias/pulumi?awssdk=v2&region=eu-west-1&profile=aws-prod`. From 3.34.0, `gcpkms://` uses the same credential resolution as the state backend, including `GOOGLE_CREDENTIALS`.

*Attribution: cli-changelog-part-003.*

### Passphrase source precedence

From 2.10.1, the CLI checks `PULUMI_CONFIG_PASSPHRASE` before reading the file named in `PULUMI_CONFIG_PASSPHRASE_FILE`, with an interactive prompt as the final fallback. From 3.33.1, an explicitly empty passphrase environment variable is accepted as an empty passphrase.

*Attribution: cli-changelog-part-003.*

### Separate encryption keys for local stacks

Version 0.9.11 gives each local stack its own encryption key and lets stacks use different passphrases. To reuse a secret in another stack, set it through `pulumi config set --secret` in that stack.

*Attribution: cli-changelog-part-004.*

## Structured output, logs, traces, and diagnostics

### Showing secrets in deployment output

From 3.151.0, both `pulumi preview --show-secrets` and `pulumi up --show-secrets` display secret values in CLI output.

*Attribution: 3.145.0-3.159.0.*

### CLI output defaults

Previews include changed outputs from 3.188.0. From 3.194.0, CLI diagnostics go to stderr and full output is opt-in with `--show-full-output`.

*Attribution: 3.182.0-3.198.0.*

### Structured operation summaries

Use `--output json` for the operation result summary on `up` from 3.238.0, `import` from 3.239.0, and `preview`, `refresh`, and `destroy` from 3.241.0. From 3.246.0, the summaries for `preview`, `up`, `destroy`, and `refresh` include affected resources with `urn`, `type`, `name`, `op`, and `parent`.

*Attribution: 3.229.0-3.248.0.*

### Structured list and history output

From 3.249.0, `--output` selects the output format on `stack list`, `stack history`, `stack tag list`, `policy list`, `policy group list`, `project list`, `config env list`, and `plugin list`. For example, `pulumi stack history --output json` returns JSON.

*Attribution: 3.249.0-3.254.0.*

### Output format for `about` and `whoami`

Use `--output` with `pulumi about` and `pulumi whoami` to select the output format.

*Attribution: 3.248.0.*

### Streaming update events

From 3.17.0, `pulumi up --json`, `pulumi refresh --json`, and `pulumi destroy --json` stream engine events to standard output.

*Attribution: cli-changelog-part-003.*

### Full URNs in CLI display

From 3.229.0, pass `--urns` to `preview`, `up`, `destroy`, `refresh`, `import`, or `watch` to display full resource URNs in place of short names.

*Attribution: cli-changelog-part-001.*

### Diff and JSON value representation

From 3.249.0, CLI diffs account for changes in `Output` values, and from 3.251.0, `--diff` shows a `retain` marker for resources with retain-on-delete enabled. From 3.252.0, diffs and JSON output represent strings containing non-UTF-8 bytes as `b"<base64>"`.

*Attribution: 3.249.0-3.254.0.*

### Secret redaction in diagnostics and JSON

From 3.271.0, invalid-input diagnostics redact secret values unless `--show-secrets` is passed. From 3.273.0, JSON preview and update output redact secret maps and arrays.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Boolean values in CLI secret filtering

From 3.228.0, the CLI secret filter exempts `true` and `false` regardless of case.

*Attribution: 3.214.1-3.228.0.*

### Access tokens in diagnostic output

`pulumi about` no longer includes the access token in cleartext in its diagnostic output.

*Attribution: 3.228.0.*

### Automatic CLI logs, sharing, and debug log protections

Set `PULUMI_ENABLE_AUTOMATIC_LOGGING=true` to save encrypted CLI logs in `~/.pulumi/logs` from 3.233.0. Use `pulumi logs decrypt` to read them from 3.235.0, and `pulumi logs ls` and `pulumi logs rm` to list and remove them from 3.246.0.

Every command saves automatic logs by default from 3.249.0. In 3.254.0, logs redact secrets in property values and `-v<n> --logflow` stops producing separate plugin log files.

Use `pulumi logs share` to share captured CLI logs for troubleshooting.

From 3.278.0, the CLI creates its temporary verbose log file with owner-only permissions. Node.js debug logs omit RPC response values, which can contain secrets.

*Attribution: 3.229.0-3.248.0; 3.249.0-3.254.0; 3.254.0; 2026-11-pulumi-pulumi-release-notes.*

### gRPC debug logging

The CLI's gRPC debug interceptor logs requests before making the calls, so requests are visible in the debug log even if the calls stall.

*Attribution: 3.207.0.*

### OpenTelemetry trace export

From 3.226.0, `--otel-traces` writes traces to a file or a gRPC endpoint. Version 3.228.0 adds relative file paths, TLS endpoints (`grpcs://`), header authentication, and support for `OTEL_RESOURCE_ATTRIBUTES`.

```sh
OTEL_RESOURCE_ATTRIBUTES=service.name=infra \
  pulumi preview --otel-traces=grpcs://collector.example.com:4317
```

*Attribution: 3.214.1-3.228.0.*

### Provider spans in OpenTelemetry traces

OpenTelemetry traces exported with `--otel-traces` now include spans emitted by providers through OpenTracing.

*Attribution: 3.228.0.*

### Engine event and trace correlation

Set `TRACEPARENT` on a CLI invocation from 3.229.0 to attach its spans to an existing trace. The summary engine event gains a `result` field in 3.237.0, and `pulumi stack history events` retrieves events for a Cloud update from 3.241.0.

*Attribution: 3.229.0-3.248.0.*

### OpenTelemetry over HTTPS

From 3.255.0, `--otel-traces` accepts an HTTPS collector URL, as in `pulumi preview --otel-traces="$OTEL_HTTPS_ENDPOINT"`.

*Attribution: 3.255.0-3.258.0.*

### Trace context on Cloud API calls

From 3.268.0, the CLI sends the W3C `traceparent` header with Cloud API requests when `--otel-traces` is set.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Debugging a running program

From 3.133.0, run `pulumi preview --attach-debugger` or `pulumi up --attach-debugger` to debug the program. Node.js and Python Automation API consumers can handle `StartDebuggingEvent`. From 3.143.0, `PULUMI_DEBUG_LANGUAGES` enables debugger attachment to language plugins.

*Attribution: cli-changelog-part-002.*

### Terminal program status reporting

From 3.275.0, the CLI reports operation activity and interactive prompts to terminals that support the OSC 7501 Program Status Protocol.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Post-command notifications

From 3.278.0, the CLI can show notifications after commands. Hide them with `pulumi notifications dismiss` or set `PULUMI_HIDE_NOTIFICATIONS=true` to turn them off.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Program cleanup after deployment errors

From 3.278.0, programs get up to five seconds to finish cleanup and flush telemetry after a deployment error.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Release artifact checksums

The published 3.275.0 checksums are corrupted. Use 3.276.0 or later for checksum-verified installs.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Windows binary signatures

From 3.265.0, Windows CLI and language host binaries carry Authenticode signatures.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Resource log scope and output

The experimental `pulumi logs` command in 0.9.8 supports `--follow`, `--since`, and `--resource`, with a component filter including its children. Version 0.9.11 defaults to the last hour of logs, and 0.16.4 adds `--json`.

*Attribution: cli-changelog-part-004.*

### Summaries of past stack updates

From 3.255.0, pass `--summary` to `pulumi stack history events` to get the shape of `pulumi up --output json` with error diagnostics and failed-resource markers. From 3.257.0, the summary also includes program errors from the language host.

*Attribution: 3.255.0-3.258.0.*

## Automation API operations and previews

### Preview-only operations and pending creates

Version 3.105.0 adds `--preview-only` to `pulumi refresh`, `pulumi destroy`, and `pulumi import`. Go Automation API adds preview-only refresh in 3.107.0 and preview-only destroy in 3.128.0. In 3.145.0, Go Automation API refresh and preview refresh both support the CLI's `--clear-pending-creates` option.

The Automation API supports preview-only refresh in Node.js from 3.151.0 and in Python from 3.153.0. Both SDKs gain preview-only destroy in 3.159.0 and support `--clear-pending-creates` for refresh from 3.151.0. For a refresh dry run, call `await stack.previewRefresh()` in Node.js or `stack.preview_refresh()` in Python; Python also exposes `stack.preview_destroy()` for a destroy dry run (3.181.0).

From 3.258.0, `stack.preview_refresh(program=my_program)` and `stack.preview_destroy(program=my_program)` accept an inline Python program.

*Attribution: 3.145.0; 3.145.0-3.159.0; 3.181.0; cli-changelog-part-002; 3.255.0-3.258.0.*

### Automation API deployment options

From 3.169.0, Node.js and Python Automation API operations can choose a config file when previewing, updating, refreshing, or destroying a stack. Target exclusion and dependent exclusion are available in Node.js from 3.165.0 and in Go and Python from 3.166.0, and Go adds `PolicyPacks` options for preview and update in 3.174.0.

*Attribution: 3.160.0-3.181.0.*

### Alternate config files in Go Automation API

From 3.140.0, Go Automation API preview, update, refresh, and destroy accept an alternate config file. From 3.144.0, `GetConfig` and `SetConfig` also accept `ConfigFile`, and `GetAllConfigWithOptions` supports options for reading the whole file.

*Attribution: cli-changelog-part-002.*

### Automation API import and refresh options

From 3.252.0, the generated CLI interfaces in the Go, Node.js, and Python Automation APIs expose the `import` command. Go Automation API refresh and preview refresh can request `--import-pending-creates` from 3.253.0.

*Attribution: 3.249.0-3.254.0.*

### Automation API operations

From 3.231.0, Automation API destroy can request `--diff` in Go, Node.js, and Python, and Node.js and Python support `--run-program` for inline programs in dedicated refresh and destroy previews. Python exposes the generated CLI interface as `workspace.cli_api` from 3.233.0.

*Attribution: 3.229.0-3.248.0.*

### Rich refresh diffs in Automation API

Go Automation API refresh can request `--diff` from 3.154.0. From 3.260.0, the Python Automation API can request rich diffs through `refresh`, `preview_refresh`, and `preview_destroy`.

*Attribution: cli-changelog-part-001.*

### Batch imports through Automation API

From 3.127.0, use `Stack.ImportResources` in Go, `stack.import` in Node.js, or `stack.import_resources` in Python to import resources in batches.

*Attribution: cli-changelog-part-002.*

### Installing the CLI from Automation API

Node.js Automation API can install the CLI from 3.103.0, followed by Go and Python in 3.104.0. From 3.104.0, Node.js can also disable version validation for a custom `PulumiCommand` instance.

*Attribution: cli-changelog-part-002.*

### Installing project dependencies from Automation API

Go Automation API adds workspace installation in 3.128.0 and install options in 3.130.0. Node.js and Python gain `LocalWorkspace.install` in 3.131.0.

*Attribution: cli-changelog-part-002.*

### Automation API project runtimes

From 3.262.0, Automation API project settings accept any language runtime name, including runtimes outside the SDK's predefined set.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Generated Automation API commands

The generated Node.js, Python, and Go Automation APIs gain `schema`, `org usage`, `api`, and `org audit-log` in 3.274.0, followed by `org member` and `org role` in 3.274.1. Version 3.275.0 adds `login`, `do`, `template`, `project`, and `deployment`, 3.276.0 adds `destroy` and `insights`, and 3.277.0 adds `preview`.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

## Automation API programs, events, and errors

### Context cancellation in Go Automation API

Canceling the operation context now gracefully interrupts the program run by the Go Automation API.

*Attribution: 3.145.0.*

### Node.js Automation API cancellation

In 3.228.0, the generated low-level Node.js Automation API interface exposes the `cancel` command.

*Attribution: 3.214.1-3.228.0.*

### Remote executor images

Remote Automation API runs can specify their executor image in Node.js from 3.165.0 and in Python from 3.167.0.

*Attribution: 3.160.0-3.181.0.*

### Incremental stderr in Automation API

In Node.js, pass `onError` to receive stderr incrementally from 3.167.0. Python added `on_error` in 3.171.0 and reverted it in 3.172.0.

From 3.187.0, Python Automation API commands again accept `on_error` for incremental stderr callbacks.

From 3.37.0, use the `ErrorProgressStreams` operation option to consume stderr incrementally in Go Automation API.

*Attribution: 3.160.0-3.181.0; 3.182.0-3.198.0; cli-changelog-part-003.*

### JSON previews

From 3.189.0, Python Automation API callers can use `stack.preview(json=True)` to request the CLI’s JSON preview. The CLI documents the streaming form in 3.191.0 as `PULUMI_ENABLE_STREAMING_JSON_PREVIEW=true pulumi preview --json`.

*Attribution: 3.182.0-3.198.0.*

### Node.js Automation API output size

From 3.259.0, the Node.js Automation API no longer imposes an output buffer limit on CLI commands.

*Attribution: cli-changelog-part-001.*

### Wrapped errors in Go Automation API

From 3.262.0, the Go Automation API's error predicates match wrapped errors, and its error types expose their underlying causes for unwrapping.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Awaiting resources in Automation API events

From 3.278.0, use `ResOpFailedEvent.awaited` in Node.js and Python to distinguish an awaiting resource from a failure. The CLI stops printing a warning for each awaiting resource.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Inline async programs and asynchronous invokes in Python

From 3.104.0, Python Automation API inline programs can be async functions. The Python SDK adds `invoke_async` in 3.109.0.

*Attribution: cli-changelog-part-002.*

### Inline Java Automation API programs

The Java SDK can deploy an inline `Consumer<Context>` through `LocalWorkspace.createOrSelectStack`. If the program uses a provider, its plugin can be installed before the update with `stack.workspace().installPlugin(name, version)`.

```java
import com.pulumi.Context;
import com.pulumi.automation.ConfigValue;
import com.pulumi.automation.LocalWorkspace;
import com.pulumi.automation.UpOptions;
import java.util.function.Consumer;

public class Deploy {
    public static void main(String[] args) throws Exception {
        Consumer<Context> program = ctx ->
                ctx.export("message", ctx.config().require("message"));

        try (var stack = LocalWorkspace.createOrSelectStack("example", "dev", program)) {
            stack.setConfig("example:message", new ConfigValue("hello"));
            var result = stack.up(UpOptions.builder()
                    .onStandardOutput(System.out::println)
                    .build());
            System.out.println(result.summary().resourceChanges());
            System.out.println(result.outputs().get("message").value());
        }
    }
}
```

*Attribution: java-1.0.*

### Automation API preview result migration

In 2.23.0, Go's `PreviewResult` drops `Steps`, adds `StdOut` and `StdErr`, and changes `ChangeSummary` keys to `apitype.OpType`. Python, Node.js, and .NET drop the preview result's `summary` property in 2.22.0.

*Attribution: cli-changelog-part-003.*

## Neo terminal and editor sessions

### Neo terminal sessions

From 3.241.0, `pulumi neo` runs without the experimental flag, with `--approval-mode` and `--permission-mode` to configure the session. Use `--print` or `-p` from 3.242.0 to send one prompt and print the final response to stdout, and `--disable-integrations` from 3.247.0 to run without integration credentials.

*Attribution: 3.229.0-3.248.0.*

### Neo editor sessions and failure investigation

Use `pulumi neo --debug-update` or `--debug-preview` from 3.251.0 to investigate a failed operation. From 3.254.0, `pulumi neo acp` serves an Agent Client Protocol session over stdio with read-only and plan modes in the session config, and `pulumi neo resume` restores chat history.

*Attribution: 3.249.0-3.254.0.*

### Neo connection handling

`pulumi neo` retries transient event-stream and message-send failures. Quiet sessions stay connected when the event stream receives only keep-alive heartbeats.

*Attribution: 3.254.0.*

### Neo input shortcuts

In `pulumi neo`, `Ctrl+C` clears typed text. `Ctrl+A` and `Ctrl+E` move to the beginning and end of the line.

*Attribution: 3.254.0.*
