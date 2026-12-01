# Semantic Conventions: Protocols and Data Services

## Contents

- [Convention selection and domain migrations](#convention-selection-and-domain-migrations)
- [Database identity, spans, pools, and propagation](#database-identity-spans-pools-and-propagation)
- [HTTP, GraphQL, FaaS, and exception capture](#http-graphql-faas-and-exception-capture)
- [Messaging operations and attributes](#messaging-operations-and-attributes)
- [Network endpoints and directions](#network-endpoints-and-directions)
- [RPC names, status, metadata, and durations](#rpc-names-status-metadata-and-durations)

## Convention selection and domain migrations

### Declarative convention selection [^semconv]

Semantic Conventions 1.41.0 defines declarative convention version selection. Instrumentation authors should reserve `experimental` for experimental conventions and keep incomplete implementations of stable versions outside that flag. [Version selection](https://github.com/open-telemetry/semantic-conventions/issues/3424)

### Feature flag errors [^semconv]

The generic `error.message` attribute is deprecated. Use the domain-specific `feature_flag.error.message` for feature flag evaluation errors. Feature flag conventions reached Release Candidate in 1.35.0.

### Generative AI conventions [^semconv]

Semantic Conventions 1.42.0 deprecates the `gen_ai.*` attributes, metrics, events, and spans in the main registry. Instrumentation using the relocated conventions needs the corresponding `schema_url` from the dedicated repository. [GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai)


## Database identity, spans, pools, and propagation

### Database client connection pools [^semconv-11]

Replace `db.client.connection.max` with `db.client.connection.limit`. Pool metrics add `db.system.name`, `db.namespace`, `server.address`, and `server.port`, and the database client `server.address` represents the configured target, including configurations that use multiple servers or service discovery.

### Database client span refinements [^semconv-11]

Database-specific client spans such as `db.mongodb.client` and `db.oracledb.client` now refine the schema v2 `db.client` span and include `db.system.name`.

### Database context propagation [^semconv]

Database conventions define SQL commenter propagation and specify `SET CONTEXT_INFO` for SQL Server. [SQL commenter and SQL Server context propagation](https://github.com/open-telemetry/semantic-conventions/issues/2162)

### MongoDB and Oracle context propagation [^semconv-11]

MongoDB trace context can travel in the command's `comment` field. Oracle Database defines application-context propagation through piggybacking and recommends driver APIs for setting `V$SESSION.ACTION`.

### Oracle Database connection identity [^semconv]

Use `db.namespace` for the database's unique identifier. Use `oracle.db.pdb`, `oracle.db.instance.name`, and `oracle.db.service` for the PDB, instance, and service, and `oracle.db.domain` for `DB_DOMAIN`.

### Oracle Database query text [^semconv]

Semantic Conventions 1.43.0 recommends collecting parameterized `db.query.text` by default, with parameter values opt-in. The `db.oracledb.client` span and its connection attributes have reached Release Candidate.


## HTTP, GraphQL, FaaS, and exception capture

### Exception logs [^semconv]

Use `OTEL_SEMCONV_EXCEPTION_SIGNAL_OPT_IN` to transition exception recording from span events to logs. Named events include `db.client.operation.exception`, `rpc.client.call.exception`, `rpc.server.call.exception`, `http.client.request.exception`, `http.server.request.exception`, and `faas.invocation.exception`. Messaging defines `messaging.create.exception`, `messaging.send.exception`, `messaging.receive.exception`, and `messaging.settle.exception`.

### FaaS invocation attributes [^semconv-11]

Replace `faas.time` with `faas.invocation.start_time` and `faas.invocation_id` with `faas.invocation.id`. The AWS Lambda span inherits the required `faas.trigger` from the FaaS server span.

### GraphQL document capture [^semconv]

`graphql.document` becomes opt-in in 1.41.0. Instrumentation should sanitize the document when capturing it.

### HTTP body capture [^semconv-11]

Set `http.request.body.content` or `http.response.body.content` only when body capture is explicitly enabled. Both attributes may contain sensitive information.

### HTTP instrumentation configuration [^semconv]

HTTP conventions support declarative overrides for known methods and sensitive query parameters, and the registry recognizes `QUERY`. `network.peer.address` is opt-in on `http.client.open_connections` and `http.client.connection.duration` as of 1.42.0.

### Sensitive URL parameters [^semconv-11]

Default URL query sanitization again treats `AWSAccessKeyId` and `Signature` as sensitive query parameter keys.


## Messaging operations and attributes

### Messaging attribute migrations [^semconv-11]

Replace `messaging.system` with `messaging.system.name` and use the cloud-provider values that match their attribute namespaces. Migrate `messaging.kafka.*`, `messaging.rabbitmq.*`, `messaging.rocketmq.*`, `messaging.gcp_pubsub.*`, `messaging.servicebus.*`, and `messaging.eventhubs.*` to `kafka.*`, `rabbitmq.*`, `rocketmq.*`, `gcp.pubsub.*`, `azure.servicebus.*`, and `azure.eventhubs.*`, respectively.

### Messaging spans [^aug-stable]

Semantic Conventions 1.44.0 defines system-specific spans for the create, send, receive, process, and settle operations. Kafka spans can identify the connected cluster with `messaging.kafka.cluster.id`.


## Network endpoints and directions

### Network endpoint attributes [^semconv-11]

The `client`, `server`, `source`, `destination`, `network.local`, and `network.peer` namespaces each support `.as.number`, `.as.organization`, `.mac.address`, and `.prefix`. Instrumentation or Collector receivers normalize prefixes to CIDR notation, for example `source.prefix` can be `192.0.2.0/24`.

### Network endpoint roles [^semconv-11]

Use `client.*` and `server.*` for logical endpoints when the roles are known, accounting for proxies. For flow or packet telemetry without clear client and server roles, use `source.*` and `destination.*` for the sender and receiver as observed at the instrumentation point, and use the public `network.local` and `network.peer` groups for endpoints relative to the observer.

### Network metric direction [^semconv]

`network.io.direction` describes traffic as it crosses the observing interface. It reaches Release Candidate in 1.43.0 alongside `disk.io.direction` and `system.paging.fault.type`.


## RPC names, status, metadata, and durations

### Deprecated RPC streaming telemetry [^semconv]

The RPC client and server `requests_per_rpc`, `responses_per_rpc`, `request.size`, and `response.size` metrics are deprecated. The `rpc.message` span event and its attributes are also deprecated.

### RPC addressing and network dimensions [^semconv]

On RPC spans and metrics, `server.address` is required when available, and `network.peer.address` records the last address contacted after retries. Remove `client.address` and `client.port` from server spans, and drop `network.type`, `network.transport`, `network.protocol.name`, and `network.protocol.version` from the standard RPC span and metric attribute sets.

### RPC call duration [^semconv]

Replace `rpc.client.duration` and `rpc.server.duration` with `rpc.client.call.duration` and `rpc.server.call.duration`, recording seconds in place of milliseconds. Both metrics are required as of 1.40.0, when core RPC, gRPC, and Dubbo conventions reach Release Candidate.

### RPC headers and trailers [^semconv-11]

Replace `rpc.request.metadata.<key>` with `rpc.request.header.<key>`, and split `rpc.response.metadata.<key>` into `rpc.response.header.<key>` for metadata before the response payload and `rpc.response.trailer.<key>` for metadata after it, including Dubbo attachments sent as Triple trailers. The new opt-in attributes reach Release Candidate and are also available on JSON-RPC spans.

### RPC server address and method requirements [^semconv-11]

`server.address` is recommended on RPC server spans and opt-in on `rpc.server.call.duration`, and Dubbo clients require `server.port` when `server.address` is set and the direct provider URL specifies a port. The gRPC and Dubbo call-duration metrics require `rpc.method` on clients and conditionally require it on servers.

### RPC stability and duration histograms [^semconv-11]

Semantic Conventions 1.45.0 stabilizes RPC spans and call-duration metrics, including gRPC and Dubbo. Generic RPC and Dubbo recommend 18 histogram boundaries from 0.0001 to 60 seconds with 1, 2.5, and 5 subdivisions through 10 seconds, while gRPC uses the 41 A66 latency boundaries, including zero. [Bucket recommendations](https://github.com/open-telemetry/semantic-conventions/issues/316)

### RPC status code [^semconv-11]

Replace `rpc.response.status_code` with `rpc.status_code`. Instrumentation may use additional context or configuration to decide which status or error codes count as errors.

### RPC status, metadata, and JSON-RPC fields [^semconv]

Use `rpc.response.status_code` in place of `rpc.grpc.status_code`, `rpc.connect_rpc.error_code`, and `rpc.jsonrpc.error_code`. The gRPC and Connect RPC request and response metadata keys become `rpc.request.metadata` and `rpc.response.metadata`, while `rpc.jsonrpc.request_id` and `rpc.jsonrpc.version` become `jsonrpc.request.id` and `jsonrpc.protocol.version`.

### RPC system and method names [^semconv]

Replace `rpc.system` with `rpc.system.name` and use `connectrpc` and `dubbo` in place of `connect_rpc` and `apache_dubbo`. The new enum omits `java_rmi`, `dotnet_wcf`, and `onc_rpc`, and `rpc.method` carries the fully qualified method after the merge with `rpc.service`.

## Source batch attributions

[^aug-stable]: `2026-08-stable`.
[^semconv]: `semantic-conventions`.
[^semconv-11]: `2026-11-open-telemetry-semantic-conventions-release-notes`.
