# Storage, Reliability, and Observability

## Dead letter queue and restart persistence

### Dead letter queue (4.2.0)

The dead letter queue preserves invalid chunks, including filesystem-backed chunks, for later inspection and troubleshooting.

### Dead letter queue persistence across restarts (5.0.0)

Dead letter queue data in the storage backlog survives restarts and remains available for inspection.

## Emitter and uploader backpressure

### Filesystem emitter backpressure (5.0-guide)

For filesystem-backed emitters such as those used by `rewrite_tag`, `storage.pause_on_chunks_overlimit` now defaults to on, pausing the emitter at `storage.max_chunks_up`. To preserve the previous behavior, explicitly set `storage.pause_on_chunks_overlimit off` on the relevant input.

### Emitter buffering under backpressure (5.0.9)

The emitter counts pending queued bytes toward `mem_buf_limit` and retains buffered records while paused.

### Input pause and resume (4.1.0)

Input plugins including `tcp`, `event_type`, and `splunk` now support pause and resume.

### S3 uploader cooldowns and spool backpressure in 5.2.1 [^november-notes]

The `s3` output persists uploader cooldowns and propagates backpressure from its spool.

## Health and operational metrics

### JSON health endpoint (5.0-guide)

The built-in monitoring server's `/api/v2/health` endpoint returns JSON and responds with HTTP `200` when healthy or `500` when unhealthy.

### Output chunk-latency histogram (4.0.6)

The output metrics include a histogram of chunk latency. Use its buckets to monitor the distribution of chunk processing times.

### Hot-reload metric type (5.0-guide)

`fluentbit_hot_reloaded_times` changed from a gauge to a counter. Use counter functions such as PromQL `rate()` or `increase()` in dashboards and alerts.

### Output backpressure duration (5.0-guide)

Output backpressure duration metrics measure how long Fluent Bit spends waiting on downstream pressure.

### Operational record accounting (5.0.0)

The `s3` output accounts for logical records more accurately. Metrics also better account for grouped logs, retries, and routed traffic, which can affect comparisons with counts from earlier versions.

### Routing metrics (4.2.0)

The `/metrics` endpoint now includes routing metrics for matched and unmatched logs and dropped events.

[^november-notes]: Source batch: `2026-11-fluent-fluent-bit-release-notes`.
