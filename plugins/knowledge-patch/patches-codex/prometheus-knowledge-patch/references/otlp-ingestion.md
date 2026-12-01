# OTLP Ingestion

## Name translation and attribute collisions

### OTLP translation without UTF-8 escaping

Use `NoUTF8EscapingWithSuffixes` to preserve UTF-8 in the OTLP receiver’s translated names while keeping metric suffixes. (3.0.0)

```yaml
otlp:
  translation_strategy: NoUTF8EscapingWithSuffixes
```

### Colons in OTLP metric names

The OTLP receiver preserves colons in metric names when generating names with suffixes. (3.0.0)

### Untranslated OTLP names and attributes

The OTLP receiver can preserve metric names and attributes as sent. Select the no-translation strategy when queries need to use the original names. (3.4.0)

### OTLP underscore escaping without suffixes

Set `otlp.translation_strategy` to `UnderscoreEscapingWithoutSuffixes` to keep underscore escaping while omitting generated type and unit suffixes. (3.6.0)

```yaml
otlp:
  translation_strategy: UnderscoreEscapingWithoutSuffixes
```

### OTLP attribute names with underscores

Version 3.7.0 changed underscore translation for labels derived from OTLP attributes. Version 3.7.1 restores the `key_` prefix for names that start with a single underscore and preserves consecutive underscores. (3.7.0)

### Reserved OTLP metric-name attribute

The OTLP receiver filters out attributes named `__name__` to prevent duplicate labels. Use a different attribute name to keep the value available as a label. (3.10.0)

### OTLP attribute name collisions

OTLP translation warns when distinct attribute names such as `k8s.pod.name` and `k8s_pod_name` sanitize to the same label. Track these warnings with `prometheus_api_otlp_translation_warnings_total` by `category`. (3.13.2-3.14.0)

## Resource, scope, and metric metadata

### Resource attributes and target information

The OTLP receiver retains identifying attributes on `target_info`, making them available in queries against that metric. (3.1.0)

Set `promote_all_resource_attributes` to promote OTLP resource attributes to metric labels. List any attributes to exclude from promotion in `ignore_resource_attributes`. (3.5.0)

```yaml
otlp:
  promote_all_resource_attributes: true
  ignore_resource_attributes: [process.pid, service.instance.id]
```

The OTLP receiver generates `target_info` samples between the earliest and latest sample timestamps for each resource. This extends coverage for queries that join against `target_info` when a resource's metrics arrive with different timestamps. (3.6.0)

The OTLP receiver deduplicates `target_info` samples with the same timestamp for the same series. (3.8.0)

### OTLP instrumentation scope labels

Set `otlp.promote_scope_metadata` to expose instrumentation scope metadata as labels on ingested metrics. Queries can then filter or group metrics by scope. (3.6.0)

```yaml
otlp:
  promote_scope_metadata: true
```

### OTLP metric metadata and units

The OTLP receiver now converts metric metadata during ingestion. It also accepts colons in non-standard units. (3.1.0)

### OTLP type and unit labels

With `--enable-feature=type-and-unit-labels`, the OTLP receiver adds the `__type__` and `__unit__` labels from metric metadata. (3.6.0)

### OTLP metadata persistence

The OTLP receiver writes metric metadata to disk only when `--enable-feature=metadata-wal-records` is enabled. (3.9.0)

## Delta temporality and federation

### OTLP delta temporality

Start Prometheus with `--enable-feature=otlp-deltatocumulative` to ingest OTLP delta metrics as cumulative series. Prometheus keeps the totals in memory per series, discards them for inactive series, and starts accumulation from zero after a restart. (3.2.0)

### Native delta ingestion and querying

The OTLP receiver can ingest delta metrics as sent. Each stored delta represents the change over the reporting interval. (3.4.0)

Enable `--enable-feature=otlp-native-delta-ingestion` with `otlp-deltatocumulative` disabled. The receiver ignores `StartTimeUnixNano` and assigns the `unknown` metadata type, so calculate a per-second rate by summing deltas over a multiple of the collection interval and dividing by the window in seconds. (feature-flags)

```promql
sum_over_time(delta_metric[10m]) / 600
```

Match the federation scrape interval to the delta ingestion interval to avoid miscounting samples. Add a temporality label when queries need to distinguish delta series from cumulative series. (feature-flags-update-2)

## Histograms, start times, and exemplars

### OTLP explicit histograms as native histograms

The OTLP receiver can convert explicit bucket histograms to native histograms with custom buckets. Enable the conversion feature to ingest them as native histograms while retaining their explicit bucket boundaries. (3.4.0)

### Zero samples from OTLP start times

With `--enable-feature=created-timestamp-zero-ingestion`, the OTLP receiver can write zero-valued samples to the TSDB at the metric start times. (3.7.0)

### OTLP histogram exemplars

Ingested exemplars are associated with the corresponding parts of the OTLP histogram. (3.11.0)

### Future-dated OTLP exemplars

The OTLP receiver drops exemplars dated more than ten minutes in the future so they cannot block subsequent exemplars for that series. (2026-11-prometheus-prometheus-release-notes)

### OTLP exemplar trace labels

When a filtered exemplar attribute named `trace_id` or `span_id` collides with the exemplar's trace or span ID, the receiver keeps the trace context and retains the exemplar. (2026-11-prometheus-prometheus-release-notes)

## Receiver configuration and ingestion fixes

### OTLP defaults in 3.4.2

Starting in 3.4.2, the receiver applies its default configuration when `prometheus.yml` omits the `otlp:` block. (3.4.0)

### Insecure OTLP HTTP tracing

Use 3.11.1 or later if your OTLP HTTP tracing configuration sets `insecure: true`. Version 3.11.0 can fail to start with that setting. (3.11.0)

### OTLP sum ingestion

Version 3.10.0 fixes a case where ingesting OTLP sum metrics could silently lose samples. (3.10.0)

### Gzip OTLP request limits

The OTLP write endpoint enforces a size limit on the decompressed body of gzip-encoded requests. (3.12.0)

### OTLP metrics without datapoints

A metric with no datapoints no longer causes Prometheus to abort ingestion of the rest of the OTLP payload. (2026-09-prometheus-prometheus-release-notes)
