# Schema, Indexes, Import, and Backup

## Schema and graph types

### Index provider option (2025.06)

Cypher 25 removes the `indexProvider` option from index and constraint creation commands.

### Uniqueness constraint inspection (2025.06)

In Cypher 25, `SHOW NODE PROPERTY UNIQUENESS CONSTRAINTS` uses the optional `PROPERTY` keyword, which is also accepted with the relationship filter. The returned `type` values for uniqueness constraints are now `NODE_PROPERTY_UNIQUENESS` and `RELATIONSHIP_PROPERTY_UNIQUENESS`.

### Schema procedure property types (2025.06)

In Cypher 25, the `propertyTypes` lists returned by `db.schema.nodeTypeProperties()` and `db.schema.relTypeProperties()` contain Cypher type names. Update consumers that expect Java type names.

### Graph types reach general availability (2026.06.0)

Cypher 25 graph types are supported for defining, enforcing, and validating database-level schemas in production.

### Graph type visualization (2026.06.0)

Run `SHOW CURRENT GRAPH TYPE AS GRAPH` to return the schema as lists of virtual nodes and relationships. The plain command returns the string representation.

## Vector indexes and search

### Vector query procedures

In Cypher 25, use the `SEARCH` clause in place of `db.index.vector.queryNodes()` and `db.index.vector.queryRelationships()`, both deprecated as of 2026.04.

### Vector index creation procedure

Use `CREATE VECTOR INDEX` for node vector indexes. Cypher 25 removes `db.index.vector.createNodeIndex()`.

### Node vector property procedure

Use `db.create.setNodeVectorProperty()` to write a node vector property. Cypher 25 removes `db.create.setVectorProperty()`.

### Hi-Fidelity quantized vector indexes (2026.06.0)

The HFQ preview expands the initial search over quantized vectors, then reranks candidates using their full-precision vectors. Rebuild an existing index to use HFQ.

```cypher
CREATE VECTOR INDEX moviePlotsHfq IF NOT EXISTS
FOR (m:Movie) ON m.embedding
OPTIONS {indexConfig: {
  `vector.quantization.type`: 'binary',
  `vector.default_search_expansion_factor`: 2.0,
  `vector.dimensions`: 1536,
  `vector.similarity_function`: 'cosine'
}}
```

### HFQ vector index defaults (2026.07.0)

High-Fidelity Quantized vector search is generally available. New vector indexes default to scalar quantization and a `vector.default_search_expansion_factor` of `1.5`. Rebuilding an older index with the new defaults applies both settings.

### Disabling vector quantization (2026.07.0)

Set `vector.quantization.enabled` to `false` on its own to create an unquantized vector index.

```cypher
CREATE VECTOR INDEX itemVectors FOR (n:Item) ON n.embedding
OPTIONS {indexConfig: {`vector.quantization.enabled`: false}}
```

### Membership filters in vector search (2026.06.0)

Cypher 25 accepts `IN` inside the vector `SEARCH` filter. With `moviePlots` configured to filter on `genre`, use the following query with `queryVector` and `topK` bound.

```cypher
CYPHER 25
MATCH (movie:Movie)
SEARCH movie IN (
  VECTOR INDEX moviePlots
  FOR $queryVector
  WHERE movie.genre IN ['Horror', 'SciFi']
  LIMIT $topK
)
RETURN movie.title
```

## Importing data and schema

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

### Empty Parquet row groups

**2026.07.0:** `neo4j-admin database import` accepts Parquet files containing row groups with zero rows.

The fix for importing Parquet files with empty row groups in `neo4j-admin database import` is available on the 5.26 line starting with 5.26.28. [5.26.28 release notes](https://neo4j.com/release-notes/database/neo4j-5-26-28/)

### Default import bad-entry tolerance

Starting in 2025.12, `neo4j-admin database import full` and `incremental` default `--bad-tolerance` to `-1`, which means unlimited. Use `--bad-tolerance=1000` to keep the previous limit.

### Import log locations

When collecting import logs from releases before 2026.03, look for `server/logs/neo4j-admin-import-yyyy-MM-dd.HH.mm.ss.log`.

In 2026.03, `neo4j-admin database import` switched to `server/data/imports/dbname-yyyy-MM-dd.HH.mm.ss/import.log` for each import. In 2026.04, the command moved the per-import directory back under `server/logs/`.

## Database creation and seed providers

### Long parameters in database creation (2025.06)

Cypher 25 accepts Java `Long` values in parameters to `CREATE DATABASE`.

### Seeding option migrations

On 5.26, `existingDataSeedInstance` and `seedCredentials` are deprecated, with `existingDataSeedServer` and `CloudSeedProvider` as their respective migrations.

In Cypher 25 (2025.06), both legacy options are removed. Use `existingDataSeedServer` in place of `existingDataSeedInstance`, and use the cloud provider’s credential mechanism in place of `seedCredentials`. The new `seedSourceDatabase` option filters backup artifacts by source database. `existingData` is optional, deprecated, and ignored.

### S3 seed provider migration

Starting with 5.26, replace `S3SeedProvider` with `CloudSeedProvider` in custom `dbms.databases.seed_from_uri_providers` lists.

### Local file seed URIs

Use `FileSeedProvider` for `file:` seed URIs in both Cypher 5 and Cypher 25. Version 2025.01 removes support for that scheme from `URLConnectionSeedProvider`.

### Cluster-local seeds for sharded property databases (2026.04.0)

When creating a sharded property database, `CREATE DATABASE` can seed from artifacts in the cluster members’ seeds repositories. Set `seedUri` in the database options to a list of server URIs, for example `OPTIONS {seedUri: ['server://server-1/', 'server://server-2/']}`.

### Server seed provider configuration

In 2026.04 Enterprise Edition, `dbms.databases.seed_from_uri_providers` accepts `ServerSeedProvider` for cluster-local seed URIs. [Server seed provider configuration](https://neo4j.com/docs/operations-manual/current/database-administration/standard-databases/seed-from-uri/#server-seed-provider)

## Copying, backing up, restoring, and migrating databases

### Backup aggregation command

Use `neo4j-admin backup aggregate` in place of the Enterprise command `neo4j-admin database aggregate-backup`, deprecated as of 2025.01.

### Database migration memory option

Use `--max-off-heap-memory` with `neo4j-admin database migrate`. The migration command's `--page-cache` option is deprecated as of 2025.04.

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
