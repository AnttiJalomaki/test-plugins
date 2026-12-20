---
name: valkey-knowledge-patch
description: Use when working with Valkey version-specific commands, cluster operations, security, persistence, scripting, or tooling.
---

# Valkey knowledge patch

## References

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

## Release changes and deprecations

### Revoked 8.0.8 release
Version boundary: Changed in 8.0.9

8.0.8 was revoked because its tag points outside the 8.0 release branch. Users should upgrade directly from 8.0.7 to 8.0.9.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Restored command recommendations
Version boundary: Changed in 9.0.0

Valkey reversed the deprecation of 25 commands and restored their recommended status.

Source: <https://valkey.io/blog/introducing-valkey-9>

### Compatibility rules

- [RDB and RESTORE payload validation](references/persistence-and-replication.md#rdb-and-restore-payload-validation)
- [Required FIELDS keyword for hash expiration commands](references/hashes-and-paths.md#required-fields-keyword-for-hash-expiration-commands) and [HGETDEL syntax validation](references/hashes-and-paths.md#hgetdel-syntax-validation)
- [COMMAND INFO in RESP3](references/operations-and-observability.md#command-info-in-resp3) and [LATENCY LATEST response fields](references/operations-and-observability.md#latency-latest-response-fields)
- [Lua scripting module](references/modules-and-scripting.md#lua-scripting-module)
- [TLS configuration validation](references/security-and-acl.md#tls-configuration-validation)

## Common workflows

- [Conditional string writes and deletes](references/strings-and-transactions.md#conditional-string-writes-and-deletes) and [MSETEX atomic writes with expiration](references/strings-and-transactions.md#msetex-atomic-writes-with-expiration)
- [Set and inspect individual hash-field TTLs](references/hashes-and-paths.md#set-and-inspect-individual-hash-field-ttls) and [Set or refresh TTLs while writing or reading fields](references/hashes-and-paths.md#set-or-refresh-ttls-while-writing-or-reading-fields)
- [Numbered databases in cluster mode](references/cluster-and-databases.md#numbered-databases-in-cluster-mode) and [CLUSTERSCAN cursors and slot routing](references/cluster-and-databases.md#clusterscan-cursors-and-slot-routing)
- [Start an atomic slot migration](references/slot-migration.md#start-an-atomic-slot-migration) and [Query migration status](references/slot-migration.md#query-migration-status)
- [Database-level ACLs](references/security-and-acl.md#database-level-acls) and [TLS certificate rotation and authentication](references/security-and-acl.md#tls-certificate-rotation-and-authentication)
- [Log formats and timestamps](references/operations-and-observability.md#log-formats-and-timestamps) and [JSON server logs](references/operations-and-observability.md#json-server-logs)
