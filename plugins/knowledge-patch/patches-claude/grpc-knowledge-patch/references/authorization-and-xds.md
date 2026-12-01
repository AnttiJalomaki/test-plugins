# Authorization, xDS, and Telemetry

## Go RBAC configuration

### xDS RBAC validation of restricted header names

_(go-1.83.1)_

The xDS RBAC configuration rejects `:scheme` and `grpc-`-prefixed header matchers regardless of letter case, including inside nested `Principal` and `Permission` rules.

### xDS RBAC matching of mixed-case header names

_(go-1.83.1)_

Header matchers accept mixed-case names such as `X-Role` and match the corresponding lowercase header `x-role`.

### xDS RBAC mapping of `host` to `:authority`

_(go-1.83.1)_

Header matchers for `host`, including `Host`, match the HTTP/2 `:authority` pseudo-header. The mapping also applies inside nested `Principal` and `Permission` rules.

### gRPC-Go xDS RBAC permission matchers

_(go-1.82.1)_

gRPC-Go now evaluates the `Metadata` and `RequestedServerName` permission matcher fields. Earlier versions ignored these fields in DENY rules, which could cause the rules to fail open.

### gRPC-Go xDS RBAC source IP principal

_(go-1.82.1)_

gRPC-Go accepts the deprecated `source_ip` principal field and treats it as equivalent to `direct_remote_ip`.

### Required prefix length in xDS RBAC CIDR ranges

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go rejects xDS RBAC configurations with a `CidrRange` whose `prefix_len` is unset. Set `prefix_len` explicitly, including for a zero-length prefix.

## Route headers, authority, and listener matching

### xDS route header substring matching

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go supports `contains_match` on xDS route header matchers to match a substring of the header value.

```yaml
headers:
  - name: x-release
    contains_match: canary
```

### Empty xDS route header match strings

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go handles empty `exact_match` strings during route matching and rejects routes with an empty `prefix_match` or `suffix_match` string.

### Case-insensitive xDS route header names

_(2026-10-grpc-grpc-go-release-notes)_

gRPC-Go xDS route header matchers now match mixed-case names such as `X-Request-ID` against their lowercase HTTP/2 header names.

### Core host-to-authority mapping

_(2026-10-grpc-grpc-release-notes)_

gRPC Core 1.85.0 introduces the `map_host_header_to_authority` experiment. Version 1.84.2 enables it, maps `host` to `:authority` during HPACK parsing, and uses a consistent authority value for xDS routing and RBAC. Version 1.85.1 updates the HPACK parser's handling of `host` and `:authority`.

_(2026-11-grpc-grpc-release-notes)_

gRPC Core 1.86.0 enables the `map_host_header_to_authority` experiment by default.

### Wildcard ports in xDS server listeners

_(2026-09-grpc-grpc-release-notes)_

gRPC Core xDS servers can match a listener address that uses a wildcard port.

### Wildcard LDS listener ports

_(2026-10-grpc-grpc-java-release-notes)_

In gRPC-Java 1.85.0, a port of zero in an xDS listener's LDS socket address matches any port.

```yaml
address:
  socket_address:
    address: "0.0.0.0"
    port_value: 0
```

## Resource validation, discovery, and recovery

### EDS drop policy denominators

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go rejects an EDS resource if a drop policy uses an unsupported denominator.

### EDS updates with no usable endpoints

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java fails the CDS cluster if its Endpoint Discovery Service (EDS) update contains no usable endpoints.

### Duplicate EDS endpoint addresses

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java rejects EDS updates containing duplicate endpoint addresses.

### xDS control-plane resource validation

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java processes an xDS resource update only if it arrives on an Aggregated Discovery Service (ADS) stream from the control plane responsible for the resource.

### xDS resource source validation

_(2026-11-grpc-grpc-release-notes)_

gRPC Core 1.86.0 checks that each xDS resource update comes from the control-plane server responsible for that resource.

### Channel recovery after xDS resource deletion

_(2026-10-grpc-grpc-java-release-notes)_

In gRPC-Java 1.85.0, when deletion of an xDS resource puts a channel into `IDLE`, a new RPC can wake the channel after the control plane restores the resource.

### LEDS list collections

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java supports Locality Endpoint Discovery Service (LEDS) list collections under gRFC A95. An xDS control plane can use a collection to supply endpoints for a locality.

## Load balancing, retries, and external processing

### Addressless endpoints in random subsetting

_(2026-09-grpc-grpc-go-release-notes)_

The gRPC-Go `randomsubsetting` policy skips endpoints with no addresses when selecting a subset.

### Custom backend metrics in weighted round robin

_(2026-09-grpc-grpc-release-notes)_

gRPC Core removes the environment variable opt-in for custom backend metrics in its weighted round robin load-balancing policy.

### Subchannel connection scaling in service config

_(2026-09-grpc-grpc-release-notes)_

gRPC Core now enables the service config fields for subchannel connection scaling.

### Route Lookup Service stale headers

_(2026-09-grpc-grpc-java-release-notes)_

gRPC-Java's Route Lookup Service client caches `header_data` from each `RouteLookupResponse`. When refreshing a stale cache entry, it sends that value as `stale_header_data` in the `RouteLookupRequest`.

### Request payloads on xDS retries

_(2026-10-grpc-grpc-java-release-notes)_

In gRPC-Java 1.85.0, retries on regular xDS channels preserve the request payload. The raw-message interceptor runs only when enabled by the external processing flags.

### Load balancer authority on retries

_(2026-10-grpc-grpc-go-release-notes)_

gRPC-Go uses the `:authority` selected by the load-balancing policy for each RPC attempt, including retries.

### xDS external processing with an unready upstream

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java fixes a hang in unary and server-streaming RPCs that use the xDS `ext_proc` filter when the upstream is unready.

## Metrics and tracing

### ORCA metrics in xDS load reports

_(java-1.83.0)_

gRPC-Java enables ORCA-to-LRS propagation by default. The xDS configuration selects which fields from ORCA backend metric reports appear in LRS load reports, as specified by gRFC A85.

### Backend service labels for xDS aggregate clusters

_(java-1.83.0)_

For xDS aggregate clusters, the backend service label on gRPC-Java metrics now identifies the leaf cluster.

### RPC attempt delay metrics and tracing

_(2026-09-grpc-grpc-java-release-notes)_

gRPC-Java's OpenTelemetry plugin records `grpc.client.attempt.delay.duration` and emits `Attempt Delay` child spans for RPC attempts delayed during load balancing, including with `pick_first`, `round_robin`, RLS, and xDS. Custom policies can report a delay type and reason with `LoadBalancer.PickResult.withNoResult(delayType, delayReason)`, and `ClientStreamTracer` exposes delay callbacks.

### A94 subchannel metrics

_(2026-09-grpc-grpc-release-notes)_

gRPC Core exposes the subchannel metrics specified by gRFC A94.

### OpenTelemetry subchannel metrics

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go 1.84.0 removes the `grpc.lb.pick_first.*` metrics and replaces them with the `grpc.subchannel.*` instruments specified by gRFC A94.

### Effective authority in client stats

_(2026-10-grpc-grpc-go-release-notes)_

In gRPC-Go 1.85.0, client `stats.OutHeader` events expose the effective authority sent in the HTTP/2 `:authority` pseudo-header.

### Client cancellations in Channelz

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java counts server calls canceled by the client as failed calls in Channelz.
