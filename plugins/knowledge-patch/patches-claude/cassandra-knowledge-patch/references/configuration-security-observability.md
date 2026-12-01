# Configuration, Security, and Observability

## Authorization, passwords, and extension validation

### Parameters for `CassandraCIDRAuthorizer` (5.0.3)

`CassandraCIDRAuthorizer` accepts parameters in its authorizer configuration.

### Grants on virtual system keyspaces (5.0.5)

Roles can receive grants on `system_views` and `system_virtual_schema`. These statements give an existing `monitoring` role read access to both keyspaces.

```sql
GRANT SELECT ON KEYSPACE system_views TO monitoring;
GRANT SELECT ON KEYSPACE system_virtual_schema TO monitoring;
```

### Identity binding for superuser roles (5.0.7)

Regular users cannot bind an identity to a superuser role.

### Password change rate limiting (5.0.7)

Cassandra rate-limits password changes. Automated rotations that submit changes in quick succession can hit the limit.

### Password redaction in CQL (4.0.21)

Cassandra masks passwords in CQL statement text that the password obfuscator previously missed.

### Type validation for configured extensions (4.0.21)

Cassandra checks that a reflectively loaded extension class is assignable to the expected type before initializing it.

## Configuration files and the settings virtual table

### Uncommented settings in the default YAML (5.0.4)

Downstream tooling can parse the default `cassandra.yaml` after uncommenting the affected settings.

### JSON values in `system_views.settings` (5.0.6)

Cassandra serializes complex settings as JSON in `system_views.settings`, so clients can parse those values as JSON.

### Redaction in `system_views.settings` (5.0.6)

Cassandra redacts security-sensitive information in the `system_views.settings` virtual table.

### Configuration coverage in `system_views.settings` (5.0.7)

The settings virtual table now includes previously omitted configuration entries for backward compatibility.

### Non-string keys in `system_views.settings` (5.0.9)

Queries against `system_views.settings` succeed when a setting contains non-string keys.

## Disk usage and guardrails

### Disk usage limit on first boot (5.0.5)

A node can start for the first time with `data_disk_usage_max_disk_size` set before its data directory has been created.

### Guardrail configuration through `nodetool` (5.0.5)

Use `nodetool getguardrailsconfig` to read the node’s guardrail configuration and `nodetool setguardrailsconfig` to update it.

### Disabling a tripped disk usage guardrail (5.0.7)

You can disable the disk usage guardrail even after disk usage reaches its failure threshold.

## JMX and nodetool diagnostics

### StorageService JMX during bootstrap (5.0.5)

The `StorageService` MBean is available through JMX while a node is bootstrapping.

### Prepared-statement invalidation through JMX (5.0.6)

Invoke `dropPreparedStatements` on the `StorageService` MBean to invalidate prepared statements on the node.

### Per-IP native connection limit through JMX (5.0.6)

The `StorageProxyMBean` exposes `NativeTransportMaxConcurrentConnectionsPerIp`, the node's native-protocol connection limit per client IP address.

### SAI metrics in `nodetool tablestats` (5.0.3)

Run `nodetool tablestats` to see selected Storage-Attached Indexing (SAI) state and query-performance metrics alongside table statistics.

### Direct memory in `nodetool gcstats` (5.0.7)

The direct-memory statistic in `nodetool gcstats` now reports usage correctly.

## Audit, query, and exception logging

### Startup validation of audit logging (5.0.3)

Cassandra sanitizes and validates `audit_logging_options` during startup.

### Optional suppression of legacy-protocol exception logging (5.0.4)

Cassandra can suppress exception logging when it encounters an invalid legacy-protocol magic value.

### Null tombstones in full query logging (5.0.4)

Full query logging (FQL) supports batch statements with null column values that represent tombstones.

### Heap dumps for handled exceptions (5.0.7)

Cassandra skips heap dump generation for handled exceptions.
