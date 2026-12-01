# Database and Data API

## Contents

- [API exposure, grants, and RLS](#api-exposure-grants-and-rls)
- [Connection pooling and Postgres settings](#connection-pooling-and-postgres-settings)
- [Request hooks, errors, and query performance](#request-hooks-errors-and-query-performance)
- [Extensions, upgrades, and database maintenance](#extensions-upgrades-and-database-maintenance)
- [Schema tools and data imports](#schema-tools-and-data-imports)

## API exposure, grants, and RLS

### New public tables require explicit API grants

New projects could opt out of automatic Data API exposure for new `public` tables from April 28, 2026. Explicit Postgres grants became the default for new projects on May 30, so grant the relevant API role the operations it needs before querying those tables through PostgREST or GraphQL. The Dashboard offers a default-privileges switch at project creation and per-table and per-function exposure controls in Data API settings.

### OpenAPI spec requires a privileged key

Fetch the Data API schema at `GET /rest/v1/` from server-side code using a secret API key or a legacy `service_role` key. Requests using the `anon` key receive `Access to schema is forbidden`. CLI and integration clients can use the Management API's Get Database OpenAPI operation with the **Read-only project database access** permission. [Management API reference](https://supabase.com/docs/reference/api/v1-get-database-openapi)

### GraphQL extension is opt-in

New projects must enable `pg_graphql` explicitly. The rollout also disables it on existing projects older than 30 days with zero GraphQL requests. Enable it from Database Extensions or add `CREATE EXTENSION IF NOT EXISTS pg_graphql;` to a migration.

### Data API schema exposure

In API Settings → Data API Settings, turn off **Enable Data API** for a project that only uses direct database connections. To expose a dedicated REST schema, remove `public` from **Exposed schemas** and **Extra search path**, disable `pg_graphql` if enabled, and put the new schema first in **Exposed schemas** to make it the default.

After creating the schema, grant **USAGE** and the privileges each API role needs on the exposed objects. For example, with `api.books` already created:

```sql
grant usage on schema api to authenticated;
grant select on table api.books to authenticated;
alter table api.books enable row level security;
```

Add an applicable RLS policy to let the role read rows. Dashboard-created tables enable RLS by default. For tables created via SQL or migrations, enable it explicitly.

### Per-role grants in the Table Editor

Where the beta has rolled out, use **Edit table** → **Data API Access** → **Adjust API privileges per role** to choose which table operations `anon` and `authenticated` can perform. RLS policies still determine which rows those operations can access.

### Data API settings at project creation

When creating a hosted project, you can turn off the Data API entirely or choose a custom default schema such as `api` for the generated REST and GraphQL APIs. [Project creation settings](https://supabase.com/blog/supabase-security-2025-retro#disabling-the-data-api-when-creating-a-project)

### Dashboard setup for automatic RLS

The Dashboard offers one-click setup for the Postgres event trigger that enables RLS when migrations or external tools create tables. [Automatic RLS setup](https://supabase.com/blog/supabase-security-2025-retro#automatically-enable-rls-when-tables-are-created)

### Alerts for tables created with RLS disabled

The Table Editor flags tables with RLS disabled. Creating such a table generates a Dashboard alert and emails project owners. [RLS alerts](https://supabase.com/blog/supabase-security-2025-retro#security-alerts-for-tables-without-rls)

### Hosted Postgres privileges

Supautils lets the hosted `postgres` role create and manage event triggers and set selected reserved parameters at the role level, including `auto_explain.*`, `pgrst.*`, and `log_lock_waits`. For example, an event trigger on `ddl_command_end` can enable RLS after `CREATE TABLE`, `CREATE TABLE AS`, or `SELECT INTO` in the schemas you select.

## Connection pooling and Postgres settings

### Dedicated PgBouncer availability and connection mode

Release-note attribution: `launch-week-14`.

Paid projects can connect to Postgres through a dedicated PgBouncer pooler colocated with their database.

Connect to the database host on port 6543 over IPv6 or with the IPv4 add-on. The dedicated pooler runs in transaction mode and currently requires disabling prepared statements in the client.

### Shared and dedicated pooler connection limits

Both poolers use the same configured pool size, but each can open that many backend connections independently. Supavisor's session and transaction ports share its backend budget, while each pooler has its own compute-tier client limit. Add both poolers' backend connections and direct connections when sizing the database.

### Hosted Postgres configuration overrides

Organization owners and administrators can set system overrides through `postgres-config update`, which merges with existing overrides unless passed `--replace-existing-overrides`. To restore a managed default, use `postgres-config delete --config <parameter>`. CLI v2 reloads settings where possible and otherwise restarts the primary and read replicas. With `--no-restart`, restart-required settings remain pending, so coordinate restarts of the primary and replicas.

```bash
supabase --experimental --project-ref "$PROJECT_REF" postgres-config update --config max_slot_wal_keep_size=4GB
```

### Hosted statement timeouts

Dashboard and Data API queries have a 60-second configurable ceiling. The default role timeouts are 3 seconds for `anon`, 8 seconds for `authenticated` and `authenticator`, and 2 minutes via the database default for `postgres`. An unset `service_role` timeout falls back to `authenticator` for API calls. For longer sessions use a direct or session pooler connection and set `statement_timeout` in that session. For an API role change, reload PostgREST.

```sql
alter role authenticated set statement_timeout = '20s';
notify pgrst, 'reload config';
```

## Request hooks, errors, and query performance

### PostgREST pre-request hook

Register a no-argument function returning `void` to check requests before PostgREST executes the query. Inside the hook, `current_setting('request.headers', true)::json` exposes lowercase header names and `current_setting('request.jwt.claims', true)::json` exposes token claims. Keep counter writes out of `GET` and `HEAD` requests because they run in read-only transactions.

```sql
alter role authenticator set pgrst.db_pre_request = 'public.check_request';
notify pgrst, 'reload config';
```

### Custom HTTP errors from SQL

On PostgREST versions above 11, raise SQLSTATE `PGRST` inside the request hook to set the JSON response body through `MESSAGE` and the HTTP status and headers through `DETAIL`. For a custom status code, `DETAIL` can also carry `status_text`.

```sql
raise sqlstate 'PGRST' using
  message = '{"code":"quota_exceeded","message":"Request rate limit reached"}',
  detail = '{"status":429,"headers":{"Retry-After":"60"}}';
```

### Data API errors in Logs Explorer

For database errors, query `postgres_logs`, unnest `metadata` and `metadata.parsed`, and filter `parsed.user_name = 'authenticator'` and `parsed.sql_state_code`. On projects running PostgREST v14 or later, API error codes are recorded in `edge_logs` as `proxy_status` for `/rest/v1/` requests.

Postgres SQLSTATE `42501` maps to HTTP 401 for anonymous requests and 403 for authenticated requests. `PGRST003` is a connection-pool wait timeout (504), and `PGRST202` is a missing or stale RPC signature (404).

### Data API query plans

Query plans are disabled by default. After enabling them, chain `.explain()` to a client query, write, or RPC. It returns text by default and accepts `{ format: 'json' }`. A production pre-request hook can restrict requests whose `Accept` header begins with `application/vnd.pgrst.plan`.

```sql
alter role authenticator set pgrst.db_plan_enabled = 'true';
notify pgrst, 'reload config';
```

### Hosted PGAudit settings

Use role-level settings for persistent audit configuration. For example, `alter role authenticator set pgaudit.log = 'write';` records writes through PostgREST, with entries under Postgres Logs. Hosted projects restrict `pgaudit.log_parameter`.

### Planner cost limits

The hosted image preloads `pg_plan_filter`. Set `plan_filter.statement_cost_limit` to reject statements with a higher estimated total cost, for example `set plan_filter.statement_cost_limit = 50;`. Setting `plan_filter.limit_select_only` to true limits the check to SELECT statements, including SELECTs that call write-capable functions.

### PostgREST v14 JWT cache

The hosted Data API's JWT cache is enabled by default with a capacity of 1,000 entries. Set the cache size to zero to disable it if the additional memory use is a problem.

```sql
ALTER ROLE authenticator SET pgrst.jwt_cache_max_entries TO 0;
```

## Extensions, upgrades, and database maintenance

### Extension version pins are ignored

Release-note attribution: `1.26.08`.

From August 5, explicitly specifying a version in `CREATE EXTENSION` or `ALTER EXTENSION` emits a warning and selects the default version.

### Hosted extension upgrades

To get a newer packaged extension version, initiate a software upgrade in Infrastructure Settings or restart the database from General Settings. Check availability with `select default_version from pg_available_extensions where name = 'pg_repack';`.

### Repacking without a superuser

Enable `pg_repack` 1.5.2 or later and pass `-k` (`--no-superuser-check`) on each client invocation. A table needs a primary key or a non-partial unique index on non-null columns, and full-table repacking requires about twice the table and indexes' size in free space.

```bash
pg_repack -k --dbname "$DATABASE_URL" --no-order --table public.orders
```

### Extensions to remove before Postgres 17

Drop `pgjwt`, `plv8`, and `timescaledb` before upgrading a hosted project to Postgres 17. First migrate TimescaleDB hypertables to native partitions, include the partition key in every unique constraint, and replace TimescaleDB-specific queries and policies. For automated maintenance, enable `pg_partman` in the `partman` schema, register the partitioned parent, and schedule upkeep.

```sql
select partman.create_parent(
  p_parent_table := 'public.messages', p_control := 'sent_at',
  p_type := 'range', p_interval := '7 days'
);
select cron.schedule('@daily', $$call partman.run_maintenance_proc()$$);
```

### Pending pgsodium deprecation

The planned deprecation applies to direct `pgsodium` usage. Existing Vault callers can continue using its SQL API.

### OrioleDB projects and index support

Choose **OrioleDB Public Alpha** as the Postgres version when creating a project. New tables use OrioleDB by default and support B-tree indexes only, so pgvector HNSW indexes are unavailable on those tables.

### pg_net request delivery

A request ID is returned immediately and the HTTP request starts after the calling transaction commits. Look up the ID in `net._http_response` after commit. Responses are kept for six hours by default, and both the queue and response table are unlogged. With pg_net v0.12.0 or later, change retention or batch size through the `postgres` role settings, then restart the worker.

```sql
alter role postgres set pg_net.ttl = '24 hours';
select net.worker_restart();
```

## Schema tools and data imports

### Dashboard CSV import limit

The Table Editor accepts CSV imports up to 100 MB. Use `COPY` or a bulk loader for larger imports.

### Prisma's hosted database role

For Prisma migrations, the hosted quickstart uses a dedicated login with `CREATEDB` for the shadow database and `BYPASSRLS` for server-side access. Give it usage and create privileges on the application schema, privileges on existing tables, routines, and sequences, and matching default privileges for objects created by `postgres`. Grant the custom role to `postgres` so its changes are visible in the Dashboard. Keep managed schemas such as `auth` and `storage` outside Prisma's migration ownership to avoid drift from platform updates.

### Staged Table Editor writes

Enable **Queue table operations** under **Feature previews** to stage inserts, edits, and deletes. Review them in **Diff View**, then press `Cmd+S` to commit the batch in one transaction.

### Query and index tools in the Dashboard

Enable AI table filters in **Feature Previews** to apply Postgres filters from a natural-language description. The Table Editor includes Index Advisor, and the Dashboard can display `EXPLAIN ANALYZE` plans as diagrams.
