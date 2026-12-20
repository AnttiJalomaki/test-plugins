---
name: valkey-knowledge-patch
description: Use when upgrading Valkey or working with version-specific commands, configuration, client behavior, and module APIs.
---

# Valkey knowledge patch

## Reference index

- [Cluster routing, databases, and failover](references/cluster-and-databases.md)
- [Collections, geospatial queries, and streams](references/collections-and-streams.md)
- [Hash fields, expiration, and Path Hash](references/hashes-and-paths.md)
- [Module APIs and scripting](references/modules-and-scripting.md)
- [Operations, protocols, and observability](references/operations-and-observability.md)
- [Persistence and replication](references/persistence-and-replication.md)
- [Security, ACLs, and TLS](references/security-and-acl.md)
- [Atomic slot migration](references/slot-migration.md)
- [String writes, conditions, and transactions](references/strings-and-transactions.md)
- [CLI, benchmarks, and build requirements](references/tools-and-build.md)

## Breaking changes and deprecations

### Revoked 8.0.8 release
Version boundary: Changed in 8.0.9

8.0.8 was revoked because its tag points outside the 8.0 release branch. Users should upgrade directly from 8.0.7 to 8.0.9.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Restored command recommendations
Version boundary: Changed in 9.0.0

Valkey reversed the deprecation of 25 commands and restored their recommended status.

Source: <https://valkey.io/blog/introducing-valkey-9>

### Compatibility rules

- [LATENCY LATEST response fields](references/operations-and-observability.md#latency-latest-response-fields)
- [COMMAND INFO in RESP3](references/operations-and-observability.md#command-info-in-resp3)
- [RDB and RESTORE payload validation](references/persistence-and-replication.md#rdb-and-restore-payload-validation)
- [HGETDEL syntax validation](references/hashes-and-paths.md#hgetdel-syntax-validation)
- [Required FIELDS keyword for hash expiration commands](references/hashes-and-paths.md#required-fields-keyword-for-hash-expiration-commands)
- [Empty sorted-set score bounds](references/collections-and-streams.md#empty-sorted-set-score-bounds)
- [TLS configuration validation](references/security-and-acl.md#tls-configuration-validation)

## Common workflows

- Check a release for [security updates](references/security-and-acl.md).
- Configure permissions. [Database-level ACLs](references/security-and-acl.md#database-level-acls) and [ACL roles](references/security-and-acl.md#acl-roles).
- Scan and move data in a cluster. [CLUSTERSCAN cursors and slot routing](references/cluster-and-databases.md#clusterscan-cursors-and-slot-routing), [Numbered databases in cluster mode](references/cluster-and-databases.md#numbered-databases-in-cluster-mode), and [Replacing a destination key with MOVE](references/cluster-and-databases.md#replacing-a-destination-key-with-move).
- Migrate slots. [Start an atomic slot migration](references/slot-migration.md#start-an-atomic-slot-migration), [Atomic slot migration in the CLI](references/slot-migration.md#atomic-slot-migration-in-the-cli), and [Query migration status](references/slot-migration.md#query-migration-status).
- Apply conditional writes and expiration. [Conditional SET with IFEQ](references/strings-and-transactions.md#conditional-set-with-ifeq), [MSETEX atomic writes with expiration](references/strings-and-transactions.md#msetex-atomic-writes-with-expiration), and [Conditional transaction execution](references/strings-and-transactions.md#conditional-transaction-execution).
- Set field expiration and work with paths. [Set and inspect individual hash-field TTLs](references/hashes-and-paths.md#set-and-inspect-individual-hash-field-ttls) and [Path Hash](references/hashes-and-paths.md#path-hash).
- Recover and replicate data. [AOF recovery of incomplete transactions](references/persistence-and-replication.md#aof-recovery-of-incomplete-transactions), [Forkless snapshots and replica full sync](references/persistence-and-replication.md#forkless-snapshots-and-replica-full-sync), and [RDB and replication compression](references/persistence-and-replication.md#rdb-and-replication-compression).
