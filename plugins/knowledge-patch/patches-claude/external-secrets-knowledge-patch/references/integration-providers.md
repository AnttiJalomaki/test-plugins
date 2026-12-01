# Integration Providers

## Removed providers

### Alibaba and Device42 provider removal

Source batch: `2.0.0`.

The release removes the Alibaba and Device42 providers. Migrate secret stores that use either provider before upgrading.

## 1Password and 1Password SDK

### 1Password SDK provider

Source batch: `0.17.0`.

The 1Password SDK-based provider can supply secrets from 1Password to ExternalSecrets.

### 1Password SDK secret maps

Source batch: `0.18.0`.

Use `spec.dataFrom[].extract` with a 1Password SDK store to import a secret as a map of keys and values.

### 1Password SDK vault UUIDs

Source batch: `0.18.0`.

A 1Password SDK store can select its vault by UUID.

### 1Password authorization retries

Source batch: `0.20.0`.

The 1Password provider retries requests that fail with an authorization error.

### 1Password native item IDs

Source batch: `2.2.0`.

Use a native item ID to reference an item through the 1Password provider.

### 1Password vault isolation

Source batch: `2.5.0`.

The 1Password provider now isolates clients so that concurrent requests for different stores use their configured vaults.

### 1Password SDK bulk discovery

Source batch: `2.7.0`.

An `ExternalSecret` backed by the 1Password SDK provider can now discover and import matching secrets via `spec.dataFrom[].find`.

### 1Password Environments

Source batch: `2.9.0-update-2`.

An ExternalSecret can use a 1Password Environment as a secret source through a 1Password SDK store.

### 1Password SDK errors

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

Starting in v2.14.0, the 1Password SDK provider returns generic error messages. [1Password SDK error change](https://github.com/external-secrets/external-secrets/pull/7130)

### 1Password Connect writes

Source batch: `0.18.0`.

A 1Password Connect store can serve as a `PushSecret` destination.

### 1Password SDK PushSecret writes

Source batch: `2.3.0`.

A `PushSecret` using the 1Password SDK provider can write multiple fields or push a complete Secret.

### 1Password pushes that preserve existing secrets

Source batch: `2.8.0`.

With a 1Password destination, `PushSecret.spec.updatePolicy: IfNotExists` creates missing remote secrets and skips existing ones.

## Infisical

### Infisical error reporting

Source batch: `0.13.0`.

The Infisical provider now reports errors for missing secrets and invalid authentication.

### Infisical paths in explicit secret references

Source batch: `0.17.0`.

Infisical-backed ExternalSecrets can reference secrets within paths through `spec.data`.

### Infisical authentication methods

Source batch: `0.19.0`.

Infisical secret stores support additional authentication methods.

### Infisical Kubernetes token review

Source batch: `0.20.0`.

Infisical Kubernetes authentication supports using the client JWT as the reviewer token for Kubernetes TokenReview requests.

### Infisical discovery paths

Source batch: `2.2.0`.

For Infisical-backed ExternalSecrets, `spec.dataFrom[].find.path` now matches the secret's path. Existing filters that matched secret names can return different results after upgrading.

### Infisical list requests scoped by path

Source batch: `github-releases`.

In v2.10.0, the Infisical provider sends `spec.dataFrom[].find.path` as part of the list request, so discovery lists within the configured path.

### Infisical writes and missing secrets

Source batch: `2.7.0`.

An Infisical store can now serve as a `PushSecret` destination. When Infisical returns HTTP 404, the provider reports the secret as missing (`NoSecretErr`).

### Infisical organization slug

Source batch: `2.7.0`.

Set the Infisical organization slug in the secret scope to select the organization.

## GitLab

### GitLab group variables

Source batch: `0.14.0`.

The GitLab provider can retrieve secrets stored as group variables again.

### GitLab group variable environments

Source batch: `0.18.0`.

The GitLab provider honors the requested environment scope when resolving group variables.

### GitLab environment-scope fallback

Source batch: `0.20.0`.

A GitLab variable lookup can fall back to another environment scope when there is no match for the requested scope.

## GitHub and Dependabot

### GitHub error reporting

Source batch: `0.17.0`.

Errors returned by GitHub now surface when GitHub operations fail.

### GitHub organization secret visibility

Source batch: `2.3.0`.

Set `orgSecretVisibility` on the GitHub provider to control which repositories can access secrets pushed at the organization level.

### GitHub selected repositories on update

Source batch: `2.7.0`.

Updating a GitHub organization secret through `PushSecret` preserves its selected repository list.

### Dependabot secrets

Source batch: `github-releases`.

Use the GitHub provider as a `PushSecret` destination to supply credentials to Dependabot.

## Passbolt

### Passbolt refresh intervals

Source batch: `0.14.0`.

Passbolt-backed secrets now honor the configured `refreshInterval`.

### Passbolt v5

Source batch: `2.2.0`.

The Passbolt provider supports the Passbolt v5 API.

### Passbolt custom CA trust

Source batch: `2.4.0`.

In 2.4.1, a Passbolt store can verify the server certificate using a custom CA bundle or a `CAProvider` reference.

### Passbolt v5 custom fields

Source batch: `2.6.0`.

A Passbolt-backed `ExternalSecret` can now read secrets stored as `v5-custom-fields` resources.

## BeyondTrust and WorkloadCredentials

### BeyondTrust API version selection

Source batch: `0.14.0`.

The BeyondTrust provider accepts an API version parameter for deployments that require a specific version.

### BeyondTrust secret decryption

Source batch: `1.3.0`.

The BeyondTrust provider supports the `decrypt` parameter when requesting a secret.

### BeyondTrust API v3.2 secret creation

Source batch: `2.5.0`.

The BeyondTrust provider can create secrets through API v3.2 when reconciling a `PushSecret`.

### BeyondTrust WorkloadCredentials provider

Source batch: `2.7.0`.

An `ExternalSecret` can use a BeyondTrust WorkloadCredentials store as a source.

### BeyondTrust WorkloadCredentials API path

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

The BeyondTrust WorkloadCredentials provider uses the site-scoped API path `/site/{siteID}/wlc` starting in v2.13.0. [WorkloadCredentials path change](https://github.com/external-secrets/external-secrets/pull/7034)

## Delinea Secret Server

### Non-JSON Delinea Secret Server values

Source batch: `0.18.0`.

An ExternalSecret can fetch values from Delinea Secret Server even when the values are plain text.

### Delinea Secret Server authentication domain

Source batch: `0.20.0`.

Set the provider's `domain` field when authentication requires a specific domain.

### Delinea Secret Server paths

Source batch: `0.20.0`.

An ExternalSecret can fetch a Delinea Secret Server secret by its path.

### Delinea Secret Server TLS configuration

Source batch: `1.1.0`.

The Delinea Secret Server provider now applies TLS configuration to its connections to Secret Server.

### Delinea Secret Server access tokens

Source batch: `2.8.0`.

A Delinea Secret Server store can authenticate with a supplied access token.

### Delinea Secret Server writes

Source batch: `2.3.0`.

A `PushSecret` can write Kubernetes Secret values to Delinea Secret Server.

### Delinea Secret Server site ID

Source batch: `github-releases`.

Secret creation requests to Delinea Secret Server now include `siteId`.

## Keeper

### Keeper shortcuts

Source batch: `0.20.0`.

The Keeper provider can resolve shortcuts when retrieving secrets.

### Keeper record lookup

Source batch: `2.4.0`.

The Keeper provider can fetch a secret by its record ID or record name.

### Keeper API call metric

Source batch: `2.6.0`.

The Keeper provider now records API calls in `provider_api_calls_count` so you can monitor request volume.

### Missing Keeper records

Source batch: `2026-09-external-secrets-external-secrets-release-notes`.

The Keeper provider returns `NoSecretErr` for an absent record so the operator can recognize a missing remote secret during reconciliation.

### Keeper folder ID for new records

Source batch: `2026-09-external-secrets-external-secrets-release-notes`.

Keeper requires `folderID` when a PushSecret creates a new record. The field is optional for other operations.

## Devolutions Server

### Devolutions Server provider

Source batch: `1.3.0`.

Use Devolutions Server as a secret store for ExternalSecrets.

### Devolutions Server entry names

Source batch: `2.4.0`.

The Devolutions Server provider can look up entries by name.

### Devolutions Server deletion policy

Source batch: `2.8.0`.

ExternalSecrets backed by Devolutions Server support `spec.target.deletionPolicy` for handling the removal of remote secrets.

## Akeyless and missing ACM certificates

### Akeyless PushSecret routing

Source batch: `2.7.0`.

The Akeyless provider advertises read/write capability so the operator routes `PushSecret` writes to Akeyless stores.

### Akeyless Azure Workload Identity

Source batch: `2.8.0`.

An Akeyless store using `azure_ad` authentication can select a Kubernetes service account through `serviceAccountRef` for Azure Workload Identity.

### Akeyless Gateway cache bypass

Source batch: `2.8.0`.

An Akeyless SecretStore can bypass the Gateway cache for reads.

```yaml
spec:
  provider:
    akeyless:
      ignoreCache: true
```

### Nested JSON extraction in Akeyless

Source batch: `2.8.0`.

Set `dataFrom[].extract.property` to import the keys of a nested JSON object from an Akeyless secret. This example imports the keys inside the `credentials` object.

```yaml
spec:
  dataFrom:
    - extract:
        key: /app/config
        property: credentials
```

### Akeyless API errors

Source batch: `2.9.0-update-2`.

The Akeyless provider reports API failures as errors. This lets the operator distinguish a failed request from a missing remote secret when applying deletion policy.

### Missing Akeyless secrets and ACM certificates

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

In v2.12.0, the Akeyless and AWS Certificate Manager providers return `NoSecretErr` from `GetSecret` for absent secrets and certificates, respectively. The controller can apply the ExternalSecret's deletion policy to those missing values. [Akeyless](https://github.com/external-secrets/external-secrets/pull/7013) · [AWS Certificate Manager](https://github.com/external-secrets/external-secrets/pull/7015)

## Conjur

### Conjur writes and deletion errors by release

Source batches: `2.4.0`, `github-releases`.

In 2.4.0, the Conjur provider reports an error when a `PushSecret` attempts a remote write or deletion.

Starting in v2.10.0, a Conjur-backed store can serve as a `PushSecret` destination for values from a Kubernetes Secret.

### Conjur certificate authentication

Source batch: `2.8.0`.

A Conjur SecretStore can authenticate with a client certificate.

### Conjur Cloud Authenticators

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

A Conjur-backed secret store can use Conjur Cloud Authenticators starting in v2.12.0. [Conjur authentication change](https://github.com/external-secrets/external-secrets/pull/6729)

## Doppler

### Doppler OIDC authentication

Source batch: `1.2.0`.

Doppler-backed secret stores can authenticate using OpenID Connect (OIDC).

### Doppler HTTP status in errors

Source batch: `2.7.0`.

Errors returned by the Doppler provider now include the HTTP status from the API.

## Pulumi

### Pulumi OIDC authentication

Source batch: `2.5.0`.

A Pulumi-backed secret store can authenticate using OpenID Connect (OIDC).

### Pulumi environment updates

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

Starting in v2.12.0, a PushSecret to Pulumi preserves the existing environment definition when it writes a secret. [Pulumi PushSecret change](https://github.com/external-secrets/external-secrets/pull/6933)

## Webhook and Bitwarden

### Webhook JSONPath templates for `dataFrom`

Source batch: `0.18.0`.

The webhook provider renders the response JSONPath as a template when an ExternalSecret reads from the webhook through `spec.dataFrom`.

### Webhook templates can use the ExternalSecret namespace

Source batch: `0.20.0`.

The webhook provider makes the namespace of the requesting ExternalSecret available to its templates.

### Bitwarden webhook listener

Source batch: `2026-09-external-secrets-external-secrets-release-notes`.

Pass `--hostname all` to the Bitwarden server in the webhook deployment so the operator can reach it from another pod.

### Webhook bulk discovery

Source batch: `2026-09-external-secrets-external-secrets-release-notes`.

For the webhook provider, an ExternalSecret using `spec.dataFrom[].find` receives an unsupported-operation error from `GetAllSecrets`.

### Webhook provider response size limit

Source batch: `2026-11-external-secrets-external-secrets-release-notes`.

The Webhook provider limits the size of response bodies it accepts, so an oversized upstream payload can now fail synchronization. [Webhook response limit](https://github.com/external-secrets/external-secrets/pull/7172)
