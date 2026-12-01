# CLI, Automation, and Output

## Initialization, caches, and dependency locks

### Machine-readable initialization events

*Terraform — `terraform-1.9.0`.*

Run `terraform init -json` to get machine-readable initialization output for automation.

*Terraform — `terraform-1.15.0`.*

From 1.15.0 through 1.15.7, `terraform init -json` uses separate `initializing_provider_plugin_from_config_message` and `initializing_provider_plugin_from_state_message` events. Version 1.15.8 restores `initializing_provider_plugin_message` and moves module installation back after backend initialization.

*Terraform — `terraform-1.15.0-update-2`.*

In Terraform 1.15.0, `terraform init -json` emits all backend configuration messages as JSON.

### Provider locking with the global plugin cache

*Terraform — `terraform-1.8.0`.*

Run `terraform providers lock -enable-plugin-cache` to let the lock command use the global provider plugin cache when one is configured.

### Concurrent global provider cache

*OpenTofu — `opentofu-1.10.0`.*

Multiple `tofu init` processes can share `TF_PLUGIN_CACHE_DIR` on a filesystem that supports file locking. OpenTofu 1.10.5 fixes unexpected lock contention and valid `.terraform.lock.hcl` files are still recommended for projects sharing the cache.

### Provider lock file migration

*OpenTofu — `opentofu-1.10.0`.*

During `tofu init`, lock entries for providers rebuilt and republished by OpenTofu can supply the selected version when OpenTofu resolves the corresponding provider on `registry.opentofu.org`. OpenTofu 1.10.2 fixes workflow errors for configurations that explicitly keep `registry.terraform.io` in provider addresses.

### Archive checksums for unsigned provider packages

*OpenTofu — `opentofu-1.10.0`.*

When a provider source supplies a ZIP archive without signed official checksums, OpenTofu records its locally verified `zh:` archive checksum alongside the `h1:` contents checksum in the dependency lock file.

### Cross-platform provider checksums and upgrade backfill

*OpenTofu — `opentofu-1.12.0`.*

When installing directly from the OpenTofu Registry, `tofu init` now records official `zh:` and `h1:` checksums for all published platforms in `.terraform.lock.hcl`. Use `tofu providers lock` to obtain official hashes from origin registries when initialization uses an alternative installation source.

*OpenTofu — `opentofu-whats-new-current`.*

The first `tofu init` after upgrading to OpenTofu 1.12 can backfill official `h1:` checksums for providers already tracked in `.terraform.lock.hcl`. Each added `h1:` hash describes the same provider package as a previously recorded `zh:` hash.

### Provider development overrides during initialization

*Terraform — `terraform-1.15.0`.*

`terraform init` skips provider dependencies listed in `dev_overrides` and still installs the other dependencies. This lets a configuration use a local provider build alongside normally installed providers.

*Terraform — `terraform-1.16.0`.*

`terraform init` now preserves the existing `.terraform.lock.hcl` entries for providers configured with `dev_overrides`.

### Unmanaged providers during initialization

*Terraform — `terraform-1.16.0`.*

`terraform init` now warns when unmanaged providers are in use and may affect provider installation.

## Plans, state, workspaces, and configuration as data

### Applyability and completeness in plan JSON

*Terraform — `terraform-1.8.0`.*

In `terraform show -json` output for a plan, `applyable` indicates whether automation should offer to apply it. `complete` indicates whether applying the plan is expected to reach the desired state. If `complete` is present and false, plan and apply again to continue toward convergence.

### Removed resources in plan JSON

*Terraform — `terraform-1.15.0-update-2`.*

Starting in Terraform 1.15.6, the `planned_values` in `terraform show -json` omit resources that a `removed` block will drop from state.

### Variables in local saved plans

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

In Terraform 1.17.0, `terraform show` reads input variable values from the local saved plan it displays.

### JSON for a resource's state

*Terraform — `terraform-1.16.0`.*

Run `terraform state show -json ADDRESS` to read the selected resource's state as JSON.

### State rendering failures

*Terraform — `terraform-1.15.0-update-2`.*

Starting in Terraform 1.15.0, `terraform state show ADDRESS` exits with status `1` when it fails to render the selected resource's state.

### Explicit state and plan display

*OpenTofu — `opentofu-1.10.0`.*

Use `tofu show -state` to display state or `tofu show -plan=tfplan` to display a saved plan.

### JSON workspace listings

*Terraform — `terraform-1.16.0`.*

Run `terraform workspace list -json` to list workspaces in machine-readable form.

### Saved plans and workspace selection

*Terraform — `terraform-1.15.0-update-2`.*

Terraform 1.15.0 reports an explicit error if you apply a saved plan in a different workspace from the one where it was created.

### Invalid workspace selection

*Terraform — `terraform-1.16.0`.*

Terraform reports an error if an out-of-band change selects an invalid workspace name.

### Installed module inventory

*Terraform — `terraform-1.10.0`.*

Run `terraform modules -json` to list the modules installed in the working directory and see whether the current configuration references each module.

### Configuration inspection as JSON

*OpenTofu — `opentofu-1.11.0`.*

Run `tofu show -json -config` for the whole configuration or `tofu show -json -module=./modules/network` for a single module, without creating a plan. The configuration JSON includes input-variable type constraints and requiredness.

### Schema version in `terraform version` JSON

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

`terraform version -json` now includes `format_version`. Use this field to identify the JSON output format independently of the Terraform CLI version.

## Plan selection, rendering, and apply inputs

### Proposed changes appear alongside plan errors

*Terraform — `terraform-1.7.0`.*

A plan includes the proposed resource change alongside its error when a failed `postcondition` or a `prevent_destroy` setting rejects the change.

### Large numbers in human-readable plans

*Terraform — `terraform-1.7.0`.*

Starting in 1.7.4, the human-readable plan prints numbers greater than `2^63` without truncating them.

### Indexed diffs for same-length lists

*Terraform — `terraform-1.8.0`.*

When a list keeps the same length, `terraform plan` compares old and new elements by index and shows a separate diff for each changed element.

### Unknown blocks in plan output

*Terraform — `terraform-1.9.0`.*

Terraform 1.9.0 shows blocks that are entirely unknown in the human-readable plan. Terraform 1.9.6 also shows the full changes within unknown nested blocks.

### Resource-prefixed plan targets

*Terraform — `terraform-1.9.0`.*

`terraform plan -target=resource.terraform_data.example` now accepts the optional `resource.` prefix in the target address.

### Excluding objects from a plan

*OpenTofu — `opentofu-1.9.0`.*

`tofu plan -exclude=kubernetes_manifest.crds` skips the selected resource and everything that depends on it. The option can select objects declared in configuration or tracked in state.

### File-based plan selection

*OpenTofu — `opentofu-1.10.0`.*

Use `tofu plan -target-file=targets.txt` or `tofu plan -exclude-file=exclusions.txt` to reuse lists of resource instance addresses. Put one address, such as `aws_s3_bucket.logs`, on each line.

### Alpha-only deferred actions

*Terraform — `terraform-1.13.0`.*

`terraform plan -allow-deferral` is available only in alpha CLI builds. It allows `count` and `for_each` to remain unknown during planning in `module`, `resource`, and `data` blocks.

### Refresh only resources with proposed changes

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

`terraform plan -minimal-refresh` refreshes only resources with proposed changes. Drift in resources outside those changes can go undetected in that plan.

```sh
terraform plan -minimal-refresh
```

### Apply-time variable inputs

*Terraform — `terraform-1.10.0`.*

Terraform 1.10.1 fixes parsing complex `TF_VAR_*` values during apply. Terraform 1.10.2 fixes spurious change reports for values from auto-loaded `.tfvars` files that were overridden during planning.

### Apply-time environment variable overrides

*Terraform — `terraform-1.11.0`.*

When a `TF_VAR_*` environment variable attempts to change an input already recorded in a saved plan, `terraform apply` warns and uses the planned value.

### Sensitive inputs in apply diagnostics

*Terraform — `terraform-1.13.0`.*

Terraform 1.13.2 redacts sensitive input values in diagnostics about values that changed between plan and apply.

## Output modes, diagnostics, and formatting

### CLI output modes

*OpenTofu — `opentofu-1.7.0`.*

Use `tofu init -json` or `tofu get -json` for machine-readable output. Use `tofu plan -concise` to omit state refresh messages from the plan output.

### Concise apply output

*OpenTofu — `opentofu-1.10.0`.*

`tofu apply -concise` suppresses progress messages and keeps the final results in the output.

### Diagnostic consolidation

*OpenTofu — `opentofu-1.9.0`.*

Set `-consolidate-warnings=false` or `-consolidate-errors=false` on commands that accept these flags to show diagnostics individually.

### Unmasked sensitive output

*OpenTofu — `opentofu-1.9.0`.*

Use `tofu plan -show-sensitive` or `tofu apply -show-sensitive` to print sensitive values unmasked in command output.

### Simultaneous human and JSON output

*OpenTofu — `opentofu-1.12.0`.*

Use `-json-into=FILENAME` on commands with JSON output to write the same data as `-json` to a separate destination while keeping human-readable output on stdout. For streaming JSON commands, a named pipe or `/dev/fd/N` lets a consumer read events during execution.

```sh
tofu plan -json-into=plan-events.json
```

### Empty arguments in `TF_CLI_ARGS`

*OpenTofu — `opentofu-1.11.0`.*

An empty quoted token such as `""` in `TF_CLI_ARGS` or a command-specific variant now reaches the command as a zero-length argument.

### Variable errors and command exit status

*Terraform — `terraform-1.15.0-update-2`.*

Starting in Terraform 1.15.6, `terraform plan`, `terraform query`, and `terraform refresh` return a failure exit status for variable-related errors.

### Formatting mock data, query files, and write failures

*Terraform — `terraform-1.7.0`.*

Starting in 1.7.2, `terraform fmt` includes `.tfmock.hcl` mock data files.

*Terraform — `terraform-1.15.0`.*

`terraform fmt` now formats `.tfquery.hcl` files.

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

In Terraform 1.17.1, `terraform fmt` preserves the original file contents if writing the formatted file fails.

## Console evaluation and dependency graphs

### Multiline console input

*Terraform — `terraform-1.9.0`.*

Interactive `terraform console` accepts multiline expressions, such as an object literal entered across several lines.

### Console line continuation

*OpenTofu — `opentofu-1.9.0`.*

In `tofu console`, newlines inside matching delimiters continue an expression. To continue outside delimiters, end the line with a backslash.

```text
2 + \
  3
```

### Console evaluation in a module

*Terraform — `terraform-1.16.0`.*

Run `terraform console -scope=module.network` to evaluate expressions inside the child module. Add an instance key to the address to select a specific instance, as in `terraform console -scope='module.network["prod"]'`.

### Console state locking

*OpenTofu — `opentofu-1.12.0`.*

Use `tofu console -lock=false` to skip acquiring a state lock or `tofu console -lock-timeout=30s` to retry acquisition for up to 30 seconds.

### Dependency graph selection and Mermaid output

*Terraform — `terraform-1.7.0`.*

`terraform graph` now shows relationships between resources by default. Use `terraform graph -type=plan` for the fuller graph that approximates the dependencies used during planning.

*Terraform — `terraform-1.16.0`.*

Run `terraform graph -format=mermaid` to render the dependency graph in Mermaid format.

## Infrastructure queries and policy evaluation

### Query existing infrastructure

*Terraform — `terraform-1.14.0`.*

Define `list` blocks in `*.tfquery.hcl` to filter existing infrastructure. `terraform query` displays matches and can generate configuration for importing them, while `terraform validate -query` checks query files offline.

```sh
terraform validate -query
terraform query
```

### Query warnings in cloud sessions

*Terraform — `terraform-1.14.0`.*

Starting in 1.14.4, warnings from `terraform query` appear in the cloud backend session.

### Generated configuration from cloud queries

*Terraform — `terraform-1.15.0-update-2`.*

Starting in Terraform 1.15.3, the cloud backend forwards the configuration-generation request from `terraform query -generate-config-out=generated.tf`.

### Sensitive attributes in query JSON

*Terraform — `terraform-1.15.0`.*

The `list_start` JSON event identifies which attribute paths are marked sensitive.

### Policy evaluation for query results

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

In alpha CLI builds, `terraform query -policies` accepts one or more policy set directory paths and evaluates those policies against resources discovered by `list` blocks.

```sh
terraform query -policies=./policies
```

### Stable policy CLI

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

In Terraform 1.17.0, `terraform plan`, `terraform apply`, and `terraform query` accept `-policies` in standard builds without `-allow-experimental-features`.

```sh
terraform plan -policies=./policies
```

### Query policy result statuses

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

Terraform 1.17.0 reports `Unknown` and `N/A` policy results in query output, which is available in human-readable and JSON formats.

### Query policy path validation

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

Starting in Terraform 1.17.0, `terraform query` rejects non-directory `-policies` paths before invoking the policy engine.

### Policy evaluation during destroy plans

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

Terraform 1.17.1 evaluates module policies on every destroy plan.

## Initialization tracing and login diagnostics

### Initialization traces

*OpenTofu — `opentofu-1.10.0`.*

OpenTofu 1.10 can send experimental `tofu init` traces to an OpenTelemetry collector configured through the environment.

### Token lifetime warning after login

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

`terraform login` warns after a successful login when the user is subject to an organization's token lifetime (TTL) policy.
