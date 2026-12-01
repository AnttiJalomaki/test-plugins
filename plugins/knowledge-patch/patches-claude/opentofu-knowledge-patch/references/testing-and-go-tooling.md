# Testing and Go tooling

## Test inputs, modules, providers, and run labels

### Test-directory variable files and scope (1.7.0; 1.7.0-update-2)

`tofu test` can load `.tfvars` files from the test directory, so test input values can live alongside the test definitions.

Starting in 1.7.4, automatically loaded variable files from the test directory apply only to test runs.

### Test inputs from earlier runs (1.7.0)

A test `run` can pass an earlier run's module output into its own `variables` block. For example, `variables { bucket_name = run.setup.bucket_name }` supplies the `bucket_name` output from the earlier `setup` run.

### Test outputs from resource-free modules (1.7.0-update-2)

Starting in 1.7.1, `tofu test` can read outputs from a module that declares no resources, such as one that computes values from its inputs.

### Test variable references (1.8.0)

A test file's `variables` block can refer to input variables. For example, supply `-var='test_environment=staging'` to `tofu test` and use `variables { environment = var.test_environment }` in the test file.

### Type defaults for test variables (1.8.0)

Starting in 1.8.7, inputs from test files honor defaults declared in variable types. An omitted attribute declared as `optional(string, "dev")` receives `"dev"`.

### Functions in test inputs (1.11.0)

Test variable expressions in `.tftest.hcl` can call functions, such as `lower("STAGING")`.

### Remote modules in tests (1.10.0)

A `run` block in a `.tftest.hcl` file can test a remote module by setting its nested `module` block's source, for example `module { source = "git::https://git.example.com/infra/network.git?ref=v1.2.3" }`.

### Provider configuration from test outputs (1.10.0)

A `provider` block in a `.tftest.hcl` file can use outputs from an earlier test run. For example, a test provider can set `region = run.setup.region` when the `setup` run exports `region`.

### Variable module versions in tests (1.11.0-update-2)

Use 1.11.6 or later if a test file references a module whose `version` depends on an input variable. Earlier 1.11 patches can crash during `tofu init`. [Initialization fix](https://github.com/opentofu/opentofu/issues/3686)

### Test run names (1.8.0)

`tofu test` rejects spaces in `run` block names. Rename a label such as `"create network"` to `"create_network"` and update its references.

### Deprecated outputs in tests (1.10.0-update-2)

Use 1.10.7 or later when running `tofu test` with deprecated outputs. Earlier 1.10 patches could crash.

## Mock providers and targeted overrides

### Provider mocks in tests (1.8.0)

Declare `mock_provider` in a `.tftest.hcl` file to substitute a provider in `tofu test`. Nested `mock_resource` and `mock_data` blocks supply defaults by resource or data source type.

```hcl
mock_provider "random" {
  mock_resource "random_pet" {
    defaults = { id = "test-pet" }
  }
}
```

### Targeted test overrides (1.8.0)

Use `override_resource`, `override_data`, or `override_module` to replace results for a specific address in a test. Resource and data overrides take `values`, and module overrides take `outputs`.

```hcl
override_resource {
  target = random_pet.secondary
  values = { id = "fixed-pet" }
}
```

### Overrides scoped to a mock provider (1.9.0)

In a `.tftest.hcl` file, nest `override_resource` or `override_data` in `mock_provider` to apply the override only when that mock provider handles the target.

```hcl
mock_provider "random" {
  override_resource {
    target = random_pet.primary
    values = { id = "test-pet" }
  }
}
```

### Iterated mock providers (1.11.0)

A `mock_provider` in a `.tftest.hcl` file can use `for_each` to create multiple mock configurations.

```hcl
mock_provider "random" {
  alias    = "scenario"
  for_each = toset(["primary", "secondary"])
}
```

### Mock and override validation (1.8.0)

Starting in 1.8.6, `tofu test` uses looser type checks for mocks and overrides and skips validation of the mock provider definition against the underlying provider's schema.

### Invalid mock and override fields (1.9.0)

`tofu test` now fails on invalid fields in mocks and overrides. Correct fields that earlier releases reported as warnings before running the suite on 1.9.

### Schema checks for test mocks (1.11.0)

Generated mock values follow provider schemas more closely. Correct mock defaults and overrides that older releases accepted despite mismatched schemas.

### Dynamic mock values (1.8.0)

Starting in 1.8.7, automatically generated mock values for dynamic types are `null`. Set an explicit value if the test needs a concrete one.

### Structural attributes in provider mocks (1.8.0-update-2; 1.9.0-update-2)

Use 1.8.10 or later on the 1.8 branch, or 1.9.2 or later on the 1.9 branch, for tests that mock resource types with structural attributes, such as object-valued attributes. Earlier 1.8 releases could mishandle those attributes in tests.

### Mocked resource reads (1.9.0-update-2)

Version 1.9.3 corrects how `tofu test` handles resource reads through mock providers.

### Test overrides in indexed modules (2026-11-opentofu-opentofu-release-notes)

Use OpenTofu 1.13.10 or later on the 1.13 branch when `tofu test` uses `override_resource` to target a resource inside an indexed module instance. [Test override fix](https://github.com/opentofu/opentofu/pull/4859)

## Cleanup and ephemeral resource operations

### Test cleanup order, remaining state, and destroyed outputs (1.7.0; 1.8.0)

`tofu test` cleans up resources in reverse `run` block order.

If `tofu test` fails to clean up resources, it writes a state file you can use to find and remove the remaining resources.

Starting in 1.8.8, `tofu test` clears a destroyed module's outputs between runs. Read the outputs before a run destroys that module.

### Test cleanup with mocked resources (1.11.0-update-2)

Use 1.11.3 or later for `tofu test` cleanup when `mock_provider` is active and `lifecycle.ignore_changes` references a nested block. Use 1.11.6 or later for cleanup of mocked resource types with write-only attributes. [Nested block fix](https://github.com/opentofu/opentofu/issues/3644) · [Write-only attribute fix](https://github.com/opentofu/opentofu/issues/3964)

### Ephemeral resources in refresh-only runs and tests (1.11.0-update-2; 1.12.0-update-2)

Use 1.11.6 or later for `tofu apply -refresh-only` with ephemeral resources. For `tofu test` with ephemeral resources, version 1.11.9 fixes a panic on the 1.11 branch; on the 1.12 branch, use 1.12.2 or later because earlier 1.12 releases can panic. [Refresh-only fix](https://github.com/opentofu/opentofu/issues/3776) · [Test fix](https://github.com/opentofu/opentofu/pull/4253)

## Go libraries, editor integration, and registry documentation

### Release mirroring with TofuDL (1.8.0)

The TofuDL Go library downloads releases, verifies signatures, and extracts the binary. Its mirror tool can serve OpenTofu releases to TofuDL-based tools in air-gapped environments.

### Registry metadata in Go (1.8.0)

The experimental `libregistry` Go library gives tools structured access to registry data through the metadata API.

### VS Code extension (1.10.0-update-2)

The official OpenTofu extension was in preview at the 1.10 launch. Install `OpenTofu.vscode-opentofu` for completion and validation. [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=OpenTofu.vscode-opentofu) · [Open VSX Registry](https://open-vsx.org/extension/OpenTofu/vscode-opentofu)

### OpenTofu language server (1.10.0-update-2)

Configure an LSP-compatible editor to use `tofu-ls` for OpenTofu completion, diagnostics, and documentation lookup. [tofu-ls](https://github.com/opentofu/tofu-ls)

### Registry documentation over hosted or local MCP (1.10.0; 1.10.0-update-2)

Configure an MCP-compatible client to use `https://mcp.opentofu.org/mcp` to look up OpenTofu Registry provider and module documentation.

For a local MCP endpoint for provider and module documentation, run the [OpenTofu Registry MCP server](https://github.com/opentofu/opentofu-mcp-server#opentofu-mcp-server).
