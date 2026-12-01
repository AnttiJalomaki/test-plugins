# Cloud and Kubernetes providers

## Provider removal

### Alibaba and Device42 provider removal

*Attribution: 2.0.0.*

The release removes the Alibaba and Device42 providers. Migrate secret stores that use either provider before upgrading.

## AWS credentials and Parameter Store

### AWS credential fallback

*Attribution: 2.2.0.*

When explicit credentials are provided, the AWS provider no longer falls back to the EC2 Instance Metadata Service (IMDS).

### Kubernetes context in AWS STS session tags

*Attribution: 2.5.0.*

The operator passes Kubernetes context to AWS STS as session tags. IAM policies can use those tags in conditions on the resulting session.

### AWS Parameter Store tier configuration

*Attribution: 0.13.0.*

The AWS Systems Manager Parameter Store provider supports configuring the tier for parameters it writes.

## AWS Secrets Manager naming and discovery

### AWS Secrets Manager prefix

*Attribution: 0.16.0.*

Set `spec.provider.aws.prefix` to configure the secret name prefix for an AWS Secrets Manager store.

```yaml
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      prefix: app/
```

### Combined AWS Secrets Manager filters

*Attribution: 1.2.0.*

When a lookup supplies both a name filter and tag filters, AWS Secrets Manager discovery returns only secrets that match both.

## AWS Secrets Manager tags and resource policies

### AWS tags

*Attribution: 0.16.0.*

The AWS provider adds support for AWS tags.

### AWS Secrets Manager tag changes

*Attribution: 0.19.0.*

The AWS Secrets Manager provider can update, patch, and delete tags on existing secrets.

### AWS resource policy comparison

*Attribution: 1.2.0.*

AWS resource policies are compared as canonical JSON, so whitespace and JSON object key order alone no longer count as policy changes.

### AWS Secrets Manager metadata reconciliation

*Attribution: 2.2.0.*

A `PushSecret` targeting AWS Secrets Manager now reconciles tags and the resource policy even when the secret value is unchanged.

### Empty AWS Secrets Manager resource policies

*Attribution: 2.3.0.*

A `PushSecret` can reconcile an AWS Secrets Manager destination with an empty resource policy.

### Pushes to empty AWS Secrets Manager secrets

*Attribution: 0.20.0.*

A PushSecret can write to an existing AWS Secrets Manager secret that has no stored value.

## AWS Secrets Manager replication and deletion

### AWS Secrets Manager replica locations

*Attribution: 2.7.0.*

Use `replicationLocations` to configure replica locations for secrets written through the AWS Secrets Manager provider.

### Empty AWS Secrets Manager replica regions

*Attribution: 2.9.0-update-2.*

The AWS Secrets Manager provider omits empty region entries from replication requests.

### Deletion of replicated AWS Secrets Manager secrets

*Attribution: 2.9.0-update-2.*

The AWS Secrets Manager provider detaches replica regions before deleting the primary secret.

## AWS Certificate Manager and missing values

### AWS Certificate Manager provider

*Attribution: 2.8.0.*

AWS Certificate Manager (ACM) is available as a provider for certificate material.

### Missing Akeyless secrets and ACM certificates

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

In v2.12.0, the Akeyless and AWS Certificate Manager providers return `NoSecretErr` from `GetSecret` for absent secrets and certificates, respectively. The controller can apply the ExternalSecret's deletion policy to those missing values. [Akeyless](https://github.com/external-secrets/external-secrets/pull/7013) · [AWS Certificate Manager](https://github.com/external-secrets/external-secrets/pull/7015)

## Google Secret Manager authentication and project selection

### Optional GCP Workload Identity parameters

*Attribution: 0.16.0.*

The GCP provider no longer requires every Workload Identity parameter to be set explicitly.

### Google Cloud Workload Identity Federation

*Attribution: 0.20.0.*

Google Secret Manager stores support authentication through Google Cloud Workload Identity Federation.

### Service account impersonation with Workload Identity Federation

*Attribution: 2.3.0.*

Workload Identity Federation can now impersonate a Google Cloud service account when authenticating with a Kubernetes service account.

### Optional Google Cloud service account email

*Attribution: 2.5.0.*

A Google Secret Manager store using Workload Identity Federation can now omit the Google Cloud service account email from its configuration.

### Google Secret Manager project detection

*Attribution: 2.2.0.*

A Google Secret Manager store can omit `projectID` when the operator can discover the project ID from the GCP metadata server.

## Google Secret Manager regional stores, versions, and replication

### Google Secret Manager version selection

*Attribution: secret-store-api.*

A Google Secret Manager store can explicitly select its secret version policy. This example selects `LatestOrFetch` for a regional store.

```yaml
spec:
  provider:
    gcpsm:
      projectID: myproject
      location: us-east1
      secretVersionSelectionPolicy: LatestOrFetch
```

### Regional Google Secret Manager existence checks

*Attribution: 1.2.0.*

When a Google Secret Manager store specifies a location, `SecretExists` looks for the secret in that region.

### Google Secret Manager version checks

*Attribution: 1.1.0.*

When reconciling a `PushSecret`, the Google Secret Manager provider checks whether the destination has a stored secret version.

### GCP PushSecret replication location

*Attribution: 0.17.0.*

The GCP provider now honors the configured replication location when creating a secret through `PushSecret`.

### Regional Google Secret Manager pushes

*Attribution: 0.18.0.*

When a `PushSecret` creates a regional Google Secret Manager secret, the provider omits replication settings.

### Google Secret Manager replication locations

*Attribution: 2.4.0.*

In 2.4.1, `replicationLocations` can specify multiple locations for a Google Secret Manager secret created by a `PushSecret`.

## Azure Key Vault writes

### Azure Key Vault secret expiration

*Attribution: 2.2.0.*

A `PushSecret` can set an expiration time on secrets it writes to Azure Key Vault.

### Azure Key Vault content type

*Attribution: 2.4.0.*

In 2.4.1, a `PushSecret` can set `contentType` on a secret it writes to Azure Key Vault.

### Azure Key Vault soft-delete recovery

*Attribution: 2026-11-external-secrets-external-secrets-release-notes.*

When a push encounters a soft-deleted secret in Azure Key Vault, the provider can recover it so the write can proceed. [Azure Key Vault recovery](https://github.com/external-secrets/external-secrets/pull/6692)

## Kubernetes authentication, TLS, and source selection

### Optional Kubernetes provider authentication

*Attribution: 0.20.0.*

A Kubernetes provider store can omit its `auth` block.

### Kubernetes permission review fallback

*Attribution: 0.19.0.*

Kubernetes permission checks fall back to `SelfSubjectAccessReview` when `SelfSubjectRulesReview` fails.

### Kubernetes provider system CA fallback

*Attribution: 2.1.0.*

When no CA is configured, the Kubernetes provider uses the system CA roots to verify the API server's TLS certificate.

### Kubernetes remote namespace metadata

*Attribution: 0.20.0.*

The Kubernetes provider can take the remote Secret's namespace from metadata.

### Missing source Secrets in the Kubernetes provider

*Attribution: 2026-11-external-secrets-external-secrets-release-notes.*

When the Kubernetes provider reads a source Secret that is absent, it reports the Secret as missing so the ExternalSecret's deletion policy can apply. [Missing Secret handling](https://github.com/external-secrets/external-secrets/pull/7223)

### Kubernetes custom resources as a secret source

*Attribution: github-releases.*

Starting in v2.8.0, an ExternalSecret can use the CRD provider to read values from a Kubernetes custom resource.

## Kubernetes destination behavior

### Kubernetes provider SecretExists support

*Attribution: 2.1.0.*

The Kubernetes provider implements `SecretExists`, allowing the operator to check whether the destination Secret already exists.

### Kubernetes destination replacement

*Attribution: 2.7.0.*

When a `PushSecret` writes a whole Secret through the Kubernetes provider, it replaces the destination Secret's data. Destination keys absent from the pushed Secret are removed.

### Whole-Secret deletion through the Kubernetes provider

*Attribution: 1.1.0.*

A `PushSecret` using the Kubernetes provider can delete the entire destination Secret.

## IBM Secrets Manager

### Custom IBM credentials

*Attribution: 0.18.0.*

The IBM Secrets Manager provider supports custom credentials when configuring a store.

### IBM IAM endpoint override

*Attribution: 1.1.0.*

The IBM Secrets Manager provider supports overriding the IAM endpoint used for API key authentication.

## OpenStack Barbican

### Barbican provider

*Attribution: 1.2.0.*

Use OpenStack Barbican as a secret store to supply secrets to ExternalSecrets.

### Barbican application credentials

*Attribution: 2026-09-external-secrets-external-secrets-release-notes.*

Barbican-backed secret stores can authenticate to OpenStack using application credentials. [Barbican authentication change](https://github.com/external-secrets/external-secrets/pull/6082)

### Barbican discovery and extraction

*Attribution: 2.8.0.*

Barbican treats `spec.dataFrom[].find.name.regexp` as a regular expression. A filter such as `^app-` matches a prefix, and `^app-prod$` matches an exact name. For structured secrets, Barbican supports `remoteRef.property` for property selection and `dataFrom[].extract` for importing multiple keys.

## Cloud.ru, Nebius, OVHcloud, Yandex, and Volcengine

### Cloud.ru Secret Manager

*Attribution: 0.15.0.*

Cloud.ru Secret Manager is supported as a secret store.

### Cloud.ru Secret Manager paths

*Attribution: 2.2.0.*

The Cloud.ru Secret Manager provider supports paths when locating secrets.

### Nebius MysteryBox provider

*Attribution: 2.1.0.*

Use Nebius MysteryBox as a secret store for ExternalSecrets.

### Nebius MysteryBox token federation

*Attribution: github-releases.*

A Nebius MysteryBox store can authenticate using service account token federation.

### OVHcloud provider

*Attribution: 2.3.0.*

ExternalSecrets can read secrets from OVHcloud Secret Manager.

### Yandex resource names

*Attribution: 0.20.0.*

Yandex Lockbox secrets and Certificate Manager certificates can be fetched by name.

### Volcengine provider

*Attribution: 0.20.0.*

A Volcengine-backed SecretStore can supply secrets to ExternalSecrets.

### Volcengine credential namespaces

*Attribution: 2.7.0.*

Volcengine-backed `ClusterSecretStore` resources now honor `secretRef.namespace` when reading credentials from a Kubernetes Secret.

## Provider trust and referent authentication

### CA certificates from ConfigMaps

*Attribution: 2.4.0.*

A `CAProvider` reference can load a CA certificate from a ConfigMap for TLS verification.

### HTTP proxies with custom provider TLS

*Attribution: 2026-11-external-secrets-external-secrets-release-notes.*

Provider clients preserve their HTTP proxy settings when applying a custom TLS transport. [Provider transport fix](https://github.com/external-secrets/external-secrets/pull/6725)

### Referent authentication support

*Attribution: 2.8.0.*

Scaleway, senhasegura, and Volcengine support referent authentication, which lets a ClusterSecretStore resolve an authentication reference in the referring resource’s namespace.

## Provider stability and feature selection

### Provider stability and maintainers

*Attribution: stability-support.*

The project maintains the Kubernetes provider at beta and the AWS Certificate Manager provider at alpha. SecretServer is also listed as beta, OpenBao as alpha, and Akeyless, CyberArk Secrets Manager, IBM Cloud Secrets Manager, Oracle Vault, and Previder as stable. The stability matrix names the maintainers for each provider. [Stability and Support](https://external-secrets.io/latest/introduction/stability-support/)

### Provider feature support

*Attribution: stability-support.*

Check the support matrix for the specific operations a store needs. Its feature entries include the following combinations. [Stability and Support](https://external-secrets.io/latest/introduction/stability-support/)

- Discovery by both name and tags is listed for Akeyless, BeyondTrust Workload Credentials, Cloud.ru, CyberArk Secrets Manager, GitLab Variables, Oracle Vault, Scaleway, and 1Password. Tag discovery is also listed for the 1Password SDK.
- Discovery by name is listed for Bitwarden Secrets Manager, Doppler, IBM Cloud Secrets Manager, Infisical, Keeper Security, Onboardbase, OpenBao, OVHcloud, and Passbolt.
- `metadataPolicy: Fetch` is listed for AWS Secrets Manager, AWS Parameter Store, Azure Key Vault, Google Secret Manager, HashiCorp Vault, IBM Cloud Secrets Manager, and Kubernetes.
- Referent authentication is listed for Akeyless, AWS Certificate Manager, Cloud.ru, CyberArk Secrets Manager, Fortanix, GitHub Actions and Dependabot Secrets, Infisical, OpenBao, OVHcloud, Passbolt, Previder, Pulumi ESC, SecretServer, Yandex Certificate Manager, and Yandex Lockbox.
- Store validation is listed for Chef, Delinea, Fortanix, Nebius MysteryBox, Ngrok, Onboardbase, Previder, and Pulumi ESC.
- `PushSecret` destinations include AWS Certificate Manager, Bitwarden Secrets Manager, Devolutions Server, Keeper Security, Ngrok, Oracle Vault, OVHcloud, and Scaleway.
- `ExternalSecret` deletion policies `Merge` and `Delete` are listed for Akeyless, AWS Certificate Manager, Bitwarden Secrets Manager, Cloud.ru, Generic Webhook, Infisical, Nebius MysteryBox, Oracle Vault, OVHcloud, Scaleway, SecretServer, Senhasegura DSM, 1Password, and 1Password SDK.
