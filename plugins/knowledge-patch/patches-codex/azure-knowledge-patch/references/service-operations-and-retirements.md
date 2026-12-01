# Service operations and retirements

## Advisor retirement discovery

### Impacted resources REST API

List recommendations at subscription scope using the distinct `Category` and `SubCategory` filter names. Read the retirement fields from `value[].properties.extendedProperties` and the impacted ARM resource ID from `resourceMetadata` in the same properties object, or add `&$expand=ibiza,details` for guidance and details.

```http
GET https://management.azure.com/subscriptions/<subscription-id>/providers/Microsoft.Advisor/recommendations?api-version=2025-01-01&$filter=Category%20eq%20%27HighAvailability%27%20and%20SubCategory%20eq%20%27ServiceUpgradeAndRetirement%27
```

### Retirement inventory in Resource Graph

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

Use the provider-level metadata list with API version `2025-01-01` to discover recommendation types and read `supportedValues[].sourceProperties.serviceRetirement` for `retirementDate` and `retirementFeatureName`. Add `&$expand=ibiza` for guidance such as `learnMoreLink` and the recommended action, and filter on `recommendationSubCategory` because `recommendationControl` is legacy and planned for deprecation.

```http
GET https://management.azure.com/providers/Microsoft.Advisor/metadata?api-version=2025-01-01&$filter=recommendationCategory%20eq%20%27HighAvailability%27%20and%20recommendationSubCategory%20eq%20%27ServiceUpgradeAndRetirement%27
```

### Retirement recommendation coverage

Advisor groups these recommendations under **Reliability → Service Upgrade and Retirement**. Upgrade-only entries have null or `N/A` retirement fields, and the Advisor pane and subscription recommendations list show entries with impacted-resource data, so use recommendation metadata to look for retirement types without resource matches.

### Retirement recommendations outside public cloud

Advisor retirement channels cover Azure public cloud. For sovereign or national partner clouds, use the [Azure Retirement Impact Analyzer](https://github.com/microsoft/azure-retirement-impact-analyzer).

### Retirement workbook and health advisories

The **Service Retirement** workbook shows dates, impacted resource counts, and migration guidance, with subscription, resource group, and location filters and an export option. Service Health publishes retirement notices as health advisories.

## Advisor, billing, and consumption

### Advisor configuration and refresh

In 2.0.29, replace `az advisor configuration get` and `set` with `list` and `update`, respectively. Use `az advisor recommendation list --refresh` to replace the removed `az advisor recommendation generate` command.

### Consumption meter details in command output

In 2.90.0, `az consumption usage list` and `az consumption pricesheet show` preserve `meterDetails.totalIncludedQuantity` when meter details are included.

### Consumption short options

In 2.0.31, use the long forms `--reservation-order-id` and `--reservation-id` on reservation commands, `--grain` on `az consumption reservation summary`, and `--include-meter-details` on `az consumption pricesheet`. The release removes the short aliases for these options.

### Consumption usage null values

*Azure CLI 2.75.0.*

`az consumption usage list` returns JSON `null` for missing values previously represented by the string `"None"`.

### Marketplace consumption queries

Azure CLI 2.0.31 adds the `az consumption marketplace` command group for querying Marketplace usage.

### Reservation consumption commands

In 2.0.31, replace `az consumption reservations summaries` with `az consumption reservation summary` and `az consumption reservations details` with `az consumption reservation detail`.

## Azure Maps

### Default SKU for Maps accounts

*Azure CLI 2.84.0.*

`az maps account create` selects a default SKU when `--sku` is omitted.

## Messaging and IoT

### Event Grid subscription commands and endpoint URLs

In 2.0.25, move scripts using `az eventgrid topic event-subscription` or `az eventgrid resource event-subscription` to `az eventgrid event-subscription`. Replace `show-endpoint-url` with `show --include-full-endpoint-url`.

### Event Grid subscription source and event filters

Starting in 2.0.56, use `--source-resource-id "$source_id"` on `az eventgrid event-subscription` in place of the older source-specific arguments. Starting in 2.0.67, replace `--included-event-types All` on `create` or `update` with explicit event types when filtering.

### Event Hubs and Service Bus entity status

In 2.0.79, `az eventhubs eventhub create` and `update` remove `ReceiveDisabled` as an accepted status. The same restriction applies to `az servicebus queue` and `az servicebus topic` creation and updates.

### Event Hubs and Service Bus namespace replicas

Use `az eventhubs namespace replica` to add or remove Event Hubs namespace replicas starting in 2.67.0. Service Bus namespace replica management is available under `az servicebus namespace replica` starting in 2.66.0.

### Event Hubs retention units

Starting in 2.49.0, `az eventhubs eventhub create` and `az eventhubs eventhub update` replace `--message-retention` in days with `--retention-time-in-hours`. For example, migrate `--message-retention 7` to `--retention-time-in-hours 168`.

### Event Hubs timestamps and compaction lag

Starting in 2.67.0, the `az eventhubs eventhub` commands accept `--timestamp-type` and `--min-compaction-lag-in-mins` for timestamp handling and the minimum compaction lag.

### IoT Device Provisioning Service update results

In 2.0.27, successful creates and updates for DPS access policies and linked hubs stop returning a false `not found` error. The `az iot dps access policy` and `az iot dps linked-hub` create and update commands also accept `--no-wait`.

### IoT Hub device streams extension

*Azure CLI 2.77.0.*

The `az iot hub devicestream` command group moved to the `azure-iot` extension. Install it with `az extension add --name azure-iot` where scripts use this group.

### IoT Hub manual failover destination

Starting in 2.0.78, remove `--failover-region` from IoT Hub manual failover calls. The command uses the assigned geo-paired secondary region.

### IoT Hub minimum TLS version

*Azure CLI 2.70.0.*

Set `--min-tls-version` on `az iot hub update` to change the minimum TLS version for an existing hub.

### IoT Hub partition count

Starting in 2.0.27, `az iot hub create` lets you set the event partition count when provisioning a hub.

### IoT Hub policy creation

In 2.0.15, creating an IoT Hub policy preserves existing policies. On affected earlier releases, creating one could clear other policies.

## Monitoring, logs, and diagnostics

### Activity log alert scope

Starting in 2.54.0, `az monitor activity-log alert create` defaults `--scope` to the subscription ID. Pass the resource group ID explicitly for alerts that previously relied on the narrower default.

### Azure Monitor metric queries

In 2.0.30, `az monitor metrics list` supports a space-separated metric list and adds `--namespace`, `--top`, and `--orderby`. Its `list-definitions` sibling also accepts `--namespace`.

```sh
az monitor metrics list --resource "$resource_id" --namespace "$namespace" \
  --metric "$first_metric" "$second_metric"
```

### Azure Monitor workspace trace routing

*2026-11-microsoft-azure-release-notes.*

In 2.93.0, the preview `az monitor trace-association` command group can route distributed traces from an Application Insights component, resource group, or subscription to an Azure Monitor workspace. The preview `az monitor account trace-container` group manages the workspace's trace container.

### Classic alert target and defaults

In 2.0.12, `az monitor alert create` accepts either a name or resource ID for its target and makes the location optional. If the description is omitted, the command derives it from the supplied condition.

### Classic Monitor alert incident commands

In 2.0.12, replace `az monitor alert-rule-incidents list` with `az monitor alert list-incidents` and `az monitor alert-rule-incidents show` with `az monitor alert show-incident`.

### Classic Monitor alert syntax

In 2.0.12, `az monitor alert` replaces `az monitor alert-rules`. For `az monitor alert create`, remove `--alert-rule-resource-name`, use the optional `--enabled` in place of `--is-enabled`, and express conditions and actions with command arguments because those subcommands no longer accept JSON.

### Diagnostic settings output

Starting in 2.41.0, `az monitor diagnostic-settings list` returns a top-level array. Change queries such as `value[].name` to `[].name`.

### Grafana dashboards in Azure Monitor

Starting in 2.82.0, the `az monitor dashboard` command group supports Grafana dashboards.

### Log Analytics data export tables

Starting in 2.18.0, `az monitor log-analytics workspace data-export` requires `--tables`. Replace `--export-all-tables` with an explicit table list.

### Log Analytics workspace failover

*Azure CLI 2.73.0.*

Use `az monitor log-analytics workspace failover` to activate workspace failover and `az monitor log-analytics workspace failback` to deactivate it.

### Log Analytics workspace SKU updates

Starting in 2.60.0, use `--sku-name` on `az monitor log-analytics workspace update` to change an existing workspace's SKU.

```sh
az monitor log-analytics workspace update -g "$resource_group" \
  --workspace-name "$workspace" --sku-name "$sku"
```

### Monitor action group receivers and identities

*Azure CLI 2.74.0.*

Under `az monitor action-group`, use `--incident-receivers` to configure incident receivers. Use `--mi-user-assigned` or `--mi-system-assigned` to configure the action group's managed identities.

### Monitor autoscale command group

In 2.0.29, `az monitor autoscale` supersedes `az monitor autoscale-settings`. Manage profiles and rules through the `profile` and `rule` subgroups of `az monitor autoscale`.

### Monitor metric definition listing

In 2.0.12, metric definition listing moves to `az monitor metrics list-definitions`. The metric commands in this release accept resource names or IDs.

```sh
az monitor metrics list-definitions --resource "$resource_id"
```

### Named diagnostic settings

In 2.0.25, a resource can have multiple diagnostic settings, so `az monitor diagnostic-settings create` requires `--name`. Use `az monitor diagnostic-settings categories` to discover the resource's supported categories.

### Resource-specific diagnostic tables

Starting in 2.7.0, pass `--export-to-resource-specific true` to `az monitor diagnostic-settings create` to select resource-specific tables for the Log Analytics destination.

### Reusing diagnostic settings from command output

Version 2.0.6 fixes `az monitor diagnostic-settings create` so it accepts the log and metric settings returned by `az monitor diagnostic-settings show`. Scripts that copy a diagnostic setting can pass those values to `--logs` and `--metrics`.

## SQL management API retirement

### Discontinued SQL management operation groups

Database connection policies, elastic-pool activities, elastic-pool database activities, queries, query statistics, query texts, recommended elastic pools, and service-tier advisors have no newer stable equivalent. Rework any workflow that calls these groups as part of the migration.

### Server table auditing policy replacement

Move SQL server calls from the `2014-04-01` Server Table Auditing Policies operation group to Server Blob Auditing Policies in `2021-11-01`. [Server Blob Auditing Policies](https://learn.microsoft.com/en-us/rest/api/sql/2021-11-01/server-blob-auditing-policies)

### SQL Database REST API `2014-04-01` retirement

The retirement deadline moved from June 30, 2026 to June 30, 2027 for every operation on this control-plane API version, including servers, databases, elastic pools, and managed instances. Migrate management requests to the primary stable replacement, `2021-11-01`. [SQL REST API retirement notice](https://learn.microsoft.com/en-us/rest/api/sql/retirement)

### SQL management operation-group replacements

When migrating to `2021-11-01`, update calls that use these operation groups.

- Database table auditing policies → Database blob auditing policies
- Database threat detection policies → Database advanced threat protection settings
- Disaster recovery configurations → Failover groups
- Extensions → Database extensions
- Restorable dropped databases → Restorable dropped managed databases
- Service objectives → Capabilities
- Transparent data encryption activities and configurations → Transparent data encryptions

### SQL server name availability

In `2021-11-01`, the replacement for Servers Name Availability is the Check Name Availability operation in the Servers group. [Servers Check Name Availability](https://learn.microsoft.com/en-us/rest/api/sql/2021-11-01/servers/check-name-availability)

## Service retirement calendar

### AKS networking retirements

The Advisor list gives September 30, 2026 for Network Policy Manager on Windows and September 30, 2028 for Network Policy Manager on Linux. It lists NGINX ingress in the application routing add-on for November 30, 2026 and kubenet for March 31, 2028.

### AKS node OS retirements

Advisor lists Windows Server 2022 support on AKS for March 15, 2027 and Ubuntu 22.04 support for June 30, 2027.

### App Service and Functions runtime retirements

App Service PHP 8.2 is listed for December 31, 2026, and Python on Windows for App Service and Functions is listed for March 30, 2027. Docker Compose in App Service is listed for March 31, 2027, Durable Functions support for Netherite for March 31, 2028, and Functions Linux Consumption hosting for September 30, 2028.

### Azure Disk Encryption and Managed HSM

Advisor lists September 15, 2028 for Azure Disk Encryption on VMs and scale sets, including the Batch entry, and for support for Managed HSM Platform 1 keys.

### Azure Maps REST API retirements

Advisor lists the Data Registry `2023-06-01` and Spatial V1 and `2022-08-01` APIs for September 30, 2025, Render V1 for September 17, 2026, and Route v1 and Traffic v1 for March 31, 2028.

### Azure Monitor API and schema retirements

The Advisor coverage list dates the Log Analytics HTTP Data Collector API retirement to September 14, 2026, the `ContainerLog` table and `Alerts - GetAlertSummary` API to September 30, 2026, and the Log Analytics Batch API to March 31, 2028. Its coverage snapshot lacks impacted-resource data for those entries, while the Application Insights Single URL Ping Test retirement on September 30, 2026 has resource coverage.

### Container Registry management API and signing retirements

The Container Registry GA management API version `2017-01-01` is listed for September 30, 2026 with no impacted-resource data. The registry service lists Docker Content Trust support for retirement on March 31, 2028.

### Cosmos DB for PostgreSQL and Synapse Link

Advisor lists Azure Cosmos DB for PostgreSQL and Azure Synapse Link for Azure Cosmos DB for NoSQL for March 31, 2029.

### Load balancer inbound NAT rules and NSG flow logs

Advisor lists September 30, 2027 for Load Balancer inbound NAT rule V1 and NSG flow logs. Both have impacted-resource coverage.

### Redis service deadlines

Advisor lists Redis Enterprise for March 31, 2027 and Redis Cache for September 30, 2028.

### SQL elastic query and Data Sync

The SQL elastic query retirement listed for March 31, 2027 applies to shard map manager mode. SQL Database Data Sync is listed for September 30, 2027 without impacted-resource data in the coverage snapshot.

### Storage account and disk retirements

Advisor lists legacy Blob and General-Purpose v1 storage accounts for October 13, 2026 and `AzureDnsZone` storage endpoints for March 31, 2027. The Standard HDD retirement on September 8, 2028 applies to OS disks.
