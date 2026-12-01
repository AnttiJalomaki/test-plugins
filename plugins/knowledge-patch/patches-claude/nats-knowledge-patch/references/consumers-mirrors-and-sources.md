# Consumers, Mirrors, and Sources

## Consumer configuration and limits

### Default consumer limit per stream (2026-09-nats-io-nats-server-release-notes)

In 2.15, new consumer creation is capped at 1,000 consumers per stream unless the stream configuration or account limits specify `max_consumers`. Set `default_max_consumers` in the server's JetStream limits to override the default, with `-1` disabling it. [2.15.0 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.0)

```conf
jetstream {
  limits {
    default_max_consumers: -1
  }
}
```

### Zero consumer limits on stream updates (2.12.12)

When updating a JetStream stream, the server now interprets zero-valued consumer limits as unlimited. [Change #8286](https://github.com/nats-io/nats-server/pull/8286)

### Consumer tier limits (2.14.6)

JetStream now distinguishes consumer tiers when applying configured limits. [Change #8484](https://github.com/nats-io/nats-server/pull/8484)

### Consumer storage type updates (2.12.14)

JetStream now returns an error when an update attempts to change an existing consumer's storage type. [Change #8382](https://github.com/nats-io/nats-server/pull/8382)

### Consumer direct and sourcing status (2.14.6)

A JetStream consumer update can no longer change whether the consumer is direct or used for sourcing. [Change #8478](https://github.com/nats-io/nats-server/pull/8478)

### Consumer creation after clustered stream creation (2.12.14)

JetStream now handles clustered consumer creation immediately after clustered stream creation, fixing a spurious `stream not found` response. [Change #8410](https://github.com/nats-io/nats-server/pull/8410)

### Same-name consumer creation (2.14.6)

If a create request encounters a consumer with the same name, JetStream preserves the existing consumer's state. [Change #8491](https://github.com/nats-io/nats-server/pull/8491)

## Pull priorities and pins

### Pull consumer priority groups (2.11.0)

A pull consumer with a priority policy takes exactly one group in 2.11.0. Use a group name of up to 16 characters drawn from ASCII letters, digits, `-`, `_`, `/`, and `=`. Every pull must include the configured `group`. Choose the policy and whether to use groups when creating the consumer.

### Overflow pulls (2.11.0)

Set `priority_policy` to `overflow` with explicit acknowledgments. A pull can wait for `min_pending` undelivered messages or `min_ack_pending` unacknowledged messages. When both thresholds are present, either one reaching its threshold makes the pull eligible. A waiting pull can still receive heartbeats.

```json
{"priority_policy":"overflow","priority_groups":["jobs"],"ack_policy":"explicit"}
{"batch":10,"group":"jobs","min_pending":1000,"min_ack_pending":100}
```

### Pinned pull clients (2.11.0)

Set `priority_policy` to `pinned_client` with explicit acknowledgments. Pulls with just the group wait as standby candidates while a client holds the pin. The selected client receives `Nats-Pin-Id` on deliveries and sends that value as `id` on subsequent pulls. A pull with a stale ID receives status `423`; clear the ID and pull again with the group. A new pull with the current ID renews the pin. Set pull expiry below the pin timeout, which defaults to two minutes and can be updated.

```json
{"priority_policy":"pinned_client","priority_groups":["jobs"],"ack_policy":"explicit","priority_timeout":120000000000}
{"batch":10,"group":"jobs","id":"<value of Nats-Pin-Id>"}
```

To clear a pin administratively, request `$JS.API.CONSUMER.UNPIN.<STREAM>.<CONSUMER>` with `{"group":"jobs"}`.

### Prioritized pulls (2.12.0)

Set `priority_policy` to `prioritized` to let a lower-priority pull receive work as soon as higher-priority pulls are absent. Higher-priority pulls take precedence when they return. [Prioritized policy](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-42.md#prioritized-policy)

## Pausing and resetting delivery

### Consumer pausing and assignment changes

**2.11.0:**

Set `PauseUntil` at creation or use the pause API on an existing consumer. Delivery resumes at the deadline, and consumer heartbeats continue during the pause.

**2026-09-nats-io-nats-server-release-notes:**

Pausing a consumer now preserves its in-flight assignment change. A consumer leader can also step down while changes are pending. [2.14.7 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.7)

### Consumer delivery-state reset and replies

**2.14.0:**

The reset API clears pending and redelivery state and restarts the consumer sequence at 1. Send an empty payload or `{"seq":0}` to resume after the stream acknowledgment floor, or a positive `seq` to resume at or after that stream sequence. Explicit sequences require `all`, `by_start_sequence`, or `by_start_time` and must respect any configured start. The response includes updated consumer info and the reset sequence. [Reset API](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-60.md#consumer-delivery-state-reset-api)

```sh
nats req '$JS.API.CONSUMER.RESET.ORDERS.REPLAY' '{"seq":42}'
```

Clients should allow consumer sequences to restart after an externally initiated reset. Ordered clients can handle the gap through their usual recovery. Advancing a sourcing consumer skips upstream messages, and a mirror suppresses duplicates when its consumer is rewound.

**2.14.4:**

JetStream now returns responses to consumer reset requests made through a service import. [Change #8407](https://github.com/nats-io/nats-server/pull/8407)

**2026-11-nats-io-nats-server-release-notes:**

Delivery pauses while a reset is in flight, and the reset reply reports the state at the reset position. In 2.15.3, resetting a `last_per_subject` consumer rebuilds the last-message-per-subject selection and reports lookup errors. [Reset change](https://github.com/nats-io/nats-server/pull/8802), [last-per-subject change](https://github.com/nats-io/nats-server/pull/8862)

## Delivery state, filters, and redelivery

### Consumer starting sequence (2.11.0-update-2)

A consumer now consistently honors its configured starting sequence. Consumers used internally by sources and mirrors are exempt from this guarantee.

### Pending counts for last-per-subject consumers (2.14.3)

For memory-backed streams, `NumPending` now counts deliveries correctly for consumers using `DeliverLastPerSubject`. [Change #8313](https://github.com/nats-io/nats-server/pull/8313)

### Purges and rollups with multiple consumer filters (2026-09-nats-io-nats-server-release-notes)

When a consumer has multiple subject filters, a purge or rollup preserves its pending deliveries on unrelated subjects. [2.14.7 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.7)

### Redelivery after a consumer leader change (2.11.0-update-2)

Replicated consumers preserve pending redeliveries of unacknowledged messages across a leader change.

### Maximum-deliveries advisory after a limit reduction (2026-10-nats-io-nats-server-release-notes)

When lowering a consumer's `max_deliver` below a message's existing delivery count, expect the maximum-deliveries-exceeded advisory for that message. [Change #8605](https://github.com/nats-io/nats-server/pull/8605)

### Acknowledgments for consumer names containing `%` (2.12.12)

JetStream now matches acknowledgment subscriptions correctly when the consumer name contains `%`. [Change #8301](https://github.com/nats-io/nats-server/pull/8301)

## Inactivity and pull cleanup

### Pull expiry counts as consumer activity (2026-09-nats-io-nats-server-release-notes)

An expiring pull request now counts as activity when evaluating a consumer's `inactive_threshold`, which can defer inactivity cleanup. [2.14.7 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.7)

### Ephemeral consumer inactivity after restart (2026-10-nats-io-nats-server-release-notes)

JetStream applies `inactive_threshold` to recovered ephemeral consumers after a server restart, so they remain eligible for inactivity cleanup. [Change #8732](https://github.com/nats-io/nats-server/pull/8732)

### Pull request cleanup through service imports (2026-11-nats-io-nats-server-release-notes)

A pull request made through a service import is removed when the requester loses interest, even if wildcard interest in the response subject remains. [Change #8797](https://github.com/nats-io/nats-server/pull/8797)

## Durable sourcing and flow control

### Reliable WorkQueue and Interest replication (2.14.0)

JetStream automatically creates and reuses an ordered durable consumer to source or mirror a WorkQueue or Interest stream, acknowledging messages after downstream persistence. Managed consumers have names starting with `JS_SRC_` or `JS_MIRROR_`, and identify the destination using `_nats.src.stream`, `_nats.src.acc`, and `_nats.src.domain` or the corresponding `_nats.mirror.*` keys. Removing the source or mirror configuration attempts to delete its managed consumer, so check for a leftover durable after removal. [ADR-60](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-60.md)

### Pre-created durable sourcing consumers (2.14.0)

Create an upstream durable push consumer and reference its name and delivery subject in the source or mirror's `consumer` object. Set any starting sequence, starting time, or subject filter on the consumer itself. This also lets you pause replication by pausing the consumer or select policies such as `last_per_subject` and `original` replay. A sourcing consumer on a WorkQueue stream occupies its filter, so use Interest or Limits retention when another consumer needs overlapping subjects.

```json
{
  "name": "AGGREGATE",
  "sources": [{
    "name": "UPSTREAM",
    "consumer": {"name": "replicate", "deliver_subject": "replication.upstream"}
  }]
}
```

### AckFlowControl policy and WorkQueue filters

**2.14.0:**

Use `AckFlowControl` with flow control enabled, an idle heartbeat, and `MaxDeliver` set to `-1`. Leave `AckWait` and `BackOff` unset. Flow-control replies carry `Nats-Last-Stream` and `Nats-Last-Consumer` to acknowledge persisted deliveries cumulatively. `MaxAckPending` caps outstanding messages and triggers flow control at the limit, and heartbeats trigger it when the stream is idle.

**2.14.6:**

For a WorkQueue stream, cumulative acknowledgments from an `AckFlowControl` consumer apply only to messages that match its subject filter. Messages outside the filter remain available to their own consumers. [Change #8431](https://github.com/nats-io/nats-server/pull/8431), [Change #8528](https://github.com/nats-io/nats-server/pull/8528)

### Durable sourcing across upgrades and downgrades (2.14.0)

An older upstream server may log `unknown field "sourcing"` during a mixed-version rollout. The 2.14 server retries with the old-style consumer. Sourcing and mirroring may temporarily stall during a downgrade, and WorkQueue and Interest sourcing or mirroring on 2.12 uses ephemeral consumers. Durables configured with `AckFlowControl` go offline until upgraded back to 2.14.

### Domain-aware ACK and flow-control subjects

**2.14.0:**

Servers accept both subject formats and emit v1 by default in 2.14. Before the default changes to v2 in 2.15, add v2 patterns to account imports, exports, or permissions scoped by stream, such as `$JS.ACK.<stream>.>` and `$JS.FC.<stream>.>`. The catch-all patterns `$JS.ACK.>` and `$JS.FC.>` already match both.

```text
$JS.ACK.<domain>.<account hash>.<stream>.<consumer>.<num delivered>.<stream sequence>.<consumer sequence>.<timestamp>.<num pending>
```

When parsing ACK metadata, accept the 9-token v1 layout and the v2 layout with 11 or more tokens. In v2, `_` in the domain position means no domain. Publish acknowledgments to the supplied reply subject as-is. [ACK reply subjects](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-15.md#jsack)

**2.14.0-update-2:**

A v2 flow-control subject places the domain and account hash before the stream and consumer. This permission pattern matches flow-control replies for consumer `REPLAY` on stream `ORDERS` in domain `EU`, with `*` matching the account hash. [Change #7860](https://github.com/nats-io/nats-server/pull/7860)

```text
$JS.FC.EU.*.ORDERS.REPLAY.>
```

### Domain-aware source and mirror reply subjects (2026-09-nats-io-nats-server-release-notes)

JetStream sources and mirrors can now opt in to domain- and account-aware reply subjects. [2.15.0 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.0)

### Stalled source and mirror flow control (2026-10-nats-io-nats-server-release-notes)

Stalled flow control for a source or mirror now appears in stream info and warning logs. For replication across accounts, check for missing `$JS.FC.>` imports or exports when this stall is reported. [Change #8633](https://github.com/nats-io/nats-server/pull/8633)

## Mirror promotion and recreated sources

### Permanent mirror promotion

**2.12.0:**

Delete the primary stream or remove its configured subjects before promoting a mirror. Clear the mirror configuration and assign the primary's subjects to the promoted stream.

**2.12.0-update-2:**

Promoting a JetStream mirror to a regular stream is irreversible. [Change #7171](https://github.com/nats-io/nats-server/pull/7171)

### Replication after a source stream is recreated (2.15.0-preview.1) (releases)

JetStream detects a recreated source stream and resumes sourcing from the beginning of the new stream. [Change #8384](https://github.com/nats-io/nats-server/pull/8384)
