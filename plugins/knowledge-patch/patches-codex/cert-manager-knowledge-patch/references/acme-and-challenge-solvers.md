# ACME and Challenge Solvers

## ACME configuration and authorization

### ACME ClusterIssuer credential namespace

*Source batches: `1.17`.*

ACME `ClusterIssuer` credential Secrets are looked up in the cluster resource namespace again in v1.17.0. The v1.16.0 regression was also fixed in v1.16.1.

### ACME certificate profiles

*Source batches: `1.18`.*

An ACME issuer can select a certificate profile offered by its CA. Let's Encrypt offers `tlsserver` for standard server certificates and `shortlived` for six-day certificates. [Issuer implementation](https://github.com/cert-manager/cert-manager/pull/7777)

### Label on new ACME account-key Secrets

*Source batches: `1.18`.*

Newly created Let's Encrypt account-key Secrets carry the label `app.kubernetes.io/managed-by: cert-manager`.

### `ValidateCAA` deprecation and compatibility

*Source batches: `1.17`; `1.18`.*

Enabling `ValidateCAA` in v1.17 logs a warning. Removal is scheduled for v1.18.0.

You can remove `ValidateCAA` from feature-gate settings on v1.18. The controller accepts the setting for compatibility and ignores its value.

### Narrower ACME permissions in `cert-manager-edit`

*Source batches: `1.19`; `1.20`; `1.20.3`.*

Starting in v1.19.6, and on the 1.20 branch in v1.20.3, the aggregate `cert-manager-edit` ClusterRole drops Challenge `create` and Order `create`, `patch`, and `update`. Automation that uses these verbs directly needs explicit RBAC grants. Challenge `patch` and `update` remain available for operations such as removing stuck finalizers. Use v1.20.3 or later on the 1.20 branch for this security fix. [RBAC change](https://github.com/cert-manager/cert-manager/pull/8941) · [Security advisory](https://github.com/cert-manager/cert-manager/security/advisories/GHSA-8rvj-mm4h-c258) · [v1.20.3 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.3)

### ACME Order and Challenge validation

*Source batches: `github-releases`.*

Starting with v1.21.0-beta.0, an ACME Order's `spec` is immutable and a user-created Challenge must have an Order owner, even when custom RBAC grants write access. The controller also checks that an existing Challenge with the expected name has the expected spec. [Validation change](https://github.com/cert-manager/cert-manager/pull/8948)

## HTTP-01 routing, resources, and cleanup

### Exact paths for HTTP-01 solver Ingresses

*Source batches: `1.18`.*

HTTP-01 solver Ingresses now use `pathType: Exact`, and strict path validation in affected ingress-nginx versions rejects the dot in `/.well-known/acme-challenge/`. Upgrade ingress-nginx to a fixed release such as v1.12.6 or v1.13.2, set `controller.config.strict-validate-path-type: false` in its Helm values, or restore `ImplementationSpecific` using these cert-manager Helm values on v1.18.1 or later.

```yaml
config:
  featureGates:
    ACMEHTTP01IngressPathTypeExact: false
```

### HTTP-01 ingress selectors are mutually exclusive

*Source batches: `1.19`.*

Set at most one of `class`, `ingressClassName`, and `name` under `http01.ingress`. v1.19 rejects solver configurations that combine these fields. [Validation change](https://github.com/cert-manager/cert-manager/pull/8021)

### Per-issuer HTTP-01 solver resources

*Source batches: `1.19`.*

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

### HTTP-01 IPv6 endpoints and certificate subjects

*Source batches: `1.17`; `1.18`; `1.19-update-2`.*

The ACME HTTP-01 solver supports IPv6 endpoints in v1.17.0.

v1.18.5 fixes HTTP-01 validation for an IPv6 address in the Host header, allowing issuance for IPv6 address subjects.

Use v1.19.3 or later to issue certificates for IPv6 address subjects through HTTP-01. [Solver fix](https://github.com/cert-manager/cert-manager/pull/8436)

### HTTP-01 cleanup after manual deletion

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

In v1.21.2, HTTP-01 cleanup treats an already-deleted solver Ingress, Pod, or Service as cleaned up and continues. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

## DNS-01 providers and issuer readiness

### AzureDNS tenant selection

*Source batches: `1.17`.*

The AzureDNS solver supports a `tenantID` setting when using managed identities with service principals, so deployments can select the tenant explicitly.

### Azure DNS Private Zones

*Source batches: `1.20`.*

Add `zoneType: AzurePrivateZone` to an existing Azure DNS-01 solver to manage challenge records in a private zone. [Solver change](https://github.com/cert-manager/cert-manager/pull/8494)

```yaml
- dns01:
    azureDNS:
      zoneType: AzurePrivateZone
```

### RFC2136 DNS update transport

*Source batches: `1.19`.*

Set `dns01.rfc2136.protocol` on an ACME solver to select the transport for RFC2136 DNS updates. [Solver API change](https://github.com/cert-manager/cert-manager/pull/7881)

### Cloudflare DNS-01 API compatibility

*Source batches: `1.17`.*

Use v1.17.1 or later for ACME DNS-01 with Cloudflare. v1.17.1 restores issuance after a breaking change in the Cloudflare API.

### Cloud DNS challenge cleanup

*Source batches: `1.20`.*

The DNS-01 solver now cleans up challenge TXT records in Cloud DNS zones with many resource records. [Solver fix](https://github.com/cert-manager/cert-manager/pull/8456)

### DigitalOcean DNS-01 diagnostics

*Source batches: `1.20`.*

The DigitalOcean DNS-01 solver corrects uncontrolled retries and records the full DNS-01 error in the affected Challenge's events. [Solver fix](https://github.com/cert-manager/cert-manager/pull/8221)

### DNS solver Secret readiness and recovery

*Source batches: `1.21`; `1.21-update-2`; `1.21.0`.*

In v1.21, Cert-manager validates the DNS issuer’s referenced Secrets before marking the issuer ready. [Readiness change](https://github.com/cert-manager/cert-manager/pull/8255)

In v1.21.0, an ACME Issuer or ClusterIssuer can stay at `Ready=False` with reason `InvalidSolver` after its missing DNS-01 solver Secret is created. v1.21.1 restores reconciliation when that Secret is created. [Issuer reconciliation fix](https://github.com/cert-manager/cert-manager/pull/9083)

On v1.21.0, after creating the missing DNS-01 solver Secret, edit the affected Issuer or ClusterIssuer’s `spec` to trigger reconciliation. Restarting the controller also triggers a retry, while waiting for the next informer resync can take up to 10 hours. [Known issue](https://github.com/cert-manager/cert-manager/issues/9036)

## Self-checks, retries, and response limits

### ACME solver wait in place of self-check

*Source batches: `1.21`.*

Set `waitInsteadOfSelfCheck` on an HTTP-01 or DNS-01 solver to skip the local self-check and request ACME validation after the configured delay. This can help when split-horizon DNS or NAT hairpinning gives the controller a different view from the ACME server. [Solver change](https://github.com/cert-manager/cert-manager/pull/8858)

### Two-minute ACME authorization timeout

*Source batches: `1.17`.*

v1.17.3 increases the ACME challenge authorization timeout to two minutes, addressing `error waiting for authorization` failures.

### ACME retries on transient network failures

*Source batches: `1.21`.*

During nonce fetches and authorization waits, ACME challenges retry TLS handshake timeouts, DNS failures, and context cancellations with backoff. [Challenge retry change](https://github.com/cert-manager/cert-manager/pull/8760)

### DNS-over-HTTPS response size limit

*Source batches: `1.21-update-2`.*

Starting in v1.21.0, cert-manager reads at most 128 KB of each DNS-over-HTTPS response body. [Response size limit](https://github.com/cert-manager/cert-manager/pull/8803)

### ACME response size limit

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

Starting in v1.21.2, ACME server response bodies are capped at 16 MiB. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### ACME Issuer HTTP errors

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

In v1.21.2, ACME Issuer conditions and Kubernetes Events show bounded ACME problem documents or, for other HTTP errors, just the status code. Consult the controller logs for the full error. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### HTTP-01 self-check diagnostics

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

In v1.21.2, look in the controller's debug logs for the fetched response body when investigating an HTTP-01 self-check failure. `Challenge.status.reason` reports the failure with the body omitted. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### Challenge garbage collection

*Source batches: `1.20`.*

v1.20.3 removes the issuer owner reference from Challenges so Kubernetes can garbage-collect them. [Cleanup fix](https://github.com/cert-manager/cert-manager/pull/8759)
