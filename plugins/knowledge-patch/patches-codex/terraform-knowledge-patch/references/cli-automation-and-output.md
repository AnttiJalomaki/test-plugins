# CLI, Automation, and Output

## Initialization and automation events

### Terraform: Machine-readable initialization

Attribution: `terraform-1.9.0`.

Run `terraform init -json` to get machine-readable initialization output for automation.

### OpenTofu: CLI output modes

Attribution: `opentofu-1.7.0`.

Use `tofu init -json` or `tofu get -json` for machine-readable output. Use `tofu plan -concise` to omit state refresh messages from the plan output.

### Terraform: Backend initialization messages in JSON

Attribution: `terraform-1.15.0-update-2`.

In Terraform 1.15.0, `terraform init -json` emits all backend configuration messages as JSON.

### Terraform: Provider initialization events in JSON

Attribution: `terraform-1.15.0`.

From 1.15.0 through 1.15.7, `terraform init -json` uses separate `initializing_provider_plugin_from_config_message` and `initializing_provider_plugin_from_state_message` events. Version 1.15.8 restores `initializing_provider_plugin_message` and moves module installation back after backend initialization.

### OpenTofu: Initialization traces

Attribution: `opentofu-1.10.0`.

OpenTofu 1.10 can send experimental `tofu init` traces to an OpenTelemetry collector configured through the environment.

### OpenTofu: Empty arguments in `TF_CLI_ARGS`

Attribution: `opentofu-1.11.0`.

An empty quoted token such as `""` in `TF_CLI_ARGS` or a command-specific variant now reaches the command as a zero-length argument.

### OpenTofu: HTTP user agent and browser settings

Attribution: `opentofu-1.12.0`.

Remove `OPENTOFU_USER_AGENT` from wrappers that set the HTTP User-Agent because OpenTofu no longer reads it. On Unix, `tofu login` honors `BROWSER` when it names a command that accepts the URL as its sole argument. Unset `BROWSER` to use the platform default.

### Terraform: Token lifetime warning after login

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

Attribution: `terraform-tf-changelog-main-current`.

`terraform login` warns after a successful login when the user is subject to an organization's token lifetime (TTL) policy.

## Plans, targets, and diagnostics

### Terraform: Proposed changes appear alongside plan errors

Attribution: `terraform-1.7.0`.

A plan includes the proposed resource change alongside its error when a failed `postcondition` or a `prevent_destroy` setting rejects the change.

### Terraform: Large numbers in human-readable plans

Attribution: `terraform-1.7.0`.

Starting in 1.7.4, the human-readable plan prints numbers greater than `2^63` without truncating them.

### Terraform: Indexed diffs for same-length lists

Attribution: `terraform-1.8.0`.

When a list keeps the same length, `terraform plan` compares old and new elements by index and shows a separate diff for each changed element.

### Terraform: Unknown blocks in plan output

Attribution: `terraform-1.9.0`.

Terraform 1.9.0 shows blocks that are entirely unknown in the human-readable plan. Terraform 1.9.6 also shows the full changes within unknown nested blocks.

### Terraform: Applyability and completeness in plan JSON

Attribution: `terraform-1.8.0`.

In `terraform show -json` output for a plan, `applyable` indicates whether automation should offer to apply it. `complete` indicates whether applying the plan is expected to reach the desired state. If `complete` is present and false, plan and apply again to continue toward convergence.

### Terraform: Removed resources in plan JSON

Attribution: `terraform-1.15.0-update-2`.

Starting in Terraform 1.15.6, the `planned_values` in `terraform show -json` omit resources that a `removed` block will drop from state.

### Terraform: Resource-prefixed plan targets

Attribution: `terraform-1.9.0`.

`terraform plan -target=resource.terraform_data.example` now accepts the optional `resource.` prefix in the target address.

### OpenTofu: Excluding objects from a plan

Attribution: `opentofu-1.9.0`.

`tofu plan -exclude=kubernetes_manifest.crds` skips the selected resource and everything that depends on it. The option can select objects declared in configuration or tracked in state.

### OpenTofu: File-based plan selection

Attribution: `opentofu-1.10.0`.

Use `tofu plan -target-file=targets.txt` or `tofu plan -exclude-file=exclusions.txt` to reuse lists of resource instance addresses. Put one address, such as `aws_s3_bucket.logs`, on each line.

### OpenTofu: Concise apply output

Attribution: `opentofu-1.10.0`.

`tofu apply -concise` suppresses progress messages and keeps the final results in the output.

### OpenTofu: Diagnostic consolidation

Attribution: `opentofu-1.9.0`.

Set `-consolidate-warnings=false` or `-consolidate-errors=false` on commands that accept these flags to show diagnostics individually.

### OpenTofu: Unmasked sensitive output

Attribution: `opentofu-1.9.0`.

Use `tofu plan -show-sensitive` or `tofu apply -show-sensitive` to print sensitive values unmasked in command output.

### Terraform: Variable errors and command exit status

Attribution: `terraform-1.15.0-update-2`.

Starting in Terraform 1.15.6, `terraform plan`, `terraform query`, and `terraform refresh` return a failure exit status for variable-related errors.

### Terraform: Container CPU limits

Attribution: `terraform-1.14.0`.

Terraform 1.14 may run fewer operations in parallel inside a container, depending on the container's CPU bandwidth limit.

### Terraform: Alpha-only deferred actions

Attribution: `terraform-1.13.0`.

`terraform plan -allow-deferral` is available only in alpha CLI builds. It allows `count` and `for_each` to remain unknown during planning in `module`, `resource`, and `data` blocks.

### Terraform: Refresh only resources with proposed changes

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

Attribution: `terraform-tf-changelog-main-current`.

`terraform plan -minimal-refresh` refreshes only resources with proposed changes. Drift in resources outside those changes can go undetected in that plan.

```sh
terraform plan -minimal-refresh
```

## Resource discovery and policies

### Terraform: Query existing infrastructure

Attribution: `terraform-1.14.0`.

Define `list` blocks in `*.tfquery.hcl` to filter existing infrastructure. `terraform query` displays matches and can generate configuration for importing them, while `terraform validate -query` checks query files offline.

```sh
terraform validate -query
terraform query
```

### Terraform: Generated configuration from cloud queries

Attribution: `terraform-1.15.0-update-2`.

Starting in Terraform 1.15.3, the cloud backend forwards the configuration-generation request from `terraform query -generate-config-out=generated.tf`.

### Terraform: Query warnings in cloud sessions

Attribution: `terraform-1.14.0`.

Starting in 1.14.4, warnings from `terraform query` appear in the cloud backend session.

### Terraform: Sensitive attributes in query JSON

Attribution: `terraform-1.15.0`.

The `list_start` JSON event identifies which attribute paths are marked sensitive.

### Terraform: Policy evaluation for query results

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

Attribution: `terraform-tf-changelog-main-current`.

In alpha CLI builds, `terraform query -policies` accepts one or more policy set directory paths and evaluates those policies against resources discovered by `list` blocks.

```sh
terraform query -policies=./policies
```

### Terraform: Stable policy CLI

Attribution: `2026-10-hashicorp-terraform-release-notes`.

In Terraform 1.17.0, `terraform plan`, `terraform apply`, and `terraform query` accept `-policies` in standard builds without `-allow-experimental-features`.

```sh
terraform plan -policies=./policies
```

### Terraform: Query policy result statuses

Attribution: `2026-10-hashicorp-terraform-release-notes`.

Terraform 1.17.0 reports `Unknown` and `N/A` policy results in query output, which is available in human-readable and JSON formats.

### Terraform: Query policy path validation

Attribution: `2026-10-hashicorp-terraform-release-notes`.

Starting in Terraform 1.17.0, `terraform query` rejects non-directory `-policies` paths before invoking the policy engine.

### Terraform: Policy evaluation during destroy plans

Attribution: `2026-10-hashicorp-terraform-release-notes`.

Terraform 1.17.1 evaluates module policies on every destroy plan.

## State, configuration, modules, and workspace output

### Terraform: Installed module inventory

Attribution: `terraform-1.10.0`.

Run `terraform modules -json` to list the modules installed in the working directory and see whether the current configuration references each module.

### OpenTofu: Explicit state and plan display

Attribution: `opentofu-1.10.0`.

Use `tofu show -state` to display state or `tofu show -plan=tfplan` to display a saved plan.

### OpenTofu: Configuration inspection as JSON

Attribution: `opentofu-1.11.0`.

Run `tofu show -json -config` for the whole configuration or `tofu show -json -module=./modules/network` for a single module, without creating a plan. The configuration JSON includes input-variable type constraints and requiredness.

### Terraform: JSON for a resource's state

Attribution: `terraform-1.16.0`.

Run `terraform state show -json ADDRESS` to read the selected resource's state as JSON.

### Terraform: State rendering failures

Attribution: `terraform-1.15.0-update-2`.

Starting in Terraform 1.15.0, `terraform state show ADDRESS` exits with status `1` when it fails to render the selected resource's state.

### Terraform: JSON workspace listings

Attribution: `terraform-1.16.0`.

Run `terraform workspace list -json` to list workspaces in machine-readable form.

### Terraform: Invalid workspace selection

Attribution: `terraform-1.16.0`.

Terraform reports an error if an out-of-band change selects an invalid workspace name.

### OpenTofu: Simultaneous human and JSON output

Attribution: `opentofu-1.12.0`.

Use `-json-into=FILENAME` on commands with JSON output to write the same data as `-json` to a separate destination while keeping human-readable output on stdout. For streaming JSON commands, a named pipe or `/dev/fd/N` lets a consumer read events during execution.

```sh
tofu plan -json-into=plan-events.json
```

### Terraform: Schema version in `terraform version` JSON

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

Attribution: `terraform-tf-changelog-main-current`.

`terraform version -json` now includes `format_version`. Use this field to identify the JSON output format independently of the Terraform CLI version.

### Terraform: Variables in local saved plans

Attribution: `2026-10-hashicorp-terraform-release-notes`.

In Terraform 1.17.0, `terraform show` reads input variable values from the local saved plan it displays.

## Graphs, interactive expressions, and formatting

### Terraform: Resource-only graphs by default

Attribution: `terraform-1.7.0`.

`terraform graph` now shows relationships between resources by default. Use `terraform graph -type=plan` for the fuller graph that approximates the dependencies used during planning.

### Terraform: Mermaid dependency graphs

Attribution: `terraform-1.16.0`.

Run `terraform graph -format=mermaid` to render the dependency graph in Mermaid format.

### Terraform: Multiline console input

Attribution: `terraform-1.9.0`.

Interactive `terraform console` accepts multiline expressions, such as an object literal entered across several lines.

### OpenTofu: Console line continuation

Attribution: `opentofu-1.9.0`.

In `tofu console`, newlines inside matching delimiters continue an expression. To continue outside delimiters, end the line with a backslash.

```text
2 + \
  3
```

### Terraform: Console evaluation in a module

Attribution: `terraform-1.16.0`.

Run `terraform console -scope=module.network` to evaluate expressions inside the child module. Add an instance key to the address to select a specific instance, as in `terraform console -scope='module.network["prod"]'`.

### OpenTofu: Console state locking

Attribution: `opentofu-1.12.0`.

Use `tofu console -lock=false` to skip acquiring a state lock or `tofu console -lock-timeout=30s` to retry acquisition for up to 30 seconds.

### Terraform: Formatting mock data files

Attribution: `terraform-1.7.0`.

Starting in 1.7.2, `terraform fmt` includes `.tfmock.hcl` mock data files.

### Terraform: Formatting query files

Attribution: `terraform-1.15.0`.

`terraform fmt` now formats `.tfquery.hcl` files.

### Terraform: File preservation on formatting errors

Attribution: `2026-10-hashicorp-terraform-release-notes`.

In Terraform 1.17.1, `terraform fmt` preserves the original file contents if writing the formatted file fails.
