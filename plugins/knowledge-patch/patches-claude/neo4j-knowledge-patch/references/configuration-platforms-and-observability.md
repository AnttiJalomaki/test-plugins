# Configuration, Platforms, APIs, and Observability

## Configuration migration and defaults

### Removed server settings

Update existing configuration before starting 2025.01.

- Replace `db.logs.query.annotation_data_as_json_enabled` with `db.logs.query.annotation_data_format`, `dbms.cluster.catchup.client_inactivity_timeout` with `dbms.cluster.network.client_inactivity_timeout`, and `server.max_databases` with `dbms.max_databases`.
- Remove `initial.dbms.database_allocator`, `db.tx_state.memory_allocation`, and the `server.memory.off_heap.block_cache_size`, `server.memory.off_heap.max_cacheable_block_size`, and `server.memory.off_heap.transaction_max_size` settings.

### Configuration defaults

New installations and upgrades that replace existing config files pick up these 2025.01 defaults.

- `db.logs.query.annotation_data_format` changes from `CYPHER` to `JSON`.
- `dbms.databases.seed_from_uri_providers` defaults to `CloudSeedProvider` alone, dropping `S3SeedProvider` from the default list.
- `server.metrics.csv.rotation.compression` changes from `NONE` to `ZIP`.
- `server.panic.shutdown_on_panic` changes from `false` to `true`.

### Per-database query cache size

The `server.db.query_cache_size` setting is deprecated as of 5.7. Use `server.memory.query_cache.per_db_cache_num_entries` in its place to set the number of cached query entries per database.

### Routing load-balancing configuration

The Enterprise setting `dbms.routing.load_balancing.plugin=server_policies` is deprecated as of 2025.05.

### Asynchronous page-cache I/O (2026.04.0)

On Linux, this release adds early support for `io_uring` in the background page evictor and checkpointer. Enable it with `server.memory.pagecache.async=true`.

### Deprecated Raft cache settings (2026.07.0)

The settings `<prefix>.cluster.raft.in_flight_cache.max_elements` and `<prefix>.cluster.raft.in_flight_cache.max_bytes` are deprecated.

## Platforms and service management

### Operating system support

2025.01 drops support for macOS 11 and 12, Amazon Linux 2022 AMI, Ubuntu Server 16.04, 18.04, and 20.04, and Windows Server 2016 and 2019.

### Deprecated platforms and the LTS cutoff (2026.05.0)

Ubuntu Server 22.04, macOS 15 (Sequoia), CentOS Stream 9, and Windows Server 2022 are deprecated in 2026.05.0. They remain supported through the 2026 LTS; support will be removed in a future release. The same cutoff applies to CentOS Stream 8.x, Red Hat Enterprise Linux 8.x, Debian 11.x, macOS 13 Ventura, and macOS 14 Sonoma.

### Docker base images

Starting in 2026.05, deployments based on `debian:bullseye-slim` or `redhat/ubi9-minimal:latest` are unsupported.

### SysV init scripts

The Linux distribution's SysV scripts under `/etc/rc.d/init.d/` or `/etc/init.d/` are deprecated as of 2026.01. Use the distribution's `systemd` service management.

## HTTP APIs and application errors

### Transactional HTTP API

The HTTP Query API replaces the deprecated transactional HTTP API and is enabled by default from 5.26. To enable it on an earlier version that supports it, add `QUERY_API_ENDPOINTS` to the list in `server.http_enabled_modules`.

### Query API transaction ID length (2026.04.0)

The HTTP Query API now returns six-character transaction IDs in place of four-character IDs. Update clients that validate or store IDs at a fixed width.

### Programmatic error handling

Since 2025.04, branch on GQLSTATUS error codes in application code. Parsing human-readable error messages is deprecated.

## Debug and query logging

### Log4j configuration paths

Relative paths in `server.logs.config` and `server.logs.user.config` are now resolved from `server.directories.configuration`. The shipped defaults are `server-logs.xml` and `user-logs.xml`, so remove the `conf/` prefix from custom values that pointed into the configuration directory from the installation root.

### JSON debug logging

`debug.log` defaults to JSON in 2025.01. Add a separate appender if you need another format while keeping the default appender for support.

### Upcoming query log default (2026.05.0)

New installations will default to JSON query logs starting with the release after the next LTS. Upgrades that keep their existing `server-logs.xml` retain their configured format, and PLAIN remains supported.

### JSON query-log error field

Read `errorInfo` in JSON query-log consumers. The `failureReason` field is deprecated as of 2025.05.

## Monitoring metrics and status

### Metrics migrations

Update dashboards and alerts for `<prefix>.causal_clustering.core.*` to use the Raft metrics, and update consumers of the `pull_updates`, `pull_update_highest_tx_id_requested`, and `pull_update_highest_tx_id_received` metrics under `<prefix>.causal_clustering.read_replica.*` to use the store-copy metrics. Rename `<prefix>.store.size.total` to `<prefix>.store.size.full`. [Raft metrics](https://neo4j.com/docs/operations-manual/5/monitoring/metrics/reference/#raft-metrics) · [Store-copy metrics](https://neo4j.com/docs/operations-manual/5/monitoring/metrics/reference/#store-copy-metrics)

### Discovery v1 metrics removal

Drop the old v1 series under `<prefix>.cluster.discovery.` from monitoring rules. The removed suffixes are `replicated_data`, `cluster.members`, `cluster.unreachable`, `cluster.converged`, `restart.success_count`, and `restart.failed_count`.

### Internal and discovery metrics filters (2025.06)

The default metrics filter drops `cluster.internal.*` in 2025.06. Include that pattern explicitly if you collect those metrics.

To restore specific discovery metrics omitted from the 2025.06 Enterprise default, add the names you collect to your existing `server.metrics.filter` entries.

```text
cluster.internal.discovery.memberset.left
cluster.internal.discovery.crdt.gossip_id_data.size
cluster.internal.discovery.crdt.server_data.size
cluster.internal.discovery.crdt.database_data.size
cluster.internal.discovery.crdt.leader_data.size
cluster.internal.discovery.crdt.total_merge_operations
cluster.internal.discovery.crdt.total_update_operations
cluster.internal.discovery.gossip.incoming_queue_size
cluster.internal.discovery.gossip.total_received_data
cluster.internal.discovery.gossip.total_sent_data
cluster.internal.discovery.gossip.uncontactable_members_exist
```

### Graph-size metrics and the default filter

For approximate graph size, move dashboards to `<prefix>.neo4j.count.node` and `<prefix>.neo4j.count.relationship`. The `<prefix>.ids_in_use.*` metrics for nodes, relationships, properties, and relationship types are deprecated as of 5.15.

In 2025.03 Enterprise Edition, the default `server.metrics.filter` includes the `neo4j.count` metrics class in place of `ids_in_use`.

### Raft status endpoint

The status endpoint's `raftCommandsPerSecond` field is deprecated as of 5.4. Compare `<prefix>.cluster.raft.commit_index` across cluster members to detect divergence.

### Raft metrics retirement

The `<prefix>.cluster.raft.in_flight_cache.max_bytes` and `<prefix>.cluster.raft.in_flight_cache.max_elements` metrics are scheduled for removal after the next LTS. The `<prefix>.cluster.raft.tx_retries` metric is deprecated as of 2025.02 and will be removed in a future release.

## Cypher Shell and Browser

### Cypher Shell error output (2025.06)

Cypher Shell defaults `--error-format` to `gql` in 2025.06. Run `cypher-shell --error-format legacy` to retain the pre-2025.06 error format for scripts that parse Cypher Shell diagnostics.

### Disabling Cypher Shell history

Starting in 2025.08, run `cypher-shell --history disable` to disable command history.

### Cypher Shell debug flag

Starting in 2026.01, Cypher Shell accepts `--debug` as an alias for `--log`.

### Infinigraph in Cypher Shell (2026.05.0)

The `:sysinfo` command now supports Infinigraph.

### Browser packaging and legacy Browser removal (2026-11-neo4j-release-notes)

Starting in 2026.02.3, Community Edition packages Neo4j Browser as a ZIP file in the `web/` directory. In 2026.02.3 Enterprise Edition, find the bundled Browser JAR in `lib/`.

The new Browser has been the default since 2025.08. The 2026.10.2 release notes announce that 2026.11.0 will remove the legacy Browser from the distribution.
