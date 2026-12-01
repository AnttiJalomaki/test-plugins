# Router Configuration, Security, and Deployment

## Configuration upgrades, validation, and reloads

### Configuration upgrade and schema commands

*Apollo Router; source batch: router-v2-migration.*

Router 2 no longer applies major-version configuration migrations at startup. Preview and write the upgrade explicitly, and replace the old `--schema` flag with `router config schema`.

```bash
router config upgrade --diff router.yaml
router config upgrade router.yaml > router.next.yaml
mv router.next.yaml router.yaml
router config schema
```

### Configuration validation

*Apollo Router; source batch: 2.1.0.*

Validate a configuration file without starting the Router by passing the file as a positional argument.

```sh
router config validate router.yaml
```

### Automatic minor-version configuration migrations

*Apollo Router; source batch: 2.2.0.*

The Router now applies YAML configuration migrations automatically within the same major version. Use `router config upgrade` to write the migrated configuration ahead of the next major upgrade.

### Remote supergraph reloads

*Apollo Router; source batch: router-v2-migration.*

Remove `--apollo-uplink-poll-interval` and `APOLLO_UPLINK_POLL_INTERVAL`. For periodic updates to a schema previously loaded with `--supergraph-urls` or `APOLLO_ROUTER_SUPERGRAPH_URLS`, periodically download it to a local file and configure the Router to hot-reload that file.

### OCI tag polling

*Apollo Router; source batch: 2.11.0.*

The Router polls tag-based OCI references such as `artifacts.apollographql.com/my-org/my-graph:prod` and reloads the artifact when the tag points to a new version. This works for generated variant tags and custom tags.

### HTTP registries for graph artifacts

*Apollo Router; source batch: 2.13.0.*

Allowlist registry hostnames to let the Router pull graph artifacts from those hosts over HTTP.

### Automatic reload retries

*Apollo Router; source batch: 2.15.0.*

After a failed reload, the Router continues serving the previous configuration and retries up to five times at 10-second intervals by default. Each new reload trigger resets the budget, and `max_retries` accepts `0` to disable retries or `null` for unlimited retries.

```yaml
reload:
  max_retries: 5
  retry_delay: 10s
```

## HTTP endpoints, connections, and size limits

### Supergraph endpoint parameters and wildcards

*Apollo Router; source batch: router-v2-migration.*

In `supergraph.path`, write `{name}` for named parameters and `{*name}` for wildcards. For example, migrate `/api/:tenant/*` to the following.

```yaml
supergraph:
  path: /api/{tenant}/{*rest}
```

### Trailing slashes on the supergraph endpoint

*Apollo Router; source batch: 2.14.0.*

The Router strips trailing slashes from both `supergraph.path` and the incoming request path when matching the endpoint. Either `/graphql` or `/graphql/` in configuration accepts requests to both forms.

### Header insertion paths

*Apollo Router; source batch: router-v2-migration.*

Start body selectors in header insertion rules with the JSONPath root `$`.

```yaml
headers:
  all:
    request:
      - insert:
          name: from_app_name
          path: $.extensions.metadata[0].app_name
```

### Empty Content-Type response

*Apollo Router; source batch: router-v2-migration.*

An empty `Content-Type` header now triggers CSRF validation earlier and returns HTTP 400 where v1 returned 415. Clients can send `Content-Type: application/json` or supply `x-apollo-operation-name` or `apollo-require-preflight` as appropriate.

### HTTP header read timeout

*Apollo Router; source batch: 2.2.0.*

Set `server.http.header_read_timeout` to control how long the Router waits for request headers. The default is `10s`.

```yaml
server:
  http:
    header_read_timeout: 30s
```

### Disabling the health-check endpoint

*Apollo Router; source batch: 2.3.0.*

Disabling the health check now prevents the Router from creating its HTTP endpoint.

### MCP default port

*Apollo Router; source batch: 2.8.0.*

The MCP server now defaults to port `8000`. Update clients or deployment settings that relied on the previous default of `5000`.

### HTTP/2 header-list size limit

*Apollo Router; source batch: 2.9.0.*

Set `limits.http2_max_headers_list_bytes` to cap the total size of an HTTP/2 request's headers. The default is 16 KiB, and requests that exceed the limit receive HTTP 431.

```yaml
limits:
  http2_max_headers_list_bytes: "48KiB"
```

### HTTP/2 header limits on TCP and Unix sockets

*Apollo Router; source batch: 2.10.0.*

The `limits.http2_max_headers_list_bytes` setting also applies to HTTP/2 requests on cleartext TCP and Unix domain socket listeners.

### Router request limits move under `limits.router`

*Apollo Router; source batch: 2.15.0.*

The configuration migration moves existing Router limits under `limits.router`, so the HTTP/2 header setting is now `limits.router.http2_max_headers_list_bytes`.

### GET query size limit (2.16.1)

*Apollo Router; source batch: 2.16.0.*

`http_max_request_bytes` also limits the byte length of a GET request's percent-encoded URI query string. A GET request that exceeds the limit receives HTTP 414.

### TLS handshake timeout

*Apollo Router; source batch: 2.11.0.*

Use `server.http.tls_handshake_timeout` to control how long the Router waits for an incoming TLS handshake before closing the connection. The default is `10s`.

```yaml
server:
  http:
    tls_handshake_timeout: 15s
```

### Subgraph URLs over Unix domain sockets

*Apollo Router; source batch: 2.13.0.*

For subgraph and coprocessor socket URLs, put the socket in the URL path and the HTTP endpoint in the `path` query parameter, as in `unix:///tmp/products.sock?path=/graphql`.

### HTTP connection pool idle timeout

*Apollo Router; source batch: 2.13.0.*

Idle keep-alive connections now expire after 15 seconds by default, up from 5 seconds. Set `pool_idle_timeout` on subgraph, connector, or coprocessor HTTP clients to override it, or use `null` to disable idle eviction.

```yaml
traffic_shaping:
  all:
    pool_idle_timeout: 30s
  subgraphs:
    products:
      pool_idle_timeout: 60s
  connector:
    all:
      pool_idle_timeout: 30s
    sources:
      catalog.products:
        pool_idle_timeout: 60s
coprocessor:
  url: http://localhost:8081
  client:
    pool_idle_timeout: null
```

### Cleartext HTTP/2 for outbound traffic

*Apollo Router; source batch: 2.13.0.*

Set `experimental_http2: http2only` to use HTTP/2 with prior knowledge (h2c) for cleartext subgraph, connector, and coprocessor connections. Cleartext connections with `experimental_http2: enable` use HTTP/1.1.

### Downstream HTTP response size limits

*Apollo Router; source batch: 2.15.0.*

Set `http_max_response_size` for all subgraphs or Connector sources, with overrides by subgraph name or `subgraph.source` name. By default sizes are unlimited, and exceeding a configured limit aborts the streamed body read with GraphQL error code `SUBREQUEST_HTTP_ERROR`.

```yaml
limits:
  subgraph:
    all:
      http_max_response_size: 10MB
    subgraphs:
      products:
        http_max_response_size: 20MB
  connector:
    all:
      http_max_response_size: 5MB
    sources:
      products.rest:
        http_max_response_size: 10MB
```

Monitor limit violations with `apollo.router.limits.subgraph_response_size.exceeded` or `apollo.router.limits.connector_response_size.exceeded`. The corresponding span records `response_size_limit` on `apollo.subgraph.response.aborted` or `apollo.connector.response.aborted`.

## Traffic shaping and operation batching

### Backpressure, concurrency control, and overload responses

*Apollo Router; source batches: 2.0.0, router-v2-migration-update-2.*

Router 2.0 applies backpressure under load, improving enforcement of configured timeouts and traffic-shaping limits. [Traffic shaping migration guide](https://www.apollographql.com/docs/graphos/reference/upgrade/from-router-v1#traffic-shaping)

Router 2.x adds concurrency control and can reject requests that v1 would have queued in memory. Clients can see more HTTP 503 and 504 responses as traffic-shaping limits take effect.

### Rate-limit and buffer rejection statuses

*Apollo Router; source batches: 2.11.0, 2.13.0.*

**Router 2.11.0.** A Router rate-limit rejection now returns HTTP 429 (`TOO_MANY_REQUESTS`). Earlier Router 2.x releases returned HTTP 503 for these rejections.

**Router 2.13.0.** Router-level and subgraph-level traffic shaping now return HTTP 503 (`Service Unavailable`) when a rate limit or buffer capacity is exceeded. This replaces the HTTP 429 behavior introduced in 2.11.

### Client batch-size limit

*Apollo Router; source batch: 2.1.0.*

Set `batching.maximum_size` to cap the number of operations in a client batch. The Router rejects an oversized batch in full with HTTP 422 and GraphQL error code `BATCH_LIMIT_EXCEEDED`. Omitting the option leaves the operation count unchecked.

### Batching configuration defaults and validation

*Apollo Router; source batch: 2.15.0.*

The Router defaults `batching.mode` to `batch_http_link`, so YAML can omit `mode`. It rejects unknown fields under `batching.subgraph`.

### Variable deduplication configuration

*Apollo Router; source batch: 2.16.0.*

Remove `traffic_shaping.deduplicate_variables` from Router YAML. Variable deduplication is always enabled and setting the deprecated key emits a startup warning.

## CORS policies

### CORS validation at startup

*Apollo Router; source batch: 2.0.0.*

Invalid CORS values such as a malformed regular expression or an unknown entry in `allow_methods` now prevent the Router from starting.

### Per-origin CORS policies

*Apollo Router; source batch: 2.5.0.*

Use `cors.policies` to configure CORS rules per origin. Match literal origins with `origins`, regular expressions with `match_origins`, and set `origins: ["*"]` for a fallback policy.

```yaml
cors:
  policies:
    - origins: ["https://app.example.com"]
    - match_origins: ['^https://(dev|staging)\.example\.com$']
      allow_credentials: true
      allow_headers: ["content-type", "authorization"]
    - origins: ["*"]
      allow_credentials: false
      allow_headers: ["content-type"]
```

### Private Network Access for CORS

*Apollo Router; source batch: 2.9.0.*

Enable Private Network Access on a `cors.policies` entry with `private_network_access`. The `access_id` and `access_name` fields are optional.

```yaml
cors:
  policies:
    - origins: ["https://app.example.com"]
      private_network_access:
        access_id: "01:23:45:67:89:0A"
        access_name: "Example device"
```

## JWT authentication and key selection

### JWT failure handling

*Apollo Router; source batch: 2.1.0.*

Set `authentication.router.jwt.on_error` to `Continue` to let requests proceed without JWT claims after a JWT error. The default `Error` returns the failure to the client. Whenever JWT processing runs, the Router records the result in `apollo::authentication::jwt_status`.

Starting in 2.1.3, malformed JWT header errors identify the header and the missing prefix or token without exposing the header value.

### Multiple JWT issuers per JWKS

*Apollo Router; source batch: 2.2.0.*

A JWKS entry now accepts an `issuers` list. The automatic configuration migration turns an existing `issuer` value into a one-element list.

```yaml
authentication:
  router:
    jwt:
      jwks:
        - url: https://auth.example.com/.well-known/jwks.json
          issuers:
            - https://issuer-one.example.com
            - https://issuer-two.example.com
```

### JWT authentication failure log level

*Apollo Router; source batch: 2.3.0.*

JWT authentication failures are logged at `info` again.

### JWT audience validation

*Apollo Router; source batch: 2.4.0.*

Set the optional `audiences` list on a JWKS entry to require the JWT's `aud` claim to match at least one listed value. With the default JWT error policy, an audience mismatch rejects the request.

```yaml
authentication:
  router:
    jwt:
      jwks:
        - url: https://auth.example.com/.well-known/jwks.json
          audiences:
            - https://api.example.com
            - https://partner-api.example.com
```

### JWT audience arrays and claim types

*Apollo Router; source batch: 2.11.0.*

A present `aud` claim must be a string or an array of strings, and a present `iss` claim must be a string or `null`. For an array of audiences, any element matching the JWKS entry's configured `audiences` list satisfies the audience check.

### JWTs with no expiration claim

*Apollo Router; source batch: 2.14.0.*

Set `allow_missing_exp: true` on a JWKS entry to accept otherwise valid tokens that omit `exp`. The Router still checks the expiration of tokens carrying `exp`.

```yaml
authentication:
  router:
    jwt:
      jwks:
        - url: https://auth.example.com/.well-known/jwks.json
          allow_missing_exp: true
```

### JWKS entries with shared signing keys

*Apollo Router; source batch: 2.14.0.*

If a JWKS entry verifies a token's signature but its configured issuer or audience fails to match, the Router continues validation against the other matching JWKS candidates. This supports configurations where issuers or policies share signing keys.

### JWT issuer requirement (2.16.1)

*Apollo Router; source batch: 2.16.0.*

When a JWKS entry specifies an `issuers` allowlist, the Router requires a matching, non-null `iss` claim.

### JWKS key-ID matching (2.16.1)

*Apollo Router; source batch: 2.16.0.*

When a JWT's `kid` matches one or more JWKS entries, the Router validates only those entries. It still tries all entries with that `kid`, including entries that share signing material but impose different issuer or audience constraints.

## Authorization, error visibility, and header masking

### Subgraph error redaction

*Apollo Router; source batch: 2.2.0.*

`include_subgraph_errors` supports message redaction and extension-key filtering globally and per subgraph. Unlisted subgraphs inherit `all`. A subgraph can extend the global allow list, remove entries with `exclude_global_keys`, replace it with a deny list that forwards unlisted keys, or redact everything with `false`.

```yaml
include_subgraph_errors:
  all:
    redact_message: true
    allow_extensions_keys: [code]
  subgraphs:
    product:
      redact_message: false
      allow_extensions_keys: [reason]
      exclude_global_keys: [code]
    account:
      deny_extensions_keys: [classification]
    review: false
```

### Fully unauthorized requests return null data

*Apollo Router; source batch: 2.13.0.*

When all requested fields are unauthorized, the Router returns `data: null` and honors `errors.response` (`errors`, `extensions`, or `disabled`) and `errors.log`.

### Subgraph SigV4 request scope

*Apollo Router; source batch: 2.15.0.*

An `aws_sig_v4` entry under `authentication.subgraph.subgraphs` now signs only HTTP requests to that configured subgraph, preventing its credentials from overwriting authorization on other requests in the operation.

### Authorization on federated operation roots

*Apollo Router; source batch: 2.15.0.*

Applying `@authenticated`, `@requiresScopes`, or `@policy` to a root operation type in one subgraph applies that directive to every field on the merged supergraph root, including fields from other subgraphs. Apply directives to individual root fields to scope their effect.

### Sensitive header masking

*Apollo Router; source batch: 2.16.0.*

The Router masks header values as `***MASKED***` by default in logs, telemetry, coprocessor debug logs, and hosted trace reports, matching built-in names such as `authorization`, `cookie`, `set-cookie`, and `x-api-key` case-insensitively. Configure request and response masking independently under `headers.all` or `headers.subgraphs.<name>` with `enabled` and additive `sensitive_headers` lists, or set `replace_defaults: true` to replace the built-in list for that block.

```yaml
headers:
  all:
    request:
      masking:
        sensitive_headers: [x-custom-secret]
  subgraphs:
    products:
      response:
        masking:
          sensitive_headers: [x-internal-trace-id]
```

Connectors inherit their parent subgraph's rules, and the shared `http_client` layer uses the global rules. A subgraph that enables masking still gets the built-in list when global masking is disabled, and any values copied into a coprocessor body or context remain visible in its debug logs.

## Deployment, licensing, and platform behavior

### Release download proxy

*Apollo Router; source batch: 2.1.0.*

The release installer accepts a remote proxy mirror for deployments without direct access to release downloads. [Installer change](https://github.com/apollographql/router/pull/6667)

### Helm metrics resource configuration

*Apollo Router; source batch: 2.2.0.*

The Helm chart writes the metrics service name to `telemetry.exporters.metrics.common.resource.service.name` in its generated ConfigMap.

### Docker image on Cloud Run

*Apollo Router; source batch: 2.2.0.*

The standard Router Docker image now starts on Cloud Run with its bundled entrypoint.

### Linux binary compatibility

*Apollo Router; source batch: 2.2.0.*

The prebuilt Linux binaries for 2.2.1 require glibc 2.28 or newer, restoring support for distributions with older glibc releases.

### Default allocator on macOS

*Apollo Router; source batch: 2.6.0.*

Router builds on macOS now enable jemalloc by default, making it available for memory profiling.

### Helm Deployment annotations

*Apollo Router; source batch: 2.7.0.*

Set `deploymentAnnotations` at the top level of the Helm values to annotate the Kubernetes Deployment. `podAnnotations` applies to the Pods.

```yaml
deploymentAnnotations:
  example.com/owner: platform
```

### Bookworm builders for DIY Docker images

*Apollo Router; source batch: 2.10.0.*

The DIY Dockerfile pins the Rust builder to Bookworm to match the runtime's glibc. For custom builds that also run on Bookworm, use a matching builder tag such as `rust:1.91.1-slim-bookworm`.

### Warning-state license restrictions

*Apollo Router; source batch: 2.11.0.*

The Router enforces feature entitlements even when the license is in a warning state. Deployments using restricted features return an error.

### Helm ServiceMonitor names

*Apollo Router; source batch: 2.13.0.*

The chart now names its `ServiceMonitor` with `router.fullname`, so a release named `my-release` can produce `my-release-router`. The resource also honors `nameOverride` and `fullnameOverride`.

### Zero-valued Helm disruption budgets

*Apollo Router; source batch: 2.14.0.*

The Helm chart renders `podDisruptionBudget.minAvailable: 0` and `podDisruptionBudget.maxUnavailable: 0` when explicitly set. If both fields are set, the chart renders `maxUnavailable`.

### Hosted Router retirement

*Apollo Router; source batch: 2.16.0.*

The hosted serverless and dedicated Router services have been retired.
