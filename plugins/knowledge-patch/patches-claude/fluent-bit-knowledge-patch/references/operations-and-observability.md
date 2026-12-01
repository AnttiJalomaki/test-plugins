# Operations and Observability

## Monitoring health, internal logs, and pipeline metrics

### JSON health endpoint[^batch-1]

The built-in monitoring server's `/api/v2/health` endpoint returns JSON and responds with HTTP `200` when healthy or `500` when unhealthy.

### Internal logs input[^batch-1]

Add `- name: fluentbit_logs` to the YAML input list to route Fluent Bit's internal logs through the pipeline as structured records.

### Hot-reload metric type[^batch-1]

`fluentbit_hot_reloaded_times` changed from a gauge to a counter. Use counter functions such as PromQL `rate()` or `increase()` in dashboards and alerts.

### Output chunk-latency histogram[^batch-2]

The output metrics include a histogram of chunk latency. Use its buckets to monitor the distribution of chunk processing times.

### Output backpressure duration[^batch-1]

Output backpressure duration metrics measure how long Fluent Bit spends waiting on downstream pressure.

### Routing metrics[^batch-3]

The `/metrics` endpoint now includes routing metrics for matched and unmatched logs and dropped events.

### Operational record accounting[^batch-4]

The `s3` output accounts for logical records more accurately. Metrics also better account for grouped logs, retries, and routed traffic, which can affect comparisons with counts from earlier versions.

### Tail skipped-lines counter[^batch-4]

The `tail` input exposes a counter for skipped log lines.

## Prometheus text files and NGINX scraping

### Prometheus text-file input[^batch-2]

Use the `prometheus_textfile` input to collect metrics that local jobs write in Prometheus text exposition format. File globbing also works on Windows.

### Prometheus text payloads with multiple metric contexts in 5.2.0[^batch-5]

The `prometheus_textfile` input ingests every metric context from text payloads that produce multiple contexts.

### NGINX metrics scrape interval[^batch-2]

The `nginx_exporter_metrics` input defaults to a `5s` scrape interval. Set `scrape_interval` to change how often it polls NGINX.

```yaml
pipeline:
  inputs:
    - name: nginx_exporter_metrics
      scrape_interval: 10s
```

## Windows performance metrics

### Windows exporter metrics[^batch-2]

The `windows_exporter_metrics` input aligns its Prometheus metric names with upstream `windows_exporter` and adds TCP `connection_state` metrics. Check metric names used by existing queries and alerts when upgrading.

### Custom Windows performance counters[^batch-6]

Use `PerformanceCounter` entries in the `windows_exporter_metrics` input to collect user-defined Windows performance counters. Set `collector.performancecounter.scrape_interval` to scrape those counters on their own schedule.

## Node Exporter collectors and scrape behavior

### Linux netstat metrics[^batch-3]

The `node_exporter_metrics` input adds a Linux `netstat` collector.

### macOS Node Exporter collectors in 5.1.2[^batch-7]

The `node_exporter_metrics` input supports the `stat` and `thermal_zone` collectors on macOS.

### Node Exporter networking metric expiry in 5.1.2[^batch-7]

The `node_exporter_metrics` input expires stale networking metrics.

### Node Exporter error log levels in 5.0.10[^batch-7]

The `node_exporter_metrics` input supports adjusting the log level used when reporting collector errors.

### Node Exporter startup scrape in 5.2.0[^batch-5]

Set `scrape_on_start` on a `node_exporter_metrics` input to control whether it scrapes immediately at startup.

```yaml
pipeline:
  inputs:
    - name: node_exporter_metrics
      scrape_on_start: true
```

## GPU, container, and eBPF collection

### AMD GPU metrics[^batch-8]

Fluent Bit adds a metrics collector for AMD GPUs.

### Podman metrics startup in 5.1.3[^batch-9]

The `podman_metrics` input allows Fluent Bit to start even if the initial metrics scrape fails.

### OpenSSL TLS tracing with eBPF[^batch-6]

The `ebpf` input can trace OpenSSL TLS handshakes, reads, writes, and shutdowns through uprobes.

## Process lifecycle and hot reload

### Supervisor mode[^batch-8]

A parent process monitors the Fluent Bit child process and manages recovery in supervisor mode.

### Hot reload watchdog[^batch-8]

A timeout watchdog guards hot reloads against stalls.

### Configuration path on hot reload in 5.1.2[^batch-7]

Hot reload preserves the configuration file path.

### Log level from the environment and configuration in 5.1.2[^batch-7]

Fluent Bit can start when `log_level` is supplied through both the environment and the configuration file.

### Exit output thresholds[^batch-10]

The `exit` output can stop Fluent Bit after an elapsed time (`time_count`, in seconds) or a record count (`record_count`). This output sets a 30-second limit.

```ini
[OUTPUT]
    Name       exit
    Match      *
    time_count 30
```

## Operating systems, packages, and source builds

### Package name after 1.9.9[^batch-11]

Switch from `td-agent-bit` to `fluent-bit` when upgrading past 1.9.9.

### Ubuntu packages in 4.0[^batch-11]

Fluent Bit 4.0 drops official binary packages for Ubuntu 16.04 (Xenial), 18.04 (Bionic), and 20.04 (Focal). Upgrade the OS or build Fluent Bit from source.

### Linux distribution compatibility[^batch-8]

Fluent Bit adds compatibility for Debian Trixie, Rocky Linux 10, AlmaLinux 10, and CentOS Stream 10.

### Kafka plugins on CentOS 7 and Amazon Linux 2 in 4.0[^batch-11]

The official packages for CentOS 7 and ARM64 Amazon Linux 2 disable both Kafka plugins. To use the Kafka input or output on these platforms, build Fluent Bit from source against a version of `librdkafka` compatible with the platform’s glibc.

### Kafka plugins on CentOS Stream 9 and 10[^batch-9]

Fluent Bit packages for CentOS Stream 9 and 10 include Kafka input and output plugins starting in 5.1.3 and 5.0.11.

### SASL dependencies on Rocky Linux and AlmaLinux[^batch-3]

Packaging for Rocky Linux and AlmaLinux now supplies the missing SASL dependencies.

### GPG key import redirects[^batch-3]

GPG key imports in the packaging workflow now follow redirects.

### Bullseye package builds in 5.1.4[^batch-9]

Fluent Bit package builds for Bullseye use archived distribution repositories.

### libyaml discovery in 5.2.0[^batch-5]

Source builds support `libyaml` discovery on systems without `pkg-config`.

## Experimental plugin and browser development

### Experimental Zig plugins[^batch-10]

Support for plugins written in Zig is experimental and disabled by default. Enable it when building Fluent Bit.

### Experimental browser SDK in 5.2.0 and 5.2.1[^batch-5]

The experimental WebAssembly SDK runs Fluent Bit pipelines in the browser, supports Fluent Typed Scripting, and can drain the local pipeline. In 5.2.1, the SDK can also accept OTLP metrics and traces and report routing decisions.

[^batch-1]: 5.0-guide.
[^batch-2]: 4.0.6.
[^batch-3]: 4.2.0.
[^batch-4]: 5.0.0.
[^batch-5]: 2026-11-fluent-fluent-bit-release-notes.
[^batch-6]: 5.0.9.
[^batch-7]: 2026-09-fluent-fluent-bit-release-notes.
[^batch-8]: 4.1.0.
[^batch-9]: 2026-10-fluent-fluent-bit-release-notes.
[^batch-10]: 4.0.0.
[^batch-11]: upgrade-notes.
