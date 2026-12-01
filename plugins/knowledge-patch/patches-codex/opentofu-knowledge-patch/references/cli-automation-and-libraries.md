# CLI, Automation, and Libraries

## Handle CLI settings and compatibility

### HTTP user agent override removed

Batch attribution: `1.12.0`.

Remove `OPENTOFU_USER_AGENT` from automation that previously used it to override the default HTTP User-Agent.

### Empty arguments in `TF_CLI_ARGS`

Batch attribution: `1.11.0`.

`TF_CLI_ARGS` and its subcommand variants now pass an empty quoted token such as `''` as a zero-length argument. Remove the token if the intent is to omit the argument.

### XDG base directories

Batch attribution: `1.7.0`.

OpenTofu recognizes the XDG Base Directory Specification when locating per-user files.

### Windows CLI configuration precedence

Batch attribution: `1.11.0`.

On Windows, `tofu.rc` takes precedence over `terraform.rc` when both files are present.

### Browser selection on Unix

Batch attribution: `1.12.0`.

`tofu login` honors `BROWSER` when it names a single command that accepts a URL as its sole argument, as in `BROWSER=firefox tofu login`. Unset it to restore the platform default.

### Terminal echo for sensitive prompts

Batch attribution: `1.11.0-update-2`.

OpenTofu 1.11 looks for `stty` on `PATH` when toggling terminal echo at a sensitive prompt. Include its directory in `PATH` on systems that install it outside `/bin`. [Terminal lookup change](https://github.com/opentofu/opentofu/pull/3182)

### Interrupting backend configuration

Batch attribution: `2026-11-opentofu-opentofu-release-notes`.

OpenTofu 1.13.11 fixes handling of interrupts while the CLI is waiting for input at a backend configuration prompt. [Prompt interrupt fix](https://github.com/opentofu/opentofu/pull/4755)

### Workspace name completion

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

OpenTofu 1.13.2 restores shell completion of existing workspace names for `tofu workspace select` and `tofu workspace delete`. [Completion fix](https://github.com/opentofu/opentofu/pull/4706)

### Version flags

Batch attribution: `2026-11-opentofu-opentofu-release-notes`.

OpenTofu 1.13.8 restores `tofu -v` as an alias for `tofu version` and `tofu --version` after a regression in 1.13.0. [Version flag fix](https://github.com/opentofu/opentofu/pull/4769)

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

On the 1.13 branch, `tofu -chdir=infra -version` prints the binary version starting in 1.13.2. [Combined flag fix](https://github.com/opentofu/opentofu/pull/4707)

## Select and inspect planned operations

### Transitive planning exclusions

Batch attribution: `1.9.0`.

`tofu plan -exclude=kubernetes_manifest.crds` omits the selected object and everything that depends on it. The selection can address objects declared in configuration or tracked in state.

### Planning selectors from files

Batch attribution: `1.10.0`.

Use `tofu plan -target-file=targets.txt` or `tofu plan -exclude-file=exclusions.txt` to reuse resource instance addresses stored in a file. For example, an exclusions file can contain `aws_instance.web["blue"]`.

### Explicit state and plan inspection

Batch attribution: `1.10.0`.

Use `tofu show -state` to inspect current state or `tofu show -plan=run.tfplan` to inspect a saved plan.

### JSON inspection of plans with ephemeral resources

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

On the 1.13 branch, `tofu show -json run.tfplan` works again with ephemeral resources in the configuration starting in 1.13.1. [Plan inspection fix](https://github.com/opentofu/opentofu/pull/4623)

### Configuration JSON without a plan

Batch attribution: `1.11.0`.

Use `tofu show -json -config` to get configuration JSON without creating a plan. The `-module=DIR` option selects a single module directory. The configuration JSON now includes each input variable's type constraint and whether the variable is required.

### Provider function schema

Batch attribution: `1.8.0`.

`tofu providers schema -json` includes provider-defined functions so tooling can discover them alongside resource and data source schemas.

### Generate configuration for import targets

Batch attribution: `1.7.0-update-2`.

Starting in 1.7.4, `tofu plan -generate-config-out=generated.tf` can render JSON strings as `jsonencode(...)` expressions in the generated HCL.

Batch attribution: `1.8.0-update-2`.

Starting in 1.8.4, `tofu plan -generate-config-out=generated.tf` can generate configuration for resources whose sensitive properties previously caused generation to fail.

Batch attribution: `1.10.0-update-2`.

Starting in 1.10.0, `tofu plan -generate-config-out=generated.tf` can generate resource blocks for import targets with nested computed attributes that earlier releases incorrectly treated as required.

### Console state locking

Batch attribution: `1.12.0`.

Use `tofu console -lock-timeout=30s` to wait up to 30 seconds for the state lock. Use `tofu console -lock=false` on 1.12.3 or later to skip locking.

### Multiline console expressions

Batch attribution: `1.9.0`.

In `tofu console`, newlines can appear inside matching brackets, braces, or parentheses. End a line with `\` to continue an expression outside those delimiters.

### Destroy exit status for forgotten resources

Batch attribution: `1.12.0`.

Use `tofu destroy -suppress-forget-errors` when forgetting resources is intentional. The command exits successfully if forgotten resources are the only errors.

### Forgotten resources in CLI summaries

Batch attribution: `1.10.0-update-2`.

The plan and apply summaries count resource instances as forgotten when OpenTofu removes them from state and leaves the remote objects in place.

## Control output, diagnostics, and tracing

### Concise and machine-readable command output

Batch attribution: `1.7.0`.

`tofu plan -concise` suppresses per-resource refresh messages. `tofu init -json` and `tofu get -json` emit machine-readable output.

Batch attribution: `1.10.0`.

Use `tofu apply -concise` to suppress progress messages in automation that needs the final result.

### Simultaneous text and streaming JSON output

Batch attribution: `1.12.0`.

Use `-json-into=run.jsonl` to write machine-readable logs to a file while continuing to emit human-readable output.

Batch attribution: `1.12.0-update-2`.

Commands that stream JSON events accept a named pipe or a special file such as `/dev/fd/N` as the `-json-into` destination. For example, with a reader attached to a named pipe, run `tofu apply -json-into=./events.pipe` to consume events while the apply runs. [Release notes](https://opentofu.org/blog/opentofu-1-12-0/#simultaneous-human-readable-and-machine-readable-output)

### Diagnostic consolidation

Batch attribution: `1.9.0`.

Use `tofu plan -consolidate-warnings=false -consolidate-errors=true` to print warnings individually and consolidate repeated errors. The two switches control diagnostic summarization independently.

### Sensitive values in CLI output

Batch attribution: `1.9.0`.

`tofu plan -show-sensitive` and `tofu apply -show-sensitive` display values that would otherwise be masked in their output.

### Provider-schema deprecation warnings

Batch attribution: `1.12.0`.

References to resource attributes or blocks marked deprecated in the provider schema now emit warnings. The `-deprecation` option controls these diagnostics.

### CLI argument errors

Batch attribution: `1.12.0-update-2`.

Most commands now print usage when argument parsing fails. Some errors that appeared as plain text now appear as standard diagnostics. [CLI diagnostics change](https://github.com/opentofu/opentofu/pull/3941)

### Control characters in terminal diagnostics

Batch attribution: `1.12.0-update-2`.

When stdout or stderr is a terminal, diagnostics replace C0 control characters, including the escape character, with printable characters. [Terminal diagnostics change](https://github.com/opentofu/opentofu/issues/3479)

### Experimental initialization tracing and HTTP attributes

Batch attribution: `1.10.0`.

`tofu init` can send partial OpenTelemetry traces to a collector you configure through environment variables. [Initialization tracing](https://github.com/opentofu/opentofu/pull/2665)

Batch attribution: `1.11.0-update-2`.

OpenTofu 1.11 emits HTTP spans using the OpenTelemetry HTTP semantic conventions v1.27.0. Update attribute names in queries and dashboards that consume those spans. [HTTP convention migration](https://opentelemetry.io/docs/specs/semconv/non-normative/http-migration/)

### HTTP backend trace bodies

Batch attribution: `1.7.0-update-2`.

Starting in 1.7.6, the HTTP backend includes request and response bodies in trace logs. For example, `TF_LOG=TRACE tofu plan` can log the state returned by the backend.

## Use editor, registry, and release tooling

### VS Code extension

Batch attribution: `1.10.0-update-2`.

The official OpenTofu extension was in preview at the 1.10 launch. Install `OpenTofu.vscode-opentofu` for completion and validation. [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=OpenTofu.vscode-opentofu) · [Open VSX Registry](https://open-vsx.org/extension/OpenTofu/vscode-opentofu)

### OpenTofu language server

Batch attribution: `1.10.0-update-2`.

Configure an LSP-compatible editor to use `tofu-ls` for OpenTofu completion, diagnostics, and documentation lookup. [tofu-ls](https://github.com/opentofu/tofu-ls)

### Registry documentation over MCP

Batch attribution: `1.10.0`.

Configure an MCP-compatible client to use `https://mcp.opentofu.org/mcp` to look up OpenTofu Registry provider and module documentation.

Batch attribution: `1.10.0-update-2`.

For a local MCP endpoint for provider and module documentation, run the [OpenTofu Registry MCP server](https://github.com/opentofu/opentofu-mcp-server#opentofu-mcp-server).

### Release mirroring with TofuDL

Batch attribution: `1.8.0`.

The TofuDL Go library downloads releases, verifies signatures, and extracts the binary. Its mirror tool can serve OpenTofu releases to TofuDL-based tools in air-gapped environments.

### Registry metadata in Go

Batch attribution: `1.8.0`.

The experimental `libregistry` Go library gives tools structured access to registry data through the metadata API.

## Use experimental linting and symbol libraries

### Built-in linting experiment

Batch attribution: `2026-09-opentofu-opentofu-release-notes`.

OpenTofu 1.13 includes early experimental support for built-in linting.

### Experimental symbol libraries in modules and saved plans

Batch attribution: `2026-09-opentofu-opentofu-release-notes`.

Symbol libraries are an experimental design for sharing values, functions, and type aliases. The design uses the same source types as modules.

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

Create saved plans that use symbol libraries with 1.13.2 or later. These versions store the libraries in the plan file so they are available when the plan is applied. [Saved-plan fix](https://github.com/opentofu/opentofu/pull/4734)

Batch attribution: `2026-11-opentofu-opentofu-release-notes`.

OpenTofu 1.13.10 enables planning when modules use symbol libraries and fixes a crash when a symbol library is uninitialized. [Module planning fix](https://github.com/opentofu/opentofu/pull/4816) · [Initialization fix](https://github.com/opentofu/opentofu/pull/4861)
