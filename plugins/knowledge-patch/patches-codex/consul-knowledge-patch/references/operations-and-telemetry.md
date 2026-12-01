# Operations and Telemetry

## Request validation and API limits

### Agent API request body limit (`2.0.3`)

The following endpoints cap request bodies at 512 KiB before JSON decoding and return HTTP 413 for larger bodies. The limit applies to chunked requests and requests with a `Content-Length` header.

- `PUT /v1/agent/check/update/:id`
- `PUT /v1/agent/check/register`
- `PUT /v1/agent/service/register`
- `POST /v1/agent/connect/authorize`

### Enterprise HTTP request body limit (`2026-10-hashicorp-consul-release-notes`)

The 512 KiB default now applies across the Enterprise agent HTTP and Resource APIs, including `/v1/config` writes, chunked requests, and requests using unsupported methods. Oversized requests return HTTP 413, and `limits.http_max_request_body_size` raises the cap.

### KV key-name validation (`1.22.0`)

The KV endpoint now validates key names by default, so it can reject previously accepted keys. The `DisableKVKeyValidation` configuration setting controls whether Consul skips this check.

### KV request length validation (`1.22.0-update-2`)

The KV endpoint applies stricter validation to the HTTP `Content-Length` header.

### Enterprise chunked KV writes (`2026-10-hashicorp-consul-release-notes`)

`PUT /v1/kv/` enforces `kv_max_value_size` for chunked request bodies.

### Event request size limit (`1.22.0`)

The event endpoint now rejects requests whose `Content-Length` exceeds its limit.

### RPC header limit and read deadline (`2026-09-hashicorp-consul-release-notes`)

Consul applies `RPCMaxHeaderBytes` to RPC request headers before decoding, with a default of 512 bytes, and closes connections that exceed the header limit. The limit applies only to headers, and each request header read uses `RPCHandshakeTimeout` as its deadline.

### gRPC connection limit and handshake timeout (`2.0.3`)

External gRPC and gRPC-TLS listeners default to 100 concurrent TCP connections per source IP. Set `limits.grpc_max_conns_per_client` in the agent configuration to change the cap. The gRPC handshake timeout drops from 120 seconds to 20 seconds.

```hcl
limits {
  grpc_max_conns_per_client = 100
}
```

### Agent HTTP timeouts (`2.0.0`)

The agent raises the default `read_timeout` and `write_timeout` from 30 seconds to 15 minutes so long-polling blocking queries can complete. All four HTTP timeouts can be overridden in `http_config`, shown here with the 2.0 defaults.

```hcl
http_config {
  read_timeout        = "15m"
  write_timeout       = "15m"
  read_header_timeout = "10s"
  idle_timeout        = "120s"
}
```

### Connect endpoints honor the agent cache setting (`2.0.3`)

With `http_config { use_cache = false }`, `GET /v1/agent/connect/ca/roots` and `POST /v1/agent/connect/authorize` issue direct RPCs and skip the agent cache.

## Raft, RPC controls, and feature gates

### Disabling Raft pre-vote (`1.21.0-update-2`)

Consul 1.21.0 adds Raft pre-vote, which lets a server check whether it can win an election before starting one. To disable pre-vote, set this in the Consul server agent configuration.

```hcl
raft_prevote_disabled = true
```

### Cluster-wide RPC rate limits (`2.0.0`)

Use the Enterprise `rate-limit` config entry to set or change cluster-wide RPC limits at runtime and exempt specific RPC methods. Consul replicates the entry to all servers through Raft, so updates apply without server restarts.

### Discovering RPC method names (`2.0.0`)

`GET /v1/internal/rpc/methods` lists the RPC method names for configuring rate-limit exemptions. Use an ACL token with `operator:read`.

### Dynamic feature gates (`2026-10-hashicorp-consul-release-notes`)

On servers, `feature_gates { bootstrap = { ... } }` seeds the initial Raft policy, and `consul operator feature list`, `consul operator feature get`, and `consul operator feature set` manage gates with compare-and-set updates. `GET /v1/operator/features` and `GET /v1/operator/feature/:name` support blocking queries and require `operator:read`, and `PUT /v1/operator/feature/:name` requires `operator:write`.

## Health monitoring and script checks

### External Service Monitor deployment (`1.21.0`)

Consul External Service Monitor (ESM) can run without a colocated Consul agent. ESM connects directly to the Consul servers over a single outbound TCP connection and no longer participates in cluster gossip.

### Script check warnings without ACLs (`1.22.0-update-2`)

Consul logs a warning if local or remote script checks are enabled while ACLs are disabled.

## Usage reporting and telemetry

### Enterprise license utilization reporting (`1.22.0`)

`consul operator utilization` and the `/v1/operator/utilization` API generate Enterprise license utilization reports, which can be submitted manually from air-gapped deployments. Census metrics collection is always enabled, and export is configurable.

```sh
consul operator utilization -today-only
```

### Utilization report flags (`1.22.0-update-2`)

`consul operator utilization` also accepts `-message` and `-y`.

### Opt-in product telemetry (`2.0.0`)

Self-managed Consul Enterprise can report anonymized cluster usage telemetry. Reporting is disabled by default and requires opt-in.

### Product telemetry export cadence (`2.0.1`)

Product usage reporting preserves its export cadence across restarts and leader re-elections by scheduling the next export from the last successful export time.

### Enterprise usage metric freshness (`2.0.0`)

`GET /v1/operator/usage` uses an eventually consistent cache, so usage changes can take time to appear in the response.

### Certificate expiration telemetry (`2.0.0`)

The agent metrics endpoint (`/agent/metrics`) exposes Prometheus expiration and renewal metrics for mesh CAs, agent TLS certificates, and mesh leaf certificates, with datacenter, partition, and namespace labels. Use the agent's `telemetry` block to configure certificate monitoring and log severity thresholds, and read `NotAfter` for root and intermediate certificates from the Connect CA API.

### Raft and gossip metrics in release builds (`2026-10-hashicorp-consul-release-notes`)

Release artifacts restore Raft, Serf, and Memberlist metrics through the `hashicorpmetrics` build tag.

### Enterprise mesh usage metrics (`2026-10-hashicorp-consul-release-notes`)

`consul.usage.mesh_gateway_remote.count`, `consul.usage.mesh_gateway_local.count`, and `consul.usage.mesh_gateway_none.count` count sidecars by routing mode, with `none` including unset mode. `consul.usage.mesh_gateway_enabled` and `consul.usage.api_gateway.enabled` report whether the respective gateways are registered, and `consul.usage.mesh.service.percentage` and `consul.usage.transparent_proxy.enabled.percentage` report sidecar adoption among service instances and transparent mode adoption among sidecars, respectively.

### Enterprise auto-encrypt usage metrics (`2026-10-hashicorp-consul-release-notes`)

`consul.usage.client_auto_encrypt_enabled.count` and `consul.usage.server_auto_encrypt_enabled.count` count clients and servers with auto-encrypt enabled, and `consul.usage.auto_encrypt_enabled` indicates whether either count is nonzero. `consul.usage.client_agent_metric_included` indicates whether client-agent metrics collection is enabled.

## Audit logging and UI behavior

### Audit logging for JSON arrays (`2.0.0-update-2`)

Enterprise audit logging can process request bodies that contain a JSON array of objects.

### Enterprise audit body handling (`2026-10-hashicorp-consul-release-notes`)

Audit logging applies the request body size limit to captured bodies, checks the decoded path when excluding KV bodies, and skips `/v1/txn` bodies. `POST /v1/operator/audit-hash` returns HTTP 413 for oversized requests.

### Fully qualified domain names in the UI (`1.22.0-update-2`)

The Consul web interface can display fully qualified domain names (FQDNs).

### Consul UI content security policy (`2026-10-hashicorp-consul-release-notes`)

Consul UI HTTP responses now include a `Content-Security-Policy` header.
