# Operations, Observability, and Packaging

## Graph naming, placement, and routing

### Dotted graph references (2025.06)

Cypher 25 uses a single symbolic name such as `compdb.constituent` across administration commands, parameters, procedures, and functions. The prefix identifies a composite when that database exists, and a composite name that itself contains dots can be passed directly as in `USE graph.byName("composite.with.dot.constituent")`.

### Ambiguous graph names (2025.06)

Both Cypher versions reject colliding database, alias, and constituent names with `Graph reference already exists`. For example, a local alias named `comp.alias` collides with the constituent `alias` in the composite `comp`.

### Home databases and local constituents (2025.06)

Both Cypher versions disallow local constituents as user home databases. Use the associated composite database to access a constituent that targets a database on the same DBMS.

### Wildcard database placement filters

In 2025.12 Enterprise Edition, `initial.server.allowed_databases` and `initial.server.denied_databases` accept wildcard database-name patterns and reduce their minimum length from three characters to one. For example, `initial.server.allowed_databases=sales*` allows names that start with `sales`.

### Property-shard replica allocation

In 2025.12 with Cypher 25, `dbms.setDefaultAllocationNumbers()` accepts a `propertyShardReplicas` argument. Read the setting from the `propertyShardReplicas` field returned by `dbms.showTopologyGraphConfig()`.

### Routing load-balancing configuration

The Enterprise setting `dbms.routing.load_balancing.plugin=server_policies` is deprecated as of 2025.05.

## Memory and cache configuration

### Per-database query cache size

The `server.db.query_cache_size` setting is deprecated as of 5.7. Use `server.memory.query_cache.per_db_cache_num_entries` in its place to set the number of cached query entries per database.

### Asynchronous page-cache I/O (2026.04.0)

On Linux, this release adds early support for `io_uring` in the background page evictor and checkpointer. Enable it with `server.memory.pagecache.async=true`.

## Administrative command results

### Transaction inspection output (2025.06)

In Cypher 25, `SHOW TRANSACTIONS` returns `startTime` and `currentQueryStartTime` as `ZONED DATETIME` values. Read unavailable values as `null` in `clientAddress`, `outerTransactionId`, `currentQuery`, `currentQueryId`, `parameters`, `planner`, `runtime`, `indexes`, `currentQueryStartTime`, `currentQueryElapsedTime`, `currentQueryCpuTime`, `currentQueryIdleTime`, and `currentQueryStatus`.

### Cluster state from `WAIT` (2025.06)

In Cypher 25, read the cluster state from result notifications when running an administration command with `WAIT`.

## Metrics and monitoring

### Metrics migrations

Update dashboards and alerts for `<prefix>.causal_clustering.core.*` to use the Raft metrics, and update consumers of the `pull_updates`, `pull_update_highest_tx_id_requested`, and `pull_update_highest_tx_id_received` metrics under `<prefix>.causal_clustering.read_replica.*` to use the store-copy metrics. Rename `<prefix>.store.size.total` to `<prefix>.store.size.full`. [Raft metrics](https://neo4j.com/docs/operations-manual/5/monitoring/metrics/reference/#raft-metrics) · [Store-copy metrics](https://neo4j.com/docs/operations-manual/5/monitoring/metrics/reference/#store-copy-metrics)

### Discovery v1 metrics removal

Drop the old v1 series under `<prefix>.cluster.discovery.` from monitoring rules. The removed suffixes are `replicated_data`, `cluster.members`, `cluster.unreachable`, `cluster.converged`, `restart.success_count`, and `restart.failed_count`.

### Graph counts and the default metrics filter

For approximate graph size, move dashboards to `<prefix>.neo4j.count.node` and `<prefix>.neo4j.count.relationship`. The `<prefix>.ids_in_use.*` metrics for nodes, relationships, properties, and relationship types are deprecated as of 5.15.

In 2025.03 Enterprise Edition, the default `server.metrics.filter` includes the `neo4j.count` metrics class in place of `ids_in_use`.

### Internal and discovery metrics filters

**2025.06:** The default metrics filter drops `cluster.internal.*`. Include that pattern explicitly if you collect those metrics.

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

### Raft status endpoint

The status endpoint's `raftCommandsPerSecond` field is deprecated as of 5.4. Compare `<prefix>.cluster.raft.commit_index` across cluster members to detect divergence.

### Deprecated Raft cache settings (2026.07.0)

The settings `<prefix>.cluster.raft.in_flight_cache.max_elements` and `<prefix>.cluster.raft.in_flight_cache.max_bytes` are deprecated.

### Raft metrics retirement

The `<prefix>.cluster.raft.in_flight_cache.max_bytes` and `<prefix>.cluster.raft.in_flight_cache.max_elements` metrics are scheduled for removal after the next LTS. The `<prefix>.cluster.raft.tx_retries` metric is deprecated as of 2025.02 and will be removed in a future release.

## Logging

### Log4j configuration paths

Relative paths in `server.logs.config` and `server.logs.user.config` are now resolved from `server.directories.configuration`. The shipped defaults are `server-logs.xml` and `user-logs.xml`, so remove the `conf/` prefix from custom values that pointed into the configuration directory from the installation root.

### JSON debug logging

`debug.log` defaults to JSON in 2025.01. Add a separate appender if you need another format while keeping the default appender for support.

### Upcoming query log default (2026.05.0)

New installations will default to JSON query logs starting with the release after the next LTS. Upgrades that keep their existing `server-logs.xml` retain their configured format, and PLAIN remains supported.

### JSON query-log error field

Read `errorInfo` in JSON query-log consumers. The `failureReason` field is deprecated as of 2025.05.

## Cypher Shell

### Error output formats

As of 2025.06, Cypher Shell defaults `--error-format` to `gql`. Run `cypher-shell --error-format legacy` to retain the pre-2025.06 error format for scripts that parse Cypher Shell diagnostics.

### Disabling Cypher Shell history

Starting in 2025.08, run `cypher-shell --history disable` to disable command history.

### Cypher Shell debug flag

Starting in 2026.01, Cypher Shell accepts `--debug` as an alias for `--log`.

### Infinigraph in Cypher Shell (2026.05.0)

The `:sysinfo` command now supports Infinigraph.

## Fleet management and application packaging

### Enterprise Fleet Management packaging (2026.04.0)

Enterprise Fleet Management is included in the DBMS itself. Its separate bundle has been removed from the DBMS package.

### Ops Manager upgrade support (2026.04.0)

The bundled Ops Manager 1.15.1 supports any-to-any DBMS upgrades.

### Fleet Manager discovery (2026.05.0)

Run `neo4j-admin fleet discover` to list running deployments on the local network. The fleet tooling can also bulk-register discovered servers with Fleet Manager so they appear in the Aura Console.

### Browser packaging and legacy removal

Starting in 2026.02.3, Community Edition packages Neo4j Browser as a ZIP file in the `web/` directory.

In 2026.02.3 Enterprise Edition, find the bundled Browser JAR in `lib/`.

**2026-11-neo4j-release-notes:** The new Browser has been the default since 2025.08. The 2026.10.2 release notes announce that 2026.11.0 will remove the legacy Browser from the distribution.
