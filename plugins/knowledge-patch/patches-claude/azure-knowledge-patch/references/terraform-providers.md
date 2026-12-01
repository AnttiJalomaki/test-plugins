# Terraform providers

Attribution labels identify source sections. Product versions stated in the guidance determine its applicability.

## AzAPI resource definitions, requests, and state

### AKS workload identity environment variables

*Attribution: `azapi-changelog`.*

With AzAPI 2.x and AKS workload identity, the provider accepts `AZURE_CLIENT_ID` and `AZURE_TENANT_ID` for the client and tenant IDs.

### Azure resource ID functions

*Attribution: `azapi-2.0.0`.*

With Terraform 1.8 or later, use `build_resource_id` for one resource beneath a parent ID, or use a scope-specific function with an ordered list of names for the resource and its ancestors within that scope. `parse_resource_id` takes the resource type first and returns fields including `name`, `parent_id`, `subscription_id`, `resource_group_name`, `resource_group_id`, and `provider_namespace`. Its `parts` map contains ID segments such as `parts["virtualNetworks"]`.

```hcl
locals {
  sub_id = "00000000-0000-0000-0000-000000000000"
  rg_id  = provider::azapi::subscription_resource_id(local.sub_id, "Microsoft.Resources/resourceGroups", ["rg1"])
  vnet   = provider::azapi::build_resource_id(local.rg_id, "Microsoft.Network/virtualNetworks", "vnet1")
  parts  = provider::azapi::parse_resource_id("Microsoft.Network/virtualNetworks", local.vnet)
  subnet = provider::azapi::resource_group_resource_id(local.sub_id, "rg1", "Microsoft.Network/virtualNetworks/subnets", ["vnet1", "subnet1"])
  lock   = provider::azapi::extension_resource_id(local.vnet, "Microsoft.Authorization/locks", ["lock1"])
  mg     = provider::azapi::management_group_resource_id("mg1", "Microsoft.Management/managementGroups", ["mg2"])
  bill   = provider::azapi::tenant_resource_id("Microsoft.Billing/billingAccounts/billingProfiles", ["ba1", "bp1"])
}
```

### Cross-provider state moves

*Attribution: `azapi-provider-2.x`.*

Starting in v2.1, use a Terraform `moved` block to transfer a supported AzureRM resource to a declared `azapi_resource`. The following example uses a storage container with v2.7.

```hcl
moved {
  from = azurerm_storage_container.example
  to   = azapi_resource.example
}
```

### Cross-tenant requests

*Attribution: `azapi-changelog`.*

Starting in v2.9, the provider passes configured `auxiliary_tenant_ids` to the Resource Manager client for cross-tenant authentication.

### Current principal object ID

*Attribution: `azapi-provider-2.x`.*

Starting in v2.1, `azapi_client_config` exposes the configured principal's object ID for use in settings such as role assignments.

```hcl
data "azapi_client_config" "current" {}

output "principal_object_id" {
  value = data.azapi_client_config.current.object_id
}
```

### Custom cloud and identity discovery

*Attribution: `azapi-changelog`.*

In v2.7, set `environment = "custom"` and supply the endpoints explicitly for a custom cloud. To disable instance discovery, set `disable_instance_discovery = true` or `ARM_DISABLE_INSTANCE_DISCOVERY=true`.

### Custom retry policy precedence

*Attribution: `azapi-provider-2.x`.*

Starting in v2.3, a configured `retry` policy overrides the provider's default retry policy.

### Custom User-Agent header

*Attribution: `azapi-changelog`.*

From v2.4, a `User-Agent` header supplied on a resource or data source is appended to the provider's default user agent.

### Data source output setting removed

*Attribution: `azapi-2.0.0`.*

Remove `enable_hcl_output_for_data_source` from the provider block. Data sources always return HCL in `output`, so access its fields directly and remove any surrounding `jsondecode` calls.

### Data-plane imports

*Attribution: `azapi-changelog`.*

Starting in v2.9, bring an existing `azapi_data_plane_resource` under management with `terraform import`.

### Data-plane resource names

*Attribution: `azapi-changelog`.*

Starting in v2.12, you can omit `name` on `azapi_data_plane_resource` when the URL format permits it.

### Data-plane responses without a body

*Attribution: `azapi-changelog`.*

From v2.9, `azapi_data_plane_resource` accepts HTTP 204 as a successful response.

### Default response exports

*Attribution: `azapi-2.0.0`.*

If `response_export_values` is omitted, the `azapi_resource` resource and data source and the `azapi_update_resource` resource export the read-only fields, while `azapi_resource_list` exports the full response. Run `terraform refresh` to update stored outputs after upgrading or set `disable_default_output = true` in the provider block to disable default exports.

### Deprecated retry settings

*Attribution: `azapi-changelog`.*

Remove `multiplier` and `randomization_factor` from `retry` starting in v2.6, and remove `maximum_busy_retry_attempts` from the provider block starting in v2.6.1. The provider uses its defaults for these deprecated settings and plans to remove the arguments in the next major version.

### Drift in computed outputs

*Attribution: `azapi-provider-2.x`.*

Starting in v2.2, Terraform detects external changes to the computed `output` field that occurred since the last apply.

### Ephemeral resource actions

*Attribution: `azapi-changelog`.*

Starting in v2.3, use the `azapi_resource_action` ephemeral resource type for actions whose results should be available as ephemeral Terraform values.

### Explicit subscription selection

*Attribution: `azapi-changelog`.*

From v2.7, an explicitly configured subscription ID takes precedence over the CLI's default subscription in `azapi_client_config`.

### Government cloud Key Vault audience

*Attribution: `azapi-changelog`.*

v2.9 adds support for the Key Vault Resource Manager audience endpoint in the US Government cloud.

### HCL request bodies and managed-resource outputs

*Attribution: `azapi-2-upgrade-guide`.*

Remove `jsonencode` from `body` arguments because AzAPI 2.0 requires an HCL object. Managed-resource `output` also returns an HCL object, so remove `jsondecode` from references and access exported fields directly.

```hcl
variable "resource_group_id" {
  type = string
}

resource "azapi_resource" "automation_account" {
  type      = "Microsoft.Automation/automationAccounts@2023-11-01"
  parent_id = var.resource_group_id
  name      = "example-automation-account"
  location  = "westeurope"

  body = {
    properties = {
      encryption          = { keySource = "Microsoft.Automation" }
      publicNetworkAccess = true
      sku                 = { name = "Basic" }
    }
  }

  response_export_values = ["properties"]
}

output "automation_hybrid_service_url" {
  value = azapi_resource.automation_account.output.properties.automationHybridServiceUrl
}
```

### Ignoring changes to request body fields

*Attribution: `azapi-2.0.0`.*

Replace `ignore_body_changes` with Terraform's `lifecycle.ignore_changes` on `azapi_resource`. For example, to ignore changes to a virtual network's inline subnets, use an attribute reference into the HCL body.

```hcl
lifecycle {
  ignore_changes = [body.properties.subnets]
}
```

### Import API-version fallback

*Attribution: `azapi-changelog`.*

Starting in v2.11, if an `azapi_resource` import without an explicit `api-version` receives HTTP 400 or 404, the provider tries up to three of the most recent indexed API versions.

### Invoke policy token acquisition

*Attribution: `azapi-provider-2.x`.*

Starting in v2.11, the provider automatically acquires a policy token when an invoke policy blocks an API request.

### Manage selected list entries

*Attribution: `azapi-changelog`.*

Starting in v2.9, `azapi_resource` and `azapi_update_resource` support `list_unique_id_property` to match entries by a unique property and `ignore_other_items_in_list` to leave entries outside the configuration unmanaged.

### Managed identity authentication is opt-in

*Attribution: `azapi-2.0.0`.*

`use_msi` now defaults to `false`. Set `use_msi = true` in the provider block to keep using managed identity authentication.

### Management group child resources and HTTP 403

*Attribution: `azapi-provider-2.x`.*

Starting in v2.2, `azapi_resource` applies its management group HTTP 403 handling to child resources as well.

### Named response exports with JMESPath

*Attribution: `azapi-2.0.0`.*

Set `response_export_values` to a map whose keys become fields on `output` and whose values are JMESPath queries against the API response. For example, on an `azapi_resource` data source named `registry` that reads a container registry, set `response_export_values = { login_server = "properties.loginServer" }` and use `data.azapi_resource.registry.output.login_server`.

### Native Windows ARM64 provider

*Attribution: `azapi-changelog`.*

Official `windows_arm64` provider binaries are available starting in v2.12.

### No-op resource updates

*Attribution: `azapi-changelog`.*

Starting in v2.5, `azapi_resource` skips changes when the configured `body` already matches the remote resource, even if the body configuration or API version changed. It also ignores differences in the order of `identity_ids`.

### OIDC service connection environment variables

*Attribution: `azapi-changelog`.*

From v2.3, set `ARM_ADO_PIPELINE_SERVICE_CONNECTION_ID` or `ARM_OIDC_AZURE_SERVICE_CONNECTION_ID` to supply the provider's `oidc_azure_service_connection_id` for a DevOps service connection.

### Omit null body properties

*Attribution: `azapi-changelog`.*

Starting in v2.5, set `ignore_null_property = true` on `azapi_resource` to omit null-valued properties from the request body.

### Optional 404 handling

*Attribution: `azapi-changelog`.*

On the `azapi_resource` data source in v2.7 or later, set `ignore_not_found = true` to suppress HTTP 404 and check the computed `exists` field. In v2.9, `azapi_resource_action` also gains `ignore_not_found` to suppress HTTP 404 and report whether the target exists.

### Paste as AzAPI in VS Code

*Attribution: `azapi-2.0.0-update-2`.*

Use **Paste as AzAPI** in the AzAPI extension for VS Code to convert JSON or ARM templates directly to AzAPI HCL.

### PFX client certificates

*Attribution: `azapi-changelog`.*

v2.11 adds support for PFX bundles that use modern encryption when authenticating with a client certificate.

### Preflight and output environment variables

*Attribution: `azapi-changelog`.*

Starting in v2.3, `ARM_ENABLE_PREFLIGHT` and `ARM_DISABLE_DEFAULT_OUTPUT` can set `enable_preflight` and `disable_default_output`, respectively.

### Preflight coverage and permissions

*Attribution: `azapi-changelog`.*

Preflight covers nested resources starting in v2.4. Starting in v2.10, enabled preflight runs on updates as well as creates and requires only read permission.

### Preflight validation

*Attribution: `azapi-2.0.0-update-2`.*

Set `enable_preflight = true` on the provider to validate resource configuration before deployment. Preflight can catch an invalid CIDR prefix in a virtual network's `properties.addressSpace.addressPrefixes`.

```hcl
provider "azapi" {
  enable_preflight = true
}
```

### Purview scanning managed virtual networks

*Attribution: `azapi-provider-2.x`.*

Starting in v2.0.1, `azapi_data_plane_resource` supports the type `Microsoft.Purview/accounts/Scanning/managedvirtualnetworks`.

### Query parameters on destroy-time actions

*Attribution: `azapi-provider-2.x`.*

Starting in v2.9, you can update `query_parameters` on an existing `azapi_resource_action` configured with `when = "destroy"` without an inconsistent result error.

### Read-only identity properties in update requests

*Attribution: `azapi-provider-2.x`.*

Starting in v2.5, `azapi_update_resource` strips read-only fields from `identity.userAssignedIdentities` before sending the request body.

### Read-only location and replacement

*Attribution: `azapi-provider-2.x`.*

Starting in v2.4, a read-only `location` in the API response no longer triggers replacement of an `azapi_resource` by itself.

### Refresh after out-of-band deletion

*Attribution: `azapi-provider-2.x`.*

Use v2.11 or later if a resource deleted outside Terraform triggers `Missing Resource Identity After Read` after upgrading from v2.7.0.

### Replacement triggers on additional resource types

*Attribution: `azapi-changelog`.*

Use `replace_triggers_external_values` to replace an `azapi_update_resource` when an external input changes starting in v2.9. The data-plane resource also supports `replace_triggers_external_values` and `replace_triggers_refs` in 2.x.

### Request body ignore paths restored

*Attribution: `azapi-changelog`.*

v2.12 restores `ignore_body_changes` on `azapi_resource` for selected fields in the request body.

### Request headers and query parameters

*Attribution: `azapi-2.0.0`.*

Header values are strings and query parameter values are lists of strings, even for a single value. On `azapi_resource`, prefix `headers` or `query_parameters` with `create_`, `read_`, `update_`, or `delete_` to target the corresponding operation.

```hcl
data "azapi_client_config" "current" {}

data "azapi_resource_list" "built_in_policies" {
  type                   = "Microsoft.Authorization/policyDefinitions@2021-06-01"
  parent_id              = "/subscriptions/${data.azapi_client_config.current.subscription_id}"
  query_parameters       = { "$filter" = ["policyType eq 'BuiltIn'"] }
  response_export_values = ["*"]
}
```

### Request retry policies

*Attribution: `azapi-2.0.0`.*

Add a `retry` object to match Azure error messages with regular expressions and configure retry backoff. For example, retry a resource-group read while Azure returns `ResourceGroupNotFound`.

```hcl
data "azapi_resource" "group" {
  type = "Microsoft.Resources/resourceGroups@2024-03-01"
  name = "example"

  retry = {
    error_message_regex  = ["ResourceGroupNotFound"]
    interval_seconds     = 5
    max_interval_seconds = 30
    multiplier           = 1.5
    randomization_factor = 0.5
  }
}
```

### Resource discovery and identity import

*Attribution: `azapi-changelog`.*

From v2.8, use Terraform's list resource protocol to discover `azapi_resource` objects. Omit `type` when listing all resources in a resource group. Import accepts an identity with resource ID and type, or a resource ID with an optional API version.

### Resource group API version

*Attribution: `azapi-provider-2.x`.*

Use v2.4 or later to configure an `azapi_resource` with `type = "Microsoft.Resources/resourceGroups@2024-11-01"`.

### Resource group ID availability

*Attribution: `azapi-provider-2.x`.*

Pin the provider to v2.9 or later if your configuration reads `resource_group_id` from the result of `parse_resource_id`.

### Resource ID casing in state

*Attribution: `azapi-changelog`.*

In v2.12, set `preserve_resource_id_casing = true` or `ARM_PRESERVE_RESOURCE_ID_CASING=true` to keep the casing already in state when an incoming ID differs only by case. The option defaults to `false` and applies only to `id` and `resource_id`, where casing differences can cause `Unexpected Identity Change` errors or diffs.

```hcl
provider "azapi" {
  preserve_resource_id_casing = true
}
```

### Resource identity on Terraform versions below 1.12

*Attribution: `azapi-provider-2.x`.*

Use v2.9 or later if an update on Terraform below 1.12 fails with `Missing Resource Identity After Update`.

### Resource moves from AzureRM

*Attribution: `azapi-changelog`.*

For moves to `azapi_resource`, v2.7 uses `resource_manager_id` for `azurerm_storage_container` when its ID is a data-plane URL and `resource_versionless_id` for `azurerm_key_vault_secret` and `azurerm_key_vault_key`. v2.8 translates `/fileshares/` to `/shares/` in IDs moved from `azurerm_storage_share`.

### Resource naming settings removed

*Attribution: `azapi-2.0.0`.*

Remove `default_naming_prefix` and `default_naming_suffix` from the provider and `removing_special_chars` from `azapi_resource`. Set the complete name, with any prefixes, suffixes, and character filtering, in each resource's `name`.

### Resource replacement triggers

*Attribution: `azapi-2.0.0`.*

On `azapi_resource`, `replace_triggers_refs` takes paths relative to `body` and replaces the resource when a value at one of those paths changes. Use `replace_triggers_external_values` to replace it when a non-null input value changes.

```hcl
replace_triggers_refs            = ["properties.addressSpace.addressPrefixes"]
replace_triggers_external_values = [var.network_generation]
```

### Retry defaults and errors

*Attribution: `azapi-changelog`.*

Starting in v2.0.1, the default policy retries reads that receive HTTP 404 immediately after creation. Starting in v2.11, exhausted retries surface the last retryable error.

### Schema checks in terraform validate

*Attribution: `azapi-changelog`.*

Starting in v2.4, `terraform validate` runs schema validation for `azapi_resource`.

### Sensitive action responses

*Attribution: `azapi-changelog`.*

In v2.3 or later, set `sensitive_response_export_values` on the `azapi_resource_action` resource or data source to select response fields exposed through its computed `sensitive_output`.

### State after an interrupted create

*Attribution: `azapi-changelog`.*

In v2.12, `azapi_resource` preserves state when SIGINT interrupts an in-flight create.

### Stateless action triggers

*Attribution: `azapi-changelog`.*

v2.8 adds a Terraform action named `azapi_resource_action` that runs stateless operations through Terraform action triggers.

### Supported data-plane types

*Attribution: `azapi-changelog`.*

v2.8 adds `Microsoft.KeyVault/vaults/keys` and `Microsoft.KeyVault/vaults/secrets`, and the `datasources`, `indexers`, `indexes`, `skillsets`, and `synonymmaps` child types under `Microsoft.Search/searchServices/`. v2.9 adds `Microsoft.Foundry/agents`, and v2.12 adds Key Vault certificates.

### Unknown schema discriminator values

*Attribution: `azapi-provider-2.x`.*

Starting in v2.9, the embedded schema validator for `azapi_resource` accepts a discriminator value that is still unknown during planning.

### Update a resource action's API version in place

*Attribution: `azapi-changelog`.*

From v2.9, changing the API version of an `azapi_resource_action` resource does not recreate it.

### Write-only request body fields

*Attribution: `azapi-changelog`.*

Use `sensitive_body` for write-only request properties on `azapi_resource` and `azapi_update_resource` from v2.4 or on `azapi_data_plane_resource` from v2.9. To control the sensitive body's version manually, use `sensitive_body_version` on `azapi_resource` from v2.5 or on the data-plane resource from v2.9. The managed `azapi_resource_action` also accepts sensitive request bodies from v2.11.

## AzureRM resource and provider migration

### AKS API-server allowlists and network data plane

*Attribution: `azurerm-4-upgrade-guide`.*

Move `api_server_authorized_ip_ranges` under `api_server_access_profile.authorized_ip_ranges` and replace `network_profile.ebpf_data_plane` with `network_profile.network_data_plane`. Remove `network_profile.docker_bridge_cidr` and `public_network_access_enabled` from the cluster resource.

```hcl
api_server_access_profile {
  authorized_ip_ranges = ["203.0.113.0/24"]
}
```

### AKS authentication and pool configuration

*Attribution: `azurerm-4-upgrade-guide`.*

Remove the legacy app IDs, server app secret, and `managed` from `azure_active_directory_role_based_access_control`, including references to the removed data source fields. The cluster also loses `default_node_pool.node_taints`, `enable_pod_security_policy`, and the two vertical pod autoscaler settings `vertical_pod_autoscaler_update_mode` and `vertical_pod_autoscaler_controlled_values`.

### AKS image cleaning and outbound IPs

*Attribution: `azurerm-4-upgrade-guide`.*

`image_cleaner_interval_hours` defaults to `0` and is sent only when `image_cleaner_enabled` is true. In `network_profile.load_balancer_profile`, `outbound_ip_address_ids` and `outbound_ip_prefix_ids` are no longer computed, so supply existing IDs in configuration if Terraform should manage them.

### AKS stable API feature removals

*Attribution: `azurerm-4.0.0`.*

The stable API switch drops custom CA trust settings, `message_of_the_day`, and the `KataMshvVMIsolation` workload runtime from the affected cluster and node pool resources, and removes `api_server_access_profile.vnet_integration_enabled` and `api_server_access_profile.subnet_id` from the cluster resource. The cluster resource and data source lose `custom_ca_trust_certificates_base64` and `storage_profile.disk_driver_version`. AzAPI can still configure preview features, but changes to a cluster managed through both providers can cause recurring diffs or replacement plans.

### AKS upgrade channels and node pool settings

*Attribution: `azurerm-4.0.0`.*

Rename `automatic_channel_upgrade` to `automatic_upgrade_channel` and `node_os_channel_upgrade` to `node_os_upgrade_channel`, which defaults to `NodeImage`. Both default and separate node pools use `auto_scaling_enabled`, `node_public_ip_enabled`, and `host_encryption_enabled` for the former `enable_*` fields. On the cluster, `service_mesh_profile.revisions` is required, `web_app_routing.dns_zone_ids` replaces `dns_zone_id`, and `default_node_pool.type` no longer accepts `AvailabilitySet`.

### API Management API tag replacement

*Attribution: `azurerm-4.0.0`.*

Plan for recreation of `azurerm_api_management_api_tag` during the upgrade because the resource ID now includes the API revision.

### API Management policies and SOAP APIs

*Attribution: `azurerm-4-upgrade-guide`.*

Move an `azurerm_api_management.policy` block into `azurerm_api_management_policy` and replace `azurerm_api_management_api.soap_pass_through` with `api_type`. Set `azurerm_api_management_diagnostic.operation_name_format = "Name"` explicitly to preserve the former diagnostic default.

### App Service health checks and image pulls

*Attribution: `azurerm-4.0.0`.*

Set `site_config.health_check_path` and `site_config.health_check_eviction_time_in_min` together on Linux and Windows Web Apps and Function Apps and on Windows Web App slots. In an App Service Environment, set `vnet_image_pull_enabled = true` on Linux and Windows Function Apps and Linux Function App slots.

### Application Gateway TLS policy defaults

*Attribution: `azurerm-4.0.0`.*

Inside `ssl_profile.ssl_policy`, the policy name now defaults to `AppGwSslPolicy20220101` and the minimum protocol version defaults to `TLSv1_2`.

### Attestation provider policies

*Attribution: `azurerm-4-upgrade-guide`.*

Replace the `policy` block on `azurerm_attestation_provider` with the applicable Base64 argument, `open_enclave_policy_base64`, `sgx_enclave_policy_base64`, `tpm_policy_base64`, or `sev_snp_policy_base64`.

### Automation update configuration

*Attribution: `azurerm-4-upgrade-guide`.*

Select the operating system by supplying a `linux` or `windows` block in `azurerm_automation_software_update_configuration` and use `classifications_included` inside it. Remove the former top-level `operating_system` and correct references to `error_meesage` to use `error_message`.

### Azure Monitor diagnostic settings and Event Hubs receivers

*Attribution: `azurerm-4.0.0`.*

Diagnostic log and metric retention moves from the `retention_policy` blocks to `azurerm_storage_management_policy`. Action group resources and data sources replace `event_hub_receiver.event_hub_id` with `event_hub_receiver.event_hub_name` and `event_hub_receiver.event_hub_namespace`.

### Azure resource ID function results

*Attribution: `azurerm-4.0.0`.*

On Terraform 1.8 or later, `normalise_resource_id` corrects the case of system segments while preserving user-specified names. The map from `parse_resource_id` contains both the leaf `resource_type` and `full_resource_type`, and `parent_resources` maps parent types to their names.

```hcl
locals {
  api_id = provider::azurerm::parse_resource_id("/subscriptions/12345678-1234-9876-4563-123456789012/resourceGroups/resGroup1/providers/Microsoft.ApiManagement/service/service1/gateways/gateway1")
  api_management_service_name = local.api_id.parent_resources["service"]
}
```

### Blob operational backup retention

*Attribution: `azurerm-4-upgrade-guide`.*

In `azurerm_data_protection_backup_policy_blob_storage`, replace `retention_duration` with `operational_default_retention_duration`.

### CDN and Front Door configuration

*Attribution: `azurerm-4-upgrade-guide`.*

On `azurerm_cdn_endpoint`, set `origin_path`, `content_types_to_compress`, and `probe_path` explicitly when you need to preserve values previously read from Azure because these fields are no longer computed. On `azurerm_cdn_frontdoor_origin`, replace `health_probes_enabled` with `enabled`, which defaults to `true`.

### CDN custom-domain certificates

*Attribution: `azurerm-4.0.0`.*

For `azurerm_cdn_endpoint_custom_domain` with `user_managed_https`, supply the required `key_vault_secret_id` in place of `key_vault_certificate_id`.

### Container App custom domains

*Attribution: `azurerm-4.0.0`.*

`azurerm_container_app.ingress.custom_domain` is now computed only. Manage custom domains with `azurerm_container_app_custom_domain`.

### Container group networking and probes

*Attribution: `azurerm-4-upgrade-guide`.*

In `azurerm_container_group`, use `subnet_ids` in place of `network_profile_id` and remove `container.gpu` and `container.gpu_limit`. The `http_get.scheme` fields in liveness and readiness probes now require the exact casing expected by the API.

### Container Registry encryption and policies

*Attribution: `azurerm-4.0.0`.*

For `azurerm_container_registry`, the presence of the `encryption` block enables encryption and `encryption.enabled` is gone. Replace `retention_policy` and `trust_policy` blocks with `retention_policy_in_days` and `trust_policy_enabled`, and remove `network_rule_set.virtual_network`.

### Cosmos DB address filters and partition keys

*Attribution: `azurerm-4.0.0`.*

`azurerm_cosmosdb_account.ip_range_filter` now takes a set of valid CIDRs and `minimal_tls_version` defaults to `Tls12`. An `azurerm_cosmosdb_sql_container` declares partition keys with `partition_key_paths`, for example `partition_key_paths = ["/tenantId"]`.

### Cosmos DB connection outputs

*Attribution: `azurerm-4-upgrade-guide`.*

Replace references to `connection_strings` on both the `azurerm_cosmosdb_account` resource and data source with the primary or secondary connection string for the relevant SQL, MongoDB, or read-only connection.

### Databricks workspace networking and DBFS keys

*Attribution: `azurerm-4.0.0`.*

`custom_parameters.no_public_ip` defaults to `true` and `network_security_group_rules_required` is no longer computed, so check the plan for both settings. Replace the removed `azurerm_databricks_workspace_customer_managed_key` resource with `azurerm_databricks_workspace_root_dbfs_customer_managed_key`.

### Diagnostic log blocks and category discovery

*Attribution: `azurerm-4-upgrade-guide`.*

Replace `log` with `enabled_log` on both `azurerm_monitor_diagnostic_setting` and `azurerm_monitor_aad_diagnostic_setting`. In the `azurerm_monitor_diagnostic_categories` data source, use the `log_category_types` output in place of `logs`.

### Disk and snapshot encryption settings

*Attribution: `azurerm-4-upgrade-guide`.*

On `azurerm_managed_disk` and `azurerm_snapshot`, remove `encryption_settings.enabled`. Keep the `encryption_settings` block to enable its encryption configuration or omit the block to disable it.

### Event Hubs and Service Bus namespace settings

*Attribution: `azurerm-4-upgrade-guide`.*

Remove `zone_redundant` from namespace resources and from references to their data sources. Both `azurerm_eventhub_namespace` and `azurerm_servicebus_namespace` now default `minimum_tls_version` to `1.2`.

### Front Door default-domain links

*Attribution: `azurerm-4.0.0`.*

The `azurerm_cdn_frontdoor_route_disable_link_to_default_domain` resource was removed. Configure `link_to_default_domain = false` on `azurerm_cdn_frontdoor_route`.

### Functions minimum instances

*Attribution: `azurerm-4-upgrade-guide`.*

`azurerm_function_app` now rejects `elastic_instance_minimum = 0` in the site configuration.

### Grafana major version

*Attribution: `azurerm-4-upgrade-guide`.*

Specify `grafana_major_version` on `azurerm_dashboard_grafana`. It is now required, including for existing dashboards whose configurations omitted it.

### Inline subnets and virtual network address sets

*Attribution: `azurerm-4.0.0`.*

In `azurerm_virtual_network.subnet`, replace `address_prefix` with `address_prefixes` for one or more IPv4 or IPv6 CIDRs. Inline subnets can now set `default_outbound_access_enabled`, `delegation`, `private_endpoint_network_policies`, `private_link_service_network_policies_enabled`, `route_table_id`, `service_endpoints`, and `service_endpoint_policy_ids`. An upgrade may show a replacement warning for the inline subnet change even though the update should be in place, and the VNet's own `address_space` is now an unordered set.

```hcl
resource "azurerm_virtual_network" "example" {
  name                = "example-vnet"
  resource_group_name = "example-rg"
  location            = "East US"
  address_space       = ["10.0.0.0/16"]

  subnet {
    name             = "apps"
    address_prefixes = ["10.0.1.0/24"]
    route_table_id   = azurerm_route_table.apps.id
  }
}
```

### IoT Hub defaults

*Attribution: `azurerm-4-upgrade-guide`.*

`azurerm_iothub` defaults to four Event Hubs partitions and one day of retention, and `fallback_route.enabled` defaults to `true`. In `file_upload`, `sas_ttl` and `default_ttl` default to `PT1H`, and `lock_duration` defaults to `PT1M`.

### Log Analytics SKUs and Logic Apps runtime

*Attribution: `azurerm-4-upgrade-guide`.*

`azurerm_log_analytics_workspace` no longer accepts `sku = "Free"`. The default `azurerm_logic_app_standard.version` is now `"~4"`.

### Machine Learning public access

*Attribution: `azurerm-4-upgrade-guide`.*

On `azurerm_machine_learning_workspace`, replace `public_access_behind_virtual_network_enabled` with `public_network_access_enabled`, which defaults to `true`. On `azurerm_machine_learning_compute_cluster`, `ssh_public_access_enabled` now defaults to `false`.

### Managed Data Factory integration runtimes

*Attribution: `azurerm-4.0.0`.*

`azurerm_data_factory_integration_runtime_managed` was removed in favor of `azurerm_data_factory_integration_runtime_azure_ssis`. The separate `azurerm_data_factory_integration_runtime_azure` resource now defaults `cleanup_enabled` to `true`.

### Managed HSM role assignments

*Attribution: `azurerm-4-upgrade-guide`.*

Use `managed_hsm_id` in place of `vault_base_url` on `azurerm_key_vault_managed_hardware_security_module_role_assignment`.

### Managed image disk storage

*Attribution: `azurerm-4.0.0`.*

Both the `os_disk` and `data_disk` blocks in `azurerm_image` now require `storage_type`.

### Monitor alert locations and syslog streams

*Attribution: `azurerm-4-upgrade-guide`.*

Set `location` explicitly on `azurerm_monitor_activity_log_alert` and supply `data_sources.syslog.streams` on `azurerm_monitor_data_collection_rule`. Both fields are required.

### NetApp volume and snapshot settings

*Attribution: `azurerm-4-upgrade-guide`.*

`azurerm_netapp_volume.network_features` defaults to `Basic` and `azurerm_netapp_pool.qos_type` defaults to `Auto`. Snapshot policies stop computing the hourly, daily, weekly, and monthly schedules, so specify any schedules you want Terraform to preserve.

### Network interface DNS

*Attribution: `azurerm-4-upgrade-guide`.*

`azurerm_network_interface.dns_servers` is no longer computed. Configure existing DNS servers explicitly if Terraform should manage them.

### NGINX configuration and scaling

*Attribution: `azurerm-4-upgrade-guide`.*

Move `azurerm_nginx_deployment.configuration` into `azurerm_nginx_configuration`. The deployment no longer defaults `capacity` to 20, and scalable SKUs require either `capacity` or `auto_scale_profiles`.

### Policy remediation references

*Attribution: `azurerm-4-upgrade-guide`.*

Resource, resource group, subscription, and management group policy remediations replace `policy_definition_id` with `policy_definition_reference_id`. Management group remediations also remove `resource_discovery_mode`.

### Private DNS Resolver inbound addresses

*Attribution: `azurerm-4-upgrade-guide`.*

Each `azurerm_private_dns_resolver_inbound_endpoint` now accepts at most one `ip_configurations` block.

### Redis persistence and version

*Attribution: `azurerm-4-upgrade-guide`.*

`azurerm_redis_cache` no longer defaults `redis_configuration.data_persistence_authentication_method` to `SAS`. Its `redis_version` defaults to `6`, and `family` now requires the case expected by the API.

### Removed Lab Services and Disk Pool types

*Attribution: `azurerm-4-upgrade-guide`.*

AzureRM 4.0 removes the `azurerm_lab_service_*` resources for labs, plans, schedules, and users ahead of the June 28, 2027 service retirement. It also removes `azurerm_disk_pool` and its managed-disk attachment, iSCSI target, and iSCSI target LUN resources.

### Removed portal, Graph, and Arc types

*Attribution: `azurerm-4-upgrade-guide`.*

Use `azurerm_portal_dashboard` for `azurerm_dashboard` and `azurerm_graph_services_account` for `azurerm_graph_account`. Read Arc machines through the `azurerm_arc_machine` data source in place of `azurerm_hybrid_compute_machine`.

### Resource provider registration sets

*Attribution: `azurerm-4.0.0`.*

`resource_provider_registrations` selects `core`, `extended`, `all`, `none`, or `legacy` (the set registered by older releases). Entries in `resource_providers_to_register` are additive, so select `none` to register only the explicitly listed namespaces.

```hcl
provider "azurerm" {
  features {}

  subscription_id                 = "12345678-1234-9876-4563-123456789012"
  resource_provider_registrations = "none"
  resource_providers_to_register  = ["Microsoft.Network"]
}
```

### Retired Monitor resources

*Attribution: `azurerm-4-upgrade-guide`.*

Replace `azurerm_monitor_action_rule_action_group` and `azurerm_monitor_action_rule_suppression` with `azurerm_monitor_alert_processing_rule_action_group` and `azurerm_monitor_alert_processing_rule_suppression`, respectively. The `azurerm_monitor_log_profile` resource and data source were removed ahead of the September 30, 2026 Log Profile retirement.

### Route table BGP propagation

*Attribution: `azurerm-4.0.0`.*

Replace `disable_bgp_route_propagation` with `bgp_route_propagation_enabled` using the inverse Boolean value.

### Sentinel incident and automation settings

*Attribution: `azurerm-4.0.0`.*

On scheduled alert rules, replace `incident_configuration` with `incident`, and use `create_incident_enabled`, `by_entities`, `by_alert_details`, and `by_custom_details` in the new schema. Automation rules use `condition_json` in place of `condition`.

### Sentinel workspace onboarding

*Attribution: `azurerm-4-upgrade-guide`.*

`azurerm_sentinel_log_analytics_workspace_onboarding` takes `workspace_id` in place of `name` and `resource_group_name`.

### Server keys when migrating to MySQL Flexible Server

*Attribution: `azurerm-4-upgrade-guide`.*

Replace the removed `azurerm_mysql_server_key` resource with the `customer_managed_key` block on `azurerm_mysql_flexible_server`. The old `azurerm_mysql_virtual_network_rule` and `azurerm_mariadb_virtual_network_rule` resources were also removed.

### Service Bus entity defaults

*Attribution: `azurerm-4.0.0`.*

Queues, topics, and subscriptions default both `auto_delete_on_idle` and `default_message_ttl` to `P10675199DT2H48M5.4775807S`. Queues and subscriptions default `lock_duration` to `PT1M`, and queues and topics default `max_message_size_in_kilobytes` to `256` and `max_size_in_megabytes` to `5120`.

### Service Bus network rules and data source IDs

*Attribution: `azurerm-4.0.0`.*

Move network rules from `azurerm_servicebus_namespace_network_rule_set` into `azurerm_servicebus_namespace.network_rule_set`. Use `namespace_id` for the namespace authorization rule, queue, and topic data sources and `topic_id` for the subscription data source in place of the former name and resource group inputs.

### Site Recovery groups and identity

*Attribution: `azurerm-4-upgrade-guide`.*

Replace the recovery plan's `recovery_group` with `shutdown_recovery_group`, `failover_recovery_group`, and `boot_recovery_group` as applicable. A protection container mapping now defaults `authentication_type` to `SystemAssignedIdentity`.

### SQL elastic pools and administrators

*Attribution: `azurerm-4-upgrade-guide`.*

Replace `azurerm_sql_elasticpool_resource` with `azurerm_mssql_elasticpool`. Move the configuration from `azurerm_sql_active_directory_administrator` to the `azuread_administrator` block on `azurerm_mssql_server`.

### SQL long-term retention immutability

*Attribution: `azurerm-4-upgrade-guide`.*

Remove `long_term_retention_policy.immutable_backups_enabled` from `azurerm_mssql_database` and `azurerm_mssql_managed_database`. AzureRM 4.0 no longer exposes that setting on either resource.

### Standalone subnet network policies

*Attribution: `azurerm-4.0.0`.*

Use `private_endpoint_network_policies` in place of both `private_endpoint_network_policies_enabled` and `enforce_private_link_endpoint_network_policies`, and use `private_link_service_network_policies_enabled` in place of `enforce_private_link_service_network_policies`. The defaults are `"Disabled"` and `true`, respectively, and subnet delegation actions are now an unordered set.

### Storage encryption with Managed HSM

*Attribution: `azurerm-4.0.0`.*

`azurerm_storage_account_customer_managed_key` now takes `managed_hsm_key_id` for a Managed HSM key because `key_vault_id` no longer accepts those keys.

### Storage replication and large file shares

*Attribution: `azurerm-4.0.0`.*

`azurerm_storage_account.cross_tenant_replication_enabled` now defaults to `false`, and `large_file_share_enabled` loses its unconditional `true` default. Set either property explicitly if an existing configuration depends on the previous behavior.

### Storage share and table parent IDs

*Attribution: `azurerm-4.0.0`.*

For `azurerm_storage_share_directory`, replace `storage_account_name` and `share_name` with `storage_share_id`. Table entity resources and data sources, including the plural `azurerm_storage_table_entities` data source, take `storage_table_id` in place of `storage_account_name` and `table_name`.

### Synapse administrators and scan notifications

*Attribution: `azurerm-4-upgrade-guide`.*

Move `aad_admin` and `sql_aad_admin` out of `azurerm_synapse_workspace` into `azurerm_synapse_workspace_aad_admin` and `azurerm_synapse_workspace_sql_aad_admin`. The SQL pool and workspace vulnerability assessment resources now default `recurring_scans.email_subscription_admins_enabled` to `true`.

### Traffic Manager endpoint defaults

*Attribution: `azurerm-4-upgrade-guide`.*

Azure, external, and nested Traffic Manager endpoints default both `weight` and `priority` to `1`. Traffic Manager profiles default `profile_status` to `Enabled`.

### VM scale set configuration

*Attribution: `azurerm-4.0.0`.*

Linux and Windows VM scale sets replace `gallery_applications`, `terminate_notification`, and `scale_in_policy` with `gallery_application`, `termination_notification`, and the `scale_in` block, respectively. The `scale_in` block is no longer computed, and `extension_operations_enabled` defaults to `true` on Linux, Windows, and orchestrated scale sets.

### VPN connection shared key

*Attribution: `azurerm-4.0.0`.*

`azurerm_virtual_network_gateway_connection.shared_key` is now required.

### VPN gateway NAT rules

*Attribution: `azurerm-4.0.0`.*

Use `external_mapping` and `internal_mapping` in place of `external_address_space_mappings` and `internal_address_space_mappings`. Supply `vpn_gateway_id` in place of `resource_group_name`.

### WAF rule overrides

*Attribution: `azurerm-4.0.0`.*

Replace `managed_rules.managed_rule_set.rule_group_override.disabled_rules` with individual `rule` blocks. A rule override defaults `enabled` to `false`, so set it explicitly when the override should keep a rule active.

### Web App auto-heal settings

*Attribution: `azurerm-4.0.0`.*

Linux and Windows Web Apps and slots derive auto-heal enablement from the presence of auto-heal settings. Use `site_config.auto_heal_setting.trigger.slow_request_with_path` in place of `slow_request.path` on Linux and Windows Web Apps and Windows Web App slots.

### Web App container image settings

*Attribution: `azurerm-4-upgrade-guide`.*

Remove `docker_image` and `docker_image_tag` from `site_config.application_stack` on Linux Web Apps and slots. Windows Web Apps and slots lose `docker_container_registry`, `docker_container_name`, and `docker_container_tag` from the same block, and the Linux and Windows Web App data sources lose their corresponding outputs.
