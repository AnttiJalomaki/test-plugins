# Scraping, Configuration, and Rules

## Scrape protocols, names, and label handling

### Scrape response Content-Type

(3.0-migration)

A missing, malformed, or unsupported scrape `Content-Type` fails the scrape unless the job sets `fallback_scrape_protocol`. Endpoints serving Prometheus text 1.0.0 or OpenMetrics 0.0.1 can advertise `text/plain;version=1.0.0` or `application/openmetrics-text;version=0.0.1`, respectively.

### Unix socket scrape targets

(2026-09-prometheus-prometheus-release-notes)

Prometheus 3.15.0 can scrape targets over Unix domain sockets.

### OpenMetrics 2.0 scrapes

(2026-09-prometheus-prometheus-release-notes)

The scrape receiver in 3.15.0 supports the OpenMetrics 2.0 exposition format.

### Zstandard scrape compression

(2026-09-prometheus-prometheus-release-notes)

Enable `--enable-feature=zstd-scrape` to support Zstandard-compressed scrape responses.

### Target address ports

(3.0.0)

Prometheus preserves port numbers in target addresses as supplied. Remove `no-default-scrape-port` from `--enable-feature` and check selectors that match `instance` labels containing an implicit `:80` or `:443`.

### Per-target scrape parameter precedence

(3.0.0)

A target’s `__param_<name>` label takes precedence over the scrape job’s `params` value for that parameter. For example, `__param_module` can override `params.module` for an individual target.

### Per-job UTF-8 name validation

(3.0-migration)

Set `metric_name_validation_scheme: legacy` on a scrape job to keep legacy validation for its metric and label names while other jobs can accept UTF-8 names.

```yaml
scrape_configs:
  - job_name: legacy-exporter
    metric_name_validation_scheme: legacy
```

### Global UTF-8 name validation

(3-migration)

Set `global.metric_name_validation_scheme: legacy` to preserve the Prometheus 2 name validation rules across scrape jobs. A job can explicitly opt back in to UTF-8 validation with `metric_name_validation_scheme: utf8`.

```yaml
global:
  metric_name_validation_scheme: legacy
scrape_configs:
  - job_name: utf8-exporter
    metric_name_validation_scheme: utf8
    static_configs:
      - targets: ['localhost:8080']
```

### Legacy scrape negotiation in 3.2.1

(3.2.0)

Starting in 3.2.1, scrape jobs with `metric_name_validation_scheme: legacy` omit `escape=allow-utf-8` from the scrape request’s `Accept` header.

### Scrape name escaping

(3.4.0)

Configure the escaping scheme Prometheus requests from a scrape target to control how the target encodes metric and label names in its response.

### Scrape escaping inferred from name validation

(3.7.0)

When a scrape job specifies `metric_name_validation_scheme`, Prometheus can infer a compatible name escaping scheme if the job leaves it unset.

### UTF-8 relabel destinations

(3.2.0)

The `replace` action accepts UTF-8 in `target_label`, and `labelmap` accepts it in `replacement`. Both fields expand references written as `$name` or `${name}`, including numbered regex captures.

```yaml
metric_relabel_configs:
  - action: replace
    source_labels: [region]
    target_label: région
  - action: labelmap
    regex: 'app_(.+)'
    replacement: 'équipe_${1}'
```

### Quoted OpenMetrics exemplar label keys

(3.1.0)

OpenMetrics text scrapes accept quoted label keys in exemplars.

```text
# TYPE requests counter
requests_total 1 # {"trace_id"="abc123"} 1
# EOF
```

### Units in classic protobuf metric names

(3.9.0)

Classic protobuf scrapes accept metric names that omit the unit declared in the protobuf metadata.

### Protobuf summaries without quantiles

(3.12.0-update-2)

Prometheus can scrape summaries with an empty quantile list in the protobuf scrape format.

### Malformed brace-only scrape samples

(3.11.0-update-2)

The scrape parser no longer panics when brace-only metric notation contains a bare label name without an `=`.

## Histogram scrape configuration

### Classic histogram scrape option renamed

(3-migration)

Replace `scrape_classic_histograms` with `always_scrape_classic_histograms` in existing scrape jobs when upgrading to Prometheus 3.

```yaml
scrape_configs:
  - job_name: app
    always_scrape_classic_histograms: true
    static_configs:
      - targets: ['localhost:8080']
```

### Preserving integer histogram and summary labels

(3.0-migration)

Prometheus normalizes classic histogram `le` and summary `quantile` labels on ingestion, so update exact selectors such as `le="1"` to `le="1.0"`. If a scrape job needs to preserve its old nonnegative integer label values, add these rules to that job.

```yaml
metric_relabel_configs:
  - source_labels: [quantile]
    target_label: quantile
    regex: '(\d+)\.0+'
  - source_labels: [le, __name__]
    target_label: le
    regex: '(\d+)\.0+;.*_bucket'
```

### Native histogram scraping and feature-flag migration

(3.8.0; 3.8.0-update-2)

Native histogram scraping is stable and opt-in (3.8.0). Set `scrape_native_histograms` to enable it:

```yaml
global:
  scrape_native_histograms: true
```

In 3.8, `--enable-feature=native-histograms` changes the default of `scrape_native_histograms` from `false` to `true`. Before upgrading to 3.9, where the flag becomes a no-op, set the value explicitly for jobs that need native histogram scraping, then remove the flag and verify the scrapes (3.8.0-update-2).

```yaml
scrape_configs:
  - job_name: app
    scrape_native_histograms: true
    static_configs:
      - targets: ['localhost:8080']
```

### Global classic histogram scraping

(3.5.0)

Set `always_scrape_classic_histograms` under `global` to retain the classic representation by default when a target exposes both classic and native representations of a histogram.

```yaml
global:
  always_scrape_classic_histograms: true
```

### Global classic histogram conversion

(3.4.0)

Set `global.convert_classic_histograms_to_nhcb` to make conversion to custom-bucket native histograms the default for scrape jobs.

```yaml
global:
  convert_classic_histograms_to_nhcb: true
```

### Classic histogram settings on scrape reload

(3.1.0)

Reloading a scrape configuration now applies changes to `always_scrape_classic_histograms` and `convert_classic_histograms_to_nhcb`.

### Per-target histogram scrape settings

(3.13.0)

Set `__convert_classic_histograms_to_nhcb__`, `__always_scrape_classic_histograms__`, or `__scrape_native_histograms__` to `"true"` or `"false"` through target relabeling to override the corresponding scrape setting. For example, add this to a scrape job to enable native histogram scraping for one target.

```yaml
relabel_configs:
  - source_labels: [__address__]
    regex: 'app-native:8080'
    target_label: __scrape_native_histograms__
    replacement: "true"
```

### Scraping with native histogram ingestion disabled

(3.3.0-update-2)

Scrapes skip native histogram series when native histogram ingestion is disabled.

### Mixed native histogram formats in a scrape

(3.5.0-update-2)

When native histogram scraping is enabled, Prometheus processes custom-bucket native histograms even when they follow an exponential native histogram in the same scrape response.

### Histogram conversion with zero samples

(3.8.0)

A scrape can use `convert_classic_histograms_to_nhcb` and ingest zero samples at start timestamps at the same time.

### Scraping float histograms with zero counts

(2026-10-prometheus-prometheus-release-notes)

Prometheus 3.13.4 fixes protobuf scrapes of float histograms whose sample count, zero-bucket count, and bucket counts are all zero. This can occur when a recording rule evaluates `rate(request_duration_seconds[1m])` over a constant native histogram.

### OpenMetrics 2.0 classic histogram exemplars

(2026-11-prometheus-prometheus-release-notes)

OpenMetrics 2.0 scrapes attach histogram exemplars to the matching classic `_bucket` series, including when both native and classic histograms are scraped.

## Reloading and scrape diagnostics

### Automatic configuration reload

(3.0.0; 3.4.0; 3.12.0; 2026-11-prometheus-prometheus-release-notes)

In 3.0.0, start Prometheus with `--enable-feature=auto-reload-config` to reload the configuration automatically when it changes. With that flag, edits to referenced rule and scrape configuration files can also trigger a reload even when the main configuration file stays the same (3.4.0).

Automatic configuration reload is stable and can be used without the feature flag in 3.12.0. After a failed automatic configuration reload, reverting the change now triggers another reload (2026-11-prometheus-prometheus-release-notes).

### Scrape failure log on reload

(3.12.0-update-2)

Changes to the scrape failure log file take effect when Prometheus reloads its configuration.

### Extra scrape metrics configuration

(feature-flags)

The `extra-scrape-metrics` flag is deprecated. Set `extra_scrape_metrics` globally or in an individual scrape job to enable the metrics, including `scrape_body_size_bytes`, which reports uncompressed bytes on success, `-1` when `body_size_limit` is exceeded, and `0` for other scrape failures.

```yaml
global:
  extra_scrape_metrics: true
```

### Trace context on scrape requests

(3.6.0)

When scraping with tracing enabled, Prometheus propagates trace context in the `traceparent` HTTP request header so instrumented targets can correlate their handling of the request with the scrape trace.

### Series created by scrape staleness markers

(3.7.0-update-2)

Writing scrape staleness markers no longer creates extraneous time series.

### Scrape staleness after append errors

(3.12.0-update-2)

Scrapes using AppenderV2 continue to track staleness when appends fail because samples are out of order or duplicated.

### Scrape keep and drop rules in 3.9.1

(3.9.0)

Version 3.9.1 restores scrape relabeling with `keep` and `drop` rules.

## Rule files, evaluation, and alert state

### UTF-8 rule names

(3.2.0)

Rule names can contain UTF-8 characters other than `{` and `}`.

### Rule-file YAML anchors and aliases

(3.3.0)

Rule files support YAML anchors and aliases, so multiple rules can reuse the same label map.

```yaml
groups:
  - name: availability
    rules:
      - alert: TargetDown
        expr: up == 0
        labels: &critical
          severity: critical
      - alert: SlowScrape
        expr: scrape_duration_seconds > 10
        labels: *critical
```

### Concurrent rule evaluation limit

(feature-flags)

Enable `--enable-feature=concurrent-rule-eval` to evaluate independent rules within the same group concurrently. Set `--rules.max-concurrent-evals` to tune the concurrency limit, which defaults to `4`.

### Rule concurrency with uncertain dependencies

(3.1.0)

Concurrent rule evaluation uses sequential evaluation when rule dependencies cannot be determined.

### Concurrent rules that query alert state

(3.7.0)

When concurrent rule evaluation is enabled, rules querying `ALERTS` or `ALERTS_FOR_STATE` can run concurrently.

### Unevaluated alerting rules

(3.8.0)

An alerting rule can report `unknown` before its first evaluation.

### Alert state across rule changes

(3.11.0)

Prometheus preserves firing alert state when a configuration reload increases the rule's `for` duration. Alert state restoration also works for rules with Go template expressions in their labels.

### Alert restoration after restart

(2026-11-prometheus-prometheus-release-notes)

Prometheus now restores firing alerts whose `for` duration is shorter than `--rules.alert.for-grace-period` after a restart.

## Alertmanager delivery and templates

### Alertmanager notification batch size

(3.4.0)

Set `--alertmanager.notification-batch-size=128` on Prometheus to send at most 128 alerts in each batch to Alertmanager.

### Independent Alertmanager send loops

(3.10.0)

Prometheus runs independent Alertmanager send loops so that a slow send need not stall delivery through the other loops.

### Alert drop decisions after relabeling

(3.3.0-update-2)

Prometheus takes alert relabeling into account when deciding which alerts to treat as dropped. This matters when relabeling filters alerts before delivery to Alertmanager.

### Alert relabeling per Alertmanager configuration

(3.7.0)

A label change in an Alertmanager configuration's `alert_relabel_configs` applies only to alerts sent through that configuration. Subsequent Alertmanager configurations start with the original labels.

### Time and duration in templates

(3.6.0-update-2)

Prometheus templates provide `toDuration` for duration conversion and `now` for the current time. Use `{{ now }}` to render the current time in a template.

### URL query escaping in alert templates

(3.8.0)

Use `urlQueryEscape` when interpolating a label value into a URL query parameter.

```gotemplate
https://status.example/targets?instance={{ $labels.instance | urlQueryEscape }}
```
