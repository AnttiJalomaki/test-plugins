# Streams and Publishing

## API validation and compatibility

### Strict JetStream API decoding

(2.11.0-update-2)

Enable `strict` in the server's `jetstream` block to reject JetStream API requests containing unknown JSON fields.

```conf
jetstream {
  strict: true
}
```

(2.12.0)

JetStream now returns an error for requests with unknown JSON fields. Correct the request or update the client library, or temporarily restore permissive decoding during the migration.

```conf
jetstream {
  strict: false
}
```

### Pedantic stream and consumer configuration

(2.11.0-update-2)

Use pedantic mode when reconciling an asset against a desired configuration. Stream and consumer creates and updates fail if applying server defaults would change the requested configuration. [Change #5245](https://github.com/nats-io/nats-server/pull/5245)

### JetStream asset API levels

(2.11.0)

NATS 2.11 advertises JetStream API level `1`. Stream and consumer metadata expose the hosting server's version and API level in `_nats.ver` and `_nats.level`. Use `_nats.req.level` to check the level needed by the asset configuration. For example, per-message TTL and subject delete markers require level `1`.

### Required JetStream API level

(2.12.0-update-2)

Set `Nats-Required-Api-Level` on a JetStream API request to declare the minimum API level the server must support to handle it. Version 2.12 raises the server API level to `2`. [Change #7157](https://github.com/nats-io/nats-server/pull/7157)

```text
Nats-Required-Api-Level: 2
```

### Unsupported JetStream asset configurations

(2026-11-nats-io-nats-server-release-notes)

A server marks streams and consumers offline if it cannot support their stored configuration values. If the JetStream metadata leader lacks support for those values, it rejects updates. [Change #8843](https://github.com/nats-io/nats-server/pull/8843)

## Publishing preconditions and direct reads

### Subject selection for a sequence precondition

(2.11.0-update-2)

Pair `Nats-Expected-Last-Subject-Sequence-Subject` with `Nats-Expected-Last-Subject-Sequence` to check a different subject when publishing. For example, on a publish to `orders.events`, these headers require that the last message on `orders.revision` has stream sequence 42.

```text
Nats-Expected-Last-Subject-Sequence: 42
Nats-Expected-Last-Subject-Sequence-Subject: orders.revision
```

### Direct stream multi-get

(2.11.0-update-2)

JetStream direct multi-get retrieves multiple messages from a stream in one request. [ADR-31](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-31.md)

## Atomic and fast batches

### Atomic batch publishing

(2.12.0)

Set `allow_atomic` on the stream to opt in at JetStream API level 2. Request the first message with a batch ID of up to 64 characters and sequence `1`, then reuse the ID and increment the sequence for each entry. The first request returns an empty reply or an error, intermediate publishes can request empty replies, and `Nats-Batch-Commit: 1` stores the final message and returns a PubAck with `batch`, `count`, and the final stream sequence.

```json
{"name":"ORDERS","subjects":["orders.>"],"allow_atomic":true}
```

```sh
nats req orders.created 'created' -H 'Nats-Batch-Id: order-42' -H 'Nats-Batch-Sequence: 1'
nats req orders.ready 'ready' -H 'Nats-Batch-Id: order-42' -H 'Nats-Batch-Sequence: 2' -H 'Nats-Batch-Commit: 1'
```

### Atomic batch checks and abandonment

(2.12.0)

The server checks preconditions against stream state just before commit. Put `Nats-Expected-Last-Sequence` on the first entry only, and use `Nats-Expected-Last-Subject-Sequence` only for a subject that no earlier entry in the batch writes. Sequence gaps, failed preconditions, `Nats-Msg-Id`, and `Nats-Expected-Last-Msg-Id` reject the whole batch in 2.12.0.

A batch holds up to 1,000 messages and is abandoned after 10 idle seconds without an error reply. Watch for advisory type `io.nats.jetstream.advisory.v1.stream_batch_abandoned`, which carries the batch ID and reason. Mirrors and sources copy the resulting messages without applying the original batch checks.

### Fast batch publishing

(2.14.0)

Enable `AllowBatchPublish` on a standalone or replicated stream to use flow-controlled batch publishing. The server checks publish preconditions per message and ingests messages as the batch arrives. [ADR-50](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-50.md#fast-ingest-batch-publishing)

### End-of-batch commits

(2.14.0)

Atomic and fast batches accept an end-of-batch control message that commits the batch without adding the final control message to the stream.

(2.14.0-update-2)

After sending the last data message in an atomic batch, set this header on the separate commit request. [Change #7403](https://github.com/nats-io/nats-server/pull/7403)

```text
Nats-Batch-Commit: eob
```

### Fast batch sequence-gap reports

(2026-10-nats-io-nats-server-release-notes)

Fast batch publishing now reports backward sequence gaps as well as forward gaps. Clients that consume gap reports should handle both directions. [Change #8699](https://github.com/nats-io/nats-server/pull/8699)

## Message expiration and subject delete markers

### Per-message JetStream expiration

(2.11.0)

Enable `allow_msg_ttl` at stream creation or on an existing stream. The opt-in is irreversible for that stream. Publish with `Nats-TTL: 60` or `Nats-TTL: 1m` to expire the message relative to its stream timestamp. `Nats-TTL: never` exempts it from time-based expiration, including `MaxAge`. The PubAck rejects malformed and subsecond values, including zero, with `10165`, and returns `10166` for direct publishes carrying the header to a stream with TTL disabled.

### Subject delete markers

(2.11.0)

Set `subject_delete_marker_ttl` to at least one second to get a marker when age-based expiration removes the last message on a subject. Both stream `MaxAge` and per-message TTL expiration yield `Nats-Marker-Reason: MaxAge`; the marker itself carries a Go duration in `Nats-TTL`, such as `1m0s`. Enable rollups and allow purges, especially when creating or updating in pedantic mode. The server raises shorter finite message TTLs to the marker TTL and rewrites their stored `Nats-TTL` in integer seconds. Streams limited to one message per subject are exempt from that floor.

```json
{"name":"EVENTS","subjects":["events.>"],"allow_msg_ttl":true,"subject_delete_marker_ttl":60000000000,"allow_rollup_hdrs":true,"deny_purge":false}
```

## Counter streams

### Counter streams

(2.12.0)

Set `allow_msg_counter` at stream creation to make every subject an independent counter at API level 2. Use Limits retention with discard-old behavior and leave per-message TTL disabled. Mirrors copy counter messages verbatim.

```json
{"name":"COUNTERS","subjects":["count.>"],"allow_msg_counter":true}
```

### Counter increments and reads

(2.12.0)

Publish a signed integer delta in `Nats-Incr`. Counter streams require it and reject rollups and publish preconditions. Both the stored message body and the PubAck have a string `val` field for the new arbitrary-precision total. Read the last message for the subject to get its current value.

```sh
nats req count.hits '' -J -H 'Nats-Incr: +2'
```

### Counter aggregation and resets

(2.12.0)

A counter stream can merge upstream counter subjects through source subject transforms. `Nats-Counter-Sources` retains each source stream and original subject's last value, so the receiving stream applies the change in total even when updates were missed or a source was removed and re-added. Reset an upstream counter by publishing a delta equal to the negative of its current total, then optionally purge entries before the reset. A subject purge alone resets a standalone counter but leaves downstream totals intact.

## Scheduled messages

### Scheduled publishes

(2.12.0)

Set `allow_msg_schedules` at JetStream API level 2 and give each schedule a unique subject in the same stream as its target. A later publish to that schedule subject replaces the prior schedule. This opt-in can be added to an existing stream and is permanent.

```json
{"name":"SCHEDULES","subjects":["schedules.>","deliveries"],"allow_msg_schedules":true,"allow_msg_ttl":true}
```

```sh
nats pub -J schedules.deliveries.order42 'order 42' \
  -H 'Nats-Schedule: @at 2030-01-15T12:00:00Z' \
  -H 'Nats-Schedule-Target: deliveries' \
  -H 'Nats-Schedule-TTL: 5m'
```

### Schedule expiration and delivery headers

(2.12.0)

`@at` takes an RFC3339 timestamp and fires immediately if overdue, including after a restart. `Nats-TTL` limits how long the schedule itself stays eligible to fire. With `allow_msg_ttl` enabled, `Nats-Schedule-TTL` sets `Nats-TTL` on the generated message. Generated messages identify the schedule subject in `Nats-Scheduler` and carry `Nats-Schedule-Next`, which is `purge` for a one-off or the next invocation time for a recurring schedule.

### Recurring schedules and subject sampling

(2.12.0)

Use `Nats-Schedule: @hourly`, `Nats-Schedule: @every 5m`, or a six-field UTC cron expression with seconds first. Set `Nats-Schedule-Source` to a concrete subject to publish its latest stored message to the target on each run.

### Scheduled subject rollups

(2.14.0)

Set `Nats-Schedule-Rollup` on the schedule message to apply a rollup when the generated message is published to the target subject.

## Ingest limits, retention, and deduplication

### Stream ingest queue limits

(2.11.0)

Each stream now buffers up to 10,000 messages or 128 MB by default. Excess Core NATS publishes into the stream can be dropped, and JetStream publishers can receive `429 JSStreamTooManyRequests`. Waiting for PubAcks limits outstanding publishes. Tune the queue in the server's JetStream block if logs report excessive stream ingest.

```text
jetstream {
  max_buffered_msgs: 50000
  max_buffered_size: 256mib
}
```

(2.12.0-update-2)

The default `max_buffered_msgs` is now 100,000 messages per stream. [Change #6633](https://github.com/nats-io/nats-server/pull/6633)

### Rollups at the per-subject discard limit

(2.14.0-update-2)

A rollup publish can succeed even when a stream has reached its `discard_new_per_subject` limit. [Change #7974](https://github.com/nats-io/nats-server/pull/7974)

### Switching to Interest retention with no consumers

(2026-09-nats-io-nats-server-release-notes)

When a stream with no consumers is switched to Interest retention, JetStream removes its existing messages because there is no consumer interest. [2.14.7 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.7)

### Deduplication for sourced streams

(2.14.0)

A stream with sources can now disable deduplication or deduplicate messages arriving from multiple upstream streams.

### Last deduplication ID after restart

(2026-09-nats-io-nats-server-release-notes)

JetStream restores the stream's last deduplication message ID after a restart even if the last message is outside the deduplication window. [2.14.7 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.7)

### Clustered acknowledgment-driven removals

(2.11.0-update-2)

Clustered streams with interest-based or work queue retention now apply acknowledgment-driven removals in the same order on every replica. These removals can add Raft replication traffic.
