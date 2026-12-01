# Cron, Queues, and Platform Integrations

## Contents

- [Scheduling and retaining Cron jobs](#scheduling-and-retaining-cron-jobs)
- [Queue exposure, delivery, and retention](#queue-exposure-delivery-and-retention)
- [BigQuery pipelines and logical replication](#bigquery-pipelines-and-logical-replication)
- [Management API OAuth and project provisioning](#management-api-oauth-and-project-provisioning)
- [Management API deployment, migrations, and restores](#management-api-deployment-migrations-and-restores)
- [Marketplace and database integrations](#marketplace-and-database-integrations)

## Scheduling and retaining Cron jobs

### Cron installation and removal

Enable the Cron integration in the Dashboard or install `pg_cron` in `pg_catalog` and grant `postgres` access to the `cron` schema and its tables. Dropping the extension permanently deletes all scheduled jobs.

```sql
create extension pg_cron with schema pg_catalog;
grant usage on schema cron to postgres;
grant all privileges on all tables in schema cron to postgres;
```

### Job names and sub-minute schedules

Job names are case-sensitive and fixed after creation. Scheduling the same name again upserts the existing job. On Postgres build 15.1.1.61 or later, pass a seconds interval from 1 to 59 as the schedule.

```sql
select cron.schedule('half-minute-check', '30 seconds', 'select 1');
```

### Editing and pausing jobs

`cron.alter_job` takes the numeric `jobid` from `cron.job` and accepts optional `schedule`, `command`, `database`, `username`, and `active` arguments. Set `active` to `false` to pause a job and `true` to resume it.

```sql
select cron.alter_job(
  job_id := (select jobid from cron.job where jobname = 'half-minute-check'),
  active := false
);
```

### Cron run history retention

`cron.unschedule(job_name)` deletes the job from `cron.job` and leaves its history in `cron.job_run_details`. Save the job ID before unscheduling to look up that history. Run details accumulate until explicitly cleaned up.

## Queue exposure, delivery, and retention

### Queue availability and durability

The Queues integration requires Postgres build 15.6.1.143 or later. Dashboard queue names use lowercase and allow hyphens and underscores. A basic queue logs both `pgmq.q_<queue_name>` and `pgmq.a_<queue_name>`. With `pgmq.create_unlogged('jobs')`, the active table is unlogged and its archive still uses a logged table.

### Queue Data API access

Turn on **Expose Queues via PostgREST** in Queues → Settings to create and expose the `pgmq_public` wrappers for message operations. With the Data API enabled, enable RLS on all `pgmq.q_*` tables and add policies for the queues each role needs to access.

Grant the matching wrapper permissions to each API role. The Queue Settings guide groups them as **Select** and **Insert** for `send` and `send_batch`, **Select** and **Update** for `read` and `pop`, and **Select** and **Delete** for `archive` and `delete`.

### Local and self-hosted queue exposure

Create the `pgmq_public` schema through the queue exposure setup first. For the CLI, append `"pgmq_public"` to `[api].schemas` in `supabase/config.toml` and run `supabase stop && supabase start`. For Docker Compose, append `pgmq_public` to the comma-separated `PGRST_DB_SCHEMAS` in `.env` and restart the Compose stack.

### Queue RPC arguments

Use `.schema('pgmq_public')` to select the RPC schema. For `send` and `send_batch`, `sleep_seconds` delays initial visibility and defaults to zero. On `read`, it sets the visibility timeout and `n` limits the batch size. The API reference specifies `message_id` for `archive` and `delete`. Pass the row's `msg_id` as that argument.

```js
const queues = supabase.schema('pgmq_public')
await queues.rpc('send_batch', {
  queue_name: 'jobs',
  messages: [{ task: 'refresh' }],
})
const { data, error } = await queues.rpc('read', {
  queue_name: 'jobs',
  sleep_seconds: 30,
  n: 5,
})
```

### Long polling

Use `pgmq.read_with_poll(queue_name, vt, qty, max_poll_seconds, poll_interval_ms)` to wait for available messages. For example, `select * from pgmq.read_with_poll('jobs', 30, 5)` uses a 30-second visibility timeout and polls for up to five seconds at 100-millisecond intervals by default.

### Resetting a message's visibility timeout

`pgmq.set_vt(queue_name, msg_id, vt_offset)` sets the visibility deadline to the offset in seconds from the current time and returns the updated message record. For example, `select * from pgmq.set_vt('jobs', 42, 30)` makes message 42 available 30 seconds from now.

### Batch archival and deletion

The SQL functions `pgmq.archive` and `pgmq.delete` accept a `bigint[]` of message IDs and return a row per ID they successfully processed. A missing ID is omitted from the result. For example, `select * from pgmq.archive('jobs', array[1, 2]::bigint[])` moves the matching messages into the archive.

### Queue cleanup and archive retention

`pgmq.purge_queue('jobs')` empties the active queue and returns the number of messages removed. `pgmq.drop_queue('jobs')` removes both the active and archive tables. Before dropping the extension, call `pgmq.detach_archive('jobs')` to keep that archive table. The queue can still archive messages into the detached table while the extension remains installed.

## BigQuery pipelines and logical replication

### Managed Pipelines public alpha

Release-note attribution: `1.26.08`.

Configure a Pipeline in the Dashboard to stream Postgres changes to BigQuery in near real time. The public alpha is available on all paid plans.

### Logical replication from hosted Postgres

Use a direct database connection for logical replication. On Postgres 17 or later, `postgres` can create a separate login with `REPLICATION`, and a native subscriber can use a read replica's connection string. Earlier versions require the `postgres` login for replication.

### Configuring a BigQuery pipeline

Create a Postgres publication, go to Database → Replication, enable replication, and choose that publication when adding a destination. Enter the project ID, the dataset ID without its project prefix, and a JSON service-account key with BigQuery Data Editor permissions.

### BigQuery replicated tables

Query the destination view named for the source table. Its data lives in a versioned backing table, and a source `TRUNCATE` creates a new version and repoints the view. The destination accepts rows up to 10 MB and source table names that neither start nor end with an underscore. Managed replication requires primary keys and excludes custom types and automatic schema changes.

### Pipeline publication changes and restart behavior

Restart the pipeline after publication changes, including when a schema-wide publication picks up a new table. Removing a table from the publication stops updates after restart and leaves the destination object in place. The pipeline recreates deleted destination tables that are still published. A stopped pipeline retains changes in WAL, and a restart can replay an interrupted transaction, so downstream consumers that require exactly-once results need deduplication.

### Pipeline copy and streaming errors

In **View status**, reset an errored table to retry its initial copy from the beginning. A streaming error stops the whole pipeline. Fix the cause and restart the pipeline from the destinations list.

### ETL initial copy and generated columns

Writes received during the initial copy accumulate in WAL and replay once streaming starts. The pipeline does not support generated columns or transform source data.

## Management API OAuth and project provisioning

### Management API OAuth

Register and publish an app under the organization's **OAuth Apps** settings. Redirect to `https://api.supabase.com/v1/oauth/authorize` with `client_id`, `redirect_uri`, `response_type=code`, `state`, and an S256 PKCE challenge. Pass `organization_slug` to preselect an organization.

Verify the returned state before exchanging the code, and reuse the exact original `redirect_uri`. For refresh, send `grant_type=refresh_token` and `refresh_token` to the same endpoint with Basic client authentication.

```bash
curl -u "$CLIENT_ID:$CLIENT_SECRET" https://api.supabase.com/v1/oauth/token \
  --data-urlencode 'grant_type=authorization_code' \
  --data-urlencode "code=$AUTHORIZATION_CODE" \
  --data-urlencode "redirect_uri=$CALLBACK_URL" \
  --data-urlencode "code_verifier=$PKCE_VERIFIER"
```

### Management API OAuth scopes and callback routing

Configure read and write scopes on the app in the Dashboard. The authorize request's `scope` parameter is deprecated, and existing users must reauthorize after scope changes. Use `Secrets` read to retrieve API keys, `Database` write to submit SQL queries, and `Environment` write to change branches.

For dynamic return URLs, use a fixed OAuth callback and route onward after verifying the state carrying the encoded destination. The combined size of `redirect_uri` and `state` is limited to 4 KB.

### Programmatic project creation

Send the following JSON to `POST /v1/projects` with a Management API bearer token. Look up smart region groups with `GET /v1/projects/available-regions` and poll `GET /v1/projects/{ref}/health` until the service you need reports `ACTIVE_HEALTHY`.

```json
{
  "name": "Todo App",
  "organization_slug": "<organization-slug>",
  "db_pass": "<strong-unique-password>",
  "region_selection": { "type": "smartGroup", "code": "americas" },
  "desired_instance_size": "micro"
}
```

Keep `db_pass` encrypted if your integration needs future database access. Direct access to an existing project requires getting its password from the user because the Management API cannot retrieve it.

### Compute selection and resizing

For organizations with Pico access, omit `desired_instance_size` at creation to use scale-to-zero compute. To resize a project to Small, send `{"addon_type":"compute_instance","addon_variant":"ci_small"}` to `PATCH /v1/projects/{ref}/billing/addons`. Pico access disables transitions to Nano.

### Project service configuration endpoints

Under `/v1/projects/{ref}`, use `PATCH /config/auth` for Auth settings including custom SMTP, `PATCH /postgrest` for the Data API, `PATCH /config/storage` for Storage, and `PATCH /config/realtime` for Realtime.

### OAuth project claim

Where enabled, start a claim with `GET /v1/oauth/authorize/project-claim` authenticated by the platform's personal access token. Send `project_ref`, `client_id`, `response_type=code`, and `redirect_uri`. The user chooses an organization and confirms the transfer and OAuth grant together, allowing the platform to continue managing the project through OAuth.

## Management API deployment, migrations, and restores

### Management API branch creation and merge

Create a development branch with `POST /v1/projects/{ref}/branches` and a JSON body such as `{"branch_name":"DEV","secrets":{"PAYMENTS_KEY":"<test-key>"}}`. To merge it into the production project, send `{}` to `POST /v1/branches/{branch_id_or_ref}/merge`.

### Transactional database migrations

Where enabled, submit a migration to `POST /v1/projects/{ref}/database/migrations` with a body such as `{"name":"Create todos","query":"create table public.todos (id bigint primary key); alter table public.todos enable row level security;"}`. Use the branch project reference for development changes. The endpoint records the migration in `supabase_migrations` and rolls back failed changes.

### Multipart Edge Function deployment

Send a ZIP archive as the multipart `file` field and send JSON deployment settings as `metadata`.

```bash
curl "$FUNCTION_DEPLOY_URL" -H "Authorization: Bearer $MANAGEMENT_TOKEN" \
  -F 'file=@reports.zip' \
  -F 'metadata={"name":"reports","entrypoint_path":"index.ts","import_map_path":"import_map.json","static_patterns":["assets/*"],"verify_jwt":true}'
```

### Named database restore points

Where enabled, create a restore point with `POST /v1/projects/{ref}/database/backups/restore-point` and `{"name":"before-schema-change"}`, then use the same body with `POST /v1/projects/{ref}/database/backups/undo` to revert. Undo restores database state including schema, seed rows, test users, and Storage metadata. Revert service config, secrets, deployed functions, and Storage objects separately.

### Production point-in-time restore API

For production projects with PITR already enabled, send `POST /v1/projects/{ref}/database/backups/restore-pitr` with `recovery_time_target_unix` set to the target Unix timestamp in seconds.

## Marketplace and database integrations

### Frontend Marketplace organization and roles

Each Marketplace team maps to one backend organization. The first database creator becomes an organization `owner`, and later team `member` and `owner` roles sync as `developer` and `owner` respectively. Manage synced roles and create Marketplace projects in the frontend dashboard. Uninstalling the integration removes the Marketplace organization. [Marketplace](https://vercel.com/blog/introducing-the-vercel-marketplace)

### Frontend Marketplace environment variables

Connecting a Marketplace-created project provisions `POSTGRES_URL`, `POSTGRES_PRISMA_URL`, `POSTGRES_URL_NON_POOLING`, and individual connection settings. Server-side variables include `SUPABASE_SERVICE_ROLE_KEY` and `SUPABASE_JWT_SECRET`, while browser configuration uses `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`. The supplied URLs use the base project domain.

### Stripe Sync Engine integration and maintenance

Enable Stripe Sync Engine in the Dashboard to query synchronized customers, subscriptions, invoices, and payments through SQL. The open-source engine moved to the Stripe GitHub organization, which now maintains it. [Project transfer](https://supabase.com/blog/stripe-sync-engine-transfer)

### Foreign data wrapper capabilities

Wrappers v0.6.0 adds an OpenAPI foreign data wrapper, Snowflake timeout support, and Clerk create, read, update, and delete operations. Use the Infura wrapper to query Ethereum data from Postgres. [Wrapper catalog](https://fdw.dev/)

### Terraform coverage for Edge Functions

Provider v1.9.0 adds resources for Edge Functions and their secrets, plus a data source for network bans. [Provider reference](https://registry.terraform.io/providers/supabase/supabase/latest/docs)

### Searchable field-level encryption

The CipherStash integration supports queries over encrypted fields using the existing database schema and provides zero-knowledge key management.
