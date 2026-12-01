# Histograms, TSDB, and Start Timestamps

## Native histogram ingestion and validation

### Out-of-order native histograms

(3.0.0)

The TSDB can ingest out-of-order native histogram samples when configured for out-of-order ingestion.

### Out-of-order native histogram activation

(3.4.0)

Remove `ooo-native-histograms` from `--enable-feature` when upgrading to 3.4.0. With `--enable-feature=native-histograms`, a positive `out_of_order_time_window` enables out-of-order ingestion for native histograms.

### Returning scrape targets and moved rules

(3.0.0-update-2)

With out-of-order ingestion enabled, Prometheus 3.0 handles scrape targets that reappear and recording rules that move to a different group.

### Appending mixed sample types

(3.7.0-update-2)

The TSDB now handles appends when a series switches sample types, such as from float samples to native histograms.

### Native histogram schema handling

(3.7.0)

Scrapes and remote-write ingestion can reduce the resolution of exponential schemas in the range `-9` through `52` to fit the supported maximum. Prometheus can also reduce exponential histogram resolution when reading from stored chunks or remote read. The TSDB rejects unsupported schemas on append and skips invalid schemas during WAL or WBL replay.

### Custom bucket validation

(3.8.0)

The TSDB rejects native histograms with a `NaN` custom bucket bound. It accepts `-Inf` as the first custom bound.

## Start timestamp storage, encoding, and synthesis

### Start timestamp storage

(3.11.0)

Enable experimental `--enable-feature=st-storage` to preserve start timestamps from scrapes and OTLP in the TSDB or Agent WAL. Prometheus can send the stored timestamps over Remote Write 2.0.

### XOR2 float block encoding

(3.11.0; 2026-09-prometheus-prometheus-release-notes)

In 3.11.0, experimental `--enable-feature=xor2-encoding` writes TSDB block chunks for float samples in the XOR2 format, which can encode start timestamps.

XOR2 float chunk encoding is stable in 3.15.0. Replace the deprecated `--enable-feature=xor2-encoding` with `storage.tsdb.chunk_encoding.floats: xor2` (2026-09-prometheus-prometheus-release-notes).

### Histogram start timestamp encoding

(3.13.2-3.14.0)

Enable the experimental `--enable-feature=histograms-st-encoding` to encode start timestamps in TSDB histogram and float histogram samples.

### Encoding requirements with start timestamp storage

(feature-flags; 2026-09-prometheus-prometheus-release-notes)

With `--enable-feature=st-storage`, float encoding must resolve to XOR2 for startup and configuration validation to succeed, and a reload setting `storage.tsdb.chunk_encoding.floats: xor` is rejected (feature-flags).

In 3.15.0, `--enable-feature=st-storage` automatically selects XOR2 for floats and start-timestamp-capable encoding for histograms. Remove the companion `xor2-encoding` and `histograms-st-encoding` flags when they were set solely to support `st-storage` (2026-09-prometheus-prometheus-release-notes).

### Runtime float chunk encoding

(3.13.0)

Set `storage.tsdb.chunk_encoding.floats` to `xor` or `xor2` to select the float chunk encoding at runtime. This setting is available independently of `--enable-feature=xor2-encoding`.

```yaml
storage:
  tsdb:
    chunk_encoding:
      floats: xor2
```

### Float chunk encoding on reload

(feature-flags-update-2)

With `st-storage` disabled, setting `storage.tsdb.chunk_encoding.floats: xor` overrides `--enable-feature=xor2-encoding`. A reload that changes the float encoding takes effect for each series when its next chunk is cut.

### Float chunk encoding during compaction

(3.13.2-3.14.0)

Compaction honors the configured float chunk encoding when rewriting chunks, so rewritten XOR2 chunks keep the XOR2 encoding when it is selected.

### Storage format compatibility

(feature-flags)

Replaying the `SamplesV2` WAL records written by `st-storage` requires Prometheus 3.11 or later. Check support for XOR2 and the histogram start timestamp formats before upgrading, rolling back, or shipping blocks to another system, since incompatible readers cannot query those blocks.

### XOR2 chunk snapshots on restart

(3.13.0)

Version 3.13.0 fixes restart corruption when TSDB chunk snapshots contain XOR2-encoded float chunks.

### Start timestamp synthesis for scrapes

(3.12.0)

Enable `--enable-feature=st-synthesis` to fill in unknown start timestamps for scraped cumulative metrics. This can supply start timestamps when sending samples to delta or OpenTelemetry-based backends via Remote Write 2.0.

### Start timestamp synthesis and sample ordering

(feature-flags)

With `st-synthesis`, Prometheus drops the first scraped sample to establish the start timestamp and subtracts its value from subsequent samples, so a series with a single sample can disappear. Cumulative samples without start timestamps must arrive in order even when `storage.tsdb.out_of_order_time_window` is set, and a failed append clears that series' reference so the next sample is dropped again.

### Start timestamps on pushed metrics

(feature-flags-update-2)

Supply start timestamps upstream for data sent to the OTLP and Remote Write receivers. `st-synthesis` runs at scrape time.

### Start timestamp synthesis for summaries

(2026-09-prometheus-prometheus-release-notes)

The v2 scrape appender can synthesize start timestamps for summary `_count` and `_sum` series.

## Zero ingestion and scrape negotiation

### Created-timestamp zero ingestion

(3.0.0)

With `--enable-feature=created-timestamp-zero-ingestion`, Prometheus stops emitting separate `_created` series and can ingest zero samples from created timestamps on native histograms.

### Scrape protocol negotiation for zero injection

(feature-flags)

Start timestamps must be exposed by the scrape target in Prometheus protobuf or OpenMetrics 1.0. With `--enable-feature=created-timestamp-zero-ingestion`, the default `scrape_protocols` becomes `[PrometheusProto, OpenMetricsText1.0.0, OpenMetricsText0.0.1, PrometheusText0.0.4]`, prioritizing protobuf unless you explicitly configure the list.

## Retention, blocks, and compaction

### Percentage-based TSDB retention

(3.11.0; 3.12.0)

Set `storage.tsdb.retention.percentage` in the configuration file to cap TSDB storage at a percentage of disk capacity (3.11.0). Percentage-based retention works with a new TSDB data directory and preserves fractional percentages (3.12.0).

### TSDB retention on reload

(3.11.0)

Reloading a configuration that removes a TSDB retention setting restores the corresponding CLI flag value. The configured `storage.tsdb.retention.time` now applies in the intended units, and runtime information reflects reloaded retention settings.

### Compaction delay file

(3.9.0)

Set `--storage.tsdb.delay-compact-file.path` to specify the compaction delay file when coordinating TSDB compaction with Thanos.

### TSDB block reload interval

(3.9.0)

Set `--storage.tsdb.block-reload-interval=2m` to have Prometheus check for changes to on-disk TSDB blocks every two minutes.

### Staggered Head compaction

(feature-flags)

Enable `--enable-feature=delayed-compaction` to add a random delay of up to 10% of the chunk range to automatic Head compaction. When several Head compactions can run in succession, only the first is delayed, and the resulting blocks keep their usual time alignment.

### Early compaction of stale series

(3.10.0)

Set `stale_series_compaction_threshold` in the configuration file to control the experimental early compaction of stale in-memory series.

### Stale-series compaction durability

(3.13.0)

When early compaction evicts a series, it now retains samples exactly on a chunk-range boundary and preserves the series labels in the next WAL checkpoint for replay.

### TSDB compaction and data retention

(3.13.2-3.14.0)

Prometheus 3.14.0 fixes silent data loss and a possible crash loop with `stale_series_compaction_threshold`. It also fixes potential data loss on restart after compaction with out-of-order ingestion enabled.

### Stale-series counts across sample type changes

(3.13.2-3.14.0)

`prometheus_tsdb_head_stale_series` counts series correctly when they switch between floats, integer histograms, and float histograms. This also prevents those series from being evicted early.

## Replay, startup, and storage correctness

### WAL replay for returning series

(3.3.0-update-2)

On restart, WAL replay preserves samples for series that were removed from the head while inactive and then reappeared before the next WAL checkpoint.

### Unknown references during log replay

(3.4.0)

Monitor `prometheus_tsdb_wal_replay_unknown_refs_total` and `prometheus_tsdb_wbl_replay_unknown_refs_total` to distinguish unknown series references encountered during WAL and WBL replay.

### Scrape metadata in the WAL

(3.2.0)

With `--enable-feature=metadata-wal-records`, Prometheus writes metadata for automatically generated scrape metrics such as `up`. This release also corrects WAL metadata for histograms and summaries.

### WAL metadata for custom-bucket native histograms

(3.7.0-update-2)

With `--enable-feature=metadata-wal-records`, protobuf scrapes now record WAL metadata correctly for native histograms with custom buckets.

### Experimental fast startup

(3.11.0)

Enable `--enable-feature=fast-startup` to keep active-series state across restarts in `series_state.json` in the WAL directory.

### Agent checkpoints from in-memory series

(3.12.0-update-2)

When embedding `agent.DB`, enable `CheckpointFromInMemorySeries` to build WAL checkpoints from the Agent’s in-memory series.

### Agent WAL replay during rollback

(2026-09-prometheus-prometheus-release-notes)

Prometheus Agent 3.15.0 skips unrecognized WAL record types during replay, which helps when rolling back from a newer version.

### TSDB range queries after head-chunk truncation

(3.13.1)

Prometheus 3.13.1 fixes a TSDB head-chunk cache bug that could cause range queries to return samples from the wrong chunk or report a spurious "not found" error after head-chunk truncation.

### TSDB restart after series deletion

(2026-09-prometheus-prometheus-release-notes)

Prometheus 3.13.3 fixes missing samples and query errors after a restart when the TSDB contains deleted series.

### Active query tracker on a full disk

(3.13.2-3.14.0)

Prometheus 3.13.2 prevents a `SIGBUS` crash in the active query tracker when the data disk fills up.

## Exemplars and I/O

### Exemplar retention during buffer resizing

(3.10.0-update-2)

Growing or shrinking the TSDB exemplar buffer can now preserve exemplars that earlier versions incorrectly discarded during the resize.

### Unique exemplar label names

(2026-11-prometheus-prometheus-release-notes)

The TSDB rejects exemplars that repeat a label name. Emit each label name once to ingest the exemplar and retrieve it from `/api/v1/query_exemplars`.

### Uncached chunk writes

(feature-flags)

On Linux, `--enable-feature=use-uncached-io` makes chunk writes bypass the page cache.

### Uncached I/O platform checks

(3.11.0)

Startup fails early if `--enable-feature=use-uncached-io` is set in an unsupported environment.
