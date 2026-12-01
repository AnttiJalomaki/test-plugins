# Histograms, TSDB, and Storage

## Storage compatibility and encoding

### TSDB downgrade floor

Prometheus 2.55 is the oldest version that can read a Prometheus 3.0 TSDB. To verify a rollback target, you can upgrade to 2.55 and check it against the existing data before moving to 3.0. (3-migration)

### Start timestamp storage and chunk requirements

Enable experimental `--enable-feature=st-storage` to preserve start timestamps from scrapes and OTLP in the TSDB or Agent WAL. Prometheus can send the stored timestamps over Remote Write 2.0. (3.11.0)

With `--enable-feature=st-storage`, float encoding must resolve to XOR2 for startup and configuration validation to succeed, and a reload setting `storage.tsdb.chunk_encoding.floats: xor` is rejected. (feature-flags)

In 3.15.0, `--enable-feature=st-storage` automatically selects XOR2 for floats and start-timestamp-capable encoding for histograms. Remove the companion `xor2-encoding` and `histograms-st-encoding` flags when they were set solely to support `st-storage`. (2026-09-prometheus-prometheus-release-notes)

Replaying the `SamplesV2` WAL records written by `st-storage` requires Prometheus 3.11 or later. Check support for XOR2 and the histogram start timestamp formats before upgrading, rolling back, or shipping blocks to another system, since incompatible readers cannot query those blocks. (feature-flags)

### Float chunk encoding configuration

Enable experimental `--enable-feature=xor2-encoding` to write TSDB block chunks for float samples in the XOR2 format, which can encode start timestamps. (3.11.0)

Set `storage.tsdb.chunk_encoding.floats` to `xor` or `xor2` to select the float chunk encoding at runtime. This setting is available independently of `--enable-feature=xor2-encoding`. (3.13.0)

```yaml
storage:
  tsdb:
    chunk_encoding:
      floats: xor2
```

XOR2 float chunk encoding is stable in 3.15.0. Replace the deprecated `--enable-feature=xor2-encoding` with `storage.tsdb.chunk_encoding.floats: xor2`. (2026-09-prometheus-prometheus-release-notes)

With `st-storage` disabled, setting `storage.tsdb.chunk_encoding.floats: xor` overrides `--enable-feature=xor2-encoding`. A reload that changes the float encoding takes effect for each series when its next chunk is cut. (feature-flags-update-2)

Compaction honors the configured float chunk encoding when rewriting chunks, so rewritten XOR2 chunks keep the XOR2 encoding when it is selected. (3.13.2-3.14.0)

### Histogram start timestamp encoding

Enable the experimental `--enable-feature=histograms-st-encoding` to encode start timestamps in TSDB histogram and float histogram samples. (3.13.2-3.14.0)

### XOR2 chunk snapshots on restart

Version 3.13.0 fixes restart corruption when TSDB chunk snapshots contain XOR2-encoded float chunks. (3.13.0)

### Agent WAL replay during rollback

Prometheus Agent 3.15.0 skips unrecognized WAL record types during replay, which helps when rolling back from a newer version. (2026-09-prometheus-prometheus-release-notes)

## Native histogram validation and out-of-order ingestion

### Out-of-order native histograms

The TSDB can ingest out-of-order native histogram samples when configured for out-of-order ingestion. (3.0.0)

Remove `ooo-native-histograms` from `--enable-feature` when upgrading to 3.4.0. With `--enable-feature=native-histograms`, a positive `out_of_order_time_window` enables out-of-order ingestion for native histograms. (3.4.0)

### Returning scrape targets and moved rules

With out-of-order ingestion enabled, Prometheus 3.0 handles scrape targets that reappear and recording rules that move to a different group. (3.0.0-update-2)

### Native histogram schema handling

Scrapes and remote-write ingestion can reduce the resolution of exponential schemas in the range `-9` through `52` to fit the supported maximum. Prometheus can also reduce exponential histogram resolution when reading from stored chunks or remote read. The TSDB rejects unsupported schemas on append and skips invalid schemas during WAL or WBL replay. (3.7.0)

### Custom bucket validation

The TSDB rejects native histograms with a `NaN` custom bucket bound. It accepts `-Inf` as the first custom bound. (3.8.0)

### Appending mixed sample types

The TSDB now handles appends when a series switches sample types, such as from float samples to native histograms. (3.7.0-update-2)

## WAL metadata and replay

### Scrape metadata in the WAL

With `--enable-feature=metadata-wal-records`, Prometheus writes metadata for automatically generated scrape metrics such as `up`. This release also corrects WAL metadata for histograms and summaries. (3.2.0)

With `--enable-feature=metadata-wal-records`, protobuf scrapes now record WAL metadata correctly for native histograms with custom buckets. (3.7.0-update-2)

### WAL metadata in Agent mode

Prometheus Agent now supports `--enable-feature=metadata-wal-records`. (2026-11-prometheus-prometheus-release-notes)

### WAL replay for returning series

On restart, WAL replay preserves samples for series that were removed from the head while inactive and then reappeared before the next WAL checkpoint. (3.3.0-update-2)

### Unknown references during log replay

Monitor `prometheus_tsdb_wal_replay_unknown_refs_total` and `prometheus_tsdb_wbl_replay_unknown_refs_total` to distinguish unknown series references encountered during WAL and WBL replay. (3.4.0)

### Agent checkpoints from in-memory series

When embedding `agent.DB`, enable `CheckpointFromInMemorySeries` to build WAL checkpoints from the Agent’s in-memory series. (3.12.0-update-2)

## Retention, compaction, and startup

### Percentage-based TSDB retention

Set `storage.tsdb.retention.percentage` in the configuration file to cap TSDB storage at a percentage of disk capacity. (3.11.0)

Percentage-based retention works with a new TSDB data directory and preserves fractional percentages. (3.12.0)

### TSDB retention on reload

Reloading a configuration that removes a TSDB retention setting restores the corresponding CLI flag value. The configured `storage.tsdb.retention.time` now applies in the intended units, and runtime information reflects reloaded retention settings. (3.11.0)

### Compaction delay file

Set `--storage.tsdb.delay-compact-file.path` to specify the compaction delay file when coordinating TSDB compaction with Thanos. (3.9.0)

### TSDB block reload interval

Set `--storage.tsdb.block-reload-interval=2m` to have Prometheus check for changes to on-disk TSDB blocks every two minutes. (3.9.0)

### Staggered Head compaction

Enable `--enable-feature=delayed-compaction` to add a random delay of up to 10% of the chunk range to automatic Head compaction. When several Head compactions can run in succession, only the first is delayed, and the resulting blocks keep their usual time alignment. (feature-flags)

### Early compaction of stale series

Set `stale_series_compaction_threshold` in the configuration file to control the experimental early compaction of stale in-memory series. (3.10.0)

When early compaction evicts a series, it now retains samples exactly on a chunk-range boundary and preserves the series labels in the next WAL checkpoint for replay. (3.13.0)

Prometheus 3.14.0 fixes silent data loss and a possible crash loop with `stale_series_compaction_threshold`. It also fixes potential data loss on restart after compaction with out-of-order ingestion enabled. (3.13.2-3.14.0)

### Experimental fast startup

Enable `--enable-feature=fast-startup` to keep active-series state across restarts in `series_state.json` in the WAL directory. (3.11.0)

### Active query tracker on a full disk

Prometheus 3.13.2 prevents a `SIGBUS` crash in the active query tracker when the data disk fills up. (3.13.2-3.14.0)

### TSDB range queries after head-chunk truncation

Prometheus 3.13.1 fixes a TSDB head-chunk cache bug that could cause range queries to return samples from the wrong chunk or report a spurious "not found" error after head-chunk truncation. (3.13.1)

### TSDB restart after series deletion

Prometheus 3.13.3 fixes missing samples and query errors after a restart when the TSDB contains deleted series. (2026-09-prometheus-prometheus-release-notes)

### Uncached chunk I/O

On Linux, `--enable-feature=use-uncached-io` makes chunk writes bypass the page cache. (feature-flags)

Startup fails early if `--enable-feature=use-uncached-io` is set in an unsupported environment. (3.11.0)

## Head and sample monitoring

### Stale series in the TSDB head

Query `prometheus_tsdb_head_stale_series` to monitor the number of stale series in the current TSDB head. (3.6.0)

`prometheus_tsdb_head_stale_series` counts series correctly when they switch between floats, integer histograms, and float histograms. This also prevents those series from being evicted early. (3.13.2-3.14.0)

### Native histogram counts in the TSDB head

Monitor the number of native histogram series and buckets in the head with `prometheus_tsdb_head_native_histogram_series` and `prometheus_tsdb_head_native_histogram_buckets`, respectively. (3.13.2-3.14.0)

### Out-of-order sample lag

The `prometheus_tsdb_sample_ooo_delta` histogram records how far out of order samples arrive, in seconds, for both accepted and rejected samples. (3.9.0)

## Exemplar storage

### Exemplar retention during buffer resizing

Growing or shrinking the TSDB exemplar buffer can now preserve exemplars that earlier versions incorrectly discarded during the resize. (3.10.0-update-2)

### Unique exemplar label names

The TSDB rejects exemplars that repeat a label name. Emit each label name once to ingest the exemplar and retrieve it from `/api/v1/query_exemplars`. (2026-11-prometheus-prometheus-release-notes)
