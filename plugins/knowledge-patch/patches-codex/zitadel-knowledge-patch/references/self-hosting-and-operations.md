# Self-hosting and operations

## Upgrade requirements and transport changes

### Upgrade path around the v4.18.0 setup failure

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Use v4.19.2 or later for 4.x deployments and skip v4.18.0, which fails during setup. v4.19.0 fixes the setup failure, and v4.19.1 batches the unique-constraint owner backfill in setup step 79. [Setup failure](https://github.com/zitadel/zitadel/issues/12780) · [Setup fix](https://github.com/zitadel/zitadel/issues/12785) · [Batched backfill](https://github.com/zitadel/zitadel/issues/12803) · [v4.19.2 upgrade recommendation](https://github.com/zitadel/zitadel/releases/tag/v4.19.2)

### CockroachDB removal

*Source batch: `2025-05`.*

v3.0.0 removes CockroachDB support. Migrate to PostgreSQL with the `mirror` CLI before upgrading. [Mirror CLI documentation](https://zitadel.com/docs/self-hosting/manage/cli/mirror)

### Decimal event positions and upgrade advisory

*Source batch: `2025-05`.*

v2.65.10, v2.70.12, v2.71.11, and v3.2.2 use decimal event positions and include mirror fixes. Follow technical advisory 10016 before upgrading to any of these versions. [Technical advisory 10016](https://zitadel.com/docs/support/advisory/a10016)

### Decimal event positions on the v2.66 through v2.69 release lines

*Source batch: `2025-06`.*

v2.66.18, v2.67.15, v2.68.11, and v2.69.11 adopt decimal event positions and include mirror fixes. Follow technical advisory 10016 when upgrading to these versions. [Technical advisory 10016](https://zitadel.com/docs/support/advisory/a10016)

### Outbound TLS certificate trust

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

Starting in v4.20.0, the Go 1.26.10 build rejects outbound TLS certificate chains through the compromised eMudhra intermediates. Replace affected certificates on SMTP servers, external identity providers, Action and webhook targets, or HTTP SMS providers because this check is mandatory. [v4.20.0 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.0)

### Go 1.26 URL and TLS defaults

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

v4.20.0 rejects URLs with invalid colons in the host and offers post-quantum hybrid TLS key exchanges by default. If an existing configured URL or outbound connection breaks after upgrading, set `GODEBUG=urlstrictcolons=0` for the URL validation change or `GODEBUG=tlssecpmlkem=0` for the TLS key-exchange change. [v4.20.0 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.0)

### React and Next.js security updates

*Source batch: `2025-12`.*

v4.7.5 updates React and Next.js for CVE-2025-55182 and CVE-2025-66478. It also updates Next.js in Login for CVE-2025-55184 and CVE-2025-55183. [React and Next.js update](https://github.com/zitadel/zitadel/issues/11143) · [Login update](https://github.com/zitadel/zitadel/issues/11179)

## Compose deployment and scaling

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

## Initialization, setup, and instance configuration

### Init, setup, and runtime commands

`zitadel start-from-init` runs all three phases on a fresh deployment. For an initialized database, run `zitadel start-from-setup` or run `zitadel setup` once with each new version before rolling out replicas on `zitadel start`. Pass `--init-projections=true` to setup to catch up projections before starting the API. The Helm chart runs init and setup in dedicated jobs.

### Runtime and first-instance configuration

Pass runtime YAML with `--config` and setup-step YAML with `--steps`. Both flags can be repeated to merge files. Put defaults for new instances under `DefaultInstance` in the runtime config and first-instance overrides under `FirstInstance` in the steps file. The corresponding `ZITADEL_DEFAULTINSTANCE_*` and `ZITADEL_FIRSTINSTANCE_*` variables apply at instance creation. Use the Console or Admin API to update an existing instance.

### Supplying the master key

Pass the key with `--masterkey "$ZITADEL_MASTERKEY"`, use `--masterkeyFromEnv` to read `ZITADEL_MASTERKEY` directly, or provide a mounted file with `--masterkeyFile /run/secrets/masterkey`.

### Interrupted setup cleanup

*Source batch: `2025-05`.*

Starting in v3.0.0, setup automatically cleans up failed steps after its process is killed, so operators can rerun setup after an interruption.

### Feature flags through environment variables

*Source batch: `2025-11`.*

v4.6.5 allows self-hosted deployments to set feature flags through environment variables. [Feature flag configuration](https://github.com/zitadel/zitadel/issues/11030)

### Membership-role synchronization during setup

*Source batch: `2025-12`.*

v4.7.3 synchronizes membership roles from projections. v4.7.4 corrects the setup check that determines whether to run that synchronization. [Role synchronization](https://github.com/zitadel/zitadel/issues/11178) · [Setup check](https://github.com/zitadel/zitadel/issues/11180)

### Initialization with existing database objects

*Source batch: `2026-01`.*

Starting in v4.10.0, database initialization skips privileged commands for objects that already exist. This lets operators rerun initialization without the privileges needed to create those objects. [Database initialization change](https://github.com/zitadel/zitadel/issues/11021)

### Setup compatibility

*Source batch: `2026-02`.*

v4.11.0 makes setup compatible with PostgreSQL 18 and fixes a failure in setup step 69. [PostgreSQL compatibility](https://github.com/zitadel/zitadel/issues/11484) · [Setup step 69](https://github.com/zitadel/zitadel/issues/11503)

### Trusted domains during instance setup

*Source batch: `2026-03`.*

v4.12.0 lets operators configure trusted domains during initial instance setup. [Instance setup change](https://github.com/zitadel/zitadel/issues/11169)

### Instance setup emails

*Source batch: `2026-04`.*

Starting in v4.13.1, instance setup skips initialization emails for the administrators it creates. [Setup email change](https://github.com/zitadel/zitadel/issues/11744)

### Database connection handling during setup

*Source batch: `2026-06`.*

v4.15.2 fixes setup’s database connection handling after migration steps 40, 64, and 70. [Setup connection fix](https://github.com/zitadel/zitadel/issues/12293)

### Finalized unique-constraint backfill

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

Starting in v4.19.4, setup skips the unique-constraint backfill once it has been finalized. [Setup change](https://github.com/zitadel/zitadel/issues/12833)

## PostgreSQL and Helm configuration

### Managed PostgreSQL schema bootstrap

After provisioning a PostgreSQL role and a database it owns, run `zitadel init schema` (alias `zitadel init zitadel`) with the service credentials to create the base schemas and tables before setup. This path requires no admin credentials. To use the full init command against pre-provisioned resources, `Database.postgres.Admin.ExistingDatabase` bypasses database and role creation and grant steps.

```sh
export ZITADEL_DATABASE_POSTGRES_DSN='postgresql://zitadel:password@db.example.com:5432/zitadel?sslmode=require'
zitadel init schema
zitadel start-from-setup --masterkeyFromEnv
```

### PostgreSQL connection settings

The supported PostgreSQL range is 14–18. Set `Database.postgres.DSN` or `ZITADEL_DATABASE_POSTGRES_DSN`, and configure `MaxOpenConns`, `MaxIdleConns`, `MaxConnLifetime`, and `MaxConnIdleTime` alongside the DSN. For certificate and hostname verification, use a DSN query such as `?sslmode=verify-full&sslrootcert=/path/to/ca.crt`.

### PostgreSQL credential rotation

Rotate the role's password in PostgreSQL and update the configured DSN. If you switch roles, also transfer ownership and grant access to the existing database objects manually. Init provisions missing resources and leaves existing credentials and ownership intact.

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

### Initial database connection

*Source batch: `2025-10`.*

Starting in v4.4.0, the server waits for its initial database connection during startup. [Release change](https://github.com/zitadel/zitadel/issues/10869)

### PostgreSQL and Redis connection strings

*Source batch: `2026-03`.*

v4.13.0 accepts DSN or URL connection strings for PostgreSQL and Redis. [Connection string support](https://github.com/zitadel/zitadel/issues/11729)

### PostgreSQL role creation and log exposure

*Source batch: `2026-08`.*

v4.17.0 skips `CREATE USER` when the PostgreSQL role already exists, avoiding password exposure in PostgreSQL logs on that path.

## External URLs, proxies, and TLS

### External URL changes and TLS

Set `ExternalDomain`, `ExternalPort`, and `ExternalSecure` to the public URL and rerun `zitadel setup` after changing any of them. Preserve the request's original `Host`, or set the `host` directive of `Forwarded` to that value, so the API can match the instance. Use `--tlsMode external` for a proxy-terminated HTTPS endpoint with a cleartext upstream, `disabled` for plain HTTP, or `enabled` for TLS on the API itself with `TLS.CertPath` and `TLS.KeyPath`.

### Proxy routing for the API and Login

Route `/ui/v2/login` to the Login container (default port 3000) and all other paths to the API (default port 8080). Use h2c to the API when the proxy terminates TLS. In Helm, enable `ingress.enabled` and `login.ingress.enabled` for separate route definitions. For Gateway API, leave both disabled and send the two path prefixes to the `zitadel-login` and `zitadel` Services, both on Service port 8080 in the chart example.

### Caddy and gRPC-gateway error responses

If error responses hang because Caddy is forwarding `TE: trailers`, remove that header on the API upstream.

```caddyfile
reverse_proxy h2c://zitadel:8080 {
    header_up -TE
}
```

### Proxy scheme handling

*Source batch: `2025-05`.*

v3.0.0 corrects SAML and OIDC issuer handling behind a proxy. v2.70.12, v2.71.11, and v3.2.2 validate the forwarded protocol header and support HTTPS enforcement.

### Host-header sanitization

*Source batch: `2025-10`.*

v2.71.18, v3.4.3, and v4.6.0 sanitize host headers before using them to process requests. [Release change](https://github.com/zitadel/zitadel/commit/7520450e112334d1433ceede4d8626a01737f255)

### Outbound HTTP protection

*Source batch: `2026-06`.*

v4.15.2 uses a protected HTTP client for outgoing connections. [Outbound HTTP change](https://github.com/zitadel/zitadel/commit/b6f78086913b8d916bce9ab2e049ab0d84f947fd)

### Public-host header validation

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

v4.19.5 rejects requests with invalid public-host headers. Check the public-host value forwarded by your reverse proxy if requests fail after upgrading. [Host validation change](https://github.com/zitadel/zitadel/commit/6493aa908ca45f0f39f759071a149a9aa634961f)

### Public-host header format and error

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

In v4.20.3, send a single plain host with an optional port, as in `x-zitadel-public-host: login.example.com:8443`. An invalid value returns HTTP 400 with `invalid public host` (`HTTP-Rk7pX`). [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

## Caches and projection processing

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

### Projection scheduling and per-projection overrides

Set `Projections.RequeueEvery` for scheduled replay and `Projections.HandleActiveInstances` for the lookback window used to select instances with relevant events. The default lookback is twice the requeue interval. Override individual projections under `Projections.Customizations`, for example `Projections.Customizations.NotificationsQuotas.RequeueEvery: 300s` for quota webhooks.

### Organization cache isolation across instances

*Source batch: `2025-06`.*

v2.70.13, v2.71.12, and v3.2.3 prevent one instance from overwriting another instance's cached organization data. [Release change](https://github.com/zitadel/zitadel/issues/10012)

### Per-instance projection control

*Source batch: `2025-08`.*

v3.3.3 and v4.0.1 let operators disable projections for selected instances in a multi-instance deployment. [Release change](https://github.com/zitadel/zitadel/issues/10421)

### Projection failure records

*Source batch: `2025-09`.*

v3.4.2 and v4.2.1 update the failed-event records when a projection reducer encounters an error, making the failure visible in projection diagnostics. [Release change](https://github.com/zitadel/zitadel/issues/10726)

### Projection locking follows configuration

*Source batch: `2025-10`.*

Starting in v4.6.2, projection locking honors the configured locking behavior. [Release change](https://github.com/zitadel/zitadel/issues/11014)

### Projection cursors during rolling upgrades

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

v4.20.7 writes projection cursors to both the old and new locations so replicas running different versions can track projection progress during a rolling upgrade. [Rolling-upgrade change](https://github.com/zitadel/zitadel/issues/12913)

## Database mirroring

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

### Mirror configuration and reruns

*Source batch: `2025-05`.*

v3.0.0 adds a maximum authentication-request age setting for `mirror`. On the v2.65 line, v2.65.9 skips notification projections, and v2.65.10 fixes repeat runs and includes additional fields when copying projections.

### Notification projections in v2.69 mirror runs

*Source batch: `2025-06`.*

The `mirror` CLI in v2.69.11 skips notification projections when copying data. [Release change](https://github.com/zitadel/zitadel/issues/9878)

## Health checks and metrics

### Backend probes and metrics

Point readiness probes to `/debug/ready` and liveness probes to `/debug/healthz`. Self-hosted metrics are enabled by default and exposed on `/debug/metrics`. The Helm chart supports scraping through a `ServiceMonitor`.

### Helm Prometheus discovery

Enable both `metrics.enabled` and `metrics.serviceMonitor.enabled`. Use `metrics.serviceMonitor.additionalLabels` to match Prometheus's monitor selector and `metrics.serviceMonitor.namespace` to place the monitor in another namespace while it still selects the release's Service. The endpoint uses the named Service port `http-server` or `https-server`, derived from `service.protocol`.

### Projection metrics and telemetry service names

*Source batch: `2025-05`.*

v3.0.0 adds Prometheus metrics for projection handlers and makes the service name reported in metrics and traces configurable.

### River queue OpenTelemetry metrics

*Source batch: `2025-07`.*

v3.3.1 enables OpenTelemetry metrics for the River job queue. [Release change](https://github.com/zitadel/zitadel/issues/10044)

### OpenTelemetry scope information in metrics

*Source batch: `2025-08`.*

v2.71.15, v3.3.6, and v4.0.2 omit the default OpenTelemetry instrumentation scope information from metrics. [Release change](https://github.com/zitadel/zitadel/issues/10306)

### River metric units

*Source batch: `2025-09`.*

v2.71.17, v3.4.2, and v4.1.0 correct the OpenTelemetry units reported for River queue metrics. Dashboards and alert rules that use the old units may need adjustment after an upgrade. [Release change](https://github.com/zitadel/zitadel/issues/10425)

### gRPC status-code metrics

*Source batch: `2025-10`.*

v4.6.0 corrects the gRPC status-code mapping in `grpc_server_grpc_status_code_total`. Dashboards and alerts grouped by status code can show different counts after the upgrade. [Release change](https://github.com/zitadel/zitadel/issues/10989)

### HTTP metric route labels

*Source batch: `2026-08`.*

v4.16.3 records route patterns in HTTP metrics in place of concrete request paths. Update dashboards and alert rules that match concrete paths.

### PostgreSQL connection-pool metrics

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Starting in v4.18.0, metrics include PostgreSQL connection-pool statistics from `pgxpool`. [Pool metrics](https://github.com/zitadel/zitadel/issues/12737)

## Tracing, logging, and build metadata

### Runtime logs and the readiness command

Set `ZITADEL_LOG_LEVEL=debug` for startup diagnostics and `ZITADEL_LOGSTORE_ACCESS_STDOUT_ENABLED=true` to log HTTP and gRPC responses on stdout. Access logging defaults to off and action execution logs default to on under `LogStore.Execution.Stdout.Enabled`. The `zitadel ready` command uses HTTP when `ZITADEL_TLS_ENABLED=false` and HTTPS otherwise.

### ConnectRPC tracing

*Source batch: `2025-12`.*

v4.7.2 adds a tracing interceptor to ConnectRPC services, so their calls appear in request traces when tracing is enabled. [Tracing change](https://github.com/zitadel/zitadel/issues/11147)

### Cross-application tracing for v2 APIs

*Source batch: `2026-02`.*

Starting in v4.11.0, distributed traces for v2 API calls can span application boundaries. [Distributed tracing](https://github.com/zitadel/zitadel/issues/11453)

### Log streams and error reporting

*Source batch: `2026-02`.*

v4.11.0 adds log streams and GCP Error Reporting support. v4.11.1 corrects the log stream used during setup and applies `slog` masking to grouped attributes. [Log streams](https://github.com/zitadel/zitadel/issues/11435) · [Error Reporting](https://github.com/zitadel/zitadel/issues/11355) · [Setup logging](https://github.com/zitadel/zitadel/issues/11623) · [Grouped attribute masking](https://github.com/zitadel/zitadel/issues/11606)

### OpenTelemetry export and service names

*Source batch: `2026-03`.*

v4.13.0 adds push-based OpenTelemetry export of logs, metrics, and traces from Login. OpenTelemetry resources now use the configured service name. [Login export](https://github.com/zitadel/zitadel/issues/11429) · [Service name](https://github.com/zitadel/zitadel/issues/11818)

### OpenTelemetry environment configuration

*Source batch: `2026-04`.*

v4.14.0 supports standard OpenTelemetry exporter environment variables through `autoexport`. [Exporter configuration](https://github.com/zitadel/zitadel/issues/11864)

### Identity-provider template counts in telemetry

Starting in v4.13.0, telemetry counts identity-provider templates. [Telemetry count change](https://github.com/zitadel/zitadel/issues/11720)

### Google attributes in telemetry

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Starting in v4.18.0, telemetry automatically detects Google attributes. [Attribute detection](https://github.com/zitadel/zitadel/issues/12694)

### OpenTelemetry log filtering and masking

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.1, OpenTelemetry log exports honor the configured log level and masking. [Log export change](https://github.com/zitadel/zitadel/issues/12997)

### Tarpit delay telemetry

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.6, tarpit delays appear in a trace span and a log entry, so operators can identify intentional delays when investigating request latency. [Tarpit telemetry](https://github.com/zitadel/zitadel/issues/13114)

### FIPS 140-3 builds

*Source batch: `2026-08`.*

v4.16.0 adds a FIPS 140-3 compliant build and runtime checks.

### Build date without linker flags

Starting in v4.9.1, builds populate the build date even when no date is supplied through Go's `-ldflags`. [Build date fallback](https://github.com/zitadel/zitadel/issues/11316)

## Service Ping

### Service Ping controls

Set `ServicePing.Enabled: false` or `ZITADEL_SERVICEPING_ENABLED=false` to stop all reports, including the base report with instance IDs and domains. To suppress just the counts report, set `ServicePing.Telemetry.ResourceCounts.Enabled: false`. `ServicePing.Interval` accepts extended cron syntax with at least 30 minutes between runs.

### Service Ping

*Source batch: `4.0.0`.*

Instances send anonymized usage data and metrics to the customer portal by default. Service Ping uses a randomized default interval and can be disabled. [Service Ping and opt-out documentation](https://zitadel.com/docs/self-hosting/manage/service_ping) · [Interval change](https://github.com/zitadel/zitadel/issues/10166)

### Service Ping resource counts

*Source batch: `2025-09`.*

Service Ping reports include additional resource counts starting in v4.2.0. [Release change](https://github.com/zitadel/zitadel/issues/10621)

## Instance blocking, audit retention, and quotas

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
