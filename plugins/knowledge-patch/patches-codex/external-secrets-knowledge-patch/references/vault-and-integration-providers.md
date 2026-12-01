# Vault and integration providers

## Vault authentication and client certificates

### Vault AppRole ID from a Kubernetes Secret

*Attribution: secret-store-api.*

Set `spec.provider.vault.auth.appRole.roleRef` to read the AppRole ID from a Kubernetes Secret. Set `secretRef` for the associated AppRole secret ID.

```yaml
spec:
  provider:
    vault:
      auth:
        appRole:
          path: approle
          roleRef:
            name: vault-approle
            key: role-id
          secretRef:
            name: vault-approle
            key: secret-id
```

### Vault client certificates

*Attribution: secret-store-api.*

For a Vault server that requires mutual TLS, configure `spec.provider.vault.tls.certSecretRef` and `keySecretRef` with the client certificate and private key. To log in via Vault's certificate auth method, configure `spec.provider.vault.auth.cert.clientCert` and `secretRef` with the login certificate and private key.

```yaml
spec:
  provider:
    vault:
      tls:
        certSecretRef:
          name: vault-client-tls
          key: tls.crt
        keySecretRef:
          name: vault-client-tls
          key: tls.key
```

### Vault TLS authentication roles

*Attribution: 2.3.0.*

Use the `VaultRole` attribute to select a role when authenticating to Vault with a TLS client certificate.

### Vault Pod Identity authentication

*Attribution: 0.20.0.*

The Vault provider supports authenticating with the pod's identity.

### Vault authentication with Google Cloud Workload Identity

*Attribution: 1.1.0.*

A Vault-backed SecretStore can authenticate to Vault using Google Cloud Workload Identity.

## Vault clients and token caching

### Namespace-specific Vault clients

*Attribution: 0.17.0.*

The Vault provider now uses a separate cached client for each namespace when namespace-specific clients are required.

### Vault token caching

*Attribution: 2.3.0.*

Vault token caching moves out of the experimental feature set. Validation now checks whether a cached token has expired.

### Vault token cache settings

*Attribution: helm-values.*

Enable caching with `vault.enableTokenCache: true`. The chart uses `vault.tokenCacheSize` only when caching is enabled, with a default of `262144`.

### Deprecated Vault token-cache flags

*Attribution: github-releases.*

Deprecated Vault token-cache flags affect caching only when explicitly supplied in the controller arguments.

## Vault metadata and writes

### Vault KV v2 custom metadata

*Attribution: 2.8.0.*

The Vault provider exposes additional values when retrieving KV v2 custom metadata.

### Vault metadata paths

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

Starting in v2.14.0, Vault metadata lookups strip the configured mount prefix from a key when it is already present, matching the behavior for secret data reads. [Vault metadata path change](https://github.com/external-secrets/external-secrets/pull/6999)

### Vault check-and-set for PushSecret

*Attribution: 0.20.0.*

The Vault provider supports check-and-set for PushSecret writes, allowing a write to depend on the current secret version.

## OpenBao provider selection and authentication

### OpenBao through the Vault provider

*Attribution: 0.17.0.*

Use the Vault provider to connect a secret store to an OpenBao server.

### Dedicated OpenBao provider

*Attribution: 2.7.0.*

Configure an OpenBao store with the dedicated provider. It supports OpenBao namespaces, custom CA trust via `caBundle` or `caProvider`, and username/password and AppRole authentication via `auth.userPass` and `auth.appRole`.

### OpenBao Kubernetes authentication

*Attribution: github-releases.*

Configure Kubernetes authentication for a dedicated OpenBao store under `auth.kubernetes`.

## 1Password Connect and SDK reads

### 1Password SDK provider

*Attribution: 0.17.0.*

The 1Password SDK-based provider can supply secrets from 1Password to ExternalSecrets.

### 1Password SDK secret maps

*Attribution: 0.18.0.*

Use `spec.dataFrom[].extract` with a 1Password SDK store to import a secret as a map of keys and values.

### 1Password SDK vault UUIDs

*Attribution: 0.18.0.*

A 1Password SDK store can select its vault by UUID.

### 1Password native item IDs

*Attribution: 2.2.0.*

Use a native item ID to reference an item through the 1Password provider.

### 1Password SDK bulk discovery

*Attribution: 2.7.0.*

An `ExternalSecret` backed by the 1Password SDK provider can now discover and import matching secrets via `spec.dataFrom[].find`.

### 1Password Environments

*Attribution: 2.9.0-update-2.*

An ExternalSecret can use a 1Password Environment as a secret source through a 1Password SDK store.

## 1Password writes, isolation, and errors

### 1Password Connect writes

*Attribution: 0.18.0.*

A 1Password Connect store can serve as a `PushSecret` destination.

### 1Password SDK PushSecret writes

*Attribution: 2.3.0.*

A `PushSecret` using the 1Password SDK provider can write multiple fields or push a complete Secret.

### 1Password pushes that preserve existing secrets

*Attribution: 2.8.0.*

With a 1Password destination, `PushSecret.spec.updatePolicy: IfNotExists` creates missing remote secrets and skips existing ones.

### 1Password vault isolation

*Attribution: 2.5.0.*

The 1Password provider now isolates clients so that concurrent requests for different stores use their configured vaults.

### 1Password authorization retries

*Attribution: 0.20.0.*

The 1Password provider retries requests that fail with an authorization error.

### 1Password SDK errors

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

Starting in v2.14.0, the 1Password SDK provider returns generic error messages. [1Password SDK error change](https://github.com/external-secrets/external-secrets/pull/7130)

## Akeyless authentication, discovery, writes, and errors

### Akeyless Azure Workload Identity

*Attribution: 2.8.0.*

An Akeyless store using `azure_ad` authentication can select a Kubernetes service account through `serviceAccountRef` for Azure Workload Identity.

### Akeyless Gateway cache bypass

*Attribution: 2.8.0.*

An Akeyless SecretStore can bypass the Gateway cache for reads.

```yaml
spec:
  provider:
    akeyless:
      ignoreCache: true
```

### Nested JSON extraction in Akeyless

*Attribution: 2.8.0.*

Set `dataFrom[].extract.property` to import the keys of a nested JSON object from an Akeyless secret. This example imports the keys inside the `credentials` object.

```yaml
spec:
  dataFrom:
    - extract:
        key: /app/config
        property: credentials
```

### Akeyless PushSecret routing

*Attribution: 2.7.0.*

The Akeyless provider advertises read/write capability so the operator routes `PushSecret` writes to Akeyless stores.

### Akeyless API errors

*Attribution: 2.9.0-update-2.*

The Akeyless provider reports API failures as errors. This lets the operator distinguish a failed request from a missing remote secret when applying deletion policy.

## Infisical authentication and secret scope

### Infisical authentication methods

*Attribution: 0.19.0.*

Infisical secret stores support additional authentication methods.

### Infisical Kubernetes token review

*Attribution: 0.20.0.*

Infisical Kubernetes authentication supports using the client JWT as the reviewer token for Kubernetes TokenReview requests.

### Infisical organization slug

*Attribution: 2.7.0.*

Set the Infisical organization slug in the secret scope to select the organization.

### Infisical paths in explicit secret references

*Attribution: 0.17.0.*

Infisical-backed ExternalSecrets can reference secrets within paths through `spec.data`.

### Infisical discovery paths

*Attribution: 2.2.0.*

For Infisical-backed ExternalSecrets, `spec.dataFrom[].find.path` now matches the secret's path. Existing filters that matched secret names can return different results after upgrading.

### Infisical list requests scoped by path

*Attribution: github-releases.*

In v2.10.0, the Infisical provider sends `spec.dataFrom[].find.path` as part of the list request, so discovery lists within the configured path.

### Infisical error reporting

*Attribution: 0.13.0.*

The Infisical provider now reports errors for missing secrets and invalid authentication.

### Infisical writes and missing secrets

*Attribution: 2.7.0.*

An Infisical store can now serve as a `PushSecret` destination. When Infisical returns HTTP 404, the provider reports the secret as missing (`NoSecretErr`).

## BeyondTrust and WorkloadCredentials

### BeyondTrust API version selection

*Attribution: 0.14.0.*

The BeyondTrust provider accepts an API version parameter for deployments that require a specific version.

### BeyondTrust secret decryption

*Attribution: 1.3.0.*

The BeyondTrust provider supports the `decrypt` parameter when requesting a secret.

### BeyondTrust API v3.2 secret creation

*Attribution: 2.5.0.*

The BeyondTrust provider can create secrets through API v3.2 when reconciling a `PushSecret`.

### BeyondTrust WorkloadCredentials provider

*Attribution: 2.7.0.*

An `ExternalSecret` can use a BeyondTrust WorkloadCredentials store as a source.

### BeyondTrust WorkloadCredentials API path

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

The BeyondTrust WorkloadCredentials provider uses the site-scoped API path `/site/{siteID}/wlc` starting in v2.13.0. [WorkloadCredentials path change](https://github.com/external-secrets/external-secrets/pull/7034)

## Delinea Secret Server

### Delinea Secret Server authentication domain

*Attribution: 0.20.0.*

Set the provider's `domain` field when authentication requires a specific domain.

### Delinea Secret Server access tokens

*Attribution: 2.8.0.*

A Delinea Secret Server store can authenticate with a supplied access token.

### Delinea Secret Server TLS configuration

*Attribution: 1.1.0.*

The Delinea Secret Server provider now applies TLS configuration to its connections to Secret Server.

### Non-JSON Delinea Secret Server values

*Attribution: 0.18.0.*

An ExternalSecret can fetch values from Delinea Secret Server even when the values are plain text.

### Delinea Secret Server paths

*Attribution: 0.20.0.*

An ExternalSecret can fetch a Delinea Secret Server secret by its path.

### Delinea Secret Server writes

*Attribution: 2.3.0.*

A `PushSecret` can write Kubernetes Secret values to Delinea Secret Server.

### Delinea Secret Server site ID

*Attribution: github-releases.*

Secret creation requests to Delinea Secret Server now include `siteId`.

## Conjur authentication and PushSecret behavior

### Conjur certificate authentication

*Attribution: 2.8.0.*

A Conjur SecretStore can authenticate with a client certificate.

### Conjur Cloud Authenticators

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

A Conjur-backed secret store can use Conjur Cloud Authenticators starting in v2.12.0. [Conjur authentication change](https://github.com/external-secrets/external-secrets/pull/6729)

### Conjur write and deletion errors

*Attribution: 2.4.0.*

The Conjur provider now reports an error when a `PushSecret` attempts a remote write or deletion.

### Conjur PushSecret support

*Attribution: github-releases.*

Starting in v2.10.0, a Conjur-backed store can serve as a `PushSecret` destination for values from a Kubernetes Secret.

## GitHub and GitLab variables

### GitHub error reporting

*Attribution: 0.17.0.*

Errors returned by GitHub now surface when GitHub operations fail.

### GitHub organization secret visibility

*Attribution: 2.3.0.*

Set `orgSecretVisibility` on the GitHub provider to control which repositories can access secrets pushed at the organization level.

### GitHub selected repositories on update

*Attribution: 2.7.0.*

Updating a GitHub organization secret through `PushSecret` preserves its selected repository list.

### Dependabot secrets

*Attribution: github-releases.*

Use the GitHub provider as a `PushSecret` destination to supply credentials to Dependabot.

### GitLab group variables

*Attribution: 0.14.0.*

The GitLab provider can retrieve secrets stored as group variables again.

### GitLab group variable environments

*Attribution: 0.18.0.*

The GitLab provider honors the requested environment scope when resolving group variables.

### GitLab environment-scope fallback

*Attribution: 0.20.0.*

A GitLab variable lookup can fall back to another environment scope when there is no match for the requested scope.

## Passbolt

### Passbolt v5

*Attribution: 2.2.0.*

The Passbolt provider supports the Passbolt v5 API.

### Passbolt v5 custom fields

*Attribution: 2.6.0.*

A Passbolt-backed `ExternalSecret` can now read secrets stored as `v5-custom-fields` resources.

### Passbolt refresh intervals

*Attribution: 0.14.0.*

Passbolt-backed secrets now honor the configured `refreshInterval`.

### Passbolt custom CA trust

*Attribution: 2.4.0.*

In 2.4.1, a Passbolt store can verify the server certificate using a custom CA bundle or a `CAProvider` reference.

## Keeper

### Keeper shortcuts

*Attribution: 0.20.0.*

The Keeper provider can resolve shortcuts when retrieving secrets.

### Keeper record lookup

*Attribution: 2.4.0.*

The Keeper provider can fetch a secret by its record ID or record name.

### Missing Keeper records

*Attribution: 2026-09-external-secrets-external-secrets-release-notes.*

The Keeper provider returns `NoSecretErr` for an absent record so the operator can recognize a missing remote secret during reconciliation.

### Keeper folder ID for new records

*Attribution: 2026-09-external-secrets-external-secrets-release-notes.*

Keeper requires `folderID` when a PushSecret creates a new record. The field is optional for other operations.

### Keeper API call metric

*Attribution: 2.6.0.*

The Keeper provider now records API calls in `provider_api_calls_count` so you can monitor request volume.

## Devolutions Server

### Devolutions Server provider

*Attribution: 1.3.0.*

Use Devolutions Server as a secret store for ExternalSecrets.

### Devolutions Server entry names

*Attribution: 2.4.0.*

The Devolutions Server provider can look up entries by name.

### Devolutions Server deletion policy

*Attribution: 2.8.0.*

ExternalSecrets backed by Devolutions Server support `spec.target.deletionPolicy` for handling the removal of remote secrets.

## Doppler and Pulumi

### Doppler OIDC authentication

*Attribution: 1.2.0.*

Doppler-backed secret stores can authenticate using OpenID Connect (OIDC).

### Doppler HTTP status in errors

*Attribution: 2.7.0.*

Errors returned by the Doppler provider now include the HTTP status from the API.

### Pulumi OIDC authentication

*Attribution: 2.5.0.*

A Pulumi-backed secret store can authenticate using OpenID Connect (OIDC).

### Pulumi environment updates

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

Starting in v2.12.0, a PushSecret to Pulumi preserves the existing environment definition when it writes a secret. [Pulumi PushSecret change](https://github.com/external-secrets/external-secrets/pull/6933)

## Webhook and Bitwarden integration

### Webhook JSONPath templates for `dataFrom`

*Attribution: 0.18.0.*

The webhook provider renders the response JSONPath as a template when an ExternalSecret reads from the webhook through `spec.dataFrom`.

### Webhook templates can use the ExternalSecret namespace

*Attribution: 0.20.0.*

The webhook provider makes the namespace of the requesting ExternalSecret available to its templates.

### Webhook bulk discovery

*Attribution: 2026-09-external-secrets-external-secrets-release-notes.*

For the webhook provider, an ExternalSecret using `spec.dataFrom[].find` receives an unsupported-operation error from `GetAllSecrets`.

### Webhook provider response size limit

*Attribution: 2026-11-external-secrets-external-secrets-release-notes.*

The Webhook provider limits the size of response bodies it accepts, so an oversized upstream payload can now fail synchronization. [Webhook response limit](https://github.com/external-secrets/external-secrets/pull/7172)

### Bitwarden webhook listener

*Attribution: 2026-09-external-secrets-external-secrets-release-notes.*

Pass `--hostname all` to the Bitwarden server in the webhook deployment so the operator can reach it from another pod.
