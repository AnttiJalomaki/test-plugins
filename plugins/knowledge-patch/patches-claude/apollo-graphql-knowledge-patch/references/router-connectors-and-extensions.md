# Apollo Router Connectors, Coprocessors, Rhai, and Plugins

## Connector setup, traffic, and headers

### Connector traffic shaping — 2.1.0

Set defaults for all Connectors under `traffic_shaping.connector.all` and override them in `sources` using `subgraph_name.source_name`. Reserve `deduplicate_query` for subgraph traffic shaping.

```yaml
traffic_shaping:
  connector:
    all:
      timeout: 5s
    sources:
      catalog.products:
        timeout: 1s
        global_rate_limit:
          capacity: 20
          interval: 1s
        experimental_http2: http2only
```

### Connector TLS — 2.1.0

Configure a custom CA or client certificate authentication per source using the same `subgraph_name.source_name` key.

```yaml
tls:
  connector:
    sources:
      catalog.products:
        certificate_authorities: ${file.ca.crt}
        client_authentication:
          certificate_chain: ${file.client.crt}
          key: ${file.client.key}
```

### Connector request headers — 2.2.0

Use `headers.connector.all` for global request header rules and `headers.connector.sources` with a `subgraph_name.source_name` key for source-specific rules. Headers set by these rules take precedence over headers set in `@connect` or `@source`.

```yaml
headers:
  connector:
    all:
      request:
        - propagate:
            named: x-client-id
    sources:
      catalog.products:
        request:
          - insert:
              name: x-region
              value: us-east
```

### Connector source configuration key — 2.15.0

Rename `connectors.subgraphs` to `connectors.sources`. The old key emits a startup deprecation warning and is scheduled for removal in 3.x.

### Connector URI templates — 2.2.0

Expressions can appear anywhere in or after the path, including query parameter names, as in `@connect(http: {GET: "/users?{$args.key}={$args.value}"})`. The Router always percent-encodes expression results, preserves trailing path slashes, and leaves valid literal characters such as the brackets in `filters[category]` unescaped.

Some of the new expression placements require composition with Federation 2.11 or later.

## Connector specifications and mapping migration

### Connect spec v0.2 — 2.3.0

Connect v0.2 adds batch requests, error customization, and direct access to HTTP headers. Use Router 2.3 with Federation 2.11 and update the Connect `@link` URL in your subgraphs.

```graphql
extend schema
  @link(url: "https://specs.apollo.dev/connect/v0.2", import: ["@connect", "@source"])
```

### Connector specification default — 2.14.0

`ConnectSpec::latest()` and implicit Connector mapping and template parsing now default to `connect/v0.3`. To select v0.2 explicitly, link to `connect/v0.2` in the schema.

### Object mappings in Connect v0.4 — 2.15.0

Schemas that link to `connect/v0.4` can use commas at any nesting level, shorthand such as `id` for `id: id`, and top-level objects without a `$(...)` wrapper. Primitive tokens after a colon now produce literal values, so prefix a quoted input key with `$.` when upgrading a mapping that needs to read that key.

```graphql
{ id, address { street, city }, currencyCode: "USD", nextLink: $."@odata.nextLink" }
```

### Connect v0.4 schema opt-in — 2.16.0

Linking a subgraph to `connect/v0.4` now suffices to enable the spec. The Router accepts and ignores the deprecated `connectors.preview_connect_v0_4` key.

### Connector migration CLI — 2.16.0

Run `connect-migrate analyze` to compare each `@connect(selection: …)` under its linked spec and under v0.4. The separately distributed CLI is built with the `apollo-federation` crate's `connect-migrate` feature and reports automatic `$.` rewrites, selections with identical output, and cases that require review.

## Connector expressions and requestless fields

### Parse embedded JSON in Connector mappings — 2.14.0

Use `->jsonParse` to turn a JSON string into a value you can traverse with a subselection. Invalid JSON and inputs of other types produce an error, and the inferred result shape is `unknown`.

```graphql
payload->jsonParse { users { name } }
```

### Split strings in Connector mappings — 2.15.0

`->split(separator, limit)` splits a string on a literal or mapped separator such as `$.sep`, with an optional non-negative cap on the number of results. An empty separator splits into Unicode characters, and inputs of other types produce an error.

```graphql
$('a,b,c')->split(',', 2)
```

### Trim strings in Connector mappings — 2.15.0

The zero-argument methods `->trim`, `->trimStart`, and `->trimEnd` remove Unicode whitespace from both ends, the start, or the end of a string, respectively. All three produce an error on inputs of other types.

```graphql
$('  hello  ')->trim
```

### Requestless Connectors — 2.15.0

Omit `http` from `@connect` to resolve a field from its arguments or enclosing object, including in nested mutations. Composition rejects references to the response body, `$status`, or `$response` in these mappings.

```graphql
displayName: String @connect(selection: "$this.name")
```

### List-shaped Connector selections — 2.16.0

Connect v0.4 recognizes fields selected under list-shaped methods, so `attributes: attributes->entries { key value }` resolves both fields of an object-list item. Scalar-list expressions such as `data: data->map(@->map(@->toString))` also validate for `data: [[String]]`.

## Connector response handling and schema validation

### Connector response content types — 2.3.0

Connectors parse the body as JSON when `Content-Type` is absent or the media type ends in `/json` or `+json`. For `text/plain`, the UTF-8 string is available as `$` in `selection`. Other media types yield JSON `null`. Deserialization failures return `Response deserialization failed` with `extensions.code: CONNECTOR_DESERIALIZE`.

### Empty Connector responses — 2.14.0

Connectors accept empty HTTP 204 responses when the server omits `Content-Length`.

### Connector error extension merging — 2.16.0

When a Connector's `isSuccess` expression evaluates to false, `errors.extensions` deep-merges into the default error extensions. For example, adding `http.myField` preserves the default `http.status`.

### Variables in nested Connector arguments — 2.3.0

Connector-backed fields accept GraphQL variables inside nested input objects.

```graphql
query Search($search: String) {
  complexInputType(filters: { inSpace: true, search: $search })
}
```

### Recursive Connector inputs — 2.16.0

Nullable self-references such as `input Node { child: Node }` now work in Connector inputs during schema composition and expression validation.

### Connector entity key validation after arrow methods — 2.15.0

Composition now recognizes entity key and `@requires` field references in a subselection after a shape-preserving method such as `->filter` or `->slice` in a Connector request body. The fix applies to `connect/v0.2` through `v0.4`, where such mappings could fail with `CONNECTORS_CANNOT_RESOLVE_KEY`.

```graphql
{ items: $this.items->filter(@.product) { id name } }
```

### Connector federation context — 2.1.0

Starting in 2.1.2, adding a Connector preserves `@context` and `@fromContext` directives.

### Progressive overrides with Connectors — 2.2.0

Starting in 2.2.1, introducing a Connector leaves progressive overrides enabled.

## Coprocessor context keys and merging

### Request context key mappings — 2.0.0, router-v2-migration

Update lookups that use renamed request context keys in Rust plugins, Rhai scripts, coprocessors, and telemetry selectors. [Context key migration guide](https://www.apollographql.com/docs/graphos/reference/upgrade/from-router-v1#context-keys)

Use the key on the right when migrating a lookup.

```text
apollo_authentication::JWT::claims          → apollo::authentication::jwt_claims
apollo_authorization::authenticated::required → apollo::authorization::authentication_required
apollo_authorization::scopes::required      → apollo::authorization::required_scopes
apollo_authorization::policies::required     → apollo::authorization::required_policies
apollo_operation_id                         → apollo::supergraph::operation_id
apollo_override::unresolved_labels          → apollo::progressive_override::unresolved_labels
apollo_override::labels_to_override         → apollo::progressive_override::labels_to_override
apollo_router::supergraph::first_event      → apollo::supergraph::first_event
apollo_telemetry::client_name               → apollo::telemetry::client_name
apollo_telemetry::client_version            → apollo::telemetry::client_version
apollo_telemetry::studio::exclude           → apollo::telemetry::studio_exclude
apollo_telemetry::subgraph_ftv1              → apollo::telemetry::subgraph_ftv1
cost.actual                                → apollo::demand_control::actual_cost
cost.estimated                             → apollo::demand_control::estimated_cost
cost.result                                → apollo::demand_control::result
cost.strategy                              → apollo::demand_control::strategy
experimental::expose_query_plan.enabled       → apollo::expose_query_plan::enabled
experimental::expose_query_plan.formatted_plan → apollo::expose_query_plan::formatted_plan
experimental::expose_query_plan.plan          → apollo::expose_query_plan::plan
operation_kind                             → apollo::supergraph::operation_kind
operation_name                             → apollo::supergraph::operation_name
persisted_query_hit                        → apollo::apq::cache_hit
persisted_query_register                   → apollo::apq::registered
```

### Coprocessor context modes — router-v2-migration

Set `context: deprecated` (or its legacy alias `true`) to translate outgoing keys to v1 names and returned keys back to v2 names. Use `context: all` for all v2 keys, `context: false` to omit context, or `context.selective` to send a list of v2 keys.

```yaml
coprocessor:
  url: http://127.0.0.1:3000
  supergraph:
    request:
      context:
        selective:
          - apollo::supergraph::operation_name
```

### Legacy coprocessor context deprecation — 2.2.0, 2.16.0

(2.2.0) Starting in 2.2.1, `context: true` emits a startup warning. Use `context: deprecated` to retain the legacy key mapping.

(2.16.0) `context: deprecated` now emits a startup deprecation warning. Migrate to `context: all` or a selective list of current context keys.

### Coprocessor context merging and deletion — 2.13.0, 2.10.0, 2.16.0

(2.13.0) The legacy `context: true` setting merges returned coprocessor context the same way as `context: deprecated`, fixing unintended key deletion.

(2.10.0) A context key deleted by a coprocessor stays deleted in subsequent stages.

(2.16.0) Omitting a context key from a coprocessor response can delete it only if the Router sent that key to the coprocessor at that stage. Context keys added by concurrent subgraph stages are therefore preserved.

## Coprocessor stages, sockets, and payloads

### Per-stage coprocessor URLs — 2.8.0

Coprocessor stages (`router`, `supergraph`, `execution`, and `subgraph`) accept a `url` override. Stages without an override use `coprocessor.url`.

```yaml
coprocessor:
  url: http://localhost:3000
  supergraph:
    url: http://localhost:3001
    request:
      headers: true
```

### Coprocessor Unix domain sockets — 2.12.0

The Router can communicate with a co-located coprocessor over a Unix domain socket, including when both run in the same Kubernetes pod.

### Subgraph URLs over Unix domain sockets — 2.13.0

For subgraph and coprocessor socket URLs, put the socket in the URL path and the HTTP endpoint in the `path` query parameter, as in `unix:///tmp/products.sock?path=/graphql`.

### Connector coprocessor hooks — 2.12.0

Use `coprocessor.connector.all.request` and `.response` to enable the `ConnectorRequest` and `ConnectorResponse` hooks. Both stages can send `headers`, `body`, `context`, and `service_name`. The request hook can also send `uri`.

```yaml
coprocessor:
  url: http://localhost:3007
  connector:
    all:
      request:
        uri: true
        service_name: true
      response:
        body: true
        context: all
```

### Coprocessor response validation — 2.5.0

GraphQL response validation is on by default for coprocessors. To disable it, add this setting to the existing `coprocessor` block.

```yaml
coprocessor:
  response_validation: false
```

### Coprocessor execution error payloads — 2.2.0

A coprocessor response that contains `data: null` and an `errors` array now preserves the explicit `data: null` in the client response.

### Selective coprocessor response bodies — 2.14.0

Set `body` to a map of `data`, `errors`, and `extensions` flags at a supergraph, execution, or subgraph response stage. The coprocessor can modify the fields it receives, and the Router preserves the excluded fields from the original response.

```yaml
coprocessor:
  url: http://127.0.0.1:8081
  supergraph:
    response:
      body:
        data: false
        errors: true
        extensions: false
```

### Non-UTF-8 coprocessor headers — 2.12.0

The Router omits non-UTF-8 header values from the coprocessor payload, logs a warning naming the header, and still sends the valid headers.

### Request header conditions at response time — 2.13.0

Response-stage coprocessors and telemetry events now accept a `request_header` selector inside an `exists` condition. When the request header is absent, the Router skips the response-stage call or event.

```yaml
condition:
  exists:
    request_header: x-debug
```

## Rhai requests, reloads, and strings

### URI schemes in Rhai — 2.1.0

Read the scheme through `request.uri.scheme` or `request.subgraph.uri.scheme`. A missing scheme reads as `{}`. Set the scheme on an outgoing fetch in a subgraph request callback.

```rhai
fn subgraph_service(service, subgraph) {
    service.map_request(|request| {
        request.subgraph.uri.scheme = "https";
    });
}
```

### Rhai script reload — 2.1.0

Enable `--hot-reload` to reload Rhai source changes through the same file watcher as configuration and schema changes.

### Non-UTF-8 headers in Rhai — 2.5.0

Rhai header operations `get`, `get_all`, and `remove` now convert non-UTF-8 header values to UTF-8 using lossy decoding.

### Multipart uploads with Rhai — 2.4.0

The Router now preserves the request's `Content-Type` during multipart upload processing when a Rhai script runs.

### Persisted query IDs in Rhai — 2.13.0

The Router now stores the persisted query ID in the request context, where Rhai hooks can read it.

### Rhai string interning — 2.14.0

String interning defaults to enabled. Set `rhai.intern_strings` to `false` to disable it.

```yaml
rhai:
  intern_strings: false
```

## Rust plugin services, metrics, and APIs

### Rust plugin metric emission — router-v2-migration

Register OpenTelemetry instruments through `apollo_router::metrics::meter_provider()`. The Router logs errors for legacy `tracing` event fields prefixed with `counter.`, `histogram.`, `monotonic_counter.`, or `value.`.

### Rust plugin gauge export — 2.1.0

The Router now exports gauges registered through its OpenTelemetry `meter_provider()`, including instruments built with `.u64_gauge()`.

### Rust plugin services and checkpoints — router-v2-migration

The Router builds the `tower::Service` pipeline once and clones it per request, so put per-request initialization in the service's request handling. Replace `ServiceBuilderExt::oneshot_checkpoint_async` with `checkpoint_async` and use `apollo_router::layers::async_checkpoint_layer::AsyncCheckpointLayer` in place of `OneShotAsyncCheckpointLayer`. Import `ServiceBuilderExt` for `.buffered()` when the service needs to be cloneable.

### Retired Rust plugin APIs — router-v2-migration

Use `ExtensionsMutex::with_lock()`, `TestHarness::build_supergraph()`, `PluginInit::builder()`, and `PluginInit::try_builder()` in place of `lock()`, `build()`, `new()`, and `try_new()`, respectively. Remove calls to `services::router::Response::map()` and uses of the `delay` fields on `SchemaSource::File` and `ConfigurationSource::File`. Existing scaffold-generated code remains usable after removal of `cargo-scaffold` support.

### Subscription requests in Rust plugins — 2.11.0

Plugins and external crates can again use `SubscriptionTaskParams` with `execution::Request` builders to construct subscription requests in tests.

### Rust header propagation types — 2.16.0

Replace the deprecated `apollo_router::otel_compat` header types with `opentelemetry_http::HeaderExtractor` and `opentelemetry_http::HeaderInjector` from `opentelemetry_http` 0.31 or later for use with `http` 1.x.
