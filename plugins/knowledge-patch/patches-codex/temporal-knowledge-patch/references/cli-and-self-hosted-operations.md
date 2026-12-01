# CLI and Self-Hosted Operations

## Database upgrades and persistence

### Required database schema upgrades

**Server 1.31.0.** Before upgrading to Server 1.31.0, migrate the core schema to MySQL or PostgreSQL `v1.19` or SQLite `v1.11`, and the visibility schema to Elasticsearch `v14` or MySQL or PostgreSQL `v1.14`. The SQL core migration adds `current_chasm_executions` keyed by `(shard_id, namespace_id, business_id, archetype_id)`, and the visibility migrations add `TemporalExternalPayloadSizeBytes` and `TemporalExternalPayloadCount` as indexed generated columns in SQL and as fields in the Elasticsearch index template.

(Source batch: `1.31.0`.)

### PostgreSQL Visibility migration consolidation and backport

Server 1.31.1 combines the PostgreSQL Visibility schema upgrades from `v1.10` through `v1.13`.

(Source batch: `1.31.0`.)

The consolidated PostgreSQL Visibility migration also ships on the 1.30 branch starting in Server 1.30.5. [Server 1.30.5 release notes](https://github.com/temporalio/temporal/releases/tag/v1.30.5)

### PostgreSQL pgx simple protocol

Server 1.29.7, 1.30.5, and 1.31.1 encode duration values as PostgreSQL `bigint` when using pgx simple protocol. [Duration encoding change](https://github.com/temporalio/temporal/pull/10529)

### CHASM defaults and custom persistence

**Server 1.31.0.** CHASM is enabled by default, with applications built on it disabled by default to allow safe downgrades. Custom SQL and Cassandra persistence implementations must use the new `ArchetypeID` on current mutable state requests to read or update the record for the correct archetype, so separate archetypes can share a `businessID`.

(Source batch: `1.31.0`.)

### Cassandra 5 support

**Server 1.31.0.** Cassandra `5.0.4` is the minimum supported Cassandra 5 release.

(Source batch: `1.31.0`.)

### Custom SQL Visibility stores

**Server 1.32.** Update custom `VisibilityStore` implementations that use `VisibilityRow.ExecutionDuration`. The field now takes `*int64` in place of `*time.Duration`.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

## Authorization and datastore credentials

### Streaming authorization with replication

**Server 1.29.6.** If you use authorization with replication, set `system.disableStreamingAuthorizer` to `true` to prevent replication connection errors on upgrade. This opts out of the release's streaming authorization change, so review the security implications before enabling it. [CVE-2026-5724](https://www.cve.org/cverecord?id=CVE-2026-5724)

```yaml
system.disableStreamingAuthorizer:
  - value: true
```

(Source batch: `1.29.6`.)

### Principal Attribution

**Server 1.31.0.** Enable `system.enablePrincipalAttribution` to record a server-computed, immutable `Principal` with `Type` and `Name` in Workflow history events. The default Authorizer uses the JWT `sub` claim, and custom authorizers can set `authorization.Result.Principal`.

```yaml
system.enablePrincipalAttribution:
  - value: true
```

(Source batch: `1.31.0`.)

### IAM authentication for SQL datastores

**Server 1.31.0.** For MySQL and PostgreSQL, `passwordCommand` uses a command’s stdout as the database password and reruns the command for every new physical connection. Use a token generator such as `gcloud sql generate-login-token` or `aws rds generate-db-auth-token`, and set the connection lifetime with `maxConnLifetime`.

(Source batch: `1.31.0`.)

## Visibility queries and Search Attribute administration

### Unified Visibility query converter

**Server 1.32.** The unified converter is on by default and rejects mismatched Search Attribute comparisons such as `CustomInt = '123'` (use `CustomInt = 123`), while allowing comparisons between `Int` and `Double`. A `Text` filter requires at least one token, so empty and whitespace-only strings are rejected. Set `system.visibilityEnableUnifiedQueryConverter` to `false` for temporary legacy behavior in 1.32, ahead of the planned removal in 1.33.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

### Elasticsearch Visibility results and list values

**Server 1.32.** Elasticsearch Visibility requests now set `allow_partial_search_results=false`, so shard failures can fail a list or count request. Server 1.33 is expected to default `system.visibilityAllowList` to `false`, so move custom attribute lists to `KeywordList` or write scalar values before upgrading.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

### Search Attribute administration

**Server 1.32.** The deprecated Search Attribute admin RPCs, such as `AddSearchAttributes`, now forward to the operator handler. Migrate Search Attribute management from `tctl` to `temporal`.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

### Bulk Search Attribute changes

`temporal operator search-attribute create` accepts multiple names and types in one invocation, including `KeywordList`. `remove` accepts multiple names and `--yes` skips its confirmation prompt.

```bash
temporal operator search-attribute create --namespace orders   --name Region --type Keyword --name Tags --type KeywordList
```

## CLI connection, configuration, and output

### Temporal Cloud login and routing

Run `temporal cloud login` to authenticate, then target the Cloud gRPC address and fully qualified Namespace on Workflow commands. For Cloud Namespace administration, use the Cloud extension's `temporal cloud namespace` commands.

```bash
temporal cloud login
temporal workflow list --address orders.example.tmprl.cloud:7233 --namespace orders.example
```

### CLI configuration files

Select a TOML profile with `--config-file` and `--profile`, or select a YAML environment with `--env-file` and `--env` (defaults to `default`). On Unix the default paths are `$HOME/.config/temporalio/temporal.toml` and `$HOME/.config/temporalio/temporal.yaml`. Use `--disable-config-file` or `--disable-config-env` to suppress file or environment-variable loading, respectively.

### TLS and request metadata

An API key or any TLS option enables TLS automatically, and `--tls=false` overrides that default. `--tls-server-name` overrides the TLS server name, while `--client-authority` sets the gRPC `:authority` pseudoheader. Supply repeatable `--grpc-meta KEY=VALUE` flags or `TEMPORAL_GRPC_META_[name]` environment variables for gRPC metadata.

### Remote Codec Server

Set `--codec-endpoint` to use a remote Codec Server, `--codec-auth` to send its Authorization header, and repeat `--codec-header KEY=VALUE` for additional headers.

### Structured command output

Use `--output jsonl` for line-delimited JSON and `--output none` to suppress command data while keeping log settings independent. Use `--no-json-shorthand-payloads` for raw payloads in JSON output and `--time-format iso` for ISO timestamps in place of relative times.

### Bundled CLI versions

Server 1.30.5 raises its default CLI version to `1.7.2`. The 1.31.2 release notes also list a bump to `1.7.2` for the 1.31.1 `admin-tools` build. [Server 1.30.5 release notes](https://github.com/temporalio/temporal/releases/tag/v1.30.5) · [Server 1.31.2 release notes](https://github.com/temporalio/temporal/releases/tag/v1.31.2)

Server 1.30.8, 1.31.4, and 1.32.1 default to bundled CLI version `1.9.1`. [1.30.8](https://github.com/temporalio/temporal/pull/12274) · [1.31.4](https://github.com/temporalio/temporal/pull/12275) · [1.32.1](https://github.com/temporalio/temporal/pull/12303)

(Source batch: `2026-10-temporalio-temporal-release-notes`.)

## Clusters, Namespaces, archival, and Schedules

### Remote Cluster registration

`temporal operator cluster list` shows remote Clusters registered with the connected Service, while `describe --detail` includes the connected Cluster's history shard count and version. Use `system --frontend-address` to inspect a remote Server and `remove --name` to unregister a Cluster.

```bash
temporal operator cluster upsert --frontend-address remote.example:7233   --enable-connection=true --enable-replication=true
temporal operator cluster system --frontend-address remote.example:7233
```

### Namespace replication and failover

Create a replicated Namespace with `--global` and repeat `--cluster` for each participating Cluster. Use `namespace update --promote-global` for an existing Namespace, `--active-cluster` to select the active Cluster, and `--replication-state` to set `normal` or `handover`.

```bash
temporal operator namespace create --namespace orders --global   --cluster east --cluster west --active-cluster east
temporal operator namespace update --namespace orders --active-cluster west
```

### Namespace archival and metadata

Set History and Visibility archival independently with `--history-archival-state` and `--visibility-archival-state`. Each URI (`--history-uri` or `--visibility-uri`) is fixed once its archival is enabled. Both `create` and `update` accept repeatable `--data KEY=VALUE` flags with identifier keys and JSON values.

```bash
temporal operator namespace create --namespace orders --retention 5d   --visibility-archival-state enabled --visibility-uri "$VISIBILITY_ARCHIVE_URI"   --data 'Owner={"team":"ops"}'
```

### Custom archiver factories

**Server 1.31.0.** Register custom history or visibility archivers with the experimental `WithCustomHistoryArchiverFactory` or `WithCustomVisibilityArchiverFactory` server options. Put provider settings under `archival.history.provider.customStores.<scheme>` or `archival.visibility.provider.customStores.<scheme>`, using the scheme from the archival URI.

```yaml
archival:
  history:
    provider:
      customStores:
        custom: {}
```

(Source batch: `1.31.0`.)

### Schedule pause and resume

Use `temporal schedule toggle` with `--pause` or `--unpause` and an optional `--reason`.

```bash
temporal schedule toggle --schedule-id hourly-job --pause --reason "maintenance"
temporal schedule toggle --schedule-id hourly-job --unpause --reason "maintenance complete"
```

## Nexus Endpoints, requests, and callbacks

### Nexus Endpoint targets and partial updates

Create a Worker target with both `--target-namespace` and `--target-task-queue`, or forward to an external Endpoint with experimental `--target-url`. An update applies only supplied fields, so an existing Worker target can change queues with a single target flag. Set a Markdown description with `--description` or `--description-file` and clear it with `update --unset-description`.

```bash
temporal operator nexus endpoint create --name payments   --target-namespace orders --target-task-queue nexus-v1
temporal operator nexus endpoint update --name payments --target-task-queue nexus-v2
```

### Nexus enablement and callback routing

**Server 1.31.0.** Nexus is always enabled and uses token-based callback routing by default. This release removes the no-poller error response for Nexus tasks.

(Source batch: `1.31.0`.)

**Server 1.32.** Server 1.32 routes callbacks by URL scheme by default and always uses `temporal://system` for Worker targets. Replace legacy `Nexus-Callback-Source` header-based routing or opt in via `callback.inspectSourceHeader`, which is also available in 1.30.7 and 1.31.3. The settings `nexusoperation.useSystemCallbackURL` and `component.nexusoperations.useSystemCallbackURL` have been removed.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

### Nexus callback configuration

**Server 1.32.** Callbacks use the CHASM implementation by default. Move the allowlist from `component.callbacks.allowedAddresses` to `callback.allowedAddresses`, review the CHASM settings, and set `history.enableCHASMCallbacks` to `false` if you need the earlier implementation. [CHASM callback settings](https://github.com/temporalio/temporal/blob/07050f8b6a7358a08666d6d39f5d240fc17b7e26/chasm/lib/callback/config.go)

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

### CHASM internal callback namespace binding

Server 1.30.8, 1.31.4, and 1.32.1 make namespace binding configurable for CHASM internal callbacks. Server 1.31.4 also validates both token readings during the internal callback namespace check. [1.30.8](https://github.com/temporalio/temporal/releases/tag/v1.30.8) · [1.31.4](https://github.com/temporalio/temporal/releases/tag/v1.31.4) · [1.32.1](https://github.com/temporalio/temporal/releases/tag/v1.32.1)

(Source batch: `2026-10-temporalio-temporal-release-notes`.)

### Nexus header forwarding

**Server 1.31.0.** Nexus forwards the original HTTP headers for `CompleteOperation` and filters internal Nexus headers before forwarding requests to user handlers.

(Source batch: `1.31.0`.)

### Nexus caller timeouts

**Server 1.31.0.** With an upgraded SDK, callers can set schedule-to-start and start-to-close timeouts for Nexus operations.

(Source batch: `1.31.0`.)

### Nexus error messages

**Server 1.31.0.** Nexus handler and operation errors can carry their own messages, which can change the exception structures surfaced by SDKs.

(Source batch: `1.31.0`.)

### Nexus request metrics

Server 1.31.0 adds `nexus_task_requests` with a `client_name` tag for tracking Nexus task requests by client. [Nexus metrics change](https://github.com/temporalio/temporal/pull/9760)
