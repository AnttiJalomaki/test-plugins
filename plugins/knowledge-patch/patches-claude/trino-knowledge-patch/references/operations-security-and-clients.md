# Operations, Security, and Clients

Load the sections relevant to the task. Batch attributions identify when each change applies; related migrations keep their earlier and later behavior together.

## Catalog lifecycle and node discovery

### Protected system catalog (475)

Trino rejects `DROP CATALOG system`.

### Mixed-case catalog and schema names (476)

Dynamic catalogs can have mixed-case names. Clients can also supply session catalog and schema names containing uppercase letters without triggering the prior query failures.

### Catalog visibility and failed catalog removal

**477 — Catalog visibility.**

`system.metadata.catalogs` lists only catalogs that loaded successfully.

**478 — Catalogs that fail to load.**

`system.metadata.catalogs` now includes catalogs that failed to load. Use `DROP CATALOG` to remove one of these catalogs.

### DNS node discovery (477)

Configuration for `discovery.type=dns` is simpler in Kubernetes-style deployments that publish DNS names for all workers.

### Plugin directories (478)

Trino can load plugins from more than one directory.

### System catalog queries during catalog drops (480-update-2)

Queries against the `system` catalog can run while other catalogs are being dropped. In earlier releases, this overlap could cause spurious query failures. [#28017](https://github.com/trinodb/trino/issues/28017)

### Session metadata with failed catalogs (483-update-2)

`SHOW SESSION` and similar metadata queries can complete when a catalog fails to load. [#30086](https://github.com/trinodb/trino/issues/30086)

## Resource groups and query limits

### Resource group identity selectors (473-474)

File-based resource group selectors can match the original session user with `originalUser` and the authenticated user with `authenticatedUser`. This selector routes matching queries to an existing `global` group.

```json
{
  "originalUser": "^alice$",
  "authenticatedUser": "^alice$",
  "group": "global"
}
```

### Resource group database migrations (476)

To manage the resource group database schema yourself, disable automatic migrations in the database resource group manager configuration.

```properties
resource-groups.db-migrations-enabled=false
```

### Optional resource group soft memory limit (476)

Resource group definitions can omit the soft memory limit.

### Resource group scan tracking (477)

Resource groups track the amount of data physically scanned by their queries.

### Resource group selection by query text (479)

Set `queryText` to a regular expression in a resource group selector. This selector matches query text beginning with `SELECT` and routes it to the `global` group.

```json
{"queryText": "(?is)^SELECT\\b.*", "group": "global"}
```

### Database resource groups across environments (2026-10-trino-release-notes)

Set the database resource group or selector `environment` to SQL `NULL` to match every environment. [#30873](https://github.com/trinodb/trino/issues/30873)

### Heap-relative memory limits (476)

Set `query.max-memory-per-node` and `memory.heap-headroom-per-node` as percentages of the maximum JVM heap in the server configuration.

```properties
query.max-memory-per-node=25%
memory.heap-headroom-per-node=30%
```

### Per-query physical write limit (477)

Set `query.max-write-physical-size` in server configuration or set `query_max_write_physical_size` for the session to limit the physical data a query can write.

```sql
SET SESSION query_max_write_physical_size = '10GB';
```

### Table writer memory (480)

Set `task.scale-writers.max-writer-memory-percentage` in the server configuration to cap the share of memory used for table writes.

### Query output size limit (2026-10-trino-release-notes)

Set `query.max-output-data-size=1GB` to cap the amount of output data a query can produce. [#30615](https://github.com/trinodb/trino/issues/30615)

### Join reordering limit (2026-10-trino-release-notes)

`optimizer.max-reordered-joins` and its `max_reordered_joins` session property now accept at most `62`. [#31261](https://github.com/trinodb/trino/issues/31261)

## Fault-tolerant execution and exchange storage

### S3 Express for fault-tolerant execution (469)

Fault-tolerant execution can use S3 Express storage now that recursive deletes work.

### HDFS exchange directory validation (470)

For fault-tolerant exchange storage on HDFS-like file systems, set this exchange manager property to skip directory URI scheme validation.

```properties
exchange.hdfs.skip-directory-scheme-validation=true
```

### S3-compatible fault-tolerant exchange storage (470-update-2)

Release 470 improves compatibility with S3-compatible object stores used for fault-tolerant exchange storage.

### Azure workload identity for fault-tolerant exchanges (471)

Fault-tolerant execution can use an exchange manager backed by Azure Storage with workload identity.

### Allowed retry policies (478)

Set `retry-policy.allowed` in the server configuration to restrict the retry policies users can select. For example, allow only `NONE`.

```properties
retry-policy.allowed=NONE
```

### Exchange manager configuration location (479)

You can specify the path to the exchange manager configuration file when deploying Trino.

### Vectorized serialization for remote exchanges (479-update-2)

Remote exchanges can use experimental vectorized serialization on newer CPUs such as Graviton 3, Skylake, Ice Lake, and Zen 4 or later. Disable it in the server configuration with the following setting. [#27426](https://github.com/trinodb/trino/issues/27426)

```properties
exchange.experimental.vectorized-serde.enabled=false
```

### Azure-backed queries (480-update-2)

Release 480 fixes query failures with the Azure exchange manager and with Azure file-system access in Delta Lake, Hive, Hudi, and Iceberg. [#28058](https://github.com/trinodb/trino/issues/28058)

### Azure exchange storage with hierarchical namespaces (481-update-2)

Release 481 improves file system exchange compatibility with Azure storage containers that have a hierarchical namespace enabled. [#29042](https://github.com/trinodb/trino/issues/29042)

### Query progress in fault-tolerant execution (482-update-2)

Release 482 fixes query progress being reported as `NaN` under fault-tolerant execution. [#29791](https://github.com/trinodb/trino/issues/29791)

### Azure exchange connection pooling (483)

Configure the HTTP pool for Azure exchange storage with `exchange.azure.max-connections`, `exchange.azure.pending-acquire-max-count`, and `exchange.azure.connection-acquisition-timeout`.

### Lost spooled exchange data (2026-10-trino-release-notes)

With `retry-policy=TASK`, loss of spooled exchange data fails the query after a single task retry. [#31336](https://github.com/trinodb/trino/issues/31336)

## Authentication, authorization, and access control

### Ranger custom XML configuration (471)

The Ranger access control plugin loads the custom XML files specified in `access-control.properties` during initialization.

### LDAP group provider (473)

Use the LDAP group provider to resolve user group memberships from an LDAP directory for access control.

### Column masks on views (473)

Column masks apply to view columns with uppercase letters in their names.

### Role grants with impersonation (475)

Access checks with impersonation honor permissions granted through a role.

### Object authorization metadata (477)

Inspect authorization for tables, schemas, and functions in `system.metadata.tables_authorization`, `system.metadata.schemas_authorization`, and `system.metadata.functions_authorization`, respectively.

### Group grants during session authorization (477)

Access checks honor group grants for the identity selected by `SET SESSION AUTHORIZATION`.

### Query ID in OPA requests (478)

Trino passes `queryId` to the Open Policy Agent authorizer so policies can identify the query being authorized.

### Automatic internal TLS certificates (479)

With node discovery set to `ANNOUNCE`, Trino automatically generates TLS certificates for internal cluster communication.

### JWKS request headers (482)

Requests for JWKS used in JWT authentication and OAuth 2.0 token validation now include a `User-Agent` header.

### OAuth single sign-on domain restriction (483)

Set `http-server.authentication.oauth2.domain-hint` to restrict OAuth 2.0 single sign-on to accounts from a specific domain.

### Case-sensitive user principals (2026-10-trino-release-notes)

`GRANT`, `REVOKE`, `SET AUTHORIZATION`, and `CREATE SCHEMA` preserve user name case and compare it case-sensitively with the authenticated user. Match the user's authenticated spelling, such as `Alice`, and use lowercase role names. [#30567](https://github.com/trinodb/trino/issues/30567)

### User placeholders in file-based access control (2026-10-trino-release-notes)

Use `{user}` in the `catalog`, `schema`, or `table` patterns of file-based access rules to match names based on the user. [#31205](https://github.com/trinodb/trino/issues/31205)

### Extra credentials in Open Policy Agent requests (2026-10-trino-release-notes)

List the extra credential keys to forward to Open Policy Agent in `opa.identity.extra-credentials-keys`, for example `opa.identity.extra-credentials-keys=tenant`. [#29302](https://github.com/trinodb/trino/issues/29302)

## Query metrics, plans, lineage, and logging

### Blocked-query metric (470)

Monitor blocked queries with the `blockedQueries` JMX metric.

### JMX metrics across coordinator and workers (470)

The JMX connector returns metrics that were previously omitted when coordinator and worker MBeans differed.

### Split metrics in `EXPLAIN ANALYZE` (471)

`EXPLAIN ANALYZE` reports the split count and total split distribution time.

### JSON console logging (471)

Set this server property to emit console logs in JSON format.

```properties
log.console-format=JSON
```

### Event listener input metrics (475)

Query event listeners receive additional metrics for the tables a query reads.

### Dynamic filter statistics (475)

Event listeners can read dynamic filter statistics from `QueryCompletedEvent`.

### Inline session properties in `EXPLAIN` (475)

`EXPLAIN` honors the inline session properties of the query it explains.

```sql
EXPLAIN
WITH SESSION query_max_execution_time = '10m'
SELECT 1;
```

### OpenTelemetry trace export over HTTP (475)

Set this server property to send OpenTelemetry traces over HTTP with protobuf encoding.

```properties
tracing.exporter.protocol=http/protobuf
```

### Task input metrics (477)

`system.runtime.tasks` adds `internal_network_input_bytes` and drops `raw_input_bytes` and `raw_input_rows`. Update queries and dashboards that select the dropped columns.

### Column lineage for `UNNEST` (478)

Column lineage now includes source columns referenced in `UNNEST` expressions.

### Plans used by `EXPLAIN ANALYZE` (478)

`EXPLAIN ANALYZE` executes the same plan Trino would use to run the query directly.

### Event listener finishing duration (479)

Query event listeners now receive the time a query spent in the `FINISHING` state.

### Output-column lineage for `SELECT` (479)

Column lineage now traces output columns from standalone `SELECT` queries back to their source columns.

### `EXPLAIN` plan types deprecated (479)

`EXPLAIN (TYPE LOGICAL)` and `EXPLAIN (TYPE DISTRIBUTED)` are deprecated. Use plain `EXPLAIN`.

### `EXPLAIN (TYPE IO)` with non-castable types (479-update-2)

`EXPLAIN (TYPE IO)` can now report input and output information for a query whose `WHERE` clause involves a type that cannot be cast to `varchar`. [#27433](https://github.com/trinodb/trino/issues/27433)

### Cluster status (480)

Scrape `/metrics` for coordinator and worker counts. The preview Web UI displays cluster status in its header.

### Connector split metrics in query events (481)

Read connector split source metrics through `io.trino.spi.eventlistener.QueryInputMetadata#connectorMetrics`.

### Recursive CTE column lineage (482-update-2)

Column lineage now correctly tracks output columns in recursive common table expressions that use column aliases. [#29304](https://github.com/trinodb/trino/issues/29304)

### Procedure output metrics (2026-10-trino-release-notes)

Procedures invoked with `CALL` can return execution metrics, including data files added by Iceberg `migrate` and statistics files removed by Iceberg `drop_extended_stats`. Delta Lake's `optimize` table procedure reports execution metrics, and the SPI supports procedure returns of `Map<String, Long>`. [#30749](https://github.com/trinodb/trino/issues/30749) [#30768](https://github.com/trinodb/trino/issues/30768) [#28999](https://github.com/trinodb/trino/issues/28999)

## Event listener configuration

### Kafka event listener client configuration (476)

Replace `kafka-event-listener.client-config-overrides` with a separate Kafka client configuration file and point the event listener to it.

```properties
kafka-event-listener.config.resources=/etc/trino/kafka-client.properties
```

### HTTP event delivery method (477)

Choose the HTTP method used to send events by setting `http-event-listener.connect-http-method=PUT` in the HTTP event listener configuration.

### Kafka event listener request and batch sizes (477)

Set `kafka-event-listener.max-request-size` and `kafka-event-listener.batch-size` in the listener configuration to control the producer's request and batch sizes.

### MySQL event listener initialization failures (477)

Set `mysql-event-listener.terminate-on-initialization-failure=false` to let the server start when the MySQL event listener fails to initialize.

### OpenLineage event fields (477)

The `trino_query_context` facet includes user identifiers, and the `trino_metadata` facet includes `query_id`.

### OpenLineage job facet naming (477)

Set `openlineage-event-listener.job.name-format` to customize the job facet name.

## Client spooling and result delivery

### Spooling protocol session settings (469)

The spooling client protocol can be configured through session properties.

### Spooling with private certificate chains (469-update-2)

The JDBC driver and CLI can use the spooling protocol with clusters that use their own certificate chain.

### JDBC and CLI result deserialization (469-update-2)

The JDBC driver and CLI can deserialize query results containing `SetDigest`, `BingTile`, and `Color` values.

### JDBC and CLI result fetching (475)

The JDBC driver and CLI avoid canceling a query while the client fetches its results.

### Partitioned spooling layout (479-update-2)

Release 479 fixes configuration of the partitioned storage layout for the spooling protocol. [#27247](https://github.com/trinodb/trino/issues/27247)

### Spooling connector-defined types (482-update-2)

The spooling protocol can serialize result columns with custom types supplied by connectors. [#29711](https://github.com/trinodb/trino/issues/29711)

### Spooling results with variable row sizes (483-update-2)

The spooling protocol can return results whose row sizes vary widely in cases that previously failed. [#30112](https://github.com/trinodb/trino/issues/30112)

## JDBC connections, authentication, and type handling

### JDBC query statistics (469)

`io.trino.jdbc.QueryStats` exposes `planningTimeMillis`, `analysisTimeMillis`, `finishingTimeMillis`, `physicalInputBytes`, `physicalWrittenBytes`, `internalNetworkInputBytes`, and `physicalInputTimeMillis`.

### JDBC connection validation (469)

`Connection.isValid(int)` checks the connection and credentials. Enable the new `validateConnection` connection property with a JDBC URL such as `jdbc:trino://trino.example:8080?validateConnection=true`.

### JDBC data sources (472)

The JDBC driver provides a `javax.sql.DataSource` implementation for applications that obtain JDBC connections through a data source.

### JDBC roles across session authorization changes (472)

The JDBC driver preserves roles when executing `SET SESSION AUTHORIZATION` or `RESET SESSION AUTHORIZATION`.

### Custom HTTP headers in clients (479)

Use the JDBC connection option `extraHeaders` or the CLI flag `--extra-header` to send custom HTTP headers with client requests.

### JDBC column class metadata (480)

`ResultSetMetaData.getColumnClassName` now returns corrected class names for `map`, `row`, `time with time zone`, `timestamp with time zone`, `varbinary`, and `null`.

### JDBC external authentication token cache (481)

Set `externalAuthenticationTokenCache=SYSTEM` in the JDBC connection properties to persist external authentication tokens in `~/.trino/` for reuse across client processes.

### JDBC OAuth2 token refresh (481)

JDBC connections using `accessToken` refresh OAuth2 tokens transparently when the server has `http-server.authentication.oauth2.refresh-tokens=true`.

### Scientific notation in JDBC decimal binding (481-update-2)

JDBC's `setBigDecimal()` now accepts values whose `BigDecimal.toString()` uses scientific notation, such as `0E-10`. [#23523](https://github.com/trinodb/trino/issues/23523)

### JDBC result read errors (483-update-2)

The JDBC driver reports errors encountered while reading results that could previously leave a query hanging indefinitely. [#30007](https://github.com/trinodb/trino/issues/30007)

### OAuth 2.0 client credentials (2026-10-trino-release-notes)

The server includes the token endpoint and scope in the `WWW-Authenticate` challenge for the client credentials flow. The JDBC parameters are `oauth2ClientId`, `oauth2ClientSecret`, `oauth2TokenEndpoint`, and `oauth2Scope`, with CLI equivalents `--oauth2-client-id`, `--oauth2-client-secret`, `--oauth2-token-endpoint`, and `--oauth2-scope`. [#15836](https://github.com/trinodb/trino/issues/15836)

### JDBC temporal getter exceptions (2026-10-trino-release-notes)

`ResultSet.getTime()` and `getTimestamp()` now throw `SQLException` for columns of incompatible types. [#5315](https://github.com/trinodb/trino/issues/5315)

## CLI and Web UI

### Web UI filtering by client tags (469)

Filter the Web UI query list by the client tags attached to queries.

### Preview Web UI query inspection (477)

The preview Web UI includes views for query details, JSON, references, stages, and live plan flow.

### CLI query history navigation (477)

Use Alt+↑ and Alt+↓ to navigate query history in the CLI.

### CLI TLS with single-label hostnames (479-update-2)

The CLI can now connect over TLS using a single-label server hostname such as `coordinator`. [#27478](https://github.com/trinodb/trino/issues/27478)

### Preview UI query controls (482)

Use the preview Web UI to cancel or preempt a running query.

### Web UI routes (483)

The redesigned UI moves from `/ui/preview` to `/ui`. Set `web-ui.legacy.enabled=true` to serve the previous UI at `/ui/legacy`, which is disabled by default.

### CLI output themes (483)

Use the CLI option `--theme` to select colorized output.

### Web UI query sorting (483-update-2)

Sort the query list by progress in the Web UI. [#30350](https://github.com/trinodb/trino/issues/30350)
