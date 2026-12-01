# ARM, Bicep, and CLI

## Azure CLI installation, configuration, and output

### AAZ shorthand for arbitrary values

In 2.70.0, AAZ arguments of type `Any` accept full-value shorthand syntax. Use this type when an argument needs to accept arbitrary value types.

### Azure CLI output line endings

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.92.0 adds the `core.output_newline` configuration setting and defaults to LF when run from WSL or Git Bash on Windows.

### Azure Linux 2.0 packaging

*Azure CLI 2.75.0.*

Azure CLI packages drop support for Azure Linux (Mariner) 2.0.

### Azure Linux 3 RPMs

Azure CLI RPM packages for Azure Linux 3 are available starting in 2.64.0.

### Azure Linux and Ubuntu packages

Azure CLI 2.90.0 bases its container images and RPMs on Azure Linux 4.0 and adds Ubuntu 26.04 support.

### Change Safety arguments

Azure CLI 2.77.0 introduces the global `--acquire-policy-token` and `--change-reference` arguments for Change Safety. Starting in 2.85.0, these arguments are available without setting `core.enable_policy_token`.

### CLI command path casing

Azure CLI 2.0.12 makes command paths case-insensitive, so `az VM Show` resolves the same command as `az vm show`.

### CLI container images and Python support

Azure CLI 2.63.0 drops the Alpine-based Docker image. The `latest` and `2.64.0` tags use CBL-Mariner 2.0 at the 2.64.0 release, and `latest` and `2.65.0` switch to Azure Linux 3.0 at the 2.65.0 release. Version 2.65.0 also drops Debian 10 support, and 2.67.0 drops Python 3.8 support.

### Client request IDs per invocation

Starting in Azure CLI 2.0.12, each command execution refreshes the client request ID. Use the ID from the specific invocation when correlating repeated runs with service logs.

### Custom CA bundles for CLI requests

Starting in 2.0.6, set `REQUESTS_CA_BUNDLE` to the CA bundle file when CLI requests need to trust a custom certificate authority.

```sh
REQUESTS_CA_BUNDLE="$ca_bundle" az group list
```

### Defaults for optional arguments

Starting in 2.0.6, configured CLI defaults can populate optional arguments that are omitted from a command.

### Download source for network isolation

Azure CLI 2.83.0 replaces GitHub URLs used for network-isolated requirements with AME Storage URLs.

### Extension discovery

In 2.0.22, `az extension` replaces the removed `az component` commands. Starting in 2.0.30, `az extension list-available` returns a simplified result by default, so use `az extension list-available --show-details` when scripts need the full records.

### Extension package sources

In 2.0.27, `az extension add` and `az extension update` expose pip's proxy and additional index settings. For example, use `az extension add --name "$extension" --pip-proxy "$proxy" --pip-extra-index-urls "$index_url"`.

### jq in the CLI container image

The Azure Linux CLI container image includes `jq` starting in 2.65.0. Scripts using that image can use `jq` to process CLI JSON output.

### Linux package support

*Azure CLI 2.73.0.*

Ubuntu 20.04 support was dropped. CLI packages for RHEL and CentOS Stream use Python 3.12.

### Preview extension selection

From 2.67.0, `az extension add`, `az extension update`, and `az upgrade` default `--allow-preview` to `false` when a stable extension release exists. Use `az extension add --name "$extension" --allow-preview true` to opt in explicitly, or set `extension.dynamic_install_allow_preview` through `az config set` to control preview eligibility for dynamic installation.

### Python 3.12 support

Azure CLI supports running on Python 3.12 starting in 2.64.0.

### Python 3.13 support

*Azure CLI 2.77.0.*

The CLI supports Python 3.13. Builds with an embedded interpreter use Python 3.13.7.

### Python 3.14 support

*Azure CLI 2.88.0.*

The CLI supports Python 3.14. Distributions with embedded Python now bundle 3.14.5.

### Python 3.9 support removed

*Azure CLI 2.80.0.*

Upgrade Python before installing CLI 2.80.0 in a Python 3.9 environment.

### Python package installation

Starting in 2.0.68, use the consolidated `azure-cli` package for pip installations in place of the individual CLI command-module packages. Azure CLI 2.1.0 drops Python 2.7 support, and 2.3.0 drops Python 3.5 support.

### Reporting configured defaults

In 2.0.26, the CLI reports use of a configured default at info level. Use `--verbose` to see which defaults were applied.

### REST response fields

Starting in 2.32.0, `az rest` drops the `resourceGroup` and `x509ThumbprintHex` response transformations. Query the fields returned by the underlying API when migrating scripts.

### RHEL 10 and CentOS Stream 10 packages

*Azure CLI 2.76.0.*

Azure CLI packages support RHEL 10 and CentOS Stream 10.

### System-wide CLI extensions

Starting in 2.6.0, `az extension add --name "$extension" --system` installs the extension in the system extension path. The CLI added support for loading extensions from that path in 2.3.0.

### Ubuntu 18.04 package support

Azure CLI 2.61.0 drops support for Ubuntu 18.04. Upgrade the OS on hosts that need CLI packages from this release or later.

### Ubuntu 24.04 packages

Azure CLI packages support Ubuntu 24.04 starting in 2.61.0.

## Bicep authoring and tooling

### ARM template language version

Using user-defined types or functions, compile-time imports, or experimental features automatically enables ARM template language version 2.0 when building a Bicep file.

### Bicep discovery during CI deployments

Azure CLI 2.72.0 fixes a Bicep discovery failure that could block `az deployment` in CI environments.

### Bicep installation messages in deployment output

*Azure CLI 2.84.0.*

`az deployment` no longer includes the Bicep installation message in its command output when it installs Bicep.

### Bicep on ARM64

*Azure CLI 2.71.0.*

`az bicep install` and `az bicep upgrade` select the ARM64 binary on `aarch64` machines.

### Bicep option renames in Azure CLI

In 2.60.0, replace `--newline` with `--newline-kind` on `az bicep format` and `--documentationUri` with `--documentation-uri` on `az bicep publish`.

### Bicep parameter file conversion

In 2.52.0, use `az bicep build-params --file main.bicepparam` to generate JSON and `az bicep decompile-params --file parameters.json` to convert JSON back to `.bicepparam`. On `az bicep generate-params`, use `--output-format bicepparam` for Bicep syntax and `--include-params` to choose between all parameters and only those without defaults.

### Bicep parameter generation output during installation

Starting in 2.58.0, `az bicep generate-params` keeps Bicep installation messages out of stdout. A first run that installs Bicep can still produce clean parameter output on stdout.

### Bicep snapshot and run commands

*Azure CLI 2.88.0.*

The CLI exposes the Bicep `snapshot` and `run` operations through `az bicep snapshot` and `az bicep run`.

### Bicep snapshot validation output

Starting in 2.90.0, `az bicep snapshot` displays the detected changes when validation fails. The failure output shows what drifted from the saved snapshot.

### Bicep version checks with a local binary

*Azure CLI 2.71.0.*

Deployment, deployment stack, and Bicep commands honor disabled version checks when configured to use the Bicep binary from `PATH`.

```sh
az config set bicep.use_binary_from_path=true bicep.check_version=false
```

### Constraints on output values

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

Concurrent deployments that reuse a nested deployment name at the same scope can read the wrong module outputs. Omit the module's `name` to generate a unique deployment name, and enable the `no-module-name` linter rule to flag explicit names.

```bicep
module worker './worker.bicep' = {}
```

### Inheritance in Bicep parameter files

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

### Inline overrides for Bicep parameter files

Starting in 2.61.0, pass a `.bicepparam` file and inline values in the same `--parameters` argument.

```sh
az deployment group create -g "$resource_group" --parameters main.bicepparam name="$name"
```

### Installing a pinned Bicep version

*Azure CLI 2.81.0.*

`az bicep install` honors an explicit `--version` even when `bicep.use_binary_from_path` is enabled.

```sh
az bicep install --version "$bicep_version"
```

### Interactive and scripted expression evaluation

From Bicep CLI v0.42.1, `bicep console` evaluates expressions interactively or from stdin and supports multiline input, variables, and user-defined types and functions. Use expressions that can evaluate without deployment context, and give `load*()` paths relative to the console's working directory.

```sh
printf '%s\n' "length(['a', 'b', 'c'])" | bicep console
```

### Local deployment snapshots

From Bicep CLI v0.41.2, `bicep snapshot --mode overwrite` evaluates a `.bicepparam` file locally and writes a normalized `.snapshot.json` baseline with module boundaries flattened, and `--mode validate` diffs the current evaluation against that baseline. For templates that use deployment context, pass the same values in both modes using `--subscription-id`, `--resource-group`, `--location`, `--tenant-id`, or `--management-group` as needed.

```sh
bicep snapshot --mode overwrite main.bicepparam --resource-group demo-rg
bicep snapshot --mode validate main.bicepparam --resource-group demo-rg
```

### Nullable Bicep deployment parameters

Starting in 2.59.0, `az deployment` treats nullable Bicep parameters as optional. You can omit their values from deployment arguments.

### Object key ordering

Deployment parameter and output objects have no guaranteed key order. Bicep's `items()` returns object entries sorted alphabetically by key.

### Output metadata precedence

Use `@metadata()` to attach custom properties to an output. A dedicated decorator takes precedence over a conflicting metadata property, so `@description()` overrides the `description` field in `@metadata()`.

### Overwriting decompiled Bicep parameter files

*Azure CLI 2.84.0.*

Pass `--force` to overwrite existing output when decompiling a JSON parameter file.

```sh
az bicep decompile-params --file main.parameters.json --force
```

### Programmatic access through JSON-RPC

`bicep jsonrpc` starts the CLI with a JSON-RPC interface for tools that work with Bicep files.

### Public module retirement

The public registry has retired modules outside Azure Verified Modules. Migrate retired references to their Azure Verified Modules equivalents under `br/public:avm/`, such as `br/public:avm/res/storage/storage-account:0.18.0`.

### Publishing Bicep module source

The `--with-source` option on `az bicep publish` becomes generally available in 2.66.0. Use it to include the Bicep source with a published registry module.

```sh
az bicep publish --file storage.bicep \
  --target br:exampleregistry.azurecr.io/bicep/modules/storage:v1 --with-source
```

### Registry hostname restrictions

Starting in Bicep CLI 0.43.1, custom module registry hostnames fail reference validation and restore with `BCP446`. Update the reference or alias to an allowed hostname (`*.azurecr.io`, `*.azurecr.cn`, `*.azurecr.us`, `mcr.microsoft.com`, `mcr.azure.cn`, or `ghcr.io`) and rerun `bicep restore`.

### Registry module cache

`build` and `lint` automatically restore missing registry modules and reuse cached copies. Use `--no-restore` with a prepopulated cache and `restore --force` when you need to fetch an updated copy of a cached tag.

```sh
bicep restore main.bicep --force
bicep build --no-restore main.bicep
```

### Registry module publishing

Pass a full registry reference to `bicep publish --target` and use `--documentationUri` (`-d`) to attach a documentation link. Publish updates under a new tag to preserve the version used by existing consumers.

```sh
bicep publish storage.bicep --target br:exampleregistry.azurecr.io/bicep/modules/storage:v1 \
  --documentationUri https://www.contoso.com/exampleregistry.html
```

### Reusing a name for an output

An output may share its name with a parameter, variable, module, or resource, so a template can pass a value through under the same name.

```bicep
param environmentName string
output environmentName string = environmentName
```

### Sealed object outputs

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

Pass `--bicep-file` to set the generated `using` declaration to a template path relative to the resulting `.bicepparam` file.

```sh
bicep decompile-params azuredeploy.parameters.json --bicep-file ./dir/main.bicep
```

### Updating a generated parameters file

`bicep generate-params` updates an existing parameters file at the output path. Use `--outfile` to select the file explicitly.

```sh
bicep generate-params main.bicep --outfile main.parameters.json
```

### User-assigned identity on a module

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

## Cloud configuration

### AD FS authority URLs on Azure Stack

Azure CLI 2.0.12 supports signing in to an on-premises AD FS server such as Azure Stack. Version 2.0.19 also handles Azure Stack AD FS authority URLs with a trailing slash.

### Azure Stack profiles removed

Azure CLI 2.73.0 removes the `2020-09-01-hybrid`, `2019-03-01-hybrid`, `2018-03-01-hybrid`, and `2017-03-09-profile` API profiles. Check Azure Stack automation that selects one of these profiles before upgrading.

### Bleu cloud sign-in endpoint

Azure CLI 2.86.0 corrects the Active Directory endpoint used when `az cloud set` selects the built-in Bleu cloud.

### Built-in Bleu cloud

*Azure CLI 2.85.0.*

The CLI recognizes Bleu as a built-in cloud.

### Cloud metadata API version format

Starting in 2.0.12, the cloud metadata endpoint API version uses the `YYYY-MM-DD` format.

### Cloud profile selection and endpoint validation

Azure CLI 2.0.12 adds profile selection to `az cloud set`. Version 2.0.21 validates required endpoints for `az cloud register` and `az cloud update`, and 2.0.25 allows a profile-only change without supplying endpoints.

### Custom cloud endpoint discovery

*Azure CLI 2.73.0.*

`az cloud register` and `az cloud update` can discover data-plane endpoints from `--endpoint-resource-manager`. Discovery stops returning the `gallery` endpoint.

### Custom cloud endpoint settings

*Azure CLI 2.75.0.*

`az cloud register` and `az cloud update` accept `--endpoint-microsoft-graph-resource-id` to configure the Microsoft Graph resource ID. Pass `--skip-endpoint-discovery` to turn off automatic endpoint discovery.

### Custom cloud management endpoint fallback

In 2.0.6, the CLI uses the Resource Manager endpoint as the management endpoint when the latter is absent from the cloud configuration. In 2.0.12, subscription clients also use the Resource Manager endpoint of the currently selected cloud.

### Custom cloud registration from an ARM endpoint

In 2.0.12, `az cloud register` can register a cloud with just its Resource Manager URL as the endpoint. The gallery endpoint is optional.

```sh
az cloud register --name "$cloud" --endpoint-resource-manager "$arm_endpoint"
```

### Sovereign cloud configuration

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.92.0 recognizes Germany's sovereign cloud in `az cloud set --name AzureDelosCloud`. The output of `az cloud show --name AzureBleuCloud` includes `synapseAnalyticsResourceId`.

### US Government Graph endpoint

*Azure CLI 2.76.0.*

The built-in `AZURE_US_GOV_CLOUD` profile sets `active_directory_graph_resource_id` to `https://graph.microsoftazure.us/`.

### US Government sign-in authority

In 2.0.22, the `AZURE_US_GOV_CLOUD` profile switches its sign-in authority to `login.microsoftonline.us`. Use that host when configuring a matching authority outside the CLI.

## Resource providers, deployments, and ARM

### AAZ cross-tenant resource ID arguments

Azure CLI 2.70.0 adds cross-tenant controls to `AAZResourceIdArgFormat` for CLI extensions that define resource ID arguments.

### ARM resource creation response errors

Azure CLI 2.76.0 fixes the `the content for this response was already consumed` error that could occur while `az deployment` was creating a resource.

### ARM response body from resource show

Starting in 2.0.22, `az resource show` accepts `--include-response-body` to request the response body from ARM.

### Automatic resource provider registration

Starting in 2.0.6, the CLI can automatically register a resource provider when a command fails because the provider is unregistered. The identity running the command needs permission to register the provider for automatic registration to succeed.

### Azure Policy definition metadata

In 2.0.31, `az policy definition create` and `update` accept `--metadata`. The update command also gains `--set`, `--add`, and `--remove` for editing the definition.

```sh
az policy definition update --name "$definition" --metadata '{"category":"Storage"}'
```

### Built-in policies and initiatives in policy assignments

Version 2.0.20 fixes `az policy assignment create` for built-in policy definitions and policy set definitions, also called initiatives.

### Cross-tenant ARM deployments

The legacy `az group deployment create` command gains `--aux-subs` for cross-tenant references in 2.0.78 and `--aux-tenants` in 2.2.0. Use the latter to identify the auxiliary tenant directly, for example `--aux-tenants "$tenant_id"`.

### Deployment creation with what-if

Starting in 2.27.0, `az deployment group`, `sub`, `mg`, and `tenant` `create` accept `--what-if` to preview without deploying. Pair `--confirm-with-what-if` with `--proceed-if-no-change` to skip the confirmation prompt when the preview reports zero changes.

```sh
az deployment group create --resource-group "$resource_group" --template-file main.bicep \
  --confirm-with-what-if --proceed-if-no-change
```

### Deployment stack behavior for managed management groups

In 2.61.0, the `create` and `delete` commands under `az stack group`, `az stack sub`, and `az stack mg` can configure what happens to management groups when the stack stops managing them.

### Deployment stack correlation IDs

Starting in 2.61.0, the response from `az stack group create`, `az stack sub create`, or `az stack mg create` includes the create operation's correlation ID on the returned stack.

### Deployment stack deletion flags

In 2.61.0, the `create` and `delete` commands under `az stack group`, `az stack sub`, and `az stack mg` replace `--delete-all`, `--delete-resources`, and `--delete-resource-groups` with `--action-on-unmanage` (`--aou`). Set the action explicitly when migrating deletion scripts.

### Deployment stack handling of resources that cannot be deleted

*Azure CLI 2.84.0.*

Use `--resources-without-delete-support` on `create`, `validate`, or `delete` under `az stack group`, `az stack sub`, or `az stack mg` to control what happens to resources that cannot be deleted when the stack stops managing them.

### Deployment stack preflight validation

In 2.61.0, `az stack group`, `az stack sub`, and `az stack mg` gain a `validate` command for preflight checks. Stack creation or update at resource group and subscription scope also runs validation before applying changes.

### Deployment stack resource list errors

In 2.61.0, use `--bypass-stack-out-of-sync-error` (`--bse`) on `az stack group`, `az stack sub`, or `az stack mg` `create` and `delete` to bypass errors about an out-of-sync stack resource list.

### Deployment stack validation level

*Azure CLI 2.84.0.*

Set `--validation-level` on `create` or `validate` under `az stack group`, `az stack sub`, or `az stack mg` to select the validation level for the stack deployment.

### Deployment stack what-if

*Azure CLI 2.89.0.*

Preview deployment stack changes with `az stack-whatif group`, `az stack-whatif sub`, or `az stack-whatif mg` at resource group, subscription, or management group scope, respectively.

### Deployment stack what-if output

*2026-11-microsoft-azure-release-notes.*

In 2.92.0, `az stack-whatif` renders resource properties for both planned creates and planned deletes.

### Deployment validation level at every scope

*Azure CLI 2.76.0.*

Pass `--validation-level` to deployment `create`, `validate`, or `what-if` at resource group, subscription, management group, or tenant scope.

### Deployment what-if diagnostics

*Azure CLI 2.75.0.*

Pretty-printed `az deployment what-if` results now show potential changes, warnings, and diagnostic messages.

### Entra applications created by registration

Provider registration adds an application for that provider to the subscription's Entra tenant, typically through the Windows Azure Service Management API. Register only the namespaces you need to avoid adding unnecessary applications.

### Exit status for missing resources and failed validation

In 2.0.42, `show` commands begin reporting missing resources with exit status 3, and 2.0.79 fixes `az ad app show` and `az ad sp show` to follow that convention. In 2.0.81, a failed `az group deployment validate` returns a nonzero exit status.

### Extended JSON and ARM parameter prompts

In 2.3.0, ARM deployment creation and validation parse extended JSON templates with comments and multiline content by default. In 2.4.0, scoped validation also accepts comments in parameter files, and `--no-prompt` suppresses interactive prompts for missing template parameters during creation or validation.

```sh
az deployment group validate --resource-group "$rg" --template-file main.json \
  --parameters @parameters.json --no-prompt
```

### Generic resource API version selection

Starting in 2.11.0, `az resource` supports `--latest-include-preview` to include preview API versions when selecting the latest API version.

### Incremental resource tags

Starting in 2.4.0, `az resource tag` accepts `--is-incremental` to add or update the supplied tags while retaining other tags on the resource.

### Managed application resource types

In 2.0.18, `az managedapp` switches resource types from `appliances` to `applications` and from `applianceDefinitions` to `applicationDefinitions`. Update type names in resource IDs and generic resource calls that target managed applications or their definitions.

### Management group deployment stack scope

Starting in 2.54.0, `az stack mg create` defaults the underlying deployment to the stack's management group. Supply `--deployment-scope` explicitly for deployments that relied on the previous current-subscription default.

### Management group deployment stack validation

Starting in 2.62.0, `az stack mg create` automatically validates the management group deployment stack before creating it.

### Partial deployment template export

In 2.0.28, `az group deployment export` can display a partial template along with errors when export fails. A template in the output can therefore be incomplete.

### Piping resource IDs

In 2.0.32, commands taking `--ids` support piped TSV from a producer with `--query`, or JSON from a producer without `--query`. To emit just the IDs of a resource group's VMs, use `az vm list -g "$rg" --query '[].id' -o tsv`.

### Policy parameter definitions and assignment values

Starting in 2.0.17, `az policy definition create` and `update` accept parameter definitions, and `az policy assignment create` accepts the values for those parameters. Pass the JSON inline or supply a file.

### Provider operation API version

In 2.0.30, `az provider operation list` and `az provider operation show` make `--api-version` optional.

### Provider-qualified types for resource locks

Version 2.0.12 fixes parsing a provider namespace and resource type together in `az lock --resource-type`. For example, use `--resource-type Microsoft.Compute/virtualMachines` to identify a VM resource type.

### Querying commands that take resource IDs

In 2.0.32, `--query` works on the same invocation as `--ids`, so scripts can select fields from a resource fetched by ID.

```sh
az vm show --ids "$vm_id" --query name -o tsv
```

### Region-by-region provider registration

Registration completes separately in each supported region, so automation can attempt resource creation in its target region while the provider still reports `Registering`. Run the registration command again when you need to deploy to a region added after the previous registration.

```sh
az provider register --namespace Microsoft.Batch
```

### Resource group deployment parameter inputs

In 2.0.12, `az group deployment create` accepts inline `KEY=VALUE` deployment parameters and again recognizes parameter files passed with `@<file>`.

```sh
az group deployment create -g "$resource_group" --template-file template.json   --parameters @parameters.json
```

### Resource group deployment validation errors

In 2.78.0, `az deployment group create` surfaces the template validation error message that earlier versions could hide.

### Resource group name arguments

Starting in 2.0.19, `az group` commands accept `--resource-group` and `-g` as aliases for the resource group name.

```sh
az group show --resource-group "$resource_group"
```

### Resource group template export format

*Azure CLI 2.76.0.*

Pass `--export-format` to `az group export` to select the format of the exported template.

### Resource ID flags removed from list commands

In 2.0.32, pass the parent resource arguments in place of `--ids` when listing ExpressRoute authorizations or peerings, NIC IP configurations, NSG or route filter rules, route table routes, or Traffic Manager endpoints. The same change applies to `az vm extension list`, `az vm secret list`, `az vm unmanaged-disk list`, and `az vmss nic list`.

### Resource IDs on generic resources, managed applications, and SQL

Azure CLI 2.0.12 adds `--ids` support to `az resource` and `az managedapp`. Version 2.0.27 adds it to `az sql`.

```sh
az resource show --ids "$resource_id"
```

### Resource listing for a missing group

In 2.0.6, `az resource list` fails when the specified resource group does not exist. Handle that error separately from a successful listing of an empty group.

### Resource lock scope and IDs

Azure CLI 2.0.19 adds `az account lock`, `az group lock`, and `az resource lock` for subscription, resource group, and resource scopes. Starting in 2.0.21, `--resource` on resource-level lock commands accepts a resource ID.

### Resource provider namespace casing in lock deletion

Starting in 2.72.0, `az lock delete` validates `--namespace` case-insensitively. Scripts can pass a resource provider namespace without normalizing its case.

### Resource provisioning state in table output

*Azure CLI 2.79.0.*

`az resource list --output table` includes the `provisioningState` field.

### Template registration and implicit dependencies

ARM template and Bicep deployments automatically register providers for resource types declared in the template. Manually register any still-unregistered providers for supporting resources omitted from the template, such as monitoring or security resources.

### Template spec subscription selection

*Azure CLI 2.77.0.*

When an `az ts` operation takes a template spec resource ID, it uses the subscription encoded in that ID.

### UI definitions and templates for managed applications

Starting in 2.0.18, `az managedapp definition create` accepts a UI definition and a deployment template directly.
