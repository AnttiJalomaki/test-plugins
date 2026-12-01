# Cloud, Vault, and Kubernetes Providers

## AWS discovery, credentials, and parameter configuration

### AWS Parameter Store tier configuration

Source batch: `0.13.0`.

The AWS Systems Manager Parameter Store provider supports configuring the tier for parameters it writes.

### AWS Secrets Manager prefix

Source batch: `0.16.0`.

Set `spec.provider.aws.prefix` to configure the secret name prefix for an AWS Secrets Manager store.

```yaml
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      prefix: app/
```

### AWS tags

Source batch: `0.16.0`.

The AWS provider adds support for AWS tags.

### AWS Secrets Manager tag changes

Source batch: `0.19.0`.

The AWS Secrets Manager provider can update, patch, and delete tags on existing secrets.

### Combined AWS Secrets Manager filters

Source batch: `1.2.0`.

When a lookup supplies both a name filter and tag filters, AWS Secrets Manager discovery returns only secrets that match both.

### AWS credential fallback

Source batch: `2.2.0`.

When explicit credentials are provided, the AWS provider no longer falls back to the EC2 Instance Metadata Service (IMDS).

### Kubernetes context in AWS STS session tags

Source batch: `2.5.0`.

The operator passes Kubernetes context to AWS STS as session tags. IAM policies can use those tags in conditions on the resulting session.

### AWS Certificate Manager provider

Source batch: `2.8.0`.

AWS Certificate Manager (ACM) is available as a provider for certificate material.

## AWS writes, policies, and replication

### Pushes to empty AWS Secrets Manager secrets

Source batch: `0.20.0`.

A PushSecret can write to an existing AWS Secrets Manager secret that has no stored value.

### AWS resource policy comparison

Source batch: `1.2.0`.

AWS resource policies are compared as canonical JSON, so whitespace and JSON object key order alone no longer count as policy changes.

### AWS Secrets Manager metadata reconciliation

Source batch: `2.2.0`.

A `PushSecret` targeting AWS Secrets Manager now reconciles tags and the resource policy even when the secret value is unchanged.

### Empty AWS Secrets Manager resource policies

Source batch: `2.3.0`.

A `PushSecret` can reconcile an AWS Secrets Manager destination with an empty resource policy.

### AWS Secrets Manager replica locations

Source batch: `2.7.0`.

Use `replicationLocations` to configure replica locations for secrets written through the AWS Secrets Manager provider.

### Empty AWS Secrets Manager replica regions

Source batch: `2.9.0-update-2`.

The AWS Secrets Manager provider omits empty region entries from replication requests.

### Deletion of replicated AWS Secrets Manager secrets

Source batch: `2.9.0-update-2`.

The AWS Secrets Manager provider detaches replica regions before deleting the primary secret.

## Google Secret Manager authentication and reads

### Optional GCP Workload Identity parameters

Source batch: `0.16.0`.

The GCP provider no longer requires every Workload Identity parameter to be set explicitly.

### Google Cloud Workload Identity Federation

Source batch: `0.20.0`.

Google Secret Manager stores support authentication through Google Cloud Workload Identity Federation.

### Service account impersonation with Workload Identity Federation

Source batch: `2.3.0`.

Workload Identity Federation can now impersonate a Google Cloud service account when authenticating with a Kubernetes service account.

### Optional Google Cloud service account email

Source batch: `2.5.0`.

A Google Secret Manager store using Workload Identity Federation can now omit the Google Cloud service account email from its configuration.

### Google Secret Manager project detection

Source batch: `2.2.0`.

A Google Secret Manager store can omit `projectID` when the operator can discover the project ID from the GCP metadata server.

### Regional Google Secret Manager existence checks

Source batch: `1.2.0`.

When a Google Secret Manager store specifies a location, `SecretExists` looks for the secret in that region.

### Google Secret Manager version selection

Source batch: `secret-store-api`.

A Google Secret Manager store can explicitly select its secret version policy. This example selects `LatestOrFetch` for a regional store.

```yaml
spec:
  provider:
    gcpsm:
      projectID: myproject
      location: us-east1
      secretVersionSelectionPolicy: LatestOrFetch
```

## Google Secret Manager writes and replication

### GCP PushSecret replication location

Source batch: `0.17.0`.

The GCP provider now honors the configured replication location when creating a secret through `PushSecret`.

### Regional Google Secret Manager pushes

Source batch: `0.18.0`.

When a `PushSecret` creates a regional Google Secret Manager secret, the provider omits replication settings.

### Google Secret Manager version checks

Source batch: `1.1.0`.

When reconciling a `PushSecret`, the Google Secret Manager provider checks whether the destination has a stored secret version.

### Google Secret Manager replication locations

Source batch: `2.4.0`.

In 2.4.1, `replicationLocations` can specify multiple locations for a Google Secret Manager secret created by a `PushSecret`.

## Vault and OpenBao authentication

### OpenBao through the Vault provider

Source batch: `0.17.0`.

Use the Vault provider to connect a secret store to an OpenBao server.

### Dedicated OpenBao provider

Source batch: `2.7.0`.

Configure an OpenBao store with the dedicated provider. It supports OpenBao namespaces, custom CA trust via `caBundle` or `caProvider`, and username/password and AppRole authentication via `auth.userPass` and `auth.appRole`.

### OpenBao Kubernetes authentication

Source batch: `github-releases`.

Configure Kubernetes authentication for a dedicated OpenBao store under `auth.kubernetes`.

### Namespace-specific Vault clients

Source batch: `0.17.0`.

The Vault provider now uses a separate cached client for each namespace when namespace-specific clients are required.

### Vault Pod Identity authentication

Source batch: `0.20.0`.

The Vault provider supports authenticating with the pod's identity.

### Vault authentication with Google Cloud Workload Identity

Source batch: `1.1.0`.

A Vault-backed SecretStore can authenticate to Vault using Google Cloud Workload Identity.

### Vault AppRole ID from a Kubernetes Secret

Source batch: `secret-store-api`.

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

Source batch: `secret-store-api`.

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

Source batch: `2.3.0`.

Use the `VaultRole` attribute to select a role when authenticating to Vault with a TLS client certificate.

## Vault caching, writes, and metadata

### Vault token caching

Source batch: `2.3.0`.

Vault token caching moves out of the experimental feature set. Validation now checks whether a cached token has expired.

### Deprecated Vault token-cache flags

Source batch: `github-releases`.

Deprecated Vault token-cache flags affect caching only when explicitly supplied in the controller arguments.

### Vault token cache settings

Source batch: `helm-values`.

Enable caching with `vault.enableTokenCache: true`. The chart uses `vault.tokenCacheSize` only when caching is enabled, with a default of `262144`.

### Vault check-and-set for PushSecret

Source batch: `0.20.0`.

The Vault provider supports check-and-set for PushSecret writes, allowing a write to depend on the current secret version.

### Vault KV v2 custom metadata

Source batch: `2.8.0`.

The Vault provider exposes additional values when retrieving KV v2 custom metadata.

### Vault metadata paths

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

Starting in v2.14.0, Vault metadata lookups strip the configured mount prefix from a key when it is already present, matching the behavior for secret data reads. [Vault metadata path change](https://github.com/external-secrets/external-secrets/pull/6999)

## Kubernetes and custom resource sources

### Kubernetes permission review fallback

Source batch: `0.19.0`.

Kubernetes permission checks fall back to `SelfSubjectAccessReview` when `SelfSubjectRulesReview` fails.

### Optional Kubernetes provider authentication

Source batch: `0.20.0`.

A Kubernetes provider store can omit its `auth` block.

### Kubernetes remote namespace metadata

Source batch: `0.20.0`.

The Kubernetes provider can take the remote Secret's namespace from metadata.

### Kubernetes provider system CA fallback

Source batch: `2.1.0`.

When no CA is configured, the Kubernetes provider uses the system CA roots to verify the API server's TLS certificate.

### Kubernetes provider SecretExists support

Source batch: `2.1.0`.

The Kubernetes provider implements `SecretExists`, allowing the operator to check whether the destination Secret already exists.

### Whole-Secret deletion through the Kubernetes provider

Source batch: `1.1.0`.

A `PushSecret` using the Kubernetes provider can delete the entire destination Secret.

### Kubernetes destination replacement

Source batch: `2.7.0`.

When a `PushSecret` writes a whole Secret through the Kubernetes provider, it replaces the destination Secret's data. Destination keys absent from the pushed Secret are removed.

### Kubernetes custom resources as a secret source

Source batch: `github-releases`.

Starting in v2.8.0, an ExternalSecret can use the CRD provider to read values from a Kubernetes custom resource.

### Missing source Secrets in the Kubernetes provider

Source batch: `2026-11-external-secrets-external-secrets-release-notes`.

When the Kubernetes provider reads a source Secret that is absent, it reports the Secret as missing so the ExternalSecret's deletion policy can apply. [Missing Secret handling](https://github.com/external-secrets/external-secrets/pull/7223)

## Azure Key Vault

### Azure Key Vault secret expiration

Source batch: `2.2.0`.

A `PushSecret` can set an expiration time on secrets it writes to Azure Key Vault.

### Azure Key Vault content type

Source batch: `2.4.0`.

In 2.4.1, a `PushSecret` can set `contentType` on a secret it writes to Azure Key Vault.

### Azure Key Vault soft-delete recovery

Source batch: `2026-11-external-secrets-external-secrets-release-notes`.

When a push encounters a soft-deleted secret in Azure Key Vault, the provider can recover it so the write can proceed. [Azure Key Vault recovery](https://github.com/external-secrets/external-secrets/pull/6692)

## IBM Secrets Manager

### Custom IBM credentials

Source batch: `0.18.0`.

The IBM Secrets Manager provider supports custom credentials when configuring a store.

### IBM IAM endpoint override

Source batch: `1.1.0`.

The IBM Secrets Manager provider supports overriding the IAM endpoint used for API key authentication.

## Cloud.ru Secret Manager

### Cloud.ru Secret Manager

Source batch: `0.15.0`.

Cloud.ru Secret Manager is supported as a secret store.

### Cloud.ru Secret Manager paths

Source batch: `2.2.0`.

The Cloud.ru Secret Manager provider supports paths when locating secrets.

## Yandex

### Yandex resource names

Source batch: `0.20.0`.

Yandex Lockbox secrets and Certificate Manager certificates can be fetched by name.

## Volcengine

### Volcengine provider

Source batch: `0.20.0`.

A Volcengine-backed SecretStore can supply secrets to ExternalSecrets.

### Volcengine credential namespaces

Source batch: `2.7.0`.

Volcengine-backed `ClusterSecretStore` resources now honor `secretRef.namespace` when reading credentials from a Kubernetes Secret.

## Nebius MysteryBox

### Nebius MysteryBox provider

Source batch: `2.1.0`.

Use Nebius MysteryBox as a secret store for ExternalSecrets.

### Nebius MysteryBox token federation

Source batch: `github-releases`.

A Nebius MysteryBox store can authenticate using service account token federation.

## OpenStack Barbican

### Barbican provider

Source batch: `1.2.0`.

Use OpenStack Barbican as a secret store to supply secrets to ExternalSecrets.

### Barbican discovery and extraction

Source batch: `2.8.0`.

Barbican treats `spec.dataFrom[].find.name.regexp` as a regular expression. A filter such as `^app-` matches a prefix, and `^app-prod$` matches an exact name. For structured secrets, Barbican supports `remoteRef.property` for property selection and `dataFrom[].extract` for importing multiple keys.

### Barbican application credentials

Source batch: `2026-09-external-secrets-external-secrets-release-notes`.

Barbican-backed secret stores can authenticate to OpenStack using application credentials. [Barbican authentication change](https://github.com/external-secrets/external-secrets/pull/6082)

## OVHcloud

### OVHcloud provider

Source batch: `2.3.0`.

ExternalSecrets can read secrets from OVHcloud Secret Manager.

## Shared provider TLS and authentication behavior

### CA certificates from ConfigMaps

Source batch: `2.4.0`.

A `CAProvider` reference can load a CA certificate from a ConfigMap for TLS verification.

### Referent authentication support

Source batch: `2.8.0`.

Scaleway, senhasegura, and Volcengine support referent authentication, which lets a ClusterSecretStore resolve an authentication reference in the referring resource’s namespace.

### Service account TokenRequest namespace

Source batch: `2.6.0`.

The operator now sets the namespace in the `TokenRequest` body to match the request URL. This avoids Kubernetes API rejections caused by a namespace mismatch.

### HTTP proxies with custom provider TLS

Source batch: `2026-11-external-secrets-external-secrets-release-notes`.

Provider clients preserve their HTTP proxy settings when applying a custom TLS transport. [Provider transport fix](https://github.com/external-secrets/external-secrets/pull/6725)
