# Transports and Operations

## Transport configuration, handlers, and lifecycle

### Microservice transport observability

Source: `11.0.0`.

Microservice clients and servers expose `status` for observing transport state, `unwrap()` for accessing the native driver, and `on()` for listening to driver events.

### Dependency-injected microservice options

Source: `11.0.0`.

Microservice transport options can be resolved through Nest's dependency-injection container, so an application configuration provider can supply connection settings at startup.

### Pre-request hooks and handler results

Source: `12`.

Use a pre-request hook to run custom logic immediately before Nest invokes a microservice message handler.

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.0.2, plain handler results retain their shape when a pre-request hook is configured. [Handler result fix](https://github.com/nestjs/nest/pull/17644)

### Microservice deserializer imports

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.1.1, microservice deserializers are exported from the `@nestjs/microservices` package root. [Deserializer exports](https://github.com/nestjs/nest/pull/17863)

### Pattern matching and object normalization

Source: `2026-10-nestjs-core-release-notes`.

Starting in 12.2.0, pattern keys over 256 characters match no handler. In 12.3.0 and 11.2.8, only the exact message handler can answer a request when handler patterns overlap. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [Exact reply handler](https://github.com/nestjs/nest/pull/18229) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, object patterns with more than 100 keys or a string value over 4,096 characters are assigned a marker route. Run clients and servers on matching versions if a multi-key pattern contains a non-ASCII key, since its normalized route may change. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Event handler replies deprecated

Source: `2026-10-nestjs-core-release-notes`.

Starting in 12.2.0, TCP, Redis, NATS, MQTT, and RabbitMQ log a deprecation warning when an `@EventPattern()` handler replies to `ClientProxy#send()`. Switch request/reply handlers to `@MessagePattern()` before the next major version and use `emit()` for events. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

### Pending microservice requests

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.0.2, a request fails if its reply subscription is rejected. In 12.0.4, closing a RabbitMQ or NATS client fails its pending requests. [12.0.2 release notes](https://github.com/nestjs/nest/releases/tag/v12.0.2) · [12.0.4 release notes](https://github.com/nestjs/nest/releases/tag/v12.0.4)

### Retrying failed microservice connections

Source: `2026-09-nestjs-core-release-notes`.

A Kafka client can retry after a failed connection starting in 12.0.4, a Redis client in 12.1.0, and MQTT and RabbitMQ clients in 12.1.1. Version 12.1.1 also lets a NATS client recover after it exhausts its reconnect attempts.

### Microservice startup interrupted by close

Source: `2026-11-nestjs-core-release-notes-1`.

If a server is closed while it is connecting, `listen()` rejects with `Connection closed`. This starts in 12.6.0 for NATS and MQTT and in 12.6.1 for Redis, RabbitMQ, Kafka, and gRPC. [12.6.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.6.0) · [12.6.1 release notes](https://github.com/nestjs/nest/releases/tag/v12.6.1)

### Microservice requests interrupted before a reply

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.0, Kafka fails pending calls when its reply consumer stops or crashes or loses its reply partition in a rebalance. MQTT and Redis fail calls if closed before the reply subscription is confirmed, and RabbitMQ fails calls if its direct reply-to consumer is cancelled. [12.6.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.6.0)

### Graceful microservice shutdown

Source: `2026-11-nestjs-core-release-notes-1`.

Version 12.5.1 adds graceful server shutdown for TCP, MQTT, Redis, and RabbitMQ and includes a graceful shutdown update for NATS. In 12.6.0 the Kafka server waits up to `gracePeriod` for in-progress replies after the consumer disconnects, with a default of 10 seconds. [12.5.1 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.1) · [Kafka shutdown](https://github.com/nestjs/nest/pull/18535)

### NaN limit values

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, `NaN` selects the default for TCP, Kafka, WebSocket adapter, validation pipe, and `@Sse()` limits. Version 12.6.1 applies the same fallback to multipart `parts`, `fieldNestingDepth`, `fieldArrayIndexLimit`, and Fastify `jsonFieldsSize`, while a Fastify field with `maxCount: NaN` accepts zero files. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10) · [12.6.1 release notes](https://github.com/nestjs/nest/releases/tag/v12.6.1)

## NATS migration, headers, and handler queues

### NATS v3 transport migration

Source: `12.0.0`.

Replace `nats` with `@nats-io/transport-node` in dependencies and direct imports. Packets are serialized as JSON strings, and custom deserializers receive the full NATS message. Read the payload with `msg.json()`.

### NATS record and reply headers

Source: `migration-guide`.

When building a NATS record with custom headers, import the header factory from `@nats-io/nats-core`.

```typescript
import { headers } from '@nats-io/nats-core';
import { NatsRecordBuilder } from '@nestjs/microservices';

const messageHeaders = headers();
messageHeaders.set('x-version', '1.0.0');
const record = new NatsRecordBuilder({ id: 1 }).setHeaders(messageHeaders).build();
```

Source: `2026-10-nestjs-core-release-notes`.

In 12.3.0, Nest sends headers attached to an outgoing NATS record as native NATS message headers. [NATS record header fix](https://github.com/nestjs/nest/pull/18197)

Source: `2026-11-nestjs-core-release-notes-1`.

Starting in 12.6.1, a NATS server sends reply headers supplied as a plain object to `NatsRecordBuilder.setHeaders()`. [NATS reply headers](https://github.com/nestjs/nest/pull/18695)

### NATS handler queues and graceful shutdown

Source: `11.0.0`.

NATS queue groups can be set per handler. Enable graceful shutdown to give in-flight message handlers time to finish before the connection closes.

## MQTT connection attempts and shutdown

### MQTT server connection attempts

Source: `2026-09-nestjs-core-release-notes`.

In 12.0.2, set `maxConnectionAttempts` in the MQTT server transport options to cap its connection attempts. [MQTT server change](https://github.com/nestjs/nest/pull/17734)

```typescript
app.connectMicroservice({
  transport: Transport.MQTT,
  options: { maxConnectionAttempts: 5 },
});
```

### MQTT server reconnects after refusal

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, the MQTT server defaults `reconnectOnConnackError` to `true`, so it retries refused connection attempts. Set `options: { reconnectOnConnackError: false }` on the MQTT transport to restore the prior behavior. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

### MQTT shutdown with a disconnected broker

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.2, `close()` settles on both the MQTT client and server if the broker is gone, even while acknowledgements for in-flight packets such as QoS 1 messages are pending. [MQTT client shutdown](https://github.com/nestjs/nest/pull/18712) · [MQTT server shutdown](https://github.com/nestjs/nest/commit/514e3eb6eca6bc9b12ed5eee4a335a7b0b6e806c)

## TCP addresses, packet limits, and lifecycle

### TCP port allocation and packet-buffer limit

Source: `11.0.0`.

Set `options.port` to `0` on a TCP microservice to let the operating system choose the listening port. You can also cap the buffer used to assemble incoming packets.

### TCP listen address

Source: `2026-11-nestjs-core-release-notes-1`.

A TCP microservice with an empty or omitted `host` binds to localhost in 12.5.0 and 11.2.10. Set `options.host` to a specific interface for remote clients, or use `0.0.0.0` or `::` to bind to all interfaces. [TCP host default](https://github.com/nestjs/nest/commit/4196d3655df798662b138453268b1a7a0a870491) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### TCP transport lifecycle

Source: `2026-09-nestjs-core-release-notes`.

For TCP microservices, 12.0.3 bounds the memory retained per peer and destroys open sockets during server shutdown. In 12.1.1, TCP client event listeners survive reconnection. The 11.x line receives TCP transport hardening in 11.2.5.

### TCP packet and concurrency limits

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, `maxBufferSize` defaults to 16 Mi characters and applies per packet in both directions. The server's `maxConcurrentMessages` defaults to 1,000 per connection with `0` disabling it, and 11.2.10 also documents `messageReceiveTimeout` with a default of 300 seconds to receive a packet. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### TCP reply drain timeout

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, TCP servers disconnect peers that leave replies unread for `drainTimeout`, which defaults to 30 seconds. Set `drainTimeout: 0` to disable the timeout. Disconnection of stalled peers was also backported to 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

## Redis requests and wildcard subscriptions

### Pending Redis requests on disconnect

Source: `11.1.x-selected`.

Starting in 11.1.25, pending Redis transport requests fail if the connection closes before the reply arrives. Handle that failure through the request's error path.

### Redis replies with wildcard subscriptions

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.1.1, when Redis wildcards are enabled, the server uses the actual request channel to route its reply. [Redis wildcard reply fix](https://github.com/nestjs/nest/pull/17866)

### Redis wildcard channel length

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0, Redis servers cap the channel name of requests matched by a wildcard subscription at 1,024 characters. Set `maxWildcardChannelLength` to change the cap, or `0` to disable it. [Redis wildcard channel limit](https://github.com/nestjs/nest/commit/074dcf7c60fa7d508e21b7a435af668987bfb1b3)

## RabbitMQ exchanges, message limits, and acknowledgements

### RabbitMQ topic exchanges

Source: `11.1.x-selected`.

The RabbitMQ transport supports topic exchanges as of 11.1.0, so queues can receive messages whose routing keys match their binding patterns.

### RabbitMQ JSON message size

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, RabbitMQ uses `maxMessageSize` to cap messages and replies decoded as JSON. It defaults to 16 MiB. [RabbitMQ JSON decode limit](https://github.com/nestjs/nest/commit/da6b3fc5bc2f036501fac7501352d89c0aafcb8f) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### RabbitMQ negative acknowledgements on internal errors

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.1, set `options: { noAck: false, nackOnInternalError: true }` on a RabbitMQ server to negatively acknowledge messages when a handler throws an internal exception, excluding `RpcException`. Nest issues the nack without requeueing, so a configured dead-letter exchange receives the message. [RabbitMQ negative acknowledgement option](https://github.com/nestjs/nest/pull/18686)

### RabbitMQ negative acknowledgements after reconnect

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.2, the RabbitMQ server negatively acknowledges deliveries with no handler, an unserved routing key, or an oversized message on their original channel. This prevents a stale delivery tag from closing the replacement channel after reconnect. [RabbitMQ delivery channels](https://github.com/nestjs/nest/pull/18706)

### RabbitMQ fanout exchange default

Source: `2026-11-nestjs-core-release-notes-1`.

With `exchangeType: 'fanout'` and no `exchange`, a 12.6.1 RabbitMQ server asserts a fanout exchange named after its queue and binds to it, matching the client's publishing target. Startup fails if an exchange with that name already exists with another type. [RabbitMQ fanout binding](https://github.com/nestjs/nest/pull/18660)

## gRPC errors, streaming, and shutdown

### gRPC exception status mapping

Source: `12.0.0`.

Use `GrpcExceptionFilter` with status-specific exceptions to return the corresponding gRPC status codes to clients.

### gRPC internal error responses

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0, gRPC logs a native `Error` wrapped in an `RpcException` and answers `Internal server error`, preserving the error's numeric status code. If an RPC filter throws while handling a response stream, Nest logs the filter failure and sends the generic error. [gRPC exception handling](https://github.com/nestjs/nest/commit/2038bff4256540e2fc39fa0cae8e09d059988231) · [RPC filter failures](https://github.com/nestjs/nest/commit/515f99cfb67713993346fff55f789a717075335d)

### Logging unknown gRPC exceptions

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, `GrpcExceptionFilter` logs exceptions outside `RpcException` before returning gRPC status `UNKNOWN`. [gRPC exception logging](https://github.com/nestjs/nest/pull/18722)

### gRPC request-stream call options

Source: `2026-11-nestjs-core-release-notes-1`.

Starting in 12.4.0, Nest forwards call options such as deadlines for gRPC client calls that stream requests. In 12.5.0 and 11.2.10, a client request stream that emits `null` fails the call. [Streaming call options](https://github.com/nestjs/nest/pull/18392) · [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### gRPC stream flow control

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0 and 11.2.8, Nest pauses gRPC request streams while replies wait to be written and fails response streams that emit `null`. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### gRPC pending streaming responses

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, a gRPC server stream fails with `RESOURCE_EXHAUSTED` when unread replies exceed `maxPendingResponses`. The default is 1,000 and `0` disables the cap. [gRPC response limit](https://github.com/nestjs/nest/commit/ce6d44d858ee4f109516ea58d200c708b4c976a2) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### gRPC shutdown deadline

Source: `2026-11-nestjs-core-release-notes-1`.

From 12.6.0, gRPC server `gracefulShutdown` cancels calls that are still active when `gracePeriod` expires. Set `options: { gracefulShutdown: true, gracePeriod: 30_000 }` to wait 30 seconds instead of the default 10 seconds. [gRPC shutdown deadline](https://github.com/nestjs/nest/pull/18566)

## Kafka patterns, parsing, headers, and payloads

### Kafka regular-expression patterns

Source: `12.0.0`.

Kafka handlers can match topics with a `RegExp` in `@MessagePattern()` or `@EventPattern()`, for example `@EventPattern(/^orders[.]/)`.

### Kafka parser size limit

Source: `2026-10-nestjs-core-release-notes`.

Kafka’s `parser.maxMessageSize` defaults to 16 MiB after decompression in 12.2.0. The parser logs and skips larger messages. The parser size cap also landed in 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Kafka message headers

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, a Kafka message can carry up to 10,000 header values. Supply headers as an object, since top-level string or array values are dropped. Nest decodes reply headers as text. These header changes were also backported to 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Kafka record payloads and reply headers

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, an object containing `key` or `value` plus other properties is sent as the payload, and outgoing events and replies omit Kafka request/reply routing headers. In 12.5.1, Nest decodes each value in a repeated Kafka header. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10) · [Repeated header decoding](https://github.com/nestjs/nest/pull/18521)

### Kafka null payloads

Source: `2026-10-nestjs-core-release-notes`.

In 12.1.3, Kafka tombstone records preserve their null payload. In 12.3.0, Kafka request observables complete without emitting an extra trailing `null`. [Tombstone serialization](https://github.com/nestjs/nest/pull/18085) · [Kafka request completion](https://github.com/nestjs/nest/pull/18249)

## WebSocket adapters, gateways, and resource limits

### WebSocket error causes

Source: `11.0.0`.

WebSocket errors can carry a cause, so an error translated for a gateway can retain its underlying error.

### Custom message parsing in the ws adapter

Source: `11.0.0`.

The `ws` adapter lets you supply a parser for incoming messages when clients use a custom message format.

### WebSocket adapter registration warning

Source: `11.1.x-selected`.

Starting in 11.1.24, Nest warns when a WebSocket adapter is registered too late. Register the adapter before application initialization.

### Request-scoped WebSocket providers

Source: `12.0.0`.

Gateways support request-scoped providers. Inject the socket into those providers with `@Inject(REQUEST)`.

### WebSocket disconnect reason

Source: `12.0.0`.

A gateway's `handleDisconnect` hook can receive the disconnect reason along with the socket.

### Socket.IO handler failures

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.0.2, a throwing Socket.IO handler leaves the message stream open for subsequent messages. [Socket.IO stream fix](https://github.com/nestjs/nest/pull/17666)

### Socket.IO disconnect hooks

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, gateways sharing a Socket.IO server handle each disconnect once, including when a `handleDisconnect` hook disconnects other clients. [Shared Socket.IO disconnect handling](https://github.com/nestjs/nest/pull/18745)

### WebSocket message concurrency

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, `IoAdapter` and `WsAdapter` accept `maxConcurrentMessages`, which caps concurrent message handling at 1,000 per client by default. Set it to `Infinity` for unlimited concurrency. The per-client cap was also backported to 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### WebSocket payload limit

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, `WsAdapter` closes a connection with code 1009 if a message exceeds `maxPayload`, which defaults to 1 MB, down from 100 MB. A gateway's `maxPayload` takes precedence over the adapter setting, and `0` disables the limit. [WebSocket payload limit](https://github.com/nestjs/nest/commit/109e52cd9be3cbd59b9a146303f8af754226b9be) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Socket.IO message queue limit

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, `IoAdapter` takes `maxWaitingMessages`, which caps the messages waiting for a handler per client and event. It defaults to 10,000, and `Infinity` disables the cap. [Socket.IO queue limit](https://github.com/nestjs/nest/commit/c98b5f782e06c0beb672ebdb8b285cc5beeaaee7) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Gateway server configuration

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, startup fails if gateways on a shared port specify different hosts or a gateway sets a `verifyClient` or `allowRequest` check the shared server cannot invoke. A gateway in a standalone microservice needs an explicit port to listen. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Gateway connection lifecycle

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, gateways on a dedicated port drop connections until `onApplicationBootstrap()` completes. In 12.6.0 gateways start rejecting new clients as soon as the application starts closing. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10) · [Shutdown connection handling](https://github.com/nestjs/nest/pull/18588)

### Gateway path normalization

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, gateways that differ only by leading or trailing slashes in their `path`, such as `events` and `/events/`, share a server. [Gateway path comparison](https://github.com/nestjs/nest/pull/18728)

### Graceful shutdown for WsAdapter

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.0, opt in with `new WsAdapter(app, { gracefulShutdown: true, gracePeriod: 10_000 })`. The adapter rejects new connections and ignores new messages during shutdown, gives active handlers and pending replies up to `gracePeriod` milliseconds, and closes sockets with code 1001. The default grace period is 10 seconds. [WebSocket shutdown](https://github.com/nestjs/nest/pull/18589)

## Lifecycle instrumentation

### Lifecycle observability

Source: `12.0.0`.

Pass the `@nestjs/observe` instrument to `NestFactory.create()` to opt in to instrumentation for HTTP, GraphQL, gRPC, microservices, queue consumers, and cron jobs. `nest new --observe` and `nest upgrade --observe` can configure it.

```typescript
export const { ObserveModule, ObserveInstrument } = createObserveModule();
const app = await NestFactory.create(AppModule, { instrument: ObserveInstrument });
```

### Observe credentials and service ID

Source: `12`.

Add `ObserveModule.forRoot()` to the application module's `imports` and supply the app key, secret, and service ID.

```typescript
ObserveModule.forRoot({
  appKey: process.env.OBSERVE_APP_KEY,
  appSecret: process.env.OBSERVE_APP_SECRET,
  serviceId: 'cats-app',
})
```

### Observe startup on 11.2

Source: `github-releases`.

Core 11.2.2 fixes an application startup failure when using `ObserveInstrument` on the 11.2 line.

## Structured logging and redaction

### Structured logger parameters

Source: `12.0.0`.

`ConsoleLogger` puts a plain object after the message into the same log entry, as in `logger.log('User created', { userId: 1 })`. JSON mode nests the fields under `params` by default. Set `flattenParams: true` to put them at the top level or `structuredParams: false` to restore separate records.

### JSON log colors

Source: `11-announcement`.

`ConsoleLogger` turns colors off by default in JSON mode. Set `colors: true` to enable colors for local development.

```typescript
import { ConsoleLogger } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';

const app = await NestFactory.create(AppModule, {
  logger: new ConsoleLogger({ json: true, colors: true }),
});
```

### JSON log record limit

Source: `2026-10-nestjs-core-release-notes`.

`ConsoleLogger` in JSON mode truncates records above about one million characters in 12.2.0 and 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### ConsoleLogger redaction of web objects and suppressed errors

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.1, `ConsoleLogger`'s `redact` option covers entries in `Headers`, `URLSearchParams`, and `FormData`, credentials and query parameters in `URL`, and the `error` and `suppressed` fields of `SuppressedError`. JSON logging also serializes both `SuppressedError` fields. [12.6.1 release notes](https://github.com/nestjs/nest/releases/tag/v12.6.1)

## Health indicators

### Terminus custom health indicator results

Source: `11.0-migration`.

Inject `HealthIndicatorService` from `TerminusModule` and return the result of `check(key).up()` or `check(key).down()`. A down result can carry a metadata object or a message string. The legacy `HealthIndicator` and `HealthCheckError` are deprecated and scheduled for removal in the next major version.

```typescript
import { Injectable } from '@nestjs/common';
import { HealthIndicatorService } from '@nestjs/terminus';

@Injectable()
export class QueueIndicator {
  constructor(private readonly health: HealthIndicatorService) {}

  check(key: string, pending: number) {
    const indicator = this.health.check(key);
    if (pending > 100) {
      return indicator.down({ pending });
    }
    return indicator.up();
  }
}
```

### Transient Terminus indicators in snapshot mode

Source: `11.1.x-selected`.

Version 11.1.23 restores lazy construction of transient Terminus health indicators in snapshot mode. Versions 11.1.20 through 11.1.22 eagerly constructed them.
