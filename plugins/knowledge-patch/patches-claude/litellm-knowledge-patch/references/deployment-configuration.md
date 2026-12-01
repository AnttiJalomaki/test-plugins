# Deployment configuration

## Configuration sources, credentials, and model exposure

### Config path from the environment

Set `CONFIG_FILE_PATH` to start the proxy with a mounted config file using its regular startup command.

```sh
CONFIG_FILE_PATH=/path/to/config.yaml litellm
```

### Config from an object-storage bucket

Set the bucket name and object key in the proxy process's environment before starting it. Set `LITELLM_CONFIG_BUCKET_TYPE=gcs` for GCS and omit the type for S3.

```sh
export LITELLM_CONFIG_BUCKET_NAME=proxy-configs
export LITELLM_CONFIG_BUCKET_OBJECT_KEY=proxy_config.yaml
```

### Reusable named credentials

Define shared connection settings in top-level `credential_list` and reference them from each deployment's `litellm_params.litellm_credential_name`. Values accept `os.environ/` references, and the `credential_info` mapping is required even when empty.

```yaml
credential_list:
  - credential_name: shared
    credential_values:
      api_base: os.environ/UPSTREAM_API_BASE
      api_key: os.environ/UPSTREAM_API_KEY
      api_version: os.environ/UPSTREAM_API_VERSION
    credential_info: {}
model_list:
  - model_name: chat
    litellm_params:
      model: azure/chat-deployment
      litellm_credential_name: shared
```

### Environment references and team model writes

(1.93.0) Database-backed model definitions resolve `os.environ/` references across their configuration fields. For example, use `os.environ/UPSTREAM_API_KEY` to read credentials from the proxy environment.

Starting in v1.108.11, only proxy administrators can set `os.environ/` references when creating or updating team models. Team administrators receive HTTP `403` for those writes.

### API keys for JSON-configured deployments

In v1.108.15, keyless JSON-configured deployments affected by the new credential check return HTTP `401`. Supply `api_key` in the deployment or set its provider's API key environment variable.

### Credentials for `azure` deployments on `/openai/v1`

Starting in v1.108.16, affected `azure` deployments with a `/openai/v1` base need a deployment `api_key` or the `AZURE_API_KEY` environment variable. Update deployments that previously inherited `OPENAI_API_KEY`.

### Environment-scoped model exposure

Set the proxy process's `LITELLM_ENVIRONMENT` to `production`, `staging`, or `development`. Set `model_info.supported_environments` on a deployment to list the environments where the proxy should expose it.

```yaml
model_info:
  supported_environments: [staging, production]
```

### Model list token limits

(1.93.0) `/v1/models` uses the model cost map for token limits and treats malformed configured limits as absent.

### Per-model prompt templates

Set prompt framing in a deployment's `litellm_params` to customize how messages become a prompt. `roles` wraps each message according to its role, `initial_prompt_value` and `final_prompt_value` frame the whole prompt, and `bos_token` and `eos_token` configure boundary tokens.

```yaml
litellm_params:
  model: huggingface/org/chat-model
  api_base: os.environ/CHAT_MODEL_API_BASE
  initial_prompt_value: ""
  final_prompt_value: "Assistant: "
  roles:
    system: {pre_message: "System: ", post_message: "\n"}
    user: {pre_message: "User: ", post_message: "\n"}
    assistant: {pre_message: "Assistant: ", post_message: "\n"}
```

### Tokenizer for the proxy token counter

Set `model_info.custom_tokenizer` to use a custom tokenizer from a model repository for that model in `/utils/token_counter`. Supply the tokenizer repository's `identifier` and `revision`, plus `auth_token` if access requires it.

```yaml
model_info:
  custom_tokenizer:
    identifier: org/tokenizer-repo
    revision: main
    auth_token: os.environ/TOKENIZER_API_KEY
```

### API documentation routes

Set `NO_DOCS=True` to disable the Swagger UI at the proxy root or `NO_REDOC=True` to disable `/redoc`, then restart the proxy.

## Database connections and configuration reloads

### Per-worker database pool

Under `general_settings`, `database_connection_pool_limit` defaults to 10 connections per worker process. Multiply the limit by the total number of workers across replicas to size the database connection budget, and set `database_connection_timeout` in seconds to bound connection calls.

### Prisma connection URL settings

In `general_settings`, `database_connect_timeout` bounds opening a new connection and `database_socket_timeout` sets the socket timeout, both in seconds. The proxy applies them to `DATABASE_URL` and `DIRECT_URL`, leaves Prisma's defaults in effect when they are unset, and lets `database_extra_connection_params` pass through arbitrary URL parameters that override proxy-added values for the same keys.

```yaml
general_settings:
  database_connect_timeout: 15
  database_socket_timeout: 300
  database_extra_connection_params:
    sslmode: require
```

### Prepared statements with transaction pooling

Set `general_settings.database_disable_prepared_statements: true` to add `pgbouncer=true` to the Prisma URL and prevent reuse of server-side prepared statements with transaction pooling or across schema changes. An explicit `pgbouncer` in `database_extra_connection_params` takes precedence.

### Database reader endpoint

Set `DATABASE_URL_READ_REPLICA` to send read-only queries to a replica while writes continue to use `DATABASE_URL`. With `IAM_TOKEN_DB_AUTH=True`, reader and writer tokens are refreshed together, and experimental componentized deployments can assemble the reader URL from `DATABASE_HOST_READ_REPLICA` and related `DATABASE_*_READ_REPLICA` variables.

### Database statement and lock deadlines

Set `general_settings.database_statement_timeout` to limit how long a PostgreSQL statement can run and `database_lock_timeout` to limit how long it can wait for a lock. Both values are in seconds and default to no limit, and the statement deadline applies to `DATABASE_URL` while migrations use `DIRECT_URL` without that deadline.

```yaml
general_settings:
  database_statement_timeout: 30
  database_lock_timeout: 5
```

### Database configuration and periodic reloads

When `general_settings.store_model_in_db` is enabled, all supported object types load from the database by default, and `supported_db_objects: [models, guardrails]` limits loading to those types. Set `general_settings.proxy_config_reload_interval_seconds` or `PROXY_CONFIG_RELOAD_INTERVAL_SECONDS` at startup to control the per-pod refresh interval, which defaults to 30 seconds.

(1.97.0) The proxy persists periodic reload schedule state across restarts. Scheduled reloads also run with `store_model_in_db` disabled.

### Database startup failures

(1.97.0) The proxy can start without its database after a recoverable outage. Other database startup errors prevent it from serving without the database.

## Migrations and upgrade cleanup

### Offline container migrations

(1.93.0) The runtime image bundles the migration CLI and engines at a fixed path, so fresh-database migrations can run offline under arbitrary user IDs.

### Migration failure mode

The standalone migration entrypoint used by Docker and Helm fails the job on a migration error by default. For migrations run at proxy startup, set `ENFORCE_PRISMA_MIGRATION_CHECK=true` or pass `--enforce_prisma_migration_check` to exit on failure. Standalone migrations accept `ENFORCE_PRISMA_MIGRATION_CHECK=false` to log the error and continue.

### Prisma migration command timeouts

`LITELLM_PRISMA_BOOTSTRAP_TIMEOUT` sets the toolchain bootstrap deadline in seconds and defaults to `600`, while `LITELLM_PRISMA_COMMAND_TIMEOUT` defaults to `60` for ordinary Prisma commands. `LITELLM_PRISMA_MIGRATE_DEPLOY_TIMEOUT` overrides the deadline for `prisma migrate deploy`, which otherwise uses the greater of 600 seconds and the ordinary command timeout.

### Migration checks and spend-log indexes

On the v1.103 branch, v1.103.3 enforces the proxy migration check by default. The migrations and the sanity check leave creation of the hand-built `SpendLogs` indexes to separate provisioning.

### Migration dry run and spend-log indexes

In v1.109.0, the pre-migration check runs pending migrations and rolls them back, and the upgrade checks whether existing spend-log rows would prevent creation of the `(api_key, startTime)` index. Versions v1.103.11 and v1.104.9 build missing spend-log lookup indexes after migrations.

### Vector-store metadata cleanup

When upgrading to v1.106.1, run `db_scripts/strip_vector_store_internal_metadata.py` for vector stores created before that release. It removes proxy-added metadata keys that can cause HTTP `400` on metadata updates.

## Release verification and trust bundles

### Image and chart verification

(1.97.0) Docker release images are signed with Cosign. Verify the image against the public key pinned to the signing key’s original commit.

```sh
cosign verify \
  --key https://raw.githubusercontent.com/BerriAI/litellm/0112e53046018d726492c814b3644b7d376029d0/cosign.pub \
  ghcr.io/berriai/litellm:v1.97.0
```

Starting with v1.103.8, v1.104.6, v1.105.4, and v1.106.3, Docker images and Helm charts use the Cosign key from commit `e82a3c646908ba0a6ee0beddc4310d7a6cac4065`. Update CI verification and admission policies that pin `cosign.pub` to the new key, whose SHA-256 is `e3fe3e08c44b16407fe0b37c43b4f8b603b3a0f4ee74c29e647bc022d762c2c0`.

```sh
cosign verify \
  --key https://raw.githubusercontent.com/BerriAI/litellm/e82a3c646908ba0a6ee0beddc4310d7a6cac4065/cosign.pub \
  ghcr.io/berriai/litellm:v1.106.3
```

Starting with v1.106.11, v1.108.10, v1.109.2, and v1.110.1, verify the release images against the release workflow's certificate identity and OIDC issuer. Apply the same flags to the database, non-root, and Docker Hub images.

```sh
cosign verify \
  --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/berriai/litellm:v1.108.10
```

### Root CA removal

The SDK, proxy, and container trust bundles drop the `eMudhra` root CA in v1.103.8, v1.104.6, v1.105.4, and v1.106.3. TLS verification can fail for endpoints that relied on that bundled root.

### Rolling LTS image tag

Run `docker pull ghcr.io/berriai/litellm:lts` to fetch the latest LTS patch.

## Runtime, containers, and Helm

### Python and native SDK runtime

(1.93.0) The package now installs on Python 3.14. Its declared upper bound is `<3.15`.

The v1.98.1 container image pins its Python runtime to Python 3.13.

Version v1.109.0 supports Python 3.15. `import litellm` now raises `ImportError` if the installation is missing the `_native` extension.

### Container OpenSSL runtime

The v1.108.19 Docker images bundle OpenSSL 3.5 LTS for Prisma.

### Admin UI build runtime

(1.97.0) Use Node.js 24 to build the Admin UI. The dashboard bootstrap selects the supported Node version through `nvm` or `fnm`.

### Utilities in the UI container

The slim UI image in v1.108.11, v1.109.2, and v1.110.1 removes `curl`. Use `wget` or `nc` for in-container probes.

### Standalone Lens Helm chart

Remove `lensWorker.enabled` from Helm values before upgrading to v1.106.7 so the chart renders. In v1.109.0, deploy Lens from its own chart and configure the proxy chart's `lens.*` values to connect to it.

### Disk cache removal

In v1.109.0, `cache_params.type: disk` prevents proxy startup. Set `cache_params.type` to `local` or `redis` before upgrading.

### Helm ingress backends

In v1.109.0, set `serviceName` and `servicePort` on entries in `ingress.extraPaths` to route those paths to custom Services.

### Offline operation

Set `LITELLM_OFFLINE_MODE=true` in v1.109.0 to disable the proxy's own outbound fetches. Set `LITELLM_DISABLE_LATEST_RELEASE_CHECK=true` to disable just the release check.

## Source attribution

Versioned source batches represented here: `1.93.0`, `1.97.0`, `2026-09-litellm-release-notes`, `2026-10-litellm-release-notes`, `2026-11-litellm-release-notes-1`, `2026-11-litellm-release-notes-2`.
