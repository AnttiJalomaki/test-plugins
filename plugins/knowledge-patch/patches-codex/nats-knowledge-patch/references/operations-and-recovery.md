# Operations and Recovery

## Configuration and server lifecycle

### Server, cluster, and gateway names

(2.11.0)

Spaces in configured server, cluster, or gateway names now cause startup to fail.

### Unquoted strings with numeric prefixes

(2026-10-nats-io-nats-server-release-notes)

The configuration parser now accepts an unquoted value such as `0K1abc` as a string even when its leading number is followed by a size or exponent suffix. [Change #8263](https://github.com/nats-io/nats-server/pull/8263)

### Configuration digest

(2.11.0)

Run `nats-server -t -c nats.conf` and compare the reported hash with `config_digest` in `/varz` to check a file against the running server's configuration.

### Configuration reload checks

(2026-11-nats-io-nats-server-release-notes)

In 2.15.3, use `-t --test_reload <file>` to check a proposed configuration change. Exit code `3` means the change requires a restart. Plain `-t` now applies command-line flags as startup does. Embedded servers can use `CheckReload` or `CheckReloadOptions`. [Change #8829](https://github.com/nats-io/nats-server/pull/8829)

```sh
nats-server -c current.conf -t --test_reload proposed.conf
```

### Server metadata

(2.12.0)

Use `server_metadata` to attach string key-value pairs to a server, for example `server_metadata: { region: "eu" }`.

### Server feature flags

(2.14.0)

Set Boolean overrides in `feature_flags` and restart to apply them. Omit a flag to use the release default. The server logs and ignores unknown flag names. Remove the entire `feature_flags` block before downgrading to 2.12. [ADR-53](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-53.md)

```conf
feature_flags {
  js_ack_fc_v2: true
}
```

Set `js_ack_fc_v2` to `true` to emit v2 ACK and flow-control subjects or `false` to emit v1. Either setting accepts both formats.

### Raft delete ranges enabled by default

(2026-09-nats-io-nats-server-release-notes)

Version 2.15 enables `js_raft_delete_range` by default. [2.15.0 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.0)

### Graceful shutdown status

(2.11.0)

A graceful shutdown such as `SIGTERM` now exits with status `0`.

### Leafnode connections during lame duck shutdown

(2026-10-nats-io-nats-server-release-notes)

Lame duck shutdown now sheds leafnode connections alongside ordinary client connections. [Change #8695](https://github.com/nats-io/nats-server/pull/8695)

### Lame duck signal sequencing

(2026-11-nats-io-nats-server-release-notes)

Sending `SIGTERM` immediately after `SIGUSR2` now preserves lame duck mode. The server continues to deliver its own replies after the lame duck event. [Change #8750](https://github.com/nats-io/nats-server/pull/8750)

## Health, monitoring, and tracing

### JetStream readiness and metadata health

(2.11.0)

Use `/healthz?js-server-only=true` to check the local server's JetStream readiness independently of metadata leadership. Use `/healthz?js-meta-only=true` to check the health of the JetStream metadata group.

### Leafnode remote readiness

(2026-11-nats-io-nats-server-release-notes)

Use `/healthz?leaf-remotes-connected=true` to make the health endpoint return unavailable until every enabled solicited leafnode remote is connected. [Change #8735](https://github.com/nats-io/nats-server/pull/8735)

### Clustered JetStream health checks

(2026-11-nats-io-nats-server-release-notes)

Raft health checks wait for the leader's initial data to be applied and give newly assigned replicated streams and consumers time to start. Clustered health checks also report write errors on single-replica streams. [Raft health change](https://github.com/nats-io/nats-server/pull/8817), [single-replica health change](https://github.com/nats-io/nats-server/pull/8850)

### Expired JWT accounts in health checks

(2.12.14)

`/healthz` now skips expired JWT accounts. Track account JWT expiration separately from server health. [Change #8379](https://github.com/nats-io/nats-server/pull/8379)

### JetStream limits in `/varz` after reload

(2.12.14)

After a configuration reload changes JetStream limits, `/varz` reports the updated values. [Change #8394](https://github.com/nats-io/nats-server/pull/8394)

### Exact monitoring filters

(2.12.0-update-2)

Set `exact_match` to true on monitoring filters that support it to match a server name, host, or cluster exactly. [Change #7260](https://github.com/nats-io/nats-server/pull/7260)

### Connection monitoring filters with a connection ID

(2026-10-nats-io-nats-server-release-notes)

A `/connz` request with `cid` now also applies any supplied account, user, and MQTT client ID filters. [Change #8613](https://github.com/nats-io/nats-server/pull/8613)

### WebSocket transport in leafnode monitoring

(2026-10-nats-io-nats-server-release-notes)

Use `/leafz` to see whether a leafnode connection uses WebSockets. [Change #8683](https://github.com/nats-io/nats-server/pull/8683)

### Monitoring JSONP removal

(2.12.12)

Monitoring endpoints no longer wrap responses in JSONP callbacks. Update monitoring clients to read the response as JSON. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.12.12)

### Connection messages at debug level

(2.12.12)

Some per-connection log messages now require debug logging. Enable debug logging if you rely on those messages for troubleshooting. [Change #8289](https://github.com/nats-io/nats-server/pull/8289)

### JetStream API request counts

(2.14.6)

JetStream API statistics now exclude internal message-delete proposals. Account for the change when comparing request counts across the upgrade. [Change #8502](https://github.com/nats-io/nats-server/pull/8502)

### Global-account system events

(2.12.0)

The global account `$G` now emits system events such as client connect and disconnect events.

### Leadership start time in asset info

(2.12.0-update-2)

Read `leader_since` in a stream or consumer info response to see when the current leader took over. [Change #7189](https://github.com/nats-io/nats-server/pull/7189)

### Distributed message tracing

(2.11.0)

Subscribe to an inbox and publish with `Nats-Trace-Dest` set to that inbox. Servers on the path report ingress, egress, subject mappings, and account import/export crossings. Add `Nats-Trace-Only: true` to collect events without delivering the message to subscribers on the original subject.

```text
Nats-Trace-Dest: _INBOX.orders_trace
Nats-Trace-Only: true
```

### Trace context preservation

(2.14.0)

Message tracing now preserves the incoming `traceparent` header.

### Disable server tracing for a message

(2.14.0-update-2)

Use the literal value `trace disabled` in `Nats-Trace-Dest` to turn off all server tracing for that publish. [Change #7755](https://github.com/nats-io/nats-server/pull/7755)

```text
Nats-Trace-Dest: trace disabled
```

### Leafnode trace-destination permissions

(2.14.3)

Leafnode connections now enforce publish permissions on the subject in `Nats-Trace-Dest`. Allow the trace destination subject in the applicable leafnode permissions when tracing messages over the link. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.3)

## Placement, scaling, and leadership

### Placement preferences on leader stepdown

(2.11.0-update-2)

Set `preferred` on a JetStream metadata, stream, or consumer leader stepdown request to express a preference for a cluster or placement tags when leadership moves. [Change #6282](https://github.com/nats-io/nats-server/pull/6282), [Change #6284](https://github.com/nats-io/nats-server/pull/6284)

### Automatic asset migration delay

(2.11.0-update-2)

Configure a delay with `js_cluster_migrate` to control how long a failure can persist before JetStream migrates affected assets. [Change #5903](https://github.com/nats-io/nats-server/pull/5903)

### Stream creation with offline replicas

(2.12.0-update-2)

A replicated stream can be created while some of its replica nodes are offline. [Change #7075](https://github.com/nats-io/nats-server/pull/7075)

### Standalone stream replica validation

(2.14.6)

On a standalone JetStream server, updating a stream to request more than one replica now fails. [Change #8464](https://github.com/nats-io/nats-server/pull/8464)

### Revising JetStream placement during a move (2.15.0-preview.1)

(releases)

JetStream reconciles streams and consumers to their desired placement and replication factor. You can revise either setting while a move or scale is in progress and let the server converge on the updated target. [Preview release notes](https://github.com/nats-io/nats-server/releases#release-v2.15.0-preview.1)

### Cancel a stream move (2.15.0-preview.1)

(releases)

The `$JS.API.STREAM.CANCEL_MOVE` API cancels an in-progress stream move or scale and returns the stream to its original placement. [Change #8476](https://github.com/nats-io/nats-server/pull/8476)

### Evacuate JetStream nodes and stream peers (2.15.0-preview.1)

(releases)

Use `$JS.API.SERVER.EVACUATE` to evacuate a node's streams and their consumers. Use `$JS.API.STREAM.PEER.EVACUATE.*` to evacuate a peer and its consumers for a single stream, transferring their data and state for maintenance. [Change #8443](https://github.com/nats-io/nats-server/pull/8443)

### JetStream HA asset limit during placement and moves

(2026-10-nats-io-nats-server-release-notes)

In 2.15.1, the JetStream metadata leader consistently enforces `max_ha_assets` when placing, scaling, or moving streams and consumers. Account for the limit on destination peers when planning a move. [Change #8639](https://github.com/nats-io/nats-server/pull/8639)

### Account tiers for stream scale-down

(2026-10-nats-io-nats-server-release-notes)

In 2.14.8, a stream scale-down request fails if the account has no configured tier for the requested replica count. Configure the target tier before scaling down. [Change #8608](https://github.com/nats-io/nats-server/pull/8608)

### Live scaling to and from one replica

(2026-11-nats-io-nats-server-release-notes)

In 2.15.3, streams can scale up from one replica during continuous publishing. Scaling streams and consumers to or from one replica preserves writes, acknowledgments, and atomic batch guarantees during the transition. [Scaling progress change](https://github.com/nats-io/nats-server/pull/8762), [scaling consistency change](https://github.com/nats-io/nats-server/pull/8766)

### Consumer moves during stream relocation

(2026-10-nats-io-nats-server-release-notes)

In 2.15.1, JetStream waits until new stream peers hold the stream data before moving consumers to them. [Change #8678](https://github.com/nats-io/nats-server/pull/8678)

### JetStream requests during metadata catch-up

(2026-10-nats-io-nats-server-release-notes)

Stream and consumer placement now prefers peers that are current with JetStream metadata. Stream and consumer create and delete requests received during metadata catch-up get their replies once catch-up completes. [Change #8643](https://github.com/nats-io/nats-server/pull/8643)

### JetStream API request priority

(2.14.0-update-2)

Account info and stream and consumer info and list requests use a separate queue with lower priority than create, update, and delete requests. [Change #7898](https://github.com/nats-io/nats-server/pull/7898)

### Leadership changes and request availability

(2.11.0)

New JetStream metadata, stream, and consumer leaders wait until they catch up with their Raft logs before serving reads and writes. Account for that delay when retrying requests during failover.

### Raft overload leadership

(2.14.0)

A leader that falls behind under proposal load can step down so a healthier peer can take over. When a majority of peers are equally overloaded, expect degraded operation while they catch up.

### JetStream usage after peer removal

(2026-09-nats-io-nats-server-release-notes)

Removing a JetStream peer now clears its usage from the remaining nodes' accounting. [2.14.7 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.7)

## Storage, recovery, and restore

### Windows filestore keys

(2.11.0)

JetStream filestore encryption keys can be stored in a TPM on Windows.

### Filestore memory tuning

(2.12.0)

The filestore can now release caches under memory pressure. Tune the Go `GOMEMLIMIT` to fit available memory or the deployment's memory reservation, and check the effective `GOMEMLIMIT` and `GOMAXPROCS` in server stats.

### JetStream disk I/O concurrency

(2.12.14)

The default disk I/O concurrency limit is now 4,096 slots. It previously scaled with CPU count. Set `max_concurrent_io` in the server's `jetstream` block to override it. [Change #8336](https://github.com/nats-io/nats-server/pull/8336)

```conf
jetstream {
  max_concurrent_io: 2048
}
```

### Stream writes and flush defaults

(2.12.0-update-2)

Streams can opt into asynchronous writes. Replicated streams flush asynchronously by default unless `sync: always` is configured. [Write mode](https://github.com/nats-io/nats-server/pull/7315), [Flush default](https://github.com/nats-io/nats-server/pull/7018)

### Sync behavior for replicated streams (2.15.0-preview.1)

(releases)

With `sync_interval: always`, replicated streams sync the Raft write-ahead log alone. Single-replica streams sync at the stream layer. [Change #8447](https://github.com/nats-io/nats-server/pull/8447)

### Filestore compaction sync

(2.14.6)

JetStream now honors `sync_interval: always` during inline filestore compaction. [Change #8475](https://github.com/nats-io/nats-server/pull/8475)

### Dynamic filestore reservations after restart

(2.14.6)

Dynamic filestore reservations now retain their reserved capacity across a restart even when actual disk usage is lower. [Change #8503](https://github.com/nats-io/nats-server/pull/8503)

### Filestore write errors

(2.14.0)

A filestore I/O error freezes the affected stream and surfaces as a `write error` in the health check. Another replica can take over for a replicated stream. Restart the affected server to recover.

### Raft elections after write errors

(2.12.12)

A JetStream Raft node stops voting and standing for election after a write error. [Change #8290](https://github.com/nats-io/nats-server/pull/8290)

### Raft snapshot validation at startup

(2.14.0-update-2)

A JetStream Raft node refuses to start if a required snapshot is missing or corrupt, or if the snapshot disagrees with the remaining on-disk log. [Changes #7566](https://github.com/nats-io/nats-server/pull/7566), [#7580](https://github.com/nats-io/nats-server/pull/7580), [#7620](https://github.com/nats-io/nats-server/pull/7620)

### Recovery with damaged filestore key files

(2.14.4)

During recovery, JetStream removes encrypted filestore blocks with unsynced or truncated key files and reports them as lost data. Recovery continues with the remaining blocks. [Change #8365](https://github.com/nats-io/nats-server/pull/8365)

### Replicated in-memory stream recovery

(2.12.0)

When restarts leave a single replica with the stream's data, bring every replica of that stream back online so it can recover. A quorum alone is insufficient in this case.

### Replicated streams recreated while a node is offline

(2.14.4)

When a returning node processes a snapshot, it treats a replicated stream that was deleted and recreated while it was offline as a new stream. The old Raft group no longer continues running on that node. [Change #8413](https://github.com/nats-io/nats-server/pull/8413)

### JetStream stream-create retries during recovery

(2.12.15)

JetStream now preserves existing stream data across idempotent create retries when a previously offline node catches up from a metadata snapshot. [Change #8449](https://github.com/nats-io/nats-server/pull/8449)

### Stream catch-up when limits are exceeded

(2.14.3)

JetStream no longer skips stream catch-up when limits are exceeded, keeping replicas from falling out of sync in that case. [Change #8265](https://github.com/nats-io/nats-server/pull/8265)

### Automatic consumer state repair

(2.14.0-update-2)

At startup, JetStream resets invalid or divergent consumer state to match the stream state. This can occur after an unclean shutdown. [Change #7692](https://github.com/nats-io/nats-server/pull/7692)

### Recover JetStream metadata quorum (2.15.0-preview.1)

(releases)

The `$JS.API.META.RESCUE` API temporarily lowers the metadata quorum requirement when permanent node loss leaves JetStream unable to reach quorum. [Change #8408](https://github.com/nats-io/nats-server/pull/8408)

### Stream backup and restore v2 (2.15.0-preview.1)

(releases)

Version 2 stream snapshots capture individual messages and include non-replicated consumers hosted on follower nodes, allowing a restore to recover those consumers. [Change #7882](https://github.com/nats-io/nats-server/pull/7882)

### Version 1 stream snapshot restore limits

(2026-10-nats-io-nats-server-release-notes)

Versions 2.14.9 and 2.15.2 enforce limits on subject length, subject count, and block count when restoring v1 stream snapshots. [2.14.9 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.9), [2.15.2 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.2)

### Clustered restore completion

(2026-10-nats-io-nats-server-release-notes)

A clustered stream restore waits for the preferred node to become stream leader before returning the create response. [Change #8690](https://github.com/nats-io/nats-server/pull/8690)

### Stalled stream restore advisories

(2026-11-nats-io-nats-server-release-notes)

A stalled stream restore reports failure through the restore completion advisory. [Change #8691](https://github.com/nats-io/nats-server/pull/8691)

### Deduplication after a v2 snapshot restore

(2026-11-nats-io-nats-server-release-notes)

In 2.15.3, a v2 snapshot restore re-enables duplicate detection and `Nats-Expected-Last-Msg-Id` checks as part of the restore. When JetStream rebuilds deduplication state, it skips deleted messages and expires restored IDs at the end of their original duplicate window. [Restore change](https://github.com/nats-io/nats-server/pull/8871), [deduplication change](https://github.com/nats-io/nats-server/pull/8874)

## Upgrade, downgrade, and maintenance constraints

### Downgrading stream state to 2.10

(2.11.0)

The first 2.10 restart after a downgrade rescans stream message blocks to rebuild on-disk stream state. Allow extra startup time for the rebuild.

### Downgrade floor and stream-state rebuild

(2.12.0)

Downgrade only to 2.11.9 or later in the 2.11 line so assets that use 2.12-only features go offline safely. The first startup on 2.11 rescans stream message blocks to rebuild on-disk state, so allow extra time for the server to report healthy.

### JetStream compatibility between 2.14 and 2.15

(2026-09-nats-io-nats-server-release-notes)

Version 2.14.7 supports the desired-state metadata introduced in 2.15, allowing safe upgrades and downgrades between the two releases. Version 2.15.0 includes the 2.14.7 fixes. [2.14.7 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.7), [2.15.0 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.0)

### Maintenance window and 2.11 end of life

(2.11.0-update-2)

Patch releases cover the latest minor line and the preceding released minor line. The final release in the 2.11 line was `v2.11.17` on 2026-04-27.

### Skipped minor release

(2.12.0-update-2)

The next released minor after 2.12 is 2.14. Both lines receive patches during the 2.14 maintenance window. [Supported versions](https://docs.nats.io/release-notes/whats_new/whats_new_2.12.0#supported-versions)
