# Upgrades and Operations

## Upgrade sequencing and API migrations

### Consecutive minor upgrades

*Sources: 1.15.0; 1.18.0; upgrade-guide.*

Upgrade through consecutive minor releases, for example 1.13 → 1.14 → 1.15.
For a self-hosted upgrade, use the latest patch of each intermediate minor version.
Nodes can run adjacent minor versions in the same cluster: finish each minor
upgrade on every node before starting the next one. Single-node deployments also
need every intermediate minor release so all data migrations run.
For a managed cluster, select 1.18 under **Cluster Details** to apply the
intermediate upgrades automatically.

### Replication requirements for rolling upgrades

*Source: upgrade-guide.*

For a zero-downtime upgrade, every collection must have a replication factor of at least 2 and nodes must restart one at a time. Plan for a short outage on a single-node deployment or if any collection has a replication factor of 1.

### Client SDK upgrade order

*Source: upgrade-guide.*

Upgrade client SDKs before the server cluster and verify compatibility with the target server version. The SDKs are tested for backward compatibility with the latest three server minor versions.

### Helm rolling upgrade

*Source: upgrade-guide.*

Upgrading the Helm release triggers a rolling update of the StatefulSet. Set `chart_version` to the target chart version and `namespace` to the release namespace.

```bash
helm upgrade qdrant qdrant/qdrant --version "$chart_version" -n "$namespace"
```

### RocksDB migration and removal

*Source: 1.18.0-update-2.*

Version 1.18.0 removes RocksDB support. Complete any migration off RocksDB before upgrading to this release.

*Source: 1.16.3.*

Development builds retain RocksDB support until 1.18.0.

*Source: 1.17.0-update-2.*

RocksDB removal is planned during the 1.17.x series. Upgrade from 1.15.x through 1.16.x before moving to 1.17.x to avoid unsupported storage errors.

### Gridstore default for new deployments

*Source: 1.15.0.*

New deployments use Gridstore as the default embedded key-value store.

### Legacy shard-key format

*Source: 1.17.0-update-2.*

Version 1.17.0 disables the shard-key format deprecated in 1.15.0. Check for use of that format before upgrading.

### gRPC vector responses

*Source: 1.17.0-update-2.*

The gRPC response format for vector fields changes in 1.17.0. Upgrade official client libraries and check any code that reads deprecated response fields directly.

### Deprecated search methods and endpoint schemas

*Source: 1.17.0-update-2.*

Replace calls to deprecated search methods before moving to 1.18.x, which removes those methods from the server for all client versions.

*Source: 1.19.0-update-2.*

The legacy search endpoints are removed from the REST OpenAPI schema and marked deprecated in gRPC.

### Loading collection configs after a downgrade from 1.21

*Source: 2026-11-qdrant-qdrant-release-notes.*

Version 1.20.2 accepts collection configurations that omit `ef_construct`, including when downgrading from 1.21. [Downgrade compatibility](https://github.com/qdrant/qdrant/pull/11555)

## Startup, memory placement, and optimizers

### Startup load concurrency

*Source: 1.17.0-update-2.*

Configure how many collections, shards, and segments load concurrently during startup.

### Low-memory startup mode

*Source: 1.18.0-update-2.*

Low-memory mode forces storage components to open on disk, reducing the risk of running out of memory while loading collections.

### Startup temporary file cleanup

*Source: github-releases.*

Version 1.18.0 clears temporary directories before loading collections, freeing disk space ahead of startup recovery.

### Per-component memory settings

*Source: 1.19.0-update-2.*

Set each collection component's `memory` to `"cold"`, `"cached"`, or `"pinned"` to control its memory use independently. For example, set `{"memory": "pinned"}` on a component that should stay resident. [Memory tiers](https://qdrant.tech/documentation/ops-configuration/memory-tiers/)

### ID tracker memory placement

*Source: 2026-10-qdrant-qdrant-release-notes.*

The ID tracker has its own configurable memory placement in 1.20.0. [ID tracker memory tiers](https://qdrant.tech/documentation/ops-configuration/memory-tiers/#id-tracker)

### Collection memory monitoring

*Source: 1.18.0.*

Open the **Memory** tab on the collection detail page or use the collection memory API. Both report disk, RAM, and OS page cache usage for vectors, payloads, and indexes, summed across the cluster.

### TurboQuant heap memory reporting

*Source: 1.18.1.*

Heap memory reports now account for TurboQuant usage that earlier releases undercounted.

### Optimizer error recovery

*Source: 1.18.0-update-2.*

A collection update that recreates the optimizers clears their recorded errors, allowing optimization to recover without a server restart.

### Optimizer restart on vector schema conflicts

*Source: 1.18.1.*

The optimizer now restarts automatically when it encounters a conflicting vector schema.

### Cancelled segment optimizations

*Source: 1.18.2.*

Cancelling a segment optimization cleans up its unfinished output. On restart, the server skips unfinished optimization output.

### Rerunning collection optimizers

*Source: 2026-11-qdrant-qdrant-release-notes.*

In 1.20.1, reapplying a collection's existing optimizer configuration triggers the optimizers. [Optimizer configuration updates](https://github.com/qdrant/qdrant/pull/11453)

### Optimizer thread overrides

*Source: 2026-11-qdrant-qdrant-release-notes.*

In 1.20.1, `optimizers_overwrite.max_optimization_threads` takes effect even when the collection sets `max_optimization_threads` to `0`. [Optimizer thread configuration](https://github.com/qdrant/qdrant/pull/10014)

## Telemetry, metrics, and logs

### Cluster-wide telemetry

*Source: 1.17.0.*

Call `/cluster/telemetry` to see telemetry for all peers, including cluster operations such as leader elections, resharding, and shard transfers.

### Segment optimization monitoring

*Source: 1.17.0.*

Call `/collections/{collection_name}/optimizations` for current status and details of ongoing and past segment optimizations across the cluster. In the Web UI, open the collection's Optimizations tab to see the timeline and inspect individual tasks and their durations.

### Telemetry timeout

*Source: 1.16.3.*

Telemetry honors its timeout when fetching shard statistics.

### Optimization errors in telemetry

*Source: 1.16.3.*

Telemetry now reports optimization errors correctly when an optimizer panics.

### Dedicated metrics port

*Source: 1.17.0-update-2.*

Serve `/metrics` on a dedicated HTTP port so internal monitoring can scrape a separate listener.

### Per-collection API metrics

*Source: 1.17.1.*

The 1.17.1 build includes preview support for Prometheus metrics broken down by collection.

*Source: 1.18.0.*

Scrape `/metrics?per_collection=true` to add the `collection` label to `rest_responses_*` and `grpc_responses_*` metrics for request counts, failure counts, and response durations.

### Indexed-only exclusion metric at zero

*Source: 1.16.2.*

The server now exports `collection_indexed_only_excluded_points` even when the count is zero, so monitoring can distinguish a zero count from a missing series.

### Vector count metric with no vectors

*Source: 1.16.2.*

`collections_vector_total` now reports positive zero when there are no vectors. Exact-text metric checks may need to account for the change from `-0.0`.

### Snapshot metrics at zero

*Source: 1.16.3.*

The server now emits `snapshot_creation_running`, `snapshot_recovery_running`, and `snapshot_created_total` when their values are zero, so monitoring can distinguish zero from a missing series.

### CPU core usage metric

*Source: 1.19.1.*

Scrape `cpu_cores_used` from `/metrics` to monitor CPU usage in cores.

### gRPC response timing

*Source: 1.19.0-update-2.*

gRPC responses can now include request timing.

### Effective resources in telemetry

*Source: 1.19.0-update-2.*

Telemetry reports effective CPU, RAM, and disk resources, accounting for cgroup limits where applicable.

### Log time zone

*Source: 2026-10-qdrant-qdrant-release-notes.*

Set the `TZ` environment variable to control the time zone used for log timestamps. The default is UTC. [Log timestamps](https://github.com/qdrant/qdrant/pull/11118)

### Slow operations during shard WAL recovery

*Source: 1.18.2.*

Shard write-ahead log (WAL) recovery now logs slow operations so operators can diagnose recovery delays.

### Snapshot download logs

*Source: 1.16.3.*

Snapshot download logs now include the elapsed time and download speed.

### Shard transfer monitoring

*Source: 2026-10-qdrant-qdrant-release-notes.*

In 1.19.2, use the `collection_shard_transfer_failed` metric to track transfer failures. The snapshot transfer comment reports bytes transferred and the transfer rate. [Failure metric](https://github.com/qdrant/qdrant/pull/7714) · [Transfer comment](https://github.com/qdrant/qdrant/pull/10813)

## Read routing and cluster lifecycle

### Delayed read fan-outs

*Source: 1.17.0.*

Configure a latency threshold after which a slow read is also sent to another replica of the same shard. The first available response is used.

### Deterministic read routing

*Source: 1.19.0-update-2.*

Send the same routing token on related read requests to get deterministic replica routing. [Read affinity](https://qdrant.tech/documentation/scaling/consistency-guarantees/#read-affinity)

### Standalone cluster endpoints

*Source: 1.19.0-update-2.*

Cluster endpoints return HTTP `405 Method Not Allowed` when the server runs in standalone mode.

### Consensus recovery

*Source: 1.19.0-update-2.*

The server automatically restarts the consensus thread after a failure.

### Readiness after peer bootstrap or reinitialization

*Source: 1.19.0-update-2.*

On a freshly bootstrapped peer, `/readyz` avoids reporting success prematurely. On a reinitialized peer, it no longer waits for consensus from another cluster.

### Peer bootstrap with a reused URI

*Source: 1.17.1.*

An empty peer can bootstrap using a URI that is already in use.

### Reinitializing a removed peer

*Source: github-releases.*

In 1.19.0, `--reinit` works on a peer that was previously removed from its cluster. On the first peer it also resets the recorded first voter, clears joint consensus state, and prunes the peer address book.

### Aliases when expanding a single-node deployment

*Source: 2026-11-qdrant-qdrant-release-notes.*

Starting in 1.20.1, peers joining the cluster can resolve collection aliases created while the deployment ran in single-node mode. [Alias resolution](https://github.com/qdrant/qdrant/pull/11031)

### Joining a cluster after a leader election

*Source: 2026-11-qdrant-qdrant-release-notes.*

Starting in 1.20.2, a new peer can join a cluster immediately after a leader election. [Peer joins after elections](https://github.com/qdrant/qdrant/pull/11408)

### Internal gRPC listener

*Source: 2026-10-qdrant-qdrant-release-notes.*

Starting in 1.19.2, bind internal gRPC to a dedicated network interface when peer traffic uses a separate network. [Internal gRPC bind address](https://github.com/qdrant/qdrant/pull/10853)

### Crash recovery for replica and transfer operations

*Source: 1.19.1.*

Replica-state changes and shard-transfer restarts now preserve consensus consistency across a crash.

## Snapshot creation and recovery

### Object storage for collection snapshots

*Source: 2026-10-qdrant-qdrant-release-notes.*

In 1.19.2, collection snapshots can use Google Cloud Storage or Azure Blob Storage. Configure an object key prefix to group snapshots within a bucket or container. [Storage backends](https://github.com/qdrant/qdrant/pull/10714) · [Object prefix](https://github.com/qdrant/qdrant/pull/10715)

### Object storage snapshot timeouts and retries

*Source: 2026-10-qdrant-qdrant-release-notes.*

Set `timeout_sec`, `connect_timeout_sec`, `max_retries`, and `retry_timeout_sec` in the S3, GCS, or Azure snapshot storage configuration. [Snapshot storage configuration](https://github.com/qdrant/qdrant/pull/11289)

### Snapshot names

*Source: 2026-10-qdrant-qdrant-release-notes.*

Snapshot creation uses unique names and preserves existing stored snapshots. [Unique snapshot names](https://github.com/qdrant/qdrant/pull/11206)

### Snapshot restore disk usage

*Source: github-releases.*

Version 1.17.0 restores snapshots directly into the destination filesystem, reducing the temporary disk space needed during recovery.

### Local snapshot recovery paths

*Source: 1.17.1.*

Place local snapshot files in the server's snapshot directory before recovering from them. Recovery from a local file is restricted to that directory.

### Windows snapshot mapping paths

*Source: github-releases.*

Starting in 1.19.0, Windows snapshot mappings accept paths with drive letters, such as `C:\backups\collection.snapshot`.

### Cluster snapshot restores

*Source: 1.17.1.*

Restoring a cluster snapshot now avoids creating the extra replicas that previously appeared in the `Partial` state.

### Streamable segment snapshot layout

*Source: 1.19.0-update-2.*

Snapshot recovery accepts streamable segments without a nested `files/` directory.

### Concurrent shard snapshot recovery

*Source: 1.19.0-update-2.*

Snapshot recoveries targeting the same shard run one at a time.

### Snapshot length validation

*Source: 1.18.2.*

The server rejects snapshot data with invalid lengths when reading a snapshot.

### Snapshot download timeout

*Source: 1.17.0-update-2.*

A snapshot download aborts if its connection stalls for more than one minute.

### Shard snapshot streaming timeout

*Source: 1.18.2.*

The shard snapshot streaming endpoint now closes connections that stop reading the response.

## Shard transfers and replica recovery

### Write-ahead log growth during replica outages

*Source: 1.17.0.*

When a shard detects that a remote replica is unavailable, it increases its write-ahead log size to retain more updates for recovery.

### WAL delta transfers after aborted full transfers

*Source: 1.16.3.*

A write-ahead log (WAL) delta transfer can safely follow an aborted full shard transfer. This sequence could previously corrupt the target replica.

### Truncated recovery points in WAL delta transfers

*Source: 1.17.1.*

WAL delta transfers now reject truncated recovery points before pruning the matching log entries.

### Snapshot fallback for shard recovery

*Source: 1.18.0-update-2.*

When a write-ahead log (WAL) delta transfer cannot be resolved, shard recovery falls back to a snapshot transfer.

### Shard transfer fallback

*Source: 1.18.1.*

When a shard transfer needs a fallback, the server uses the cluster's configured default transfer method.

### Disk space during snapshot transfers

*Source: 1.18.0-update-2.*

At the start of a snapshot transfer, the receiving replica clears its existing data for that shard to free disk space.

### Shard transfers during shard removal

*Source: 1.16.3.*

An in-progress shard transfer now continues when an unrelated shard is dropped.

### Snapshot transfers for collection names with special characters

*Source: 1.16.3.*

Snapshot transfers now handle special characters in collection names that could previously cause transfers to fail.

### Snapshot transfer progress

*Source: 1.18.2.*

A new snapshot transfer reports its own progress from the start.

### Raw shard transfer defaults

*Source: 2026-10-qdrant-qdrant-release-notes.*

Version 1.20.0 enables both `transfer_raw_points` and `transfer_raw_payloads` by default. [Raw shard transfers](https://github.com/qdrant/qdrant/pull/11253)

## Storage durability and platform support

### Write-ahead log recovery on restart

*Source: 1.16.2.*

This release fixes a write-ahead log bug that could break consensus or corrupt data on restart.

### Write-ahead log errors during shard loading

*Source: 1.17.1.*

Shard loading now returns write-ahead log (WAL) errors to the caller. This release also fixes a WAL read regression introduced in 1.17.0 and a panic during WAL replay.

### Flushes on transient disk I/O errors

*Source: 1.16.3.*

Flushes now preserve changes when a transient disk I/O error occurs. Previously, a flush could lose changes and corrupt data.

### Gridstore flush durability

*Source: 1.16.3.*

Gridstore flushes preserve data during rapid alternating inserts and deletes, and when storage is cleared concurrently with a flush.

### Gridstore recovery after an unsafe shutdown

*Source: 1.19.1.*

Gridstore now recovers from the new-page failure that can follow an unsafe shutdown, including failures that occurred before upgrading.

### Memory-mapped read errors

*Source: 1.19.1.*

Requests that encounter memory-mapped read errors now return the error to the caller.

### Windows Docker and WSL storage bind mounts

*Source: 1.16.2.*

This release fixes storage corruption with bind-mounted storage in Docker/WSL on Windows.

### Windows ARM64 builds

*Source: 1.16.3.*

This release fixes compilation on Windows ARM64.

### WAL locking on Android

*Source: 1.18.2.*

This release fixes a write-ahead log locking error on Android.

### ARM64 page sizes

*Source: 1.19.0-update-2.*

ARM64 deployments support systems with memory pages larger than 4 KB.

### Building on targets without jemalloc

*Source: 2026-11-qdrant-qdrant-release-notes.*

Version 1.20.1 restores build support for targets without jemalloc, including FreeBSD on PowerPC. [Platform build support](https://github.com/qdrant/qdrant/pull/11340)

### High-contrast theme

*Source: github-releases.*

The Web UI bundled with 1.18.0 includes a high-contrast theme.

## Edge runtime and local durability

### Local shard snapshots in Edge

*Source: 1.17.0-update-2.*

The in-process Edge runtime shares the server's points API and storage format. It can read shard snapshots created by the server for local use.

### Edge 0.6.0 packages

*Source: 1.17.1.*

Install Edge 0.6.0 from the `qdrant-edge` crate on crates.io or the `qdrant-edge-py` package on PyPI.

### Edge shard durability

*Source: 2026-10-qdrant-qdrant-release-notes.*

Use `EdgeConfig::wal_enabled(false)` to disable write-ahead logging for an Edge shard. In this mode, updates become durable after `flush()`. With logging enabled, loading an Edge shard replays unacknowledged WAL operations. [WAL-less mode](https://github.com/qdrant/qdrant/pull/11085) · [WAL replay](https://github.com/qdrant/qdrant/pull/11084)
