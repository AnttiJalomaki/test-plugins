# Service Mesh and Gateways

## Named ports and discovery chains

### Named-port service mesh routing (`2.0.0`)

In Enterprise, sidecar proxies advertise the local service's named ports with `proxy.local_service_ports`, and upstreams select one with `proxy.upstreams[].destination_port`. Applications in direct mode dial `localhost:<bind-port>`, while transparent proxy mode can dial `<port-name>.<service>.virtual.consul`, for example `grpc.payments.virtual.consul`.

### Enterprise discovery chains for named ports (`2026-09-hashicorp-consul-release-notes`)

When a multiport service has a `service-router`, `service-splitter`, or `service-resolver`, upstreams targeting the default port or omitting the port follow the configured discovery chain. Upstreams that select another named port connect directly to that port on the root service.

### Enterprise named ports across peers (`2026-10-hashicorp-consul-release-notes`)

Upstreams can select a named port on a peered multiport service with `destination_port`.

## API Gateway routes, subsets, and failover

### API Gateway routing across cluster peers (`2.0.0-update-2`)

API Gateways can route to upstream services across a cluster peering connection. Consul propagates the API Gateway's mesh gateway settings to its upstreams.

### API Gateway service subsets (`2.0.0-update-2`)

API Gateway resolves configured service subsets in route discovery chains, so routes can direct traffic to the intended subset of service instances.

### API Gateway routes across service boundaries (`2.0.3`)

HTTP API Gateway can load configurations where a backend's `service-router` routes to a different service, namespace, or partition. Such configurations could previously fail with an `inconsistent protocols` error and cause intermittent HTTP 503 responses.

### API Gateway failover on startup (`2026-09-hashicorp-consul-release-notes`)

A new API Gateway xDS stream can wait up to 30 seconds for discovery-chain endpoints before its first configuration push. While failover member endpoints are unavailable, the gateway uses a plain EDS cluster and restores aggregate failover automatically when they arrive.

### API Gateway upstream routing gate (`2026-10-hashicorp-consul-release-notes`)

After all servers in a datacenter are upgraded, enable the experimental `api-gateway-upstream-routing` gate to compose `HTTPRoute` matches with `service-router` rules, preserve resolver subsets, and use the route's HTTP protocol for discovery-chain watches. The gate defaults to disabled, and changing its effective value rebuilds existing agentless API Gateway proxy state.

### API Gateway HTTP/2 and gRPC (`2026-10-hashicorp-consul-release-notes`)

Set `Protocol = "http2"` or `Protocol = "grpc"` on an `api-gateway` listener to use HTTP/2 from the client through to the backend.

### API Gateway negated header matches (`2026-10-hashicorp-consul-release-notes`)

Set `invert = true` on an `http-route` header match to match requests where the header is absent or its value fails the configured match.

## Gateway TLS, certificates, and upstream health

### SDS certificates for API Gateway (`2.0.0`)

Configure a default TLS certificate via Secret Discovery Service (SDS) on an API Gateway listener and use HTTP or TCP route service TLS settings to override it. An override inherits the listener's SDS cluster if it omits one, and Consul rejects conflicting override mappings.

### API Gateway Connect TLS termination (`2026-10-hashicorp-consul-release-notes`)

Set `TLS { Enabled = true }` on an `api-gateway` config entry to use the gateway's Connect leaf certificate for downstream TLS, with DNS SANs for the gateway service names. Explicit certificates take precedence for matching SNI names.

### API Gateway upstream limits (`2.0.0`)

Set gateway-wide upstream defaults for `MaxConnections`, `MaxPendingRequests`, and `MaxConcurrentRequests`. Individual route services can override these limits.

### API Gateway passive health checks (`2026-10-hashicorp-consul-release-notes`)

Set `PassiveHealthCheck` in the gateway's default upstream limits or a route's per-service limit override to configure Envoy outlier detection for the corresponding backends.

### Passive upstream health checks (`2.0.0`)

Enterprise upstream defaults can set `Consecutive5xx`, `ConsecutiveGatewayFailure`, and `EnforcingConsecutiveGatewayFailure` in `PassiveHealthCheck` to tune Envoy outlier detection for 5xx responses and gateway failures (502, 503, and 504).

### Envoy TLS configuration without a CA bundle (`1.22.0-update-2`)

For Envoy 1.35 and later, Consul configures the TLS transport socket only when a CA bundle is present. Omitting the socket avoids startup failures when the bundle is missing.

### Terminating gateway certificate rotation (`2.0.0`)

Terminating gateways now use SDS for upstream TLS certificates, which lets the gateway pick up certificate updates without a restart.

### Mesh leaf rotation without draining connections (`2026-10-hashicorp-consul-release-notes`)

Connect sidecars and terminating gateways now receive their downstream Connect leaf certificates and CA roots over SDS. Established connections stay open during leaf rotation.

## HTTP paths and forwarded headers

### Gateway HTTP path normalization (`2.0.0`)

API Gateway and terminating gateway HTTP listeners now normalize request paths before applying Layer 7 intentions.

### Path normalization for custom Envoy listeners (`2.0.3`)

Consul normalizes inbound paths on every HTTP Connection Manager filter chain supplied through `envoy_public_listener_json` before applying Layer 7 intentions. The mesh setting `InsecureDisablePathNormalization` disables this default.

### Inbound client certificate header stripping (`2.0.1`)

Consul Connect strips `x-forwarded-client-cert` from inbound HTTP requests before forwarding them to local service instances.

### Client certificate header on inbound gRPC (`2.0.3`)

Connect sidecar proxies now add the `X-Forwarded-Client-Cert` header to inbound gRPC requests they forward to the local service.

### API Gateway intentions across clusters (`2026-10-hashicorp-consul-release-notes`)

Downstream service intentions accept additional fields, such as a DNS SAN, in the gateway's `x-forwarded-client-cert` certificate component on cross-cluster and peered requests.

### API Gateway Server response header (`2.0.3`)

For API Gateway HTTP listeners, set `envoy_server_header_name` in `ProxyDefaults.spec.config` to customize the `Server` header value. Set `envoy_suppress_envoy_headers` to `true` to remove the header. Suppression takes precedence if both keys are set.

```yaml
spec:
  config:
    envoy_server_header_name: edge
```

## Intentions and remote mesh gateways

### Enterprise intention creation in admin partitions (`2026-10-hashicorp-consul-release-notes`)

`consul intention create -partition team-a` creates or replaces intentions through the config-entry API. `-meta` still uses the legacy API and fails in non-default partitions, where metadata can instead be set in the entry-level `Meta` of a `service-intentions` entry via `consul config write`.

### Default intention policy on servers (`2026-10-hashicorp-consul-release-notes`)

The intention check CLI and API, service topology, and transparent proxy upstream discovery now honor a configured `default_intention_policy` when it differs from `acl.default_policy`. This lets the check and topology reflect the mesh policy and lets transparent proxies discover upstreams allowed by that policy.

### Remote mesh gateways with DNS hostnames (`2.0.0-update-2`)

For non-peered targets on EKS, remote-mode mesh gateways can use the DNS hostname assigned by a Network Load Balancer.

## Enterprise AI services and inference routing

### Enterprise AI service registration (`2026-10-hashicorp-consul-release-notes`)

In a service definition, use `ai { role = "inference-model" }` to mark a model service, or use `mcp-server` or `ai-agent` for the other roles. The `ai` block carries role-specific settings and is accepted in agent configuration files and HTTP registrations.

### Enterprise inference gateway (`2026-10-hashicorp-consul-release-notes`)

Register the `inference-gateway` service kind, configure its `inference-gateway` entry, and launch the proxy and policy processor with `consul connect envoy -gateway=inference`. Use `-ext-proc-socket-dir` to override `/var/run/consul`, and allow the gateway to reach mesh-accessible `inference-model` services through intentions so it can select models by capability and fail over by priority.

### Enterprise external inference models (`2026-10-hashicorp-consul-release-notes`)

Opt external models into terminating-gateway egress so the inference gateway can use per-model mTLS and balance across healthy terminating gateways. A capability route returns HTTP 503 if its pool includes an external model and contains duplicate rendered endpoint addresses or model weights that cannot be represented exactly.

## Enterprise credential injection and external processors

### Enterprise terminating gateway credential injection (`2026-10-hashicorp-consul-release-notes`)

Use the terminating gateway's `CredentialInjection` block to configure the local processor's Unix socket and message timeout, and set `Mode = "inject"` and `BindingID` in a linked service's `Credential` block. The processor injects the bound Vault credential into the upstream request at egress.

### Enterprise external processor sockets (`2026-10-hashicorp-consul-release-notes`)

Set `Target.Path` in the `builtin/ext-proc` Envoy extension to target a processor on a Unix domain socket.
