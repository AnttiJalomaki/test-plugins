# Inputs and Ingestion

## HTTP listeners and ingestion responses

### Shared HTTP input listener settings[^batch-1]

The `http`, `splunk`, `elasticsearch`, `opentelemetry`, and `prometheus_remote_write` inputs share the `http_server.*` settings: `http2`, `buffer_chunk_size`, `buffer_max_size`, `max_connections`, `workers`, `ingress_queue_event_limit`, and `ingress_queue_byte_limit`. Legacy per-plugin names such as `http2`, `buffer_chunk_size`, and `buffer_max_size` remain aliases.

```yaml
pipeline:
  inputs:
    - name: http
      http_server.workers: 2
      http_server.max_connections: 128
```

### HTTP/2 input default in 3.0[^batch-2]

The `opentelemetry`, `splunk`, `elasticsearch`, and `http` inputs accept both HTTP/1.1 and HTTP/2 by default. Set `http2 off` in the affected input section if a client, reverse proxy, or load balancer has trouble with HTTP/2.

### Compressed HTTP requests[^batch-3]

The `http` input can receive request bodies compressed with gzip or Zstandard.

### Client addresses on HTTP input records[^batch-1]

Enable `add_remote_addr` on the `http` input to copy the client address from `X-Forwarded-For` into each record. Set `remote_addr_key` to choose the record field.

```yaml
pipeline:
  inputs:
    - name: http
      add_remote_addr: true
      remote_addr_key: client_ip
```

### HTTP ingestion response behavior[^batch-4]

HTTP-based inputs preserve busy and ingestion-error responses more consistently under worker load. The `http`, `splunk`, and `elasticsearch` inputs also preserve response statuses more reliably when handling payload errors.

### HTTP input readiness endpoint[^batch-5]

The `http` input can serve an optional `GET /health` endpoint on its ingestion listener. Use it for load balancer or orchestrator readiness probes.

### Fragmented HTTP/1 header limits in 5.2.0[^batch-6]

The shared HTTP server has configurable limits for parsing fragmented HTTP/1 request headers.

## OpenTelemetry decoding and formats

### OpenTelemetry input formats and limits[^batch-3]

The `opentelemetry` input accepts OTLP JSON traces and handles compressed gRPC messages. The maximum gRPC message size is 16 MB.

### OTLP/HTTP JSON ingestion[^batch-1]

The `opentelemetry` input supports stable metrics ingestion in OTLP/HTTP JSON and improves validation and error reporting for JSON traces.

### OpenTelemetry null handling[^batch-7]

OpenTelemetry conversion represents null variant values as empty strings. The `opentelemetry` input also handles OTLP log records with a null body.

### OpenTelemetry ID validation[^batch-8]

OpenTelemetry decoding now applies stricter validation to log and trace IDs.

### Signed OpenTelemetry log body integers in 5.1.3[^batch-9]

The `opentelemetry` input preserves signed 64-bit integers in log bodies, including negative values.

## Tail, multiline, and Docker parsing

### Tail startup position in 1.6[^batch-2]

By default, the `tail` input starts at the end of files found at startup and reads files it discovers later, including after rotation, from the beginning. Set `read_from_head` to `true` to read existing files from the beginning at startup.

### Tail input Unicode encoding[^batch-3]

The `tail` input adds Unicode encoding support for log files that need transcoding during ingestion.

### Tail long-line truncation[^batch-8]

The `tail` input can truncate overlong log lines and ingest the portion that fits.

### Multiline buffer limits[^batch-10]

Multiline parsing can truncate a buffered record at a size limit. Metrics and diagnostics are available for multiline processing.

### Multiline buffer limits for equality and suffix matching in 5.1.4[^batch-9]

Fluent Bit enforces `multiline_buffer_limit` for `EQ` and `ENDSWITH` multiline parsers.

### Multiline JSON objects in 5.1.2[^batch-11]

Fluent Bit adds a built-in multiline parser for JSON objects that span multiple lines.

### Docker JSON parser in 1.2[^batch-2]

When upgrading the Docker JSON log parser to 1.2, remove the old decoder directives. The parser can read Docker logs with these settings.

```ini
[PARSER]
    Name        docker
    Format      json
    Time_Key    time
    Time_Format %Y-%m-%dT%H:%M:%S.%L
    Time_Keep   On
```

## Network and message inputs

### Line-delimited TCP and UDP parsing[^batch-5]

The `tcp` and `udp` inputs can apply a parser to each line-delimited record, allowing structured payloads such as newline-delimited JSON to be parsed as they arrive.

### TCP source address on exception paths[^batch-5]

When `source_address_key` is configured, the `tcp` input preserves that field on exception paths that still emit a record.

### Syslog octet-counted framing[^batch-8]

The `syslog` input accepts octet-counted framing, in which a byte-length prefix marks how much data belongs to each message.

### Forward payloads with multiple metrics contexts in 5.1.2[^batch-11]

The `forward` input ingests every metrics context in a payload that carries multiple contexts.

### MQTT QoS 2 and subscription responses in 5.2.1[^batch-6]

The `mqtt` input completes the QoS 2 publish handshake and responds to `SUBSCRIBE` packets.

### Input pause and resume[^batch-10]

Input plugins including `tcp`, `event_type`, and `splunk` now support pause and resume.

## Windows events and systemd journals

### Windows event-log timestamps[^batch-7]

The `winevtlog` input automatically detects daylight saving time when converting event timestamps.

### Windows event text rendering[^batch-4]

The `winevtlog` input can render collected Windows events as text.

### Windows EventData maps in 5.0.10[^batch-11]

When EventData key-value mapping is enabled, the `winevtlog` input enriches emitted records with a map of named event data fields.

### Missing Windows event channels in 5.1.2[^batch-11]

With `ignore_missing_channels` enabled, `winevtlog` handles the case where every configured channel is missing without crashing.

### Systemd journal namespaces in 5.1.2[^batch-11]

The `systemd` input can collect logs from a systemd journal namespace.

## Kubernetes event cursors

### Kubernetes events database controls[^batch-1]

The Kubernetes events input exposes `db.journal_mode` and `db.locking` to control journaling and access to the SQLite database that persists the event cursor.

[^batch-1]: 5.0-guide.
[^batch-2]: upgrade-notes.
[^batch-3]: 4.0.0.
[^batch-4]: 5.0.0.
[^batch-5]: 5.0.4.
[^batch-6]: 2026-11-fluent-fluent-bit-release-notes.
[^batch-7]: 4.0.6.
[^batch-8]: 4.2.0.
[^batch-9]: 2026-10-fluent-fluent-bit-release-notes.
[^batch-10]: 4.1.0.
[^batch-11]: 2026-09-fluent-fluent-bit-release-notes.
