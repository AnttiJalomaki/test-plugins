# CLI and Operations

## Command migrations, approval, and exit status

### Query command removal (3.145.0-3.159.0)

The CLI removes `pulumi query` in 3.157.0.

### Removed CLI commands (2026-10-pulumi-pulumi-release-notes)

Version 3.273.0 removes `pulumi watch` and bare `pulumi logs`.

### Canonical command names (3.249.0-3.254.0)

In 3.253.0, use `env list` (`ls`), `env remove` (`rm` or `delete`), and `env move` (`mv`). From 3.254.0, `state remove` and `package remove` become canonical, with `delete` retained as an alias.

### Edit and new command aliases (3.254.0)

The CLI adds `update` and `modify` aliases for edit commands and `create` and `setup` aliases for new commands.

### Suggestions for unknown commands (3.254.0)

When you enter an unknown command, the CLI looks for close matches across the entire command tree.

### Command group exit status (3.249.0-3.254.0)

From 3.252.0, a group invoked with a missing or unknown subcommand returns a nonzero exit status. From 3.254.0, bare `pulumi` prints help and also returns a nonzero status.

### CLI error exit codes (3.214.1-3.228.0)

From 3.227.0, different CLI failure categories return distinct exit codes. Scripts that handle failures together can test for any nonzero status.

### Confirmation in scripts (3.229.0-3.248.0)

From 3.243.0, pass `--yes` for non-interactive deployment cancellation, schedule removal, and organization or stack webhook removal. From 3.247.0, every CLI confirmation prompt honors `PULUMI_SKIP_CONFIRMATIONS`.

### Approval when skipping preview (cli-changelog-part-004)

In 0.16.4, `pulumi up --skip-preview` applies the update immediately. This flag also skips the interactive approval prompt in that release.

### Preview and approval flags in 0.12.x (cli-changelog-part-004)

Version 0.12.0 replaces `pulumi preview` with `pulumi up --preview` for preview-only runs. Version 0.12.1 restores `pulumi preview`, removes `--preview` from `pulumi up`, and switches automatic approval from `--force` to `--yes`.

### Selecting a backend for early stack commands (cli-changelog-part-004)

In 0.11.0, `pulumi stack init` defaults to a managed stack when logged in and a local stack otherwise. The `--local` and `--remote` flags override that choice. Version 0.11.2 requires `pulumi login` before backend-dependent commands.

### Release artifact checksums (2026-11-pulumi-pulumi-release-notes)

The published 3.275.0 checksums are corrupted. Use 3.276.0 or later for checksum-verified installs.

## Creating projects and selecting templates

### Runtime-free projects (3.229.0-3.248.0)

From 3.243.0, `pulumi project new -y` writes a minimal project file without applying a template, and `pulumi new` becomes an alias for `pulumi project new`. From 3.246.0, both CLI operations and Automation API project settings support projects whose `Pulumi.yaml` omits `runtime`.

### Project creation and the retired AI flags (3.255.0-3.258.0)

From 3.256.0, `pulumi new` resolves and installs the program's packages and removes its AI mode and the `--ai` and `--language` flags. From 3.258.0, interactive `pulumi new` asks for a cloud provider and language to narrow the template choices.

### Guided project creation (2026-11-pulumi-pulumi-release-notes)

From 3.275.0, `pulumi new` collects the stack name, template configuration, and package manager before writing project files, so cancelling those prompts leaves no project files. From 3.278.0, it can offer to run a provider-suggested sign-in command when credentials are missing or expired.

### Interactive project defaults (cli-changelog-part-001)

From 3.259.0, interactive `pulumi new` asks for a single confirmation of the project, stack, and config defaults together.

### Hosted project templates (3.145.0-3.159.0)

Starting in 3.159.0, `pulumi new` can use project templates defined in the hosted service.

### Private Registry templates (3.182.0-3.198.0)

`pulumi new` includes templates published to the Private Registry from 3.183.0 and accepts qualified Registry template names from 3.187.0. From 3.194.0, publishing and resolving these templates work without `PULUMI_EXPERIMENTAL`, and `PULUMI_DISABLE_REGISTRY_RESOLVE=true pulumi new` disables Registry lookup.

### Non-interactive project creation (3.182.0-3.198.0)

From 3.191.0, `pulumi new --yes` skips the AI or template selection prompt. From 3.193.0, non-interactive `pulumi new` accepts `--language` only with `--ai`.

### Template repository overrides (3.199.0-3.214.0)

From 3.199.0, set `PULUMI_TEMPLATE_GIT_REPOSITORY` and `PULUMI_TEMPLATE_BRANCH` for project templates. Set `PULUMI_POLICY_TEMPLATE_GIT_REPOSITORY` and `PULUMI_POLICY_TEMPLATE_BRANCH` for policy pack templates.

### Azure DevOps project templates (cli-changelog-part-003)

From 3.40.2, `pulumi new` accepts Azure DevOps repository templates at the root of the `main` or `master` branch.

### Deploying directly from a template (cli-changelog-part-004)

From 0.15.2, `pulumi up <git-url> -c aws:region=us-east-1` configures and deploys a Git template in a temporary directory that is removed after the update. Version 0.16.4 also accepts a template name as the positional argument.

### Project creation and the initial deployment prompt (cli-changelog-part-004)

In 0.15.2, `pulumi new` requires an empty destination directory, including when `--dir` sets the destination. It previews the first update and asks whether to apply it.

### Connecting older stacks after upgrading to 0.12.0 (cli-changelog-part-004)

Version 0.12.0 removes the `pulumi init` requirement for new stacks, while projects connecting to a stack created with an older SDK still run `pulumi init` in the project directory. Run `pulumi stack select` after upgrading because the CLI changed where it stores the stack selection.

### TLS verification for external templates (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, the CLI verifies TLS certificates when downloading a project template from a URL outside the configured service.

### Provider credential checks during project creation (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, providers can opt into missing or invalid credential warnings during interactive `pulumi new` through the `validateCredentialsOnNew` schema field and supply a help link with `configurationDocsUrl`. The preflight also runs for parameterized providers from 3.264.0.

## Stack selection and configuration

### Stack selection from the environment (3.145.0-3.159.0)

From 3.154.0, `PULUMI_STACK` can select the stack for config and state commands. The CLI also saves stack selections as if made with `pulumi stack select`.

### Backend-scoped stack selection (3.255.0-3.258.0)

From 3.256.0, the CLI tracks the current stack separately for each backend.

### Default organization from the environment (cli-changelog-part-001)

From 3.259.0, set `PULUMI_DEFAULT_ORGANIZATION` to choose the CLI's default organization. `pulumi policy group ls` honors the default organization from the same release.

### Stack creation command (cli-changelog-part-001)

From 3.245.0, `pulumi stack new` is the canonical name for `pulumi stack init`.

### Stack initialization with copied config (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, `pulumi stack init --copy-config-from` checks the source stack before creating the destination, so a missing source leaves no empty stack behind.

### Options for `pulumi stack get` (3.248.0)

`pulumi stack get` accepts the same options as bare `pulumi stack`.

### Config value types (3.145.0-3.159.0)

From 3.148.0, `pulumi config set --type` lets you specify the value's type explicitly. For example, `pulumi config set --type string accountCode 0123` stores a numeric-looking code as a string.

### YAML null in configuration (3.160.0-3.181.0)

From 3.172.0, the CLI warns when it reads a YAML `null` config value as an empty string. The automatic preservation of YAML config types introduced in 3.170.0 was reverted in 3.174.0.

### Object-typed YAML configuration (3.182.0-3.198.0)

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

### Config overrides for refresh and destroy (3.199.0-3.214.0)

From 3.214.0, both commands accept `--config` overrides. Use `--config-path` to interpret override keys as paths into structured config, as in `pulumi refresh --config-path --config 'app:settings.region=us-west-2'`.

### Environment variables for CLI flags (3.199.0-3.214.0)

From 3.208.0, CLI flags can be set through `PULUMI_OPTION_*` environment variables. For example, `PULUMI_OPTION_REFRESH=true pulumi preview` enables `--refresh`.

### JSON bulk configuration (3.199.0-3.214.0)

From 3.202.0, `pulumi config set-all --json` accepts JSON input, and Automation API workspaces expose a bulk JSON config setter (`SetAllConfigJson` in Go).

### Preserving newlines in config input (3.229.0-3.248.0)

From 3.247.0, use `pulumi config set --raw` to preserve newlines in a value piped through stdin.

```sh
printf 'line\n' | pulumi config set --raw note
```

### Per-run stack configuration controls (3.249.0-3.254.0)

Use `--skip-config-validation` from 3.249.0 to bypass validation against the project config schema on `preview`, `up`, `refresh`, and `destroy`. From 3.254.0, those commands also accept `--override-env` to replace the imported ESC environments for one run while preserving the saved stack config.

```sh
pulumi preview --skip-config-validation
```

### Listing and resolving stack environments (cli-changelog-part-002)

Use `pulumi config env ls` from 3.99.0 to list the ESC imports declared in a stack’s config. From 3.107.0, `pulumi config --open` resolves the environment referenced by that config.

### Environment-backed config refresh (3.214.1-3.228.0)

From 3.226.0, `pulumi config refresh` includes the environments used by the stack.

### Recovering config and secrets settings from state (cli-changelog-part-002)

From 3.76.0, config resolution failures stop the operation, with an exception for `pulumi destroy --stack <stack-name>`. `pulumi config refresh` restores the secrets provider configuration from the last deployment from 3.94.0. From 3.134.0, set `PULUMI_FALLBACK_TO_STATE_SECRETS_MANAGER=1` to permit fallback to the snapshot’s secrets manager.

### Copying nested stack configuration (cli-changelog-part-003)

From 3.37.0, `pulumi config cp --path` can copy a value at a nested property path between stack configuration objects.

### Stack configuration directory (cli-changelog-part-003)

From 3.27.0, use the top-level `stackConfigDir` key in `Pulumi.yaml` to set the directory for stack configuration files. That release still accepts the old `config` key for this purpose.

### Migration to per-stack configuration files (cli-changelog-part-004)

Version 0.11.0 migrates existing settings on first run to `Pulumi.<stack-name>.yaml` files beside `Pulumi.yaml`. Commands lose the `--all` and `--save` switches, so set shared values on each stack that needs them.

### Configuration key namespaces (cli-changelog-part-004)

In 0.11.0, use `aws:region` in place of `aws:config:region`. The legacy `:config` segment still works in that release, and using it through Node.js `Config` triggers deprecation warnings during preview and update.

### Go stack-config coercion (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, Go's `config.Value.ToCoercedObject()` applies the same type coercion that `config.Map.Set` uses below the top level of a `--path` key.

### Project configuration named secret (2026-11-pulumi-pulumi-release-notes)

From 3.274.1, a project may declare a configuration key named `secret` in `Pulumi.yaml`.

## Refresh, preview, and deployment plans

### Running the program for refresh, destroy, preview, and update (release-notes-117; 3.160.0-3.181.0)

Starting in CLI 3.160.0, pass `--run-program` to run the stack program before refreshing or destroying resources. Opt in when the program needs to obtain short-lived credentials or configure dynamic providers.

```sh
pulumi refresh --run-program
pulumi destroy --run-program
```

Set `PULUMI_RUN_PROGRAM=true` to default `--run-program` on, or pass the flag alongside `--refresh` on `pulumi preview` or `pulumi up`. The Go, Node.js, and Python Automation APIs expose the run-program option for refresh and destroy, and 3.181.0 supports the option for Automation API preview and update as well as running inline programs during refresh and destroy.

```sh
pulumi up --refresh --run-program
```

### Refresh diff baseline (cli-changelog-part-002)

From 3.120.0, `pulumi refresh` reports differences relative to desired state. Set `PULUMI_ENABLE_LEGACY_REFRESH_DIFF=1` to compare output changes only.

### Preview-only refresh, destroy, and import (cli-changelog-part-002)

Version 3.105.0 adds `--preview-only` to `pulumi refresh`, `pulumi destroy`, and `pulumi import`. Go Automation API adds preview-only refresh in 3.107.0 and preview-only destroy in 3.128.0.

### Experimental deployment plans (cli-changelog-part-003)

In 3.24.0, set `PULUMI_EXPERIMENTAL=true` on both `pulumi preview --save-plan=plan.json` and `pulumi up --plan=plan.json` to constrain the update to the planned operations. Automation API gains the corresponding plan options in 3.31.0.

### Project-wide refresh default (cli-changelog-part-003)

From 3.14.0, set `options: {refresh: always}` in `Pulumi.yaml` to enable refresh by default for the project's stacks. Version 3.40.2 fixes validation of this setting.

## Output, diagnostics, history, and notifications

### CLI output defaults (3.182.0-3.198.0)

Previews include changed outputs from 3.188.0. From 3.194.0, CLI diagnostics go to stderr and full output is opt-in with `--show-full-output`.

### Structured operation summaries (3.229.0-3.248.0)

Use `--output json` for the operation result summary on `up` from 3.238.0, `import` from 3.239.0, and `preview`, `refresh`, and `destroy` from 3.241.0. From 3.246.0, the summaries for `preview`, `up`, `destroy`, and `refresh` include affected resources with `urn`, `type`, `name`, `op`, and `parent`.

### Structured list and history output (3.249.0-3.254.0)

From 3.249.0, `--output` selects the output format on `stack list`, `stack history`, `stack tag list`, `policy list`, `policy group list`, `project list`, `config env list`, and `plugin list`. For example, `pulumi stack history --output json` returns JSON.

### Output format for `about` and `whoami` (3.248.0)

Use `--output` with `pulumi about` and `pulumi whoami` to select the output format.

### Diff and JSON value representation (3.249.0-3.254.0)

From 3.249.0, CLI diffs account for changes in `Output` values, and from 3.251.0, `--diff` shows a `retain` marker for resources with retain-on-delete enabled. From 3.252.0, diffs and JSON output represent strings containing non-UTF-8 bytes as `b"<base64>"`.

### Summaries of past stack updates (3.255.0-3.258.0)

From 3.255.0, pass `--summary` to `pulumi stack history events` to get the shape of `pulumi up --output json` with error diagnostics and failed-resource markers. From 3.257.0, the summary also includes program errors from the language host.

### Full URNs in CLI display (cli-changelog-part-001)

From 3.229.0, pass `--urns` to `preview`, `up`, `destroy`, `refresh`, `import`, or `watch` to display full resource URNs in place of short names.

### Streaming update events (cli-changelog-part-003)

From 3.17.0, `pulumi up --json`, `pulumi refresh --json`, and `pulumi destroy --json` stream engine events to standard output.

### Drift status before the first detection run (2026-10-pulumi-pulumi-release-notes)

From 3.270.0, `pulumi stack drift status` reports an unknown status for a stack whose drift detection has never run.

### Terminal program status reporting (2026-11-pulumi-pulumi-release-notes)

From 3.275.0, the CLI reports operation activity and interactive prompts to terminals that support the OSC 7501 Program Status Protocol.

### Post-command notifications (2026-11-pulumi-pulumi-release-notes)

From 3.278.0, the CLI can show notifications after commands. Hide them with `pulumi notifications dismiss` or set `PULUMI_HIDE_NOTIFICATIONS=true` to turn them off.

### Windows script resolution (3.199.0-3.214.0)

From 3.200.0, executable lookup on Windows also checks `.cmd` and `.ps1` files.

## Logging, debugging, and tracing

### Automatic logs, sharing, and secret protections (3.229.0-3.248.0; 3.249.0-3.254.0; 3.254.0; 2026-11-pulumi-pulumi-release-notes)

Set `PULUMI_ENABLE_AUTOMATIC_LOGGING=true` to save encrypted CLI logs in `~/.pulumi/logs` from 3.233.0. Use `pulumi logs decrypt` to read them from 3.235.0, and `pulumi logs ls` and `pulumi logs rm` to list and remove them from 3.246.0.

Every command saves automatic logs by default from 3.249.0. In 3.254.0, logs redact secrets in property values and `-v<n> --logflow` stops producing separate plugin log files.

Use `pulumi logs share` to share captured CLI logs for troubleshooting.

From 3.278.0, the CLI creates its temporary verbose log file with owner-only permissions. Node.js debug logs omit RPC response values, which can contain secrets.

### Resource log scope and output (cli-changelog-part-004)

The experimental `pulumi logs` command in 0.9.8 supports `--follow`, `--since`, and `--resource`, with a component filter including its children. Version 0.9.11 defaults to the last hour of logs, and 0.16.4 adds `--json`.

### gRPC debug logging (3.207.0)

The CLI's gRPC debug interceptor logs requests before making the calls, so requests are visible in the debug log even if the calls stall.

### Debugging a running program (cli-changelog-part-002)

From 3.133.0, run `pulumi preview --attach-debugger` or `pulumi up --attach-debugger` to debug the program. Node.js and Python Automation API consumers can handle `StartDebuggingEvent`. From 3.143.0, `PULUMI_DEBUG_LANGUAGES` enables debugger attachment to language plugins.

### Attaching to a running provider (cli-changelog-part-003)

From 3.30.0, the engine can attach to gRPC providers that implement `Attach`. Set `PULUMI_DEBUG_PROVIDERS=aws:50051,kubernetes:50052` to specify provider names and their listening ports.

### OpenTelemetry export and provider and Cloud API spans (3.214.1-3.228.0; 3.228.0; 3.255.0-3.258.0; 2026-10-pulumi-pulumi-release-notes)

From 3.226.0, `--otel-traces` writes traces to a file or a gRPC endpoint. Version 3.228.0 adds relative file paths, TLS endpoints (`grpcs://`), header authentication, and support for `OTEL_RESOURCE_ATTRIBUTES`.

```sh
OTEL_RESOURCE_ATTRIBUTES=service.name=infra \
  pulumi preview --otel-traces=grpcs://collector.example.com:4317
```

OpenTelemetry traces exported with `--otel-traces` now include spans emitted by providers through OpenTracing.

From 3.255.0, `--otel-traces` accepts an HTTPS collector URL, as in `pulumi preview --otel-traces="$OTEL_HTTPS_ENDPOINT"`.

From 3.268.0, the CLI sends the W3C `traceparent` header with Cloud API requests when `--otel-traces` is set.

### Engine event and trace correlation (3.229.0-3.248.0)

Set `TRACEPARENT` on a CLI invocation from 3.229.0 to attach its spans to an existing trace. The summary engine event gains a `result` field in 3.237.0, and `pulumi stack history events` retrieves events for a Cloud update from 3.241.0.

## Cloud API requests and organization search

### Direct Cloud API calls (3.229.0-3.248.0)

From 3.238.0, use `pulumi api <op-or-path>` and `--output` in place of the earlier `pulumi cloud api` and `--format`. Use `list` to discover operations, `describe` to inspect parameters and schemas, and `--dry-run` to check a request shaped with `--field`, `--header`, `--input`, or `--body`.

```sh
pulumi api list --output json
```

### API pagination and response formats (3.229.0-3.248.0)

`--paginate` follows continuation cursors and collects results in one JSON envelope, and `--emit-events` sends progress to stderr. From 3.241.0, `--all` errors for endpoints without pagination support, and from 3.243.0 the CLI prefers Markdown when an endpoint offers both Markdown and JSON.

### API endpoint search (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, use `pulumi api list --filter stacks` to filter the endpoint list by keyword.

### Repeated API headers (3.255.0-3.258.0)

From 3.257.0, repeated `-H` or `--header` flags for the same header name on `pulumi api` all reach the server.

### API query defaults (cli-changelog-part-001)

From 3.237.0, API calls made through the CLI fill in omitted `lang` and `os` query parameters for GET and HEAD requests when the matched OpenAPI operation declares them.

### Rate-limited API calls (cli-changelog-part-001)

From 3.256.0, the CLI retries HTTP 429 responses for requests that are safe to retry and honors the server's `Retry-After` header.

### Cloud CLI authentication results (2026-11-pulumi-pulumi-release-notes)

From 3.275.0, `pulumi api` returns exit code 3 when its access token is rejected. With a team token, `pulumi whoami` reports the team's service principal login.

### Searching organization resources from the CLI (cli-changelog-part-002)

From 3.82.0, run `pulumi org search -q "$QUERY" -o json` to query organization resources. JSON, CSV, and YAML output omit the table’s auxiliary text, and `--web` opens the results in a browser.

## Direct resource operations and stored snippets

### Direct resource operations (3.229.0-3.248.0)

From 3.246.0, `pulumi do` requires `--stateless` for `create`, `patch`, and `delete` to call the provider directly. From 3.247.0, use `--provider` to reuse configuration from an existing provider in stack state.

### Stateful resource operations (3.249.0-3.254.0)

In 3.254.0, `pulumi do create` and `pulumi do delete` can record their changes in stack state, and `pulumi do upsert` creates or updates a resource in the stack. Numeric and boolean inputs can be expressions.

### Attribute-only conversion in `pulumi do` (3.254.0)

`pulumi do` invokes the converter plugin even when only attributes need conversion.

### Existing resources in `pulumi do` expressions (3.255.0-3.258.0)

From 3.255.0, `--resources` makes existing stack resources available to `pulumi do` input expressions. From 3.257.0, identifiers are assigned automatically, and `pulumi do show-resources` lists the identifiers you can use.

### Providers for stateful `pulumi do` operations (3.255.0-3.258.0)

From 3.256.0, stateful `pulumi do` operations accept `--provider` to use an existing provider. They can also register a provider resource from provider inputs supplied on the command line.

### Patch a stored resource snippet (3.255.0-3.258.0)

From 3.257.0, `pulumi do <pkg> <resource> patch <name>` supports stateful mode and overlays the supplied inputs onto the existing snippet.

### Run `pulumi do` outside a project (3.255.0-3.258.0)

From 3.257.0, `pulumi do` outside a Pulumi project falls back to a project and stack that the CLI creates under `PULUMI_HOME`.

### Retrying failed stateful snippet deletion (cli-changelog-part-001)

From 3.259.0, a failed `pulumi do` deletion preserves the stored snippet so the deletion can be retried.

### Targeting stored snippets (3.249.0-3.254.0)

From 3.251.0, use `TargetSnippets` in engine deployment options to select stored snippets by UUID.

### Validation before storing snippets (3.254.0)

The engine rejects invalid PCL snippets before writing them to stack state.

### Promoting stored snippets and protecting retained resources (cli-changelog-part-001; 2026-09-pulumi-pulumi-release-notes)

From 3.260.0, use `pulumi state promote` to turn stateful snippets into Pulumi program code.

From 3.263.0, `pulumi state promote` protects retained resources against deletion during an update before their generated definitions are added to the program.

## Neo terminal and editor sessions

### Neo terminal sessions (3.229.0-3.248.0)

From 3.241.0, `pulumi neo` runs without the experimental flag, with `--approval-mode` and `--permission-mode` to configure the session. Use `--print` or `-p` from 3.242.0 to send one prompt and print the final response to stdout, and `--disable-integrations` from 3.247.0 to run without integration credentials.

### Neo editor sessions and failure investigation (3.249.0-3.254.0)

Use `pulumi neo --debug-update` or `--debug-preview` from 3.251.0 to investigate a failed operation. From 3.254.0, `pulumi neo acp` serves an Agent Client Protocol session over stdio with read-only and plan modes in the session config, and `pulumi neo resume` restores chat history.

### Neo connection handling (3.254.0)

`pulumi neo` retries transient event-stream and message-send failures. Quiet sessions stay connected when the event stream receives only keep-alive heartbeats.

### Neo input shortcuts (3.254.0)

In `pulumi neo`, `Ctrl+C` clears typed text. `Ctrl+A` and `Ctrl+E` move to the beginning and end of the line.
