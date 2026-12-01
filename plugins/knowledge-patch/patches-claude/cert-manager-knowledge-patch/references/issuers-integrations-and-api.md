# Issuers, Integrations, and API Clients

## Vault authentication and validation

### Vault TLS server-name override

*Attribution: 1.18.*

The Vault issuer can specify the server name to use when validating the Vault server's TLS certificate, for example when the connection address differs from the name on the certificate. [Issuer configuration](https://github.com/cert-manager/cert-manager/pull/7663)

### Vault service-account token audience

*Attribution: 1.20.*

Vault issuers now include the configured Vault server address among the default audiences on generated service-account tokens. [Issuer change](https://github.com/cert-manager/cert-manager/pull/8228)

### AWS IAM authentication and ambient credentials

*Attribution: 1.21.*

The Vault issuer supports AWS IAM authentication with IAM Roles for Service Accounts (IRSA), EKS Pod Identity, or ambient EC2/ECS credentials. These options let the issuer authenticate without stored AWS access keys. [Issuer change](https://github.com/cert-manager/cert-manager/pull/8422)

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

Starting in v1.21.2, a namespaced Vault `Issuer` using AWS IAM auth can use the controller's ambient AWS credentials only if the controller runs with `--issuer-ambient-credentials=true`. Use an explicit `serviceAccountRef` for IRSA or a `ClusterIssuer` for cluster-scoped ambient authentication. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### Vault path validation

*Attribution: 1.21.*

The webhook rejects `..` path segments in `spec.vault.path` and Vault auth mount paths. Replace relative segments with the intended paths before submitting an Issuer or ClusterIssuer. [Validation change](https://github.com/cert-manager/cert-manager/pull/8930)

## Venafi authentication and enrollment

### Custom Venafi client IDs

*Attribution: 1.17.*

Venafi supports a custom client ID when authenticating with a username and password.

### RSA 3072-bit enrollment with Venafi TPP

*Attribution: 1.17.*

Venafi TPP certificate enrollment supports RSA keys of 3072 bits in v1.17.0.

### Venafi custom-field defaults

*Attribution: 1.20.*

Set `venafi.cert-manager.io/custom-fields` on an Issuer or ClusterIssuer to supply defaults. The same annotation on a Certificate can override individual fields and add new ones. [Issuer change](https://github.com/cert-manager/cert-manager/pull/8301)

### Venafi OAuth authentication failures

*Attribution: 1.21.*

Use the `AuthFailed` Issuer condition reason to distinguish bad Venafi OAuth credentials from transient infrastructure errors. [Issuer status change](https://github.com/cert-manager/cert-manager/pull/8808)

### PANW NGTS backend

*Attribution: 1.21.*

The Venafi issuer integration can use PANW NGTS as a certificate backend. [Issuer change](https://github.com/cert-manager/cert-manager/pull/8779)

## Secret readiness and recovery

### Issuers retry sooner after Secret updates

*Attribution: 1.17.*

Issuers retry sooner when an update to their referenced Secret corrects an issuance problem.

### DNS issuer Secret validation at readiness

*Attribution: 1.21.*

Cert-manager validates the DNS issuer’s referenced Secrets before marking the issuer ready. [Readiness change](https://github.com/cert-manager/cert-manager/pull/8255)

### Missing DNS solver Secrets

*Attribution: 1.21-update-2.*

In v1.21.0, an ACME Issuer or ClusterIssuer can stay at `Ready=False` with reason `InvalidSolver` after its missing DNS-01 solver Secret is created. v1.21.1 restores reconciliation when that Secret is created. [Issuer reconciliation fix](https://github.com/cert-manager/cert-manager/pull/9083)

*Attribution: 1.21.0.*

On v1.21.0, after creating the missing DNS-01 solver Secret, edit the affected Issuer or ClusterIssuer’s `spec` to trigger reconciliation. Restarting the controller also triggers a retry, while waiting for the next informer resync can take up to 10 hours. [Known issue](https://github.com/cert-manager/cert-manager/issues/9036)

## API clients and resource selection

### Issuer resource short names

*Attribution: 1.18.*

Use `kubectl get iss` for namespaced Issuers and `kubectl get ciss` for ClusterIssuers.

### Issuer-reference field selectors

*Attribution: 1.20.*

Filter by `spec.issuerRef.group`, `spec.issuerRef.kind`, or `spec.issuerRef.name`. This example lists Certificates referencing a specific ClusterIssuer. [CRD change](https://github.com/cert-manager/cert-manager/pull/8256)

```sh
kubectl get certificates -A --field-selector spec.issuerRef.kind=ClusterIssuer,spec.issuerRef.name=my-issuer
```

### Typed server-side apply

*Attribution: 1.19.*

Go clients can use the generated `applyconfigurations` to build type-safe server-side apply requests for cert-manager resources. [Client API change](https://github.com/cert-manager/cert-manager/pull/7866)

### Deprecated ObjectReference removed

*Attribution: 1.21.*

Go clients using the deprecated `ObjectReference` declaration must update those references when adopting the v1.21 API. [API removal](https://github.com/cert-manager/cert-manager/pull/8625)

### AdmissionReview resource validation

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

The v1.21.2 validating webhook selects validation using `request.resource` and `request.subResource` and rejects requests with an unset or mismatched resource. Validation also applies to requests converted from equivalent non-v1 API versions. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)
