# Inputs, Parsing, and Enrichment

## HTTP ingestion and readiness

### Compressed HTTP requests (4.0.0)

The `http` input can receive request bodies compressed with gzip or Zstandard.

### Client addresses on HTTP input records (5.0-guide)

Enable `add_remote_addr` on the `http` input to copy the client address from `X-Forwarded-For` into each record. Set `remote_addr_key` to choose the record field.

```yaml
pipeline:
  inputs:
    - name: http
      add_remote_addr: true
      remote_addr_key: client_ip
```

### HTTP ingestion response behavior (5.0.0)

HTTP-based inputs preserve busy and ingestion-error responses more consistently under worker load. The `http`, `splunk`, and `elasticsearch` inputs also preserve response statuses more reliably when handling payload errors.

### HTTP input readiness endpoint (5.0.4)

The `http` input can serve an optional `GET /health` endpoint on its ingestion listener. Use it for load balancer or orchestrator readiness probes.

### Splunk HEC authentication responses (5.0.9)

The `splunk` input returns Splunk-compatible HTTP `401` or `403` responses for missing, malformed, or invalid HEC authentication.

## OpenTelemetry ingestion and conversion

### OpenTelemetry input formats and limits (4.0.0)

The `opentelemetry` input accepts OTLP JSON traces and handles compressed gRPC messages. The maximum gRPC message size is 16 MB.

### OTLP/HTTP JSON ingestion (5.0-guide)

The `opentelemetry` input supports stable metrics ingestion in OTLP/HTTP JSON and improves validation and error reporting for JSON traces.

### OpenTelemetry null handling (4.0.6)

OpenTelemetry conversion represents null variant values as empty strings. The `opentelemetry` input also handles OTLP log records with a null body.

### OpenTelemetry ID validation (4.2.0)

OpenTelemetry decoding now applies stricter validation to log and trace IDs.

### Signed OpenTelemetry log body integers in 5.1.3 [^october-notes]

The `opentelemetry` input preserves signed 64-bit integers in log bodies, including negative values.

## Tail file ingestion

### Tail startup position in 1.6 [^upgrade-notes]

By default, the `tail` input starts at the end of files found at startup and reads files it discovers later, including after rotation, from the beginning. Set `read_from_head` to `true` to read existing files from the beginning at startup.

### Tail input Unicode encoding (4.0.0)

The `tail` input adds Unicode encoding support for log files that need transcoding during ingestion.

### Tail long-line truncation (4.2.0)

The `tail` input can truncate overlong log lines and ingest the portion that fits.

### Tail skipped-lines counter (5.0.0)

The `tail` input exposes a counter for skipped log lines.

## Parsing and multiline records

### Docker JSON parser in 1.2 [^upgrade-notes]

When upgrading the Docker JSON log parser to 1.2, remove the old decoder directives. The parser can read Docker logs with these settings.

```ini
[PARSER]
    Name        docker
    Format      json
    Time_Key    time
    Time_Format %Y-%m-%dT%H:%M:%S.%L
    Time_Keep   On
```

### Multiline buffer limits (4.1.0)

Multiline parsing can truncate a buffered record at a size limit. Metrics and diagnostics are available for multiline processing.

### Multiline buffer limits for equality and suffix matching in 5.1.4 [^october-notes]

Fluent Bit enforces `multiline_buffer_limit` for `EQ` and `ENDSWITH` multiline parsers.

### Multiline JSON objects in 5.1.2 [^september-notes]

Fluent Bit adds a built-in multiline parser for JSON objects that span multiple lines.

### Line-delimited TCP and UDP parsing (5.0.4)

The `tcp` and `udp` inputs can apply a parser to each line-delimited record, allowing structured payloads such as newline-delimited JSON to be parsed as they arrive.

### TCP source address on exception paths (5.0.4)

When `source_address_key` is configured, the `tcp` input preserves that field on exception paths that still emit a record.

### Syslog octet-counted framing (4.2.0)

The `syslog` input accepts octet-counted framing, in which a byte-length prefix marks how much data belongs to each message.

## Windows event logs

### Windows event-log timestamps (4.0.6)

The `winevtlog` input automatically detects daylight saving time when converting event timestamps.

### Windows event text rendering (5.0.0)

The `winevtlog` input can render collected Windows events as text.

### Windows EventData maps in 5.0.10 [^september-notes]

When EventData key-value mapping is enabled, the `winevtlog` input enriches emitted records with a map of named event data fields.

### Missing Windows event channels in 5.1.2 [^september-notes]

With `ignore_missing_channels` enabled, `winevtlog` handles the case where every configured channel is missing without crashing.

## Journal, Forward, and MQTT inputs

### Systemd journal namespaces in 5.1.2 [^september-notes]

The `systemd` input can collect logs from a systemd journal namespace.

### Forward payloads with multiple metrics contexts in 5.1.2 [^september-notes]

The `forward` input ingests every metrics context in a payload that carries multiple contexts.

### MQTT QoS 2 and subscription responses in 5.2.1 [^november-notes]

The `mqtt` input completes the QoS 2 publish handshake and responds to `SUBSCRIBE` packets.

## Internal logs and telemetry enrichment

### Internal logs input (5.0-guide)

Add `- name: fluentbit_logs` to the YAML input list to route Fluent Bit's internal logs through the pipeline as structured records.

### Local Kubernetes metadata for internal logs (5.0.9)

The `kubernetes` filter can enrich Fluent Bit's internal log records from local Kubernetes metadata. Set `kube_namespace_file` when the namespace file is mounted at a custom path.

```ini
[FILTER]
    Name                kubernetes
    Match               internal.*
    kube_namespace_file /etc/fluent-bit/pod-namespace
```

### Tail tag expansion and Kubernetes metadata in 1.1 [^upgrade-notes]

Fluent Bit 1.1 restores absolute-path expansion of `*` in Tail tags after 1.0.x used the basename. For Kubernetes metadata lookup, set `Kube_Tag_Prefix` to the literal part of the Tail tag before `*` followed by the monitored directory with slashes converted to dots, as shown below.

```ini
[INPUT]
    Name tail
    Path /var/log/containers/*.log
    Tag  kube.*

[FILTER]
    Name            kubernetes
    Match           kube.*
    Kube_Tag_Prefix kube.var.log.containers.
```

### Kubernetes owner references (4.0.0)

The `kubernetes` filter can include a pod's owner references in the enriched record so downstream processing can use pod ownership metadata.

### EKS environment detection (4.2.0)

The `kubernetes` filter uses the service account issuer to help detect EKS environments.

### Kubernetes namespace exclusion in 5.1.2 [^september-notes]

The `kubernetes` filter supports namespace-based exclusion.

### Trailing line breaks in Kubernetes bearer tokens in 5.2.1 [^november-notes]

The `kubernetes` filter trims trailing line breaks from bearer tokens before using them.

### Kubernetes events database controls (5.0-guide)

The Kubernetes events input exposes `db.journal_mode` and `db.locking` to control journaling and access to the SQLite database that persists the event cursor.

### Telemetry entity attributes (4.0.6)

The `aws` filter sends entity attributes that let downstream systems associate telemetry with the originating entity.

## Host and application metrics

### Prometheus text-file input (4.0.6)

Use the `prometheus_textfile` input to collect metrics that local jobs write in Prometheus text exposition format. File globbing also works on Windows.

### Prometheus text payloads with multiple metric contexts in 5.2.0 [^november-notes]

The `prometheus_textfile` input ingests every metric context from text payloads that produce multiple contexts.

### NGINX metrics scrape interval (4.0.6)

The `nginx_exporter_metrics` input defaults to a `5s` scrape interval. Set `scrape_interval` to change how often it polls NGINX.

```yaml
pipeline:
  inputs:
    - name: nginx_exporter_metrics
      scrape_interval: 10s
```

### Linux netstat metrics (4.2.0)

The `node_exporter_metrics` input adds a Linux `netstat` collector.

### macOS Node Exporter collectors in 5.1.2 [^september-notes]

The `node_exporter_metrics` input supports the `stat` and `thermal_zone` collectors on macOS.

### Node Exporter networking metric expiry in 5.1.2 [^september-notes]

The `node_exporter_metrics` input expires stale networking metrics.

### Node Exporter error log levels in 5.0.10 [^september-notes]

The `node_exporter_metrics` input supports adjusting the log level used when reporting collector errors.

### Node Exporter startup scrape in 5.2.0 [^november-notes]

Set `scrape_on_start` on a `node_exporter_metrics` input to control whether it scrapes immediately at startup.

```yaml
pipeline:
  inputs:
    - name: node_exporter_metrics
      scrape_on_start: true
```

### Windows exporter metrics (4.0.6)

The `windows_exporter_metrics` input aligns its Prometheus metric names with upstream `windows_exporter` and adds TCP `connection_state` metrics. Check metric names used by existing queries and alerts when upgrading.

### Custom Windows performance counters (5.0.9)

Use `PerformanceCounter` entries in the `windows_exporter_metrics` input to collect user-defined Windows performance counters. Set `collector.performancecounter.scrape_interval` to scrape those counters on their own schedule.

### AMD GPU metrics (4.1.0)

Fluent Bit adds a metrics collector for AMD GPUs.

### OpenSSL TLS tracing with eBPF (5.0.9)

The `ebpf` input can trace OpenSSL TLS handshakes, reads, writes, and shutdowns through uprobes.

### Podman metrics startup in 5.1.3 [^october-notes]

The `podman_metrics` input allows Fluent Bit to start even if the initial metrics scrape fails.

[^october-notes]: Source batch: `2026-10-fluent-fluent-bit-release-notes`.
[^upgrade-notes]: Source batch: `upgrade-notes`.
[^september-notes]: Source batch: `2026-09-fluent-fluent-bit-release-notes`.
[^november-notes]: Source batch: `2026-11-fluent-fluent-bit-release-notes`.
