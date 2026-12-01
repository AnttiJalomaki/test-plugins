# Compute and application platform

Attribution labels identify source sections. Product versions stated in the guidance determine its applicability.

## AI and Cognitive Services

### AKS hosting for Cognitive Services agents

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, `az cognitiveservices account create` supports using your own AKS cluster to host agents.

### Cognitive Services account and project connections

*Attribution: `2.80.0`.*

Use `az cognitiveservices account connection` for account-scoped connections and `az cognitiveservices account project connection` for project-scoped connections.

### Cognitive Services account kind conversion

*Attribution: `2.78.0`.*

Use `az cognitiveservices account update --kind` to convert between `OpenAI` and `AIServices`.

```sh
az cognitiveservices account update -g "$resource_group" -n "$account" --kind AIServices
```

### Cognitive Services account projects

*Attribution: `2.80.0`.*

Use the `az cognitiveservices account project` command group to manage projects under a Cognitive Services account.

### Cognitive Services compute clusters

*Attribution: `2.89.0`.*

Use the `az cognitiveservices account compute` command group to manage compute cluster resources for an account.

### Cognitive Services project management

*Attribution: `2.78.0`.*

Pass `--allow-project-management` to `az cognitiveservices account create` to allow project management on the new account.

### Hosted agent command deprecation notice

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.92.0 announces the deprecation of the hosted agent commands under `az cognitiveservices agent`.

### Hosted agent console logs and startup timeout

*Attribution: `2.83.0`.*

Use `az cognitiveservices agent logs show` to stream a hosted agent's console logs. The `agent create` and `agent start` commands accept `--show-logs`, and `agent start` also accepts `--timeout` to control how long it waits for startup.

### Hosted Foundry agent deployment

*Attribution: `2.82.0`.*

`az cognitiveservices agent create` can create and deploy a hosted Foundry agent.

## API Management

### API Management backend services

*Attribution: `2.85.0`.*

Use the `az apim backend` command group to manage API Management backend services.

### API version retirements

*Attribution: `api-management-breaking-changes`.*

API Management retired a set of API versions on June 1, 2024. Check version-pinned automation against the affected versions. [API version retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/api-version-retirement-sep-2023)

### Built-in analytics dashboard retirement

*Attribution: `api-management-breaking-changes`.*

The breaking-change index lists March 15, 2027 as the retirement date for the API Management built-in analytics dashboard. [Analytics dashboard retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/analytics-dashboard-retirement-march-2027)

### Built-in Git repository retirement

*Attribution: `api-management-breaking-changes`.*

The API Management Git repository retired on March 15, 2025, affecting configuration workflows that push to or pull from the service's built-in repository.

### CAPTCHA endpoint change

*Attribution: `api-management-breaking-changes`.*

The CAPTCHA endpoint changed on September 30, 2025. Check endpoint-specific network allowlists against the change. [CAPTCHA endpoint notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/captcha-endpoint-change-sep-2025)

### Developer portal ADAL retirement

*Attribution: `api-management-adal-retirement`.*

On September 30, 2025, ADAL-based sign-in and sign-up with Entra ID or Azure AD B2C stopped working in the built-in API Management developer portal.

To migrate to MSAL, switch the developer portal redirect URIs in the app registration to the **Single-page application** platform. In the API Management service, open **Identities**, select the Entra ID or Azure Active Directory B2C provider, set **Client library** to **MSAL**, select **Update**, and republish the developer portal.

### Direct management API retirement

*Attribution: `api-management-breaking-changes`.*

The direct management API retired on March 15, 2025. [Direct management API retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/direct-management-api-retirement-march-2025)

### Global Azure stv1 platform retirement

*Attribution: `api-management-retirements`.*

The API Management `stv1` platform in global Azure retired on August 31, 2024. [Global Azure stv1 retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/stv1-platform-retirement-august-2024)

### Legacy developer portal retirement

*Attribution: `api-management-retirements`.*

The deprecated API Management developer portal retired on October 31, 2023. [Developer portal customization](https://learn.microsoft.com/en-us/azure/api-management/api-management-customize-styles)

### Managed certificate suspension

*Attribution: `api-management-breaking-changes`.*

The breaking-change index lists a managed certificate suspension from August 15, 2025 through March 15, 2026. [Managed certificate suspension notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/managed-certificates-suspension-august-2025)

### Metrics retirements

*Attribution: `api-management-breaking-changes`.*

The August 31, 2023 metrics retirement affects alerts and dashboards that use the retired metrics. [Metrics retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/metrics-retirement-aug-2023)

### Migrate direct management API callers

*Attribution: `api-management-direct-api-retirement`.*

Replace calls to `https://<service-name>.management.azure-api.net` in management automation with equivalent Resource Manager REST API operations. [API Management REST API](https://learn.microsoft.com/en-us/rest/api/apimanagement)

Use the discovery tool to find Developer, Basic, Standard, and Premium instances where the direct API was enabled, then disable the setting on those instances (it was off by default). [Discovery tool](https://github.com/simonkurtz-MSFT/api-management-discover-direct-management-api-status)

### Resource provider source IP changes

*Attribution: `api-management-breaking-changes`.*

API Management resource provider source IPs changed on March 31 and September 30, 2023. If network rules allowlist those IPs, check the rules against both updates. [March update](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/rp-source-ip-address-change-mar-2023) · [September update](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/rp-source-ip-address-change-sep-2023)

### Self-hosted gateway v0 and v1 retirement

*Attribution: `api-management-breaking-changes`.*

The v0 and v1 self-hosted gateways retired on October 1, 2023.

### Sovereign cloud stv1 retirement

*Attribution: `api-management-breaking-changes`.*

The `stv1` platform retirement date for Azure Government and Azure in China was February 24, 2025.

### TLS 1.0 and 1.1 retirement

*Attribution: `api-management-breaking-changes`.*

The breaking-change index lists October 31, 2025 as the API Management retirement date for TLS 1.0 and TLS 1.1. [TLS retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/tls-versions-retirement-oct-2025)

### Trusted service connectivity retirement

*Attribution: `api-management-breaking-changes`.*

The breaking-change index lists March 15, 2026 as the retirement date for trusted service connectivity. [Trusted service connectivity retirement notice](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/trusted-service-connectivity-retirement-march-2026)

### Workspace preview breaking changes

*Attribution: `api-management-breaking-changes`.*

Workspace preview deployments had two breaking-change dates, June 14, 2024 and March 31, 2025. Check configurations created during the preview against both notices. [June 2024 changes](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/workspaces-breaking-changes-june-2024) · [March 2025 changes](https://learn.microsoft.com/en-us/azure/api-management/breaking-changes/workspaces-breaking-changes-march-2025)

## App Service and Web Apps

### App Service asynchronous scaling

*Attribution: `2.78.0`.*

Set `--async-scaling-enabled` on `az appservice plan create` or `az appservice plan update` to configure asynchronous scaling.

```sh
az appservice plan update -g "$resource_group" -n "$plan" --async-scaling-enabled true
```

### App Service Environment v2

*Attribution: `2.73.0`.*

The `az appservice ase create`, `update`, and `delete` commands drop ASEv2 support.

### App Service failure logs

*Attribution: `2.88.0`.*

Pass `--enriched-errors` to `az appservice plan create` to get detailed failure logs. Pass `--enriched-errors false` to `az webapp up` or `az webapp deploy` to suppress enriched deployment failure logs.

### App Service managed instance locations

*Attribution: `2.82.0`.*

Use `--managed-instance-enabled` on `az appservice list-locations` to find locations that support managed instances.

### App Service outbound VNet routing

*Attribution: `2.84.0`.*

With API version `2024-11-01`, `az webapp create`, `az webapp config set`, `az webapp vnet-integration add`, `az functionapp create`, and `az functionapp vnet-integration add` use the site-level outbound VNet routing property.

### App Service plan IDs in CLI output

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.92.0 restores `appServicePlanId` and removes `serverFarmId` from `az webapp show` and `list`. The corresponding `az functionapp` and `az logicapp` commands expose both fields.

### App Service plan operating system default

*Attribution: `2.88.0`.*

`az appservice plan create` defaults to Linux when `--hyper-v` is omitted. Pass `--is-linux false` for a Windows plan.

```sh
az appservice plan create -g "$resource_group" -n "$plan" --is-linux false
```

### App Service plan SKUs

*Attribution: `2.72.0`.*

`az appservice plan create` supports the `Pv4` and `Pmv4` SKU families.

### App Service resource kind validation

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.26 removes the `kind` check for Web Apps and Function Apps.

### App Service SCM authentication

*Attribution: `azure-cli-release-notes-part-002`.*

The 2.48.1 App Service hotfix uses Basic authentication for SCM sites that support it and falls back to Entra ID authentication when Basic authentication is unavailable.

### App Service secret redaction

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.53.1, App Service app-setting set and delete operations redact values in their responses. In 2.54.0, redaction also covers Function App key-setting results, Web App connection-string and storage-account values, and deployment source configuration and token update results. The 2.38.2 release backports these redactions to CentOS 7 and RHEL 7.

### App Service slot identities

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.29 introduces `az webapp identity assign` and `az functionapp identity assign`, replacing the `assign-identity` commands removed in 2.0.31. Starting in 2.0.30, both the `assign` and `show` identity commands accept a deployment slot.

```sh
az webapp identity show --resource-group "$rg" --name "$app" --slot "$slot"
```

### App Service source control sync

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-005`.*

In 2.0.2, configuring App Service source control also triggers a sync. A script that configures the repository can therefore start a deployment during setup.

### App setting redaction warning

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

Starting in 2.71.0, `az webapp config appsettings set` omits the redaction warning from its output. App setting values remain redacted.

### Custom URLs for Web App browsing

*Attribution: `microsoft-azure-2.90.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.25, `az webapp browse` can open a Web App at a custom URL.

### Dedicated Static Web Apps SKU

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az staticwebapp create` and `az staticwebapp update` accept `Dedicated` as a SKU.

### Default App Service plan

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.27, set the App Service plan default with `az configure --defaults appserviceplan="$plan"`.

### Deprecation warning for `az webapp up`

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-001`.*

Starting in 2.87.0, `az webapp up` warns that the command is planned for deprecation.

### Detailed Web App deployment errors

*Attribution: `2.86.0`.*

Pass `--enriched-errors` to `az webapp up` or `az webapp deploy` to see detailed deployment failure logs.

### Docker Compose conversion to Sitecontainers

*Attribution: `2.86.0`.*

`az webapp sitecontainers convert` can migrate existing Docker Compose multi-container apps to Sitecontainers mode.

### Elastic Web App scaling limits

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

In 2.59.0, use `--elastic-web-app-scale-limit` on `az webapp update` or `az appservice plan update` to configure the elastic scaling limit.

### Encryption between the web app front end and workers

*Attribution: `2.84.0`.*

Use `--end-to-end-encryption-enabled` on `az webapp create` or `az webapp update` to control encryption between the front end and workers.

### Existing Web App settings

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.4.0, rerunning `az webapp create` preserves the app's existing settings. In the same release, `az webapp up -g "$rg"` can create the named resource group when it is missing.

### File share validation for Web App mounts

*Attribution: `2.71.0`.*

`az webapp config storage-account add` validates that the file share exists when you add a storage mount.

### Java runtime discovery for web apps

*Attribution: `2.84.0`.*

`az webapp list-runtimes` includes Java versions that were previously missing from the list.

### Keeping resources when deleting a Web App

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.15, `az webapp delete` can retain the App Service plan, metrics, or DNS registration when it removes the app.

### Kudu deployment warmup

*Attribution: `2.70.0`.*

Use `--enable-kudu-warmup` on `az webapp up`, `az webapp deploy`, or `az webapp deployment source config-zip` to warm up Kudu before deploying.

### Linux App Service plan default

*Attribution: `2.86.0`.*

`az appservice plan create` defaults to `P0V3` for Linux web apps when `--sku` is omitted. It also supports the `PREMIUM0V3` tier for elastic scaling.

### Linux container startup logs

*Attribution: `2.87.0`.*

Use the `az webapp log startup` command group to list and view Linux container startup logs.

### Linux Web App container shells

*Attribution: `azure-cli-release-notes-part-001`.*

The 2.90.0 preview of `az webapp exec` can open an interactive shell or run a command in a Linux Web App container. Use `--target kudu` to connect to the Kudu container.

```sh
az webapp exec -g "$resource_group" -n "$app" --target kudu
```

### Linux Web App containers

*Attribution: `2.70.0`.*

Use the `az webapp sitecontainers` command group to manage site containers for Linux web apps.

### Linux Web App deployment output

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az webapp deploy`, `az webapp up`, and `az webapp deployment source config-zip` use the deployment status API for Linux Web App output. From 2.62.0, `deploy` and `config-zip` skip that API for slot deployments.

### Linux Web App packet captures

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, `az webapp troubleshoot collect network-capture` collects a bounded capture from a selected Linux App Service worker. Pass `--collect-only` to return just the capture link.

### Managed identity for Web App image pulls

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.57.0, pass `--acr-use-identity` to `az webapp create` to configure the container app to pull its image from ACR using managed identity.

### Managed instance App Service plans

*Attribution: `2.89.0`.*

Managed instance plans lose their preview designation in `az appservice plan` and support Premium V3 SKUs `P0V3` through `P3V3` and `P1MV3` through `P5MV3`.

### Memory-intensive Isolated v2 plans

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az appservice plan create` and `az appservice plan update` accept memory-intensive Isolated v2 SKUs.

### Minimum TLS cipher suite on existing web apps

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az webapp config set` can set the minimum TLS cipher suite on an existing web app.

### Minimum TLS settings at web app creation

*Attribution: `2.84.0`.*

Set the minimum TLS version and cipher suite when creating a web app with `--min-tls-version` and `--min-tls-cipher-suite`.

```sh
az webapp create -g "$resource_group" -p "$plan" -n "$app"   --min-tls-version "$tls_version" --min-tls-cipher-suite "$cipher_suite"
```

### MongoDB Atlas Service Connector target

*Attribution: `2.73.0`.*

`az webapp connection create mongodb-atlas` creates a Service Connector connection from a web app to MongoDB Atlas.

### Naming Web App deployments

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In Azure CLI 2.90.0, use `az webapp deploy --tag` to name a Linux Web App deployment. See the 2.91.0 option below when upgrading. [Azure CLI 2.90.0 registration](https://github.com/Azure/azure-cli/blob/azure-cli-2.90.0/src/azure-cli/azure/cli/command_modules/appservice/_params.py#L1126)

```sh
az webapp deploy -g "$resource_group" -n "$app" --src-path app.zip --tag "$release_name"
```

### Node.js 26 runtime identifier

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.90.0 changes the Node.js 26 runtime identifier used by `az webapp create` and `az webapp list-runtimes`. Refresh the value from `az webapp list-runtimes` before reusing a pinned `--runtime` argument.

### Regional availability of Web App domain names

*Attribution: `2.78.0`.*

`az webapp create` now checks regional site name availability when creating a site with a domain name label.

### Service Connector configuration in App Configuration

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-001`.*

Starting in 2.60.0, Service Connector can store connection settings in App Configuration when you create or update a connection from a Web App, Container App, or Spring app. This is supported by the `az webapp connection`, `az containerapp connection`, and `az spring connection` command groups.

### Site-scoped Web App certificates

*Attribution: `2.87.0`.*

Use `az webapp create --site-scoped-certs` to control whether the new app uses site-scoped certificates.

### Stable App Service scaling options

*Attribution: `2.85.0`.*

The `--elastic-scale` and `--max-elastic-worker-count` options on `az appservice plan update` are now stable. The `--minimum-elastic-instance-count` and `--prewarmed-instance-count` options on `az webapp update` have also graduated from preview.

### Static routing for Web Apps

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.12 adds the `az webapp traffic-routing` command group for configuring static traffic routing.

### Static Web App source paths

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.35.0, `az staticwebapp create` defaults the app location to `/` and leaves the API and output locations unset. Pass `--api-location` and `--output-location` explicitly when a build needs those paths.

### Structured Web App runtime output

*Attribution: `2.87.0`.*

`az webapp list-runtimes` returns objects with `os`, `runtime`, `version`, `config`, `support`, and `end_of_life` fields. Use `--runtime` and `--support` to filter results, and remove `--linux` and `--show-runtime-details` from existing calls.

```sh
az webapp list-runtimes --query "[?os=='linux'].{runtime:runtime,version:version}"
```

### System-assigned identity for Web App Redis connections

*Attribution: `2.69.0`.*

Use `--system-identity` on `az webapp connection create redis` to configure the connection with the web app's system-assigned managed identity.

### Updating a Web App runtime stack

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Starting in 2.60.0, use `az webapp config set --runtime` to change the runtime stack of an existing Web App.

```sh
az webapp config set -g "$resource_group" -n "$app" --runtime "$runtime"
```

### User-assigned identity for Web App image pulls

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.63.0, `az webapp create` and `az webapp config set` accept `--acr-identity` to select the user-assigned managed identity for ACR pulls. On an existing app, use `az webapp config set --acr-use-identity true --acr-identity "$identity_id"` with the app's resource group and name.

### Web App access restriction defaults

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

In 2.60.0, `az webapp config access-restriction set` accepts `--default-action` for the main site and `--scm-default-action` for the SCM site. Each option sets the action for traffic that matches no access restriction rule on that site.

```sh
az webapp config access-restriction set -g "$resource_group" -n "$app" \
  --default-action Deny --scm-default-action Deny
```

### Web app access restriction output casing

*Attribution: `2.84.0`.*

`az webapp config access-restriction show` consistently returns values in camel case. Match that casing in scripts that read its output.

### Web App access restriction updates

*Attribution: `2026-10-microsoft-azure-release-notes`.*

`az webapp config access-restriction` preserves the rest of the site configuration when it updates access restrictions.

### Web App and Function App runtime discovery

*Attribution: `azure-cli-release-notes-part-003`.*

In 2.34.0, `az webapp list-runtimes` starts listing both Linux and Windows stacks by default and deprecates `--linux` in favor of `--os` (alias `--os-type`). `az functionapp create` starts taking runtime names and versions from the service API, and `az functionapp list-runtimes` lists those choices with their compatible Functions versions.

### Web App authentication runtime argument

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Remove `--runtime-version` from scripts calling `az webapp auth update` with Azure CLI 2.0.32.

### Web App basic authentication switch

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.58.0, `az webapp up`, `create`, and `update` accept `--basic-auth` to toggle basic authentication on the app.

```sh
az webapp update -g "$resource_group" -n "$app" --basic-auth false
```

### Web App certificate import

*Attribution: `2.72.0`.*

`az webapp config ssl import` can import a certificate without specifying a web app.

### Web App certificate resource group

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

In 2.0.6, Web App certificate operations use the App Service plan's resource group. When the app and plan are in different groups, look for the certificate in the plan's group.

### Web App command deprecation

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.93.0 deprecates `az webapp up`.

### Web App command group migration

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.6, `az webapp` replaces `az appservice web` for managing Web Apps. Version 2.0.12 removes the old command group.

### Web App container arguments

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

In 2.60.0, `az webapp create` and `az webapp deployment slot create` replace `--docker-registry-server-user` and `--docker-registry-server-password` with `--container-registry-user` and `--container-registry-password`. Use `--container-image-name` and `--container-registry-url` in place of `--deployment-container-image-name`.

### Web App container image shorthand

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.15, `-i` is an alias for `--docker-custom-image-name` on `az webapp config container set`.

```sh
az webapp config container set -g "$resource_group" -n "$app" -i "$image"
```

### Web App container mode conversion

*Attribution: `2.76.0`.*

Use `az webapp sitecontainers convert` to switch an existing web app between site containers and classic container mode.

### Web App creation diagnostics

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.90.0, pass `--enriched-errors` to `az webapp create` to get detailed logs when app creation fails.

### Web App deployment tags

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Starting in Azure CLI 2.91.0, use `az webapp deploy --deploymentTag` to name a Linux Web App deployment. In 2.91.0 and 2.93.0, `--tag` is a deprecated redirect to `--deploymentTag`. [Azure CLI 2.91.0 registration](https://github.com/Azure/azure-cli/blob/azure-cli-2.91.0/src/azure-cli/azure/cli/command_modules/appservice/_params.py#L1165) · [2.93.0 registration](https://github.com/Azure/azure-cli/blob/azure-cli-2.93.0/src/azure-cli/azure/cli/command_modules/appservice/_params.py#L1189)

### Web App deployment target paths

*Attribution: `2.78.0`.*

Pass the target path directly to `az webapp deploy`. The CLI now encodes it before sending the deployment request.

### Web App deployment token audience

*Attribution: `2.78.0`.*

`az webapp deploy` now requests a token for the App Service audience.

### Web App details across a subscription

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az webapp list --show-details` works at subscription scope with the resource group omitted.

### Web App domain name scope

*Attribution: `2.76.0`.*

Pass `--domain-name-scope` to `az webapp create` to set the domain name label scope at site creation.

### Web App egress connections

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, use `az webapp config egress` to query or toggle egress on a web app or deployment slot. The `connection add`, `connection show`, and `connection remove` subcommands manage named connections with setting references and managed identity options.

### Web App Fabric SQL connections

*Attribution: `2.70.0`.*

`az webapp connection create fabric-sql` supports interactive setup and accepts `--fabric-workspace-uuid` and `--fabric-sql-db-uuid` for the workspace and database UUIDs.

### Web App platform release channel

*Attribution: `2.85.0`.*

Use `--platform-release-channel` on `az webapp update` to set the app's platform release channel.

### Web App remote SSH connections

*Attribution: `2.72.0`.*

`az webapp create-remote-connection` now prints the SSH command for connecting through the tunnel it opens.

### Web App runtime config separator

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, the `config` field separator in `az webapp list-runtimes` changes from `|` to `:` for Linux and Windows entries in JSON, table, and TSV output.

### Web App secure build diagnostics

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Pass `--show-secure-build` to `az webapp deploy` to show the secure build summary after deploying. Use `az webapp secure-build show --rescan` to run a fresh dependency analysis.

### Web App service tag validation

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az webapp config access-restriction add` and `az webapp config access-restriction remove` can skip the CLI's service tag validation.

### Web App setting mutation output

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Version 2.0.15 changes the output of `az webapp config appsettings set` and `az webapp config appsettings delete` in a breaking way. Recheck JSON queries and parsers that consume either response when upgrading to this release.

### Web App site configuration keys

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, `az webapp config set --generic-configurations` applies camelCase site configuration properties such as `webJobsEnabled` that earlier releases could silently drop.

### Web App slot log streaming

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Version 2.0.25 fixes slot selection in `az webapp log tail`. Pass the deployment slot explicitly to stream its logs.

```sh
az webapp log tail --resource-group "$resource_group" --name "$app" --slot "$slot"
```

### Web App slot VNet integration

*Attribution: `2.71.0`.*

`az webapp deployment slot create` copies the VNet integration settings of the source slot when creating a slot from it.

### Web App snapshots in a paired region

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.71.0, `az webapp snapshot restore` can restore a backup to a paired region in cases that previously failed with `no resource group found`.

### Web app startup diagnostics

*Attribution: `2.89.0`.*

`az webapp troubleshoot status` includes data from the most recent application startup attempt.

### Web App worker count validation

*Attribution: `2.74.0`.*

`az webapp config set` now submits the worker count without checking it locally. Scripts that relied on a local validation error should account for validation by the service.

### Web App ZIP deployment command migration

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.59.0 deprecates `az webapp deployment source config-zip`. Use `az webapp deploy` for ZIP deployment.

### Web Apps using plans in another resource group

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.17, the resource group for a new Web App can differ from the resource group of its App Service plan. The CLI can provision the app while leaving the plan in its own group.

### Windows and container Web App logging flags

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

In 2.0.21, `az webapp log config` removes the `storage` value for `--web-server-logging` and adds `--docker-container-logging` to configure container logging.

### Windows Web App Node.js version

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.12, `az webapp config update` removes `--node-version` for Windows apps. Set the version with `az webapp config appsettings set -g "$rg" -n "$app" --settings WEBSITE_NODE_DEFAULT_VERSION="$node_version"`.

## Azure Maps

### Default SKU for Maps accounts

*Attribution: `2.84.0`.*

`az maps account create` selects a default SKU when `--sku` is omitted.

## Batch

### Automatic OS upgrades for Batch pools

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.60.0, `az batch pool create` accepts `--upgrade-policy-mode` and `--enable-auto-os-upgrade` to configure automatic OS upgrades. Use `--use-rolling-upgrade-policy` to apply the rolling policy, `--defer-os-rolling-upgrade` to defer upgrades on nodes running tasks, and `--max-batch-instance-percent` to limit the share of nodes upgraded in each batch.

### Batch AI cluster setup from the command line

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-005`.*

In 2.0.31, `az batchai cluster create` can take a node setup task on the command line. The release also adds cluster creation options for a subnet and a custom image.

### Batch AI file server user name

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.31, replace `--admin-user-name` with `--user-name` on `az batchai file-server create`.

### Batch AI job monitoring

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.31, move `az batchai job stream-file` and `az batchai job list-files` calls under `az batchai job file`. Streaming stops when the job succeeds, fails, is terminated, or is deleted, and `az batchai job wait` waits for completion and reports the job's exit code.

### Batch AI job output paths

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-005`.*

The `2018-03-01` Batch AI API supported by CLI 2.0.31 reports a job-specific path segment and can list files in output subfolders.

### Batch AI job-scoped filesystem mounts

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-005`.*

In Azure CLI 2.0.31, Batch AI jobs can mount filesystems at job scope through command-line arguments or a job configuration file. The `2018-03-01` API used by this release also supports secret values for job environment variables.

### Batch AI managed NFS caching

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.31, Batch AI accepts a cache type on the command line for a managed NFS file server.

### Batch AI short options

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-005`.*

In 2.0.21, `az batchai file-server create` accepts `-s` for `--vm-size`, and `az batchai job create` accepts `-r` for `--cluster-name`.

### Batch AI SSH keys at creation

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-005`.*

In 2.0.31, `az batchai cluster create` and `az batchai file-server create` both accept `--generate-ssh-keys`, so provisioning can generate keys during resource creation.

### Batch AI storage credentials

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.31, Batch AI mount configurations can omit credentials for Azure file shares and blob containers. The CLI fills them from a storage account key supplied on the command line or in the environment, or retrieves the key if the account belongs to the current subscription.

### Batch application package uploads

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Version 2.78.0 fixes `az batch application package create` so it uploads the package blob when creating an application package.

### Batch authentication and endpoint handling

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.13, the Batch account endpoint accepts an optional `https://` prefix. In 2.0.25, the Batch login command starts returning authentication details in its output.

### Batch command and option removals

*Attribution: `2.69.0`.*

The `az batch certificate` commands `create`, `list`, `show`, and `delete` and the `az batch node` commands `reimage` and `remote-desktop` were removed. Remove `--application-licenses`, `--certificate-references`, `--os-family`, and `--os-version` from `az batch pool create` calls and `--certificate-references` from `az batch pool set` and `reset` calls.

### Batch Extensions installation

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-005`.*

Version 2.0.19 moves Batch Extensions from the component model to the `az extension` model. Update scripts that install Batch Extensions before running Batch extension commands.

### Batch job and schedule options

*Attribution: `2.69.0`.*

Use `--job-manager-task-application-package-references` on both `az batch job create` and `az batch job-schedule create`. Job creation also takes `--on-all-tasks-complete`, schedule creation takes `--job-metadata` and `--job-manager-task-environment-settings`, and schedule `set` and `reset` take `--job-max-task-retry-count` and `--job-max-wall-clock-time`.

### Batch job task count output

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.17.0, `az batch job task-counts` nests task counts under `taskCounts` and also returns `taskSlotCounts`. Update queries that read counts at the top level, for example to `--query taskCounts`.

### Batch pool creation flag removal

*Attribution: `2.80.0`; `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.93.0 stops accepting `--resource-tags` on `az batch pool create`. Version 2.80.0 had listed it as removed while still accepting it.

### Batch pool image resource IDs

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.19, `az batch pool create --image "$image_id"` accepts an ARM image resource ID for a pool using virtual machine configuration. Marketplace image references in `publisher:offer:sku:version` format remain supported.

### Batch pool node counts

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.12, `az batch pool create` renames `--target-dedicated` to `--target-dedicated-nodes` and exposes the low-priority node count separately through `--target-low-priority-nodes`.

### Batch pool start tasks and node communication

*Attribution: `2.69.0`.*

`az batch pool create` accepts `--start-task-environment-settings` and `--start-task-max-task-retry-count`. `az batch pool reset` accepts `--start-task-resource-files` and `--target-node-communication-mode`.

### Batch pool startup and auto-user scope

*Attribution: `azure-cli-release-notes-part-004`.*

The September 10, 2019 release changes `az batch pool create` to default `--start-task-wait-for-success` to `true`. It also defaults `AutoUserSpecification.Scope` to `Pool` on both Windows and Linux, so specify task scope in the `--json-file` payload if tasks should retain the previous Windows default.

### Batch pool VM sizes without temporary disks

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.58.0, `az batch pool create` supports Batch node agent SKUs without temporary disks through `--caching`, `--disk-size-gb`, `--write-accelerator-enabled`, and `--storage-account-type`.

### Batch rolling upgrade limits and rollback

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.60.0, `az batch pool create` accepts `--max-unhealthy-instance-percent` for the entire pool and `--max-unhealthy-upgraded-instance-percent` for upgraded VMs. Use `--pause-time-between-batches`, `--enable-cross-zone-upgrade`, and `--prioritize-unhealthy-instances` to control scheduling, `--rollback-failed-instances-on-policy-breach` to revert failed instances on a rolling policy violation, and `--disable-auto-rollback` to disable automatic OS image rollback.

### Batch task lists larger than 100

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

In 2.0.13, the Batch CLI can add a list of more than 100 tasks to a job. Scripts submitting task lists with the CLI can pass a larger list without splitting it at 100.

### Initial size for autoscaling Batch AI clusters

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.31, Batch AI cluster creation can set the initial node count for a cluster configured to autoscale.

### JSON request files for Batch operations

*Attribution: `2.69.0`.*

Pass `--json-file` to `az batch job disable`, `az batch node reboot`, `az batch node scheduling disable`, or `az batch pool autoscale evaluate` to supply operation settings from a JSON file.

### Regional Batch AI usage

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.31, use `az batchai usage show` to check regional resource usage and limits before provisioning a cluster.

### Removed Batch pool arguments

*Attribution: `2.80.0`.*

Remove `--target-communication` from `az batch pool create`, `set`, and `reset` calls.

### Secret-valued Batch AI environment variables

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.31 supports Batch AI API version 2018-03-01, which accepts environment variables with secret values.

### Trusted Launch for Batch pools

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az batch pool create` supports Trusted Launch for VM and scale set deployments. Select the security type with `--security-type` and configure the pool with `--encryption-at-host`, `--secure-boot-enabled`, and `--v-tpm-enabled`.

## Capacity reservations and compute fleets

### Capacity reservation group ID output

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.60.0, `az capacity reservation group list --resource-ids-only` retrieves just the resource IDs.

### Compute Fleet Launch mode

*Attribution: `2.88.0`.*

`az compute-fleet` supports Launch mode in public preview.

### Compute Fleet managed identities

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.92.0 supports Compute Fleet API version `2026-08-01` and adds `assign`, `remove`, `show`, and `wait` under `az compute-fleet identity` for managing fleet identities.

### Open Capacity Reservation assignment

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, `az capacity reservation group create` and `update` accept `--reservation-type` for Open Capacity Reservation. Use `--disable-capacity-reservation-assignment` on `az vm create`, `az vm update`, `az vmss create`, or `az vmss update` to opt out of assignment.

### Scale sets in a Compute Fleet

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Use `az compute-fleet list-vmss` to list the scale sets associated with a fleet. The command is available starting in 2.67.0.

### Scheduled capacity reservations

*Attribution: `2026-10-microsoft-azure-release-notes`.*

`az capacity reservation create` accepts `--schedule-profile-start` for a future reservation start and `--minimum-commitment-days` for the minimum commitment.

### Sharing capacity reservation groups

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.59.0, `az capacity reservation group create` and `update` accept `--sharing-profile` for sharing the group across subscriptions. In 2.60.0, `az capacity reservation group create` also supports unsharing subscriptions by passing the option without subscription values.

### Spot placement score command

*Attribution: `2.76.0`.*

Use `az compute-recommender spot-placement-score` in place of `az compute-recommender spot-placement-recommender`.

## DevTest Labs

### Claiming any available DevTest Labs VM

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.12, omit the VM name from `az lab vm claim` to claim an available VM in the lab.

```sh
az lab vm claim --resource-group "$resource_group" --lab-name "$lab"
```

### DevTest Labs VM hibernation

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.69.0, the CLI exposes hibernation for DevTest Labs VMs under `az lab vm hibernate`.

### Exporting DevTest Labs formula artifacts

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.6, `az lab formula export-artifacts` can export the artifacts configured in a DevTest Labs formula.

### Filtering DevTest Labs VMs by environment

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-005`.*

In 2.0.6, `az lab vm list` accepts `--environment` to scope the results to VMs in a lab environment.

```sh
az lab vm list --resource-group "$resource_group" --lab-name "$lab" --environment "$environment"
```

## Disks, snapshots, images, and galleries

### Asynchronous gallery image version operations

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

Starting in 2.78.0, `az sig image-version` operations that accept `--no-wait` honor the flag.

### Compute Gallery image definition defaults

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.61.0 starts applying defaults for Hyper-V generation and security type on `az sig image-definition create`, and 2.62.0 corrects security type default selection. Set both explicitly when provisioning a definition that requires a particular combination.

```sh
az sig image-definition create -g "$resource_group" --gallery-name "$gallery" \
  --gallery-image-definition "$image_definition" --publisher "$publisher" \
  --offer "$offer" --sku "$sku" --os-type Linux --hyper-v-generation V2 \
  --features SecurityType=TrustedLaunchSupported
```

### Compute Gallery image version soft delete

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Set the gallery policy with `--soft-delete`, `--soft-delete-retention-period`, and `--soft-delete-grace-period` on `az sig create` or `az sig update`. Use `az sig image-version list-soft-deleted` to list recoverable versions and `az sig image-version delete --bypass-soft-delete` to skip soft delete for a version.

### Compute output and option changes

*Attribution: `2.69.0`.*

Update JSON queries for `az sig gallery-application create` and `update` to use `supportedOSType` in place of `supportedOsType`. `az vm list-sizes` no longer accepts `--ids`.

### Confidential VM OS disks

*Attribution: `2.77.0`.*

`az disk create` and `az disk grant-access` support Confidential VM OS disks.

### Disk and snapshot generation

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.54.0, `az disk create` supports Gen2 and Trusted Launch defaults, and omitting `--hyper-v-generation` on `az disk create` or `az snapshot create` leaves the generation unspecified. Pass `--hyper-v-generation V1` when a script relies on the old V1 default.

### Disk and snapshot output fields

*Attribution: `2.68.0`.*

The `az disk` and `az snapshot` command groups now return fields aligned with the service responses. Recheck JSON field paths in scripts and `--query` expressions after upgrading.

### Gallery image definition start version

*Attribution: `2.87.0`.*

`az sig image-definition update` can change the start version of an existing gallery image definition.

### Gallery image deletion protection alias

*Attribution: `2.72.0`.*

The short alias for `--block-deletion-before-end-of-life` changed on `az sig image-version create` and `az sig image-version update`. Use the full flag in scripts that relied on the previous alias.

### Gallery image target region storage types

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az sig image-version create` normalizes storage type casing when validating target regions, so casing differences no longer cause that validation to fail.

### Gallery image version deletion protection

*Attribution: `2.71.0`.*

Set `--block-deletion-before-end-of-life` on `az sig image-version create` or `az sig image-version update` to block deletion until the image version reaches its end-of-life date.

### In-VM access control profiles

*Attribution: `2.76.0`.*

Use `az sig in-vm-access-control-profile` to manage profiles and `az sig in-vm-access-control-profile-version` to manage their versions.

### Instant-access disk snapshots

*Attribution: `2.77.0`.*

Pass `--instant-access-duration-minutes` to `az snapshot create` to set the instant-access window for a Premium SSD v2 or Ultra Disk snapshot.

```sh
az snapshot create -g "$resource_group" -n "$snapshot" --source "$disk_id" \
  --incremental true --instant-access-duration-minutes "$duration_minutes"
```

### Managed disk availability policy

*Attribution: `2.78.0`.*

Set `--action-on-disk-delay` on `az disk create` or `az disk update` to configure the disk availability policy.

### Managed disk security options

*Attribution: `2.78.0`.*

Set `--supported-security-option` on `az disk create` or `az disk update` to configure the disk's supported security option.

### Managed disk size updates

*Attribution: `2.71.0`.*

Use `az disk config update` to change a managed disk's size in GB with a PATCH request.

### SAS for VHDX snapshots

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.59.0, `az snapshot grant-access` accepts `--file-format` to specify the format when requesting a SAS for a VHDX snapshot.

### Shared and community gallery pagination

*Attribution: `2.71.0`.*

`--marker` and `--show-next-marker` are deprecated for `list-shared` and `list-community` under both `az sig image-definition` and `az sig image-version`.

*Attribution: `2.73.0`.*

Use `--max-items` to cap the result count and pass the continuation token to `--next-token` to fetch the next page. These replace the old pagination options on `list-community` and `list-shared` under both `az sig image-definition` and `az sig image-version`.

### Shared Image Gallery managed identity

*Attribution: `2.86.0`.*

Configure a gallery's managed identity at creation with `az sig create` or manage it later through `az sig identity`. Inspect the configured identity in the output of `az sig show`.

### Shared Image Gallery source storage account properties

*Attribution: `2.72.0`.*

`az sig image-version` maps `--os-vhd-storage-account` to `properties.storageProfile.osDiskImage.source.storageAccountId`. `--data-vhds-storage-accounts` maps to `properties.storageProfile.dataDiskImages.source.storageAccountId` on the individual data disk entries.

### Snapshot copy speed

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.59.0 adds `--bandwidth-copy-speed` to `az snapshot create` to select the speed of the snapshot copy.

```sh
az snapshot create -g "$resource_group" -n "$snapshot" --source "$source_id" \
  --bandwidth-copy-speed "$copy_speed"
```

## Function Apps

### .NET runtime settings on new Function Apps

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az functionapp create` takes `netFrameworkVersion` from the runtime stacks API. It also populates `linuxFxVersion` for .NET isolated apps on Linux Consumption.

### App Service discovery output

*Attribution: `2.69.0`.*

`az functionapp list-flexconsumption-locations` filters regions by whether Flex Consumption is enabled for the selected subscription. Linux `az webapp list-runtimes` output drops the JBoss `_byol` entries.

### Certificates on Flex Consumption

*Attribution: `2.88.0`.*

`az functionapp config ssl` supports site-scoped certificates for Flex Consumption apps. `az functionapp flex-migration` can migrate Linux Consumption apps that have certificates.

### Empty always-ready instance configuration

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az functionapp scale config always-ready` initializes a null `alwaysReady` property to an empty array (`[]`).

### Flex Consumption container images

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, set `--deployment-image` on `az functionapp create` or `az functionapp deployment config set` to deploy a container image on Flex Consumption. Read the resulting configuration with `az functionapp show` or `az functionapp deployment config show`.

### Flex Consumption location details

*Attribution: `2.71.0`.*

Use `--details` on `az functionapp list-flexconsumption-locations` for detailed output and `--runtime` to request details for a particular runtime.

```sh
az functionapp list-flexconsumption-locations --details --runtime "$runtime"
```

### Flex Consumption registry configuration during updates

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, changes to scale and always-ready settings, update strategy, or identity assignments preserve registry authentication on Flex Consumption apps. For registry-based apps, manage the runtime through the container image, as `az functionapp runtime config set` reports that there is no runtime to update.

### Flex Consumption runtime selection

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.59.0 defaults new Node.js Flex Consumption apps to Node.js 20 and new Python apps to Python 3.11. In 2.60.0, `az functionapp create` validates the selected Flex runtime, and `az functionapp list-flexconsumption-runtimes` lists supported versions for a region and runtime.

```sh
az functionapp list-flexconsumption-runtimes --location "$region" --runtime python
```

### Flex Consumption ZIP deployment health checks

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.87.0, `az functionapp deployment source config-zip` fixes a health check that could loop indefinitely after deploying to a Flex Consumption app.

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, `az functionapp deployment source config-zip` checks the default hostname after deployment and disables redirects during the check.

### Flex Consumption zone redundancy

*Attribution: `2.73.0`.*

`az functionapp plan update` supports changing zone redundancy on Flex Consumption plans.

### Function App creation

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.57.0, `az functionapp create` accepts only Functions runtime v4 and configures Application Insights with a connection string in place of an instrumentation key.

### Function App domain name scope

*Attribution: `2.78.0`.*

`az functionapp create` accepts `--domain-name-scope` to set the domain name label scope at creation.

### Function App migration to Flex Consumption

*Attribution: `2.77.0`.*

Use the `az functionapp flex-migration` command group to migrate a Consumption v1 Function App to Flex Consumption.

### Function App restricted storage validation

*Attribution: `2.70.0`.*

`az functionapp create` now checks whether the selected storage account is network restricted.

### Function App runtime detection

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az functionapp` commands proceed if the CLI cannot detect the runtime. The CLI suppresses runtime warnings for apps where runtime detection is inapplicable, including apps running a Docker image.

### Function App update strategy

*Attribution: `2.87.0`.*

Use `az functionapp update-strategy config set` to configure the update strategy and `az functionapp update-strategy config show` to inspect it.

### Function App ZIP deployment permissions

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az functionapp deployment source config-zip` can deploy a Function App when the caller lacks read access to `Microsoft.Web/serverFarm`.

### Function App ZIP upload contents

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Version 2.78.0 fixes `az functionapp deployment source config-zip` leaving the uploaded blob empty. The upload now includes the ZIP contents.

### Functions Elastic Premium zone redundancy

*Attribution: `2.80.0`.*

`az functionapp plan create` supports zone redundancy when creating an Elastic Premium plan.

### HTTPS-only Function App slots

*Attribution: `2.69.0`.*

Enable HTTPS-only access when creating a Function App deployment slot with `--https-only true`.

```sh
az functionapp deployment slot create -g "$resource_group" -n "$function_app" --slot staging --https-only true
```

### In-place Function App migration and revert

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Use `az functionapp flex-migration start` for an in-place upgrade from Consumption v1 to Flex Consumption. Use `az functionapp flex-migration revert` to roll back that migration.

### Managed identity for Function App deployment storage

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

In 2.59.0, `az functionapp create` accepts `SystemAssignedIdentity` and `UserAssignedIdentity` as deployment storage authentication types for Flex Consumption apps.

### Updating existing Function App slot settings

*Attribution: `2.83.0`.*

`az functionapp config appsettings set --slot-settings` can now update existing slot settings.

### ZIP deployment of Go functions

*Attribution: `2.87.0`.*

`az functionapp deployment source config-zip` can deploy Go apps on Flex Consumption without failing on a missing `FUNCTIONS_WORKER_RUNTIME` key.

### Zone redundancy for new Flex Consumption apps

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az functionapp create` adds `--zone-redundant` for creating a zone-redundant Flex Consumption app.

## Logic Apps and Durable Task

### Default hostname uniqueness at deployment

*Attribution: `2.85.0`.*

Use `--domain-name-scope` on `az logicapp create` or `az webapp up` to set the scope in which the new resource's default hostname must be unique.

## Service Fabric

### Legacy Service Fabric commands

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.16 deprecates its then-existing Service Fabric commands in favor of the standalone Service Fabric CLI, `sfctl`.

### Removed Service Fabric application update arguments

*Attribution: `2.80.0`.*

Both `az sf managed-application update` and `az sf application update` drop `--service-type-policy` and `--upgrade-replica-set-check-timeout`.
The managed command also drops `--max-porcent-unhealthy-partitions`, `--max-porcent-unhealthy-replicas`, `--max-porcent-unhealthy-services`, and `--max-porcent-unhealthy-apps`, while the regular command drops `--instance-close-duration`, `--consider-warning-as-error`, `--max-percent-unhealthy-partitions`, `--max-percent-unhealthy-replicas`, and `--max-percent-unhealthy-deployed-applications`.

### Service Fabric application type package URL

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Starting in 2.77.0, `az sf managed-application-type version update` warns that `--package-url` will become required. Supply the package URL in scripts that update managed application type versions.

### Service Fabric cluster Key Vault location

*Attribution: `2.77.0`.*

`az sf cluster create` places the Key Vault it creates in the location specified by `--location`.

### Service Fabric cluster name from parameters

*Attribution: `2.77.0`.*

`az sf cluster create` reads `cluster_name` from the parameters file when the file supplies it.

### Service Fabric managed cluster network security rules

*Attribution: `2.76.0`.*

The `az sf managed-cluster network-security-rule` command group accepts `--source-addr-prefix`, `--dest-addr-prefix`, `--source-port-range`, and `--dest-port-range` for rule matching.

### Service Fabric managed node type resize and tags

*Attribution: `2.76.0`.*

Pass `--vm-size` or `--tags` to `az sf managed-node-type update` to change the VM size or tags of an existing node type.

## Virtual machines and scale sets

### Accepting Marketplace VM image terms

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.26, `az vm image accept-terms` accepts the terms for a Marketplace image with additional charges before creating a VM from that image.

### Aligned zonal fault domains

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.92.0, set `--data-disk-storage-fault-domain-alignment` and `--os-disk-storage-fault-domain-alignment` on `az vm create` or `az vmss create` to configure disk alignment. Scale set creation also accepts `--zonal-platform-fault-domain-align-mode`.

### Application Gateway IDs for new scale sets

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Version 2.0.18 fixes `az vmss create` failing when `--app-gateway` is given an Application Gateway resource ID. Pass `--app-gateway "$gateway_id"` to reference the existing gateway.

### Application Gateway WAF computed disabled rules

*Attribution: `2.76.0`.*

Read `computedDisabledRules` from Application Gateway WAF policy output to inspect the effective disabled rules. The property is read-only.

### Asynchronous availability set creation

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.15, `az vm availability-set create` honors `--no-wait`, so automation can submit creation and check for completion separately.

```sh
az vm availability-set create --resource-group "$resource_group" --name "$availability_set" --no-wait
```

### Asynchronous VM Run Command invocation

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

Starting in 2.85.0, `az vm run-command invoke --no-wait` returns after submitting the command without waiting for it to finish.

### Attaching or detaching multiple VM disks

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.67.0, pass multiple disk resource IDs to `--disk-ids` on `az vm disk attach` or `az vm disk detach`.

```sh
az vm disk detach -g "$resource_group" --vm-name "$vm" --disk-ids "$disk_id_1" "$disk_id_2"
```

### Automatic availability zone selection for VM scale sets

*Attribution: `2.85.0`.*

Set `--zone-placement-policy Auto` on `az vmss create` to let the platform select the availability zones. Use `--include-zones` to specify zones to consider, `--exclude-zones` to rule out zones, and `--max-zone-count` to cap the number of zones. You can also change the cap with `az vmss update --max-zone-count`.

```sh
az vmss create -g "$resource_group" -n "$scale_set" --image "$image" \
  --generate-ssh-keys --zone-placement-policy Auto --exclude-zones 3 --max-zone-count 2
```

### Automatic repairs when creating a scale set

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.76.0, set `--enable-automatic-repairs` on `az vmss create` to configure the automatic repairs policy at creation.

### Automatic upgrades for VM applications

*Attribution: `2.81.0`.*

Use `--enable-automatic-upgrade` on `az vm application set` or `az vmss application set` to enable automatic upgrades for the applications being assigned.

### Automatic upgrades on new Flexible scale sets

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az vmss create` accepts `--upgrade-policy-mode Automatic` when creating a scale set with Flexible orchestration.

### Automatic VM scale set zone rebalancing

*Attribution: `2.73.0`.*

Use `--enable-automatic-zone-balancing` with `az vmss create` or `update` to enable automatic rebalancing across zones. Set the policy with `--automatic-zone-balancing-strategy` and `--automatic-zone-balancing-behavior`.

### Auxiliary authorization for VM creation

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.73.0, `az vm create` and `az vmss create` supply the auxiliary tokens required by deployments that use auxiliary authorization.

### Availability set domain counts

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

In 2.0.6, the update and fault domain counts become optional on `az vm availability-set create`. Version 2.0.13 adds a fault domain count option to `az vm availability-set convert`.

### Availability set migration to VM scale sets

*Attribution: `2.78.0`.*

The `az vm availability-set` group supports validating, starting, and canceling a migration, as well as converting an availability set to a VM scale set. Use `az vm migrate-to-vmss` to migrate a VM to a scale set.

### Availability set scheduled event policies

*Attribution: `2.70.0`.*

`az vm availability-set create` and `az vm availability-set update` accept `--additional-scheduled-events`, `--enable-user-reboot-scheduled-events`, and `--enable-user-redeploy-scheduled-events` to configure the scheduled event policy on the availability set.

### Availability set scheduled event settings

*Attribution: `2.79.0`.*

`az vm availability-set update` accepts `--enable-all-instance-down` and `--scheduled-events-api-version` for the availability set's scheduled events profile.

```sh
az vm availability-set update -g "$resource_group" -n "$availability_set" \
  --enable-all-instance-down true --scheduled-events-api-version "$scheduled_events_api_version"
```

### Availability zones in VM SKU listings

*Attribution: `microsoft-azure-2.90.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.22, `az vm list-skus` includes availability zone information. Use the listing to inspect zone support when selecting a VM SKU.

### Batch AI cluster storage and VM priority

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.31, `az batchai cluster create --use-auto-storage` lets the CLI manage storage accounts and mount Azure file shares and blob containers on the cluster. In 2.0.32, cluster creation honors the VM priority set in the cluster configuration file.

### CLI command path casing

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.12 makes command paths case-insensitive, so `az VM Show` resolves the same command as `az vm show`.

### Confidential VM guest attestation

*Attribution: `2.69.0`.*

`az vm create` and `az vmss create` install the guest attestation extension when given `--security-type ConfidentialVM`.

### Data disk LUNs in VM images

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.12, `az vm image create` numbers data disk LUNs starting at `0`. Account for the zero-based numbering when matching data disks to the image output.

### Data disk throughput and IOPS at VM creation

*Attribution: `2.84.0`.*

Use `--data-disk-mbps` and `--data-disk-iops` on `az vm create` to configure the data disks' throughput and IOPS.

### Dedicated host redeployment

*Attribution: `microsoft-azure-2.90.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, use `az vm host redeploy` to redeploy an Azure Dedicated Host.

### Disks on individual scale set instances

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.28, the CLI adds support for attaching and detaching disks on a single VM scale set instance.

### Ed25519 SSH keys for VMs and scale sets

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.65.0, `az vm create` and `az vmss create` add `--ssh-key-type` for generating Ed25519 SSH keys during provisioning.

### Ephemeral OS disk full caching

*Attribution: `2.87.0`.*

Use `--ephemeral-os-disk-enable-full-caching` on `az vm create` or `az vmss create` to enable full caching for an ephemeral OS disk.

### Existing load balancers for new scale sets

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az vmss create` can reuse an existing load balancer without requiring an explicit `--backend-pool-name`.

### Expanding availability zones on a scale set

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az vmss update --zones` can expand an existing scale set's zone placement.

```sh
az vmss update -g "$resource_group" -n "$scale_set" --zones 1 2 3
```

### Explicit Standard VM security

*Attribution: `2.72.0`.*

The `az vm` and `az vmss` create and update commands set the security type to `Standard` only when passed `--security-type Standard`.

### Forced VM deallocation

*Attribution: `2.87.0`.*

Use `az vm deallocate --force-deallocate` to request forced deallocation.

### Formatting VM secrets from Key Vault

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

In 2.0.21, `az vm format-secret` moves to `az vm secret format`, and 2.0.31 removes the old command. In 2.0.31, supply the vault name and resource group when the command cannot resolve the vault ID.

```sh
az vm secret format --secrets "$secret_id" --keyvault "$vault" --resource-group "$vault_rg"
```

### Gallery applications on scale sets with purchase plans

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.58.0 fixes `az vmss application set` failures caused by purchase-plan update errors when assigning gallery applications to an existing scale set.

### Gallery applications on VM scale sets

*Attribution: `2.89.0`.*

`az vmss application set` now applies the specified gallery applications to the scale set in cases where it previously failed silently.

### Instance views across a scale set

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.2, `az vmss get-instance-view` accepts a literal `*` as the instance ID to retrieve views across the scale set. Quote `*` to prevent shell expansion.

```sh
az vmss get-instance-view -g "$resource_group" -n "$scale_set" --instance-id '*'
```

### Instant access for VM restore points

*Attribution: `2.85.0`.*

Configure instant access with `--instant-access` on `az restore-point collection create` or `az restore-point collection update`. Set the access window for an individual restore point with `az restore-point create --instant-access-duration`.

### License type for Windows scale sets

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.19, `az vmss create` accepts `--license-type` for Windows scale sets.

### Load balancers for early zonal scale sets

*Attribution: `microsoft-azure-2.89.1-azure-cli-release-notes-part-005`.*

In 2.0.15, `az vmss create` adds `--lb-sku`. In 2.0.25, new single-zone scale sets default to a Standard Load Balancer, and scale sets spanning multiple zones become available in preview.

### Managed disk creation defaults

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.13, the compute commands stop supplying default values for the OS disk name and storage SKU when using managed disks. Set the values explicitly if provisioning depends on them.

### Marketplace plan arguments for compute

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.25, `az vm create` and `az vmss create` accept `--plan-name`, `--plan-product`, `--plan-promotion-code`, and `--plan-publisher` to specify plan metadata.

### Names for disks created during attachment

*Attribution: `2.78.0`.*

On `az vm disk attach`, pair `--source-snapshots-or-disks` with `--new-names-of-source-snapshots-or-disks` or `--source-disk-restore-point` with `--new-names-of-source-disk-restore-point` to name the newly created disks.

### Newline-separated VM secret IDs

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

In 2.0.17, the legacy `az vm format-secret` command accepts newline-separated IDs in `--secrets`. This lets a script pass IDs from multiline TSV output.

```sh
az vm format-secret --secrets "$secret_ids"
```

### NVMe placement for ephemeral OS disks

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az vm create`, `az vm update`, `az vmss create`, and `az vmss update` accept `--ephemeral-os-disk-placement NvmeDisk`.

### On-demand maintenance for VMs and scale sets

*Attribution: `microsoft-azure-2.89.1-azure-cli-release-notes-part-005`.*

In 2.0.18, use `az vm perform-maintenance` to start platform maintenance on a VM. Starting in 2.0.32, use `az vmss perform-maintenance` for scale set instances.

### Per-zone instance limit for VM scale sets

*Attribution: `2.85.0`.*

On `az vmss create` or `az vmss update`, use `--instance-percent-policy` to control whether the per-zone limit applies. Set `--value-max-instance-percent-per-zone` to cap the percentage of instances that can be allocated to one zone.

### Piping resource IDs

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.32, commands taking `--ids` support piped TSV from a producer with `--query`, or JSON from a producer without `--query`. To emit just the IDs of a resource group's VMs, use `az vm list -g "$rg" --query '[].id' -o tsv`.

### Preview OS disk swaps

*Attribution: `microsoft-azure-2.90.0-azure-cli-release-notes-part-005`.*

CLI 2.0.25 adds preview support for swapping the OS disk on an existing VM.

### Proxy Agent extension installation

*Attribution: `2.80.0`.*

Pass `--add-proxy-agent-extension` to `az vm create`, `az vm update`, `az vmss create`, or `az vmss update` to control automatic installation of the Proxy Agent extension.

### Querying commands that take resource IDs

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

In 2.0.32, `--query` works on the same invocation as `--ids`, so scripts can select fields from a resource fetched by ID.

```sh
az vm show --ids "$vm_id" --query name -o tsv
```

### Reimaging ephemeral scale set OS disks

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

In 2.62.0, `az vmss reimage` accepts `--force-update-os-disk-for-ephemeral` to update the base OS disk for instances with ephemeral OS disks.

### Removed VM scale set scheduled event option

*Attribution: `2.75.0`.*

Remove `--scheduled-event-additional-publishing-target-event-grid-and-resource-graph` from scripts calling `az vmss create` or `az vmss update`. The CLI drops this argument.

### Repeating a VM resize

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.32, `az vm resize` issues an update only when the requested size differs from the current size.

### Resource ID flags removed from list commands

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.32, pass the parent resource arguments in place of `--ids` when listing ExpressRoute authorizations or peerings, NIC IP configurations, NSG or route filter rules, route table routes, or Traffic Manager endpoints. The same change applies to `az vm extension list`, `az vm secret list`, `az vm unmanaged-disk list`, and `az vmss nic list`.

### Scale set disk encryption identity

*Attribution: `2.69.0`.*

Use `--encryption-identity` on `az vmss create` or `az vmss encryption enable` to set the managed identity used for Azure Disk Encryption.

### Scale set fault domain count

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

In 2.0.31, `az vmss create` gains `--platform-fault-domain-count` to set the number of platform fault domains at provisioning.

### Scale set load balancer defaults

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.31, `az vmss create` defaults to a Standard load balancer for zonal scale sets, large scale sets, and scale sets with single placement groups disabled. Set `--lb-sku` explicitly when a script depends on a particular SKU.

### Scale set low priority and eviction policy

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.26 adds preview support for low-priority VM scale sets. Version 2.0.32 adds support for specifying their eviction policy.

### Scale set OS disk conversion

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az vmss update` adds `--ephemeral-os-disk` to switch an existing scale set between ephemeral and non-ephemeral OS disks in place. Use `--ephemeral-option` to configure the ephemeral disk settings.

### Scale set reboot and redeploy events

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az vmss create` and `az vmss update` can enable scheduled events for user-initiated reboots and redeployments independently.

```sh
az vmss update -g "$resource_group" -n "$scale_set"   --enable-user-reboot-scheduled-events true   --enable-user-redeploy-scheduled-events true
```

### Scheduled events profiles

*Attribution: `2.88.0`.*

`az vm create`, `az vm update`, `az vmss create`, `az vmss update`, and `az vm availability-set create` accept `--scheduled-events-api-version` and `--enable-all-instance-down`. Inspect the profile with the corresponding `show` command.

### Service Fabric scale set update domains

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, use `az vmss update-domain-walk` to update VMs in a Service Fabric scale set by update domain.

### SpotPlus VM priority

*Attribution: `2026-10-microsoft-azure-release-notes`.*

`az vm create` and `az vmss create` accept `--priority SpotPlus`.

### Standard security type

*Attribution: `2.71.0`.*

`az vm create`, `az vm update`, `az vmss create`, and `az vmss update` accept `--security-type Standard`.

### Storage SKU for data disks supplied by an image

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

In 2.0.17, `az vm create` and `az vmss create` apply the requested storage SKU to data disks supplied by the image. Earlier affected versions could ignore the SKU for those disks.

### Storage SKU on data disk attachment

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.13, the compute commands apply the supplied storage SKU when attaching data disks.

### Trusted Launch upgrades for Generation 1 VMs

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az vm update` supports upgrading an eligible Generation 1 VM to Trusted Launch.

### Unmanaged data disks at VM creation

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.29, `az vm create` and `az vmss create` support attaching unmanaged data disks and configuring their caching mode at provisioning.

### Updating existing VM encryption settings

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.19, `az vm encryption enable` can update a VM's existing encryption settings.

### Updating WireServer and IMDS profiles

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.78.0, `az vm update` and `az vmss update` fix updates made with `--wire-server-profile-id` and `--imds-profile-id`.

### VM and scale set creation defaults

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.54.0, `az vm create` and `az vmss create` default eligible deployments to Trusted Launch and disable integrity monitoring by default. `az vmss create` also defaults to Flexible orchestration. Specify `--orchestration-mode Uniform` when a script depends on the earlier default.

### VM and scale set endpoint settings

*Attribution: `2.72.0`.*

`az vm create`, `az vm update`, `az vmss create`, and `az vmss update` accept `--wire-server-mode` and `--wire-server-access-control-profile-reference-id` for WireServer, and `--imds-mode` and `--imds-access-control-profile-reference-id` for the Instance Metadata Service. These commands also accept `--key-incarnation-id`.

### VM and scale set processor mode

*Attribution: `2026-10-microsoft-azure-release-notes`.*

The `az vm` and `az vmss` command groups expose `--processor-mode` for configuring processor mode.

### VM and scale set roles at creation

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.35.0, `az vm create` and `az vmss create` drop the `Contributor` default for `--role`. Specify `--role` and `--scope` when creation should grant the managed identity access.

### VM and scale set WireServer rules

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Set `--wire-server-use-local-file-rules` on `az vm` or `az vmss` `create` and `update` to configure use of local file rules for WireServer.

### VM and VM scale set size defaults

*Attribution: `2.87.0`.*

`az vm create --size` and `az vmss create --vm-sku` now default to `Standard_D2s_v5`. Pass `Standard_DS1_v2` explicitly to keep the previous size.

### VM boot logs in custom storage

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az vm boot-diagnostics get-boot-log` retrieves logs from a custom boot diagnostics storage account in cases that previously raised `TypeError: 'method' object is not subscriptable`.

### VM creation output

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.17, `az vm create` and `az vmss create` drop the top-level `subscription` output field. Update scripts that read the subscription from the create response.

### VM data disks from existing disks, snapshots, or restore points

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az vm create` can provision a disk from an existing disk or snapshot with `--source-snapshots-or-disks`, or from a disk restore point with `--source-disk-restore-point`. Set the new disk size with `--source-snapshots-or-disks-size-gb` or `--source-disk-restore-point-size-gb`, respectively.

```sh
az vm create -g "$resource_group" -n "$vm" --image "$image" --generate-ssh-keys \
  --source-snapshots-or-disks "$snapshot_id" --source-snapshots-or-disks-size-gb "$disk_size_gb"
```

### VM details without a private IP

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.19, `az vm show -d` can return details for a VM that has no private IP address. Scripts reading the detailed response should allow for a missing address.

### VM diagnostics OS detection

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-005`.*

Version 2.0.32 fixes OS detection in `az vm diagnostics set`, so the command can apply diagnostics for the VM's operating system reliably.

### VM disk creation during attachment

*Attribution: `2.76.0`.*

On `az vm disk attach`, use `--source-snapshots-or-disks` for a snapshot or disk source, or `--source-disk-restore-point` for a disk restore point. The attach operation can create the new disk and set its size and SKU.

### VM disk encryption identity

*Attribution: `2.68.0`.*

Use `--encryption-identity` with `az vm create` to select the managed identity for disk encryption. Use the same option with `az vm encryption enable` to set or change the encryption identity for an existing VM.

### VM disk encryption with formatting

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-005`.*

In Azure CLI 2.0.21, `az vm encryption enable` adds `--encrypt format` to select the encryption mode that formats the volume.

### VM disk encryption without service principal credentials

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.32, `az vm encryption enable` supports enabling disk encryption without a caller-supplied service principal.

### VM disks in sovereign clouds on 2.0.6

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

For sovereign-cloud deployments with Azure CLI 2.0.6, pass `--use-unmanaged-disk` to `az vm create` and `az vmss create`.

### VM extension deletion output

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.30, `az vm extension delete` returns no output. Use its exit status in automation that previously read the response body.

### VM extension image release metadata

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Pass `--expand` to the VM or scale set extension image `list-versions` operation to request release metadata.

### VM FlexProfile preferred size

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Use `--preferred-size` on `az vm create` or `az vm update` in 2.92.0 to set a preferred VM size through FlexProfile.

### VM identity assignment and role grants

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.13 supports assigning a VM identity without creating a role assignment. In 2.0.17, the VM identity workflow grants access only when `--scope` is supplied.

### VM image aliases for custom clouds

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.12 exposes the `endpoint_vm_image_alias_doc` setting. Set it to the URL of the VM image alias document for the custom cloud.

### VM image deprecation status

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Starting in 2.65.0, `az vm image list` exposes image deprecation status in its output so image selection scripts can check it.

### VM images from another subscription

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.25, VM creation supports images in another subscription. Pass the source image's resource ID as `--image`.

```sh
az vm create -g "$resource_group" -n "$vm" --image "$source_image_id"
```

### VM managed identity commands

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.29, `az vm identity` and `az vmss identity` gain `assign`, `remove`, and `show`, replacing the older `assign-identity` and `remove-identity` commands. Version 2.0.32 stops using `ManagedIdentityExtension` to enable VM managed identity.

### VM managed identity principal ID

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.27, the response from enabling a VM's managed identity includes its principal ID.

### VM managed identity role assignment

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.54.0, `az vm identity assign` and `az vmss identity assign` no longer default `--role` to `Contributor`. Pass `--role` and `--scope` together when the command should also grant access.

### VM patch publication cutoff

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.62.0, `az vm install-patches` accepts `--max-patch-publish-date` to set the latest eligible patch publication date.

### VM scale set Instance Mix

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az vmss create` and `az vmss update` accept `--skuprofile-vmsizes` for the list of VM sizes in an instance mix and `--skuprofile-allocation-strategy` for the strategy used to select among them.

### VM scale set instance mix ranking

*Attribution: `2.73.0`.*

Pass a list of ranks for the VM sizes in an instance mix with `--skuprofile-rank` on `az vmss create` or `update`.

### VM scale set instance resiliency

*Attribution: `2.82.0`.*

Add `--resiliency-view` to `az vmss list-instances` to include each instance's resiliency status. Use `az vmss get-resiliency-view` to query that status directly.

### VM scale set lifecycle hooks

*Attribution: `azure-cli-release-notes-part-001`.*

Azure CLI 2.90.0 adds two command groups for scale set lifecycle hooks. Manage hooks with `az vmss lifecycle-hook` and interact with their events through `az vmss lifecycle-hook-event`.

### VM scale set placement and scaling

*Attribution: `2.69.0`.*

Use `--zone-balance` on `az vmss create` or `az vmss update` to control balancing across availability zones. `az vmss scale` supports scale sets in edge zones.

### VM scale set placement groups

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.0.70, `az vmss create` defaults `--single-placement-group` to `false`. Pass `--single-placement-group true` when the scale set specifically requires a single placement group.

### VM scale set priority

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.29, `az vmss create` leaves priority unset by default. Supply `--priority` explicitly when a deployment requires a specific priority.

### VM scale set resiliency policy

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az vmss create` and `az vmss update` accept `--enable-resilient-creation` and `--enable-resilient-deletion` to control resiliency for the two operations independently.

### VM scale set security posture

*Attribution: `2.68.0`.*

On `az vmss create` and `az vmss update`, `--security-posture-reference-exclude-extensions` takes a list of strings. Use `--security-posture-reference-is-overridable` to control whether the security posture reference can be overridden.

### VM scale set upgrade policy

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.63.0, `az vmss update` adds `--enable-auto-os-upgrade` and `--upgrade-policy-mode` to configure automatic OS upgrades and change the upgrade policy mode. From 2.60.0, the command also accepts `--max-surge` for the rolling upgrade policy.

### VM scale set zone placement updates

*Attribution: `2.88.0`.*

`az vmss update` now accepts `--zone-placement-policy`, `--include-zones`, and `--exclude-zones`, so scripts can set the placement policy and candidate zones on an existing scale set.

### VM scheduled events policy

*Attribution: `2.68.0`.*

Both `az vm create` and `az vm update` accept `--additional-scheduled-events`, `--enable-user-reboot-scheduled-events`, and `--enable-user-redeploy-scheduled-events` to configure scheduled event policy.

### VM size listing deprecation

*Attribution: `2.71.0`.*

`az vm list-sizes` is deprecated.

### VM zone movement

*Attribution: `2.87.0`.*

`az vm create` and `az vm update` accept `--zone-movement` to configure zone resilience. `az vm update` also supports moving a VM across zones.

### VM zone placement and disk alignment

*Attribution: `2.72.0`.*

`az vm create` accepts `--zone-placement-policy` for zonal placement and `--include-zones` or `--exclude-zones` to constrain the candidate zones. On `az vm create` or `az vm update`, set `--align-regional-disks-to-vm-zone` to convert attached regional disks to zonal disks aligned with the VM's zone.

### Zone-resilient snapshots and images

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.30, the Compute CLI supports zone-resilient snapshots and images for deployments that need those artifacts to remain available during a zone outage.
