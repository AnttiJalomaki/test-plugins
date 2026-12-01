# Security, identity, and certificates

## Authorization policies and ambient identity

### Multiple STRICT mTLS ports in ambient mode

(1.25.0) Ambient mode now enforces each `STRICT` entry in `PeerAuthentication.spec.portLevelMtls` when a policy specifies multiple such ports.

### Port-level STRICT mTLS in ambient mode

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, ambient mode enforces port-level `PeerAuthentication` `STRICT` when the workload mode is `PERMISSIVE` or `DISABLE` under a mesh-wide `STRICT` policy.

### AuthorizationPolicy dry-run in ztunnel

(1.29.0) Ztunnel now supports experimental dry-run evaluation of `AuthorizationPolicy` resources. The feature is disabled by default.

### AuthorizationPolicy for HTTPRoute

(2026-11-istio-release-notes) In 1.32.0, experimental `AuthorizationPolicy.spec.targetRefs` support for Gateway API `HTTPRoute` applies `ALLOW` and `DENY` rules only to traffic matched by that route. Analyzer warning `IST0178` flags an `EnvoyFilter` that inserts an HTTP filter alongside a route-targeted authorization policy.

```yaml
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    name: web
  action: DENY
  rules:
  - to:
    - operation:
        methods: [POST]
```

### Multiple CUSTOM authorization providers

(1.30.0) A workload can now use multiple `CUSTOM` authorization providers. Use path matches in the corresponding `AuthorizationPolicy` rules to select different providers for different API paths.

### AuthorizationPolicy identity matching

(1.30.0) `AuthorizationPolicy` now treats regex metacharacters in service-account names, namespaces, and principal suffixes as literal characters.

### Case-insensitive host authorization conditions

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, `AuthorizationPolicy` conditions on `request.headers[:authority]` and `request.headers[host]` match case-insensitively, like `hosts` matches.

### Source IP authorization for HBONE

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, `AuthorizationPolicy` `ipBlocks`, `notIpBlocks`, and `source.ip` use the direct downstream client IP on ambient waypoints and on sidecars receiving HBONE traffic.

### Empty ambient authorization rule entries

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, ambient `AuthorizationPolicy` handles an admitted empty `to` or `from` entry as an empty `operation` or `source`, respectively, matching sidecar behavior.

### Ambient client certificate forwarding

(1.30.0) Set this annotation on a waypoint `Gateway` or its `GatewayClass`. The waypoint replaces any incoming `X-Forwarded-Client-Cert` with an entry derived from the source workload’s SPIFFE identity supplied by ztunnel.

```yaml
metadata:
  annotations:
    ambient.istio.io/xfcc-include-client-identity: "true"
```

### Multicluster SDS cluster identity

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, Istiod requires a proxy's node metadata `CLUSTER_ID` to match the cluster used to validate its token for access to `kubernetes://` secrets over SDS.

### ServiceEntry address validation

(2026-10-istio-release-notes) In 1.29.9, 1.30.6, and 1.31.2, validation warns about catch-all `ServiceEntry` addresses (`0.0.0.0` or `::`), unspecified CIDR networks, and CIDR prefixes shorter than `/8`. To keep `resolution: NONE` entries from opening unintended egress, use a narrower CIDR and namespace-local `exportTo: ["."]`, and enforce egress with an egress gateway and a NetworkPolicy.

## JWT rules and remote JWKS retrieval

### JWTs without an issuer

(1.27.0) A `RequestAuthentication` JWT rule can omit `issuer` when it specifies `jwksUri`, allowing validation of tokens without an `iss` claim.

```yaml
spec:
  jwtRules:
  - jwksUri: https://id.example.com/jwks.json
```

### Custom space-delimited JWT claims

(1.28.0) Set `RequestAuthentication.spec.jwtRules[].spaceDelimitedClaims` to parse additional JWT claims as space-separated values. Istio continues to treat `scope` and `permission` this way by default.

### Required JWT rules

(2026-11-istio-release-notes) In 1.32.0, set `presence: REQUIRED` on a `RequestAuthentication` JWT rule to reject requests missing that rule's token even if they satisfy another JWT rule.

```yaml
spec:
  jwtRules:
  - issuer: https://issuer.example.com
    presence: REQUIRED
```

### JWKS URI CIDR blocking

(1.29.0) Istio can block CIDRs for remote JWKS fetches. If any address resolved for a JWKS URI matches a blocked CIDR, Istio skips the fetch and rejects JWTs that would be validated with those keys.

### JWKS CIDR blocking and analysis

(1.30.0) `BLOCKED_CIDRS_IN_JWKS_URIS` now applies to HTTP redirects and issuer discovery. `istioctl analyze` reports `IST0175` when `RequestAuthentication` resources exist and the setting is absent on Istiod.

### JWKS destination defaults and response validation

(2026-09-istio-release-notes) In 1.31.1, Istiod blocks link-local and known cloud metadata addresses by default when dialing a `RequestAuthentication` `jwksUri` and rejects responses that are invalid JWKS documents. To block private or loopback ranges as well, set `BLOCKED_CIDRS_IN_JWKS_URIS` on Istiod.

### JWKS validation on background refresh

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, Istiod validates the shape of the JWKS document on periodic refresh before updating the cache.

### HTTP/2 for JWKS fetches

(2026-09-istio-release-notes) Istiod can negotiate HTTP/2 for JWKS fetches in 1.29.8, 1.30.5, and 1.31.1. This restores fetches through HTTP CONNECT proxies where HTTP/1.1 fails.

## Gateway and downstream TLS

### Multiple gateway server certificates

(1.27.0) Both Istio and Kubernetes Gateway API `Gateway` resources can now serve multiple TLS server certificates.

### Gateway TLS cipher suites

(1.29.0) Set `gateway.istio.io/tls-cipher-suites` on a `Gateway` to specify a comma-separated cipher list, for example `gateway.istio.io/tls-cipher-suites: "ECDHE-RSA-AES128-GCM-SHA256,ECDHE-RSA-AES256-GCM-SHA384"`.

### Gateway ALPN and ECDH options

(2026-11-istio-release-notes) In 1.32.0, TLS-terminating gateways can override advertised ALPN protocols with `alpnProtocols` and select ECDH curves with `ecdhCurves`.

### ConfigMap CAs for DestinationRule TLS

(1.26.0) A `DestinationRule` using TLS `mode: SIMPLE` can reference a `ConfigMap` to supply the CA certificate in addition to the existing `Secret` option.

### Separate Gateway CA credentials

(1.28.0) For an Istio `Gateway` using mutual TLS, set `spec.servers[].tls.caCertCredentialName` to the Secret or ConfigMap holding the CA certificates used to verify clients.

### External SDS for gateway TLS

(1.27.0) Gateway TLS configuration now supports external Secret Discovery Service (SDS) providers for certificate management.

### ReferenceGrant with gateway mutual TLS

(1.26.0) `ReferenceGrant` now works for references from a Gateway listener with mutual TLS enabled.

### Cross-namespace Gateway TLS references

(2026-09-istio-release-notes) In 1.31.1, a Gateway listener reports `ResolvedRefs=False` with reason `RefNotPermitted` for a cross-namespace TLS `certificateRef` or `caCertificateRef` without a matching `ReferenceGrant`.

### Gateway API client certificate validation

(1.28.0) Gateway API Gateways now support `FrontendTLSValidation` (GEP-91) to verify client certificates for ingress mutual TLS.

### Client certificate validation in agentgateway

(2026-11-istio-release-notes) In 1.32.0, agentgateway honors Gateway API frontend client certificate validation for ingress mTLS.

### Minimum downstream TLS version

(1.30.0) `meshConfig.tlsDefaults.minProtocolVersion` now applies correctly to downstream proxy TLS. For Istiod’s own server and webhook, set `pilot-discovery --tls-min-version=1.3` to raise the minimum from the default `1.2`.

### Post-quantum compliance policy

(1.27.0) The post-quantum option for `COMPLIANCE_POLICY` enforces TLS 1.3, `TLS_AES_128_GCM_SHA256` and `TLS_AES_256_GCM_SHA384`, and the `X25519MLKEM768` key exchange. It covers Envoy–ztunnel mTLS, Envoy downstream and upstream TLS, and the Istio xDS server. Enable the policy in both Pilot and ztunnel containers for ambient mode.

### mTLS with telemetry labels disabled

(1.27.0) Setting `PILOT_ENABLE_TELEMETRY_LABEL=false` or `PILOT_ENDPOINT_TELEMETRY_LABEL=false` now preserves the configured mTLS behavior.

### Proxyless gRPC TLS version compatibility

(1.29.0) The gRPC xDS listener now sends both TLS certificate provider fields, allowing deployments to mix clients older than gRPC 1.66 with clients on 1.66 or newer.

## CA bundles, certificate issuance, and revocation

### Experimental ClusterTrustBundle APIs

(1.26.0) Enable the Kubernetes feature gates for the experimental `v1alpha1` `ClusterTrustBundle` API, then use `istioctl install --set values.pilot.env.ENABLE_CLUSTER_TRUST_BUNDLE_API=true` to enable Istio support.

(1.27.0) Istio's opt-in `ClusterTrustBundle` support now uses `certificates.k8s.io/v1beta1` on Kubernetes 1.33 and later, replacing the `v1alpha1` API used in 1.26.

### File-based certificates with SPIRE

(1.26.0) File-based certificate references in resources such as `DestinationRule` and `Gateway` now work when SPIRE is the CA.

### Root CA ConfigMap name

(1.27.0) Set `values.global.trustBundleName` to name the ConfigMap Istiod uses to distribute its root CA. Distinct names allow multiple control planes to distribute root CAs in overlapping namespaces.

### Malformed root certificates

(1.28.0) Istio now skips malformed certificates in a root CA bundle and retains the valid certificates.

### Incomplete plugged-in CA bundles

(1.27.0) Istiod now returns an error when the `cacerts` bundle lacks required CA files, replacing the previous fallback to a self-signed CA.

### Expired self-signed Istiod CA at startup

(2026-10-istio-release-notes) In 1.30.7 and 1.31.3, Istiod automatically renews an expired self-signed CA certificate in `istio-ca-secret` at startup using the existing private key. This allows Istiod to start after being scaled to zero past the certificate's expiration.

### Disable the self-signed Istiod CA

(2026-11-istio-release-notes) In 1.32.0, set `PILOT_DISABLE_SELF_SIGNED_CA=true` on Istiod to make its CA startup fail if it would otherwise generate or reuse a self-signed root.

### Kubernetes CSR workload certificate lifetime cap

(2026-10-istio-release-notes) In 1.29.9, 1.30.6, and 1.31.2, `MAX_RA_WORKLOAD_CERT_TTL` caps client-requested `ValidityDuration` on the experimental `EXTERNAL_CA=ISTIOD_RA_KUBERNETES_API` path at `48h` by default, down from the `MAX_WORKLOAD_CERT_TTL` default of `90d`. Raise `MAX_RA_WORKLOAD_CERT_TTL` on Istiod if your deployment needs longer certificates on this path.

### Revocation lists for plugged-in CAs

(1.27.0) Supply a `ca-crl.pem` file with a plugged-in CA. Istio watches the file and distributes the certificate revocation list across namespaces so proxies can reject revoked certificates.

### Certificate revocation in ztunnel

(1.29.0) Ztunnel now enforces the certificate revocation list supplied as `ca-crl.pem` with a plugged-in CA.

### CRL distribution ConfigMap name

(1.29.0) Set `values.pilot.crlConfigMapName` to give each control plane a distinct CRL distribution ConfigMap name when their managed namespaces overlap.

### Trust changes for CVE-2026-111943

(2026-10-istio-release-notes) In 1.30.7 and 1.31.3, the Ubuntu-based and distroless image CA bundles drop `emSign ECC Root CA - G3`. Istiod, `istioctl`, `pilot-agent`, and ztunnel reject chains containing the affected intermediate keys.

### Remote trust-domain updates

(1.29.0) Istiod now watches the remote clusters' `meshConfig` and updates their trust domains for certificate SAN matching.

### Symlink-backed secrets

(1.29.0) The Istio node agent now watches secrets exposed through symlinks, allowing it to pick up updates to symlink-backed secret files.

## Control-plane access and validated input

### Debug endpoint authorization and plaintext clients

(1.29.0) On Istiod's port 15014, callers from non-system namespaces can access only `config_dump`, `ndsz`, and `edsz` for proxies in their own namespace. Set `ENABLE_DEBUG_ENDPOINT_AUTH=false` to disable these checks.

(1.30.0) With `ENABLE_DEBUG_ENDPOINT_AUTH=true`, set `DEBUG_ENDPOINT_AUTH_ALLOWED_NAMESPACES` to a comma-separated list of namespaces to authorize alongside the system namespace. The authentication requirement now also applies to the xDS `syncz` and `config_dump` endpoints on port `15010`, which enforce same-namespace access for non-system callers.

(upgrade-1.30) On port `15010`, the debug authentication change affects `istioctl` commands using `--plaintext` and custom plaintext xDS tooling. To restore their previous access, set `ENABLE_DEBUG_ENDPOINT_AUTH=false` on Istiod.

### Exact proxy IDs for Istiod debug requests

(2026-10-istio-release-notes) In 1.29.9, 1.30.6, and 1.31.2, use `proxyID=<pod>.<namespace>` or the full connection ID with `/debug/config_dump`, `/debug/edsz`, and the xDS `istio.io/debug/config_dump` type.

### Istioctl certificate verification for token-authenticated xDS

(2026-10-istio-release-notes) In 1.29.9, 1.30.6, and 1.31.2, `istioctl` verifies Istiod's certificate against the root in the `istio-ca-root-cert` ConfigMap when authenticating to xDS with a service account token, unless you pass `--insecure` or set `ISTIOCTL_INSECURE=true`. The expected name comes from `--authority` when set, otherwise from the DNS host in `--xds-address` or from `istiod.<istio-namespace>.svc` for an IP address or localhost.

### Multicluster credentials in istioctl analyze

(2026-09-istio-release-notes) In 1.29.8, 1.30.5, and 1.31.1, `istioctl analyze` applies Istiod's kubeconfig sanitization rules to multicluster Secrets in `istio-system`. Those rules strip `exec` credential plugins and unsafe local-file authentication fields before client creation.

### Annotation validation for pod templates

(1.29.0) Istio now rejects newlines and control characters in annotations it validates for pod-template rendering.
