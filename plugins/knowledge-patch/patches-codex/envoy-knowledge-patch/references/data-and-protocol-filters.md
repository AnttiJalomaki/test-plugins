# Data and protocol-aware filters

Batch attributions qualify the guidance below. Later changes to defaults, APIs, and runtime controls are recorded alongside the related topics. Retired controls are also collected in [Upgrade and compatibility](upgrade-and-compatibility.md).

## GeoIP and IP tags

### GeoIP ASN and ISP databases (1.34.0)

Move existing ASN database paths from `isp_db_path` to `asn_db_path`. The new `isp_db_path` points to an ISP database, and the GeoIP provider can emit the ISP name with `isp` and indicate iCloud Private Relay with `apple_private_relay`.

### GeoIP ASN lookup fallback (1.35.0)

ASN lookups use the database at `asn_db_path` when configured and fall back to the ISP database when that path is unset.

### GeoIP inputs and network filtering (1.37.0)

The network GeoIP filter writes lookup results to connection filter state and accepts a substitution-format string in `client_ip` to select the lookup address. The HTTP GeoIP filter can read the address from a custom request header through `custom_header_config`. Set `country_db_path` on the provider to use a Country database.

### GeoIP organization name (1.38.0)

Set `geo_field_keys.asn_org` to populate a header with the organization name from the MaxMind ASN database.

### File-backed IP tags (1.39.0)

The HTTP IP tagging filter accepts YAML or JSON tag definitions from a file-based `DataSource`. Configure its `watched_directory` to reload definitions when the file changes.

## Redis and Valkey commands and authentication

### Redis proxy commands (1.33.0)

The Redis proxy now accepts `KEYS`, `SELECT` and `UNWATCH`.

### Redis proxy command support (1.34.0)

The Redis proxy accepts multi-key commands in transactions. Its `custom_commands` field lets operators declare additional commands.

### Redis proxy commands (1.35.0)

The Redis proxy now accepts `SCAN`, `INFO`, and `ROLE`.

### Redis proxy commands (1.36.0)

The newly supported commands include `COPY`, `RPOPLPUSH`, `SMOVE`, `SUNION`, `SDIFF`, `SINTER`, `SINTERSTORE`, `ZUNIONSTORE`, `ZINTERSTORE`, `PFMERGE`, `GEORADIUS`, `GEORADIUSBYMEMBER`, `RENAME`, `SORT`, `SORT_RO`, `ZMSCORE`, `SDIFFSTORE`, `MSETNX`, `SUBSTR`, `ZRANGESTORE`, `ZUNION`, `ZDIFF`, `SUNIONSTORE`, `SMISMEMBER`, `HRANDFIELD`, `GEOSEARCHSTORE`, `ZDIFFSTORE`, `ZINTER`, `ZRANDMEMBER`, `BITOP`, `LPOS`, and `RENAMENX`.

### Redis proxy commands and credentials (1.37.0)

The Redis proxy accepts `HELLO` and `OBJECT`. Each upstream Redis cluster can use a separate set of proxy credentials.

### Redis read-only bitfield command (1.38.0)

The Redis proxy now accepts `BITFIELD_RO`.

### Redis hash-field expiration (1.39.0)

The Redis proxy accepts `HEXPIRE`, `HEXPIREAT`, `HPEXPIRE`, `HPEXPIREAT`, `HPERSIST`, `HTTL`, `HPTTL`, `HEXPIRETIME`, and `HPEXPIRETIME`.

### Redis proxy protocol and commands (2026-10-envoyproxy-envoy-release-notes)

The Redis proxy supports RESP3 and the `CLUSTER SHARDS` command.

### Redis proxy AWS authentication (1.35.0)

The Redis proxy supports AWS IAM authentication to Redis upstreams.

### Zone-aware Valkey Cluster reads (1.38.0)

Set `enable_zone_discovery: true` and select `LOCAL_ZONE_AFFINITY` or `LOCAL_ZONE_AFFINITY_REPLICAS_AND_PRIMARY` to route reads to replicas in the same availability zone. Zone discovery currently requires Valkey.

## PostgreSQL and MySQL

### PostgreSQL downstream SSL (1.35.0)

The PostgreSQL filter can require SSL on downstream connections.

### PostgreSQL listener inspection (1.37.0)

Postgres Inspector detects PostgreSQL connections and extracts metadata at the listener, enabling SNI-based routing for PostgreSQL traffic.

### MySQL downstream TLS (1.39.0)

Use the STARTTLS transport socket with the MySQL proxy and set `downstream_ssl` to `ALLOW` or `REQUIRE` for downstream TLS. The filter can mediate RSA public-key exchange for MySQL 8.0+ `caching_sha2_password` full authentication, and `DISABLE` is also available.

## gRPC transcoding and Proto API Scrubber

### SSE framing in the gRPC-JSON transcoder (1.35.0)

The gRPC-JSON transcoder can frame streamed responses as Server-Sent Events.

### Streamed gRPC transcoder frames (1.36.0)

The gRPC-JSON transcoder caps frames at 1 MB when encoding a streamed gRPC request, so batching messages from a fast client is less likely to exceed the upstream gRPC service’s receive limit.

### Proto API Scrubber (1.37.0)

The HTTP filter scrubs gRPC request and response payloads using configured restrictions, including message- and enum-level restrictions. Blocked methods now return HTTP `404 Not Found` and gRPC `NOT_FOUND`.

### Proto API Scrubber unknown fields (1.38.0)

Set `scrub_unknown_fields: true` in `ProtoApiScrubberConfig` to remove unknown fields. The default preserves them.

## Body metadata extraction

### Thrift-to-metadata field selection (1.36.0)

Use `field_selector` in the HTTP `thrift_to_metadata` filter to extract fields from the Thrift body. It takes precedence if both `field_selector` and `field` are set. Field selection remains a work in progress.

### Route-specific JSON metadata extraction (1.37.0)

Use a per-route `json_to_metadata` override to select different extraction rules for request or response JSON bodies.

### SSE metadata extraction (1.38.0)

Use `envoy.filters.http.sse_to_metadata` to extract values from an SSE stream into dynamic metadata. The pluggable `envoy.content_parsers.json` parser supports JSON path selectors for structured events.

## MCP inspection and metadata

### MCP inspection (1.37.0)

The MCP HTTP filter extracts JSON-RPC `method` and `id` into dynamic metadata and handles notifications that omit `id`. Set `group_metadata_key` to emit the method's group, and use `MethodConfig` to override built-in classifications.

### MCP metadata, session termination, and trace context (1.38.0)

Update metadata references from `mcp_proxy` to `envoy.filters.http.mcp`, or set `envoy.reloadable_features.mcp_filter_use_new_metadata_namespace` to `false` for the old namespace. POST requests can include parameters on `application/json`. In `REJECT_NO_MCP` mode, `DELETE` with `MCP-Session-Id` is accepted for session termination.

Set `propagate_trace_context` to extract `traceparent` and `tracestate` from MCP parameters, and `propagate_baggage` to extract baggage.

### MCP body limits and duplicate keys (1.39.0)

`PASS_THROUGH` forwards oversized bodies with `is_exceeding_limit` in dynamic metadata, and `REJECT_NO_MCP` returns HTTP 400 when required fields are missing within the limit. Set `reject_duplicate_keys` to `true` to reject duplicate JSON keys at any depth.

### MCP inspection controls (2026-10-envoyproxy-envoy-release-notes)

Configure the MCP filter per route to enforce protocol versions or require client capabilities. The filter also supports additional method groups, a no-op mode, and early termination of inspection once the request is routable.

## MCP routing, sessions, and backend headers

### MCP routing (1.37.0)

The `mcp_router` filter can fan out `initialize` and `tools/list` to multiple backends and aggregate their responses. It routes `tools/call` to one backend by tool name prefix and tracks sessions with composite session IDs.

### MCP router methods and streaming (1.38.0)

The router can aggregate `resources/list`, `resources/templates/list`, and `prompts/list` across backends. It also handles `resources/read`, `resources/subscribe`, `resources/unsubscribe`, `prompts/get`, `logging/setLevel`, `notifications/cancelled`, and `notifications/roots/list_changed`. `completion/complete` routes by `ref/prompt` or `ref/resource`.

Backend SSE passes through for `tools/call` and can be aggregated for `tools/list`, `initialize`, `resources/list`, and `prompts/list`. Backends may omit `mcp-session-id` for sessionless operation.

### MCP router initialization and server requests (1.39.0)

Set `lazy_initialization` to answer `initialize` immediately and initialize each backend on its first routed request. In multiplexed sessions, the router now sends `elicitation/create`, `sampling/createMessage`, and `roots/list` to the client and routes each reply to its originating backend.

### MCP router header forwarding (2026-10-envoyproxy-envoy-release-notes)

By default, the MCP router withholds downstream headers, including `authorization`, from backends. Configure forwarding per backend and set the following to restore forwarding of every header.

```yaml
header_forwarding:
  forward_all: true
```

## MCP JSON/REST bridge

### MCP JSON REST bridge and service aggregation (1.38.0)

The `mcp_json_rest_bridge` HTTP filter is a work in progress. It handles `initialize` and `notifications/initialized` and transcodes both directions of `tools/call` between MCP JSON-RPC and HTTP JSON REST. Use the MCP multi-cluster extension to combine multiple MCP services as one service.

### MCP bridge route overrides (1.39.0)

The MCP JSON REST bridge supports route-specific tool configurations and can answer `tools/list` locally with `tools_list_local`, including on individual routes. Set `disable_clear_route_cache` to preserve the original route when the bridge processes an MCP request.

### MCP JSON/REST bridge validation (2026-10-envoyproxy-envoy-release-notes)

The bridge adds server discovery, header and protocol-version validation, and additional result types. Path template expansion now rejects traversal through template variables.

## AI Protocol Manager

### AI Protocol Manager (2026-10-envoyproxy-envoy-release-notes)

The alpha filter extracts LLM response token usage from supported SSE and JSON dialects and publishes it as typed dynamic metadata of type `envoy.data.ai.v3.TokenUsage`. It also supports request-info, schema-validation, and transcoding sub-filters and body re-serialization.
