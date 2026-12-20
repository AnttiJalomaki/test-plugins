---
name: valkey-knowledge-patch
description: "Valkey"
---

# Valkey knowledge patch

Load this skill when upgrading Valkey or checking which release adds or changes a command, configuration setting, or server behavior.

## Reference index

- [Compatibility and security fixes](references/compatibility-and-security.md)
- [Access control and TLS](references/access-and-tls.md)
- [Cluster routing, databases, and failover](references/cluster-routing-and-databases.md)
- [Sets, lists, geospatial queries, and streams](references/collections-and-streams.md)
- [Hash fields and expiration](references/hash-fields.md)
- [Modules and scripting](references/modules-and-scripting.md)
- [Operations, observability, and tools](references/operations-and-tooling.md)
- [Persistence and replication](references/persistence-and-replication.md)
- [Atomic slot migration](references/slot-migration.md)
- [String writes, conditions, and transactions](references/strings-and-transactions.md)

## Breaking changes and deprecations

- [Revoked 8.0.8 release](references/compatibility-and-security.md#revoked-808-release), [Restored command recommendations](references/compatibility-and-security.md#restored-command-recommendations)
- [`sanitize-dump-payload` deprecation and payload validation](references/persistence-and-replication.md#rdb-and-restore-payload-validation)
- [RESP request terminators](references/compatibility-and-security.md#resp-request-terminators), [COMMAND INFO in RESP3](references/compatibility-and-security.md#command-info-in-resp3), [LATENCY LATEST response fields](references/operations-and-tooling.md#latency-latest-response-fields)
- [Required FIELDS keyword for hash expiration commands](references/hash-fields.md#required-fields-keyword-for-hash-expiration-commands), [HGETDEL syntax validation](references/hash-fields.md#hgetdel-syntax-validation), [Empty sorted-set score bounds](references/collections-and-streams.md#empty-sorted-set-score-bounds)
- [Lua scripting module](references/modules-and-scripting.md#lua-scripting-module), [TLS configuration validation](references/access-and-tls.md#tls-configuration-validation)
- [Watch and tracking invalidation for stream groups](references/collections-and-streams.md#watch-and-tracking-invalidation-for-stream-groups), [Keyless routing from cluster replicas](references/cluster-routing-and-databases.md#keyless-routing-from-cluster-replicas)

## Common workflows

- [Conditional SET with IFEQ](references/strings-and-transactions.md#conditional-set-with-ifeq), [Conditional string writes and deletes](references/strings-and-transactions.md#conditional-string-writes-and-deletes), [MSETEX atomic writes with expiration](references/strings-and-transactions.md#msetex-atomic-writes-with-expiration), [Conditional transaction execution](references/strings-and-transactions.md#conditional-transaction-execution)
- [Set and inspect individual hash-field TTLs](references/hash-fields.md#set-and-inspect-individual-hash-field-ttls), [HGETEX expiration options](references/hash-fields.md#hgetex-expiration-options), [Atomic hash-field retrieval and deletion](references/hash-fields.md#atomic-hash-field-retrieval-and-deletion), [Path Hash](references/hash-fields.md#path-hash)
- [Numbered databases in cluster mode](references/cluster-routing-and-databases.md#numbered-databases-in-cluster-mode), [CLUSTERSCAN cursors and slot routing](references/cluster-routing-and-databases.md#clusterscan-cursors-and-slot-routing), [Start an atomic slot migration](references/slot-migration.md#start-an-atomic-slot-migration), [Query migration status](references/slot-migration.md#query-migration-status)
- [Database-level ACLs](references/access-and-tls.md#database-level-acls), [ACL roles](references/access-and-tls.md#acl-roles), [TLS certificate rotation and authentication](references/access-and-tls.md#tls-certificate-rotation-and-authentication)
- [AOF recovery of incomplete transactions](references/persistence-and-replication.md#aof-recovery-of-incomplete-transactions), [Forkless snapshots and replica full sync](references/persistence-and-replication.md#forkless-snapshots-and-replica-full-sync), [RDB and replication compression](references/persistence-and-replication.md#rdb-and-replication-compression)
- [Log formats and timestamps](references/operations-and-tooling.md#log-formats-and-timestamps), [JSON server logs](references/operations-and-tooling.md#json-server-logs), [Command logging for large payloads](references/operations-and-tooling.md#command-logging-for-large-payloads)
