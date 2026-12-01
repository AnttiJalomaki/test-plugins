# Issuers and External Providers

## Issuer operation and CA signing

### Larger RSA keys use stronger signing hashes

*Source batches: `1.17`.*

CA and SelfSigned issuers use SHA-384 for RSA keys from 3072 through 4095 bits and SHA-512 for keys of 4096 bits or more. Check that clients accept the new signatures before upgrading issuers that use large RSA keys.

### Issuers retry sooner after Secret updates

*Source batches: `1.17`.*

Issuers retry sooner when an update to their referenced Secret corrects an issuance problem.

### Issuer resource short names

*Source batches: `1.18`.*

Use `kubectl get iss` for namespaced Issuers and `kubectl get ciss` for ClusterIssuers.

### Issuer-reference field selectors

*Source batches: `1.20`.*

Filter by `spec.issuerRef.group`, `spec.issuerRef.kind`, or `spec.issuerRef.name`. This example lists Certificates referencing a specific ClusterIssuer. [CRD change](https://github.com/cert-manager/cert-manager/pull/8256)

```sh
kubectl get certificates -A --field-selector spec.issuerRef.kind=ClusterIssuer,spec.issuerRef.name=my-issuer
```

## Vault authentication and validation

### Vault issuer authentication with AWS IAM

*Source batches: `1.21`.*

The Vault issuer supports AWS IAM authentication with IAM Roles for Service Accounts (IRSA), EKS Pod Identity, or ambient EC2/ECS credentials. These options let the issuer authenticate without stored AWS access keys. [Issuer change](https://github.com/cert-manager/cert-manager/pull/8422)

### Vault AWS IAM credentials for namespaced Issuers

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

Starting in v1.21.2, a namespaced Vault `Issuer` using AWS IAM auth can use the controller's ambient AWS credentials only if the controller runs with `--issuer-ambient-credentials=true`. Use an explicit `serviceAccountRef` for IRSA or a `ClusterIssuer` for cluster-scoped ambient authentication. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### Vault service-account token audience

*Source batches: `1.20`.*

Vault issuers now include the configured Vault server address among the default audiences on generated service-account tokens. [Issuer change](https://github.com/cert-manager/cert-manager/pull/8228)

### Vault TLS server-name override

*Source batches: `1.18`.*

The Vault issuer can specify the server name to use when validating the Vault server's TLS certificate, for example when the connection address differs from the name on the certificate. [Issuer configuration](https://github.com/cert-manager/cert-manager/pull/7663)

### Vault path validation

*Source batches: `1.21`.*

The webhook rejects `..` path segments in `spec.vault.path` and Vault auth mount paths. Replace relative segments with the intended paths before submitting an Issuer or ClusterIssuer. [Validation change](https://github.com/cert-manager/cert-manager/pull/8930)

### Vault Issuer HTTP errors

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

In v1.21.2, a non-Vault HTTP response from `spec.vault.server` is reported by status code alone in the Issuer's Ready condition and Kubernetes Events. Vault error messages are truncated before being stored. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

## Venafi authentication and certificate backends

### Custom Venafi client IDs

*Source batches: `1.17`.*

Venafi supports a custom client ID when authenticating with a username and password.

### RSA 3072-bit enrollment with Venafi TPP

*Source batches: `1.17`.*

Venafi TPP certificate enrollment supports RSA keys of 3072 bits in v1.17.0.

### Venafi custom-field defaults

*Source batches: `1.20`.*

Set `venafi.cert-manager.io/custom-fields` on an Issuer or ClusterIssuer to supply defaults. The same annotation on a Certificate can override individual fields and add new ones. [Issuer change](https://github.com/cert-manager/cert-manager/pull/8301)

### Venafi OAuth authentication failures

*Source batches: `1.21`.*

Use the `AuthFailed` Issuer condition reason to distinguish bad Venafi OAuth credentials from transient infrastructure errors. [Issuer status change](https://github.com/cert-manager/cert-manager/pull/8808)

### PANW NGTS backend

*Source batches: `1.21`.*

The Venafi issuer integration can use PANW NGTS as a certificate backend. [Issuer change](https://github.com/cert-manager/cert-manager/pull/8779)
