# Clients, observability, and operations

## Collectors and log forwarding

### Lambda-promtail relabeling (3.4.0)

Use Prometheus-style relabeling rules in lambda-promtail to rewrite labels or drop entries before forwarding them to Loki.

### Lambda-promtail S3 notification filtering (3.4.0)

The lambda-promtail Terraform module accepts an S3 key prefix filter for bucket notifications. Set it to invoke the Lambda only for objects under the chosen prefix.

### Lambda-promtail S3 bucket ownership (3.4.0)

Lambda-promtail no longer verifies S3 bucket ownership when fetching logs.

### Promtail Kubernetes discovery (3.4.0-update-2)

With API-level node filtering enabled, Promtail fetches pod metadata only for pods running on the current node.

### Fluentd gzip compression (3.6.0)

Set this directive in the Fluentd Loki output to compress push bodies. [Fluentd output change](https://github.com/grafana/loki/issues/18995)

```text
compress gzip
```

### Fluent Bit structured metadata (3.6.0)

The Fluent Bit v4 `out_loki` output plugin supports sending structured metadata with log entries. [Fluent Bit output change](https://github.com/grafana/loki/issues/17200)

## Logcli and diagnostic commands

### Logcli environment proxy (3.4.0)

Logcli can opt in to reading the proxy settings from the environment, including `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY`.

### Logcli request headers (3.7.0)

Logcli accepts custom HTTP request headers, which lets it query endpoints that require extra headers. [Logcli headers](https://github.com/grafana/loki/issues/20231)

### Common labels in Logcli (3.4.0-update-2)

Logcli can include labels shared by all returned streams in its query output.

### Logcli diagnostic logging (3.6.0)

Use Logcli's `--log.level` flag to control diagnostic verbosity. [Log level flag](https://github.com/grafana/loki/issues/19136)

### Logcli deletion commands (3.6.0)

Use Logcli's delete commands to manage log deletion requests from the command line. [Logcli deletion support](https://github.com/grafana/loki/issues/18375)

### Loki health command (3.7.0)

Use `loki health` to check health from the Loki CLI. [Health command](https://github.com/grafana/loki/issues/20313)

### Lokitool namespace filtering (3.7.0)

Lokitool accepts regular expressions for matching rule namespaces. [Namespace filtering](https://github.com/grafana/loki/issues/20209)

### Tenant output in data object inspection (3.6.0-update-2)

The `dump` and `stats` subcommands of `dataobj-inspect` print tenant information alongside the object data. [Tenant output](https://github.com/grafana/loki/pull/19033)

## Docker logging integration

### ARM64 Docker logging driver (3.4.0)

The Loki Docker logging driver is available for ARM64 hosts.

### Docker logging plugin publication (3.7.4)

Loki resumed publishing its Docker logging plugin with this release. [Plugin publishing](https://github.com/grafana/loki/issues/22818)

## Tracing, metrics, and query attribution

### OpenTelemetry tracing (3.6.0)

Loki uses OpenTelemetry for tracing and accepts `JAEGER_*` environment variables for exporting traces in Jaeger format. [Tracing change](https://github.com/grafana/loki/pull/17859)

### Ruler query tags (3.4.0)

Queries made by the ruler carry the rule name and rule type as query tags, so operators can attribute query activity to individual rules.

### Analytics client TLS (3.4.0)

The analytics client accepts TLS configuration for its outgoing connections.

### Optional Thanos dashboard (3.6.0-update-2)

The Loki mixin lets deployments omit the Thanos dashboard when generating dashboards. [Dashboard option](https://github.com/grafana/loki/issues/18749)

### Canary query labels (3.7.0)

Loki Canary accepts a custom set of labels for its queries. Use them to select the canary streams in your deployment. [Canary query labels](https://github.com/grafana/loki/issues/17008)

## Network addresses and server TLS

### Common IPv6 setting (3.6.0)

Set the following to enable IPv6 through the common configuration for all components. [IPv6 configuration](https://github.com/grafana/loki/issues/18254)

```yaml
common:
  instance_enable_ipv6: true
```

### Memberlist advertise address (3.4.0)

Memberlist respects the configured interface names when selecting its advertise address.

### Server TLS curve preferences (2026-11-grafana-loki-release-notes)

Loki 3.7.10 lets you configure the server's TLS curve preferences to control which groups it uses for key exchange. [TLS curve preferences](https://github.com/grafana/loki/issues/25796)

## Container paths, WAL recovery, and shutdown

### Container working directory (3.7.0)

The Loki container starts in `/`. Resolve relative paths against that directory when configuring the container. [Container working directory](https://github.com/grafana/loki/issues/19941)

### Ingester WAL recovery (2026-10-grafana-loki-release-notes)

Loki 3.7.9 preserves record order during concurrent appends to the ingester’s write-ahead log (WAL), preventing a failure that could make the WAL unrecoverable. [WAL ordering fix](https://github.com/grafana/loki/issues/25125)

### Shutdown with the internal server enabled (2026-11-grafana-loki-release-notes)

Loki 3.7.10 fixes a hang during shutdown when the internal server is enabled. [Shutdown fix](https://github.com/grafana/loki/issues/25721)
