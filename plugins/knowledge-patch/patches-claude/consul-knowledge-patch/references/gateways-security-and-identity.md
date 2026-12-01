# Gateways, Security, and Identity

## ACL requirements and request identity

### Envoy extension and override permissions

(2026-09-hashicorp-consul-release-notes) Writing a `service-defaults` entry with `builtin/lua` or `builtin/wasm` Envoy extensions, or with `envoy_listener_json` or `envoy_cluster_json` in `UpstreamConfig` defaults or overrides, now requires `mesh:write` in addition to `service:write`. Registering a `connect-proxy` sidecar requires the same permissions when any of these keys appear in `Proxy.Config` or `Proxy.Upstreams[*].Config`, with case-insensitive matching.

- `envoy_bootstrap_json_tpl`, `envoy_extra_static_listeners_json`, `envoy_public_listener_json`, `envoy_listener_json`
- `envoy_cluster_json`, `envoy_local_cluster_json`, `envoy_extra_static_clusters_json`
- `envoy_extra_stats_sinks_json`, `envoy_tracing_json`, `envoy_stats_config_json`, `envoy_listener_tracing_json`

(2026-10-hashicorp-consul-release-notes) The existing `mesh:write` requirement covers Go field-name spellings such as `EnvoyListenerJSON` and Unicode case-folded spellings of override keys in proxy and per-upstream configuration.

### Enterprise Connect leaf certificate ACL (2026-10-hashicorp-consul-release-notes)

`GET /v1/agent/connect/ca/leaf/:service` requires a token with `service:write` on the requested service for every request, including cache hits. Requests without that permission receive HTTP 403.

### Script check warnings without ACLs (1.22.0-update-2)

Consul logs a warning if local or remote script checks are enabled while ACLs are disabled.

### Literal SPIFFE identity matching (2026-09-hashicorp-consul-release-notes)

Envoy RBAC SPIFFE match patterns now treat regex metacharacters in service names, namespaces, partitions, and trust domains as literal characters.

### Inbound client certificate header stripping (2.0.1)

Consul Connect strips `x-forwarded-client-cert` from inbound HTTP requests before forwarding them to local service instances.

### Client certificate header on inbound gRPC (2.0.3)

Connect sidecar proxies now add the `X-Forwarded-Client-Cert` header to inbound gRPC requests they forward to the local service.

### API Gateway intentions across clusters (2026-10-hashicorp-consul-release-notes)

Downstream service intentions accept additional fields, such as a DNS SAN, in the gateway's `x-forwarded-client-cert` certificate component on cross-cluster and peered requests.

## HTTP path normalization

### Gateway HTTP path normalization (2.0.0)

API Gateway and terminating gateway HTTP listeners now normalize request paths before applying Layer 7 intentions.

### Path normalization for custom Envoy listeners (2.0.3)

Consul normalizes inbound paths on every HTTP Connection Manager filter chain supplied through `envoy_public_listener_json` before applying Layer 7 intentions. The mesh setting `InsecureDisablePathNormalization` disables this default.

## API Gateway routing and discovery

### API Gateway upstream routing gate (2026-10-hashicorp-consul-release-notes)

After all servers in a datacenter are upgraded, enable the experimental `api-gateway-upstream-routing` gate to compose `HTTPRoute` matches with `service-router` rules, preserve resolver subsets, and use the route's HTTP protocol for discovery-chain watches. The gate defaults to disabled, and changing its effective value rebuilds existing agentless API Gateway proxy state.

### API Gateway routing across cluster peers (2.0.0-update-2)

API Gateways can route to upstream services across a cluster peering connection. Consul propagates the API Gateway's mesh gateway settings to its upstreams.

### API Gateway service subsets (2.0.0-update-2)

API Gateway resolves configured service subsets in route discovery chains, so routes can direct traffic to the intended subset of service instances.

### API Gateway routes across service boundaries (2.0.3)

HTTP API Gateway can load configurations where a backend's `service-router` routes to a different service, namespace, or partition. Such configurations could previously fail with an `inconsistent protocols` error and cause intermittent HTTP 503 responses.

### API Gateway failover on startup (2026-09-hashicorp-consul-release-notes)

A new API Gateway xDS stream can wait up to 30 seconds for discovery-chain endpoints before its first configuration push. While failover member endpoints are unavailable, the gateway uses a plain EDS cluster and restores aggregate failover automatically when they arrive.

### API Gateway HTTP/2 and gRPC (2026-10-hashicorp-consul-release-notes)

Set `Protocol = "http2"` or `Protocol = "grpc"` on an `api-gateway` listener to use HTTP/2 from the client through to the backend.

### API Gateway service DNS (2026-10-hashicorp-consul-release-notes)

Services exposed through an API Gateway resolve as `<service>.api-gateway.consul` and are listed in the gateway-services catalog mapping. After all servers upgrade, Consul automatically backfills DNS registration for existing gateways.

### API Gateway negated header matches (2026-10-hashicorp-consul-release-notes)

Set `invert = true` on an `http-route` header match to match requests where the header is absent or its value fails the configured match.

## API Gateway upstream controls and response headers

### API Gateway upstream limits (2.0.0)

Set gateway-wide upstream defaults for `MaxConnections`, `MaxPendingRequests`, and `MaxConcurrentRequests`. Individual route services can override these limits.

### API Gateway passive health checks (2026-10-hashicorp-consul-release-notes)

Set `PassiveHealthCheck` in the gateway's default upstream limits or a route's per-service limit override to configure Envoy outlier detection for the corresponding backends.

### API Gateway Server response header (2.0.3)

For API Gateway HTTP listeners, set `envoy_server_header_name` in `ProxyDefaults.spec.config` to customize the `Server` header value. Set `envoy_suppress_envoy_headers` to `true` to remove the header. Suppression takes precedence if both keys are set.

```yaml
spec:
  config:
    envoy_server_header_name: edge
```

## Gateway certificates and TLS configuration

### SDS certificates for API Gateway (2.0.0)

Configure a default TLS certificate via Secret Discovery Service (SDS) on an API Gateway listener and use HTTP or TCP route service TLS settings to override it. An override inherits the listener's SDS cluster if it omits one, and Consul rejects conflicting override mappings.

### API Gateway Connect TLS termination (2026-10-hashicorp-consul-release-notes)

Set `TLS { Enabled = true }` on an `api-gateway` config entry to use the gateway's Connect leaf certificate for downstream TLS, with DNS SANs for the gateway service names. Explicit certificates take precedence for matching SNI names.

### Terminating gateway certificate rotation (2.0.0)

Terminating gateways now use SDS for upstream TLS certificates, which lets the gateway pick up certificate updates without a restart.

### Envoy TLS configuration without a CA bundle (1.22.0-update-2)

For Envoy 1.35 and later, Consul configures the TLS transport socket only when a CA bundle is present. Omitting the socket avoids startup failures when the bundle is missing.

### Configurable TLS curves (2026-10-hashicorp-consul-release-notes)

Set `ecdh_curves` in directional TLS settings of a `mesh` config entry for sidecar mTLS, and `tls_ecdh_curves` in agent TLS settings for RPC, HTTPS, and gRPC. A minimum TLS version of `TLSv1_3` automatically adds the hybrid `X25519MLKEM768` curve.

### Workload Identity Manager CA provider (2.0.0)

Consul Enterprise can use Workload Identity Manager to sign service mesh TLS certificates. Select the Connect CA provider with this agent configuration.

```hcl
connect {
  ca_provider = "pan-distributed-issuer"
}
```

## OIDC, JWT, and remote keys

### OIDC client assertions and PKCE (1.22.0)

The OIDC flow enables Proof Key for Code Exchange (PKCE) by default. For Consul UI single sign-on, the OIDC auth method can authenticate the client with a JWT assertion in place of a client secret.

### Auth method token names from mapped claims (2.0.1)

OIDC and JWT auth methods can use mapped claim values in `TokenNameFormat` to name the ACL tokens they issue.

### OIDC identity-provider logout (2026-10-hashicorp-consul-release-notes)

For tokens from an `oidc` auth method, Consul uses the provider's discovery `end_session_endpoint` or an explicitly configured `OIDCLogoutURL` to end the identity-provider session. The UI opens that URL on logout, and `consul logout` prints it or opens it with `consul logout -open-browser` or `CONSUL_LOGOUT_OPEN_BROWSER=true`.

### TLS SNI for remote JWKS (1.21.0-update-2)

Consul supports TLS Server Name Indication (SNI) when fetching a remote `JSONWebKeySet` over HTTPS. This lets the JWKS endpoint select its TLS certificate based on the requested hostname.

## Enterprise AI services, inference, and workload credentials

### Enterprise AI service registration (2026-10-hashicorp-consul-release-notes)

In a service definition, use `ai { role = "inference-model" }` to mark a model service, or use `mcp-server` or `ai-agent` for the other roles. The `ai` block carries role-specific settings and is accepted in agent configuration files and HTTP registrations.

### Enterprise inference gateway (2026-10-hashicorp-consul-release-notes)

Register the `inference-gateway` service kind, configure its `inference-gateway` entry, and launch the proxy and policy processor with `consul connect envoy -gateway=inference`. Use `-ext-proc-socket-dir` to override `/var/run/consul`, and allow the gateway to reach mesh-accessible `inference-model` services through intentions so it can select models by capability and fail over by priority.

### Enterprise external inference models (2026-10-hashicorp-consul-release-notes)

Opt external models into terminating-gateway egress so the inference gateway can use per-model mTLS and balance across healthy terminating gateways. A capability route returns HTTP 503 if its pool includes an external model and contains duplicate rendered endpoint addresses or model weights that cannot be represented exactly.

### Enterprise workload OAuth (2026-10-hashicorp-consul-release-notes)

Configure a Security Verify OIDC ACL auth method with `EnableServiceDCR = true` to dynamically register `ai-agent` and `mcp-server` OAuth clients using `private_key_jwt`. Consul manages key rotation and JWKS publication, delivers credentials to `ai-agent` sidecars through SDS, and applies outbound on-behalf-of token exchange to upstreams with either of those roles.

### Enterprise terminating gateway credential injection (2026-10-hashicorp-consul-release-notes)

Use the terminating gateway's `CredentialInjection` block to configure the local processor's Unix socket and message timeout, and set `Mode = "inject"` and `BindingID` in a linked service's `Credential` block. The processor injects the bound Vault credential into the upstream request at egress.

### Enterprise external processor sockets (2026-10-hashicorp-consul-release-notes)

Set `Target.Path` in the `builtin/ext-proc` Envoy extension to target a processor on a Unix domain socket.
