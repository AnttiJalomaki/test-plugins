# Deployment, governance, and Azure CLI

Attribution labels identify source sections. Product versions stated in the guidance determine its applicability.

## ARM deployments and deployment stacks

### ARM resource creation response errors

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.76.0 fixes the `the content for this response was already consumed` error that could occur while `az deployment` was creating a resource.

### Bicep discovery during CI deployments

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.72.0 fixes a Bicep discovery failure that could block `az deployment` in CI environments.

### Bicep installation messages in deployment output

*Attribution: `2.84.0`.*

`az deployment` no longer includes the Bicep installation message in its command output when it installs Bicep.

### Cross-tenant ARM deployments

*Attribution: `azure-cli-release-notes-part-004`.*

The legacy `az group deployment create` command gains `--aux-subs` for cross-tenant references in 2.0.78 and `--aux-tenants` in 2.2.0. Use the latter to identify the auxiliary tenant directly, for example `--aux-tenants "$tenant_id"`.

### Custom CA bundles for CLI requests

*Attribution: `microsoft-azure-2.89.1-azure-cli-release-notes-part-005`.*

Starting in 2.0.6, set `REQUESTS_CA_BUNDLE` to the CA bundle file when CLI requests need to trust a custom certificate authority.

```sh
REQUESTS_CA_BUNDLE="$ca_bundle" az group list
```

### Databricks workspace force deletion

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az group delete` accepts `--force-deletion-types Microsoft.Databricks/workspaces` to force deletion of Databricks workspaces in the group.

### Deployment creation with what-if

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.27.0, `az deployment group`, `sub`, `mg`, and `tenant` `create` accept `--what-if` to preview without deploying. Pair `--confirm-with-what-if` with `--proceed-if-no-change` to skip the confirmation prompt when the preview reports zero changes.

```sh
az deployment group create --resource-group "$resource_group" --template-file main.bicep \
  --confirm-with-what-if --proceed-if-no-change
```

### Deployment stack behavior for managed management groups

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

In 2.61.0, the `create` and `delete` commands under `az stack group`, `az stack sub`, and `az stack mg` can configure what happens to management groups when the stack stops managing them.

### Deployment stack correlation IDs

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, the response from `az stack group create`, `az stack sub create`, or `az stack mg create` includes the create operation's correlation ID on the returned stack.

### Deployment stack deletion flags

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.61.0, the `create` and `delete` commands under `az stack group`, `az stack sub`, and `az stack mg` replace `--delete-all`, `--delete-resources`, and `--delete-resource-groups` with `--action-on-unmanage` (`--aou`). Set the action explicitly when migrating deletion scripts.

### Deployment stack handling of resources that cannot be deleted

*Attribution: `2.84.0`.*

Use `--resources-without-delete-support` on `create`, `validate`, or `delete` under `az stack group`, `az stack sub`, or `az stack mg` to control what happens to resources that cannot be deleted when the stack stops managing them.

### Deployment stack preflight validation

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az stack group`, `az stack sub`, and `az stack mg` gain a `validate` command for preflight checks. Stack creation or update at resource group and subscription scope also runs validation before applying changes.

### Deployment stack resource list errors

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.61.0, use `--bypass-stack-out-of-sync-error` (`--bse`) on `az stack group`, `az stack sub`, or `az stack mg` `create` and `delete` to bypass errors about an out-of-sync stack resource list.

### Deployment stack validation level

*Attribution: `2.84.0`.*

Set `--validation-level` on `create` or `validate` under `az stack group`, `az stack sub`, or `az stack mg` to select the validation level for the stack deployment.

### Deployment stack what-if

*Attribution: `2.89.0`.*

Preview deployment stack changes with `az stack-whatif group`, `az stack-whatif sub`, or `az stack-whatif mg` at resource group, subscription, or management group scope, respectively.

### Deployment stack what-if output

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.92.0, `az stack-whatif` renders resource properties for both planned creates and planned deletes.

### Deployment validation level at every scope

*Attribution: `2.76.0`.*

Pass `--validation-level` to deployment `create`, `validate`, or `what-if` at resource group, subscription, management group, or tenant scope.

### Deployment what-if diagnostics

*Attribution: `2.75.0`.*

Pretty-printed `az deployment what-if` results now show potential changes, warnings, and diagnostic messages.

### Extended JSON and ARM parameter prompts

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.3.0, ARM deployment creation and validation parse extended JSON templates with comments and multiline content by default. In 2.4.0, scoped validation also accepts comments in parameter files, and `--no-prompt` suppresses interactive prompts for missing template parameters during creation or validation.

```sh
az deployment group validate --resource-group "$rg" --template-file main.json \
  --parameters @parameters.json --no-prompt
```

### Inline overrides for Bicep parameter files

*Attribution: `azure-cli-release-notes-part-001`.*

Starting in 2.61.0, pass a `.bicepparam` file and inline values in the same `--parameters` argument.

```sh
az deployment group create -g "$resource_group" --parameters main.bicepparam name="$name"
```

### Managed application resource types

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.18, `az managedapp` switches resource types from `appliances` to `applications` and from `applianceDefinitions` to `applicationDefinitions`. Update type names in resource IDs and generic resource calls that target managed applications or their definitions.

### Management group deployment stack scope

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.54.0, `az stack mg create` defaults the underlying deployment to the stack's management group. Supply `--deployment-scope` explicitly for deployments that relied on the previous current-subscription default.

### Management group deployment stack validation

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az stack mg create` automatically validates the management group deployment stack before creating it.

### Nullable Bicep deployment parameters

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, `az deployment` treats nullable Bicep parameters as optional. You can omit their values from deployment arguments.

### Partial deployment template export

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.28, `az group deployment export` can display a partial template along with errors when export fails. A template in the output can therefore be incomplete.

### Resource group deployment parameter inputs

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az group deployment create` accepts inline `KEY=VALUE` deployment parameters and again recognizes parameter files passed with `@<file>`.

```sh
az group deployment create -g "$resource_group" --template-file template.json   --parameters @parameters.json
```

### Resource group deployment validation errors

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

In 2.78.0, `az deployment group create` surfaces the template validation error message that earlier versions could hide.

### Resource group name arguments

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.19, `az group` commands accept `--resource-group` and `-g` as aliases for the resource group name.

```sh
az group show --resource-group "$resource_group"
```

### Resource group template export format

*Attribution: `2.76.0`.*

Pass `--export-format` to `az group export` to select the format of the exported template.

### Template spec subscription selection

*Attribution: `2.77.0`.*

When an `az ts` operation takes a template spec resource ID, it uses the subscription encoded in that ID.

### UI definitions and templates for managed applications

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.18, `az managedapp definition create` accepts a UI definition and a deployment template directly.

## ARM resource management

### ARM response body from resource show

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.22, `az resource show` accepts `--include-response-body` to request the response body from ARM.

### Automatic resource provider registration

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.6, the CLI can automatically register a resource provider when a command fails because the provider is unregistered. The identity running the command needs permission to register the provider for automatic registration to succeed.

### Entra applications created by registration

*Attribution: `arm-api-versions-and-registration`.*

Provider registration adds an application for that provider to the subscription's Entra tenant, typically through the Windows Azure Service Management API. Register only the namespaces you need to avoid adding unnecessary applications.

### Generic resource API version selection

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.11.0, `az resource` supports `--latest-include-preview` to include preview API versions when selecting the latest API version.

### Incremental resource tags

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.4.0, `az resource tag` accepts `--is-incremental` to add or update the supplied tags while retaining other tags on the resource.

### Provider operation API version

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

In 2.0.30, `az provider operation list` and `az provider operation show` make `--api-version` optional.

### Provider-qualified types for resource locks

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Version 2.0.12 fixes parsing a provider namespace and resource type together in `az lock --resource-type`. For example, use `--resource-type Microsoft.Compute/virtualMachines` to identify a VM resource type.

### Region-by-region provider registration

*Attribution: `arm-api-versions-and-registration`.*

Registration completes separately in each supported region, so automation can attempt resource creation in its target region while the provider still reports `Registering`. Run the registration command again when you need to deploy to a region added after the previous registration.

```sh
az provider register --namespace Microsoft.Batch
```

### Resource IDs on generic resources, managed applications, and SQL

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.12 adds `--ids` support to `az resource` and `az managedapp`. Version 2.0.27 adds it to `az sql`.

```sh
az resource show --ids "$resource_id"
```

### Resource listing for a missing group

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.6, `az resource list` fails when the specified resource group does not exist. Handle that error separately from a successful listing of an empty group.

### Resource provider namespace casing in lock deletion

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

Starting in 2.72.0, `az lock delete` validates `--namespace` case-insensitively. Scripts can pass a resource provider namespace without normalizing its case.

### Resource provisioning state in table output

*Attribution: `2.79.0`.*

`az resource list --output table` includes the `provisioningState` field.

### Template registration and implicit dependencies

*Attribution: `arm-api-versions-and-registration`.*

ARM template and Bicep deployments automatically register providers for resource types declared in the template. Manually register any still-unregistered providers for supporting resources omitted from the template, such as monitoring or security resources.

## App Configuration

### App Configuration anonymous access

*Attribution: `2.83.0`.*

App Configuration CLI commands accept `--auth-mode anonymous` to make requests without credentials.

### App Configuration bulk request correlation

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, App Configuration bulk import, export, and restore operations carry a correlation request ID for tracing requests.

### App Configuration data-plane proxy settings

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.67.0, `az appconfig create` and `az appconfig update` accept `--arm-auth-mode` and `--enable-arm-private-network-access` for the store's ARM data-plane proxy.

### App Configuration data-plane retries

*Attribution: `2.89.0`.*

`az appconfig` improves retries for transient network failures and HTTP 429 throttling on data-plane requests.

### App Configuration Developer SKU

*Attribution: `2.72.0`.*

`az appconfig create` and `az appconfig update` support the Developer SKU.

### App Configuration dry runs

*Attribution: `2.75.0`.*

Use `--dry-run` with `az appconfig kv import`, `export`, or `restore` to preview the operation.

### App Configuration export key escaping

*Attribution: `2.78.0`.*

`az appconfig kv export` escapes keys only when exporting to a properties file.

### App Configuration feature flag percentile allocation

*Attribution: `2.70.0`.*

`az appconfig kv import` can now import feature flags that contain a percentile allocation property.

### App Configuration feature flag requirement types

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

In 2.74.0, `az appconfig feature set` corrects its handling of `--requirement-type`. The same release fixes requirement type handling for feature flags imported with `az appconfig kv import`.

### App Configuration feature flag schema

*Attribution: `2.69.0`.*

`az appconfig kv import` and `export` support the Feature Management schema, as do `az appconfig feature show` and `list`. For backward compatibility when exporting to a file, use the `AZURE_APPCONFIG_FM_COMPATIBILE` environment variable.

### App Configuration feature flag tags

*Attribution: `2.76.0`.*

`az appconfig feature list`, `delete`, and `set` support filtering feature flags by tags.

### App Configuration feature flag telemetry

*Attribution: `2.85.0`.*

`az appconfig feature set` can enable telemetry for an individual feature flag.

### App Configuration import from a ConfigMap

*Attribution: `2.77.0`.*

`az appconfig kv import` can import key-values from an AKS ConfigMap.

### App Configuration KVSet files

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.30.0, select `--profile appconfig/kvset` on `az appconfig kv import` or `export` to transfer files in the KVSet format.

```sh
az appconfig kv export --name "$store" --destination file --path settings.json \
  --format json --profile appconfig/kvset
```

### App Configuration network security perimeters

*Attribution: `2.87.0`.*

`az appconfig create` and `az appconfig update` support Network Security Perimeter configuration. The CLI exposes the `az appconfig network-security-perimeter-configuration` command group for perimeter configurations.

### App Configuration Premium SKU

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.65.0 adds support for the Premium SKU to `az appconfig`.

### App Configuration reference exports

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-001`.*

The `--export-as-reference` option on `az appconfig kv export` becomes generally available in 2.59.0.

### App Configuration revision retention

*Attribution: `2.76.0`.*

`az appconfig create` and `az appconfig update` can set how long the store retains key-value revisions.

### App Configuration snapshot references

*Attribution: `2.87.0`.*

Use `az appconfig kv set-snapshot-reference` to store a snapshot reference as a key-value. `az appconfig kv list` supports listing the key-values from a snapshot reference.

### App Configuration snapshot transfers

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.52.0, `az appconfig kv export` gained `--snapshot` and `az appconfig kv import` gained `--src-snapshot`. Starting in 2.54.0, snapshot transfers restrict `--skip-features` and `--skip-keyvault`, and snapshot exports to App Service have additional validation.

### App Configuration soft delete

*Attribution: `azure-cli-release-notes-part-003`.*

In 2.35.0, `az appconfig create` adds `--retention-days` and `--enable-purge-protection`. Use `az appconfig list-deleted`, `show-deleted`, `recover`, or `purge` to work with stores still in the soft-delete period.

### App Configuration tag filtering

*Attribution: `2.75.0`.*

Filter key-values by tags during import, export, listing, deletion, and restore under `az appconfig kv`. Tag filters also apply to `az appconfig revision list`.

### App Configuration timestamp offsets

*Attribution: `2.69.0`.*

The date/time arguments on `az appconfig kv restore`, `show`, and `list`, and on `az appconfig revision list`, accept explicit time zone offsets.

```sh
az appconfig kv list --name "$store" --datetime '2025-02-11T09:30:00+02:00'
```

### Application Insights link for App Configuration

*Attribution: `2.85.0`.*

`az appconfig create` and `az appconfig update` can link an Application Insights resource to the store.

### JSON comments in App Configuration

*Attribution: `2.78.0`.*

`az appconfig kv set` and `az appconfig kv import` accept JSON with comments.

## Azure CLI core, configuration, and output

### AAZ cross-tenant resource ID arguments

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.70.0 adds cross-tenant controls to `AAZResourceIdArgFormat` for CLI extensions that define resource ID arguments.

### AAZ shorthand for arbitrary values

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

In 2.70.0, AAZ arguments of type `Any` accept full-value shorthand syntax. Use this type when an argument needs to accept arbitrary value types.

### Azure CLI output line endings

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.92.0 adds the `core.output_newline` configuration setting and defaults to LF when run from WSL or Git Bash on Windows.

### Azure Linux 2.0 packaging

*Attribution: `2.75.0`.*

Azure CLI packages drop support for Azure Linux (Mariner) 2.0.

### Azure Linux 3 RPMs

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Azure CLI RPM packages for Azure Linux 3 are available starting in 2.64.0.

### Azure Linux and Ubuntu packages

*Attribution: `azure-cli-release-notes-part-001`.*

Azure CLI 2.90.0 bases its container images and RPMs on Azure Linux 4.0 and adds Ubuntu 26.04 support.

### Azure Stack profiles removed

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.73.0 removes the `2020-09-01-hybrid`, `2019-03-01-hybrid`, `2018-03-01-hybrid`, and `2017-03-09-profile` API profiles. Check Azure Stack automation that selects one of these profiles before upgrading.

### Built-in Bleu cloud

*Attribution: `2.85.0`.*

The CLI recognizes Bleu as a built-in cloud.

### Change Safety arguments

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.77.0 introduces the global `--acquire-policy-token` and `--change-reference` arguments for Change Safety. Starting in 2.85.0, these arguments are available without setting `core.enable_policy_token`.

### CLI container images and Python support

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.63.0 drops the Alpine-based Docker image. The `latest` and `2.64.0` tags use CBL-Mariner 2.0 at the 2.64.0 release, and `latest` and `2.65.0` switch to Azure Linux 3.0 at the 2.65.0 release. Version 2.65.0 also drops Debian 10 support, and 2.67.0 drops Python 3.8 support.

### Client request IDs per invocation

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-005`.*

Starting in Azure CLI 2.0.12, each command execution refreshes the client request ID. Use the ID from the specific invocation when correlating repeated runs with service logs.

### Cloud metadata API version format

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.12, the cloud metadata endpoint API version uses the `YYYY-MM-DD` format.

### Cloud profile selection and endpoint validation

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.12 adds profile selection to `az cloud set`. Version 2.0.21 validates required endpoints for `az cloud register` and `az cloud update`, and 2.0.25 allows a profile-only change without supplying endpoints.

### Custom cloud endpoint discovery

*Attribution: `2.73.0`.*

`az cloud register` and `az cloud update` can discover data-plane endpoints from `--endpoint-resource-manager`. Discovery stops returning the `gallery` endpoint.

### Custom cloud endpoint settings

*Attribution: `2.75.0`.*

`az cloud register` and `az cloud update` accept `--endpoint-microsoft-graph-resource-id` to configure the Microsoft Graph resource ID. Pass `--skip-endpoint-discovery` to turn off automatic endpoint discovery.

### Custom cloud management endpoint fallback

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.6, the CLI uses the Resource Manager endpoint as the management endpoint when the latter is absent from the cloud configuration. In 2.0.12, subscription clients also use the Resource Manager endpoint of the currently selected cloud.

### Custom cloud registration from an ARM endpoint

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az cloud register` can register a cloud with just its Resource Manager URL as the endpoint. The gallery endpoint is optional.

```sh
az cloud register --name "$cloud" --endpoint-resource-manager "$arm_endpoint"
```

### Defaults for optional arguments

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.6, configured CLI defaults can populate optional arguments that are omitted from a command.

### Extension discovery

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.22, `az extension` replaces the removed `az component` commands. Starting in 2.0.30, `az extension list-available` returns a simplified result by default, so use `az extension list-available --show-details` when scripts need the full records.

### Extension package sources

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.27, `az extension add` and `az extension update` expose pip's proxy and additional index settings. For example, use `az extension add --name "$extension" --pip-proxy "$proxy" --pip-extra-index-urls "$index_url"`.

### jq in the CLI container image

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

The Azure Linux CLI container image includes `jq` starting in 2.65.0. Scripts using that image can use `jq` to process CLI JSON output.

### Linux package support

*Attribution: `2.73.0`.*

Ubuntu 20.04 support was dropped. CLI packages for RHEL and CentOS Stream use Python 3.12.

### Preview extension selection

*Attribution: `azure-cli-release-notes-part-001`.*

From 2.67.0, `az extension add`, `az extension update`, and `az upgrade` default `--allow-preview` to `false` when a stable extension release exists. Use `az extension add --name "$extension" --allow-preview true` to opt in explicitly, or set `extension.dynamic_install_allow_preview` through `az config set` to control preview eligibility for dynamic installation.

### Python 3.12 support

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

Azure CLI supports running on Python 3.12 starting in 2.64.0.

### Python 3.13 support

*Attribution: `2.77.0`.*

The CLI supports Python 3.13. Builds with an embedded interpreter use Python 3.13.7.

### Python 3.14 support

*Attribution: `2.88.0`.*

The CLI supports Python 3.14. Distributions with embedded Python now bundle 3.14.5.

### Python 3.9 support removed

*Attribution: `2.80.0`.*

Upgrade Python before installing CLI 2.80.0 in a Python 3.9 environment.

### Python package installation

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.68, use the consolidated `azure-cli` package for pip installations in place of the individual CLI command-module packages. Azure CLI 2.1.0 drops Python 2.7 support, and 2.3.0 drops Python 3.5 support.

### Reporting configured defaults

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.26, the CLI reports use of a configured default at info level. Use `--verbose` to see which defaults were applied.

### REST response fields

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.32.0, `az rest` drops the `resourceGroup` and `x509ThumbprintHex` response transformations. Query the fields returned by the underlying API when migrating scripts.

### RHEL 10 and CentOS Stream 10 packages

*Attribution: `2.76.0`.*

Azure CLI packages support RHEL 10 and CentOS Stream 10.

### Sovereign cloud configuration

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.92.0 recognizes Germany's sovereign cloud in `az cloud set --name AzureDelosCloud`. The output of `az cloud show --name AzureBleuCloud` includes `synapseAnalyticsResourceId`.

### System-wide CLI extensions

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.6.0, `az extension add --name "$extension" --system` installs the extension in the system extension path. The CLI added support for loading extensions from that path in 2.3.0.

### Ubuntu 18.04 package support

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.61.0 drops support for Ubuntu 18.04. Upgrade the OS on hosts that need CLI packages from this release or later.

### Ubuntu 24.04 packages

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

Azure CLI packages support Ubuntu 24.04 starting in 2.61.0.

## Bicep language, modules, and CLI

### ARM template language version

*Attribution: `bicep-cli`.*

Using user-defined types or functions, compile-time imports, or experimental features automatically enables ARM template language version 2.0 when building a Bicep file.

### Bicep on ARM64

*Attribution: `2.71.0`.*

`az bicep install` and `az bicep upgrade` select the ARM64 binary on `aarch64` machines.

### Bicep option renames in Azure CLI

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.60.0, replace `--newline` with `--newline-kind` on `az bicep format` and `--documentationUri` with `--documentation-uri` on `az bicep publish`.

### Bicep parameter file conversion

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.52.0, use `az bicep build-params --file main.bicepparam` to generate JSON and `az bicep decompile-params --file parameters.json` to convert JSON back to `.bicepparam`. On `az bicep generate-params`, use `--output-format bicepparam` for Bicep syntax and `--include-params` to choose between all parameters and only those without defaults.

### Bicep parameter generation output during installation

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az bicep generate-params` keeps Bicep installation messages out of stdout. A first run that installs Bicep can still produce clean parameter output on stdout.

### Bicep snapshot and run commands

*Attribution: `2.88.0`.*

The CLI exposes the Bicep `snapshot` and `run` operations through `az bicep snapshot` and `az bicep run`.

### Bicep snapshot validation output

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

Starting in 2.90.0, `az bicep snapshot` displays the detected changes when validation fails. The failure output shows what drifted from the saved snapshot.

### Bicep version checks with a local binary

*Attribution: `2.71.0`.*

Deployment, deployment stack, and Bicep commands honor disabled version checks when configured to use the Bicep binary from `PATH`.

```sh
az config set bicep.use_binary_from_path=true bicep.check_version=false
```

### Constraints on output values

*Attribution: `bicep-outputs`.*

`@minValue()` and `@maxValue()` set inclusive bounds on `int` outputs. `@minLength()` and `@maxLength()` set inclusive bounds on the number of characters in `string` outputs or items in `array` outputs.

```bicep
@minValue(1)
@maxValue(12)
output month int = 3

@minLength(1)
@maxLength(5)
output regions array = ['eastus']
```

### Generated module deployment names

*Attribution: `bicep-modules`.*

Concurrent deployments that reuse a nested deployment name at the same scope can read the wrong module outputs. Omit the module's `name` to generate a unique deployment name, and enable the `no-module-name` linter rule to flag explicit names.

```bicep
module worker './worker.bicep' = {}
```

### Inheritance in Bicep parameter files

*Attribution: `bicep-extendable-parameters`.*

Bicep CLI 0.44.1 and later let a `.bicepparam` file reuse parameter assignments from a single parent via `extends`. For a multi-level chain, use `using none` in the root and every intermediate file, and bind the leaf to the deployment template with `using './main.bicep'`.

A derived assignment replaces the entire inherited value, and the final assignments take precedence over template defaults. With `extends`, use `base.<parameter>` in expressions or variables. To keep inherited object properties or array elements, spread the parent value with `...`. Spread each nested object you want to merge, and place property overrides after the spread.

Inheritance carries parameter assignments only. Variables, user-defined types, and imported functions stay local to the file that declares or imports them. Use an import to call a user-defined function in a parameter file.

```bicep
// main.bicep
param location string
param app object
param regions array
param fullName string
```

```bicep
// defaults.bicepparam
using none

param location = 'westus'
param app = {
  name: 'demo'
  tags: {
    owner: 'platform'
    environment: 'dev'
  }
}
param regions = ['westus']
```

```bicep
// prod-defaults.bicepparam
using none
extends './defaults.bicepparam'

param app = {
  ...base.app
  tags: {
    ...base.app.tags
    environment: 'prod'
  }
}
param regions = [...base.regions, 'eastus']
```

```bicep
// prod.bicepparam
using './main.bicep'
extends './prod-defaults.bicepparam'

var appName = base.app.name
param fullName = '${appName}-api'
```

### Installing a pinned Bicep version

*Attribution: `2.81.0`.*

`az bicep install` honors an explicit `--version` even when `bicep.use_binary_from_path` is enabled.

```sh
az bicep install --version "$bicep_version"
```

### Interactive and scripted expression evaluation

*Attribution: `bicep-cli`.*

From Bicep CLI v0.42.1, `bicep console` evaluates expressions interactively or from stdin and supports multiline input, variables, and user-defined types and functions. Use expressions that can evaluate without deployment context, and give `load*()` paths relative to the console's working directory.

```sh
printf '%s\n' "length(['a', 'b', 'c'])" | bicep console
```

### Local deployment snapshots

*Attribution: `bicep-cli`.*

From Bicep CLI v0.41.2, `bicep snapshot --mode overwrite` evaluates a `.bicepparam` file locally and writes a normalized `.snapshot.json` baseline with module boundaries flattened, and `--mode validate` diffs the current evaluation against that baseline. For templates that use deployment context, pass the same values in both modes using `--subscription-id`, `--resource-group`, `--location`, `--tenant-id`, or `--management-group` as needed.

```sh
bicep snapshot --mode overwrite main.bicepparam --resource-group demo-rg
bicep snapshot --mode validate main.bicepparam --resource-group demo-rg
```

### Object key ordering

*Attribution: `bicep-outputs`.*

Deployment parameter and output objects have no guaranteed key order. Bicep's `items()` returns object entries sorted alphabetically by key.

### Output metadata precedence

*Attribution: `bicep-outputs`.*

Use `@metadata()` to attach custom properties to an output. A dedicated decorator takes precedence over a conflicting metadata property, so `@description()` overrides the `description` field in `@metadata()`.

### Overwriting decompiled Bicep parameter files

*Attribution: `2.84.0`.*

Pass `--force` to overwrite existing output when decompiling a JSON parameter file.

```sh
az bicep decompile-params --file main.parameters.json --force
```

### Programmatic access through JSON-RPC

*Attribution: `bicep-cli`.*

`bicep jsonrpc` starts the CLI with a JSON-RPC interface for tools that work with Bicep files.

### Public module retirement

*Attribution: `bicep-language-and-cli`.*

The public registry has retired modules outside Azure Verified Modules. Migrate retired references to their Azure Verified Modules equivalents under `br/public:avm/`, such as `br/public:avm/res/storage/storage-account:0.18.0`.

### Publishing Bicep module source

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

The `--with-source` option on `az bicep publish` becomes generally available in 2.66.0. Use it to include the Bicep source with a published registry module.

```sh
az bicep publish --file storage.bicep \
  --target br:exampleregistry.azurecr.io/bicep/modules/storage:v1 --with-source
```

### Registry hostname restrictions

*Attribution: `bicep-language-and-cli`.*

Starting in Bicep CLI 0.43.1, custom module registry hostnames fail reference validation and restore with `BCP446`. Update the reference or alias to an allowed hostname (`*.azurecr.io`, `*.azurecr.cn`, `*.azurecr.us`, `mcr.microsoft.com`, `mcr.azure.cn`, or `ghcr.io`) and rerun `bicep restore`.

### Registry module cache

*Attribution: `bicep-cli`.*

`build` and `lint` automatically restore missing registry modules and reuse cached copies. Use `--no-restore` with a prepopulated cache and `restore --force` when you need to fetch an updated copy of a cached tag.

```sh
bicep restore main.bicep --force
bicep build --no-restore main.bicep
```

### Registry module publishing

*Attribution: `bicep-cli`.*

Pass a full registry reference to `bicep publish --target` and use `--documentationUri` (`-d`) to attach a documentation link. Publish updates under a new tag to preserve the version used by existing consumers.

```sh
bicep publish storage.bicep --target br:exampleregistry.azurecr.io/bicep/modules/storage:v1 \
  --documentationUri https://www.contoso.com/exampleregistry.html
```

### Reusing a name for an output

*Attribution: `bicep-language-and-cli`.*

An output may share its name with a parameter, variable, module, or resource, so a template can pass a value through under the same name.

```bicep
param environmentName string
output environmentName string = environmentName
```

### Sealed object outputs

*Attribution: `bicep-outputs`.*

Apply `@sealed()` to an object output with a user-defined type to make `BCP089` an error when a property name appears to be misspelled.

```bicep
type Endpoint = {
  host: string
}

@sealed()
output endpoint Endpoint = {
  host: 'api.example.com'
}
```

### Secure outputs

*Attribution: `bicep-language-and-cli`.*

From Bicep 0.35.1, `@secure()` on a `string` or `object` output keeps its value out of logs, deployment history, the portal, and CLI output, while a parent template can consume it through the module's `outputs` property. To return a sensitive array or number, wrap it in a secure object or serialize it to a secure string.

```bicep
@secure()
param token string

@secure()
output credentials object = {
  tokens: [token]
}
```

### Tagged union outputs

*Attribution: `bicep-outputs`.*

Output declarations accept type expressions, including unions of object types. Apply `@discriminator()` to select the union member by the value of its tag property.

```bicep
type NumberResult = {
  kind: 'number'
  value: int
}

type TextResult = {
  kind: 'text'
  value: string
}

@discriminator('kind')
output result NumberResult | TextResult = {
  kind: 'number'
  value: 42
}
```

### Template path when decompiling parameters

*Attribution: `bicep-cli`.*

Pass `--bicep-file` to set the generated `using` declaration to a template path relative to the resulting `.bicepparam` file.

```sh
bicep decompile-params azuredeploy.parameters.json --bicep-file ./dir/main.bicep
```

### Updating a generated parameters file

*Attribution: `bicep-language-and-cli`.*

`bicep generate-params` updates an existing parameters file at the output path. Use `--outfile` to select the file explicitly.

```sh
bicep generate-params main.bicep --outfile main.parameters.json
```

### User-assigned identity on a module

*Attribution: `bicep-language-and-cli`.*

Bicep 0.36.1 added syntax to assign a user-assigned managed identity to a module. Deployment support for the identity is still pending in the backend.

```bicep
param identityId string

module worker './worker.bicep' = {
  name: 'workerDeploy'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${identityId}': {}
    }
  }
}
```

## Consumption and reservations

### Consumption meter details in command output

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az consumption usage list` and `az consumption pricesheet show` preserve `meterDetails.totalIncludedQuantity` when meter details are included.

### Consumption short options

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.31, use the long forms `--reservation-order-id` and `--reservation-id` on reservation commands, `--grain` on `az consumption reservation summary`, and `--include-meter-details` on `az consumption pricesheet`. The release removes the short aliases for these options.

### Consumption usage null values

*Attribution: `2.75.0`.*

`az consumption usage list` returns JSON `null` for missing values previously represented by the string `"None"`.

### Marketplace consumption queries

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.31 adds the `az consumption marketplace` command group for querying Marketplace usage.

### Reservation consumption commands

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.31, replace `az consumption reservations summaries` with `az consumption reservation summary` and `az consumption reservations details` with `az consumption reservation detail`.

## Monitoring and diagnostics

### Activity log alert scope

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.54.0, `az monitor activity-log alert create` defaults `--scope` to the subscription ID. Pass the resource group ID explicitly for alerts that previously relied on the narrower default.

### Azure Monitor metric queries

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.30, `az monitor metrics list` supports a space-separated metric list and adds `--namespace`, `--top`, and `--orderby`. Its `list-definitions` sibling also accepts `--namespace`.

```sh
az monitor metrics list --resource "$resource_id" --namespace "$namespace" \
  --metric "$first_metric" "$second_metric"
```

### Azure Monitor workspace trace routing

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, the preview `az monitor trace-association` command group can route distributed traces from an Application Insights component, resource group, or subscription to an Azure Monitor workspace. The preview `az monitor account trace-container` group manages the workspace's trace container.

### Classic alert target and defaults

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az monitor alert create` accepts either a name or resource ID for its target and makes the location optional. If the description is omitted, the command derives it from the supplied condition.

### Classic Monitor alert incident commands

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.12, replace `az monitor alert-rule-incidents list` with `az monitor alert list-incidents` and `az monitor alert-rule-incidents show` with `az monitor alert show-incident`.

### Classic Monitor alert syntax

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az monitor alert` replaces `az monitor alert-rules`. For `az monitor alert create`, remove `--alert-rule-resource-name`, use the optional `--enabled` in place of `--is-enabled`, and express conditions and actions with command arguments because those subcommands no longer accept JSON.

### Diagnostic settings output

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.41.0, `az monitor diagnostic-settings list` returns a top-level array. Change queries such as `value[].name` to `[].name`.

### Grafana dashboards in Azure Monitor

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.82.0, the `az monitor dashboard` command group supports Grafana dashboards.

### Log Analytics data export tables

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.18.0, `az monitor log-analytics workspace data-export` requires `--tables`. Replace `--export-all-tables` with an explicit table list.

### Log Analytics workspace failover

*Attribution: `2.73.0`.*

Use `az monitor log-analytics workspace failover` to activate workspace failover and `az monitor log-analytics workspace failback` to deactivate it.

### Log Analytics workspace SKU updates

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-001`.*

Starting in 2.60.0, use `--sku-name` on `az monitor log-analytics workspace update` to change an existing workspace's SKU.

```sh
az monitor log-analytics workspace update -g "$resource_group" \
  --workspace-name "$workspace" --sku-name "$sku"
```

### Monitor action group receivers and identities

*Attribution: `2.74.0`.*

Under `az monitor action-group`, use `--incident-receivers` to configure incident receivers. Use `--mi-user-assigned` or `--mi-system-assigned` to configure the action group's managed identities.

### Monitor autoscale command group

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.29, `az monitor autoscale` supersedes `az monitor autoscale-settings`. Manage profiles and rules through the `profile` and `rule` subgroups of `az monitor autoscale`.

### Monitor metric definition listing

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-005`.*

In 2.0.12, metric definition listing moves to `az monitor metrics list-definitions`. The metric commands in this release accept resource names or IDs.

```sh
az monitor metrics list-definitions --resource "$resource_id"
```

### Named diagnostic settings

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.25, a resource can have multiple diagnostic settings, so `az monitor diagnostic-settings create` requires `--name`. Use `az monitor diagnostic-settings categories` to discover the resource's supported categories.

### Resource-specific diagnostic tables

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.7.0, pass `--export-to-resource-specific true` to `az monitor diagnostic-settings create` to select resource-specific tables for the Log Analytics destination.

### Reusing diagnostic settings from command output

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-005`.*

Version 2.0.6 fixes `az monitor diagnostic-settings create` so it accepts the log and metric settings returned by `az monitor diagnostic-settings show`. Scripts that copy a diagnostic setting can pass those values to `--logs` and `--metrics`.

## Policy, security, and governance

### Azure Policy definition metadata

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.31, `az policy definition create` and `update` accept `--metadata`. The update command also gains `--set`, `--add`, and `--remove` for editing the definition.

```sh
az policy definition update --name "$definition" --metadata '{"category":"Storage"}'
```

### Built-in policies and initiatives in policy assignments

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Version 2.0.20 fixes `az policy assignment create` for built-in policy definitions and policy set definitions, also called initiatives.

### Data boundary administration

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.66.0 adds `az data-boundary show` to look up the boundary at a specified scope, `az data-boundary show-tenant` to look it up at tenant scope, and `az data-boundary create` to assign a tenant to a data boundary.

### Defender for APIs connections

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, use `az security api-collection` to manage connections between Azure API Management APIs and Defender for APIs.

### Defender for Cloud configuration arguments

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az security contact create` deprecates `--alerts-admins` and `--email`, and `az security setting update` deprecates `--enabled`.

### Multicloud Defender security connectors

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, use `az security security-connector` to manage connections for cloud security posture management and workload protection across cloud providers.

### Policy parameter definitions and assignment values

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.17, `az policy definition create` and `update` accept parameter definitions, and `az policy assignment create` accepts the values for those parameters. Pass the JSON inline or supply a file.

## Retirement discovery and Advisor

### Advisor configuration and refresh

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.29, replace `az advisor configuration get` and `set` with `list` and `update`, respectively. Use `az advisor recommendation list --refresh` to replace the removed `az advisor recommendation generate` command.

### AKS networking retirements

*Attribution: `advisor-service-retirements`.*

The Advisor list gives September 30, 2026 for Network Policy Manager on Windows and September 30, 2028 for Network Policy Manager on Linux. It lists NGINX ingress in the application routing add-on for November 30, 2026 and kubenet for March 31, 2028.

### AKS node OS retirements

*Attribution: `advisor-service-retirements`.*

Advisor lists Windows Server 2022 support on AKS for March 15, 2027 and Ubuntu 22.04 support for June 30, 2027.

### App Service and Functions runtime retirements

*Attribution: `advisor-service-retirements`.*

App Service PHP 8.2 is listed for December 31, 2026, and Python on Windows for App Service and Functions is listed for March 30, 2027. Docker Compose in App Service is listed for March 31, 2027, Durable Functions support for Netherite for March 31, 2028, and Functions Linux Consumption hosting for September 30, 2028.

### Azure Disk Encryption and Managed HSM

*Attribution: `advisor-service-retirements`.*

Advisor lists September 15, 2028 for Azure Disk Encryption on VMs and scale sets, including the Batch entry, and for support for Managed HSM Platform 1 keys.

### Azure Maps REST API retirements

*Attribution: `advisor-service-retirements`.*

Advisor lists the Data Registry `2023-06-01` and Spatial V1 and `2022-08-01` APIs for September 30, 2025, Render V1 for September 17, 2026, and Route v1 and Traffic v1 for March 31, 2028.

### Azure Monitor API and schema retirements

*Attribution: `advisor-service-retirements`.*

The Advisor coverage list dates the Log Analytics HTTP Data Collector API retirement to September 14, 2026, the `ContainerLog` table and `Alerts - GetAlertSummary` API to September 30, 2026, and the Log Analytics Batch API to March 31, 2028. Its coverage snapshot lacks impacted-resource data for those entries, while the Application Insights Single URL Ping Test retirement on September 30, 2026 has resource coverage.

### Container Registry management API and signing retirements

*Attribution: `advisor-service-retirements`.*

The Container Registry GA management API version `2017-01-01` is listed for September 30, 2026 with no impacted-resource data. The registry service lists Docker Content Trust support for retirement on March 31, 2028.

### Cosmos DB for PostgreSQL and Synapse Link

*Attribution: `advisor-service-retirements`.*

Advisor lists Azure Cosmos DB for PostgreSQL and Azure Synapse Link for Azure Cosmos DB for NoSQL for March 31, 2029.

### Impacted resources REST API

*Attribution: `advisor-service-retirements`.*

List recommendations at subscription scope using the distinct `Category` and `SubCategory` filter names. Read the retirement fields from `value[].properties.extendedProperties` and the impacted ARM resource ID from `resourceMetadata` in the same properties object, or add `&$expand=ibiza,details` for guidance and details.

```http
GET https://management.azure.com/subscriptions/<subscription-id>/providers/Microsoft.Advisor/recommendations?api-version=2025-01-01&$filter=Category%20eq%20%27HighAvailability%27%20and%20SubCategory%20eq%20%27ServiceUpgradeAndRetirement%27
```

### Load balancer inbound NAT rules and NSG flow logs

*Attribution: `advisor-service-retirements`.*

Advisor lists September 30, 2027 for Load Balancer inbound NAT rule V1 and NSG flow logs. Both have impacted-resource coverage.

### Redis service deadlines

*Attribution: `advisor-service-retirements`.*

Advisor lists Redis Enterprise for March 31, 2027 and Redis Cache for September 30, 2028.

### Retirement inventory in Resource Graph

*Attribution: `advisor-service-retirements`.*

Query `advisorresources` to inventory impacted resources across the selected subscriptions. Filter out missing and `N/A` feature names for a retirement-only report.

```kusto
advisorresources
| where type == "microsoft.advisor/recommendations"
| where properties.category == "HighAvailability"
| where properties.extendedProperties.recommendationSubCategory == "ServiceUpgradeAndRetirement"
| extend retirementFeatureName = tostring(properties.extendedProperties.retirementFeatureName)
| where isnotempty(retirementFeatureName) and retirementFeatureName != "N/A"
| project retirementFeatureName,
          retirementDate = properties.extendedProperties.retirementDate,
          resourceId = properties.resourceMetadata.resourceId,
          shortDescription = properties.shortDescription.problem
```

### Retirement metadata REST API

*Attribution: `advisor-service-retirements`.*

Use the provider-level metadata list with API version `2025-01-01` to discover recommendation types and read `supportedValues[].sourceProperties.serviceRetirement` for `retirementDate` and `retirementFeatureName`. Add `&$expand=ibiza` for guidance such as `learnMoreLink` and the recommended action, and filter on `recommendationSubCategory` because `recommendationControl` is legacy and planned for deprecation.

```http
GET https://management.azure.com/providers/Microsoft.Advisor/metadata?api-version=2025-01-01&$filter=recommendationCategory%20eq%20%27HighAvailability%27%20and%20recommendationSubCategory%20eq%20%27ServiceUpgradeAndRetirement%27
```

### Retirement recommendation coverage

*Attribution: `advisor-service-retirements`.*

Advisor groups these recommendations under **Reliability → Service Upgrade and Retirement**. Upgrade-only entries have null or `N/A` retirement fields, and the Advisor pane and subscription recommendations list show entries with impacted-resource data, so use recommendation metadata to look for retirement types without resource matches.

### Retirement recommendations outside public cloud

*Attribution: `advisor-service-retirements`.*

Advisor retirement channels cover Azure public cloud. For sovereign or national partner clouds, use the [Azure Retirement Impact Analyzer](https://github.com/microsoft/azure-retirement-impact-analyzer).

### Retirement workbook and health advisories

*Attribution: `advisor-service-retirements`.*

The **Service Retirement** workbook shows dates, impacted resource counts, and migration guidance, with subscription, resource group, and location filters and an export option. Service Health publishes retirement notices as health advisories.

### SQL elastic query and Data Sync

*Attribution: `advisor-service-retirements`.*

The SQL elastic query retirement listed for March 31, 2027 applies to shard map manager mode. SQL Database Data Sync is listed for September 30, 2027 without impacted-resource data in the coverage snapshot.

### Storage account and disk retirements

*Attribution: `advisor-service-retirements`.*

Advisor lists legacy Blob and General-Purpose v1 storage accounts for October 13, 2026 and `AzureDnsZone` storage endpoints for March 31, 2027. The Standard HDD retirement on September 8, 2028 applies to OS disks.
