# REST and catalogs

## REST endpoint discovery, protocol, and table loads

### Existence checks and endpoint discovery

(1.9.0) The REST catalog's default endpoint set omits namespace, table, and view `HEAD` endpoints. Servers that support those endpoints can advertise them explicitly.

(1.8.1) When a REST catalog omits the corresponding `HEAD` endpoint, Iceberg uses `GET` to check whether a namespace, table, or view exists. [#12328](https://github.com/apache/iceberg/pull/12328)

(python-0.11.0) PyIceberg checks requested operations against the endpoints advertised in the REST catalog's `ConfigResponse` and reports unsupported operations. If the server omits the endpoint field, PyIceberg uses the default endpoint set. [#2848](https://github.com/apache/iceberg-python/pull/2848)

### Nullable HTTP request base URI

(apache-iceberg-1.9.0-github-releases) `HTTPRequest.baseUri()` can return `null`. Code that consumes the base URI must handle its absence. [#12556](https://github.com/apache/iceberg/pull/12556)

### REST table metadata location

(apache-iceberg-1.10.0-github-releases) REST clients must allow `metadata-location` to be null in a `LoadTableResult`. [#13904](https://github.com/apache/iceberg/pull/13904)

### Missing REST warehouses

(1.11.0) A REST catalog can return HTTP 404 from `/v1/config` for a missing warehouse. The Java client handles that response as a missing warehouse. [#16059](https://github.com/apache/iceberg/pull/16059)

### Freshness-aware table loads and ETags

(1.11.0) The REST catalog supports freshness-aware table loads when a client already has table metadata. [#14398](https://github.com/apache/iceberg/pull/14398)

(1.11.0-guides) A conditional table load can return HTTP 304, in which case the client can reuse its cached table metadata. A `CommitTableResponse` can also return an ETag for the committed metadata. [#14398](https://github.com/apache/iceberg/pull/14398) [#14760](https://github.com/apache/iceberg/pull/14760)

### REST table dependency metadata

(1.11.0-guides) A table load can return `referenced-by`, which lists views and other objects that depend on the table. [#13810](https://github.com/apache/iceberg/pull/13810)

### Contextual REST table loads

(2026-09-apache-iceberg-release-notes) The Java API adds contextual load operations and the REST table-load contract supports finer-grained read restrictions. The Java REST client sends the referencing view chain when loading a table through views. [#15895](https://github.com/apache/iceberg/pull/15895) [#13879](https://github.com/apache/iceberg/pull/13879) [#18015](https://github.com/apache/iceberg/pull/18015)

### REST catalog labels

(2026-09-apache-iceberg-release-notes) REST table and view loads can return catalog-defined metadata in `labels`. On a loaded Java table, catalog labels are exposed through `SupportsLabels`. [#15750](https://github.com/apache/iceberg/pull/15750) [#18045](https://github.com/apache/iceberg/pull/18045) [#18046](https://github.com/apache/iceberg/pull/18046)

### REST namespace separator

(1.11.0-guides) A REST catalog can advertise its namespace separator through `/v1/config`. Clients should honor that separator when encoding multipart namespaces. [#14448](https://github.com/apache/iceberg/pull/14448)

### REST path encoding

(2026-09-apache-iceberg-release-notes) The Java REST client percent-encodes path segments according to RFC 3986. Deprecated REST namespace encoding helpers have been removed. [#15989](https://github.com/apache/iceberg/pull/15989) [#17697](https://github.com/apache/iceberg/pull/17697)

### PyIceberg: REST client version header

(python-0.11.0) PyIceberg sends its client version in the `X-Client-Version` header on REST catalog requests. [#2910](https://github.com/apache/iceberg-python/pull/2910)

### PyIceberg: REST namespaces

(python-0.11.0) PyIceberg's REST catalog supports a configurable separator for multipart namespaces. Use `namespace_exists` to check for a namespace directly. [#2826](https://github.com/apache/iceberg-python/pull/2826) [#2972](https://github.com/apache/iceberg-python/pull/2972)

## REST retries, commit outcomes, and extensions

### HTTP retry rules and idempotency

(apache-iceberg-1.9.2-github-releases) The REST client no longer retries requests automatically after an HTTP `502 Bad Gateway` or `504 Gateway Timeout` response. [#13461](https://github.com/apache/iceberg/pull/13461)

(1.10.0) The REST specification marks HTTP `503 Service Unavailable` as non-retryable. The Java client allows retries for idempotent requests on eligible response codes. [#13619](https://github.com/apache/iceberg/pull/13619) [#13449](https://github.com/apache/iceberg/pull/13449)

(1.11.0-guides) Send an `Idempotency-Key` header for a mutating REST catalog request and reuse the same key when retrying that operation. This lets a supporting server deduplicate retries of commits, creates, and drops. [#14740](https://github.com/apache/iceberg/pull/14740)

(apache-iceberg-1.11.0-github-releases) `ConfigResponse` can advertise `idempotency-key-lifetime`, the period during which a retry can rely on the server recognizing a previously used key. [#14649](https://github.com/apache/iceberg/pull/14649)

(2026-09-apache-iceberg-release-notes) The Java client retries requests carrying an `Idempotency-Key` on eligible errors. Remote scan-plan polling has a separate retry setting in addition to its timeout. [#17947](https://github.com/apache/iceberg/pull/17947) [#17846](https://github.com/apache/iceberg/pull/17846)

### CREATE transactions that return HTTP 503

(apache-iceberg-1.10.2-github-releases) When a CREATE transaction returns HTTP 503, Iceberg leaves the transaction's files in place because the commit outcome may be unknown. Check whether the table was created before retrying or removing the files. [#15662](https://github.com/apache/iceberg/pull/15662)

### Individual snapshot changes in commit updates

(apache-iceberg-1.9.1-github-releases) Iceberg 1.9.1 temporarily restores sending snapshot changes individually in table metadata updates. A commit that adds multiple snapshots can carry a separate change for each snapshot. [#13100](https://github.com/apache/iceberg/pull/13100)

### REST snapshot-reference assertions

(apache-iceberg-1.10.0-github-releases) Include the `snapshot-id` field when serializing an `AssertRefSnapshotId` requirement. [#13902](https://github.com/apache/iceberg/pull/13902)

### REST client configuration

(1.10.0) The REST client supports an HTTP proxy, configurable TLS settings, and a custom user-agent. OAuth token refresh can be configured to skip token exchange. [#12406](https://github.com/apache/iceberg/pull/12406) [#13190](https://github.com/apache/iceberg/pull/13190) [#13234](https://github.com/apache/iceberg/pull/13234) [#13809](https://github.com/apache/iceberg/pull/13809)

### Custom REST catalog operations

(1.11.0) Java integrations extending `RESTCatalog` can supply custom table and view operations. [#14465](https://github.com/apache/iceberg/pull/14465)

### Asynchronous REST metrics

(1.10.0) The REST catalog reports metrics asynchronously, so completion of the table operation can precede delivery of its metrics. [#13507](https://github.com/apache/iceberg/pull/13507)

## Remote scan planning and scan credentials

### REST scan-planning models

(1.10.0) REST integration code can use the Java request and response models and parsers for scan planning. [#13004](https://github.com/apache/iceberg/pull/13004)

### REST scan planning scope and mode

(1.11.0-guides) Remote planning covers incremental scans for Structured Streaming and metadata tables such as `history` and `snapshots`. The catalog can advertise a preferred `scan-planning-mode` in the `LoadTableResult` config, and individual tables can override the catalog-level mode. [#14661](https://github.com/apache/iceberg/pull/14661) [#14881](https://github.com/apache/iceberg/pull/14881) [#14867](https://github.com/apache/iceberg/pull/14867) [#15572](https://github.com/apache/iceberg/pull/15572)

### REST scan filters and plan status

(apache-iceberg-1.10.1-github-releases) Use the OpenAPI representations for the filter in `PlanTableScanRequest` and for the plan status in scan-planning responses. [#14658](https://github.com/apache/iceberg/pull/14658) [#14643](https://github.com/apache/iceberg/pull/14643)

### REST expression representation

(2026-09-apache-iceberg-release-notes) The REST OpenAPI expression schema follows the new Iceberg expression specification. Use that representation when exchanging filter expressions with a REST catalog. [#16652](https://github.com/apache/iceberg/pull/16652) [#17138](https://github.com/apache/iceberg/pull/17138)

### Delete-file references in REST scan tasks

(apache-iceberg-1.10.1-github-releases) A REST file scan task can carry an empty list of delete-file references. Serialization also preserves tasks with multiple delete-file references. [#14568](https://github.com/apache/iceberg/pull/14568) [#14573](https://github.com/apache/iceberg/pull/14573)

### REST scan row-count hint

(apache-iceberg-1.11.0-github-releases) Set `min-rows-requested` in `PlanTableScanRequest` to communicate the minimum number of rows the plan should cover. The caller applies any upper limit to the results it reads. [#14565](https://github.com/apache/iceberg/pull/14565) [#14614](https://github.com/apache/iceberg/pull/14614)

### REST scan plan identifiers

(apache-iceberg-1.11.0-github-releases) A submitted scan plan and a `CompletedPlanningWithIDResult` both require `plan-id`. A request to cancel an unknown plan can return `NoSuchPlanId`. [#14626](https://github.com/apache/iceberg/pull/14626) [#14631](https://github.com/apache/iceberg/pull/14631) [#14796](https://github.com/apache/iceberg/pull/14796)

### Storage credentials and scan-scoped refresh

(1.11.0-guides) Set `include-credentials` to `true` when requesting a remote scan plan. `PlanTableScanResponse` and `FetchPlanningResultResponse` can then carry the storage credentials needed to read the planned files. [#15524](https://github.com/apache/iceberg/pull/15524)

(apache-iceberg-1.11.0-github-releases) Send the access-delegation header on planning calls that request vended credentials. The credentials endpoint accepts the `planId` query parameter so a refresh can request credentials for the original scan plan. [#14781](https://github.com/apache/iceberg/pull/14781) [#14519](https://github.com/apache/iceberg/pull/14519) [#14767](https://github.com/apache/iceberg/pull/14767)

### REST scan-plan polling timeout

(apache-iceberg-1.11.0-github-releases) The Java REST client can configure how long to poll for a remote scan plan before timing out. [#15863](https://github.com/apache/iceberg/pull/15863)

### PyIceberg: Synchronous REST scan planning

(python-0.11.0) A REST catalog can plan PyIceberg table scans server-side and return file scan tasks for the client to read. PyIceberg 0.11.0 supports synchronous planning only. [#2864](https://github.com/apache/iceberg-python/pull/2864)

### C++: REST scan planning

(cpp-0.3.0) The C++ REST catalog integration supports the endpoints for planning scans on the server. [#614](https://github.com/apache/iceberg-cpp/pull/614)

## Registration, creation, and metadata updates

### Table registration and overwrite

(apache-iceberg-1.9.0-github-releases) The REST table registration request supports an `overwrite` option for replacing an existing registration. [#12239](https://github.com/apache/iceberg/pull/12239)

(1.11.0) The Java catalog API supports an overwrite-aware table registration, allowing callers to replace an existing registration. [#15525](https://github.com/apache/iceberg/pull/15525)

### REST table creation properties

(apache-iceberg-1.9.0-github-releases) REST table creation applies the catalog's `table-default` and `table-override` settings. Explicit table properties take precedence over defaults, and overrides enforce the catalog's values. [#11646](https://github.com/apache/iceberg/pull/11646) [#12548](https://github.com/apache/iceberg/pull/12548)

### Unique catalog-assigned table locations

(1.11.0) A catalog property enables unique generated table locations, so a table name can be reused with a different storage path. [#12892](https://github.com/apache/iceberg/pull/12892)

### REST table unregistration

(2026-09-apache-iceberg-release-notes) The REST spec defines a dedicated endpoint to remove a table's registration while retaining its files. [#16400](https://github.com/apache/iceberg/pull/16400)

### Snapshot history after REST table replacement

(official-releases) Iceberg 1.7.2 fixes missing prior snapshot history after `CREATE OR REPLACE TABLE` through a REST catalog. [#11777](https://github.com/apache/iceberg/issues/11777)

### REST partition-spec removal

(official-releases) Iceberg 1.7.0 adds `RemovePartitionSpecsUpdate` to the REST update model so a table commit can express removal of partition specs. [#10846](https://github.com/apache/iceberg/pull/10846)

### Schema cleanup during snapshot expiration

(apache-iceberg-1.9.0-github-releases) Expiring snapshots can remove unused schema definitions from table metadata. The REST update model adds `RemoveSchemas` to represent schema removal. [#12089](https://github.com/apache/iceberg/pull/12089) [#12022](https://github.com/apache/iceberg/pull/12022)

### Partition statistics in REST commits

(1.11.0-guides) Use `SetPartitionStatisticsUpdate` and `RemovePartitionStatisticsUpdate` as members of the `TableUpdate` union to manage partition statistics through normal REST commits. [#14957](https://github.com/apache/iceberg/pull/14957)

### REST row-lineage updates

(1.10.0) REST adds row-lineage fields and removes the separate update that enabled row lineage. Producers of format-v3 REST commits should rely on the format version to enable lineage. [#13010](https://github.com/apache/iceberg/pull/13010) [#12986](https://github.com/apache/iceberg/pull/12986)

### C++ REST operations and snapshot loading

(cpp-0.2.0) The C++ REST catalog client supports namespace operations and can create, load, list, update, and drop tables. It also supports staged table creation. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#rest-catalog)

(cpp-0.3.0) The C++ REST catalog supports a snapshot loading mode to control which snapshots are loaded with a table. [#543](https://github.com/apache/iceberg-cpp/pull/543)

(cpp-0.3.0) The C++ REST catalog supports namespace separators when encoding multipart namespace names. [#617](https://github.com/apache/iceberg-cpp/pull/617)

### Go: Staged REST table creation

(go-0.5.0) The Go REST catalog supports staged table creation. Build `catalog.CreateTableCfg` with `catalog.NewCreateTableCfg()` and its `With*` methods when migrating composite literals that set fields now promoted from the embedded configuration. [#754](https://github.com/apache/iceberg-go/pull/754)

### Go: REST namespace pagination

(go-0.5.0) `ListNamespaces` now supports paginated REST responses. [#694](https://github.com/apache/iceberg-go/pull/694)

### Go: REST table rename responses

(go-0.5.0) The Go REST catalog accepts `204 No Content` as a successful table rename response. [#633](https://github.com/apache/iceberg-go/pull/633)

### Go: REST multi-table commits

(go-0.6.0) Use the `TransactionalCatalog` interface to commit changes to multiple tables through the REST catalog. [#787](https://github.com/apache/iceberg-go/pull/787)

## Namespaces, views, and catalog functions

### Nonempty namespaces in REST

(apache-iceberg-1.9.0-github-releases) Dropping a nonempty namespace through REST reports `NamespaceNotEmptyException`. [#12518](https://github.com/apache/iceberg/pull/12518) [#12505](https://github.com/apache/iceberg/pull/12505)

### Dropping namespaces that contain views

(apache-iceberg-1.10.1-github-releases) A namespace that contains views cannot be dropped, even if it contains no tables. Drop its views before dropping the namespace. [#14456](https://github.com/apache/iceberg/pull/14456)

### Catalog view property overrides

(1.9.0) Catalogs can enforce view properties through `view-override` settings.

### Current view version retention

(apache-iceberg-1.7.2-github-releases) View version expiration preserves the current version even when it would otherwise be eligible for expiration.

### Timestamps for reactivated view versions

(apache-iceberg-1.9.1-github-releases) When an existing view version becomes current again, its version history records the time of reactivation. [#12821](https://github.com/apache/iceberg/pull/12821)

### View registration

(1.11.0) Use the view catalog's `registerView` API to register an existing view. The REST catalog implements view registration. [#14868](https://github.com/apache/iceberg/pull/14868) [#14870](https://github.com/apache/iceberg/pull/14870)

(1.11.0-guides) The optional `/register-view` endpoint registers a view from its metadata location and can be authorized as a separate catalog capability. [#14869](https://github.com/apache/iceberg/pull/14869)

### Custom view locations

(apache-iceberg-1.11.0-github-releases) Use `location` when specifying a custom view location. Java catalog subclasses can override the view location. [#14212](https://github.com/apache/iceberg/pull/14212) [#14653](https://github.com/apache/iceberg/pull/14653)

### Go: View metadata and REST catalog operations

(go-0.5.0) Go clients can load existing views and build, serialize, and validate view metadata. The REST catalog adds `UpdateView` and changes the signature of `rest.Catalog.CreateView`, so update existing create calls when upgrading. [#600](https://github.com/apache/iceberg-go/pull/600) [#629](https://github.com/apache/iceberg-go/pull/629) [#640](https://github.com/apache/iceberg-go/pull/640)

### Go: REST view registration

(go-0.6.0) Use `RegisterView` to register an existing view with the Go REST catalog. [#753](https://github.com/apache/iceberg-go/pull/753)

### PyIceberg: Namespace validation on table rename

(python-0.11.0) Create the destination namespace before calling `rename_table`. The operation now checks that both the source and destination namespaces exist. [#2588](https://github.com/apache/iceberg-python/pull/2588)

### SQL UDF definitions and REST functions

(1.11.0) Iceberg defines a specification for SQL user-defined functions that engine and catalog implementations can use for shared function definitions. [#14117](https://github.com/apache/iceberg/pull/14117)

(1.11.0-guides) The SQL UDF specification supports versioned catalog functions with SQL representations for multiple dialects. [#14117](https://github.com/apache/iceberg/pull/14117)

(2026-09-apache-iceberg-release-notes) The REST spec defines endpoints to list and load catalog functions. A UDF definition can include the optional `specific-name` field. [#15180](https://github.com/apache/iceberg/pull/15180) [#16727](https://github.com/apache/iceberg/pull/16727) [#17364](https://github.com/apache/iceberg/pull/17364)

## Hive, JDBC, Nessie, and BigQuery catalogs

### Hive namespace listing

(1.10.0) Listing a missing namespace through the Hive catalog now raises `NoSuchNamespaceException`. Handle that exception if the caller treats a missing namespace as empty. [#13130](https://github.com/apache/iceberg/pull/13130)

### Hive view lookup for a table

(apache-iceberg-1.10.0-github-releases) Looking up an Iceberg table through the Hive catalog's view API raises `NoSuchViewException`. [#13847](https://github.com/apache/iceberg/pull/13847)

### Trailing slashes in Hive database locations

(apache-iceberg-1.10.2-github-releases) The Hive catalog handles trailing slashes in Hive Metastore database locations when resolving table paths. [#16010](https://github.com/apache/iceberg/pull/16010)

### Hive catalog lock selection

(1.11.0) Table creation in the Hive catalog uses the table's properties when selecting the lock. [#14236](https://github.com/apache/iceberg/pull/14236)

### View replacement in Hive Metastore

(1.11.0) Replacing an Iceberg view updates its stored query in Hive Metastore. [#14831](https://github.com/apache/iceberg/pull/14831)

### Hive table registration and view names

(1.11.0-guides) When registering a table in `HiveCatalog`, choose a name that is unused by both tables and views. Registration checks for an existing view with the requested name. [#15010](https://github.com/apache/iceberg/pull/15010)

### Hive statistics gathering

(official-releases) In Iceberg 1.6.0, setting `iceberg.hive.keep.stats=false` also turns off Hive statistics gathering. [#10148](https://github.com/apache/iceberg/pull/10148)

### Go: Hive metastore catalog

(go-0.5.0) The Go Hive catalog can create, load, list, and drop both tables and views. [#678](https://github.com/apache/iceberg-go/pull/678) [#742](https://github.com/apache/iceberg-go/pull/742)

### Go: Hive table registration

(go-0.6.0) The Go Hive catalog can register an existing table. [#816](https://github.com/apache/iceberg-go/pull/816)

### JDBC catalog startup without table creation

(official-releases) Iceberg 1.6.0 allows applications to disable `JdbcCatalog`'s initialization of its internal tables. Use this when the database schema is provisioned separately. [#10124](https://github.com/apache/iceberg/pull/10124)

### JDBC connection retry codes

(official-releases) Iceberg 1.6.0 lets `JdbcCatalog` operators configure which database error codes trigger connection retries. [#10140](https://github.com/apache/iceberg/pull/10140)

### JDBC view catalog schema

(official-releases) To enable JDBC catalog views starting in Iceberg 1.5.0, set the catalog property `jdbc.schema-version=V1`. [Release notes](https://iceberg.apache.org/releases/#150-release)

### JDBC view metadata cleanup

(apache-iceberg-1.9.0-github-releases) `JdbcCatalog.dropView()` purges the view's metadata files when garbage collection is enabled. [#12511](https://github.com/apache/iceberg/pull/12511)

### Nessie missing namespaces

(apache-iceberg-1.10.0-github-releases) Listing a namespace that does not exist in the Nessie catalog raises `NoSuchNamespaceException`. [#12901](https://github.com/apache/iceberg/pull/12901)

### BigQuery metastore catalog

(1.10.0) Iceberg can use BigQuery metastore as its catalog backend. The cloud integration also adds native authentication support. [#12808](https://github.com/apache/iceberg/pull/12808) [#13212](https://github.com/apache/iceberg/pull/13212)

### BigQuery metastore commit conflicts

(1.11.0-guides) `BigQueryMetastoreCatalog` uses ETags to detect concurrent table updates at commit time and reject stale updates. [#14940](https://github.com/apache/iceberg/pull/14940)

### BigQuery metastore precondition failures

(apache-iceberg-1.11.0-github-releases) The BigQuery metastore integration maps a `FAILED_PRECONDITION` response during commit to Iceberg `CommitFailedException`. [#14801](https://github.com/apache/iceberg/pull/14801)

## Rust, C++, Go, and DataFusion catalog operations

### Rust: SQL catalog registration and commits

(rust-0.8.0) `SqlCatalog` supports `register_table` for adding an existing table to the catalog and `update_table` for committing table changes. [#1724](https://github.com/apache/iceberg-rust/pull/1724) [#1911](https://github.com/apache/iceberg-rust/pull/1911)

### Rust: S3 Tables catalog commits

(rust-0.8.0) `S3TablesCatalog` implements `update_table`, enabling commits that update existing tables through this catalog. [#1594](https://github.com/apache/iceberg-rust/pull/1594)

### Rust: S3 Tables warehouse configuration

(rust-0.9.0) The `S3Tables` catalog uses the configured warehouse value as `table_location`. [#2115](https://github.com/apache/iceberg-rust/pull/2115)

### Rust: Absolute in-memory namespace identifiers

(rust-0.8.0) `MemoryCatalog` returns absolute `NamespaceIdent` values, so a child identifier includes its parent path. [#1970](https://github.com/apache/iceberg-rust/pull/1970)

### Rust: Custom Tokio runtime

(rust-0.10.0) Use `CatalogBuilder::with_runtime` to supply a custom Tokio runtime when initializing a catalog. Set options such as thread stack size and maximum thread count on that runtime. [#2308](https://github.com/apache/iceberg-rust/pull/2308)

### Rust: Catalog table purge

(rust-0.10.0) Call `Catalog::purge_table` to delete a table's data and metadata files. Some catalog implementations moved their file deletion from `drop_table` to `purge_table`. [#2232](https://github.com/apache/iceberg-rust/pull/2232)

### Rust: Glue table listing

(rust-0.10.0) The Rust Glue catalog returns only Iceberg tables when listing tables. [#2570](https://github.com/apache/iceberg-rust/pull/2570)

### Rust: DataFusion table creation and deletion

(rust-0.9.0) With an Iceberg catalog registered as `iceberg` and an existing `db` namespace, DataFusion SQL can create and drop Iceberg tables. Table creation validates the schema used for partition projection. [#1972](https://github.com/apache/iceberg-rust/pull/1972) [#2008](https://github.com/apache/iceberg-rust/pull/2008) [#2033](https://github.com/apache/iceberg-rust/pull/2033)

```sql
CREATE TABLE iceberg.db.events (id BIGINT);
DROP TABLE iceberg.db.events;
```

### C++: In-memory catalog

(cpp-0.2.0) Use `InMemoryCatalog` to manage tables from C++ with an in-memory catalog. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#catalog-and-metadata)

### C++: SQL catalog

(cpp-0.3.0) The C++ SQL catalog can store its catalog records in SQLite, PostgreSQL, or MySQL. [#693](https://github.com/apache/iceberg-cpp/pull/693)

### Go: Hadoop catalog

(go-0.6.0) The Go Hadoop catalog supports namespace and table management, including listing, dropping, and renaming tables. The CLI can also use this catalog. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#hadoop-catalog)
