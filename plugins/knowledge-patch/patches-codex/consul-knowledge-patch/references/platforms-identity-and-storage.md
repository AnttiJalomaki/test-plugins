# Platforms, Identity, and Storage

## Kubernetes, OpenShift, and container images

### OpenShift compatibility (`1.21.0`)

Consul 1.21 supports OpenShift Container Platform 4.16, 4.17, and 4.18.

### Kubernetes Pod Security Admission (`1.21.0`)

Consul on Kubernetes supports Pod Security Admission policies configured per namespace.

### Kubernetes API Gateway scaling (`2.0.0`)

Enterprise API Gateways on Kubernetes can scale past the previous limit of eight replicas. Set annotations on the Gateway resource to enable horizontal pod autoscaling.

### OpenShift gateway resource migration (`2.0.0`)

For OpenShift 4.19 and later, migrate existing Consul API Gateway resources that use the Kubernetes Gateway API `v1alpha` types to the new types in the `consul.hashicorp.com` API group.

### UBI container base image (`2.0.0-update-2`)

The UBI-based Consul container image uses UBI 9.8.

### curl in the Alpine container image (`2.0.0-update-2`)

The Alpine-based Consul container image includes `curl` 8.20.0 or later from Alpine Edge.

## Snapshot storage

### Google Cloud Storage snapshots (`1.21.0`)

On Kubernetes, the Consul Enterprise snapshot agent sidecar can store backups in Google Cloud Storage.

### Azure Managed Identity for snapshots (`1.22.0`)

The Consul Enterprise snapshot agent can authenticate to Azure Blob Storage using Azure Managed Identity, allowing backups without static storage credentials in its configuration.

## OIDC, JWT, and workload OAuth

### OIDC client assertions and PKCE (`1.22.0`)

The OIDC flow enables Proof Key for Code Exchange (PKCE) by default. For Consul UI single sign-on, the OIDC auth method can authenticate the client with a JWT assertion in place of a client secret.

### TLS SNI for remote JWKS (`1.21.0-update-2`)

Consul supports TLS Server Name Indication (SNI) when fetching a remote `JSONWebKeySet` over HTTPS. This lets the JWKS endpoint select its TLS certificate based on the requested hostname.

### Auth method token names from mapped claims (`2.0.1`)

OIDC and JWT auth methods can use mapped claim values in `TokenNameFormat` to name the ACL tokens they issue.

### OIDC identity-provider logout (`2026-10-hashicorp-consul-release-notes`)

For tokens from an `oidc` auth method, Consul uses the provider's discovery `end_session_endpoint` or an explicitly configured `OIDCLogoutURL` to end the identity-provider session. The UI opens that URL on logout, and `consul logout` prints it or opens it with `consul logout -open-browser` or `CONSUL_LOGOUT_OPEN_BROWSER=true`.

### Enterprise workload OAuth (`2026-10-hashicorp-consul-release-notes`)

Configure a Security Verify OIDC ACL auth method with `EnableServiceDCR = true` to dynamically register `ai-agent` and `mcp-server` OAuth clients using `private_key_jwt`. Consul manages key rotation and JWKS publication, delivers credentials to `ai-agent` sidecars through SDS, and applies outbound on-behalf-of token exchange to upstreams with either of those roles.

## ACL permissions for mesh configuration and certificates

### ACL requirements for Envoy extensions and overrides (`2026-09-hashicorp-consul-release-notes`)

Writing a `service-defaults` entry with `builtin/lua` or `builtin/wasm` Envoy extensions, or with `envoy_listener_json` or `envoy_cluster_json` in `UpstreamConfig` defaults or overrides, now requires `mesh:write` in addition to `service:write`. Registering a `connect-proxy` sidecar requires the same permissions when any of these keys appear in `Proxy.Config` or `Proxy.Upstreams[*].Config`, with case-insensitive matching.

- `envoy_bootstrap_json_tpl`, `envoy_extra_static_listeners_json`, `envoy_public_listener_json`, `envoy_listener_json`
- `envoy_cluster_json`, `envoy_local_cluster_json`, `envoy_extra_static_clusters_json`
- `envoy_extra_stats_sinks_json`, `envoy_tracing_json`, `envoy_stats_config_json`, `envoy_listener_tracing_json`

### Enterprise ACL checks for Envoy override key aliases (`2026-10-hashicorp-consul-release-notes`)

The existing `mesh:write` requirement covers Go field-name spellings such as `EnvoyListenerJSON` and Unicode case-folded spellings of override keys in proxy and per-upstream configuration.

### Enterprise Connect leaf certificate ACL (`2026-10-hashicorp-consul-release-notes`)

`GET /v1/agent/connect/ca/leaf/:service` requires a token with `service:write` on the requested service for every request, including cache hits. Requests without that permission receive HTTP 403.

## Certificate authorities, TLS curves, and identity matching

### Workload Identity Manager CA provider (`2.0.0`)

Consul Enterprise can use Workload Identity Manager to sign service mesh TLS certificates. Select the Connect CA provider with this agent configuration.

```hcl
connect {
  ca_provider = "pan-distributed-issuer"
}
```

### Configurable TLS curves (`2026-10-hashicorp-consul-release-notes`)

Set `ecdh_curves` in directional TLS settings of a `mesh` config entry for sidecar mTLS, and `tls_ecdh_curves` in agent TLS settings for RPC, HTTPS, and gRPC. A minimum TLS version of `TLSv1_3` automatically adds the hybrid `X25519MLKEM768` curve.

### Literal SPIFFE identity matching (`2026-09-hashicorp-consul-release-notes`)

Envoy RBAC SPIFFE match patterns now treat regex metacharacters in service names, namespaces, partitions, and trust domains as literal characters.
