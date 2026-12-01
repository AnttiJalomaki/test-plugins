# Scraping and Ingestion

## Name validation, escaping, and relabeling

### Global and per-job UTF-8 validation

Set `metric_name_validation_scheme: legacy` on a scrape job to keep legacy validation for its metric and label names while other jobs can accept UTF-8 names. (3.0-migration)

```yaml
scrape_configs:
  - job_name: legacy-exporter
    metric_name_validation_scheme: legacy
```

Set `global.metric_name_validation_scheme: legacy` to preserve the Prometheus 2 name validation rules across scrape jobs. A job can explicitly opt back in to UTF-8 validation with `metric_name_validation_scheme: utf8`. (3-migration)

```yaml
global:
  metric_name_validation_scheme: legacy
scrape_configs:
  - job_name: utf8-exporter
    metric_name_validation_scheme: utf8
    static_configs:
      - targets: ['localhost:8080']
```

Starting in 3.2.1, scrape jobs with `metric_name_validation_scheme: legacy` omit `escape=allow-utf-8` from the scrape request’s `Accept` header. (3.2.0)

### UTF-8 relabel destinations

The `replace` action accepts UTF-8 in `target_label`, and `labelmap` accepts it in `replacement`. Both fields expand references written as `$name` or `${name}`, including numbered regex captures. (3.2.0)

```yaml
metric_relabel_configs:
  - action: replace
    source_labels: [region]
    target_label: région
  - action: labelmap
    regex: 'app_(.+)'
    replacement: 'équipe_${1}'
```

### Scrape name escaping

Configure the escaping scheme Prometheus requests from a scrape target to control how the target encodes metric and label names in its response. (3.4.0)

When a scrape job specifies `metric_name_validation_scheme`, Prometheus can infer a compatible name escaping scheme if the job leaves it unset. (3.7.0)

### Preserving integer histogram and summary labels

Prometheus normalizes classic histogram `le` and summary `quantile` labels on ingestion, so update exact selectors such as `le="1"` to `le="1.0"`. If a scrape job needs to preserve its old nonnegative integer label values, add these rules to that job. (3.0-migration)

```yaml
metric_relabel_configs:
  - source_labels: [quantile]
    target_label: quantile
    regex: '(\d+)\.0+'
  - source_labels: [le, __name__]
    target_label: le
    regex: '(\d+)\.0+;.*_bucket'
```

### Scrape keep and drop rules in 3.9.1

Version 3.9.1 restores scrape relabeling with `keep` and `drop` rules. (3.9.0)

## Target addresses and parameters

### Target address ports

Prometheus preserves port numbers in target addresses as supplied. Remove `no-default-scrape-port` from `--enable-feature` and check selectors that match `instance` labels containing an implicit `:80` or `:443`. (3.0.0)

### Per-target scrape parameter precedence

A target’s `__param_<name>` label takes precedence over the scrape job’s `params` value for that parameter. For example, `__param_module` can override `params.module` for an individual target. (3.0.0)

### Unix socket scrape targets

Prometheus 3.15.0 can scrape targets over Unix domain sockets. (2026-09-prometheus-prometheus-release-notes)

## Scrape protocols, compression, and parsing

### Scrape response Content-Type

A missing, malformed, or unsupported scrape `Content-Type` fails the scrape unless the job sets `fallback_scrape_protocol`. Endpoints serving Prometheus text 1.0.0 or OpenMetrics 0.0.1 can advertise `text/plain;version=1.0.0` or `application/openmetrics-text;version=0.0.1`, respectively. (3.0-migration)

### Quoted OpenMetrics exemplar label keys

OpenMetrics text scrapes accept quoted label keys in exemplars. (3.1.0)

```text
# TYPE requests counter
requests_total 1 # {"trace_id"="abc123"} 1
# EOF
```

### Units in classic protobuf metric names

Classic protobuf scrapes accept metric names that omit the unit declared in the protobuf metadata. (3.9.0)

### Malformed brace-only scrape samples

The scrape parser no longer panics when brace-only metric notation contains a bare label name without an `=`. (3.11.0-update-2)

### Protobuf summaries without quantiles

Prometheus can scrape summaries with an empty quantile list in the protobuf scrape format. (3.12.0-update-2)

### OpenMetrics 2.0 scrapes

The scrape receiver in 3.15.0 supports the OpenMetrics 2.0 exposition format. (2026-09-prometheus-prometheus-release-notes)

### Zstandard scrape compression

Enable `--enable-feature=zstd-scrape` to support Zstandard-compressed scrape responses. (2026-09-prometheus-prometheus-release-notes)

### Scraping float histograms with zero counts

Prometheus 3.13.4 fixes protobuf scrapes of float histograms whose sample count, zero-bucket count, and bucket counts are all zero. This can occur when a recording rule evaluates `rate(request_duration_seconds[1m])` over a constant native histogram. (2026-10-prometheus-prometheus-release-notes)

### OpenMetrics 2.0 classic histogram exemplars

OpenMetrics 2.0 scrapes attach histogram exemplars to the matching classic `_bucket` series, including when both native and classic histograms are scraped. (2026-11-prometheus-prometheus-release-notes)

## Histogram scrape configuration

### Classic histogram scraping and conversion

Replace `scrape_classic_histograms` with `always_scrape_classic_histograms` in existing scrape jobs when upgrading to Prometheus 3. (3-migration)

```yaml
scrape_configs:
  - job_name: app
    always_scrape_classic_histograms: true
    static_configs:
      - targets: ['localhost:8080']
```

Set `always_scrape_classic_histograms` under `global` to retain the classic representation by default when a target exposes both classic and native representations of a histogram. (3.5.0)

```yaml
global:
  always_scrape_classic_histograms: true
```

Set `global.convert_classic_histograms_to_nhcb` to make conversion to custom-bucket native histograms the default for scrape jobs. (3.4.0)

```yaml
global:
  convert_classic_histograms_to_nhcb: true
```

Reloading a scrape configuration now applies changes to `always_scrape_classic_histograms` and `convert_classic_histograms_to_nhcb`. (3.1.0)

### Native histogram scraping and feature-flag migration

Native histogram scraping is stable and opt-in. Set `scrape_native_histograms` to enable it. (3.8.0)

```yaml
global:
  scrape_native_histograms: true
```

In 3.8, `--enable-feature=native-histograms` changes the default of `scrape_native_histograms` from `false` to `true`. Before upgrading to 3.9, where the flag becomes a no-op, set the value explicitly for jobs that need native histogram scraping, then remove the flag and verify the scrapes. (3.8.0-update-2)

```yaml
scrape_configs:
  - job_name: app
    scrape_native_histograms: true
    static_configs:
      - targets: ['localhost:8080']
```

Scrapes skip native histogram series when native histogram ingestion is disabled. (3.3.0-update-2)

When native histogram scraping is enabled, Prometheus processes custom-bucket native histograms even when they follow an exponential native histogram in the same scrape response. (3.5.0-update-2)

### Per-target histogram scrape settings

Set `__convert_classic_histograms_to_nhcb__`, `__always_scrape_classic_histograms__`, or `__scrape_native_histograms__` to `"true"` or `"false"` through target relabeling to override the corresponding scrape setting. For example, add this to a scrape job to enable native histogram scraping for one target. (3.13.0)

```yaml
relabel_configs:
  - source_labels: [__address__]
    regex: 'app-native:8080'
    target_label: __scrape_native_histograms__
    replacement: "true"
```

### Histogram conversion with zero samples

A scrape can use `convert_classic_histograms_to_nhcb` and ingest zero samples at start timestamps at the same time. (3.8.0)

## Start timestamps and staleness

### Created-timestamp zero ingestion and negotiation

With `--enable-feature=created-timestamp-zero-ingestion`, Prometheus stops emitting separate `_created` series and can ingest zero samples from created timestamps on native histograms. (3.0.0)

Start timestamps must be exposed by the scrape target in Prometheus protobuf or OpenMetrics 1.0. With `--enable-feature=created-timestamp-zero-ingestion`, the default `scrape_protocols` becomes `[PrometheusProto, OpenMetricsText1.0.0, OpenMetricsText0.0.1, PrometheusText0.0.4]`, prioritizing protobuf unless you explicitly configure the list. (feature-flags)

### Scrape-time start timestamp synthesis

Enable `--enable-feature=st-synthesis` to fill in unknown start timestamps for scraped cumulative metrics. This can supply start timestamps when sending samples to delta or OpenTelemetry-based backends via Remote Write 2.0. (3.12.0)

With `st-synthesis`, Prometheus drops the first scraped sample to establish the start timestamp and subtracts its value from subsequent samples, so a series with a single sample can disappear. Cumulative samples without start timestamps must arrive in order even when `storage.tsdb.out_of_order_time_window` is set, and a failed append clears that series' reference so the next sample is dropped again. (feature-flags)

Supply start timestamps upstream for data sent to the OTLP and Remote Write receivers. `st-synthesis` runs at scrape time. (feature-flags-update-2)

The v2 scrape appender can synthesize start timestamps for summary `_count` and `_sum` series. (2026-09-prometheus-prometheus-release-notes)

### Series created by scrape staleness markers

Writing scrape staleness markers no longer creates extraneous time series. (3.7.0-update-2)

### Scrape staleness after append errors

Scrapes using AppenderV2 continue to track staleness when appends fail because samples are out of order or duplicated. (3.12.0-update-2)

## Scrape diagnostics and tracing

### Extra scrape metrics configuration

The `extra-scrape-metrics` flag is deprecated. Set `extra_scrape_metrics` globally or in an individual scrape job to enable the metrics, including `scrape_body_size_bytes`, which reports uncompressed bytes on success, `-1` when `body_size_limit` is exceeded, and `0` for other scrape failures. (feature-flags)

```yaml
global:
  extra_scrape_metrics: true
```

### Trace context on scrape requests

When scraping with tracing enabled, Prometheus propagates trace context in the `traceparent` HTTP request header so instrumented targets can correlate their handling of the request with the scrape trace. (3.6.0)

### Scrape failure log on reload

Changes to the scrape failure log file take effect when Prometheus reloads its configuration. (3.12.0-update-2)
