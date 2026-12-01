# Gateway, Ingress, and cert-shim

## Gateway and ListenerSet integration

### Gateway API controller settings

*Source batches: `1.21`.*

`ControllerConfiguration` deprecates `enableGatewayAPI` and `enableGatewayAPIListenerSet` in favor of `gatewayAPI.enabled` and `gatewayAPI.enableListenerSet`. To enable both integrations in the controller config, use the nested fields. [Configuration change](https://github.com/cert-manager/cert-manager/pull/8732)

```yaml
gatewayAPI:
  enabled: true
  enableListenerSet: true
```

### Certificates from Gateway API ListenerSets

*Source batches: `1.20`.*

With Gateway API 1.5, annotate a ListenerSet to generate a Certificate. ListenerSet integration is alpha and disabled by default. Enable it with these controller Helm values. [Release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.20/#listenerset-and-parentref-override)

```yaml
config:
  featureGates:
    ListenerSet: true
```

### Gateway TLS passthrough listeners are skipped

*Source batches: `1.18`.*

Gateway certificate generation skips TLS listeners in `Passthrough` mode. Use a listener that terminates TLS for Gateway-managed Certificates.

### Gateway listeners excluded from certificate generation

*Source batches: `1.21`.*

Use the `cert-manager.io/ignore-tls-listeners` annotation to exclude selected Gateway TLS listeners from cert-manager’s certificate management. [Gateway annotation](https://github.com/cert-manager/cert-manager/pull/8727)

### Additional Gateway listener protocols

*Source batches: `1.21`.*

The Gateway API integration can consider additional listener protocols when generating Certificates for a Gateway. [Controller option](https://github.com/cert-manager/cert-manager/pull/8683)

## HTTP-01 routes and ingress classes

### Gateway HTTP-01 parent references

*Source batches: `1.20`.*

Leave `spec.acme.solvers[].http01.gatewayHTTPRoute.parentRefs` empty on an Issuer or ClusterIssuer to let cert-manager infer the parents. Certificate annotations can override parent references. Use v1.20.1 or later if you combine issuer configuration with annotation overrides, since v1.20.0 could generate duplicate references. [Annotation support](https://github.com/cert-manager/cert-manager/pull/8518) · [Deduplication fix](https://github.com/cert-manager/cert-manager/pull/8658)

### Gateway parent fallback for ListenerSet HTTP-01

*Source batches: `1.21`.*

For HTTP-01 with a TLS-only ListenerSet, set `acme.cert-manager.io/http01-parentreffallback: "true"` to attach the solver HTTPRoute to the parent Gateway. The challenge can then use a shared HTTP listener on that Gateway. [Solver change](https://github.com/cert-manager/cert-manager/pull/8749)

### Gateway HTTP-01 for IP addresses

*Source batches: `1.20`.*

For an IP address challenge, the Gateway solver leaves `spec.hostnames` unset on the generated HTTPRoute so the route is valid. [Solver fix](https://github.com/cert-manager/cert-manager/pull/8443)

### Per-Ingress HTTP-01 ingress class

*Source batches: `1.20`.*

This annotation overrides `http01.ingress.ingressClassName` for the Ingress's HTTP-01 challenges. [Annotation change](https://github.com/cert-manager/cert-manager/pull/8244)

```yaml
metadata:
  annotations:
    acme.cert-manager.io/http01-ingress-ingressclassname: public
```

## Generated Certificate annotations and names

### Copy annotations to generated Certificates

*Source batches: `1.18`.*

Pass `--extra-certificate-annotations=policy.example.com/name` to the cert-manager controller to copy that annotation from an Ingress or Gateway to the Certificate it generates.

### Certificate timing annotations trigger updates

*Source batches: `1.20`.*

Changing `cert-manager.io/duration` or `cert-manager.io/renew-before` on an Ingress or Gateway API resource now updates the generated Certificate. [Reconciliation fix](https://github.com/cert-manager/cert-manager/pull/8232)

### SAN annotations on Certificate sources

*Source batches: `1.21`.*

Cert-shim controllers use `cert-manager.io/alt-names` and `cert-manager.io/ip-sans` annotations on Ingress-like resources to set DNS and IP SANs on generated Certificates. [Annotation support](https://github.com/cert-manager/cert-manager/pull/8927)

### DNS names on Certificates for shared Gateway Secrets

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

In v1.21.2, Gateway and ListenerSet listeners that share a Secret produce deduplicated `dnsNames` on the generated Certificate. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)
