# Compatibility, upgrades, and known issues

## Upgrade prerequisites and deployment configuration

### Feature compatibility and downgrades [^8.2]

Upgrading from 8.0 to 8.2 requires FCV `8.0`. Downgrades are limited to one release step, and FCV cannot be downgraded to or from a minor release. Community Edition binary downgrades are unsupported, and Enterprise binary downgrades after an FCV change require support assistance.

### Upgrades with many time series collections [^2026-09-mongodb-release-notes]

A database with more than 5,000 time series collections can prolong a 9.0 upgrade and cause write latency spikes. Drop unused time series collections before upgrading to reduce the impact.

### Config server connection pool during upgrade [^2026-09-mongodb-release-notes]

Before upgrading a sharded cluster with dedicated config servers to an affected 9.0 release, set `ShardingTaskExecutorPoolMinSizeForConfigServers` to `1` if `ShardingTaskExecutorPoolMinSize` exceeds `1`. For embedded config servers, obtain deployment-specific configuration guidance from support.

## Index compatibility

### GeoJSON precedence in indexes [^8.2]

When geospatial index generation encounters both GeoJSON and legacy numeric coordinates, it uses GeoJSON. Rebuild affected indexes if your queries rely on legacy coordinates that appeared first.

### Simple collation in index listings [^2026-09-mongodb-release-notes]

At FCV 9.0, `listIndexes` reports `collation: { locale: "simple" }` for simple-collation indexes, which can cause Mongoose `syncIndexes()` to rebuild unchanged indexes. Upgrade Mongoose to 9.10.4 or 8.24.5 on the corresponding release line, or replace startup `syncIndexes()` calls with `createIndexes()` and run index synchronization as an explicit deployment step.

## Startup and distribution compatibility

### Windows startup with `--logpath NUL` [^8.2]

In 8.2.0, `mongocryptd`, `mongod`, and `mongos` fail to start on Windows with `--logpath NUL`. If the .NET/C# driver launches `mongocryptd` with its default arguments, configure a file path for the log or switch to the Automatic Encryption Shared Library.

### Linux kernel 6.19 startup compatibility [^8.2]

8.2 binaries can crash at startup on Linux kernel 6.19 due to a TCMalloc incompatibility. The issue also affects container deployments on that kernel.

### Cross-compiled archive directory names [^2026-11-mongodb-release-notes]

In 9.0.8, directory names in cross-compiled archives use the target architecture. Scripts that construct paths into these archives should use the target architecture when building those paths.

## Encryption and replication failures

### `mongocryptd` message size in 8.2.4 and 8.2.5 [^8.2]

These versions cap `mongocryptd` messages at 16 KiB, which can break larger commands using automatic Client-Side Field Level Encryption or Queryable Encryption. Skip those versions for `mongocryptd` or use the `crypt_shared` library.

### Shard step-up hang during migration recovery [^2026-09-mongodb-release-notes]

In 9.0.0 through 9.0.2, an interrupted chunk operation can block recovery during shard step-up and make the shard unavailable for primary reads and writes. Restart the hung node to let another member become primary, and upgrade to 9.0.4 for the fix.

### File-copy initial sync crash loop [^2026-09-mongodb-release-notes]

On affected 9.0 versions, an unclean shutdown followed by file-copy initial sync can put a node in a crash loop. On a self-managed deployment, restart the affected node with `initialSyncMethod` set to `logical` to complete initial sync.

[^8.2]: Source batch: `8.2`.
[^2026-09-mongodb-release-notes]: Source batch: `2026-09-mongodb-release-notes`.
[^2026-11-mongodb-release-notes]: Source batch: `2026-11-mongodb-release-notes`.
