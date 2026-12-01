# Networking, Servers, and Observability

## Servers and request lifecycles

### Automatic serving (2.4.0)

`DENO_AUTO_SERVE` enables automatic serving for an entry point with a default `fetch` handler.

### Connection information in `deno serve` (2.0.0)

A default export's `fetch` handler receives a second argument with connection information, including `remoteAddr`.

```ts
export default {
  fetch(_request: Request, info: Deno.ServeHandlerInfo) {
    return Response.json(info.remoteAddr);
  },
};
```

### Content length on streaming HTTP responses (2.9.6)

Deno truncates a streaming response at its declared `Content-Length`. If the stream's byte count is unknown, let the server choose how to frame the response. [Release change](https://github.com/denoland/deno/pull/36496)

### Default server address (2.3-guide)

Set `DENO_SERVE_ADDRESS` to supply the default `host:port` for `deno serve`, as in `DENO_SERVE_ADDRESS=127.0.0.1:8000 deno serve main.ts`.

### Error handling for invalid async responses (2.9.6)

`Deno.serve()` calls `onError` when an async handler resolves to an invalid response. [Release change](https://github.com/denoland/deno/pull/36437)

### Explicit content length on HEAD responses (2.9.2)

Deno preserves an explicit `Content-Length` on a `HEAD` response, so a handler can advertise the corresponding `GET` body length. [Release change](https://github.com/denoland/deno/pull/35728)

### HTTP response stream chunks (2.9.2)

Streamed HTTP response bodies must emit `Uint8Array` chunks. Pipe a string stream through `new TextEncoderStream()` before passing it to `Response`. [Release change](https://github.com/denoland/deno/pull/35783)

### Reading a request body after responding (2.9.6)

Sending a response from `Deno.serve()` no longer closes the incoming request body stream. Code can continue reading that body after the response has been sent. [Release change](https://github.com/denoland/deno/pull/36629)

### Request cancellation and successful-response abort behavior

**2.9.5:** To opt into the new HTTP request abort behavior at the project level, set `{"unstable": ["no-legacy-abort"]}` in `deno.json`. [Release change](https://github.com/denoland/deno/pull/36312)

**2.9-guide:** Relying on `Deno.serve()` aborting `request.signal` after a successful response now triggers a one-time deprecation warning. Run with `--unstable-no-legacy-abort` to opt into the new behavior where a successful response leaves the signal unaborted.

**2.1-guide:** A canceled incoming request in `Deno.serve()` now triggers its abort signal, so a handler can observe `request.signal` to stop request-specific work.

### Response compression: opt-in, encoding selection, and content types

**2.9.6:** With automatic response compression enabled, responses with `Content-Type: text/x-component` are eligible for compression. [Release change](https://github.com/denoland/deno/pull/36450)

**2.9-guide:** Automatic response compression in `Deno.serve()` is off by default. Set `DENO_SERVE_AUTOMATIC_COMPRESSION=1` process-wide or enable it when creating a server.

```ts
Deno.serve({ automaticCompression: true }, () => new Response("Hello"));
```

**2.1.0:** Deno's HTTP server prefers Brotli when a client sends `Accept-Encoding: gzip, deflate, br, zstd`.

### Response instances in HTTP handlers (2.8.2)

Return a `Response` instance from `Deno.serve()` handlers and pass a `Response` instance to `respondWith()`. Both reject plain objects that only resemble a response.

### Server shutdown (2.9.0)

`Deno.serve()` closes active WebSockets during shutdown. The `deno serve` command shuts down cleanly on `SIGTERM` and `SIGINT`. [WebSocket shutdown](https://github.com/denoland/deno/pull/35105) [CLI shutdown](https://github.com/denoland/deno/pull/32862)

### Server startup callback (2.4-guide)

The default export used by `deno serve` can define `onListen()` to run code with the bound address when the server starts.

```ts
export default {
  fetch: () => new Response("OK"),
  onListen({ hostname, port }) {
    console.log(`Listening on ${hostname}:${port}`);
  },
} satisfies Deno.ServeDefaultExport;
```

### Server startup output (2.0.0)

Deno writes the server's `Listening on` message to stderr. Read stderr when a script waits for this message to detect server readiness.

### TCP listener backlog (2.5-guide)

The default TCP backlog is now 511. Set `tcpBacklog` on `Deno.listen()`, `Deno.listenTls()`, or `Deno.serve()` to change the queue size, for example `Deno.serve({ port: 4600, tcpBacklog: 4096 }, () => new Response("OK"))`.

## HTTP clients, TLS, proxies, and WebSockets

### Additional CA certificates (2.8-guide)

Set `NODE_EXTRA_CA_CERTS` to load additional CAs into the root store used by `fetch()`, `Deno.connectTls()`, `node:https`, and `node:tls`.

### Canceling a TCP connection attempt (2.3.0)

Pass an abort signal to `Deno.connect()` to cancel a pending connection. For a one-second timeout, use `await Deno.connect({ hostname: "127.0.0.1", port: 8080, signal: AbortSignal.timeout(1000) })`.

### Canceling TCP connections during DNS resolution (2.9.2)

An abort signal passed to `Deno.connect()` can cancel the connection attempt while the hostname is still resolving. [Release change](https://github.com/denoland/deno/pull/35729)

### Fetch headers after decompression (2.9.0)

`fetch()` preserves the original `Content-Encoding` and `Content-Length` on automatically decompressed responses. The length header can describe the encoded payload while the body exposes decoded bytes. [Release change](https://github.com/denoland/deno/pull/35124)

### Fetch method casing (2.5.0)

`fetch()` uppercases recognized methods such as `get` and preserves the casing of custom methods.

### Fetch over Unix sockets and vsock (2.4-guide)

Route `fetch()` through a custom client with a socket proxy. For vsock, use `proxy: { transport: "vsock", cid: 2, port: 80 }` in place of the Unix proxy.

```ts
const client = Deno.createHttpClient({
  proxy: { transport: "unix", path: "/path/to/service.sock" },
});
await fetch("http://localhost/ping", { client });
```

### Fetch request priority (2.8.3)

Pass a priority hint through `RequestInit`, as in `fetch("https://example.com/data", { priority: "low" })`.

### Fetch retries after transport errors (2.9.6)

`fetch()` only retries transport errors on connections reused from its pool. A transport error on a newly opened connection is returned to the caller. [Release change](https://github.com/denoland/deno/pull/36415)

### Fetch transport errors (2.9.2)

Transport failures reject `fetch()` with a Node-compatible `TypeError` whose message is `fetch failed`. [Release change](https://github.com/denoland/deno/pull/35618)

### HTTP/2 client header list limits

**2.9.6:** The fetch client's default HTTP/2 `SETTINGS_MAX_HEADER_LIST_SIZE` is now 256 KB. [Release change](https://github.com/denoland/deno/pull/36558)

**2.9.3:** Set `http2MaxHeaderListSize` on `Deno.createHttpClient()` to set the HTTP/2 header list size limit for requests using that client. [Release change](https://github.com/denoland/deno/pull/33194)

```ts
const client = Deno.createHttpClient({ http2MaxHeaderListSize: 64 * 1024 });
await fetch("https://example.com", { client });
client.close();
```

### Origin checks for fetch redirect headers (2.9.5)

`fetch()` strips redirect-sensitive headers when a redirect crosses origins. A change to the scheme, host, or port crosses that boundary. [Release change](https://github.com/denoland/deno/pull/36361)

### Proxy settings for WebSockets (2.6-guide)

Pass a custom HTTP client as `httpClient` in the `WebSocket` constructor to use its proxy settings.

```ts
const client = Deno.createHttpClient({
  proxy: { url: "http://proxy.example.com:8080" },
});
const socket = new WebSocket("wss://api.example.com/socket", { httpClient: client });
```

### Restricted Fetch ports (2.8.3)

`fetch()` rejects destinations on the Fetch Standard's blocked-port list, even when network permissions allow the host.

### Socket proxies from the environment (2.5-guide)

`fetch()` can pick up Unix socket and vsock proxy settings from environment variables. [Proxy change](https://github.com/denoland/deno/pull/30377)

### Source address for custom HTTP clients (2.3.0)

Set `localAddress` to bind outgoing connections to a local IP, as in `Deno.createHttpClient({ localAddress: "127.0.0.1" })`.

### Stable custom HTTP clients (2.0.0)

`Deno.createHttpClient()` and the `client` option to `fetch()` are stable. Pass a custom client with `fetch(url, { client })` to use its HTTP or TLS settings for the request.

### Streaming fetch request bodies (2.1-guide)

`fetch()` accepts an async iterable as a request body, so an async generator can supply the chunks.

### TLS hostname verification (2.5-guide)

TLS clients can disable hostname verification for development and testing. [TLS change](https://github.com/denoland/deno/pull/30409)

### TLS listener addresses (2.9.0-update-2)

The address exposed by `Deno.listenTls()` includes `transport: "tcp"`, so code can dispatch on `listener.addr.transport`. [Release change](https://github.com/denoland/deno/pull/35258)

### TLS session key logging (2.7-guide)

`SSLKEYLOGFILE=./keys.log deno run --allow-net main.ts` writes TLS session keys to a file for debugging the program’s encrypted traffic.

### TLS trust for eMudhra certificate authorities (2026-10-deno-release-notes)

Deno now distrusts the compromised eMudhra certificate authorities. TLS connections that relied on those authorities can fail certificate verification. [Release change](https://github.com/denoland/deno/pull/37046)

### WebSocket error details (2.1.0)

WebSocket `ErrorEvent` objects now populate their `error` property.

### WebSocket handshake headers (2.5-guide)

In Deno, pass a `headers` option in the second constructor argument to send headers with the opening handshake.

```ts
const socket = new WebSocket("wss://api.example.com/socket", {
  headers: new Headers({ "X-Request-ID": "demo" }),
});
```

## OpenTelemetry instrumentation and exporters

### Incoming HTTP trace context (2026-09-denoland-deno-release-notes)

Tracing in `Deno.serve()` reads the incoming `traceparent` header case-insensitively. [Release change](https://github.com/denoland/deno/pull/36840)

### Node HTTP/2 instrumentation (2.8.3)

Deno's OpenTelemetry integration automatically instruments `node:http2`.

### OpenTelemetry attribute value length (2.9.2)

Set `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT=256` to cap the length of OpenTelemetry string attribute values. [Release change](https://github.com/denoland/deno/pull/35068)

### OpenTelemetry console exporter (2.8-guide)

With `OTEL_DENO=true`, set `OTEL_EXPORTER_OTLP_PROTOCOL=console` to print spans, logs, and metrics to stderr.

### OpenTelemetry enablement and stability

**2.4-guide:** Drop `--unstable-otel` from launch commands. Set `OTEL_DENO=1` to enable instrumentation, as in `OTEL_DENO=1 deno run --allow-net server.ts`.

**2.2-guide:** Run `OTEL_DENO=true deno run --unstable-otel --allow-net server.ts` with an OTLP endpoint to export logs, metrics, and traces. Deno instruments `console.log()`, `Deno.serve()`, and `fetch()` and supports custom metrics and spans through `npm:@opentelemetry/api`.

**2.1.0:** Deno can export OpenTelemetry traces. This release removes the runtime's public OpenTelemetry trace API.

### OpenTelemetry events and instrumentation (2.3-guide)

The built-in integration supports span events through `span.addEvent("cache_miss", { key: "settings" })` and span context propagation between services. It also collects traces and metrics for `node:http` client requests as well as V8 runtime metrics.

### OpenTelemetry for cron jobs (2.7-guide)

With OpenTelemetry enabled, each `Deno.cron` invocation produces a span with the job name and execution status.

### OpenTelemetry over gRPC (2.8-guide)

Set `OTEL_DENO=true OTEL_EXPORTER_OTLP_PROTOCOL=grpc OTEL_EXPORTER_OTLP_ENDPOINT=https://otel.example.com:4317` before starting Deno to send OTLP data to a gRPC collector.

### OpenTelemetry over vsock (2.5-guide)

Deno's OpenTelemetry exporter supports vsock transport for sending telemetry from virtualized environments. [Telemetry change](https://github.com/denoland/deno/pull/30001)

### OpenTelemetry sampling and span limits (2.8.3)

Set `OTEL_TRACES_SAMPLER` to choose a trace sampler, for example `OTEL_TRACES_SAMPLER=always_off`. Use `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT` and `OTEL_SPAN_EVENT_COUNT_LIMIT` to cap attributes and events per span.

### V8 heap size in Prometheus (2.3.0-update-2)

Query `v8js_memory_heap_size_bytes` in Prometheus to track the Deno runtime's V8 heap size over time. [Release notes](https://deno.com/blog/v2.3#v8-js-engine-metrics)

## Connections, datagrams, and experimental transports

### Closing connections with pending reads (2.9.0)

Closing a TCP, Unix socket, or vsock connection cancels its pending reads. [Release change](https://github.com/denoland/deno/pull/35294)

### Datagram bind address (2.8-guide)

`Deno.listenDatagram()` defaults its hostname to `0.0.0.0`.

### Dual-stack connection selection (2.9-guide)

`Deno.connect()` and `Deno.connectTls()` race IPv6 and IPv4 by default. Set `autoSelectFamily: false` to opt out or set `autoSelectFamilyAttemptDelay` to change the 250 ms default stagger.

### Experimental WebTransport and QUIC (2.2-guide)

Use `--unstable-net` for `WebTransport`, `Deno.connectQuic()`, and `Deno.QuicEndpoint`. A WebTransport client connects to an HTTPS URL, and a server can upgrade incoming QUIC connections from an endpoint configured with TLS and the `h3` ALPN protocol.

```js
const endpoint = new Deno.QuicEndpoint({ hostname: "localhost", port: 8000 });
const listener = endpoint.listen({
  cert: Deno.readTextFileSync("my_cert.crt"),
  key: Deno.readTextFileSync("my_cert.key"),
  alpnProtocols: ["h3"],
});
for await (const conn of listener) {
  const session = await Deno.upgradeWebTransport(conn);
  await session.ready;
  void session.datagrams.readable.pipeTo(session.datagrams.writable);
}
```

### Fetch DNS resolver for embedders (2.1.0)

Rust embedders can select `hickory_dns_resolver` for DNS resolution in Deno's fetch extension. The default resolver is `GaiResolver`.

### Linux virtual sockets (2.3-guide)

Deno programs on Linux can communicate over vsock.

### QUIC early data (2.8.2)

QUIC connections support 0-RTT early data again.

### QUIC listener iteration (2.5.0)

The unstable `Deno.QuicListener` async iterator now yields `Deno.QuicIncoming` objects. Treat each value as an incoming connection request.

### Scoped IPv6 connections (2.6.0)

`Deno.connect()` accepts IPv6 zone indices in hostnames. For a link-local address on interface index 2, use `await Deno.connect({ hostname: "fe80::1%2", port: 8080 })`.

### Unsupported records in DNS `ANY` queries (2.9.6)

Deno skips unsupported record types in DNS `ANY` responses and returns the supported records. [Release change](https://github.com/denoland/deno/pull/36650)
