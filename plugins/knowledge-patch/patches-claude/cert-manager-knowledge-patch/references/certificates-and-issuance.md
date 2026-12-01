# Certificates and Issuance

## Private keys and request history

### Private-key rotation defaults and gate

*Attribution: 1.18.*

`Certificate.spec.privateKey.rotationPolicy` now defaults to `Always`, so reissuance, including `cmctl renew`, generates a fresh key. Set the field to `Never` to reuse the key, or restore the old default across a v1.18 installation with these Helm values.

```yaml
config:
  featureGates:
    DefaultPrivateKeyRotationPolicyAlways: false
```

*Attribution: 1.20.*

`DefaultPrivateKeyRotationPolicyAlways` is GA and can no longer be disabled. Remove settings that disable the gate and set `spec.privateKey.rotationPolicy: Never` on individual Certificates that need to reuse their keys. [Feature gate change](https://github.com/cert-manager/cert-manager/pull/8287)

### CertificateRequest history defaults to one revision

*Attribution: 1.18.*

`Certificate.spec.revisionHistoryLimit` now defaults to `1`. Upgrading garbage-collects stale CertificateRequests, so set a higher limit explicitly before upgrading if you need to retain more revisions.

### Ownership checks for the next private key Secret

*Attribution: 2026-10-cert-manager-cert-manager-release-notes.*

In v1.21.3, the request and issuance controllers accept the Secret named by `status.nextPrivateKeySecretName` only if the Certificate owns it, it carries the `cert-manager.io/next-private-key` label, and its name differs from the output Secret in `spec.secretName`. The key manager uses generated names for staging Secrets, emits a `NotOwned` Warning event when status points to an unowned Secret, and repoints status to the Certificate's owned staging Secret when the names disagree. [v1.21.3 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.3)

## Renewal scheduling

### Percentage-based renewal

*Attribution: 1.17.*

`Certificate.spec.renewBeforePercentage` now schedules renewal for when the specified percentage of the issued certificate’s lifetime remains.

*Attribution: 1.21.*

`renewBeforePercentage` now handles certificate lifetimes beyond roughly three years without overflowing during validation or renewal scheduling. [Renewal calculation fix](https://github.com/cert-manager/cert-manager/pull/8947)

### Renewal policies, disabled renewal, and crash recovery

*Attribution: 1.21.*

Use `spec.renewal` on a Certificate to control renewal scheduling beyond `renewBefore` and `renewBeforePercentage`, including cron-based renewal windows. [Renewal policies and windows](https://cert-manager.io/docs/usage/certificate/#renewal-policies-and-renewal-windows)

*Attribution: 1.21-update-2.*

Set `spec.renewal.policy` to `Disabled` to turn off automatic renewal. This setting can panic the controller in v1.21.0 and requires v1.21.1 or later. [Renewal policies](https://cert-manager.io/docs/usage/certificate/#renewal-policies-and-renewal-windows) · [Controller fix](https://github.com/cert-manager/cert-manager/pull/9038)

```yaml
spec:
  renewal:
    policy: Disabled
```

*Attribution: 1.21.0.*

If disabling renewal causes the v1.21.0 controller to crash-loop, remove `spec.renewal.policy` or change it from `Disabled` on each affected Certificate, then restart the controller. [Known issue](https://github.com/cert-manager/cert-manager/issues/9031)

### February 29 renewal windows

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

v1.21.2 fixes renewal windows that use February 29 cron schedules across century years that skip leap day. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### Experimental ACME Renewal Information

*Attribution: 1.21.*

Enable `ACMEUseARI` on the controller to use the ACME server’s recommended renewal window from its `renewalInfo` endpoint. A CA can use this window to bring renewals forward during a revocation or CA key rollover. [ARI support](https://github.com/cert-manager/cert-manager/pull/8798)

```yaml
config:
  featureGates:
    ACMEUseARI: true
```

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

Use v1.21.2 or later for correct issuer scoping of the ACME Renewal Information `replaces` field when a Certificate changes issuers. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

*Attribution: 2026-10-cert-manager-cert-manager-release-notes.*

v1.21.3 records `status.acme.ari.certID` and fetches fresh ACME Renewal Information when a new certificate is issued. This prevents a stale renewal window from triggering repeated issuance and reaching the CA's rate limit. [v1.21.3 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.3)

## Signing and keystores

### Larger RSA keys use stronger signing hashes

*Attribution: 1.17.*

CA and SelfSigned issuers use SHA-384 for RSA keys from 3072 through 4095 bits and SHA-512 for keys of 4096 bits or more. Check that clients accept the new signatures before upgrading issuers that use large RSA keys.

### Signature algorithm selection

*Attribution: 1.18.*

v1.18 adds support for explicitly selecting the signature algorithm. [Configuration change](https://github.com/cert-manager/cert-manager/pull/7591)

### Literal JKS and PKCS#12 passwords

*Attribution: 1.17.*

Set `password` directly in `Certificate.spec.keystores.jks` or `Certificate.spec.keystores.pkcs12`. Each keystore accepts either `password` or `passwordSecretRef`.

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example
spec:
  secretName: example-tls
  issuerRef:
    name: my-issuer
    kind: ClusterIssuer
  dnsNames: [example.com]
  keystores:
    jks:
      create: true
      password: changeit
    pkcs12:
      create: true
      password: changeit
```

### Modern2026 PKCS#12 encoding

*Attribution: 1.21.*

Set `spec.keystores.pkcs12.profile` to `Modern2026` on a Certificate to use FIPS 140-3-compatible PKCS#12 encoding with AES-256 and SHA-256-based key derivation. [Keystore change](https://github.com/cert-manager/cert-manager/pull/8841)

### Additional certificate output formats are always enabled

*Attribution: 1.18.*

`AdditionalCertificateOutputFormats` graduated to GA, so additional output formats are always available.

## Names, constraints, and finalizers

### Name constraints and domain-qualified finalizers

*Attribution: 1.17.*

`NameConstraints` and `UseDomainQualifiedFinalizer` are now beta and enabled by default. `NameConstraints` enables certificate name constraints for private PKI, and `UseDomainQualifiedFinalizer` uses the domain-qualified finalizer expected by Kubernetes.

*Attribution: 1.18-update-2.*

The `UseDomainQualifiedFinalizer` feature graduated to GA in v1.18.0. [Release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.18/#v1180)

### Permitted URI name constraints

*Attribution: 1.17.*

Use v1.17.4 or later if you set permitted URI domains with `NameConstraints`. Earlier v1.17 patches could place those domains in the CSR’s excluded URI list.

*Attribution: 1.18-update-2.*

On the v1.18 branch, use v1.18.2 or later for the permitted URI name constraints fix. [Release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.18/#v1182)

### IP common names produce IP SANs

*Attribution: 1.18.*

A literal IP in `Certificate.spec.commonName` is placed in the CSR's IP subject alternative names.

### Trailing-dot DNS SANs restored in v1.19.1

*Attribution: 1.19.*

v1.19.0 rejected X.509 DNS SANs with a trailing dot. Use v1.19.1 or later for certificates with those names. [Validation fix](https://github.com/cert-manager/cert-manager/pull/8177)

### OtherNames is enabled by default

*Attribution: 1.20.*

The `OtherNames` feature gate graduates to beta and defaults to enabled, so Certificates can use otherName SANs without explicitly enabling the gate. [Feature gate change](https://github.com/cert-manager/cert-manager/pull/8288)

## Certificate parsing and issuance behavior

### PEM decoding limits

*Attribution: 1.17.*

The certificate-set decoder accepts larger TLS trust bundles. The controller also enforces a maximum PEM input size.

*Attribution: 1.18.*

v1.18.3 raises the PEM parsing limits for certificates and chains, allowing leaf certificates with more DNS SANs or other identities.

*Attribution: 1.20.*

Operators can raise the PEM decoding size limits to accept larger certificates and keys. [Limit configuration](https://github.com/cert-manager/cert-manager/pull/7642)

### Defaulted issuer references preserve existing certificates

*Attribution: 1.18.*

v1.18.3 prevents unnecessary reissuance when an omitted `Certificate.spec.issuerRef.kind` or `group` is filled with its default value.

### Issuer-reference API defaults reverted in v1.19.1

*Attribution: 1.19.*

v1.19.0 added CRD defaults of `kind: Issuer` and `group: cert-manager.io` to `Certificate` and `CertificateRequest` issuer references. These defaults could trigger unnecessary certificate reissuance on upgrade. Use v1.19.1 or later, where omitted fields again default at runtime. [CRD change](https://github.com/cert-manager/cert-manager/pull/8178)

### Issued public keys must match the CSR

*Attribution: 1.18.*

Starting in v1.18.5, cert-manager validates that the issued certificate's key matches the CSR before storing the certificate. A mismatch fails issuance and triggers retry backoff.

*Attribution: 1.19-update-2.*

Starting in v1.19.3, issuance backs off if the issuer returns a certificate whose public key differs from the CSR. [Issuance fix](https://github.com/cert-manager/cert-manager/pull/8415)

### CertificateRequest retry backoff cap

*Attribution: 1.21.*

Set `certificateRequestMaximumBackoffDuration` in the controller configuration, `config.certificateRequestMaximumBackoffDuration` in Helm, or the controller flag `--certificate-request-maximum-backoff-duration=8h` to cap the exponential retry backoff for failed CertificateRequests. The default cap is `32h`. [Controller change](https://github.com/cert-manager/cert-manager/pull/8893)

### Certificate deletion stops child creation

*Attribution: 1.17.*

Once deletion starts, cert-manager stops creating CertificateRequests and Secrets for that Certificate.

### Issuers returning expired certificates

*Attribution: 1.21.*

Cert-manager stops the reissuance loop when an issuer returns an already-expired certificate. [Issuance fix](https://github.com/cert-manager/cert-manager/pull/8610)

### CertificateRequest failure handling

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

v1.21.2 fixes a controller panic when a CertificateRequest has a failure time and lacks a Ready condition. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)
