# Application platform

## API Management migrations and operations

### API Management backend services

*Azure CLI 2.85.0.*

Use the `az apim backend` command group to manage API Management backend services.

### API version retirements

API Management retired a set of API versions on June 1, 2024. Check version-pinned automation against the affected versions. [API version retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/api-version-retirement-sep-2023)

### Built-in analytics dashboard retirement

The breaking-change index lists March 15, 2027 as the retirement date for the API Management built-in analytics dashboard. [Analytics dashboard retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/analytics-dashboard-retirement-march-2027)

### Built-in Git repository retirement

The API Management Git repository retired on March 15, 2025, affecting configuration workflows that push to or pull from the service's built-in repository.

### CAPTCHA endpoint change

The CAPTCHA endpoint changed on September 30, 2025. Check endpoint-specific network allowlists against the change. [CAPTCHA endpoint notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/captcha-endpoint-change-sep-2025)

### Developer portal ADAL retirement

On September 30, 2025, ADAL-based sign-in and sign-up with Entra ID or Azure AD B2C stopped working in the built-in API Management developer portal.

To migrate to MSAL, switch the developer portal redirect URIs in the app registration to the **Single-page application** platform. In the API Management service, open **Identities**, select the Entra ID or Azure Active Directory B2C provider, set **Client library** to **MSAL**, select **Update**, and republish the developer portal.

### Direct management API retirement

The direct management API retired on March 15, 2025. [Direct management API retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/direct-management-api-retirement-march-2025)

Replace calls to `https://<service-name>.management.azure-api.net` in management automation with equivalent Resource Manager REST API operations. [API Management REST API](https://learn.microsoft.com/en-us/rest/api/apimanagement)

Use the discovery tool to find Developer, Basic, Standard, and Premium instances where the direct API was enabled, then disable the setting on those instances (it was off by default). [Discovery tool](https://github.com/simonkurtz-MSFT/api-management-discover-direct-management-api-status)

### Global Azure stv1 platform retirement

The API Management `stv1` platform in global Azure retired on August 31, 2024. [Global Azure stv1 retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/stv1-platform-retirement-august-2024)

### Legacy developer portal retirement

The deprecated API Management developer portal retired on October 31, 2023. [Developer portal customization](https://learn.microsoft.com/en-us/azure/api-management/api-management-customize-styles)

### Managed certificate suspension

The breaking-change index lists a managed certificate suspension from August 15, 2025 through March 15, 2026. [Managed certificate suspension notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/managed-certificates-suspension-august-2025)

### Metrics retirements

The August 31, 2023 metrics retirement affects alerts and dashboards that use the retired metrics. [Metrics retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/metrics-retirement-aug-2023)

### Resource provider source IP changes

API Management resource provider source IPs changed on March 31 and September 30, 2023. If network rules allowlist those IPs, check the rules against both updates. [March update](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/rp-source-ip-address-change-mar-2023) · [September update](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/rp-source-ip-address-change-sep-2023)

### Self-hosted gateway v0 and v1 retirement

The v0 and v1 self-hosted gateways retired on October 1, 2023.

### Sovereign cloud stv1 retirement

The `stv1` platform retirement date for Azure Government and Azure in China was February 24, 2025.

### TLS 1.0 and 1.1 retirement

The breaking-change index lists October 31, 2025 as the API Management retirement date for TLS 1.0 and TLS 1.1. [TLS retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/tls-versions-retirement-oct-2025)

### Trusted service connectivity retirement

The breaking-change index lists March 15, 2026 as the retirement date for trusted service connectivity. [Trusted service connectivity retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/trusted-service-connectivity-retirement-march-2026)

### Workspace preview breaking changes

Workspace preview deployments had two breaking-change dates, June 14, 2024 and March 31, 2025. Check configurations created during the preview against both notices. [June 2024 changes](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/workspaces-breaking-changes-june-2024) · [March 2025 changes](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/workspaces-breaking-changes-march-2025)

## App Configuration

### App Configuration anonymous access

*Azure CLI 2.83.0.*

App Configuration CLI commands accept `--auth-mode anonymous` to make requests without credentials.

### App Configuration bulk request correlation

Starting in 2.63.0, App Configuration bulk import, export, and restore operations carry a correlation request ID for tracing requests.

### App Configuration data-plane proxy settings

Starting in 2.67.0, `az appconfig create` and `az appconfig update` accept `--arm-auth-mode` and `--enable-arm-private-network-access` for the store's ARM data-plane proxy.

### App Configuration data-plane retries

*Azure CLI 2.89.0.*

`az appconfig` improves retries for transient network failures and HTTP 429 throttling on data-plane requests.

### App Configuration Developer SKU

*Azure CLI 2.72.0.*

`az appconfig create` and `az appconfig update` support the Developer SKU.

### App Configuration dry runs

*Azure CLI 2.75.0.*

Use `--dry-run` with `az appconfig kv import`, `export`, or `restore` to preview the operation.

### App Configuration export key escaping

*Azure CLI 2.78.0.*

`az appconfig kv export` escapes keys only when exporting to a properties file.

### App Configuration feature flag percentile allocation

*Azure CLI 2.70.0.*

`az appconfig kv import` can now import feature flags that contain a percentile allocation property.

### App Configuration feature flag requirement types

In 2.74.0, `az appconfig feature set` corrects its handling of `--requirement-type`. The same release fixes requirement type handling for feature flags imported with `az appconfig kv import`.

### App Configuration feature flag schema

*Azure CLI 2.69.0.*

`az appconfig kv import` and `export` support the Feature Management schema, as do `az appconfig feature show` and `list`. For backward compatibility when exporting to a file, use the `AZURE_APPCONFIG_FM_COMPATIBILE` environment variable.

### App Configuration feature flag tags

*Azure CLI 2.76.0.*

`az appconfig feature list`, `delete`, and `set` support filtering feature flags by tags.

### App Configuration feature flag telemetry

*Azure CLI 2.85.0.*

`az appconfig feature set` can enable telemetry for an individual feature flag.

### App Configuration import from a ConfigMap

*Azure CLI 2.77.0.*

`az appconfig kv import` can import key-values from an AKS ConfigMap.

### App Configuration KVSet files

Starting in 2.30.0, select `--profile appconfig/kvset` on `az appconfig kv import` or `export` to transfer files in the KVSet format.

```sh
az appconfig kv export --name "$store" --destination file --path settings.json \
  --format json --profile appconfig/kvset
```

### App Configuration login token audience

*Azure CLI 2.70.0.*

App Configuration commands support a custom token audience when using `--auth-mode login`.

### App Configuration managed identity authentication

*Azure CLI 2.71.0.*

App Configuration commands using `--auth-mode login` now work with a managed identity signed in to the CLI.

### App Configuration network security perimeters

*Azure CLI 2.87.0.*

`az appconfig create` and `az appconfig update` support Network Security Perimeter configuration. The CLI exposes the `az appconfig network-security-perimeter-configuration` command group for perimeter configurations.

### App Configuration Premium SKU

Azure CLI 2.65.0 adds support for the Premium SKU to `az appconfig`.

### App Configuration reference exports

The `--export-as-reference` option on `az appconfig kv export` becomes generally available in 2.59.0.

### App Configuration revision retention

*Azure CLI 2.76.0.*

`az appconfig create` and `az appconfig update` can set how long the store retains key-value revisions.

### App Configuration snapshot references

*Azure CLI 2.87.0.*

Use `az appconfig kv set-snapshot-reference` to store a snapshot reference as a key-value. `az appconfig kv list` supports listing the key-values from a snapshot reference.

### App Configuration snapshot transfers

In 2.52.0, `az appconfig kv export` gained `--snapshot` and `az appconfig kv import` gained `--src-snapshot`. Starting in 2.54.0, snapshot transfers restrict `--skip-features` and `--skip-keyvault`, and snapshot exports to App Service have additional validation.

### App Configuration soft delete

In 2.35.0, `az appconfig create` adds `--retention-days` and `--enable-purge-protection`. Use `az appconfig list-deleted`, `show-deleted`, `recover`, or `purge` to work with stores still in the soft-delete period.

### App Configuration tag filtering

*Azure CLI 2.75.0.*

Filter key-values by tags during import, export, listing, deletion, and restore under `az appconfig kv`. Tag filters also apply to `az appconfig revision list`.

### App Configuration timestamp offsets

*Azure CLI 2.69.0.*

The date/time arguments on `az appconfig kv restore`, `show`, and `list`, and on `az appconfig revision list`, accept explicit time zone offsets.

```sh
az appconfig kv list --name "$store" --datetime '2025-02-11T09:30:00+02:00'
```

### Application Insights link for App Configuration

*Azure CLI 2.85.0.*

`az appconfig create` and `az appconfig update` can link an Application Insights resource to the store.

### JSON comments in App Configuration

*Azure CLI 2.78.0.*

`az appconfig kv set` and `az appconfig kv import` accept JSON with comments.

## App Service and Functions

### .NET runtime settings on new Function Apps

In 2.61.0, `az functionapp create` takes `netFrameworkVersion` from the runtime stacks API. It also populates `linuxFxVersion` for .NET isolated apps on Linux Consumption.

### App Service asynchronous scaling

*Azure CLI 2.78.0.*

Set `--async-scaling-enabled` on `az appservice plan create` or `az appservice plan update` to configure asynchronous scaling.

```sh
az appservice plan update -g "$resource_group" -n "$plan" --async-scaling-enabled true
```

### App Service discovery output

*Azure CLI 2.69.0.*

`az functionapp list-flexconsumption-locations` filters regions by whether Flex Consumption is enabled for the selected subscription. Linux `az webapp list-runtimes` output drops the JBoss `_byol` entries.

### App Service Environment v2

*Azure CLI 2.73.0.*

The `az appservice ase create`, `update`, and `delete` commands drop ASEv2 support.

### App Service failure logs

*Azure CLI 2.88.0.*

Pass `--enriched-errors` to `az appservice plan create` to get detailed failure logs. Pass `--enriched-errors false` to `az webapp up` or `az webapp deploy` to suppress enriched deployment failure logs.

### App Service managed instance locations

*Azure CLI 2.82.0.*

Use `--managed-instance-enabled` on `az appservice list-locations` to find locations that support managed instances.

### App Service outbound VNet routing

*Azure CLI 2.84.0.*

With API version `2024-11-01`, `az webapp create`, `az webapp config set`, `az webapp vnet-integration add`, `az functionapp create`, and `az functionapp vnet-integration add` use the site-level outbound VNet routing property.

### App Service plan IDs in CLI output

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.92.0 restores `appServicePlanId` and removes `serverFarmId` from `az webapp show` and `list`. The corresponding `az functionapp` and `az logicapp` commands expose both fields.

### App Service plan operating system default

*Azure CLI 2.88.0.*

`az appservice plan create` defaults to Linux when `--hyper-v` is omitted. Pass `--is-linux false` for a Windows plan.

```sh
az appservice plan create -g "$resource_group" -n "$plan" --is-linux false
```

### App Service plan SKUs

*Azure CLI 2.72.0.*

`az appservice plan create` supports the `Pv4` and `Pmv4` SKU families.

### App Service registry credentials in command output

Starting in 2.0.12, App Service commands mask Docker registry passwords in their output. Scripts that need the password must get it from their credential source.

### App Service resource kind validation

Azure CLI 2.0.26 removes the `kind` check for Web Apps and Function Apps.

### App Service SCM authentication

The 2.48.1 App Service hotfix uses Basic authentication for SCM sites that support it and falls back to Entra ID authentication when Basic authentication is unavailable.

### App Service secret redaction

In 2.53.1, App Service app-setting set and delete operations redact values in their responses. In 2.54.0, redaction also covers Function App key-setting results, Web App connection-string and storage-account values, and deployment source configuration and token update results. The 2.38.2 release backports these redactions to CentOS 7 and RHEL 7.

### App Service slot identities

Azure CLI 2.0.29 introduces `az webapp identity assign` and `az functionapp identity assign`, replacing the `assign-identity` commands removed in 2.0.31. Starting in 2.0.30, both the `assign` and `show` identity commands accept a deployment slot.

```sh
az webapp identity show --resource-group "$rg" --name "$app" --slot "$slot"
```

### App Service source control sync

In 2.0.2, configuring App Service source control also triggers a sync. A script that configures the repository can therefore start a deployment during setup.

### App setting redaction warning

Starting in 2.71.0, `az webapp config appsettings set` omits the redaction warning from its output. App setting values remain redacted.

### ASE backup operations

*Azure CLI 2.74.0.*

The `az backup container`, `item`, `policy`, and `protection` command groups support ASE backup operations.

### Certificates on Flex Consumption

*Azure CLI 2.88.0.*

`az functionapp config ssl` supports site-scoped certificates for Flex Consumption apps. `az functionapp flex-migration` can migrate Linux Consumption apps that have certificates.

### Custom URLs for Web App browsing

Starting in 2.0.25, `az webapp browse` can open a Web App at a custom URL.

### Dedicated Static Web Apps SKU

Starting in 2.64.0, `az staticwebapp create` and `az staticwebapp update` accept `Dedicated` as a SKU.

### Default App Service plan

In 2.0.27, set the App Service plan default with `az configure --defaults appserviceplan="$plan"`.

### Default hostname uniqueness at deployment

*Azure CLI 2.85.0.*

Use `--domain-name-scope` on `az logicapp create` or `az webapp up` to set the scope in which the new resource's default hostname must be unique.

### Deprecation warning for `az webapp up`

Starting in 2.87.0, `az webapp up` warns that the command is planned for deprecation.

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.93.0 deprecates `az webapp up`.

### Detailed Web App deployment errors

*Azure CLI 2.86.0.*

Pass `--enriched-errors` to `az webapp up` or `az webapp deploy` to see detailed deployment failure logs.

### Docker Compose conversion to Sitecontainers

*Azure CLI 2.86.0.*

`az webapp sitecontainers convert` can migrate existing Docker Compose multi-container apps to Sitecontainers mode.

### Elastic Web App scaling limits

In 2.59.0, use `--elastic-web-app-scale-limit` on `az webapp update` or `az appservice plan update` to configure the elastic scaling limit.

### Empty always-ready instance configuration

Starting in 2.61.0, `az functionapp scale config always-ready` initializes a null `alwaysReady` property to an empty array (`[]`).

### Encryption between the web app front end and workers

*Azure CLI 2.84.0.*

Use `--end-to-end-encryption-enabled` on `az webapp create` or `az webapp update` to control encryption between the front end and workers.

### Existing Web App settings

In 2.4.0, rerunning `az webapp create` preserves the app's existing settings. In the same release, `az webapp up -g "$rg"` can create the named resource group when it is missing.

### File share validation for Web App mounts

*Azure CLI 2.71.0.*

`az webapp config storage-account add` validates that the file share exists when you add a storage mount.

### Flex Consumption container images

*2026-11-microsoft-azure-release-notes.*

In 2.93.0, set `--deployment-image` on `az functionapp create` or `az functionapp deployment config set` to deploy a container image on Flex Consumption. Read the resulting configuration with `az functionapp show` or `az functionapp deployment config show`.

### Flex Consumption location details

*Azure CLI 2.71.0.*

Use `--details` on `az functionapp list-flexconsumption-locations` for detailed output and `--runtime` to request details for a particular runtime.

```sh
az functionapp list-flexconsumption-locations --details --runtime "$runtime"
```

### Flex Consumption registry configuration during updates

*2026-11-microsoft-azure-release-notes.*

In 2.93.0, changes to scale and always-ready settings, update strategy, or identity assignments preserve registry authentication on Flex Consumption apps. For registry-based apps, manage the runtime through the container image, as `az functionapp runtime config set` reports that there is no runtime to update.

### Flex Consumption runtime selection

Azure CLI 2.59.0 defaults new Node.js Flex Consumption apps to Node.js 20 and new Python apps to Python 3.11. In 2.60.0, `az functionapp create` validates the selected Flex runtime, and `az functionapp list-flexconsumption-runtimes` lists supported versions for a region and runtime.

```sh
az functionapp list-flexconsumption-runtimes --location "$region" --runtime python
```

### Flex Consumption ZIP deployment health checks

In 2.87.0, `az functionapp deployment source config-zip` fixes a health check that could loop indefinitely after deploying to a Flex Consumption app.

*2026-11-microsoft-azure-release-notes.*

In 2.93.0, `az functionapp deployment source config-zip` checks the default hostname after deployment and disables redirects during the check.

### Flex Consumption zone redundancy

*Azure CLI 2.73.0.*

`az functionapp plan update` supports changing zone redundancy on Flex Consumption plans.

### Function App creation

Starting in 2.57.0, `az functionapp create` accepts only Functions runtime v4 and configures Application Insights with a connection string in place of an instrumentation key.

### Function App domain name scope

*Azure CLI 2.78.0.*

`az functionapp create` accepts `--domain-name-scope` to set the domain name label scope at creation.

### Function App migration to Flex Consumption

*Azure CLI 2.77.0.*

Use the `az functionapp flex-migration` command group to migrate a Consumption v1 Function App to Flex Consumption.

*2026-10-microsoft-azure-release-notes.*

Use `az functionapp flex-migration start` for an in-place upgrade from Consumption v1 to Flex Consumption. Use `az functionapp flex-migration revert` to roll back that migration.

### Function App restricted storage validation

*Azure CLI 2.70.0.*

`az functionapp create` now checks whether the selected storage account is network restricted.

### Function App runtime detection

Starting in 2.61.0, `az functionapp` commands proceed if the CLI cannot detect the runtime. The CLI suppresses runtime warnings for apps where runtime detection is inapplicable, including apps running a Docker image.

### Function App update strategy

*Azure CLI 2.87.0.*

Use `az functionapp update-strategy config set` to configure the update strategy and `az functionapp update-strategy config show` to inspect it.

### Function App ZIP deployment permissions

In 2.61.0, `az functionapp deployment source config-zip` can deploy a Function App when the caller lacks read access to `Microsoft.Web/serverFarm`.

### Function App ZIP upload contents

Version 2.78.0 fixes `az functionapp deployment source config-zip` leaving the uploaded blob empty. The upload now includes the ZIP contents.

### Functions Elastic Premium zone redundancy

*Azure CLI 2.80.0.*

`az functionapp plan create` supports zone redundancy when creating an Elastic Premium plan.

### HTTPS-only Function App slots

*Azure CLI 2.69.0.*

Enable HTTPS-only access when creating a Function App deployment slot with `--https-only true`.

```sh
az functionapp deployment slot create -g "$resource_group" -n "$function_app" --slot staging --https-only true
```

### Java runtime discovery for web apps

*Azure CLI 2.84.0.*

`az webapp list-runtimes` includes Java versions that were previously missing from the list.

### Keeping resources when deleting a Web App

Starting in 2.0.15, `az webapp delete` can retain the App Service plan, metrics, or DNS registration when it removes the app.

### Kudu deployment warmup

*Azure CLI 2.70.0.*

Use `--enable-kudu-warmup` on `az webapp up`, `az webapp deploy`, or `az webapp deployment source config-zip` to warm up Kudu before deploying.

### Linux App Service plan default

*Azure CLI 2.86.0.*

`az appservice plan create` defaults to `P0V3` for Linux web apps when `--sku` is omitted. It also supports the `PREMIUM0V3` tier for elastic scaling.

### Linux container startup logs

*Azure CLI 2.87.0.*

Use the `az webapp log startup` command group to list and view Linux container startup logs.

### Linux Web App container shells

The 2.90.0 preview of `az webapp exec` can open an interactive shell or run a command in a Linux Web App container. Use `--target kudu` to connect to the Kudu container.

```sh
az webapp exec -g "$resource_group" -n "$app" --target kudu
```

### Linux Web App containers

*Azure CLI 2.70.0.*

Use the `az webapp sitecontainers` command group to manage site containers for Linux web apps.

### Linux Web App deployment output

Starting in 2.61.0, `az webapp deploy`, `az webapp up`, and `az webapp deployment source config-zip` use the deployment status API for Linux Web App output. From 2.62.0, `deploy` and `config-zip` skip that API for slot deployments.

### Linux Web App packet captures

In 2.90.0, `az webapp troubleshoot collect network-capture` collects a bounded capture from a selected Linux App Service worker. Pass `--collect-only` to return just the capture link.

### Managed identity for Function App deployment storage

In 2.59.0, `az functionapp create` accepts `SystemAssignedIdentity` and `UserAssignedIdentity` as deployment storage authentication types for Flex Consumption apps.

### Managed identity for Web App image pulls

In 2.57.0, pass `--acr-use-identity` to `az webapp create` to configure the container app to pull its image from ACR using managed identity.

### Managed instance App Service plans

*Azure CLI 2.89.0.*

Managed instance plans lose their preview designation in `az appservice plan` and support Premium V3 SKUs `P0V3` through `P3V3` and `P1MV3` through `P5MV3`.

### Memory-intensive Isolated v2 plans

Starting in 2.61.0, `az appservice plan create` and `az appservice plan update` accept memory-intensive Isolated v2 SKUs.

### Minimum TLS cipher suite on existing web apps

Starting in 2.64.0, `az webapp config set` can set the minimum TLS cipher suite on an existing web app.

### Minimum TLS settings at web app creation

*Azure CLI 2.84.0.*

Set the minimum TLS version and cipher suite when creating a web app with `--min-tls-version` and `--min-tls-cipher-suite`.

```sh
az webapp create -g "$resource_group" -p "$plan" -n "$app"   --min-tls-version "$tls_version" --min-tls-cipher-suite "$cipher_suite"
```

### Node.js 26 runtime identifier

Azure CLI 2.90.0 changes the Node.js 26 runtime identifier used by `az webapp create` and `az webapp list-runtimes`. Refresh the value from `az webapp list-runtimes` before reusing a pinned `--runtime` argument.

### Regional availability of Web App domain names

*Azure CLI 2.78.0.*

`az webapp create` now checks regional site name availability when creating a site with a domain name label.

### Registry hosts in Web App image names

Azure CLI 2.86.0 warns when `--container-image-name` includes a registry host. Pass the image repository and tag through `--container-image-name` and the registry URL through `--container-registry-url`.

### Site-scoped Web App certificates

*Azure CLI 2.87.0.*

Use `az webapp create --site-scoped-certs` to control whether the new app uses site-scoped certificates.

### Stable App Service scaling options

*Azure CLI 2.85.0.*

The `--elastic-scale` and `--max-elastic-worker-count` options on `az appservice plan update` are now stable. The `--minimum-elastic-instance-count` and `--prewarmed-instance-count` options on `az webapp update` have also graduated from preview.

### Static routing for Web Apps

Azure CLI 2.0.12 adds the `az webapp traffic-routing` command group for configuring static traffic routing.

### Static Web App source paths

Starting in 2.35.0, `az staticwebapp create` defaults the app location to `/` and leaves the API and output locations unset. Pass `--api-location` and `--output-location` explicitly when a build needs those paths.

### Structured Web App runtime output

*Azure CLI 2.87.0.*

`az webapp list-runtimes` returns objects with `os`, `runtime`, `version`, `config`, `support`, and `end_of_life` fields. Use `--runtime` and `--support` to filter results, and remove `--linux` and `--show-runtime-details` from existing calls.

```sh
az webapp list-runtimes --query "[?os=='linux'].{runtime:runtime,version:version}"
```

*2026-11-microsoft-azure-release-notes.*

In 2.93.0, the `config` field separator in `az webapp list-runtimes` changes from `|` to `:` for Linux and Windows entries in JSON, table, and TSV output.

### Updating a Web App runtime stack

Starting in 2.60.0, use `az webapp config set --runtime` to change the runtime stack of an existing Web App.

```sh
az webapp config set -g "$resource_group" -n "$app" --runtime "$runtime"
```

### Updating existing Function App slot settings

*Azure CLI 2.83.0.*

`az functionapp config appsettings set --slot-settings` can now update existing slot settings.

### User-assigned identity for Web App image pulls

In 2.63.0, `az webapp create` and `az webapp config set` accept `--acr-identity` to select the user-assigned managed identity for ACR pulls. On an existing app, use `az webapp config set --acr-use-identity true --acr-identity "$identity_id"` with the app's resource group and name.

### Web App access restriction defaults

In 2.60.0, `az webapp config access-restriction set` accepts `--default-action` for the main site and `--scm-default-action` for the SCM site. Each option sets the action for traffic that matches no access restriction rule on that site.

```sh
az webapp config access-restriction set -g "$resource_group" -n "$app" \
  --default-action Deny --scm-default-action Deny
```

### Web app access restriction output casing

*Azure CLI 2.84.0.*

`az webapp config access-restriction show` consistently returns values in camel case. Match that casing in scripts that read its output.

### Web App access restriction updates

*2026-10-microsoft-azure-release-notes.*

`az webapp config access-restriction` preserves the rest of the site configuration when it updates access restrictions.

### Web App and Function App runtime discovery

In 2.34.0, `az webapp list-runtimes` starts listing both Linux and Windows stacks by default and deprecates `--linux` in favor of `--os` (alias `--os-type`). `az functionapp create` starts taking runtime names and versions from the service API, and `az functionapp list-runtimes` lists those choices with their compatible Functions versions.

### Web App authentication runtime argument

Remove `--runtime-version` from scripts calling `az webapp auth update` with Azure CLI 2.0.32.

### Web App basic authentication switch

In 2.58.0, `az webapp up`, `create`, and `update` accept `--basic-auth` to toggle basic authentication on the app.

```sh
az webapp update -g "$resource_group" -n "$app" --basic-auth false
```

### Web App certificate import

*Azure CLI 2.72.0.*

`az webapp config ssl import` can import a certificate without specifying a web app.

### Web App certificate resource group

In 2.0.6, Web App certificate operations use the App Service plan's resource group. When the app and plan are in different groups, look for the certificate in the plan's group.

### Web App command group migration

In 2.0.6, `az webapp` replaces `az appservice web` for managing Web Apps. Version 2.0.12 removes the old command group.

### Web App container arguments

In 2.60.0, `az webapp create` and `az webapp deployment slot create` replace `--docker-registry-server-user` and `--docker-registry-server-password` with `--container-registry-user` and `--container-registry-password`. Use `--container-image-name` and `--container-registry-url` in place of `--deployment-container-image-name`.

### Web App container image shorthand

Starting in 2.0.15, `-i` is an alias for `--docker-custom-image-name` on `az webapp config container set`.

```sh
az webapp config container set -g "$resource_group" -n "$app" -i "$image"
```

### Web App container mode conversion

*Azure CLI 2.76.0.*

Use `az webapp sitecontainers convert` to switch an existing web app between site containers and classic container mode.

### Web App creation diagnostics

In 2.90.0, pass `--enriched-errors` to `az webapp create` to get detailed logs when app creation fails.

### Web App deployment names and tags

*2026-10-microsoft-azure-release-notes.*

In Azure CLI 2.90.0, use `az webapp deploy --tag` to name a Linux Web App deployment. [Azure CLI 2.90.0 registration](https://github.com/Azure/azure-cli/blob/azure-cli-2.90.0/src/azure-cli/azure/cli/command_modules/appservice/_params.py#L1126)

Starting in Azure CLI 2.91.0, use `az webapp deploy --deploymentTag` to name a Linux Web App deployment. In 2.91.0 and 2.93.0, `--tag` is a deprecated redirect to `--deploymentTag`. [Azure CLI 2.91.0 registration](https://github.com/Azure/azure-cli/blob/azure-cli-2.91.0/src/azure-cli/azure/cli/command_modules/appservice/_params.py#L1165) · [2.93.0 registration](https://github.com/Azure/azure-cli/blob/azure-cli-2.93.0/src/azure-cli/azure/cli/command_modules/appservice/_params.py#L1189)

### Web App deployment target paths

*Azure CLI 2.78.0.*

Pass the target path directly to `az webapp deploy`. The CLI now encodes it before sending the deployment request.

### Web App deployment token audience

*Azure CLI 2.78.0.*

`az webapp deploy` now requests a token for the App Service audience.

### Web App details across a subscription

Starting in 2.61.0, `az webapp list --show-details` works at subscription scope with the resource group omitted.

### Web App domain name scope

*Azure CLI 2.76.0.*

Pass `--domain-name-scope` to `az webapp create` to set the domain name label scope at site creation.

### Web App egress connections

*2026-11-microsoft-azure-release-notes.*

In 2.93.0, use `az webapp config egress` to query or toggle egress on a web app or deployment slot. The `connection add`, `connection show`, and `connection remove` subcommands manage named connections with setting references and managed identity options.

### Web App platform release channel

*Azure CLI 2.85.0.*

Use `--platform-release-channel` on `az webapp update` to set the app's platform release channel.

### Web App remote SSH connections

*Azure CLI 2.72.0.*

`az webapp create-remote-connection` now prints the SSH command for connecting through the tunnel it opens.

### Web App secure build diagnostics

*2026-10-microsoft-azure-release-notes.*

Pass `--show-secure-build` to `az webapp deploy` to show the secure build summary after deploying. Use `az webapp secure-build show --rescan` to run a fresh dependency analysis.

### Web App service tag validation

Starting in 2.64.0, `az webapp config access-restriction add` and `az webapp config access-restriction remove` can skip the CLI's service tag validation.

### Web App setting mutation output

Version 2.0.15 changes the output of `az webapp config appsettings set` and `az webapp config appsettings delete` in a breaking way. Recheck JSON queries and parsers that consume either response when upgrading to this release.

### Web App site configuration keys

In 2.90.0, `az webapp config set --generic-configurations` applies camelCase site configuration properties such as `webJobsEnabled` that earlier releases could silently drop.

### Web App slot log streaming

Version 2.0.25 fixes slot selection in `az webapp log tail`. Pass the deployment slot explicitly to stream its logs.

```sh
az webapp log tail --resource-group "$resource_group" --name "$app" --slot "$slot"
```

### Web App slot VNet integration

*Azure CLI 2.71.0.*

`az webapp deployment slot create` copies the VNet integration settings of the source slot when creating a slot from it.

### Web App snapshots in a paired region

In 2.71.0, `az webapp snapshot restore` can restore a backup to a paired region in cases that previously failed with `no resource group found`.

### Web app startup diagnostics

*Azure CLI 2.89.0.*

`az webapp troubleshoot status` includes data from the most recent application startup attempt.

### Web App worker count validation

*Azure CLI 2.74.0.*

`az webapp config set` now submits the worker count without checking it locally. Scripts that relied on a local validation error should account for validation by the service.

### Web App ZIP deployment command migration

Azure CLI 2.59.0 deprecates `az webapp deployment source config-zip`. Use `az webapp deploy` for ZIP deployment.

### Web Apps using plans in another resource group

Starting in 2.0.17, the resource group for a new Web App can differ from the resource group of its App Service plan. The CLI can provision the app while leaving the plan in its own group.

### Windows and container Web App logging flags

In 2.0.21, `az webapp log config` removes the `storage` value for `--web-server-logging` and adds `--docker-container-logging` to configure container logging.

### Windows Web App Node.js version

In 2.0.12, `az webapp config update` removes `--node-version` for Windows apps. Set the version with `az webapp config appsettings set -g "$rg" -n "$app" --settings WEBSITE_NODE_DEFAULT_VERSION="$node_version"`.

### ZIP deployment of Go functions

*Azure CLI 2.87.0.*

`az functionapp deployment source config-zip` can deploy Go apps on Flex Consumption without failing on a missing `FUNCTIONS_WORKER_RUNTIME` key.

### Zone redundancy for new Flex Consumption apps

In 2.66.0, `az functionapp create` adds `--zone-redundant` for creating a zone-redundant Flex Consumption app.

## Cognitive Services and Foundry

### Cognitive Services account and project connections

*Azure CLI 2.80.0.*

Use `az cognitiveservices account connection` for account-scoped connections and `az cognitiveservices account project connection` for project-scoped connections.

### Cognitive Services account kind conversion

*Azure CLI 2.78.0.*

Use `az cognitiveservices account update --kind` to convert between `OpenAI` and `AIServices`.

```sh
az cognitiveservices account update -g "$resource_group" -n "$account" --kind AIServices
```

### Cognitive Services account projects

*Azure CLI 2.80.0.*

Use the `az cognitiveservices account project` command group to manage projects under a Cognitive Services account.

### Cognitive Services compute clusters

*Azure CLI 2.89.0.*

Use the `az cognitiveservices account compute` command group to manage compute cluster resources for an account.

### Cognitive Services project management

*Azure CLI 2.78.0.*

Pass `--allow-project-management` to `az cognitiveservices account create` to allow project management on the new account.

### Hosted agent command deprecation notice

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.92.0 announces the deprecation of the hosted agent commands under `az cognitiveservices agent`.

### Hosted agent console logs and startup timeout

*Azure CLI 2.83.0.*

Use `az cognitiveservices agent logs show` to stream a hosted agent's console logs. The `agent create` and `agent start` commands accept `--show-logs`, and `agent start` also accepts `--timeout` to control how long it waits for startup.

### Hosted Foundry agent deployment

*Azure CLI 2.82.0.*

`az cognitiveservices agent create` can create and deploy a hosted Foundry agent.

## Service connections and SignalR

### App Configuration extension for AKS connections

In 2.66.0, pass `--use-appconfig-extension` on `az aks connection create appconfig` to use the App Configuration extension for the connection.

### MongoDB Atlas Service Connector target

*Azure CLI 2.73.0.*

`az webapp connection create mongodb-atlas` creates a Service Connector connection from a web app to MongoDB Atlas.

### Neon Postgres connections

*Azure CLI 2.71.0.*

Use the `neon-postgres` target under Service Connector's `connection create` commands to connect to Neon Postgres Serverless.

### Service Connector configuration in App Configuration

Starting in 2.60.0, Service Connector can store connection settings in App Configuration when you create or update a connection from a Web App, Container App, or Spring app. This is supported by the `az webapp connection`, `az containerapp connection`, and `az spring connection` command groups.

### SignalR IP network rules

Starting in 2.66.0, use `az signalr network-rule ip-rule add` and `az signalr network-rule ip-rule remove` to change IP rules on an existing SignalR service.

### SignalR service and replica settings

In 2.66.0, `az signalr update` can set `clientCertificate`, `disableLocalAuth`, and `enableRegionEndpoint`. Use `az signalr replica update` to set `enableRegionEndpoint` or change `unitCount` on a replica.

### System-assigned identity for Container App Redis connections

*Azure CLI 2.70.0.*

Use `--system-identity` on `az containerapp connection create redis` to configure the connection with the container app's system-assigned managed identity.

### System-assigned identity for Web App Redis connections

*Azure CLI 2.69.0.*

Use `--system-identity` on `az webapp connection create redis` to configure the connection with the web app's system-assigned managed identity.

### Web App Fabric SQL connections

*Azure CLI 2.70.0.*

`az webapp connection create fabric-sql` supports interactive setup and accepts `--fabric-workspace-uuid` and `--fabric-sql-db-uuid` for the workspace and database UUIDs.
