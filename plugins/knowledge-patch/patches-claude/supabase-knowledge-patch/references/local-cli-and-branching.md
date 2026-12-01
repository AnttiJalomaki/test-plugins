# Local Development, CLI, Branching, and Deployment

## Contents

- [CLI targets, consent, credentials, and removed interfaces](#cli-targets-consent-credentials-and-removed-interfaces)
- [Configuration resolution, validation, and conversion](#configuration-resolution-validation-and-conversion)
- [Declarative schemas and migration history](#declarative-schemas-and-migration-history)
- [Database and Storage seeds](#database-and-storage-seeds)
- [Generated types, tests, and inspection](#generated-types-tests-and-inspection)
- [Local stack setup, runtime, and lifecycle](#local-stack-setup-runtime-and-lifecycle)
- [Local logs, tracing, and Studio snippets](#local-logs-tracing-and-studio-snippets)
- [Local Auth, Functions, Storage, and connection security](#local-auth-functions-storage-and-connection-security)
- [Branch creation, deployment, and integration](#branch-creation-deployment-and-integration)
- [Account and notebook tools](#account-and-notebook-tools)

## CLI targets, consent, credentials, and removed interfaces

### Local targets and the remote selector

Release-note attribution: `2026-11-supabase-cli-release-notes`.

In v3, `db push`/`pull`/`dump`, `migration fetch`/`list`/`repair`/`squash`, `inspect db`, `inspect report`, `gen types`, and `storage ls`/`cp`/`mv`/`rm` default to local. Use bare `--remote` for the linked project or the project named by `SUPABASE_PROJECT_ID`, or pass a project ref, linked branch name, or Postgres URL with `--remote=<value>`.

```sh
supabase db pull add_profiles --remote
supabase gen types --remote=preview
```

Bare `--remote` opens a picker in an interactive unlinked checkout. Migrate `--linked`, `--project-ref`, `--db-url`, and the `gen types --project-id` flag to `--remote`. The deprecated flags conflict with `--remote=<value>`, and `--local` now only emits a warning.

### Hosted mutation confirmation

v3 prompts before hosted writes, including `db pull` when it updates hosted migration history, `pull` without `--dry-run`, and hosted `db query` unless run with `--read-only`. The prompt normally defaults to No, with `bootstrap` and creation of projects, branches, organizations, and domains defaulting to Yes. Pass `--yes` for unattended or structured-output runs, since piped input and `.env` values for `SUPABASE_YES` cannot confirm them.

```sh
supabase db push --remote --yes
```

`secrets unset` requires explicit secret names or `--all`. Commands that resolve a target report it on stderr and expose a `target` object in JSON, including `db reset` where it was previously a string. Handle `HostedMutationConsentRequiredError` for missing unattended consent and `HostedMutationDeclinedError` for a declined prompt.

### Database passwords and link permissions

`link --password` is ignored in v3, and a project-scoped token can link and run `db push` without secret API key access, with optional version checks skipped. `SUPABASE_DB_PASSWORD` applies only to the linked project. Set `[db].password` for local connections and put the password in the URL for URL targets, where commands such as `db push`, `db pull`, and `db dump` reject `--password` with `DbPasswordFlagsError`.

### Removed commands and flags

For hosted workflows, replace `db remote commit` with `db pull --remote`, `db remote changes` with `db diff --remote`, and `db branch` subcommands with `branches`. Use `projects api-keys --project-ref <ref>` for `gen keys`, `inspect db index-stats` for `total-index-size`, and `inspect db table-stats` for `total-table-sizes` or `table-index-sizes`.

Replace `db pull --use-pg-delta` or `db pull --experimental` with `db pull --declarative`, and replace `db diff --use-pg-schema` with the default engine or `--use-pg-delta`. For `functions download`, use `--use-api` in place of `--legacy-bundle`. If API download fails for a function deployed with a CLI older than v1.120.0, redeploy it first. Use `-o json` for the removed `domains --include-raw-output` flag, `supabase issue bug` for `--create-ticket`, and `supabase` for the removed `supabase-go` binary.

### Removed configuration entries

Rename `[inbucket]` and `[remotes.<name>.inbucket]` to `[local_smtp]` and `[remotes.<name>.local_smtp]` before upgrading. In scripts, replace `INBUCKET_URL` with `MAILPIT_URL` and `inbucket.url` with `mailpit.url`. Move `[experimental].orioledb_version` to `[db].orioledb_version`, rename its override to `SUPABASE_DB_ORIOLEDB_VERSION`, and switch `linkedin` and `slack` to `linkedin_oidc` and `slack_oidc`.

For function-local import maps, use `deno.json` or explicitly set `functions.<slug>.import_map`. For shell completion descriptions, use `SUPABASE_COMPLETION_DESCRIPTIONS` in place of `COBRA_COMPLETION_DESCRIPTIONS`. For `inspect report`, declare `[[experimental.inspect.rules]]` as an array of tables with string fields.

### v2 maintenance channels

To stay on the v2 line, use `npm i supabase@v2.stable`, `brew install supabase/tap/supabase@2`, `scoop install supabase-v2-stable`, or `supabase/setup-cli@v3` with `version: v2.stable`. Starting at v2.122.1, the v2 line receives security and critical fixes only.

### Upcoming local default target

Release-note attribution: `2026-10-supabase-cli-release-notes`.

CLI v2.122.0 warns that the default target will switch to local in a future release. Specify the target explicitly in scripts that depend on the linked project.

### CLI v3 removal warnings

CLI v2.121.0 warns about deprecated flags used with `db pull` and `domains`. It also announces v3 removal for deprecated config keys, environment variables, and import maps, plus the `db remote commit` and `inspect db` commands.

### Personal access token permissions in help

In v2.122.0, a command's `--help` includes a `PERMISSIONS` section listing the personal access token permissions it requires. Use it to scope tokens for CI.

### CLI access tokens and API overrides

Release-note attribution: `2026-09-supabase-cli-release-notes`.

CLI v2.117.0 accepts `sbp_v0` tokens and honors `SUPABASE_API_*` environment variable overrides.

### CLI credentials in CI

Set `SUPABASE_DB_PASSWORD` to suppress the database password prompt during `supabase link`. When native credential storage is unavailable, `supabase login` writes the access token to `~/.supabase/access-token` in plaintext. Set `SUPABASE_ACCESS_TOKEN` to use the CLI without that login step.

## Configuration resolution, validation, and conversion

### Configuration precedence

v3 resolves each value from flags, shell environment, project env files, the matched `[remotes.<name>]` block, base config, then defaults. In `supabase/` and then the project root, the env file order is `.env.<SUPABASE_ENV>.local`, `.env.local`, `.env.<SUPABASE_ENV>`, and `.env`, with `SUPABASE_ENV` defaulting to `development`. `config diff` and `config push` both use these overrides, and invalid values abort commands that load config with `CliConfigValueError`.

### Project lookup and local resource names

In v3.0, without `--workdir`, the nearest directory containing `supabase/config.toml` or `supabase/config.json` determines the project. Local container and volume names use `SUPABASE_PROJECT_ID` or the configured `project_id`, with the project folder as the fallback. Stop the old stack before upgrading or set `project_id` to preserve its name.

### JSONC configuration and schema selection

v3.1 reads `supabase/config.jsonc` and commented `config.json`, supporting trailing commas and preserving comments on writes. Declare the schema using `$schema` in JSON or JSONC, or `#:schema https://supabase.com/schemas/config/v1.json` in TOML. An undeclared version defaults to v1. From v3.4, `supabase init` creates `config.jsonc` with `$schema`, and `init --force` replaces an existing TOML or JSON config. Update project tooling to recognize all three filenames.

### Configuration validation and conversion

From v3.2, `supabase config validate` reports problems with file, line, and column. Add `--resolve-env` to validate interpolated `env()` values against the current environment. `supabase config convert` converts TOML to JSONC, checks the round trip, and removes the TOML original. From v3.3, `--to toml` converts back and keeps the JSONC as a `.bak` file. Pass `--dry-run` to preview either conversion.

### Programmatic configuration conversion

Use the `@supabase/config/convert` entry point for TOML-to-JSONC conversion in tools without an `effect` dependency.

### Management API retries and plan errors

Set `SUPABASE_API_MAX_RETRIES=0` to make each Management API request once, including during `functions deploy`. JSON and stream-JSON plan denials carry an `entitlement` object with `feature` and `upgrade_url`. From v3.3, deploy, project creation, and bootstrap classify these failures as `plan_limit`, including a multi-function deploy with any plan-gated failure.

### Auth configuration toggles

Use `enabled` in `[auth.email]` and `[auth.sms]` to toggle those providers. To stop new signups while keeping existing sign-ins available, set `[auth].enable_signup = false`. v3 `config push` now honors `[auth.sms].enable_confirmations = false`, the `init` default, so set it to `true` to keep phone confirmation. From v3.1, `[auth.email].require_current_password = true` requires the current password for password changes and is supported by `config push`, `pull`, and `diff`.

### Local and linked project configuration

The CLI resolves quoted values such as `secret = "env(GITHUB_SECRET)"` in `supabase/config.toml` using variables from the project-root `.env`. Restart the local stack to apply config edits locally. Run `supabase config push` to send supported settings from that file to the linked hosted project.

### Hosted configuration preview and pull

In CLI v2.117.0, run `supabase config diff` to preview a push and `supabase config pull` to fetch the hosted configuration locally. `supabase config push` applies a diff and confirms the branch target before applying it.

### Programmatic configuration validation and diffing

Install `@supabase/config` from npm to validate and diff project configuration. Starting in v0.3.0, `diffProjectConfig` is available from the package entry point.

```ts
import { diffProjectConfig } from '@supabase/config'
```

### Hosted configuration schema

Starting in `@supabase/config` v0.8.0, both the `ProjectConfig` type and its validation schema exclude local-only paths.

### Project directory and content paths

Starting in CLI v2.117.0, Auth email `content_path` values must stay within the project root. CLI v2.118.0 enforces the project root for content paths generally and limits project lookup to the directory passed via `--workdir`.

### Saved stack config errors

In v2.120.0, a rejected change to a saved stack identifies the changed `config.toml` key or environment variable and suggests reverting it or destroying the stack. JSON and stream-JSON output expose structured error details.

### Disabled Data API behavior

In v2.120.0, `config diff`, `config push`, and `config pull` honor a disabled Data API setting. Local `supabase start` still prints `API_URL`, `FUNCTIONS_URL`, and `MCP_URL` with `[api]` set to `enabled = false` because the gateway also serves Auth.

### Config parse errors and non-finite numbers

In v2.122.0, `start`, `status`, `stop`, and `functions serve` identify the failing line when configuration parsing fails. The config loader rejects `inf` and `nan`.

### Secret fields in the config schema

The config package v0.13.0 marks secret fields in its JSON schema with `x-secret`, which configuration tooling can use to identify sensitive values.

### Environment references in non-string config fields

The config package v0.14.0 schema accepts `env()` references for number, boolean, enum, and list fields.

```toml
[api]
enabled = "env(ENABLE_DATA_API)"
```

### Published draft-07 config schemas

The config package v0.15.0 publishes its configuration schemas as JSON Schema draft-07 under `https://supabase.com/schemas`.

## Declarative schemas and migration history

### Postgres Delta declarative schema sync

The CLI v2.83.0 prerelease adds a Postgres Delta command for synchronizing declarative schema definitions with a database schema.

### Declarative schema file order

The CLI processes schema files lexicographically by default. Put dependencies first in `[db.migrations].schema_paths`, where glob matches are sorted lexicographically and duplicate paths are applied once. With the local stack running, generate a versioned migration with `supabase db diff -f add_employee_age`, review the SQL, and apply it locally with `supabase migration up`.

```toml
[db.migrations]
schema_paths = ["./schemas/employees.sql", "./schemas/*.sql"]
```

### Postgres Delta CLI configuration

Enable the declarative schema commands in `supabase/config.toml` or pass `--experimental`. The generate command exports a live database to declarative SQL files. The sync command compares those files with the migration state and can apply the resulting migration locally.

```toml
[experimental.pgdelta]
enabled = true
```

### Migra diff coverage

Use explicit SQL migrations for changes the Migra-based diff can miss, including row changes such as Storage bucket records, publication membership, partitions, domains, schema privileges, and changes to view ownership or `security_invoker`. Review the generated migration for policy changes and comments as well.

### Schema pull bootstrap

`supabase db pull` needs a running Docker daemon for its local Postgres work. With empty remote migration history it uses `pg_dump` to capture a baseline, and with existing history it diffs the remote changes. An empty local migrations directory causes `--schema` to be ignored, so pull once before targeting managed schemas for custom triggers or policies.

```bash
supabase db pull
supabase db pull --schema storage
```

### Migration history repair

`supabase migration list` compares timestamps, so matching entries can still have different SQL. `migration repair` edits migration history only. The local-development guide targets the linked database; in CLI v3, `migration repair` defaults to local, so use `--remote` for the linked project. Use `--status applied` to insert a record for SQL already in place and `--status reverted` to remove a stale record.

```bash
supabase migration repair 20241005112233 --status applied --remote
```

### Dump scope and inherited grants

`supabase db dump` excludes managed schemas such as `auth` and `storage`. The default dump contains schema definitions, with separate `--data-only` and `--role-only` exports for data and custom roles. To prevent restored `public` tables from inheriting the target's default API role grants, run this as the role that will create the tables before restoring the schema.

```sql
alter default privileges in schema public revoke all on tables from anon, authenticated;
```

### Remote reset and custom roles

A `db reset` targeting a remote database with `--linked` or `--db-url` drops user-created entities and preserves cluster-level custom roles.

### Migration squash and data changes

`supabase migration squash` writes a schema-only migration at the latest timestamp by default, or at `--version <timestamp>`. Re-add row changes such as Cron jobs, Storage buckets, and Vault secrets through a separate migration.

### Directional diffs and declarative schema bootstrap

For `db diff` with explicit endpoints, use `--from=remote` or `--to=remote`. When declarative files are absent, `db schema declarative sync` bootstraps them from local, so run `supabase db schema declarative generate --remote` first to start from the linked project.

### Declarative migration checks

Run `supabase db schema declarative sync --fail-on-destructive` in v3.3 or later to reject destructive changes such as `DROP TABLE` and `DROP COLUMN` before a migration file is written. The config package v1.0.0 also adds severities and exclusions under `db.migrations.checks`.

### Bundled pg-delta and shadow baseline caching

CLI v2.117.0 uses the bundled build as its sole pg-delta implementation and caches shadow baselines by default. Pass `--no-cache-baseline` to disable that cache.

### Migra cache cleanup

From v2.120.0, `supabase stop --no-backup` also removes the Migra cache volumes created by `db diff` and `db pull`.

### Linked diff without a database password

In v2.122.0, `supabase db diff --from linked --to linked` can run with the database password unset.

### Legacy GraphQL permissions during migration pulls

On older hosted projects, `supabase db pull` can fail when `pg_dump` tries to lock `graphql._type`. Restore the `postgres` role's privileges in the `graphql` schema from the SQL Editor.

```sql
grant all on all tables in schema graphql to postgres;
grant all on all functions in schema graphql to postgres;
grant all on all sequences in schema graphql to postgres;
```

### Custom role ownership during migration pushes

When `supabase db push` fails with `42501` on an object owned by a custom database role, grant that role to `postgres` before rerunning the migration.

```sql
grant "custom_role" to "postgres";
```

## Database and Storage seeds

### Database seed order

The first `supabase start` and every `supabase db reset` run seeds after migrations. `[db.seed].sql_paths` resolves paths relative to `supabase/` and follows array order. Each glob's matches are sorted lexicographically, repeated files run once, and unmatched patterns emit a warning.

```toml
[db.seed]
enabled = true
sql_paths = ["./seeds/countries.sql", "./seeds/*.sql"]
```

### Storage bucket seeds

Define a bucket in `supabase/config.toml` and run `supabase seed buckets` to upload the files under `objects_path`, relative to `supabase/`. This restores bucket records and objects that a schema pull omits.

```toml
[storage.buckets.images]
public = false
allowed_mime_types = ["image/png", "image/jpeg"]
objects_path = "./images"
```

### Hosted seed opt-in

A project matched by a `[remotes.<name>]` block prompts before seeding unless that block explicitly sets `db.seed.enabled = true`. `db push` still requires `--include-seed` to seed. The flag and `SUPABASE_DB_SEED_ENABLED=true` can override `enabled = false` in base `[db.seed]`.

### Local Storage and object seeding

v3.2 starts the experimental stack with Analytics or Vector buckets configured, while `/storage/v1/iceberg` still returns 404 locally. The config package v1.11.0 adds `objects_metadata_path` for seeding Storage object metadata.

## Generated types, tests, and inspection

### Type generation from the selected stack

In CLI v2.118.0, `supabase gen types` runs natively against the configured stack without Docker setup for type generation. Starting in v2.119.0, the command discovers supported language targets from the registry.

### Computed fields in generated types

CLI v2.120.0 bundles typegen v0.2.2, which adds a `ComputedFields` key to generated TypeScript table and view types to support functions with named row parameters.

### Generated TypeScript types

From v3.1, linked TypeScript type generation uses the local `[api].extra_search_path` and falls back to the Management API when needed. From v3.2, missing schemas named with `--schema` warn on stderr, and Postgres 14 type generation can infer non-null view and `RETURNS TABLE` columns.

### Swift type generator source

From v3.3, `gen types --lang swift` needs a Swift toolchain to build and cache the generator from source. Use `--swift-typegen-source <version|branch|sha|path>` to override the pin from the nearest `Package.resolved`. The `SUPABASE_TYPEGEN` and `PATH` overrides were removed.

### Database inspection commands

In v3.1, use `supabase inspect db xid-age` to rank tables by transaction ID age and `supabase inspect db toast-sizes` to rank tables by TOAST storage. `supabase inspect db collation-drift` detects affected btree indexes and prints the steps for `amcheck`, concurrent reindexing, and refreshing the collation version.

### Database lint exit status

`--level` controls which diagnostics are emitted. Set `--fail-on error` or `--fail-on warning` to make lint findings fail a CI step. The default `none` leaves the exit status successful when lint finds issues.

```bash
supabase db lint --schema public --fail-on error
```

### pgTAP test files and shared setup

`supabase test db` runs `.sql` and `.pg` files in `supabase/tests`. Wrap each file's fixtures and assertions in a transaction and roll it back to keep test data isolated. For shared extensions, put setup SQL before the test transaction in an alphabetically first file such as `000-setup-tests-hooks.sql`.

### pgTAP helpers for Auth and RLS

With dbdev installed locally, load the helper extension in the shared setup file. Use `tests.rls_enabled('public')` to assert that every table in the schema has RLS enabled. Use `tests.create_supabase_user()` to create fixtures, `tests.get_supabase_uid()` to retrieve their IDs, and `tests.authenticate_as()` to switch the role and JWT claims before asserting policy behavior.

```sql
select dbdev.install('basejump-supabase_test_helpers');
create extension if not exists "basejump-supabase_test_helpers" version '0.0.6';
```

### Database inspection thresholds

`supabase inspect db long-running-queries` shows currently running queries older than five minutes. `supabase inspect db unused-indexes` reports indexes larger than five pages with fewer than 50 recorded scans, so its output can include indexes with some usage.

## Local stack setup, runtime, and lifecycle

### Clean local upgrades

Before upgrading the CLI, capture schema changes and export any local data you need to keep. Delete the old volumes with `supabase stop --no-backup` so managed services can run their migrations against a clean database on the next start.

```bash
supabase db diff -f save_local_schema
supabase db dump --local --data-only > local-data.sql
supabase stop --no-backup
```

### Local service selection and health checks

Use `supabase start -x gotrue,imgproxy` or repeat `-x` to skip individual services. Startup checks container health by default. Pass `--ignore-health-check` to continue despite a failed check.

### Restore a downloaded backup locally

Use the full image version after `PG:` on the backup screen, with `15.1.0.55` as the minimum supported version. Start just Postgres with the backup, then run `supabase stop` followed by `supabase start` if you need Auth, Storage, or Studio against the restored database.

```bash
supabase init
mkdir -p supabase/.temp
printf '%s
' '15.6.1.115' > supabase/.temp/postgres-version
supabase db start --from-backup db_cluster.backup
```

### Local setup from a hosted project

Run `supabase pull` in CLI v2.118.0 to set up a local project from its hosted counterpart.

### Experimental local stack commands

Set `SUPABASE_EXPERIMENTAL_STACK=true` when running `supabase init` in v2.118.0 to opt in to the experimental stack, which has `stack start`, `stop`, `status`, `list`, `logs`, `prepare`, and `restart` commands. Starting in v2.119.0, startup prints the database URL, MCP endpoint, and other connection details.

```sh
SUPABASE_EXPERIMENTAL_STACK=true supabase init
```

### Experimental Workers replaced by Compute

CLI v2.117.0 introduced `supabase experimental workers` with exposure control, `--instances`, and a `push --no-wait` option to skip waiting for the build. CLI v2.118.0 replaces Workers with gated commands such as `supabase compute new` and `supabase compute build`, and supports `exclude` patterns for the build context.

### Local container image and runtime selection

Set `SUPABASE_USE_SLIM_IMAGES=true` to select smaller local images starting in CLI v2.117.0. Automatic runtime selection in v2.119.0 prefers Docker over Podman.

```sh
SUPABASE_USE_SLIM_IMAGES=true supabase start
```

### Stable OrioleDB configuration key

Rename `experimental_oriole` to `oriole` when upgrading to CLI v2.119.0 and `@supabase/config` v0.11.0.

### Studio idle lifetime

CLI v2.119.0 keeps Studio active for five minutes after the last request.

### Mailpit data isolation

CLI v2.119.0 gives each stack its own Mailpit database.

### Stack ID prefixes and bulk destruction

From v2.120.0, every `--stack-id` accepts the eight-character ID printed by `supabase stack list` or any unique prefix of at least four characters. From v2.121.0, repeat the flag to destroy several stacks in one command.

```sh
supabase stack destroy --stack-id a1b2c3d4 --stack-id e5f6a7b8
```

### Shared CLI update-check cache

From v2.120.0, `supabase --version` and commands run outside a project use the update-check result in `~/.supabase/cli-latest` for up to 10 hours.

### Local OrioleDB version

In v2.121.0, set `orioledb_version` under `[db]` in `supabase/config.toml` to select the local OrioleDB version.

### Local endpoint port changes

In v2.121.0, a stopped stack picks up changes to configured endpoint ports on its next start.

### Stack service version lock

In v2.122.0, stack mode can pin and override published service versions in `supabase/supabase.lock` and match hosted service versions after `supabase link`. Commit the lock file to reproduce the same service versions across local environments.

### Stack selection and logs

Use `supabase logs` for local and hosted logs, with an interactive explorer or structured output. In v3.3, replace `--stack-id` with `--stack <name-or-id>` on `supabase stack` subcommands, and use `--stack` or `SUPABASE_STACK` with stack-backed `db`, `migration`, `inspect`, `storage`, `gen types`, `test db`, `seed buckets`, and `functions serve` commands. A missing or stopped selected stack fails explicitly. Only `supabase logs` keeps the old flag as a hidden alias.

### Pruning orphaned local stacks

From v3.2, `supabase stack prune --dry-run` lists stacks whose project directories are gone, such as deleted worktrees. Run `supabase stack prune --yes` to remove them in an unattended run.

### Stack opt-in and native runtime

To switch an existing project to the experimental stack, remove the fixed ports and set `[experimental].stack = true`. Run `supabase start --runtime native` to start without a container engine. v3.4 also supports running that native backend inside rootless Podman or Distrobox environments.

### Local Postgres version floor

v3.2 rejects `db.major_version = 13` during config validation. Set it to 14, 15, or 17, with 17 the upgrade target. Postgres 14 emits an end-of-life warning on `start` and `db start`.

### Local API TLS and connection pool

In v3.2, `[api.tls]` enables HTTPS on the experimental stack API port with the built-in cert or custom `cert_path` and `key_path`. It applies at the next `stack start`, keeps loopback HTTP available, and supports macOS container runtimes. Linux Docker and Podman fail the TLS start check. Set `[api].db_pool` to size the local PostgREST pool without changing the hosted pool.

### Local stack container limits

From v3.2, set `memory` and `cpus` under `[local.services.<name>.container]`. Changes appear as drift until a stop and start, disable swap, and apply to containers only.

```toml
[local.services.db.container]
memory = "2GiB"
cpus = 1.5
```

## Local logs, tracing, and Studio snippets

### ARM page-size support for local Analytics

CLI v2.84.2 upgrades the local Analytics log collector from Vector 0.28.1 to 0.53.0 to support ARM hosts affected by memory page-size incompatibilities.

### Local Analytics startup order

The CLI v2.84.3 prerelease waits for Logflare before starting Vector, resolving a startup race in local log collection.

### Local Analytics access to Docker

Local log collection requires access to the Docker logging driver. Configure the `/var/run/docker.sock` socket mount on Linux or macOS, or expose the Docker daemon at `tcp://localhost:2375` on Windows. The default Postgres backend stores logs in the `_analytics` schema.

### Retained local stack logs

In CLI v2.120.0, service output persists across restarts and owner exits in `<stateRoot>/<stackId>/logs/` and reaches Studio through Analytics. `supabase stack logs` prints retained history by default, with `--since`, `--tail`, and `--service` filters. Use `-f` or `--follow` for live output. From v2.121.0, Studio's API Gateway logs include requests through the local stack gateway.

```sh
supabase stack logs --tail 100
```

### Opt-in CLI tracing

In v2.120.0, set `SUPABASE_TRACE_FILE` for a JSON trace of one CLI run or `SUPABASE_OTLP_ENDPOINT` to export OpenTelemetry spans to a collector. Traces cover migrations, containers, API operations, and database queries.

```sh
SUPABASE_TRACE_FILE=cli-trace.json supabase status
```

### Local Studio SQL snippets

CLI v2.72.7 and later save local Studio snippets under `supabase/snippets`. Commit that directory to share the snippets with teammates, whose local Studio picks them up automatically.

## Local Auth, Functions, Storage, and connection security

### Local Auth email template files and notification templates

Set `subject` and `content_path` under `[auth.email.template.<flow>]` and restart the local stack. For `[auth.email.notification.<event>]`, also set `enabled = true`. Copy the templates into the hosted project's Email Templates settings to use them there.

```toml
[auth.email.template.invite]
subject = "You are invited"
content_path = "./supabase/templates/invite.html"
```

```html
<a href="{{ .ConfirmationURL }}">Accept invitation</a>
```

The CLI v2.84.5 prerelease mounts configured notification email templates in local Auth so you can test those emails with the local stack.

### Local Edge Function inspector modes

`--inspect-mode run` accepts a debugger connection during execution, `brk` breaks at the first line, and `wait` delays execution until a debugger attaches. `--inspect` aliases `brk`. Add `--inspect-main` with either inspector flag to attach to the main worker. The port defaults to 8083 and is configurable via `[edge_runtime].inspector_port`.

```bash
supabase functions serve --inspect-mode wait
```

### JWKs in the local Edge Function environment

The CLI v2.84.0 prerelease exposes JWKs through an environment variable that local Edge Functions can read for JWT verification.

### Gateway reload after local Edge Runtime restarts

The CLI v2.84.4 prerelease reloads Kong after the local Edge Runtime restarts so function requests reach the restarted runtime.

### Storage delete confirmation

Starting in CLI v2.118.0, `supabase storage rm` requires explicit confirmation.

### Local Storage routing

In CLI v2.118.0, local Storage commands target the managed development stack. CLI v2.119.0 makes resumable uploads and S3 endpoints work through the gateway on Docker Desktop for macOS.

### Served Edge Function slug

CLI v2.117.0 exposes a served Edge Function’s slug in its environment.

### Edge Function configuration and tests

CLI v2.119.0 loads function `deno.json` files as Deno configuration. Edge Function tests gain a new entry point and a Promise-based API.

### Local database connection requirements

CLI v2.118.0 treats only verifying SSL modes as requiring local TLS. Starting in v2.119.0, database socket connections require authentication.

### Native Postgres CA trust

From v2.121.0, native Postgres trusts the host CA bundle, including custom CAs installed there.

### Noninteractive Edge Function output

In v2.121.0, noninteractive `supabase functions serve` defaults to `stream-json` output.

### TLS settings for linked database commands

In v2.122.0, direct connections such as `db push --linked` read `PGSSLMODE`, `PGSSLROOTCERT`, `PGSSLCERT`, and `PGSSLKEY` from the shell. Remote `db dump` and the initial `db pull` pass the resolved settings to `pg_dump`.

```sh
PGSSLMODE=verify-full PGSSLROOTCERT=./project-ca.crt supabase db push --linked
```

### Dynamic imports in API-based Function deployment

CLI v2.122.0 packages multiline dynamic imports and dynamic imports with import attributes when deploying Edge Functions with `supabase functions deploy --use-api`.

### Test SMS OTP numbers

Use the full phone number with country code in `[auth.sms.test_otp]` to match a test login to a fixed code. CLI v2.122.0 updates the `supabase init` example to use that format.

```toml
[auth.sms.test_otp]
"+14152127777" = "123456"
```

### PostgREST readiness with request hooks

From v2.122.0, the local stack's `rest` service can become ready when a `db_pre_request` hook rejects requests missing an application header.

### Database TLS and advisor targets

By v3.2, linked database connections verify the server certificate against the hosted project CA, including `db push` and `db dump`. For an explicit Postgres URL, `db push` can fall back to plaintext when `sslmode` is unset or `prefer`. `db advisors --remote` fetches results without a database connection, and local `db advisors` lints all schemas exposed in `[api]`.

### Local gateway CORS

From v3.1, the experimental gateway returns 200 for its CORS preflights. For `/functions/v1`, the function must provide its own CORS headers because the gateway has stopped adding `Access-Control-Allow-Origin: *`.

### Local Auth templates and Edge Function environment

The experimental stack reads Auth template `content_path` files on every fetch starting in v3.1, so editing the template file takes effect without a restart. Local Functions preserve the case of `[edge_runtime.secrets]` keys and load `supabase/functions/<slug>/.env`. From v3.2, stack Functions connect as `postgres`, and the stack runs `roles.sql` once as `postgres`.

## Branch creation, deployment, and integration

### Preview and persistent branch lifecycles

Each branch has its own instance, endpoints, and API credentials. Preview branches pause after inactivity, wake on the first request (which can time out), and are deleted when their pull request closes or merges. Persistent branches stay available across inactivity and pull request closure.

### Persistent branch configuration

Push `supabase/config.toml` to sync base settings to matching ephemeral Git branches. For a persistent branch, create it with `supabase --experimental branches create --persistent` and use the `BRANCH PROJECT ID` from `supabase --experimental branches list` in the remote block. On merge, the integration applies and logs configuration changes only when the target project ID matches a declared remote.

```toml
[remotes.staging]
project_id = "staging-branch-project-ref"

[remotes.staging.db.seed]
enabled = true
sql_paths = ["./seeds/staging.sql"]
```

### Branch-scoped secrets

Set secrets separately for every branch that needs them, then reference them as `"env(SECRET_NAME)"` in `config.toml`.

```bash
supabase secrets set --project-ref "$BRANCH_REF" --env-file ./supabase/.env
```

### Encrypted preview configuration

Use `npx @dotenvx/dotenvx set SECRET_NAME "$SECRET_VALUE" -f supabase/.env.preview` to generate the encrypted value and its decryption key. Commit the encrypted `supabase/.env.preview` for preview deployments, upload the keys with `supabase secrets set --env-file supabase/.env.keys` against the linked project, and keep `.env.keys` out of Git.

Use `"env(SECRET_NAME)"` to read a variable from the environment, or use `"encrypted:<ciphertext>"` directly in the fields listed below. Use `env()` for other fields.

- `studio.openai_api_key`, `db.root_key`, and entries in `db.vault` and `edge_runtime.secrets`.
- `auth.publishable_key`, `auth.secret_key`, `auth.jwt_secret`, `auth.anon_key`, `auth.service_role_key`, `auth.email.smtp.pass`, `auth.captcha.secret`, and `auth.external.*.secret`.
- `auth.hook.<hook>.secrets` for `mfa_verification_attempt`, `password_verification_attempt`, `custom_access_token`, `send_sms`, `send_email`, and `before_user_created`.
- `auth.sms.twilio.auth_token`, `auth.sms.twilio_verify.auth_token`, `auth.sms.messagebird.access_key`, `auth.sms.textlocal.api_key`, and `auth.sms.vonage.api_secret`.

### Automatic preview creation and checks

Enable **Automatic branching** in the Git integration. **Supabase changes only** restricts creation to branches with changes in the configured Supabase directory. Require the `Supabase Preview` status check to block merges when preview migrations fail.

### Automatic production deployment

Enable **Deploy to production** for pushes and merges to the configured production Git branch. By default, deployment applies only new migrations and the Edge Functions and Storage buckets declared in `config.toml`. Deploy API settings, Auth settings, and seed data separately.

### Production Git branch mapping

The base project always serves as the production environment. To deploy from a different Git branch, change the production branch name in **Project Settings → Integrations**.

### Dashboard merge requests

Enable **Branching via dashboard** in the user menu and use a merge request to merge public schema and Edge Function changes into main. Resolve migration conflicts on the preview and delete removed functions manually on main. Branch creation omits dashboard-created custom roles and replays existing main migrations when present.

### Updating a dashboard branch from main

**Update branch** pulls production changes into an out-of-date preview. It replaces branch copies of functions that already exist in production and preserves functions created only on the preview.

### Branch deployment dependencies

The deployment runs Clone, Pull, Health, Configure, Migrate, Seed, and Deploy, skipping dependent steps when a prerequisite fails. Git-connected branches rerun this workflow on each push and apply `config.toml` in Configure. Health waits up to two minutes, Migrate applies pending migrations and Vault secrets, and Deploy updates changed Edge Functions and their secrets.

### Incremental preview migrations and seeds

Previews start without production data, apply only pending migrations in timestamp order, and seed once at creation from `supabase/seed.sql` by default. To replay edited migrations or seeds, push the changes, delete the preview, and close and reopen its pull request. Recreation discards data written to the old preview.

### Custom ORM migrations and seed scripts

In GitHub Actions, wait for `Supabase Preview` to succeed on the pull request's head SHA. Set `SUPABASE_ACCESS_TOKEN` and `SUPABASE_PROJECT_ID` in the migration job and export the preview credentials for subsequent steps.

```bash
supabase --experimental branches get "$GITHUB_HEAD_REF" -o env >> "$GITHUB_ENV"
```

Run the ORM or seed script in a later step using `POSTGRES_URL_NON_POOLING`.

### Persistent branch deployment webhooks

Set a notification URL on the persistent branch to receive the Standard Webhooks event `run.completed`. Use `data.project_ref`, `data.details_url`, and `data.action_run` to identify the branch, find its logs, and inspect the run's failure and step statuses.

```bash
supabase branches update "$BRANCH_REF" --notify-url "$WEBHOOK_URL"
```

### Frontend Preview Deployments synchronization

With both integrations installed and the projects linked, opening a pull request syncs the matching backend branch's environment variables to the frontend preview. The integration then redeploys the pull request's latest frontend deployment to pick up the variables. [Preview Deployments integration](https://vercel.com/integrations/supabase)

### Dashboard branching is the default

Create branches directly in the Dashboard. The GitHub integration is optional for this workflow.

## Account and notebook tools

### Account and notebook commands

In CLI v2.118.0, run `supabase whoami` to check the current account and `supabase notebooks pull` or `supabase notebooks push` to sync notebooks.
