# Deployment, Upgrades, and Operations

## Upgrade compatibility and removed interfaces

### Consecutive minor upgrades

Upgrade through consecutive minor releases, for example 1.13 → 1.14 → 1.15 (1.15.0). For a self-hosted upgrade, use the latest patch of each intermediate minor version. For a managed cluster, select 1.18 under **Cluster Details** to apply the intermediate upgrades automatically (1.18.0).

(upgrade-guide) Nodes can run adjacent minor versions in the same cluster, so finish each minor upgrade on every node before starting the next one. Single-node deployments also need every intermediate minor release so all data migrations run.

### Replication requirements for rolling upgrades

(upgrade-guide) For a zero-downtime upgrade, every collection must have a replication factor of at least 2 and nodes must restart one at a time. Plan for a short outage on a single-node deployment or if any collection has a replication factor of 1.

### Client SDK upgrade order

(upgrade-guide) Upgrade client SDKs before the server cluster and verify compatibility with the target server version. The SDKs are tested for backward compatibility with the latest three server minor versions.

### Helm rolling upgrade

(upgrade-guide) Upgrading the Helm release triggers a rolling update of the StatefulSet. Set `chart_version` to the target chart version and `namespace` to the release namespace.

```bash
helm upgrade qdrant qdrant/qdrant --version "$chart_version" -n "$namespace"
```

### Legacy shard-key format

(1.17.0-update-2) Version 1.17.0 disables the shard-key format deprecated in 1.15.0. Check for use of that format before upgrading.

### gRPC vector responses

(1.17.0-update-2) The gRPC response format for vector fields changes in 1.17.0. Upgrade official client libraries and check any code that reads deprecated response fields directly.

### Deprecated search methods and endpoint schemas

(1.17.0-update-2) Replace calls to deprecated search methods before moving to 1.18.x, which removes those methods from the server for all client versions.

(1.19.0-update-2) The legacy search endpoints are removed from the REST OpenAPI schema and marked deprecated in gRPC.

### RocksDB migration and removal

(1.18.0-update-2) Version 1.18.0 removes RocksDB support. Complete any migration off RocksDB before upgrading to this release.

(1.17.0-update-2) RocksDB removal is planned during the 1.17.x series. Upgrade from 1.15.x through 1.16.x before moving to 1.17.x to avoid unsupported storage errors.

(1.16.3) Development builds retain RocksDB support until 1.18.0.

### Optional `on_disk_payload`

(1.19.0-update-2) The REST schema now makes the deprecated `on_disk_payload` field optional.

### Loading collection configs after a downgrade from 1.21

(2026-11-qdrant-qdrant-release-notes) Version 1.20.2 accepts collection configurations that omit `ef_construct`, including when downgrading from 1.21. [Downgrade compatibility](https://github.com/qdrant/qdrant/pull/11555)

## Startup, cluster membership, and read routing

### Startup load concurrency

(1.17.0-update-2) Configure how many collections, shards, and segments load concurrently during startup.

### Low-memory startup mode

(1.18.0-update-2) Low-memory mode forces storage components to open on disk, reducing the risk of running out of memory while loading collections.

### Startup temporary file cleanup

(github-releases) Version 1.18.0 clears temporary directories before loading collections, freeing disk space ahead of startup recovery.

### Delayed read fan-outs

(1.17.0) Configure a latency threshold after which a slow read is also sent to another replica of the same shard. The first available response is used.

### Deterministic read routing

(1.19.0-update-2) Send the same routing token on related read requests to get deterministic replica routing. [Read affinity](https://qdrant.tech/documentation/scaling/consistency-guarantees/#read-affinity)

### Standalone cluster endpoints

(1.19.0-update-2) Cluster endpoints return HTTP `405 Method Not Allowed` when the server runs in standalone mode.

### Readiness after peer bootstrap or reinitialization

(1.19.0-update-2) On a freshly bootstrapped peer, `/readyz` avoids reporting success prematurely. On a reinitialized peer, it no longer waits for consensus from another cluster.

### Peer bootstrap with a reused URI

(1.17.1) An empty peer can bootstrap using a URI that is already in use.

### Reinitializing a removed peer

(github-releases) In 1.19.0, `--reinit` works on a peer that was previously removed from its cluster. On the first peer it also resets the recorded first voter, clears joint consensus state, and prunes the peer address book.

### Joining a cluster after a leader election

(2026-11-qdrant-qdrant-release-notes) Starting in 1.20.2, a new peer can join a cluster immediately after a leader election. [Peer joins after elections](https://github.com/qdrant/qdrant/pull/11408)

### Consensus recovery

(1.19.0-update-2) The server automatically restarts the consensus thread after a failure.

### Crash recovery for replica and transfer operations

(1.19.1) Replica-state changes and shard-transfer restarts now preserve consensus consistency across a crash.

## Credentials, internal networking, and request access

### API key rotation

(1.17.0-update-2) Configure a secondary API key so the old and new keys can overlap while clients switch keys in a distributed deployment.

### Internal gRPC listener

(2026-10-qdrant-qdrant-release-notes) Starting in 1.19.2, bind internal gRPC to a dedicated network interface when peer traffic uses a separate network. [Internal gRPC bind address](https://github.com/qdrant/qdrant/pull/10853)

### Internal gRPC authentication

(1.18.0-update-2) When API key or JWT authentication is configured, internal gRPC endpoints also require valid credentials.

(2026-10-qdrant-qdrant-release-notes) In 1.19.2, authenticated internal gRPC calls require a read-write API key and support `alt_api_key` for rotation. In 1.20.0, `service.enforce_internal_auth` defaults to `true` when an API key is configured. A distributed deployment logs a startup warning if it has an API key and enforcement is disabled. [Key permissions](https://github.com/qdrant/qdrant/pull/10758) · [Key rotation](https://github.com/qdrant/qdrant/pull/10855) · [Default enforcement](https://github.com/qdrant/qdrant/pull/10854) · [Startup warning](https://github.com/qdrant/qdrant/pull/10718)

### CA certificates for internal requests

(1.17.0-update-2) Internal requests now use the configured CA certificates for TLS verification.

### Inference credentials in request headers

(1.17.0) Pass external inference provider API keys in the request header when making inference requests.

### REST authentication allowlist

(1.18.2) The server now resolves the REST route before applying the authentication allowlist.

### User-Agent on outbound HTTP requests

(1.16.2) The server now sends a `User-Agent` header on outbound HTTP requests.

## Snapshot storage and recovery

### Object storage for collection snapshots

(2026-10-qdrant-qdrant-release-notes) In 1.19.2, collection snapshots can use Google Cloud Storage or Azure Blob Storage. Configure an object key prefix to group snapshots within a bucket or container. [Storage backends](https://github.com/qdrant/qdrant/pull/10714) · [Object prefix](https://github.com/qdrant/qdrant/pull/10715)

### Object storage snapshot timeouts and retries

(2026-10-qdrant-qdrant-release-notes) Set `timeout_sec`, `connect_timeout_sec`, `max_retries`, and `retry_timeout_sec` in the S3, GCS, or Azure snapshot storage configuration. [Snapshot storage configuration](https://github.com/qdrant/qdrant/pull/11289)

### Snapshot names

(2026-10-qdrant-qdrant-release-notes) Snapshot creation uses unique names and preserves existing stored snapshots. [Unique snapshot names](https://github.com/qdrant/qdrant/pull/11206)

### Snapshot restore disk usage

(github-releases) Version 1.17.0 restores snapshots directly into the destination filesystem, reducing the temporary disk space needed during recovery.

### Local snapshot recovery paths

(1.17.1) Place local snapshot files in the server's snapshot directory before recovering from them. Recovery from a local file is restricted to that directory.

### Snapshot restores from URLs

(1.18.0-update-2) A server configuration option can disable snapshot restores from URLs.

### Snapshot upload authorization

(1.18.1) The server now authorizes snapshot upload requests before accepting the file.

### Snapshot length validation

(1.18.2) The server rejects snapshot data with invalid lengths when reading a snapshot.

### Streamable segment snapshot layout

(1.19.0-update-2) Snapshot recovery accepts streamable segments without a nested `files/` directory.

### Concurrent shard snapshot recovery

(1.19.0-update-2) Snapshot recoveries targeting the same shard run one at a time.

### Cluster snapshot restores

(1.17.1) Restoring a cluster snapshot now avoids creating the extra replicas that previously appeared in the `Partial` state.

### Windows snapshot mapping paths

(github-releases) Starting in 1.19.0, Windows snapshot mappings accept paths with drive letters, such as `C:\backups\collection.snapshot`.

## Shard transfers and snapshot connections

### Raw shard transfer defaults

(2026-10-qdrant-qdrant-release-notes) Version 1.20.0 enables both `transfer_raw_points` and `transfer_raw_payloads` by default. [Raw shard transfers](https://github.com/qdrant/qdrant/pull/11253)

### Snapshot fallback for shard recovery

(1.18.0-update-2) When a write-ahead log (WAL) delta transfer cannot be resolved, shard recovery falls back to a snapshot transfer.

### Shard transfer fallback

(1.18.1) When a shard transfer needs a fallback, the server uses the cluster's configured default transfer method.

### Disk space during snapshot transfers

(1.18.0-update-2) At the start of a snapshot transfer, the receiving replica clears its existing data for that shard to free disk space.

### Snapshot download timeout

(1.17.0-update-2) A snapshot download aborts if its connection stalls for more than one minute.

### Shard snapshot streaming timeout

(1.18.2) The shard snapshot streaming endpoint now closes connections that stop reading the response.

### WAL delta transfers after aborted full transfers

(1.16.3) A write-ahead log (WAL) delta transfer can safely follow an aborted full shard transfer. This sequence could previously corrupt the target replica.

### Shard transfers during shard removal

(1.16.3) An in-progress shard transfer now continues when an unrelated shard is dropped.

### Snapshot transfers for collection names with special characters

(1.16.3) Snapshot transfers now handle special characters in collection names that could previously cause transfers to fail.

### Truncated recovery points in WAL delta transfers

(1.17.1) WAL delta transfers now reject truncated recovery points before pruning the matching log entries.

## Write-ahead log recovery

### Write-ahead log recovery on restart

(1.16.2) This release fixes a write-ahead log bug that could break consensus or corrupt data on restart.

### Write-ahead log errors during shard loading

(1.17.1) Shard loading now returns write-ahead log (WAL) errors to the caller. This release also fixes a WAL read regression introduced in 1.17.0 and a panic during WAL replay.

### Write-ahead log growth during replica outages

(1.17.0) When a shard detects that a remote replica is unavailable, it increases its write-ahead log size to retain more updates for recovery.

## Edge runtime and durability

### Local shard snapshots in Edge

(1.17.0-update-2) The in-process Edge runtime shares the server's points API and storage format. It can read shard snapshots created by the server for local use.

### Edge 0.6.0 packages

(1.17.1) Install Edge 0.6.0 from the `qdrant-edge` crate on crates.io or the `qdrant-edge-py` package on PyPI.

### Edge shard durability

(2026-10-qdrant-qdrant-release-notes) Use `EdgeConfig::wal_enabled(false)` to disable write-ahead logging for an Edge shard. In this mode, updates become durable after `flush()`. With logging enabled, loading an Edge shard replays unacknowledged WAL operations. [WAL-less mode](https://github.com/qdrant/qdrant/pull/11085) · [WAL replay](https://github.com/qdrant/qdrant/pull/11084)

## Platform support

### Windows Docker and WSL storage bind mounts

(1.16.2) This release fixes storage corruption with bind-mounted storage in Docker/WSL on Windows.

### Windows ARM64 builds

(1.16.3) This release fixes compilation on Windows ARM64.

### WAL locking on Android

(1.18.2) This release fixes a write-ahead log locking error on Android.

### ARM64 page sizes

(1.19.0-update-2) ARM64 deployments support systems with memory pages larger than 4 KB.

### Building on targets without jemalloc

(2026-11-qdrant-qdrant-release-notes) Version 1.20.1 restores build support for targets without jemalloc, including FreeBSD on PowerPC. [Platform build support](https://github.com/qdrant/qdrant/pull/11340)
