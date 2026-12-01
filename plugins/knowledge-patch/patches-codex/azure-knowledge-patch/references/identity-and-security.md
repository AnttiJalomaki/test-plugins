# Identity and security

## Azure CLI authentication, applications, and access control

### Access requirements and native clients at app registration

Starting in 2.0.30, `az ad app create` can set an application's required resource access and register it as a native client. Configure these at creation when provisioning an app that needs them.

### App registration access token version

*Azure CLI 2.68.0.*

Use `--requested-access-token-version` with `az ad app create` or `az ad app update` to configure the version of access tokens issued for the application.

### Appending a service principal credential

In 2.0.22, the legacy `az ad sp reset-credentials` command gains support for adding a credential while preserving the existing credentials, which lets scripts stage a rotation.

### Caller-supplied service principal passwords

Version 2.0.6 fixes `az ad sp create-for-rbac` so it uses the password passed by the caller. Earlier affected versions could ignore the supplied value.

### Certificate-backed service principal expiry

Starting in 2.0.6, `az ad sp create-for-rbac` ensures that the service principal's end date does not exceed the certificate's expiration date.

### Classic accounts in account listings

Starting in 2.0.31, `az account list` can include Classic accounts. Filter the results if automation relies on a particular account type.

### Classic administrator assignments in role listings

In 2.0.22, `az role assignment list` gains the ability to show default assignments for classic administrators alongside RBAC assignments.

### Classic administrators in role assignment listing

*Azure CLI 2.73.0.*

`az role assignment list` drops `--include-classic-administrators`.

### CLI authentication library changes

Azure CLI 2.66.0 switches Cloud Shell authentication to MSAL, and 2.73.0 switches managed identity authentication to MSAL. Azure CLI 2.70.0 removes Track 1 SDK authentication, which affects extensions that depend on the CLI to authenticate those SDK clients.

### CLI token cache and account credentials

Azure CLI 2.30.0 switches from ADAL to MSAL, and from 2.31.0, `az logout` and `az account clear` delete the legacy `accessTokens.json` cache. Use `az account get-access-token` for token retrieval in scripts, and remove `--sdk-auth` from `az account show` calls when upgrading to 2.34.0.

### Cloud Shell SSH certificates

Azure CLI 2.89.1 enables the SSH certificate flow in Cloud Shell, lifting the Cloud Shell restriction from 2.88.0.

### Current tenant on access token requests

*Azure CLI 2.77.0.*

`az account get-access-token` accepts an explicit `--tenant` matching the current tenant in Cloud Shell and for managed identity accounts.

### Data-plane permissions in custom roles

Starting in 2.0.30, `az role definition` supports the `dataActions` and `notDataActions` fields for specifying data-plane permissions and exclusions in custom roles.

### Device code sign-in in Codespaces

Starting in 2.65.0, `az login` can fall back to the device code flow in GitHub Codespaces.

### Device-code login with a claims challenge

*Azure CLI 2.77.0.*

Pass a claims challenge to `az login` when signing in using the device code flow.

```sh
az login --use-device-code --claims-challenge "$claims_challenge"
```

### Explicit role assignment scope

Starting in 2.54.0, `az role assignment create` requires `--scope`. Replace `--resource-group` with `--scope "$resource_group_id"` for resource group assignments.

### Federated credential audience default

*Azure CLI 2.75.0.*

`az identity federated-credential create` again supplies a default audience when the caller omits it.

### Federated credential claims matching

*Azure CLI 2.74.0.*

`az identity federated-credential create` and `update` support claims matching expressions when configuring which incoming token claims a credential accepts.

### Inherited role assignments from management groups

*Azure CLI 2.71.0.*

When listing inherited assignments, `az role assignment list` now includes assignments inherited from management groups.

### Interactive login tenant fallback

*Azure CLI 2.72.0.*

Interactive `az login` uses `tenantId` when `tenantDisplayName` is missing.

### Interactive login with a claims challenge

*Azure CLI 2.76.0.*

Pass the challenge to `az login --claims-challenge` during interactive authentication.

```sh
az login --claims-challenge "$claims_challenge"
```

### Key Vault integration for service principal credentials

In 2.0.12, Key Vault integration is available on both `az ad sp create-for-rbac` and the legacy `az ad sp reset-credentials` command.

### Managed identity assignment restrictions

*Azure CLI 2.88.0.*

Set `--resource-restriction` on `az identity create` to restrict which resources can be assigned the managed identity.

### Managed identity login after upgrading

*Azure CLI 2.68.0.*

Managed identity accounts created by CLI 2.0.50 or earlier are no longer supported. Run `az login --identity` again after upgrading from one of those versions.

### Managed identity login arguments

Starting in 2.0.29, use `az login --identity` in place of `az login --msi`. By 2.0.32, remove `--msi-port` and `--identity-port` from login scripts as well.

### Managed identity login on Arc-enabled Windows Server

Azure CLI 2.67.0 adds preview support for managed identity authentication on Azure Arc-enabled Windows Server. Sign in with `az login --identity`.

### Managed identity login on hosts with DNS problems

*Azure CLI 2.83.0.*

`az login --identity` no longer looks up the machine's fully qualified domain name, avoiding hangs or errors when that lookup fails.

### Managed identity login selectors

*Azure CLI 2.69.0.*

Passing a managed identity ID with `az login --identity --username` is deprecated. Use `--client-id`, `--object-id`, or `--resource-id` to match the type of ID you have.

```sh
az login --identity --client-id "$client_id"
```

### MSAL managed identity authentication

Azure CLI 2.71.0 introduced an MSAL managed identity authentication preview. Enable it with `az config set core.use_msal_managed_identity=true` or set `AZURE_CORE_USE_MSAL_MANAGED_IDENTITY=true` in the CLI process environment.

### Multitenant application registration setting

In 2.0.27, `az ad app update` accepts `--available-to-other-tenants` to control whether users in other tenants can use the registered application.

### RBAC object resolution limit

In 2.0.30, object resolution in RBAC commands returns fewer than 1,000 IDs. Account for the limit in scripts that can match large numbers of directory objects.

### Refreshing the subscription list

In 2.0.13, `az account list --refresh` requests the latest subscription list from the service.

### Role assignment change history

In 2.0.28, `az role assignment list-changelogs` can retrieve role assignment changes for auditing service principal access.

### Role assignment deletion

*Azure CLI 2.68.0.*

`az role assignment delete` with no selection no longer deletes all role assignments by default. Update scripts to select the assignments they intend to delete.

### Role assignment lookups

*Azure CLI 2.72.0.*

`az role assignment list --fill-principal-name false` omits `principalName` and skips the Graph lookup for it. `--fill-role-definition-name false` omits `roleDefinitionName` and skips the role definition lookup.

Use `--assignee-object-id` on `az role assignment list` or `az role assignment delete` to select the principal by object ID and skip Graph resolution of the assignee.

```sh
az role assignment list --assignee-object-id "$principal_id" \
  --fill-principal-name false --fill-role-definition-name false
```

### Role assignment response fields

In 2.0.30, `az role assignment list` and `show` drop the `properties` wrapper. Update queries that read assignment fields through `properties` to read them at the top level.

### Role assignments with a known principal type

Starting in 2.28.0, `az role assignment create` can skip the Graph lookup when supplied with the assignee object ID and `--assignee-principal-type`. The accepted types now include `ForeignGroup`.

```sh
az role assignment create --assignee-object-id "$group_id" \
  --assignee-principal-type ForeignGroup --role Reader --scope "$scope"
```

### Role deny assignments

*Azure CLI 2.88.0.*

Use `az role deny-assignment create` and `az role deny-assignment delete` to manage deny assignments through the CLI.

### SDK authentication output for certificate-backed principals

In 2.0.12, `az ad sp create-for-rbac --sdk-auth` supports SDK authentication output for certificate-backed service principals.

### Service management references on app registrations

In 2.65.0, `az ad app create` and `az ad app update` accept `--service-management-reference`.

```sh
az ad app update --id "$app_id" --service-management-reference "$service_reference"
```

### Service principal certificate sign-in

Starting in 2.67.0, pass a service principal certificate to `az login` with `--certificate`. Earlier scripts that supplied the certificate through `--password` must migrate.

```sh
az login --service-principal --username "$app_id" --tenant "$tenant_id" --certificate "$pem_file"
```

### Service principal creation and role grants

Starting in 2.32.0, `az ad sp create-for-rbac` creates a service principal without a default role assignment. In 2.35.0 it also drops the current-subscription default for `--scopes`, so provide the role and scope explicitly when granting access at creation.

### Service principal creation options

*Azure CLI 2.72.0.*

`az ad sp create-for-rbac` accepts `--service-management-reference`. Pass `--create-password false` to skip generating a password credential.

```sh
az ad sp create-for-rbac --name "$app_name" --create-password false
```

### Service principal credential commands

In 2.0.30, `az ad sp credential` gains `reset`, `list`, and `delete`. Migrate `az ad sp reset-credentials` calls to `az ad sp credential reset` before upgrading to 2.0.32, which removes the old command.

### Service principal deletion side effects

In 2.0.12, deleting a service principal through the CLI also cleans up its role assignments and the related directory application. Account for both side effects when migrating deletion scripts to that release.

### Service principal naming and output

Starting in 2.25.0, `az ad sp create-for-rbac --name` sets the application display name and stops generating `identifierUris`. Use `--query appId` to capture the application ID because 2.32.0 removes the `name` output field.

### Service principal passwords

Starting in 2.0.68, `az ad sp create-for-rbac` rejects the `--password` argument. For password-based creation, use the password generated by the CLI.

### Service principal token cleanup

Starting in 2.63.0, `az logout` clears service principal access tokens from the CLI token cache.

### SSH certificate flow errors

*Azure CLI 2.88.0.*

`az ssh` explicitly fails for unsupported managed identity and Cloud Shell SSH certificate flows.

### Subscription filtering at sign-in

*Azure CLI 2.86.0.*

Use `az login --subscription "$subscription_id"` to target a subscription during sign-in. Use `az login --skip-subscription-discovery` to skip discovering subscriptions.

### Subscription selection at sign-in

In 2.0.2, `az login` skips tenants that return errors and selects a subscription in the `Enabled` state as the default. Set the subscription explicitly when a script requires a specific one.

### Tenant metadata in account listings

Starting in 2.61.0, `az account list` includes `tenantDefaultDomain` and `tenantDisplayName` in the login context.

### Tenant selection for sign-in and tokens

Starting in 2.0.81, `az account get-access-token --tenant "$tenant_id"` can request a token directly for a tenant without a subscription. In 2.1.0, when `az login` finds a subscription under multiple tenants it defaults to the first one, so use `az login --tenant "$tenant_id"` to select the tenant explicitly.

### User-assigned identity property rename

In 2.0.25, the user-assigned managed identity property changes from `externalIdentities` to `userAssignedIdentities`. Update automation that reads the old field.

### User-assigned managed identity login

*Azure CLI 2.73.0.*

`az login --identity` rejects a user-assigned managed identity ID passed through `--username`.

### Windows broker sign-in from an elevated shell

Azure CLI 2.62.0 fixes the `User cancelled the Accounts Control Operation` error that could occur when signing in through Windows Web Account Manager as an administrator.

### Windows sign-in broker

Azure CLI 2.58.0 replaces the `allow_broker` setting with `enable_broker_on_windows`. Starting in 2.61.0, `az login` uses Windows Web Account Manager by default on Windows, and silent authentication failures can trigger an interactive prompt.

## Azure Identity across languages

### Azure CLI subscription selection in .NET and Java

To select the subscription used for token acquisition, pass a subscription ID or name to `AzureCliCredentialOptions.Subscription` in .NET starting with 1.14.0-beta.1, or to `AzureCliCredentialBuilder.subscription()` in Java starting with 1.16.0-beta.1.

```csharp
using Azure.Identity;

var credential = new AzureCliCredential(new AzureCliCredentialOptions
{
    Subscription = "dev-subscription"
});
```

```java
import com.azure.identity.AzureCliCredential;
import com.azure.identity.AzureCliCredentialBuilder;

AzureCliCredential credential = new AzureCliCredentialBuilder()
    .subscription("dev-subscription")
    .build();
```

### Azure Developer CLI prompts during token acquisition

With `AZD_DEBUG` set, `azd` prompts could stall `AzureDeveloperCliCredential` in unattended jobs. That behavior is fixed in .NET 1.16.0, Go `azidentity` 1.12.0, JavaScript 4.12.0, and Python 1.25.0.

### PowerShell host compatibility

In .NET, `AzurePowerShellCredential` works in Constrained Language Mode starting in 1.14.0-beta.1. In Python, 1.23.1 restores compatibility with Windows PowerShell 5.1, where `ConvertFrom-SecureString` lacks `-AsPlainText`.

## Azure Identity for .NET

### AKS workload identity token proxy

The beta-only token proxy mode lets workloads use AKS identity bindings past the 20 federated identity credentials per Entra ID application limit. Opt in on a direct `WorkloadIdentityCredential` and use `IsAzureProxyEnabled` starting in 1.18.0-beta.3, which renamed `IsAzureKubernetesTokenProxyEnabled`.

```csharp
using Azure.Identity;

var credential = new WorkloadIdentityCredential(
    new WorkloadIdentityCredentialOptions { IsAzureProxyEnabled = true });
```

### Authentication retry policy

In 1.18.0-beta.3, token requests made by MSAL public and confidential clients use only the configured SDK retry policy. MSAL's own retries are disabled, changing the total retry budget for those requests.

### AzureApplicationCredential removal

Version 1.15.0-beta.1 removes `AzureApplicationCredential`, so code referencing it must move to a credential for the intended authentication flow.

### Broker availability in the default chain

The broker entry is named `BrokerCredential` starting in 1.15.0. In 1.16.0 it is included by default, including in the `dev` chain, and fails token acquisition when reached without the `Azure.Identity.Broker` package.

### Certificate-store paths

Starting in 1.19.0, `ClientCertificateCredential` can load a certificate from the platform store, including Windows Certificate Store and macOS Keychain, using `cert:/StoreLocation/StoreName/Thumbprint`.

```csharp
using Azure.Identity;

var credential = new ClientCertificateCredential(
    tenantId, clientId, "cert:/CurrentUser/My/E661583E8FABEF4C0BEF694CBC41C28FB81CD870");
```

### Claims challenges in tool-based credentials

Starting in 1.16.0, `AzureCliCredential`, `AzurePowerShellCredential`, and `AzureDeveloperCliCredential` throw `AuthenticationFailedException` when `TokenRequestContext` includes claims. Use a claims-capable credential if the service requires a claims challenge.

### Client registration return types

In 1.20.0, `AddAzureClient`, `AddKeyedAzureClient`, and `WithAzureCredential` return `IClientBuilder` in place of `IHostApplicationBuilder`. Keep the original host builder available for subsequent host configuration.

### Credential chain fallback in .NET

Starting in 1.14.0-beta.1, a null or empty IMDS probe response lets the chain advance. Starting in 1.15.0-beta.1, an unavailable IMDS endpoint makes `ManagedIdentityCredential` throw `CredentialUnavailableException`, and `VisualStudioCredential` uses that exception for failures except caller-requested cancellation, allowing a chain to try its next credential.

### Credential configuration in appsettings.json

Version 1.18.0 adds experimental configuration and dependency injection for SDK clients through `Microsoft.Extensions.Configuration` and `Microsoft.Extensions.DependencyInjection`. The 1.20.0 NuGet package adds a JSON schema segment for IntelliSense and validation of credential settings in `appsettings.json`.

### Credential selection through a custom environment variable

Version 1.15.0-beta.1 adds selection by individual credential name, and 1.16.0 lets `DefaultAzureCredential` read a caller-chosen environment variable using the same rules as `AZURE_TOKEN_CREDENTIALS`. In 1.16.0, explicitly selecting `ManagedIdentityCredential` also skips the availability probe and enables exponential-backoff retries.

```csharp
using System;
using Azure.Identity;

Environment.SetEnvironmentVariable("APP_TOKEN_CREDENTIALS", "AzureCliCredential");
var credential = new DefaultAzureCredential("APP_TOKEN_CREDENTIALS", new DefaultAzureCredentialOptions());
```

### DefaultAzureCredential credential groups

*Azure Identity 1.14.0.*

`DefaultAzureCredential` accepts two values for `AZURE_TOKEN_CREDENTIALS` in Azure.Identity 1.14.0. Use `prod` for deployed-service credentials or `dev` for developer-tool credentials.

```sh
export AZURE_TOKEN_CREDENTIALS=prod
```

### Embedded browser option

Version 1.17.0 deprecates `BrowserCustomizationOptions.UseEmbeddedWebView` and ends support for it. Use brokered authentication for this interactive flow.

### Environment credential option precedence

Version 1.9.0 makes the environment-backed properties on `EnvironmentCredentialOptions` internal, so configure them through environment variables. Starting in 1.10.0-beta.1, an explicit `DefaultAzureCredentialOptions.TenantId` takes precedence over `AZURE_TENANT_ID` for `EnvironmentCredential` inside the default chain.

### EnvironmentCredential username and password obsolescence

*Azure Identity 1.14.0.*

`AZURE_USERNAME` and `AZURE_PASSWORD` are obsolete for `EnvironmentCredential` because username/password authentication cannot satisfy MFA.

### Identity assembly migration

In 1.21.0, `Azure.Core` contains the `Azure.Identity` types. The `Azure.Identity` assembly forwards those types, so existing credential code and namespace imports continue to work.

### Managed identity constructor migration

Version 1.18.0-beta.1 deprecates the legacy constructors in favor of `ManagedIdentityCredential(ManagedIdentityId)` and `ManagedIdentityCredential(ManagedIdentityCredentialOptions)`. The ID form can select a system-assigned identity or a user-assigned identity, including by its object ID, supported since 1.13.0.

```csharp
using Azure.Identity;

var credential = new ManagedIdentityCredential(
    ManagedIdentityId.FromUserAssignedObjectId(objectId));
```

### Managed identity on Cloud Shell and Service Fabric

Starting in 1.13.0, `ManagedIdentityCredential` throws on Cloud Shell and Service Fabric when configured with a user-assigned client ID or resource ID. Omit those selectors to use the system-assigned identity on those hosts.

### Managed identity retry duration for IMDS 410

Starting in 1.15.0-beta.1, `ManagedIdentityCredential` retries HTTP 410 responses from IMDS for at least 70 seconds. Allow for that retry window when setting a token request timeout.

### On-behalf-of client assertions

Starting in 1.12.0, `OnBehalfOfCredential` accepts a callback to supply the application's client assertion alongside the incoming user assertion.

### Persistent cache for client assertions

Starting in 1.12.0, set `ClientAssertionCredentialOptions.TokenCachePersistenceOptions` to a `TokenCachePersistenceOptions` instance to enable a persistent token cache for `ClientAssertionCredential`.

### PowerShell secure token compatibility

Use 1.14.1 or later with Az.Accounts 5.0.0 or Az 14.0.0 and later. Those PowerShell versions return a `PSSecureAccessToken` with a `SecureString` token, which `AzurePowerShellCredential` supports starting in 1.14.1.

### Shared token cache retirement

Version 1.15.0 deprecates `SharedTokenCacheCredential` and its options and removes it from `DefaultAzureCredential`. For brokered sign-in, migrate to `InteractiveBrowserCredential` with the broker.

### Tenant allowlist matching in .NET

Starting in 1.15.0, `AdditionallyAllowedTenants` matches tenant IDs case-insensitively, including IDs returned in `WWW-Authenticate` challenges.

### Token refresh hints

Starting in 1.12.0, credentials propagate `AccessToken.RefreshOn` when MSAL supplies it. For tokens expiring more than two hours in the future, `ManagedIdentityCredential` sets the refresh time halfway through the token's lifetime.

### Visual Studio Code brokered sign-in

Version 1.15.0-beta.1 restores `VisualStudioCodeCredential` to `DefaultAzureCredential` with brokered single sign-on on Windows, macOS, and Linux. Reference `Azure.Identity.Broker` to use it.

## Azure Identity for Go

### Authentication required errors

v1.6.0-beta.2 replaces `ErrAuthenticationRequired` with `AuthenticationRequiredError`. The struct carries the `TokenRequestOptions` from the `GetToken` call that returned it.

### Azure Pipelines service connections

v1.7.0 adds `AzurePipelinesCredential` for service connections configured with workload identity federation. When migrating from v1.6.0-beta.4, pass the values previously read from environment variables to `NewAzurePipelinesCredential` and use `AzurePipelinesCredentialOptions` in place of `AzurePipelinesServiceConnectionCredentialOptions`.

### Azure PowerShell sign-in

Go's `AzurePowerShellCredential` is available in v1.13.0 and uses the identity already signed in to Azure PowerShell.

### Claims challenges with CLI credentials

Starting in v1.12.0, `AzureCLICredential.GetToken` and `AzureDeveloperCLICredential.GetToken` return an error when `TokenRequestOptions.Claims` is set. Use a claims-capable credential for requests that need to satisfy a challenge.

### Continuous Access Evaluation

Starting in v1.4.0-beta.5, set `TokenRequestOptions.EnableCAE` to request a CAE token with a service principal credential. SDK clients that support CAE set it automatically, replacing the earlier credential-wide default and `AZURE_IDENTITY_DISABLE_CP1` setting.

### Credential chain fallback

Starting in v1.11.0, a developer-tool credential error lets `DefaultAzureCredential` try its next credential. Since v1.8.1, an unexpected IMDS response, such as a response from a proxy, lets both `DefaultAzureCredential` and `ChainedTokenCredential` advance.

### Default credential selection

In v1.10.0, `AZURE_TOKEN_CREDENTIALS=dev` selects the Azure CLI and Azure Developer CLI credentials, while `prod` selects environment, workload identity, and managed identity credentials. Starting in v1.11.0-beta.1, a credential type name selects that credential alone, and in v1.12.0, setting `RequireAzureTokenCredentials` makes construction fail if the variable is unset or empty.

```sh
export AZURE_TOKEN_CREDENTIALS=WorkloadIdentityCredential
```

```go
cred, err := azidentity.NewDefaultAzureCredential(&azidentity.DefaultAzureCredentialOptions{
    RequireAzureTokenCredentials: true,
})
```

### Go managed identity on Azure Container Instances

In `azidentity` v1.8.1, `DefaultAzureCredential` can use managed identity on Azure Container Instances after a fix to credential selection on that host.

### Instance discovery in private clouds

Starting in v1.3.0-beta.3, set `DisableInstanceDiscovery: true` on credential options to skip the Microsoft Entra instance metadata request in private or disconnected clouds. For AD FS authentication on Azure Stack, specify `adfs` as the tenant for a service principal or user credential.

### Managed identity selected through the default chain

Starting in v1.13.0, `AZURE_TOKEN_CREDENTIALS=ManagedIdentityCredential` makes `DefaultAzureCredential` use the direct credential's retry policy and skip the IMDS availability probe. The direct credential's default IMDS retry window is about 70 seconds as of v1.11.0-beta.1, and its retryable responses include HTTP 410 and 503.

### Managed identity selectors

v1.8.0-beta.3 adds `azidentity.ObjectID` as a selector for `ManagedIdentityCredentialOptions.ID`. Since v1.8.0-beta.2, the constructor rejects user-assigned selectors on Azure Arc, Cloud Shell, and Service Fabric, and Azure ML accepts a client ID but rejects a resource ID.

```go
cred, err := azidentity.NewManagedIdentityCredential(&azidentity.ManagedIdentityCredentialOptions{
    ID: azidentity.ObjectID(objectID),
})
```

### Minimum Go version

Starting with `azidentity` v1.14.0, builds require Go 1.25 or later.

### On-behalf-of client assertions

v1.6.0 adds `NewOnBehalfOfCredentialWithClientAssertions` to authenticate the app with a client assertion, such as a federated credential, during an on-behalf-of exchange.

### Persistent token caches

The persistent cache API returns in v1.8.0-beta.1 with mandatory encryption and separate cache and credential construction. Use the package's `PersistentUserAuthentication` example when migrating code from the earlier `TokenCachePersistenceOptions` API.

### Re-evaluating a credential chain

Since v0.13.0, `ChainedTokenCredential` and `DefaultAzureCredential` reuse the first successful credential on later token requests. Set `RetrySources: true` on a custom chain to start again from the first source on each call.

```go
cred, err := azidentity.NewChainedTokenCredential(
    []azcore.TokenCredential{first, second},
    &azidentity.ChainedTokenCredentialOptions{RetrySources: true},
)
```

### Token refresh hints

Starting in v1.9.0, `GetToken` populates `AccessToken.RefreshOn` when the token provider supplies a refresh time.

### Unavailable credentials in custom chains

Starting in v1.3.0-beta.2, return an error created with `azidentity.NewCredentialUnavailableError` when a custom credential cannot authenticate and its enclosing `ChainedTokenCredential` should try the next source.

### Workload identity bindings

In v1.14.0-beta.2, opt in on a direct `WorkloadIdentityCredential` with `EnableAzureTokenProxy: true`. v1.14.0-beta.3 renames the field to `EnableAzureProxy`, and stable v1.14.0 removes it, with its return scheduled for v1.15.0-beta.1.

```go
// azidentity v1.14.0-beta.3
cred, err := azidentity.NewWorkloadIdentityCredential(&azidentity.WorkloadIdentityCredentialOptions{
    EnableAzureProxy: true,
})
```

## Azure Identity for Java

### AKS workload identity token proxy

The 1.19.0 beta series adds an opt-in token proxy for AKS, configured through `AZURE_KUBERNETES_TOKEN_PROXY`, `AZURE_KUBERNETES_CA_FILE`, `AZURE_KUBERNETES_CA_DATA`, and `AZURE_KUBERNETES_SNI_NAME`. Use `enableAzureProxy()` in 1.19.0-beta.2, which renames beta.1's `enableAzureTokenProxy()`.

```java
var credential = new WorkloadIdentityCredentialBuilder()
    .tenantId(tenantId)
    .clientId(clientId)
    .tokenFilePath(tokenFilePath)
    .enableAzureProxy()
    .build();
```

### Azure PowerShell token compatibility

Starting in 1.16.3, `AzurePowerShellCredential` supports tenant-specific token retrieval and handles PowerShell token responses that use `SecureString`.

### Brokered developer sign-in

Version 1.17.0 restores `VisualStudioCodeCredential` with brokered sign-in using the account signed in to VS Code. With `azure-identity-broker` installed, `DefaultAzureCredential` can also authenticate as the currently signed-in Windows user at the end of the chain.

### Certificate chain from environment configuration

Starting in 1.13.1, set `AZURE_CLIENT_SEND_CERTIFICATE_CHAIN=true` or `AZURE_CLIENT_SEND_CERTIFICATE_CHAIN=1` for subject name and issuer authentication with `EnvironmentCredential`. The setting also applies when `DefaultAzureCredential` selects `EnvironmentCredential`.

### Claims challenges in tool-based credentials

Starting in 1.18.0, `AzureDeveloperCliCredential` forwards claims from `TokenRequestContext` as `--claims`, which requires azd 1.18.1 or later. `AzureCliCredential` and `AzurePowerShellCredential` throw `CredentialUnavailableException` for claims-bearing requests and direct callers to use Azure PowerShell with `-ClaimsChallenge`.

### Default chain continuation and credential reuse

Starting in 1.10.0, `DefaultAzureCredential` continues after a developer credential fails to acquire a token, while deployed credentials retain their existing stop behavior. Starting in 1.12.0, it caches the last successful credential and tries it directly on subsequent requests.

### Default credential selection

In 1.16.1, set `AZURE_TOKEN_CREDENTIALS` to `prod` for environment, workload identity, and managed identity credentials or to `dev` for developer credentials. Starting in 1.17.0, a credential class name selects that credential alone, for example `AZURE_TOKEN_CREDENTIALS=WorkloadIdentityCredential`.

### IntelliJ sign-in compatibility

Starting in 1.14.0, `IntelliJCredential` requires Azure Toolkit for IntelliJ newer than 3.52. The old KeePass path setters are deprecated in 1.15.0.

### Managed identity object ID

Starting in 1.14.0, a user-assigned managed identity can be selected by object ID with `new ManagedIdentityCredentialBuilder().objectId(objectId).build()`.

### Managed identity probing and retries

Version 1.12.0 raises the IMDS probe timeout to one second and sets the managed identity retry default to five retries with exponential backoff starting at 800 ms. Starting in 1.18.1, setting `AZURE_TOKEN_CREDENTIALS=ManagedIdentityCredential` makes `DefaultAzureCredential` skip the availability probe and enable exponential-backoff retries.

### MSAL token request retries

The unreleased 1.19.0-beta.3 changelog disables MSAL's internal retries for confidential clients, managed identity, and public clients. Account for the removed retries when setting token request deadlines.

### Noninteractive Azure Developer CLI token requests

Starting in 1.18.0, `AzureDeveloperCliCredential` passes `--no-prompt` to `azd auth token` to prevent hangs when `AZD_DEBUG` is set.

### On-behalf-of client assertions

Starting in 1.14.0, `OnBehalfOfCredential` can use a client assertion to authenticate the application alongside the incoming user assertion.

### Required environment variables

In 1.18.0, `DefaultAzureCredentialBuilder.requireEnvVars(AzureIdentityEnvVars...)` makes `build()` throw `IllegalStateException` if any required variable is missing or empty.

```java
var credential = new DefaultAzureCredentialBuilder()
    .requireEnvVars(AzureIdentityEnvVars.AZURE_TOKEN_CREDENTIALS)
    .build();
```

### Shared token cache removal

Version 1.17.0 removes `SharedTokenCacheCredential` from `DefaultAzureCredential` and deprecates both the credential and its builder.

### Token scopes containing underscores

*Azure Identity 1.15.1.*

Token requests in `azure-identity` for Java now work with scopes containing underscores.

### Username and password credential deprecation

The 1.16.0 release line deprecates `UsernamePasswordCredential` and its builder. `EnvironmentCredential` emits a deprecation warning when it authenticates with a username and password.

## Azure Identity for JavaScript

### Access token refresh hints

Starting in 4.5.0-beta.3, `AccessToken.refreshAfterTimestamp` can tell a custom token cache when to refresh the token ahead of expiry.

### AKS workload identity token proxy

The 4.14.0 beta adds token proxy support for AKS identity bindings. Opt in on a directly constructed `WorkloadIdentityCredential`. Use `enableAzureProxy` starting in 4.14.0-beta.2, which renames beta.1's `enableAzureKubernetesTokenProxy`.

```js
import { WorkloadIdentityCredential } from "@azure/identity";

const credential = new WorkloadIdentityCredential({
  tenantId,
  clientId,
  tokenFilePath,
  enableAzureProxy: true,
});
```

### Azure CLI subscription selection

*Azure Identity 4.7.0.*

Set `subscription` in the JavaScript `AzureCliCredential` constructor options to select the Azure CLI subscription used to acquire tokens.

```js
import { AzureCliCredential } from "@azure/identity";

const credential = new AzureCliCredential({
  subscription: "00000000-0000-0000-0000-000000000000",
});
```

### Azure PowerShell secure token responses

Version 4.5.0-beta.2 adds support for `AsSecureString` responses in `AzurePowerShellCredential`. Version 4.10.2 fixes token conversion on PowerShell versions whose `ConvertFrom-SecureString` lacks `-AsPlainText`.

### Brokered developer sign-in

Version 4.11.0 restores `VisualStudioCodeCredential` to `DefaultAzureCredential` with brokered sign-in through the account signed in to VS Code. Installing `@azure/identity-broker` and registering its plugin with `useIdentityPlugin` also enables the currently signed-in Windows account at the end of the chain.

### Brokered proof-of-possession tokens

Version 4.5.0 adds signed HTTP request proof-of-possession support through `GetTokenOptions` and `AccessToken` for `InteractiveBrowserCredential` with the native `@azure/identity-broker` plugin.

### Certificate-chain authentication from the environment

Starting in 4.5.0-beta.2, configure subject-name and issuer authentication with `AZURE_CLIENT_SEND_CERTIFICATE_CHAIN` in `EnvironmentCredential`, including when the credential is used through `DefaultAzureCredential`.

### Claims challenges in tool-based credentials

In 4.12.0, `AzureCliCredential`, `AzurePowerShellCredential`, and `AzureDeveloperCliCredential` throw `CredentialUnavailableError` when `getToken` receives `claims`. Use a claims-capable credential if the service requires a challenge.

### Claims on authentication errors

Starting in 4.14.0-beta.4, `AuthenticationRequiredError.cause` preserves the underlying MSAL error. Read `cause.claims` when that error supplies a claims challenge.

### Cloudflare Workers module resolution

Starting in 4.9.0, `@azure/identity` provides a `workerd` conditional export for Cloudflare Workers.

### Continuous Access Evaluation and persistent caches

Starting in 3.3.0, SDKs request Continuous Access Evaluation per token request and the `AZURE_IDENTITY_DISABLE_CP1` setting is removed. Persistent cache names now distinguish CAE and non-CAE tokens, so applications on opposite sides of the upgrade can read different cache files.

### Default credential selection

In 4.10.0, `AZURE_TOKEN_CREDENTIALS=prod` selects deployed-service credentials and `AZURE_TOKEN_CREDENTIALS=dev` selects developer-tool credentials. Starting in 4.11.0, use a supported credential name such as `AZURE_TOKEN_CREDENTIALS=AzureCliCredential` to select it alone.

### Developer tool process execution

Starting in 4.13.2, developer credentials execute their commands directly. If automation relied on a shell alias or function, make the corresponding executable available to the Node.js process on `PATH`.

### Germany cloud authority deprecation

*Azure Identity 4.7.0.*

Remove `AzureAuthorityHosts.AZURE_GERMANY` from authority configuration. The constant is deprecated following the closure of the Germany cloud.

### Interactive sign-in with multiple accounts

*Azure Identity 4.7.0.*

When multiple accounts are available, `InteractiveBrowserCredential` now uses the supplied `loginHint` to determine the sign-in prompt.

### JavaScript allowed-tenant environment setting

*2026-10-microsoft-azure-release-notes.*

In `@azure/identity` 4.14.0, `EnvironmentCredential` and `DefaultAzureCredential` honor `AZURE_ADDITIONALLY_ALLOWED_TENANTS`. An explicit `additionallyAllowedTenants` option takes precedence.

### JavaScript CLI credentials on Windows

Starting in 4.8.0, `AzureCliCredential` and `AzureDeveloperCliCredential` supply a missing `SystemRoot` setting on Windows and log a warning, so token acquisition can proceed in processes with a reduced environment.

### JavaScript interactive browser callback migration

*2026-10-microsoft-azure-release-notes.*

`@azure/identity` 4.14.1 upgrades `@azure/msal-node` to `^7.1.0`, making `form_post` callbacks mandatory for interactive browser authentication. Custom redirect handlers must accept an HTTP form POST.

### JavaScript managed identity constructor options

*2026-09-microsoft-azure-release-notes.*

In `@azure/identity` 4.13.3, `DefaultAzureCredential` forwards constructor options to `ManagedIdentityCredential` when `AZURE_TOKEN_CREDENTIALS=ManagedIdentityCredential` selects it.

### JavaScript managed identity option forwarding regression

*2026-10-microsoft-azure-release-notes.*

Upgrade from `@azure/identity` 4.14.0 to 4.14.1 if you pin `DefaultAzureCredential` to managed identity through `AZURE_TOKEN_CREDENTIALS` and supply `managedIdentityClientId` or `managedIdentityResourceId`. Version 4.14.1 restores forwarding for those constructor options.

### JavaScript sign-in with single-instance browsers

*2026-09-microsoft-azure-release-notes.*

In `@azure/identity` 4.13.3, `InteractiveBrowserCredential` can sign in when the default browser is already running and allows only one instance. The credential opens the sign-in page without forcing a new browser instance.

### JavaScript user-assigned managed identity on Azure Arc

*2026-09-microsoft-azure-release-notes.*

`@azure/identity` 4.13.3 adds user-assigned managed identity support on Azure Arc and raises its `@azure/msal-node` dependency to `^6.0.0`.

### JavaScript VS Code prompts without a broker

Version 4.12.0 fixes an unwanted interactive sign-in prompt from `VisualStudioCodeCredential` when the broker plugin is registered but the broker is unavailable.

### JavaScript wrapped error causes

*2026-09-microsoft-azure-release-notes.*

In `@azure/identity` 4.13.3, inspect the wrapper's `cause` to retrieve the original error when the library wraps a caught error.

### Managed identity on Service Fabric

*Azure Identity 4.7.0.*

`ManagedIdentityCredential` now throws on Service Fabric when configured with a user-assigned identity. For a system-assigned identity, use `new ManagedIdentityCredential()`.

### Managed identity probing and retries

In 4.13.0, setting `AZURE_TOKEN_CREDENTIALS=ManagedIdentityCredential` makes `DefaultAzureCredential` skip the availability probe and retry with exponential backoff. IMDS probing defaults to five retries starting in 4.1.0, and 4.11.0-beta.1 adds an IMDS HTTP 410 retry window of at least 70 seconds.

### Managed identity selection and Cloud Shell

Version 4.5.0-beta.3 adds object ID selection to `ManagedIdentityCredential`. It also makes the credential reject user-assigned identities on Cloud Shell. Use the system-assigned identity there.

### Native ES modules

*Azure Identity 4.7.0.*

`@azure/identity` now ships both native ESM and CommonJS, so Node.js ES modules can import it directly.

### On-behalf-of client assertions

Starting in 4.4.0, pass a `getAssertion` callback in the `OnBehalfOfCredential` constructor options to supply the application's own client assertion alongside the incoming user assertion.

### Persistent cache for client assertions

Starting in 4.5.0-beta.3, register the `cachePersistencePlugin` from `@azure/identity-cache-persistence` with `useIdentityPlugin` and pass `tokenCachePersistenceOptions: { enabled: true }` in the `ClientAssertionCredential` options to persist its token cache.

### Required environment variables

In 4.12.0, `DefaultAzureCredential` accepts a single variable name or an array in `requiredEnvVars`. The names come from `DefaultAzureCredentialEnvVars`. Construction throws an error listing all variables that are unset or empty.

```js
import { DefaultAzureCredential } from "@azure/identity";

const credential = new DefaultAzureCredential({
  requiredEnvVars: "AZURE_TOKEN_CREDENTIALS",
});
```

### Silent authentication account selection

*Azure Identity 4.7.0.*

Silent authentication now requires an account in memory or a matching account in the persistent cache. To reuse a persisted account, enable `tokenCachePersistenceOptions.enabled` and provide its `authenticationRecord` when constructing the credential.

### Username and password credential deprecation

Version 4.8.0 deprecates `UsernamePasswordCredential` and its options. Starting in 4.10.0, `EnvironmentCredential` also warns when configured for username/password authentication, a flow that cannot satisfy MFA.

## Azure Identity for Python

### Access token refresh hints

Starting in 1.18.0, credentials implement `SupportsTokenInfo` or `AsyncSupportsTokenInfo`. Use `get_token_info` to obtain `AccessTokenInfo`, which carries a suggested refresh time when available.

### AKS workload identity token proxy

The 1.26.0 beta adds token proxy support for AKS identity bindings. Set `enable_azure_proxy=True` on `WorkloadIdentityCredential` starting in 1.26.0b2, which renames 1.26.0b1's `use_token_proxy` keyword.

```python
from azure.identity import WorkloadIdentityCredential

credential = WorkloadIdentityCredential(enable_azure_proxy=True)
```

*2026-10-microsoft-azure-release-notes.*

AKS identity binding mode is available in stable `azure-identity` 1.27.0, exclusively through a directly constructed `WorkloadIdentityCredential`.

### Azure CLI subscription selection

*Azure Identity 1.20.0.*

Pass `subscription` to Python's `AzureCliCredential` to select the Azure CLI subscription used for token acquisition.

```python
from azure.identity import AzureCliCredential

credential = AzureCliCredential(subscription="00000000-0000-0000-0000-000000000000")
```

### Azure Pipelines service connections

When migrating `AzurePipelinesCredential` from 1.17.0b1 to 1.17.0, pass the pipeline job's access token explicitly with the required `system_access_token=token` constructor argument for the federated service connection.

### Brokered developer sign-in

Version 1.24.0 restores `VisualStudioCodeCredential` to the default chain using the VS Code Azure Resources extension and the `azure-identity-broker` package. With that package installed, the chain can also use the current Windows account at the end, including when `AZURE_TOKEN_CREDENTIALS=dev`.

### Claims challenges in tool-based credentials

Starting in 1.24.0, `AzureCliCredential` and `AzurePowerShellCredential` raise `ClientAuthenticationError` if `get_token` or `get_token_info` receives claims. `AzureDeveloperCliCredential` supports claims in both methods starting in 1.25.0.

### Credential HTTP pipeline policies

The unreleased 1.26.0b3 changelog adds the constructor keywords `headers_policy`, `logging_policy`, `http_logging_policy`, `proxy_policy`, `user_agent_policy`, `custom_hook_policy`, and `retry_policy` for overriding built-in policies. Pass custom policies through `per_call_policies` or `per_retry_policies` to control when they run.

```python
from azure.core.pipeline.policies import RetryPolicy
from azure.identity import ClientSecretCredential

credential = ClientSecretCredential(
    tenant_id, client_id, client_secret, retry_policy=RetryPolicy(retry_total=2)
)
```

### Default credential selection

In 1.23.0, `AZURE_TOKEN_CREDENTIALS=prod` selects environment, workload identity, and managed identity credentials, while `dev` selects developer credentials, including the shared token cache. In 1.24.0, a credential class name can select a single credential, and 1.25.0 adds `require_envvar=True` to require `AZURE_TOKEN_CREDENTIALS` when constructing `DefaultAzureCredential`.

```python
import os
from azure.identity import DefaultAzureCredential

os.environ["AZURE_TOKEN_CREDENTIALS"] = "AzureCliCredential"
credential = DefaultAzureCredential(require_envvar=True)
```

### Developer tool timeouts

In 1.13.0, `DefaultAzureCredential(process_timeout=30)` configures the subprocess timeout for the Azure CLI, Azure Developer CLI, and Azure PowerShell credentials in its chain. Use `process_timeout` when migrating from 1.13.0b4's `developer_credential_timeout`.

### Direct execution of Azure CLIs

*Azure Identity 1.20.0.*

`AzureCliCredential` and `AzureDeveloperCliCredential` now launch `az` and `azd` directly, respectively. If automation relied on a shell alias or function, put the corresponding executable on the Python process's `PATH`.

### Managed identity probing and retries

Starting in 1.25.1, `AZURE_TOKEN_CREDENTIALS=ManagedIdentityCredential` makes `DefaultAzureCredential` skip the IMDS probe and use the standalone credential's full retry logic. Version 1.24.0 retries IMDS HTTP 410 responses for at least 70 seconds, and 1.16.0 changes the IMDS retry backoff factor to 0.8, configurable with `ManagedIdentityCredential(retry_backoff_factor=2)`.

### Managed identity selectors

Use `client_id` for a client ID or supply a host-supported identifier through `identity_config`, for example `ManagedIdentityCredential(identity_config={"object_id": object_id})`. Version 1.18.0 adds validation for conflicting selectors such as `object_id` and `resource_id`, and 1.22.0 rejects either constructor option at token request time on Service Fabric.

### Minimum Python version

Starting in 1.22.0, `azure-identity` requires Python 3.9 or later.

### MSAL dependency constraints

Version 1.25.2 requires `msal>=1.31.0`, and 1.25.3 raises the minimum to 1.35.1. The unreleased 1.26.0b3 changelog temporarily caps `msal` at `<1.38.0` for compatibility with synchronous Service Fabric managed identity.

*2026-09-microsoft-azure-release-notes.*

`azure-identity` 1.26.0 requires `msal>=1.39.0` and restores synchronous Service Fabric managed identity authentication with MSAL 1.39.0 and later. Update dependency pins to allow the new minimum.

### On-behalf-of client authentication

The 1.17.0b2 release adds `client_assertion_func` to `OnBehalfOfCredential` for supplying the application's assertion alongside `user_assertion`. The 1.18.0b2 release adds `send_certificate_chain=True` when using a certificate with synchronous `OnBehalfOfCredential`.

### Python account selection in shared token caches

*2026-09-microsoft-azure-release-notes.*

Upgrade to `azure-identity` 1.26.0 when sharing a token cache across accounts with `AuthorizationCodeCredential` or asynchronous `OnBehalfOfCredential`. The update fixes cases where either credential could return another account's cached token.

### Python async on-behalf-of token reuse

*2026-10-microsoft-azure-release-notes.*

In `azure-identity` 1.27.0, asynchronous `OnBehalfOfCredential` instances can share cached access and refresh tokens for the same user assertion, including when using `TokenCachePersistenceOptions`. Older entries without assertion binding require a fresh token exchange.

### Python asynchronous certificate signing

Starting in 1.21.0, the asynchronous `CertificateCredential` signs certificate assertions with PS256 and PSS padding for tenants outside AD FS.

### Python asynchronous client assertions

*2026-11-microsoft-azure-release-notes.*

In `azure-identity` 1.27.1, asynchronous `ClientAssertionCredential` accepts an awaitable assertion callback as well as a callback that returns a string. Asynchronous `AzurePipelinesCredential` uses asynchronous transport lifecycle methods and lets the event loop continue during OIDC token requests.

### Python Azure Developer CLI error format

*2026-10-microsoft-azure-release-notes.*

With Azure Developer CLI 1.23.7 or later, upgrade to `azure-identity` 1.27.0 to get the underlying CLI error text in `AzureDeveloperCliCredential`'s `ClientAuthenticationError` in place of raw JSON.

### Python Azure Developer CLI token expiration

*2026-11-microsoft-azure-release-notes.*

In `azure-identity` 1.27.1, synchronous and asynchronous `AzureDeveloperCliCredential` interpret `expiresOn` from `azd auth token` as UTC, so the resulting `expires_on` is correct on hosts outside UTC.

### Python Continuous Access Evaluation caches

Version 1.24.0 fixes use of the Continuous Access Evaluation token caches by `AuthorizationCodeCredential` and by the asynchronous `OnBehalfOfCredential`.

### Python credential request IDs

The unreleased 1.26.0b3 changelog adds `RequestIdPolicy` to the default credential pipeline, giving each outgoing credential HTTP request an `x-ms-client-request-id` for correlation.

### Python macOS persistent token cache isolation

*2026-10-microsoft-azure-release-notes.*

`azure-identity` 1.27.0 isolates persistent token caches on macOS when using custom cache names or Continuous Access Evaluation (CAE) caches.

### Python refresh of expired tokens

Python 1.25.3 fixes a case where the retry delay from a recent token request could suppress a refresh after the cached token had already expired.

### Python user-assigned managed identity on Azure Arc

*2026-09-microsoft-azure-release-notes.*

In `azure-identity` 1.26.0, `ManagedIdentityCredential` on Arc-enabled servers accepts a client ID, object ID, or resource ID to select a user-assigned identity. It rejects token responses that fail to confirm the requested identity.

### Regional authority autodetection

The 1.13.0b2 changelog adds `AZURE_REGIONAL_AUTHORITY_NAME=TryAutoDetect` to let the library discover the regional authority automatically.

### Shared token cache fallback

Starting in 1.25.0, a refresh failure in `SharedTokenCacheCredential` raises `CredentialUnavailableError` inside `DefaultAzureCredential`, allowing the chain to try the next credential.

### Tenant overrides with the organizations authority

Starting in 1.25.0, credentials configured with the `organizations` tenant, such as `InteractiveBrowserCredential` and `DeviceCodeCredential`, can honor a specific tenant supplied to `get_token` or `get_token_info`.

### Token cache bypass for claims

Version 1.25.2 fixes affected credentials to bypass the token cache when `get_token` or `get_token_info` receives claims.

## Azure PowerShell authentication and contexts

### App Configuration endpoints in custom environments

Az.Accounts 4.1.0 adds the App Configuration endpoint suffix and resource ID to the built-in China and US Government environments. Starting in 5.4.0, pass both values to `Add-AzEnvironment` or `Set-AzEnvironment` when configuring a custom cloud.

```powershell
Set-AzEnvironment -Name $environmentName -AzureAppConfigurationEndpointSuffix $suffix -AzureAppConfigurationEndpointResourceId $resourceId
```

### Authentication assembly .NET target

Az.Accounts 5.3.0 deprecates .NET 6.0 for the authentication assembly load context and builds that component on .NET 8.0.

### Built-in Azure Germany environment removed

Az.Accounts 2.10.2 removes Azure Germany from the built-in environments available to `Connect-AzAccount`.

### Claims challenge sign-in

Az.Accounts 5.2.0 adds `-ClaimsChallenge` to `Connect-AzAccount` for MFA claims challenges.

```powershell
Connect-AzAccount -ClaimsChallenge $claimsChallenge
```

### Clearing brokered authentication state

Starting in 5.2.0, `Clear-AzContext` clears the token cache when brokered authentication is enabled.

### Continuous Access Evaluation for service principals

Starting in 2.15.1, Az.Accounts enables Continuous Access Evaluation for all service principal sign-in methods.

### Custom cloud metadata discovery

Version 2.12.0 adds support for ARM metadata API version `2022-09-01` for environment initialization and discovery. Version 2.12.4 makes `gallery` optional in metadata used by `Add-AzEnvironment` and `Set-AzEnvironment`.

### Device-code sign-in messages

Starting in 2.16.0, `Connect-AzAccount` writes device-code sign-in instructions to PowerShell's information stream. Capture stream 6 if automation needs to display or process the instructions.

### Discovered Graph URLs without a trailing slash

Az.Accounts 5.5.1 populates `MicrosoftGraphUrl` even when the endpoint in ARM metadata has no trailing slash. For explicit configuration, `Add-AzEnvironment` and `Set-AzEnvironment` have accepted `-MicrosoftGraphUrl` and `-MicrosoftGraphEndpointResourceId` since 2.7.0.

### Error record persistence is opt-in

Az.Accounts 3.0.0 removes `DisableErrorRecordsPersistence` and makes file-based error recording opt-in. Enable it with `Set-AzConfig -EnableErrorRecordsPersistence $true`.

### Explicit secure token output

In Az.Accounts 4.0.1, passing `-AsSecureString` to `Get-AzAccessToken` suppresses the warning about the upcoming token type change. Az.Accounts 5.0.1 guarantees a `SecureString` in the `Token` property when the switch is set.

```powershell
$token = (Get-AzAccessToken -AsSecureString).Token
```

### Federated sign-in in sovereign clouds

Az.Accounts 2.15.0 fixes federated sign-in with `Connect-AzAccount -FederatedToken` in sovereign clouds.

### Managed identity endpoint parameters removed

Az.Accounts 2.3.0 removes `-ManagedServiceHostName`, `-ManagedServicePort`, and `-ManagedServiceSecret` from `Connect-AzAccount`. Use `MSI_ENDPOINT` for the endpoint and `MSI_SECRET` for the secret.

### Managed identity subscription tenant errors

Starting in Az.Accounts 5.5.3, `Get-AzSubscription -TenantId $tenantId` throws if the tenant differs from the current managed identity context. Scripts that relied on an empty result need to handle the error.

### Preselect a user for interactive sign-in

In 2.7.0, `Connect-AzAccount` accepts `-AccountId` in the `UserWithSubscriptionId` parameter set. Pass the username when signing in interactively with a subscription ID.

### Removed profile cmdlets

Az.Accounts 2.1.0 removes `Get-AzProfile` and `Select-AzProfile`.

### Removed Resolve-Error alias

In 4.0.0, replace `Resolve-Error` with `Resolve-AzError` in scripts.

### REST confirmation switches

Starting in 2.9.1, `Invoke-AzRestMethod` supports PowerShell's `-WhatIf` and `-Confirm` switches.

### REST long-running operations

Az.Accounts 4.0.0 adds long-running operation support to `Invoke-AzRestMethod` for asynchronous ARM requests.

### REST pagination

Starting in 5.3.0, `Invoke-AzRestMethod -Paginate` follows server-side pagination for an ARM list request.

```powershell
Invoke-AzRestMethod -Method GET -Path $armListPath -Paginate
```

### Scope for Az configuration updates

Az.Accounts 4.0.1 fixes `Update-AzConfig -AppliesTo` so configuration updates respect the specified scope.

### Service principal credentials and saved contexts

Version 2.7.0 removes `ServicePrincipalSecret` and `CertificatePassword` from `PSAzureRmAccount`. Version 2.10.4 stores those credentials in AzKeyStore, and starting in 2.13.0 `Save-AzContext` retrieves them from that store when saving a context.

### Service principal SSH certificates

Starting in 5.5.0, `SshCredentialFactory` can generate SSH certificates for service principals.

### Signed dependency assemblies

Az.Accounts 4.0.2 fixes unsigned copies of `System.Buffers.dll` and `System.Memory.dll` in the module.

### SSH authentication scope

In 5.1.0, `Set-AzEnvironment -SshAuthScope` can set the scope used by SSH cmdlets. Starting in 5.3.4, Az SSH cmdlets handle certificate authentication across Azure clouds automatically, and `-SshAuthScope` has no effect on either environment cmdlet.

### SSH cmdlets with WAM

Starting in 3.0.5, `Export-AzSshConfig` and `Enter-AzVM` work with WAM enabled.

### Subscription lookup by name

Starting in 2.10.0, `Get-AzSubscription -SubscriptionName $name` returns all matching subscriptions. Version 2.10.1 deduplicates results when the same subscription is visible through multiple tenants.

### WAM support by sign-in flow

Az.Accounts 2.11.2 adds Web Account Manager support on ARM64 Windows, and 2.15.1 adds personal Microsoft account sign-in through WAM. Starting in 3.0.1, device-code and username/password sign-ins bypass WAM.

### Warnings for secrets in cmdlet output

Version 2.16.0 introduces opt-in detection of secrets in cmdlet output through `Set-AzConfig -DisplaySecretsWarning $true`. Version 3.0.0 enables the warnings by default.

## Defender and security administration

### Data boundary administration

Azure CLI 2.66.0 adds `az data-boundary show` to look up the boundary at a specified scope, `az data-boundary show-tenant` to look it up at tenant scope, and `az data-boundary create` to assign a tenant to a data boundary.

### Defender for APIs connections

Starting in 2.58.0, use `az security api-collection` to manage connections between Azure API Management APIs and Defender for APIs.

### Defender for Cloud configuration arguments

In 2.61.0, `az security contact create` deprecates `--alerts-admins` and `--email`, and `az security setting update` deprecates `--enabled`.

### Multicloud Defender security connectors

Starting in 2.58.0, use `az security security-connector` to manage connections for cloud security posture management and workload protection across cloud providers.

## Key Vault and Managed HSM

### AES key size in Key Vault output

*Azure CLI 2.88.0.*

`az keyvault key show` and `az keyvault key list` report the size of AES keys.

### Azure PowerShell version for Key Vault management

Use Azure PowerShell `16.3.0` or later for Key Vault management commands that need API version `2026-02-01` or later.

### Creating a vault with access policies

Set the Boolean `properties.enableRbacAuthorization` to `false` when creating a `Microsoft.KeyVault/vaults` resource with API version `2026-02-01` or later. The dedicated CLI and PowerShell commands expose this setting with the following flags.

```sh
az keyvault create --name "$vault_name" --resource-group "$resource_group" \
  --location "$location" --enable-rbac-authorization false
```

```powershell
New-AzKeyVault -Name $vaultName -ResourceGroupName $resourceGroupName `
    -Location $location -DisableRbacAuthorization
```

### Data-plane SDKs and the management API retirement

Keep your current Key Vault data-plane SDK versions for key, secret, and certificate operations when upgrading SDKs for the February 27, 2027 management API retirement. [Control plane SDK releases](https://learn.microsoft.com/en-us/azure/key-vault/general/whats-new#control-plane-sdk-releases)

### Default Key Vault certificate policy output

In 2.0.6, `az keyvault certificate get-default-policy` exposes `validity_in_months` in place of `expires` and `not_before`. Update consumers of the default policy to read the validity period in months.

### External keys in Managed HSM

*Azure CLI 2.88.0.*

Use the preview `az keyvault ekm-connection` command group to manage External Key Manager connections. Set `--external-key-id` on `az keyvault key create` to create an EKM-backed key in Managed HSM.

### Inspecting the vault access model

An existing vault uses access policies when `properties.enableRbacAuthorization` is `false` or `null`, and uses Azure RBAC when it is `true`. In PowerShell, fetch the full vault with `Get-AzKeyVault -ResourceGroupName $resourceGroupName -VaultName $vaultName` and read its `EnableRbacAuthorization` property.

```sh
az keyvault show --name "$vault_name" --resource-group "$resource_group" \
  --query '{name:name, rbacEnabled:properties.enableRbacAuthorization}' --output json
```

### Key rotation policy auditing

Use the built-in Azure Policy for Key Vault key rotation to audit whether keys have rotation configured according to your organization's requirements. [Key rotation governance](https://learn.microsoft.com/en-us/azure/key-vault/keys/how-to-configure-key-rotation#configure-key-rotation-policy-governance)

### Key Vault access policy permission casing

Starting in 2.0.17, `az keyvault set-policy` accepts permission names regardless of letter case.

### Key Vault authentication on Azure Stack with AD FS

Version 2.0.19 fixes Key Vault command authentication when Azure Stack uses AD FS.

### Key Vault authorization default in the CLI

Starting in 2.61.0, `az keyvault create` defaults `--enable-rbac-authorization` to `true`. This CLI default applies independently of the later control plane API default.

### Key Vault certificate encoding and validity

In 2.0.6, pass `-e PEM` or `-e DER` to `az keyvault certificate download` in place of the old encoding values. On `az keyvault certificate create`, remove `--expires` and `--not-before`, and use `--validity 12` to override the policy's validity period to 12 months.

### Key Vault commands behind a proxy

Azure CLI 2.0.18 adds proxy support for `az keyvault` commands, allowing them to run from environments that route outbound requests through a proxy.

### Key Vault control plane API versions

*Key Vault management (1.4.0).*

Use `2026-02-01` for production Key Vault management calls. This stable version and `2026-03-01-preview` are available in public Azure regions and in the Mooncake and Fairfax clouds.

### Key Vault creation retries

Starting in 2.27.0, `az keyvault create` fails if the vault already exists. For rerunnable scripts, check for the vault before creating it and use `az keyvault update` for changes to an existing vault.

### Key Vault creation under soft-delete policies

In 2.87.0, `az keyvault create` explicitly sends `enableSoftDelete` in the request body. This fixes `RequestDisallowedByPolicy` errors from policies that require the property to be present in the request.

### Key Vault management API in the CLI

Azure CLI 2.90.0 supports Key Vault control plane API version `2026-02-01` through its bundled `azure-mgmt-keyvault` 14.0.1.

### Key Vault management SDK upgrades

*Key Vault management (1.4.0).*

Management SDKs using the retiring control plane API versions will stop working on February 27, 2027. Upgrade to `Azure.ResourceManager.KeyVault` 1.4.0 or later for .NET, `armkeyvault/v2` for Go, and the latest releases of `@azure/arm-keyvault` for JavaScript, `azure-mgmt-keyvault` for Python, and `azure-resourcemanager-keyvault` for Java.

### Key Vault network bypass preservation

*Azure CLI 2.69.0.*

`az keyvault update` and `az keyvault update-hsm` preserve the existing network bypass setting when you pass `--default-action Deny` and omit `--bypass`.

### Key Vault preview API deprecation

*Key Vault management (1.4.0).*

`2026-04-01-preview` is the sole exception to the planned deprecation of Key Vault control plane preview versions with 90 days' notice. Migrate preview callers to stable `2026-02-01` or to `2026-04-01-preview` once available.

### Key Vault private endpoint limits

*Key Vault management (1.4.0).*

Key Vault now enforces its private endpoint limit per vault. If a vault exceeds the limit, reduce its private endpoint count or request an exception through Azure support. [Key Vault service limits](https://learn.microsoft.com/en-us/azure/key-vault/general/service-limits)

### Key Vault recovery and secret backups

In 2.0.12, `az keyvault` adds `list-deleted`, `recover`, and `purge` for vaults. The same operations are available on the `key`, `certificate`, and `secret` command groups for individual objects, and `az keyvault secret` also adds `backup` and `restore`.

```sh
az keyvault secret backup --vault-name "$vault" --name "$secret" --file "$backup_file"
```

### Key Vault secret encoding detection

Version 2.0.16 fixes automatic encoding resolution in `az keyvault secret download` when the caller lets the CLI determine the encoding.

### Key Vault signing and verification digests

*Azure CLI 2.68.0.*

Pass a base64-encoded digest to `--digest` on `az keyvault key sign` or `az keyvault key verify`.

### Key Vault soft-delete defaults

In 2.2.0, `az keyvault create` enables soft delete by default. Starting in 2.3.0, pass `--retention-days` on `az keyvault create` or `update` to specify the retention period.

### Managed HSM backup and restore

Use `--use-managed-identity` with `az keyvault backup start` or `az keyvault restore start` to authorize storage access without a SAS token. The flag arrived in 2.54.0 and became generally available in 2.56.0. Since 2.49.0, backup returns only `folderUrl` and successful restore returns an empty response.

### Managed HSM C-family SKUs

*Azure CLI 2.71.0.*

`az keyvault create` accepts C-family SKUs when creating a Managed HSM.

### Managed HSM for Application Gateway certificates

*Azure CLI 2.87.0.*

`az network application-gateway ssl-cert create` and `az network application-gateway ssl-cert update` accept `--hsm` for Managed HSM support.

### Managed HSM IP network rules

*Azure CLI 2.78.0.*

Pass `--network-acls-ips` to `az keyvault create` when creating a Managed HSM. The `add`, `remove`, `list`, and `wait` operations under `az keyvault network-rule` also support Managed HSM IP rules.

### Managed HSM key attestation

*Azure CLI 2.73.0.*

`az keyvault key get-attestation` can retrieve a Managed HSM key's attestation.

### Managed HSM SKUs

*2026-11-microsoft-azure-release-notes.*

In 2.93.0, `az keyvault create` accepts Managed HSM SKUs `Standard_B1v2`, `Standard_B5v2`, `Standard_B10v2`, `Standard_B15v2`, and `Standard_B20v2`.

### Managed HSM soft delete

Starting in 2.23.0, `az keyvault delete --hsm-name` soft-deletes the Managed HSM. Plan cleanup and recovery around a retained deleted resource.

### Managed storage account keys deprecation

Replace Key Vault managed storage account keys with Entra ID authorization for Azure Storage. [Azure Storage authorization](https://learn.microsoft.com/en-us/azure/storage/common/authorize-data-access)

### Minimum TLS version

Key Vault requires TLS 1.2 or later. Use the sample Kusto queries in the monitoring guide to identify the TLS versions your clients use. [Key Vault monitoring queries](https://learn.microsoft.com/en-us/azure/key-vault/general/monitor-key-vault#sample-kusto-queries)

### Overwriting a downloaded secret file

Starting in 2.75.0, pass `--overwrite` to `az keyvault secret download` to replace the destination file if it already exists.

```sh
az keyvault secret download --vault-name "$vault" --name "$secret" \
  --file "$output_file" --overwrite
```

### Permissions for changing the vault access model

Changing `enableRbacAuthorization` requires `Microsoft.KeyVault/vaults/write`. Making that change through the Azure portal also requires `Microsoft.Authorization/roleAssignments/write`.

### PowerShell inventory of vault authorization

`Get-AzKeyVault` lists vault summaries in the current subscription, or in one resource group with `-ResourceGroupName`. To audit `EnableRbacAuthorization`, use each summary's `VaultName` and `ResourceGroupName` to fetch the full vault before classifying it.

### PowerShell soft-delete flags and secret output

The `DisableSoftDelete` and `EnableSoftDelete` parameters of `Update-AzKeyVault` are deprecated. Update scripts that read `SecretValueText` from `Get-AzKeyVaultSecret` output because that property was removed. [October 2020 PowerShell changes](https://learn.microsoft.com/en-us/azure/key-vault/general/whats-new#october-2020)

### RBAC default for new Key Vaults

*Key Vault management (1.4.0).*

API version `2026-02-01` defaults new vaults to Azure RBAC, so explicitly select access policies for deployments that require them. Changing the access model on an existing vault requires an explicit update.

### RBAC migration policy

Use the built-in Azure Policy for Key Vault RBAC migration to audit existing vaults and require new vaults to use the Azure RBAC permission model. [RBAC migration governance](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration#migration-governance-with-azure-policy)

### Retirement of older management APIs

Key Vault control plane API versions earlier than `2026-02-01` retire on February 27, 2027, so update the versions used by ARM, Bicep, Terraform, and direct REST management calls. Cloud Shell uses the latest API version, so verify that scripts running there work with `2026-02-01` or later.

## Microsoft Entra, Graph, and mandatory MFA

### App registration manifest format cutoff

Starting January 7, 2025, the Entra admin center's **App registrations** > **Manifest** page requires Microsoft Graph format for viewing, saving, uploading, and downloading app manifests. Apps registered with a personal Microsoft account continue to use Azure AD Graph format until further notice.

### Azure AD Graph extended access and shutdown

Apps created after August 31, 2024, needed an explicit extended-access opt-in to use Azure AD Graph, and the same requirement applied to all apps starting February 1, 2025. Extended access ended with full retirement on August 31, 2025, so migrate any remaining callers to Microsoft Graph.

### Azure Identity username and password credential deprecations

`UsernamePasswordCredential` is deprecated starting in Azure Identity for .NET 1.14.0-beta.2, Go `azidentity` 1.9.0, and Python `azure-identity` 1.21.0. Use a credential that can complete MFA for user authentication or a workload credential for automation.

### Confidential-client password grants in .NET and Go

Include .NET's `IByUsernameAndPassword.AcquireTokenByUsernamePassword` and Go's confidential `Client.AcquireTokenByUsernamePassword` when migrating away from password grants. Both use ROPC and fail when MFA is required.

### Converting a saved app manifest

`replyUrlsWithType` identifies a legacy manifest. To convert a saved file, start with the default Microsoft Graph manifest from a new app registration and copy unchanged properties into their matching fields. Apply these mappings to the changed properties.

- Split `replyUrlsWithType` into `web.redirectUris`, `spa.redirectUris`, and `publicClient.redirectUris` by platform.
- Move `acceptMappedClaims`, `knownClientApplications`, and `preAuthorizedApplications` under `api`. Map `accessTokenAcceptedVersion` to `api.requestedAccessTokenVersion` and `oauth2Permissions` to `api.oauth2PermissionScopes`.
- Map `oauth2AllowIdTokenImplicitFlow` to `web.implicitGrantSettings.enableIdTokenIssuance` and `oauth2AllowImplicitFlow` to `web.implicitGrantSettings.enableAccessTokenIssuance`. Map `signInUrl` to `web.homePageUrl` and `logoutUrl` to `web.logoutUrl`.
- Map `allowPublicClient` to `isFallbackPublicClient`, `name` to `displayName`, and `informationalUrls` to `info`. Move `logoUrl` under `info`.
- Drop `errorUrl`. Microsoft Graph exposes the internal `trustedCertificateSubjects` property only in beta.

```json
{
  "web": {
    "redirectUris": ["https://web.example.com/callback"],
    "implicitGrantSettings": {
      "enableIdTokenIssuance": false,
      "enableAccessTokenIssuance": false
    }
  },
  "spa": { "redirectUris": ["https://spa.example.com/callback"] },
  "publicClient": { "redirectUris": ["http://localhost"] }
}
```

### Directory synchronization accounts

Synchronization service accounts used by Entra Connect and Entra Cloud Sync are exempt from the mandatory MFA rollout.

### Environment-based password grants in Azure Identity

Check for `AZURE_USERNAME` and `AZURE_PASSWORD` when auditing Go, Java, JavaScript, and Python applications for password grants. SDK versions that read these variables through `EnvironmentCredential` can also pick them up through `DefaultAzureCredential`.

### Guest and federated MFA

For B2B guests, either complete MFA in the resource tenant or configure cross-tenant access to trust MFA from the home tenant. A federated identity provider that performs MFA must send the `multipleauthn` claim to Entra ID, and deployments using legacy Conditional Access custom controls for third-party MFA must migrate to External MFA to satisfy enforcement.

### MFA claims challenges on resource changes

A user can sign in to a Phase 2 client without MFA and receive a claims challenge when attempting a resource change. Some clients prompt for MFA and others surface the error, so use Azure CLI 2.76 or later or Azure PowerShell 14.3 or later for the best compatibility.

### MFA source in sign-in logs

Entra ID sign-in logs identify the application that enforced MFA as the source of the MFA requirement.

### MSAL username and password API deprecations

Replace these password grants with interactive sign-in for users or workload identity authentication for unattended jobs when they target enforced operations. The MSAL deprecations start at these versions.

- .NET 4.74.0 deprecates the public-client `AcquireTokenByUsernamePassword` API.
- Go 1.6.0 deprecates `AcquireTokenByUsernamePassword` on the public client.
- Java 1.24.0 deprecates `PublicClientApplication.acquireToken(UserNamePasswordParameters)`.
- Node.js 3.2.3 deprecates `acquireTokenByUsernamePassword` on public and confidential clients.
- Python 1.35.0 deprecates the public-client flow in `acquire_token_by_username_password`.

### Phase 1 MFA for admin portals

The public Azure rollout began in October 2024 for all resource operations, including reads, in the Azure portal, Entra admin center, and Intune admin center. Those three portals share sign-in application ID `c44b4083-3bb0-49c1-b47d-974e53cbdf3c`, and the Microsoft 365 admin center began its own rollout in February 2025.

### Phase 2 client application IDs

To identify Phase 2 clients in sign-in records, use `04b07795-8ddb-461a-bbee-02f9e1bf7b46` for Azure CLI, `1950a258-227b-4e31-a9cf-717495945fc2` for Azure PowerShell, and `0c1307d4-29d6-4389-a11c-5cbe7f65d7fa` for the Azure mobile app. Infrastructure-as-code tools use the Azure CLI or Azure PowerShell application ID.

### Phase 2 MFA for Azure Resource Manager

Starting October 1, 2025, Phase 2 gradually requires MFA for user-authenticated create, update, and delete operations on `https://management.azure.com/`, including requests from Azure CLI, Azure PowerShell, the Azure mobile app, infrastructure-as-code tools, SDKs, and direct REST calls. Read-only operations and direct Graph API calls fall outside Phase 2.

### Scheduled Phase 2 policy enforcement

Azure deploys the built-in MFA policy to the tenant during system enforcement. If you deploy the policy yourself, you can schedule the date it takes effect in Enforcement mode.

### Sovereign cloud scope

The mandatory MFA rollout covers public Azure only. Azure for US Government and other sovereign clouds are outside its scope.

### Tenant enforcement status and self-enforcement

As a Global Administrator, check the enforcement banner on the [Phase 1 page](https://aka.ms/managemfaforazure) or [Phase 2 page](https://aka.ms/postponePhase2MFA) for the tenant. The Phase 2 postponement window ran through July 1, 2026. After enforcement begins, a Global Administrator can request a temporary lift through Azure Help and Support.

Use the built-in Azure Policy definitions to assess or enforce MFA for resource operations. Select `Audit` to report noncompliance in policy results or `Deny` to block noncompliant requests.

### User accounts and workload identities

Enforcement includes test tenants, emergency access accounts, and users with Conditional Access exclusions, and users must also satisfy any stricter Conditional Access requirements. Use a FIDO2 passkey or certificate-based MFA for emergency access, and move automation that signs in as a user to a managed identity or service principal, which are exempt in both phases.
