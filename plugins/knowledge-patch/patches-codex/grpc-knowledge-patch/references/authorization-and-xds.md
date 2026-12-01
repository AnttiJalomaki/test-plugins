# Authorization, xDS, and Telemetry

## gRPC-Go RBAC authorization

### xDS RBAC validation of restricted header names

Attribution: `go-1.83.1`.

The xDS RBAC configuration rejects `:scheme` and `grpc-`-prefixed header matchers regardless of letter case, including inside nested `Principal` and `Permission` rules.

### xDS RBAC matching of mixed-case header names

Attribution: `go-1.83.1`.

Header matchers accept mixed-case names such as `X-Role` and match the corresponding lowercase header `x-role`.

### xDS RBAC mapping of `host` to `:authority`

Attribution: `go-1.83.1`.

Header matchers for `host`, including `Host`, match the HTTP/2 `:authority` pseudo-header. The mapping also applies inside nested `Principal` and `Permission` rules.

### gRPC-Go xDS RBAC permission matchers

Attribution: `go-1.82.1`.

gRPC-Go now evaluates the `Metadata` and `RequestedServerName` permission matcher fields. Earlier versions ignored these fields in DENY rules, which could cause the rules to fail open.

### gRPC-Go xDS RBAC source IP principal

Attribution: `go-1.82.1`.

gRPC-Go accepts the deprecated `source_ip` principal field and treats it as equivalent to `direct_remote_ip`.

### Required prefix length in xDS RBAC CIDR ranges

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go rejects xDS RBAC configurations with a `CidrRange` whose `prefix_len` is unset. Set `prefix_len` explicitly, including for a zero-length prefix.

## Route headers, authority, and RPC attempts

### xDS route header substring matching

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go supports `contains_match` on xDS route header matchers to match a substring of the header value.

```yaml
headers:
  - name: x-release
    contains_match: canary
```

### Empty xDS route header match strings

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go handles empty `exact_match` strings during route matching and rejects routes with an empty `prefix_match` or `suffix_match` string.

### Case-insensitive xDS route header names

Attribution: `2026-10-grpc-grpc-go-release-notes`.

gRPC-Go xDS route header matchers now match mixed-case names such as `X-Request-ID` against their lowercase HTTP/2 header names.

### Load balancer authority on retries

Attribution: `2026-10-grpc-grpc-go-release-notes`.

gRPC-Go uses the `:authority` selected by the load-balancing policy for each RPC attempt, including retries.

### Core host-to-authority mapping

Attribution: `2026-10-grpc-grpc-release-notes`.

gRPC Core 1.85.0 introduces the `map_host_header_to_authority` experiment. Version 1.84.2 enables it, maps `host` to `:authority` during HPACK parsing, and uses a consistent authority value for xDS routing and RBAC. Version 1.85.1 updates the HPACK parser's handling of `host` and `:authority`.

Attribution: `2026-11-grpc-grpc-release-notes`.

gRPC Core 1.86.0 enables the `map_host_header_to_authority` experiment by default.

### Request payloads on xDS retries

Attribution: `2026-10-grpc-grpc-java-release-notes`.

In gRPC-Java 1.85.0, retries on regular xDS channels preserve the request payload. The raw-message interceptor runs only when enabled by the external processing flags.

### xDS external processing with an unready upstream

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java fixes a hang in unary and server-streaming RPCs that use the xDS `ext_proc` filter when the upstream is unready.

## Listener matching

### Wildcard ports in xDS server listeners

Attribution: `2026-09-grpc-grpc-release-notes`.

gRPC Core xDS servers can match a listener address that uses a wildcard port.

### Wildcard LDS listener ports

Attribution: `2026-10-grpc-grpc-java-release-notes`.

In gRPC-Java 1.85.0, a port of zero in an xDS listener's LDS socket address matches any port.

```yaml
address:
  socket_address:
    address: "0.0.0.0"
    port_value: 0
```

## Endpoint and control-plane validation

### EDS drop policy denominators

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go rejects an EDS resource if a drop policy uses an unsupported denominator.

### EDS updates with no usable endpoints

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java fails the CDS cluster if its Endpoint Discovery Service (EDS) update contains no usable endpoints.

### Duplicate EDS endpoint addresses

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java rejects EDS updates containing duplicate endpoint addresses.

### xDS control-plane resource validation

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java processes an xDS resource update only if it arrives on an Aggregated Discovery Service (ADS) stream from the control plane responsible for the resource.

### xDS resource source validation

Attribution: `2026-11-grpc-grpc-release-notes`.

gRPC Core 1.86.0 checks that each xDS resource update comes from the control-plane server responsible for that resource.

## Endpoint discovery and channel recovery

### LEDS list collections

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java supports Locality Endpoint Discovery Service (LEDS) list collections under gRFC A95. An xDS control plane can use a collection to supply endpoints for a locality.

### Channel recovery after xDS resource deletion

Attribution: `2026-10-grpc-grpc-java-release-notes`.

In gRPC-Java 1.85.0, when deletion of an xDS resource puts a channel into `IDLE`, a new RPC can wake the channel after the control plane restores the resource.

## Load balancing and connection scaling

### Custom backend metrics in weighted round robin

Attribution: `2026-09-grpc-grpc-release-notes`.

gRPC Core removes the environment variable opt-in for custom backend metrics in its weighted round robin load-balancing policy.

### Subchannel connection scaling in service config

Attribution: `2026-09-grpc-grpc-release-notes`.

gRPC Core now enables the service config fields for subchannel connection scaling.

### Addressless endpoints in random subsetting

Attribution: `2026-09-grpc-grpc-go-release-notes`.

The gRPC-Go `randomsubsetting` policy skips endpoints with no addresses when selecting a subset.

### Pick First Leaf by default

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java now uses Pick First Leaf for `pick_first`. It implements the pick-first improvements in gRFC A62 and the dual-stack Happy Eyeballs behavior in gRFC A61.

### Route Lookup Service stale headers

Attribution: `2026-09-grpc-grpc-java-release-notes`.

gRPC-Java's Route Lookup Service client caches `header_data` from each `RouteLookupResponse`. When refreshing a stale cache entry, it sends that value as `stale_header_data` in the `RouteLookupRequest`.

## Metrics, tracing, and diagnostics

### ORCA metrics in xDS load reports

Attribution: `java-1.83.0`.

gRPC-Java enables ORCA-to-LRS propagation by default. The xDS configuration selects which fields from ORCA backend metric reports appear in LRS load reports, as specified by gRFC A85.

### Backend service labels for xDS aggregate clusters

Attribution: `java-1.83.0`.

For xDS aggregate clusters, the backend service label on gRPC-Java metrics now identifies the leaf cluster.

### RPC attempt delay metrics and tracing

Attribution: `2026-09-grpc-grpc-java-release-notes`.

gRPC-Java's OpenTelemetry plugin records `grpc.client.attempt.delay.duration` and emits `Attempt Delay` child spans for RPC attempts delayed during load balancing, including with `pick_first`, `round_robin`, RLS, and xDS. Custom policies can report a delay type and reason with `LoadBalancer.PickResult.withNoResult(delayType, delayReason)`, and `ClientStreamTracer` exposes delay callbacks.

### A94 subchannel metrics

Attribution: `2026-09-grpc-grpc-release-notes`.

gRPC Core exposes the subchannel metrics specified by gRFC A94.

### OpenTelemetry subchannel metrics

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go 1.84.0 removes the `grpc.lb.pick_first.*` metrics and replaces them with the `grpc.subchannel.*` instruments specified by gRFC A94.

### Effective authority in client stats

Attribution: `2026-10-grpc-grpc-go-release-notes`.

In gRPC-Go 1.85.0, client `stats.OutHeader` events expose the effective authority sent in the HTTP/2 `:authority` pseudo-header.

### Client cancellations in Channelz

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java counts server calls canceled by the client as failed calls in Channelz.
