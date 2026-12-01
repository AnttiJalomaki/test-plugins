# Self-hosting and operations

## Upgrade and setup compatibility

### Upgrade path around the v4.18.0 setup failure

Release context: `2026-09-zitadel-zitadel-release-notes`.

Use v4.19.2 or later for 4.x deployments and skip v4.18.0, which fails during setup. v4.19.0 fixes the setup failure, and v4.19.1 batches the unique-constraint owner backfill in setup step 79. [Setup failure](https://github.com/zitadel/zitadel/issues/12780) · [Setup fix](https://github.com/zitadel/zitadel/issues/12785) · [Batched backfill](https://github.com/zitadel/zitadel/issues/12803) · [v4.19.2 upgrade recommendation](https://github.com/zitadel/zitadel/releases/tag/v4.19.2)

Release context: `2026-10-zitadel-zitadel-release-notes`.

Starting in v4.19.4, setup skips the unique-constraint backfill once it has been finalized. [Setup change](https://github.com/zitadel/zitadel/issues/12833)

### CockroachDB removal

Release context: `2025-05`.

v3.0.0 removes CockroachDB support. Migrate to PostgreSQL with the `mirror` CLI before upgrading. [Mirror CLI documentation](https://zitadel.com/docs/self-hosting/manage/cli/mirror)

### Decimal event positions and advisory 10016

Release context: `2025-05`.

v2.65.10, v2.70.12, v2.71.11, and v3.2.2 use decimal event positions and include mirror fixes. Follow technical advisory 10016 before upgrading to any of these versions. [Technical advisory 10016](https://zitadel.com/docs/support/advisory/a10016)

Release context: `2025-06`.

v2.66.18, v2.67.15, v2.68.11, and v2.69.11 adopt decimal event positions and include mirror fixes. Follow technical advisory 10016 when upgrading to these versions. [Technical advisory 10016](https://zitadel.com/docs/support/advisory/a10016)

### Setup cleanup, compatibility, and migration fixes

Release context: `2025-05`.

Starting in v3.0.0, setup automatically cleans up failed steps after its process is killed, so operators can rerun setup after an interruption.

Release context: `2026-02`.

v4.11.0 makes setup compatible with PostgreSQL 18 and fixes a failure in setup step 69. [PostgreSQL compatibility](https://github.com/zitadel/zitadel/issues/11484) · [Setup step 69](https://github.com/zitadel/zitadel/issues/11503)

Release context: `2026-06`.

v4.15.2 fixes setup’s database connection handling after migration steps 40, 64, and 70. [Setup connection fix](https://github.com/zitadel/zitadel/issues/12293)

Release context: `2025-12`.

v4.7.3 synchronizes membership roles from projections. v4.7.4 corrects the setup check that determines whether to run that synchronization. [Role synchronization](https://github.com/zitadel/zitadel/issues/11178) · [Setup check](https://github.com/zitadel/zitadel/issues/11180)

## Compose, Helm, and configuration

### Docker Compose deployment

The Compose v2 pack under `deploy/compose/` starts Traefik, the API, Login, and PostgreSQL on `http://localhost:8080`. Set `ZITADEL_DOMAIN`, `ZITADEL_EXTERNALPORT`, and `ZITADEL_EXTERNALSECURE` to match the public endpoint. Add the matching `docker-compose.mode-letsencrypt.yml`, `docker-compose.mode-external-tls.yml`, or `docker-compose.mode-local-tls.yml` as a second `-f` file for ACME, upstream TLS termination, or a local self-signed certificate.

```sh
curl -fsSLO https://raw.githubusercontent.com/zitadel/zitadel/main/deploy/compose/docker-compose.yml
curl -fsSLO https://raw.githubusercontent.com/zitadel/zitadel/main/deploy/compose/.env.example
cp .env.example .env
docker compose up -d --wait
```

### Compose replicas and upgrades

Add `docker-compose.prodlike.yml` to run `zitadel-init` and `zitadel-setup` as one-shot services. With both Compose files selected, use `up -d --scale zitadel-api=3` to scale the API after the database jobs. For updates, change `ZITADEL_VERSION` in `.env` and run `pull` and `up -d --wait` with the deployment's Compose files.

### Compose cache and tracing profiles

Start with `--profile cache` to bring up the bundled Redis service and select Redis for the object caches you want to enable. For traces, place `otel-collector-config.yaml` from the pack beside the Compose file, set `ZITADEL_INSTRUMENTATION_TRACE_EXPORTER_TYPE=grpc`, and start with `--profile observability`. The collector logs traces to stdout by default. To export them, enable the `otlp` exporter in that file and set `OTEL_BACKEND_ENDPOINT`.

### Init, setup, and runtime commands

`zitadel start-from-init` runs all three phases on a fresh deployment. For an initialized database, run `zitadel start-from-setup` or run `zitadel setup` once with each new version before rolling out replicas on `zitadel start`. Pass `--init-projections=true` to setup to catch up projections before starting the API. The Helm chart runs init and setup in dedicated jobs.

### Runtime and first-instance configuration

Pass runtime YAML with `--config` and setup-step YAML with `--steps`. Both flags can be repeated to merge files. Put defaults for new instances under `DefaultInstance` in the runtime config and first-instance overrides under `FirstInstance` in the steps file. The corresponding `ZITADEL_DEFAULTINSTANCE_*` and `ZITADEL_FIRSTINSTANCE_*` variables apply at instance creation. Use the Console or Admin API to update an existing instance.

Release context: `2025-11`.

v4.6.5 allows self-hosted deployments to set feature flags through environment variables. [Feature flag configuration](https://github.com/zitadel/zitadel/issues/11030)

Release context: `2026-03`.

v4.12.0 lets operators configure trusted domains during initial instance setup. [Instance setup change](https://github.com/zitadel/zitadel/issues/11169)

Release context: `2026-04`.

Starting in v4.13.1, instance setup skips initialization emails for the administrators it creates. [Setup email change](https://github.com/zitadel/zitadel/issues/11744)

### Database master key

Supply a `masterkey` of exactly 32 bytes and keep it outside the database. Make the same key available when restoring a database backup so the deployment can decrypt its stored secrets. [Self-hosted configuration](https://zitadel.com/docs/self-hosting/manage/configure)

Pass the key with `--masterkey "$ZITADEL_MASTERKEY"`, use `--masterkeyFromEnv` to read `ZITADEL_MASTERKEY` directly, or provide a mounted file with `--masterkeyFile /run/secrets/masterkey`.

### Helm with external PostgreSQL

Set `postgresql.enabled: false` to replace the quickstart's bundled database. Use the `postgres` maintenance database in the DSN if the chart's init job must provision the application database, or the pre-provisioned application database for schema-only bootstrap. Reference the key named `masterkey` using `zitadel.masterkeySecretName`, and inject the DSN through `zitadel.env`.

```yaml
postgresql:
  enabled: false
zitadel:
  masterkeySecretName: zitadel-masterkey
  env:
    - name: ZITADEL_DATABASE_POSTGRES_DSN
      valueFrom:
        secretKeyRef:
          name: zitadel-db-credentials
          key: dsn
  dbSslCaCrtSecret: postgres-ca-cert
  dbSslCaCrt: ca.crt
```

With those CA values, use `sslrootcert=/db-ssl-ca-crt/ca.crt` in the DSN.

### Helm configuration and cleanup

Configure runtime settings under `zitadel.configmapConfig`, for example `zitadel.configmapConfig.SystemAPIUsers.<name>.KeyData` for an RSA PEM public key used by a System API user. Helm uninstall leaves hook resources behind. Check the release namespace for remaining hook Jobs and their supporting resources during teardown.

### FIPS 140-3 builds

Release context: `2026-08`.

v4.16.0 adds a FIPS 140-3 compliant build and runtime checks.

### Build date without linker flags

Starting in v4.9.1, builds populate the build date even when no date is supplied through Go's `-ldflags`. [Build date fallback](https://github.com/zitadel/zitadel/issues/11316)

## PostgreSQL and caches

### Managed PostgreSQL schema bootstrap

After provisioning a PostgreSQL role and a database it owns, run `zitadel init schema` (alias `zitadel init zitadel`) with the service credentials to create the base schemas and tables before setup. This path requires no admin credentials. To use the full init command against pre-provisioned resources, `Database.postgres.Admin.ExistingDatabase` bypasses database and role creation and grant steps.

```sh
export ZITADEL_DATABASE_POSTGRES_DSN='postgresql://zitadel:password@db.example.com:5432/zitadel?sslmode=require'
zitadel init schema
zitadel start-from-setup --masterkeyFromEnv
```

Release context: `2026-01`.

Starting in v4.10.0, database initialization skips privileged commands for objects that already exist. This lets operators rerun initialization without the privileges needed to create those objects. [Database initialization change](https://github.com/zitadel/zitadel/issues/11021)

Release context: `2026-08`.

v4.17.0 skips `CREATE USER` when the PostgreSQL role already exists, avoiding password exposure in PostgreSQL logs on that path.

### PostgreSQL connection settings

The supported PostgreSQL range is 14–18. Set `Database.postgres.DSN` or `ZITADEL_DATABASE_POSTGRES_DSN`, and configure `MaxOpenConns`, `MaxIdleConns`, `MaxConnLifetime`, and `MaxConnIdleTime` alongside the DSN. For certificate and hostname verification, use a DSN query such as `?sslmode=verify-full&sslrootcert=/path/to/ca.crt`.

Release context: `2026-03`.

v4.13.0 accepts DSN or URL connection strings for PostgreSQL and Redis. [Connection string support](https://github.com/zitadel/zitadel/issues/11729)

Release context: `2025-10`.

Starting in v4.4.0, the server waits for its initial database connection during startup. [Release change](https://github.com/zitadel/zitadel/issues/10869)

### PostgreSQL credential rotation

Rotate the role's password in PostgreSQL and update the configured DSN. If you switch roles, also transfer ownership and grant access to the existing database objects manually. Init provisions missing resources and leaves existing credentials and ownership intact.

### Cache connector selection

Enable a connector under `Caches.Connectors`, then select it separately for `Instance`, `Milestones`, and `Organization`. Each object defaults to disabled and can set `MaxAge` and an idle lifetime with `LastUsage`. PostgreSQL and memory connectors require `AutoPrune`, and local memory caches can serve different values across replicas until expiry.

```yaml
Caches:
  Connectors:
    Redis:
      Enabled: true
      URL: rediss://redis.example.com:6380
  Instance:
    Connector: redis
    MaxAge: 1h
    LastUsage: 10m
```

### Redis database allocation and fallback

Use standalone Redis or Valkey. `rediss://` uses server-authenticated TLS through the container trust store. Reserve Redis indexes for ZITADEL because it issues `FLUSHDB` on its cache databases. `Caches.Connectors.Redis.DBOffset` sets the base for purpose-specific indexes, and the URL's database path is ignored. When the Redis circuit breaker opens, queries fall back to PostgreSQL until the cache is available again.

### Organization cache isolation across instances

Release context: `2025-06`.

v2.70.13, v2.71.12, and v3.2.3 prevent one instance from overwriting another instance's cached organization data. [Release change](https://github.com/zitadel/zitadel/issues/10012)

## Reverse proxies, hosts, and TLS

### External URL changes and TLS

Set `ExternalDomain`, `ExternalPort`, and `ExternalSecure` to the public URL and rerun `zitadel setup` after changing any of them. Preserve the request's original `Host`, or set the `host` directive of `Forwarded` to that value, so the API can match the instance. Use `--tlsMode external` for a proxy-terminated HTTPS endpoint with a cleartext upstream, `disabled` for plain HTTP, or `enabled` for TLS on the API itself with `TLS.CertPath` and `TLS.KeyPath`.

Release context: `2025-05`.

v3.0.0 corrects SAML and OIDC issuer handling behind a proxy. v2.70.12, v2.71.11, and v3.2.2 validate the forwarded protocol header and support HTTPS enforcement.

### Proxy routing for the API and Login

Route `/ui/v2/login` to the Login container (default port 3000) and all other paths to the API (default port 8080). Use h2c to the API when the proxy terminates TLS. In Helm, enable `ingress.enabled` and `login.ingress.enabled` for separate route definitions. For Gateway API, leave both disabled and send the two path prefixes to the `zitadel-login` and `zitadel` Services, both on Service port 8080 in the chart example.

Release context: `2025-09`.

v4.3.0 corrects how Login resolves its public host when served behind a reverse proxy. [Release change](https://github.com/zitadel/zitadel/issues/10770)

Release context: `2025-10`.

The Login UI serves traffic over both IPv4 and IPv6 starting in v4.4.0. [Release change](https://github.com/zitadel/zitadel/issues/10554)

### Public-host validation and notification fallback

Release context: `2026-11-zitadel-zitadel-release-notes`.

In v4.20.3, send a single plain host with an optional port, as in `x-zitadel-public-host: login.example.com:8443`. An invalid value returns HTTP 400 with `invalid public host` (`HTTP-Rk7pX`). [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

Release context: `2026-10-zitadel-zitadel-release-notes`.

v4.19.5 rejects requests with invalid public-host headers. Check the public-host value forwarded by your reverse proxy if requests fail after upgrading. [Host validation change](https://github.com/zitadel/zitadel/commit/6493aa908ca45f0f39f759071a149a9aa634961f)

Release context: `2025-10`.

v2.71.18, v3.4.3, and v4.6.0 sanitize host headers before using them to process requests. [Release change](https://github.com/zitadel/zitadel/commit/7520450e112334d1433ceede4d8626a01737f255)

Release context: `2026-11-zitadel-zitadel-release-notes`.

In v4.20.3, links use the instance's primary domain if the host that triggered the notification is invalid. This also applies to notifications queued before the upgrade. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

### Caddy and gRPC-gateway error responses

If error responses hang because Caddy is forwarding `TE: trailers`, remove that header on the API upstream.

```caddyfile
reverse_proxy h2c://zitadel:8080 {
    header_up -TE
}
```

### Outbound TLS certificate trust

Release context: `2026-10-zitadel-zitadel-release-notes`.

Starting in v4.20.0, the Go 1.26.10 build rejects outbound TLS certificate chains through the compromised eMudhra intermediates. Replace affected certificates on SMTP servers, external identity providers, Action and webhook targets, or HTTP SMS providers because this check is mandatory. [v4.20.0 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.0)

### Go 1.26 URL and TLS defaults

Release context: `2026-10-zitadel-zitadel-release-notes`.

v4.20.0 rejects URLs with invalid colons in the host and offers post-quantum hybrid TLS key exchanges by default. If an existing configured URL or outbound connection breaks after upgrading, set `GODEBUG=urlstrictcolons=0` for the URL validation change or `GODEBUG=tlssecpmlkem=0` for the TLS key-exchange change. [v4.20.0 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.0)

### Outbound HTTP protection

Release context: `2026-06`.

v4.15.2 uses a protected HTTP client for outgoing connections. [Outbound HTTP change](https://github.com/zitadel/zitadel/commit/b6f78086913b8d916bce9ab2e049ab0d84f947fd)

## Mirroring and projection operations

### Preparing and verifying a mirror destination

Use separate database and mirror configs. Initialize an empty destination with `zitadel init`, run `setup --for-mirror` to prepare it without creating an instance, then run the copy. Use the source deployment's master key and TLS mode where applicable. Run `setup --for-mirror` again after the copy to set permissions and `mirror verify` to compare row counts. Expired keys and projections replaced by newer tables can legitimately yield different counts.

```sh
zitadel init --config destination.yaml
zitadel setup --for-mirror --config destination.yaml --masterkeyFromEnv --tlsMode external
zitadel mirror --system --config mirror.yaml --masterkeyFromEnv --tlsMode external
zitadel setup --for-mirror --config destination.yaml --masterkeyFromEnv --tlsMode external
zitadel mirror verify --system --config mirror.yaml --masterkeyFromEnv --tlsMode external
```

### Mirror scope and repeat runs

Use `--system` or `--instance ID1,ID2` and keep that scope consistent across runs. For another pass, use `--replace` to refresh assets, auth requests, and unique constraints, and use `--ignore-previous` if you manually removed previously mirrored events. The `eventstore`, `auth`, `projections`, and `system` subcommands let you run those parts separately.

Release context: `2025-05`.

v3.0.0 adds a maximum authentication-request age setting for `mirror`. On the v2.65 line, v2.65.9 skips notification projections, and v2.65.10 fixes repeat runs and includes additional fields when copying projections.

Release context: `2025-06`.

The `mirror` CLI in v2.69.11 skips notification projections when copying data. [Release change](https://github.com/zitadel/zitadel/issues/9878)

### Projection scheduling and per-projection overrides

Set `Projections.RequeueEvery` for scheduled replay and `Projections.HandleActiveInstances` for the lookback window used to select instances with relevant events. The default lookback is twice the requeue interval. Override individual projections under `Projections.Customizations`, for example `Projections.Customizations.NotificationsQuotas.RequeueEvery: 300s` for quota webhooks.

Release context: `2025-08`.

v3.3.3 and v4.0.1 let operators disable projections for selected instances in a multi-instance deployment. [Release change](https://github.com/zitadel/zitadel/issues/10421)

Release context: `2025-10`.

Starting in v4.6.2, projection locking honors the configured locking behavior. [Release change](https://github.com/zitadel/zitadel/issues/11014)

## Probes, telemetry, and reporting

### Backend probes and metrics

Point readiness probes to `/debug/ready` and liveness probes to `/debug/healthz`. Self-hosted metrics are enabled by default and exposed on `/debug/metrics`. The Helm chart supports scraping through a `ServiceMonitor`.

Release context: `2026-03`.

v4.13.0 exposes a dedicated readiness endpoint for the Login service. [Readiness endpoint](https://github.com/zitadel/zitadel/issues/11828)

### Helm Prometheus discovery

Enable both `metrics.enabled` and `metrics.serviceMonitor.enabled`. Use `metrics.serviceMonitor.additionalLabels` to match Prometheus's monitor selector and `metrics.serviceMonitor.namespace` to place the monitor in another namespace while it still selects the release's Service. The endpoint uses the named Service port `http-server` or `https-server`, derived from `service.protocol`.

### Runtime logs and the readiness command

Set `ZITADEL_LOG_LEVEL=debug` for startup diagnostics and `ZITADEL_LOGSTORE_ACCESS_STDOUT_ENABLED=true` to log HTTP and gRPC responses on stdout. Access logging defaults to off and action execution logs default to on under `LogStore.Execution.Stdout.Enabled`. The `zitadel ready` command uses HTTP when `ZITADEL_TLS_ENABLED=false` and HTTPS otherwise.

### Service Ping controls

Set `ServicePing.Enabled: false` or `ZITADEL_SERVICEPING_ENABLED=false` to stop all reports, including the base report with instance IDs and domains. To suppress just the counts report, set `ServicePing.Telemetry.ResourceCounts.Enabled: false`. `ServicePing.Interval` accepts extended cron syntax with at least 30 minutes between runs.

Release context: `4.0.0`.

Instances send anonymized usage data and metrics to the customer portal by default. Service Ping uses a randomized default interval and can be disabled. [Service Ping and opt-out documentation](https://zitadel.com/docs/self-hosting/manage/service_ping) · [Interval change](https://github.com/zitadel/zitadel/issues/10166)

Release context: `2025-09`.

Service Ping reports include additional resource counts starting in v4.2.0. [Release change](https://github.com/zitadel/zitadel/issues/10621)

## Instance limits and quotas

### Blocking an instance

Use the System API to block an existing instance, or set `DefaultInstance.Limits.Block: true` for newly created instances. Most requests then return HTTP 429 or gRPC `ResourceExhausted`, while System API requests still work. Legacy `/ui/login` requests redirect to `/ui/console`, which directs users to `Console.InstanceManagementURL`.

### Audit history query limits

Set `AuditLogRetention` to limit the age of events returned by audit searches and change-history APIs. Use `DefaultInstance.Limits.AuditLogRetention` for a different default on newly created instances, or set an override for an existing instance through the System API. `0s` makes events of any age queryable.

### Request and action quotas

Enable `Quotas.Access.Enabled` or `Quotas.Execution.Enabled` to meter authenticated requests or action runtime. Configure one quota per unit per instance with the System API or use `DefaultInstance.Quotas.Items` for new instances. `Limit: false` counts usage and can send threshold webhooks. With enforcement enabled, an exhausted request quota blocks further authenticated requests except System API calls and sets the `zitadel.quota.exhausted` cookie by default. The action that exhausts a runtime quota and subsequent actions fail with a context timeout.

```yaml
Quotas:
  Access:
    Enabled: true
DefaultInstance:
  Quotas:
    Items:
      - Unit: requests.all.authenticated
        From: "2026-12-01T00:00:00Z"
        ResetInterval: 720h
        Amount: 25000
        Limit: true
        Notifications:
          - Percent: 80
            CallURL: https://billing.example.com/quota
```

Use `actions.all.runs.seconds` for the action runtime unit.
