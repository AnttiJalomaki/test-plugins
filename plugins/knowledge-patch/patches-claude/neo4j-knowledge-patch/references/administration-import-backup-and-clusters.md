# Administration, Import, Backup, and Clusters

## Cluster discovery, placement, and replication

### Cluster discovery settings

Use `server.cluster.advertised_address` to supply endpoints to the discovery resolver, and use `server.cluster.listen_address` for the bind address. The `server.discovery.advertised_address` and `server.discovery.listen_address` settings are removed, while the two old v2 setting names still work during migration from 5.26.

- Update `dbms.cluster.discovery.v2.endpoints` to `dbms.cluster.endpoints`.
- Update `dbms.kubernetes.discovery.v2.service_port_name` to `dbms.kubernetes.discovery.service_port_name`.
- Remove the old v1 keys `dbms.cluster.discovery.log_level`, `dbms.cluster.discovery.type`, `dbms.cluster.discovery.endpoints`, `dbms.cluster.discovery.version`, and `dbms.kubernetes.service_port_name`.

### Server tags for placement and catch-up

Use `initial.server.tags` in place of `server.groups` and `db.cluster.raft.leader_transfer.priority_tag` in place of `db.cluster.raft.leader_transfer.priority_group`. Rename the catch-up setting to `server.cluster.catchup.connect_randomly_to_server_tags` and switch the `connect-randomly-to-server-group` and `connect-randomly-within-server-group` strategies to `connect-randomly-to-server-tags` and `connect-randomly-within-server-tags`, respectively.

### Wildcard database placement filters

In 2025.12 Enterprise Edition, `initial.server.allowed_databases` and `initial.server.denied_databases` accept wildcard database-name patterns and reduce their minimum length from three characters to one. For example, `initial.server.allowed_databases=sales*` allows names that start with `sales`.

### Property-shard replica allocation

In 2025.12 with Cypher 25, `dbms.setDefaultAllocationNumbers()` accepts a `propertyShardReplicas` argument. Read the setting from the `propertyShardReplicas` field returned by `dbms.showTopologyGraphConfig()`.

## Database creation and seed providers

### Long parameters in database creation (2025.06)

Cypher 25 accepts Java `Long` values in parameters to `CREATE DATABASE`.

### Database seeding options (2025.06)

On 5.26, `existingDataSeedInstance` and `seedCredentials` are deprecated, with `existingDataSeedServer` and `CloudSeedProvider` as their respective migrations.

In Cypher 25, both legacy options are removed. Use `existingDataSeedServer` in place of `existingDataSeedInstance`, and use the cloud provider’s credential mechanism in place of `seedCredentials`. The new `seedSourceDatabase` option filters backup artifacts by source database. `existingData` is optional, deprecated, and ignored.

### S3 seed provider migration

Starting with 5.26, replace `S3SeedProvider` with `CloudSeedProvider` in custom `dbms.databases.seed_from_uri_providers` lists.

### Local file seed URIs

Use `FileSeedProvider` for `file:` seed URIs in both Cypher 5 and Cypher 25. Version 2025.01 removes support for that scheme from `URLConnectionSeedProvider`.

### Server seed provider configuration

In 2026.04 Enterprise Edition, `dbms.databases.seed_from_uri_providers` accepts `ServerSeedProvider` for cluster-local seed URIs. [Server seed provider configuration](https://neo4j.com/docs/operations-manual/current/database-administration/standard-databases/seed-from-uri/#server-seed-provider)

### Cluster-local seeds for sharded property databases (2026.04.0)

When creating a sharded property database, `CREATE DATABASE` can seed from artifacts in the cluster members’ seeds repositories. Set `seedUri` in the database options to a list of server URIs, for example `OPTIONS {seedUri: ['server://server-1/', 'server://server-2/']}`.

## Database references and administration results

### Dotted graph references (2025.06)

Cypher 25 uses a single symbolic name such as `compdb.constituent` across administration commands, parameters, procedures, and functions. The prefix identifies a composite when that database exists, and a composite name that itself contains dots can be passed directly as in `USE graph.byName("composite.with.dot.constituent")`.

### Ambiguous graph names (2025.06)

Both Cypher versions reject colliding database, alias, and constituent names with `Graph reference already exists`. For example, a local alias named `comp.alias` collides with the constituent `alias` in the composite `comp`.

### Home databases and local constituents (2025.06)

Both Cypher versions disallow local constituents as user home databases. Use the associated composite database to access a constituent that targets a database on the same DBMS.

### Transaction inspection output (2025.06)

In Cypher 25, `SHOW TRANSACTIONS` returns `startTime` and `currentQueryStartTime` as `ZONED DATETIME` values. Read unavailable values as `null` in `clientAddress`, `outerTransactionId`, `currentQuery`, `currentQueryId`, `parameters`, `planner`, `runtime`, `indexes`, `currentQueryStartTime`, `currentQueryElapsedTime`, `currentQueryCpuTime`, `currentQueryIdleTime`, and `currentQueryStatus`.

### Cluster state from `WAIT` (2025.06)

In Cypher 25, read the cluster state from result notifications when running an administration command with `WAIT`.

## Import schemas, IDs, and data types

### Preview graph types during full import (2026.05.0)

A schema file passed to `neo4j-admin database import full --schema` can now contain the preview statement `ALTER CURRENT GRAPH TYPE SET {…}`.

```bash
neo4j-admin database import full --nodes=nodes.csv --schema=schema.cypher graph
```

### Graph-type changes during incremental import (2026.06.0)

A schema file passed to `neo4j-admin database import incremental --schema` can now use `ALTER CURRENT GRAPH TYPE` with `ADD`, `DROP`, or `ALTER`.

### Integer composite IDs during import (2026.04.0)

`neo4j-admin database import` now supports `--id-type=INTEGER` for identities made up of multiple columns. Composite IDs previously had to use `STRING`.

### Vector delimiter restrictions (2026.06.0)

For `neo4j-admin database import`, choose a `--vector-delimiter` character distinct from both `--delimiter` and `--quote`.

### Parquet vector import (2026.06.0)

The database importer can read vector values directly from native Parquet list columns.

### Parquet interval import (2026.07.0)

`neo4j-admin database import` converts Parquet `INTERVAL` values to Cypher `DURATION` values.

### Empty Parquet row groups (2026.07.0)

In 2026.07.0, `neo4j-admin database import` accepts Parquet files containing row groups with zero rows. The fix is available on the 5.26 line starting with 5.26.28. [5.26.28 release notes](https://neo4j.com/release-notes/database/neo4j-5-26-28/)

### Default import bad-entry tolerance

Starting in 2025.12, `neo4j-admin database import full` and `incremental` default `--bad-tolerance` to `-1`, which means unlimited. Use `--bad-tolerance=1000` to keep the previous limit.

### Import progress log paths

When collecting import logs from releases before 2026.03, look for `server/logs/neo4j-admin-import-yyyy-MM-dd.HH.mm.ss.log`.

In 2026.03, `neo4j-admin database import` switched to `server/data/imports/dbname-yyyy-MM-dd.HH.mm.ss/import.log` for each import. In 2026.04, the command moved the per-import directory back under `server/logs/`.

## Copy, backup, restore, and migration commands

### Off-heap memory limit for database copy

Starting in 2025.01, Enterprise Edition's `neo4j-admin database copy` accepts `--max-off-heap-memory=<size>` to cap off-heap memory for both reads and writes. The old `--from-pagecache` option now applies the same cap across the copy.

### Compressed backup output (2026.04.0)

Use `--target-format=backup --compress` with `neo4j-admin database copy` or `neo4j-admin database import` to write compressed backup artifacts.

### Backup inspection ordering (2026.04.0)

`neo4j-admin backup inspect` orders results by append index and uses time to break ties.

### Backup chain selection during restore (2026.07.0)

When restoring from a folder, `neo4j-admin database restore` selects the most recent valid backup chain even if the newest artifact is an orphaned differential backup.

### User filtering in backup metadata

Starting in 2025.10 Enterprise Edition, pass `--include-metadata=users=alice,bob` to `neo4j-admin database backup` to include only those users and their role assignments in the backup metadata.

### Helm backup endpoint

In the `neo4j/neo4j-admin` Helm chart, configure the S3-compatible endpoint with `s3Endpoint`. The legacy MinIO endpoint configuration for connections without TLS is deprecated as of 5.26.

### Backup aggregation command

Use `neo4j-admin backup aggregate` in place of the Enterprise command `neo4j-admin database aggregate-backup`, deprecated as of 2025.01.

### Database migration memory option

Use `--max-off-heap-memory` with `neo4j-admin database migrate`. The migration command's `--page-cache` option is deprecated as of 2025.04.

## Fleet Manager and Ops Manager

### Fleet Manager discovery (2026.05.0)

Run `neo4j-admin fleet discover` to list running deployments on the local network. The fleet tooling can also bulk-register discovered servers with Fleet Manager so they appear in the Aura Console.

### Enterprise Fleet Management packaging (2026.04.0)

Enterprise Fleet Management is included in the DBMS itself. Its separate bundle has been removed from the DBMS package.

### Ops Manager upgrade support (2026.04.0)

The bundled Ops Manager 1.15.1 supports any-to-any DBMS upgrades.

## Change data capture

### CDC procedure namespace

The legacy `cdc.current()`, `cdc.earliest()`, and `cdc.query()` procedures are deprecated as of 5.17. Use `db.cdc.current()`, `db.cdc.earliest()`, and `db.cdc.query()`.

### CDC commit time (2026.06.0)

`db.cdc.current()` now returns `txCommitTime` with the identifier so clients can read the most recent transaction's commit time.
