# Upgrades, Deprecations, and Removals

## Upgrade prerequisites and affected releases

### Upgrade past 2025.06 (2025.06)

For production deployments on 2025.06, upgrade to 2025.06.1 or later to avoid sporadic checkpoint deadlocks.

### Upgrade to 2026.07.1 (2026.07.0)

Use 2026.07.1 in place of 2026.07.0. The latter introduced a block-format UTF-8 encoding bug that can cause `trim()` queries to fail and leave stored string data unreadable.

### Discovery v2 prerequisite

Complete the migration from discovery v1 to v2 on 5.26 LTS before upgrading to 2025.01. The upgrade removes discovery v1 and its port `5000`, so use port `6000` for internal cluster traffic. [Discovery migration guide](https://neo4j.com/docs/operations-manual/5/clustering/setup/discovery/#clustering-discovery-v1-to-v2)

## Store-format migrations

### High_limit migration deadline (2026.06.0)

The next LTS is the final release that can read, write, or migrate `high_limit` stores. Migrate them offline to the `block` format before upgrading past that LTS, because `high_limit` databases fail to start on later releases.

### Standard store format

The `standard` store format is deprecated as of 5.23.

## Procedure migrations and removals

### Removed Enterprise procedures

Remove calls to `dbms.cluster.moveToNextDiscoveryVersion()`, `dbms.cluster.showParallelDiscoveryState()`, `dbms.cluster.switchDiscoveryServiceVersion()`, and `dbms.setDatabaseAllocator()` from automation targeting 2025.01.

### Database recreation procedure

Use `dbms.recreateDatabase()` in place of `dbms.cluster.recreateDatabase()`, deprecated as of 2025.04.

### Database quarantine procedure

Cypher 25 removes `dbms.quarantineDatabase()`. Use `dbms.unquarantineDatabase()` to clear quarantine.

### Uncordoning servers

Cypher 25 removes `dbms.cluster.uncordonServer()`. Use `ENABLE SERVER 'server-1'` with the server's name.

### Routing table procedure

Use `dbms.routing.getRoutingTable()`. The old `dbms.cluster.routing.getRoutingTable()` procedure is deprecated as of 5.21.

### Upgrade procedures

Cypher 25 removes `dbms.upgrade()` and `dbms.upgradeStatus()`.

### Secondary replication procedure

Cypher 25 removes `dbms.cluster.readReplicaToggle()`. Use `dbms.cluster.secondaryReplicationDisable()`.

## Porting Java extensions

### Removed Java cluster and administration APIs

Custom extensions targeting 2025.01 must remove references to these public API symbols.

- `com.neo4j.configuration.EnterpriseEditionSettings` loses `initial_database_allocator`, `server_groups`, and `server_max_number_of_databases`.
- `com.neo4j.configuration.ClusterSettings` loses `DEFAULT_CLUSTER_STATE_DIRECTORY_NAME`, `DEFAULT_DISCOVERY_PORT`, `DEFAULT_RAFT_PORT`, `DEFAULT_TRANSACTION_PORT`, `catchup_connect_randomly_to_server_group`, and `raft_leader_transfer_priority_group`.
- `com.neo4j.configuration.ClusterBaseSettings.DEFAULT_DISCOVERY_PORT`, `com.neo4j.configuration.ClusterNetworkSettings.catchup_client_inactivity_timeout`, and `com.neo4j.configuration.ClusterAddressSettings.discovery_advertised_address` are removed.
- `com.neo4j.configuration.DiscoverySettings` loses `discovery_endpoints`, `discovery_listen_address`, `discovery_log_level`, `discovery_type`, and `discovery_version`. `com.neo4j.configuration.KubernetesSettings` loses `kubernetes_service_port_name`.
- `com.neo4j.configuration.RaftSettings` loses `DEFAULT_CLUSTER_STATE_DIRECTORY_NAME` and `DEFAULT_RAFT_PORT`.
- `com.neo4j.causalclustering.discovery.parallel.ParallelDiscoveryMode` and `com.neo4j.dbms.procedures.wait.WaitResponseState` are removed. `com.neo4j.causalclustering.discovery.resolve.RemotesResolver` loses its nested `Type` and the `init(Type, org.neo4j.graphdb.config.Configuration, org.neo4j.logging.LogProvider)` overload.

### Removed Java graph settings APIs

`org.neo4j.configuration.GraphDatabaseSettings` loses `TransactionStateMemoryAllocation`, `log_queries_annotation_data_as_json`, `tx_state_max_off_heap_memory`, `tx_state_memory_allocation`, `tx_state_off_heap_block_cache_size`, and `tx_state_off_heap_max_cacheable_block_size`.

### Java seed-provider extensions

Port extensions from `com.neo4j.dbms.seeding.SeedProvider` to `DatabaseSeedProvider`. The old `SeedDownloadStreamWrapper` and `SeedProviderDependencies` types are also removed. [Seed-provider extension guide](https://neo4j.com/docs/java-reference/current/extending-neo4j/project-setup/#_databaseseedprovider)

### Server-side Java notifications

The server-side Java `Notification` API and the Core API's `Result.getNotifications()` method are deprecated as of 5.26.
