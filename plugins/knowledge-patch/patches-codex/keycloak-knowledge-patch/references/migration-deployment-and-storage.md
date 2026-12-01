# Deployment and Storage Migrations

## Session persistence and expiry

### Migrating online sessions in 25

The upgrade to 25 can migrate online sessions from remote Infinispan or embedded Infinispan with JDBC persistence when `persistent-user-sessions` is enabled. Stop all old nodes and back up the server database and session store before starting 25, then remove JDBC persistence or a single-site remote store from `sessions` and `clientSessions` after migration and roll the nodes to pick up the change.

```bash
bin/kc.sh build --features=persistent-user-sessions
```

### Enabling persistence after upgrading to 25

Version 25 migrates sessions from external or JDBC stores only at upgrade time. To enable persistence later, stop all nodes and clear existing online sessions from the remote or JDBC cache before restarting with persistence enabled.

### Preserving sessions when moving to 26

Version 26 clears the caches when switching to Infinispan Protostream and uses the database for session persistence by default. To preserve existing online sessions, complete the migration to database-backed sessions in 25 first, as memory-only sessions are lost when the caches are cleared.

### Idle timeout grace period with persistent sessions

With persistent sessions in 26, user and client idle timeouts expire without the previous two-minute grace period. Add two minutes to the configured realm session and client idle timeouts if you need to preserve the effective timeouts.

### Persistent session batching flags in 26.7

Remove `spi-user-sessions--infinispan--use-batches` and `spi-user-sessions--infinispan--max-batch-size` from server configuration.

### Persistent login failures (2026-10-keycloak-keycloak-release-notes)

Brute-force detection now stores login failures in the database by default, preserving temporary lockouts across cluster restarts. Deployments using `multi-site` or `clusterless` still use external Infinispan for this data, and the previous in-memory mode is available as deprecated `login-failures:v1`. [Upgrade guide](https://www.keycloak.org/docs/26.8.0/upgrading/)

### 26.7.5 persistent client session locking (2026-09-keycloak-keycloak-release-notes)

26.7.5 preserves persistent client session locking when DEBUG logging is enabled. [Session locking fix](https://github.com/keycloak/keycloak/issues/52153)

## Cluster topology and upgrade compatibility

### Multi-cluster v2 topology and migration (26.7.0; 2026-10-keycloak-keycloak-release-notes)

In 26.7.0, enable `--features=stateless` to try the multi-cluster v2 preview. The topology removes external cache and fencing requirements by using embedded Infinispan caches, a synchronously replicated database as the source of truth, and load-balancer detection of site outages. [Multi-cluster v2 deployment guide](https://www.keycloak.org/high-availability/multi-cluster-v2/introduction)

The October release notes make multi-cluster v2 and `stateless` supported, with `stateless` disabled by default. Multi-cluster v1 (`--features=multi-site`) is deprecated in favor of `--features=stateless`. [Migration guide](https://www.keycloak.org/high-availability/multi-cluster-v2/migrate-from-v1-to-v2)

### Remote Infinispan configuration in 26

With `multi-site`, configure external Infinispan via `cache-remote-*` options or the Keycloak CR and remove `remote-store` definitions from cache XML. The topology requires persistent sessions and monitoring that disconnects sites on replication failure, while single-site external cache configurations require the experimental `cache-embedded-remote-store` flag to start.

### Session and clustering deprecations (2026-10-keycloak-keycloak-release-notes)

Volatile sessions are deprecated, and deployments can opt out of session caching. The release also deprecates the `clusterless` feature and reliance on the route in the `AUTH_SESSION_ID` cookie for sticky sessions. [Volatile sessions](https://github.com/keycloak/keycloak/issues/52121) · [Clusterless](https://github.com/keycloak/keycloak/issues/52130) · [Cookie routing](https://github.com/keycloak/keycloak/issues/51897)

### 26.6 rolling patch upgrades

Zero-downtime rolling upgrades are supported for updates to a newer patch within the same `major.minor` release stream.

### 26.6.2 cluster discovery and the 26.7 schema

The 26.6.2 update to `JDBC_PING` makes cluster discovery compatible with the 26.7 schema changes. [Cluster discovery change](https://github.com/keycloak/keycloak/issues/48329)

### Upgrades with the stateless cluster provider (26.7.2)

26.7.2 fixes the upgrade failure introduced in 26.7.0 when the preview stateless cluster provider is enabled.

### 26.7.4 single-use artifacts with stateless clustering (2026-09-keycloak-keycloak-release-notes)

Use 26.7.4 or later for stateless deployments on MySQL or MariaDB. This patch enforces single-use artifacts with the default database settings. [Stateless replay protection fix](https://github.com/keycloak/keycloak/issues/52834)

### 26.7.5 cache readiness during rolling restarts (2026-09-keycloak-keycloak-release-notes)

26.7.5 fixes the `ISPN000136` errors that could occur during rolling restarts when a joining node received cache commands before its cache components were ready. [Rolling restart fix](https://github.com/keycloak/keycloak/issues/52088)

## Database, schema, and realm migrations

### Model and JPA migration settings in 24 and 25

In 24, rename the JPA migration options `spi-connections-jpa-legacy-{initialize-empty,migration-export,migration-strategy}` to use `quarkus` in place of `legacy`, and switch `keycloak-model-legacy-private` and `keycloak-model-legacy-services` dependencies to their `keycloak-model-storage-*` counterparts. Version 25 removes `org.keycloak:keycloak-model-legacy`, whose replacement is `org.keycloak:keycloak-model-storage`.

### XA transaction settings in 25 and 26

In 25, `transaction-xa-enabled` defaults to false and XA recovery logs default to `data/transaction-logs` under the server home. From 26, a deployment with multiple datasources may have at most one non-XA datasource. Enable XA for the primary with `--transaction-xa-enabled=true` and configure each additional XA datasource in `quarkus.properties`.

```properties
quarkus.datasource.audit.jdbc.transactions=xa
```

### PostgreSQL commits in 26.7

Writes limited to ephemeral tables, such as sessions, login failures, or events, can now commit asynchronously, while logouts force synchronous commits. Disable asynchronous commits with `--spi-connections-jpa--quarkus--async-commit=false`.

### Custom provider migration SQL in 26.7

With `--spi-connections-jpa--quarkus--migration-strategy=manual`, the SQL export now includes custom `JpaEntityProvider` changesets. Adjust deployment scripts that previously applied those provider changes separately.

### 26.6.3 missing database indexes

The server now checks for missing indexes at startup. [Index check](https://github.com/keycloak/keycloak/issues/48695)

### Background index creation after an upgrade (2026-10-keycloak-keycloak-release-notes)

On PostgreSQL, Oracle, MySQL/MariaDB, and SQL Server editions that support non-blocking creation, indexes skipped during schema migration are created in the background after startup. PostgreSQL also recreates invalid indexes, while databases without non-blocking support still log SQL for manual execution. [Background index creation](https://github.com/keycloak/keycloak/issues/46555)

### 26.7.5 upgrade after a database restore (2026-09-keycloak-keycloak-release-notes)

26.7.5 fixes a 26.7.0 upgrade failure that could raise `LazyInitializationException` during realm loading after a database dump and restore. [Upgrade fix](https://github.com/keycloak/keycloak/issues/51304)

### 26.7.4 startup with the Oracle Database 19c OCI driver (2026-09-keycloak-keycloak-release-notes)

26.7.4 restores startup with the Oracle Database 19c full-client OCI driver after the `setNetworkTimeout` failure introduced in 26.6.0. [OCI startup fix](https://github.com/keycloak/keycloak/issues/52233)

### Realm display names in 26.7

Admin Console realm search includes display names. The database migration truncates realm `displayName` values longer than 255 characters.

### Realm import defaults in 26

Standalone `kc.sh import` now substitutes placeholders, and startup with `--import-realm` can import a supplied master realm when one has yet to be created. Set the JVM property `-Dkeycloak.migration.replace-placeholders=false` to preserve placeholders during standalone import.

### 26.8.2 realm import with a separate users file (2026-11-keycloak-keycloak-release-notes)

Realm import can migrate older JSON representations when the export includes a separate users file, fixing a failure introduced in 26.3. [Realm import fix](https://github.com/keycloak/keycloak/issues/52870)

## Operator installation and lifecycle

### Operator installation with Kustomize and across namespaces (26.7.0)

**26.7.0:**

The Operator now supports declarative installation with Kustomize on vanilla Kubernetes.

**26.7.0:**

Use the preview `AllNamespaces` OLM install mode or the `cluster-wide` Kustomize overlay for a non-OLM installation. A single Operator can then reconcile `Keycloak` resources across all namespaces.

Use 26.7.1 or later for a cluster-wide Kustomize installation. This patch corrects the Role and RoleBinding in the overlay. [Kustomize fix](https://github.com/keycloak/keycloak/issues/50836)

### 26.6.2 in-place Operator upgrade

26.6.2 fixes the 26.6.0 Operator upgrade regression that required deleting existing objects. [Operator upgrade fix](https://github.com/keycloak/keycloak/issues/48030)

### Helm installation for the Operator (2026-10-keycloak-keycloak-release-notes)

An experimental Helm chart is available for installing the Operator. [Operator guides](https://www.keycloak.org/guides#operator)

### 26.8.2 Operator Helm version labels (2026-11-keycloak-keycloak-release-notes)

The Operator Helm chart now populates version labels from its chart metadata. [Helm labels fix](https://github.com/keycloak/keycloak/issues/53804)

### Realm Operator end of life (2026-10-keycloak-keycloak-release-notes)

The Realm Operator has reached end of life. [Realm Operator end of life](https://github.com/keycloak/keycloak/issues/52480)
