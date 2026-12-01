# ACME and DNS Solvers

## Accounts and certificate profiles

### ACME ClusterIssuer credential namespace

*Attribution: 1.17.*

ACME `ClusterIssuer` credential Secrets are looked up in the cluster resource namespace again in v1.17.0. The v1.16.0 regression was also fixed in v1.16.1.

### Label on new ACME account-key Secrets

*Attribution: 1.18.*

Newly created Let's Encrypt account-key Secrets carry the label `app.kubernetes.io/managed-by: cert-manager`.

### ACME certificate profiles

*Attribution: 1.18.*

An ACME issuer can select a certificate profile offered by its CA. Let's Encrypt offers `tlsserver` for standard server certificates and `shortlived` for six-day certificates. [Issuer implementation](https://github.com/cert-manager/cert-manager/pull/7777)

## HTTP-01 Ingress configuration

### Exact paths for HTTP-01 solver Ingresses

*Attribution: 1.18.*

HTTP-01 solver Ingresses now use `pathType: Exact`, and strict path validation in affected ingress-nginx versions rejects the dot in `/.well-known/acme-challenge/`. Upgrade ingress-nginx to a fixed release such as v1.12.6 or v1.13.2, set `controller.config.strict-validate-path-type: false` in its Helm values, or restore `ImplementationSpecific` using these cert-manager Helm values on v1.18.1 or later.

```yaml
config:
  featureGates:
    ACMEHTTP01IngressPathTypeExact: false
```

### HTTP-01 ingress selectors are mutually exclusive

*Attribution: 1.19.*

Set at most one of `class`, `ingressClassName`, and `name` under `http01.ingress`. v1.19 rejects solver configurations that combine these fields. [Validation change](https://github.com/cert-manager/cert-manager/pull/8021)

### Per-issuer HTTP-01 solver resources

*Attribution: 1.19.*

In the `spec.acme.solvers` list of an `Issuer` or `ClusterIssuer`, set the HTTP-01 Pod template's `resources` to override the controller's global `--acme-http01-solver-resource-*` defaults for that solver. [Issuer API change](https://github.com/cert-manager/cert-manager/pull/7972)

```yaml
- http01:
    ingress:
      ingressClassName: nginx
      podTemplate:
        spec:
          resources:
            requests:
              cpu: 20m
              memory: 64Mi
            limits:
              cpu: 100m
              memory: 64Mi
```

## HTTP-01 connectivity and cleanup

### HTTP-01 over IPv6

*Attribution: 1.17.*

The ACME HTTP-01 solver supports IPv6 endpoints in v1.17.0.

### IPv6 address subjects

*Attribution: 1.18.*

v1.18.5 fixes HTTP-01 validation for an IPv6 address in the Host header, allowing issuance for IPv6 address subjects.

*Attribution: 1.19-update-2.*

Use v1.19.3 or later to issue certificates for IPv6 address subjects through HTTP-01. [Solver fix](https://github.com/cert-manager/cert-manager/pull/8436)

### HTTP-01 cleanup after manual deletion

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

In v1.21.2, HTTP-01 cleanup treats an already-deleted solver Ingress, Pod, or Service as cleaned up and continues. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

## DNS-01 providers and transport

### Cloudflare DNS-01 API compatibility

*Attribution: 1.17.*

Use v1.17.1 or later for ACME DNS-01 with Cloudflare. v1.17.1 restores issuance after a breaking change in the Cloudflare API.

### AzureDNS tenant selection

*Attribution: 1.17.*

The AzureDNS solver supports a `tenantID` setting when using managed identities with service principals, so deployments can select the tenant explicitly.

### Azure DNS Private Zones

*Attribution: 1.20.*

Add `zoneType: AzurePrivateZone` to an existing Azure DNS-01 solver to manage challenge records in a private zone. [Solver change](https://github.com/cert-manager/cert-manager/pull/8494)

```yaml
- dns01:
    azureDNS:
      zoneType: AzurePrivateZone
```

### RFC2136 DNS update transport

*Attribution: 1.19.*

Set `dns01.rfc2136.protocol` on an ACME solver to select the transport for RFC2136 DNS updates. [Solver API change](https://github.com/cert-manager/cert-manager/pull/7881)

### Cloud DNS challenge cleanup

*Attribution: 1.20.*

The DNS-01 solver now cleans up challenge TXT records in Cloud DNS zones with many resource records. [Solver fix](https://github.com/cert-manager/cert-manager/pull/8456)

### DigitalOcean DNS-01 diagnostics

*Attribution: 1.20.*

The DigitalOcean DNS-01 solver corrects uncontrolled retries and records the full DNS-01 error in the affected Challenge's events. [Solver fix](https://github.com/cert-manager/cert-manager/pull/8221)

## Challenge validation, retries, and cleanup

### Two-minute ACME authorization timeout

*Attribution: 1.17.*

v1.17.3 increases the ACME challenge authorization timeout to two minutes, addressing `error waiting for authorization` failures.

### ACME solver wait in place of self-check

*Attribution: 1.21.*

Set `waitInsteadOfSelfCheck` on an HTTP-01 or DNS-01 solver to skip the local self-check and request ACME validation after the configured delay. This can help when split-horizon DNS or NAT hairpinning gives the controller a different view from the ACME server. [Solver change](https://github.com/cert-manager/cert-manager/pull/8858)

### ACME retries on transient network failures

*Attribution: 1.21.*

During nonce fetches and authorization waits, ACME challenges retry TLS handshake timeouts, DNS failures, and context cancellations with backoff. [Challenge retry change](https://github.com/cert-manager/cert-manager/pull/8760)

### Challenge garbage collection

*Attribution: 1.20.*

v1.20.3 removes the issuer owner reference from Challenges so Kubernetes can garbage-collect them. [Cleanup fix](https://github.com/cert-manager/cert-manager/pull/8759)

### ACME Order and Challenge validation

*Attribution: github-releases.*

Starting with v1.21.0-beta.0, an ACME Order's `spec` is immutable and a user-created Challenge must have an Order owner, even when custom RBAC grants write access. The controller also checks that an existing Challenge with the expected name has the expected spec. [Validation change](https://github.com/cert-manager/cert-manager/pull/8948)

## Response size limits

### DNS-over-HTTPS response size limit

*Attribution: 1.21-update-2.*

Starting in v1.21.0, cert-manager reads at most 128 KB of each DNS-over-HTTPS response body. [Response size limit](https://github.com/cert-manager/cert-manager/pull/8803)

### ACME response size limit

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

Starting in v1.21.2, ACME server response bodies are capped at 16 MiB. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)
