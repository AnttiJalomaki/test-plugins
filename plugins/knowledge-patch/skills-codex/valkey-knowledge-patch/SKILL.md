---
name: valkey-knowledge-patch
description: "Valkey"
---

# Valkey knowledge patch

Load this skill when upgrading Valkey or checking a command, configuration, or reply against its release boundary.

## References

- [Access control and TLS](references/access-and-tls.md)
- [Cluster routing, databases, and failover](references/cluster-routing-and-databases.md)
- [Sets, lists, geospatial queries, and streams](references/collections-and-streams.md)
- [Compatibility and security fixes](references/compatibility-and-security.md)
- [Hash fields and expiration](references/hash-fields.md)
- [Modules and scripting](references/modules-and-scripting.md)
- [Operations, observability, and tools](references/operations-and-tooling.md)
- [Persistence and replication](references/persistence-and-replication.md)
- [Atomic slot migration](references/slot-migration.md)
- [String writes, conditions, and transactions](references/strings-and-transactions.md)

## Breaking changes and deprecations

- [Revoked 8.0.8 release](references/compatibility-and-security.md#revoked-808-release)
- [Restored command recommendations](references/compatibility-and-security.md#restored-command-recommendations)
- [RDB and RESTORE payload validation](references/persistence-and-replication.md#rdb-and-restore-payload-validation)
- [COMMAND INFO in RESP3](references/compatibility-and-security.md#command-info-in-resp3)
- [Required FIELDS keyword for hash expiration commands](references/hash-fields.md#required-fields-keyword-for-hash-expiration-commands) and [HGETDEL syntax validation](references/hash-fields.md#hgetdel-syntax-validation)
- [Lua scripting module](references/modules-and-scripting.md#lua-scripting-module)
- [TLS configuration validation](references/access-and-tls.md#tls-configuration-validation)
- [CMake minimum version](references/compatibility-and-security.md#cmake-minimum-version)

## Common workflows

- [Conditional SET with IFEQ](references/strings-and-transactions.md#conditional-set-with-ifeq), [Conditional string writes and deletes](references/strings-and-transactions.md#conditional-string-writes-and-deletes), [Conditional transaction execution](references/strings-and-transactions.md#conditional-transaction-execution)
- [Set and inspect individual hash-field TTLs](references/hash-fields.md#set-and-inspect-individual-hash-field-ttls), [Set or refresh TTLs while writing or reading fields](references/hash-fields.md#set-or-refresh-ttls-while-writing-or-reading-fields), [HGETEX expiration options](references/hash-fields.md#hgetex-expiration-options)
- [Numbered databases in cluster mode](references/cluster-routing-and-databases.md#numbered-databases-in-cluster-mode), [Atomic replacement with MOVE](references/cluster-routing-and-databases.md#atomic-replacement-with-move), [Replacing a destination key with MOVE](references/cluster-routing-and-databases.md#replacing-a-destination-key-with-move)
- [CLUSTERSCAN cursors and slot routing](references/cluster-routing-and-databases.md#clusterscan-cursors-and-slot-routing), [CLUSTERSCAN reply layout](references/cluster-routing-and-databases.md#clusterscan-reply-layout)
- [Start an atomic slot migration](references/slot-migration.md#start-an-atomic-slot-migration), [Atomic slot migration in the CLI](references/slot-migration.md#atomic-slot-migration-in-the-cli), [Query migration status](references/slot-migration.md#query-migration-status), [Cancel migrations and roll back](references/slot-migration.md#cancel-migrations-and-roll-back)
- [Database-level ACLs](references/access-and-tls.md#database-level-acls), [ACL roles](references/access-and-tls.md#acl-roles), [Verifying loaded ACLs](references/access-and-tls.md#verifying-loaded-acls)
- [TLS certificate rotation and authentication](references/access-and-tls.md#tls-certificate-rotation-and-authentication), [Alternate TLS server certificate](references/access-and-tls.md#alternate-tls-server-certificate)
- [Forkless snapshots and replica full sync](references/persistence-and-replication.md#forkless-snapshots-and-replica-full-sync), [RDB and replication compression](references/persistence-and-replication.md#rdb-and-replication-compression), [AOF recovery of incomplete transactions](references/persistence-and-replication.md#aof-recovery-of-incomplete-transactions)
