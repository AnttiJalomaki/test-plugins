# Upgrades, Runtime, and Removed Configuration

## Feature toggles and removed settings

### Feature-toggle changes

(11.5.0)

`newFiltersUI` reaches general availability, and the `publicDashboards` and `cloudwatchMetricInsightsCrossAccount` toggles are removed. Announcement banners are available on all cloud tiers and their toggle is removed.

### Feature-toggle transitions

(11.6.0)

`alertingSaveStateCompressed` is in public preview. The `alertingNoNormalState`, `sqlQuerybuilderFunctionParameters`, `openSearchBackendFlowEnabled`, `managedPluginsInstall`, and `accessControlOnCall` toggles have been removed.

### Live feature toggles

(12.0.0)

The experimental `queryOverLive` and `live-service-web-worker` toggles have been removed.

### Removed server settings

(12.2.0)

The `prometheusCodeModeMetricNamesSearch` feature toggle and `HideAngularDeprecation` configuration have been removed.

### Removed feature flags

(12.4.0)

Remove `postgresDSUsePGX`, `logRequestsInstrumentedAsUnknown`, `pinNavItems`, `unifiedHistory`, `permissionsFilterRemoveSubquery`, and `exploreMetricsRelatedLogs` from feature-toggle configuration.

### Preference feature toggles

(12.4.0-update-2)

The `localeFormatPreference` feature toggle is deprecated. The experimental `individualCookiePreferences` feature has been removed.

### Faro web vitals attribution

(12.4.0-update-2)

The upgrade to Faro v2 removes the `web_vitals_attribution_enabled` setting.

### Individual feature-toggle settings

(13.0.0)

The `[feature_toggles] enable` list and `GF_FEATURE_TOGGLES_ENABLE` are deprecated. Set each toggle directly in the config or through its own environment variable. For example, to turn off the now-default backend filters in the alerting UI, set:

```ini
[feature_toggles]
alertingUIUseBackendFilters = false
```

### Removed feature toggles

(13.0.0)

Remove `newFiltersUI`, `dashboardScene`, and `kubernetesAlertingRules` from feature-toggle settings. Receiver testing through the new API is available without `alertingImportAlertmanagerAPI`.

### Public dashboard feature toggle

(13.1.0)

Remove `publicDashboardsScene` from feature-toggle settings. The toggle has been removed.

### Logs panel feature toggle

(13.1.0)

Remove `logsPanelControls` from feature-toggle settings. The toggle has been removed.

### Removed alerting toggles

(13.2.0)

The `alertingSaveStateCompressed` and Alerting Central History feature toggles have been removed.

## Server configuration, containers, and build tools

### Source build toolchain

(11.5.0-update-2)

The 11.5.0 build uses Node.js 22 and Go 1.23.5.

### Image renderer TLS

(11.6.0)

The image renderer supports TLS when running as a plugin.

### Container runtime libraries

(11.6.0)

Docker builds use project-built glibc 2.40 binaries.

### Go build toolchain

(12.0.0-update-2)

The 12.0.0 release uses Go 1.24.2 for both the open-source and Enterprise builds.

(12.1.0-update-2)

Use Go 1.24.4 to match the release toolchain when building 12.1.0 from source.

(12.2.0-update-2)

The open-source release updates Go to 1.24.6. The Enterprise release notes list a Go dependency update to 1.24.5.

(12.3.0)

The 12.3.0 source build uses Go 1.25.3.

(13.1.1)

Use Go 1.26.5 to match the release toolchain when building from source.

### Image Renderer custom certificate authorities

(12.1.0)

Starting in 12.1.9, Image Renderer supports custom CA certificates.

### Open-source container image

(12.2.0)

The `grafana/grafana-oss` image repository is deprecated. Use `grafana/grafana` for the open-source image.

### Date format configuration

(12.2.0-update-2)

Keep date formatting options under `[date_formats]` in the server configuration.

### Live client queue

(12.4.0)

Use `client_queue_max_size` to configure the maximum size of a Live client’s queue.

### Removed server and CLI commands

(13.0-upgrade)

Replace `grafana-cli` with `grafana cli` and `grafana-server` with `grafana server` in scripts, service units, and container entrypoints.

### HTTP compression

(13.0.0)

HTTP responses use gzip by default. To turn it off, set `enable_gzip = false` under `[server]`.

### Unix socket listeners

(13.0.0)

The HTTP server can listen on TCP and a Unix domain socket at the same time. Unix domain sockets also support HTTPS and HTTP/2.

### Redis remote cache sockets

(13.0.0)

With `type = redis` under `[remote_cache]`, set `connstr = addr=/run/redis/redis.sock,network=unix` to connect over a Unix socket.

### Build environment

(13.0.0)

The Ubuntu base image moved from 22.04 to 24.04. Source builds use Go 1.25.8.

### Alpine container base

(13.1.0)

Alpine-based container images now use Alpine 3.24.1.

### Live Redis URLs

(13.2.0)

For Live high availability, `ha_engine_address` accepts `redis://` and `rediss://` connection URLs. Use `rediss://` for TLS.

```ini
ha_engine_address = rediss://redis.example.com:6379
```

### Alpine image shell dependency

(2026-10-grafana-grafana-release-notes)

The 13.3.0 Alpine Docker image drops its Bash dependency. Install Bash in derived images that run scripts requiring it.

## Upgrade planning and recovery

### Annotation migration disk space

(12.0-upgrade)

Upgrading from 11.x to 12.x fills `annotation.dashboard_uid`, rewriting the table and rebuilding its indexes. Back up the database and reserve free space on the database volume of at least two to three times the current table and index size before upgrading.

Use `SELECT pg_size_pretty(pg_total_relation_size('annotation'));` on PostgreSQL, the query below on MySQL, or the database file size on SQLite.

```sql
SELECT data_length + index_length AS total_bytes
FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'annotation';
```

After the upgrade, reclaim space with `VACUUM FULL annotation;` on PostgreSQL, `OPTIMIZE TABLE annotation;` on MySQL, or `VACUUM;` on SQLite. Run this maintenance during a planned window because these commands acquire locks.

### Git Sync upgrade recovery

(13.0-upgrade)

Upgrading self-managed 12.x instances with the Git Sync flags `provisioning`, `kubernetesClientDashboardsFolders`, `kubernetesDashboards`, and `grafanaAPIServerEnsureKubectlAccess` enabled to 13.0.0 can delete or revert dashboards and folders. Use 13.0.1 because 13.0.0 was withdrawn.

If you already upgraded to 13.0.0 and used a mix of local and Git-synced content, or are unsure, restore the pre-upgrade database backup before upgrading to 13.0.1. For full-instance Git Sync, upgrade to 13.0.1 and resync from the Git repository.

### React 19 plugin upgrade order

(13.0-upgrade)

Before upgrading to 13 and its React 19 runtime, bring your current Grafana release line up to date. Then update and test all installed plugins before upgrading Grafana to 13.

### Image Renderer service

(13.0-upgrade)

The Image Renderer plugin has been removed. Deploy the renderer as a separate service before upgrading if you use it for screenshots or scheduled reports.

### Image Renderer authentication

(13.0-upgrade)

`renderAuthJWT` is enabled by default. Set `[rendering] renderer_token` to a nonempty value other than the default `-`, configure the renderer service with the same token, and restart Grafana.

To restore opaque token authentication, set the following and restart Grafana.

```ini
[feature_toggles]
renderAuthJWT = false
```

### Direct upgrades between supported releases

(upgrade-guides)

You can upgrade directly from any supported Grafana release to any newer supported release.

### Archived release notes before 9.2

(whats-new)

For releases before 9.2, additional release details may be available in the archived release notes for the matching minor version. For example, look up 8.5.13 in the [8.5 release notes](https://grafana.com/docs/grafana/v8.5/release-notes/).

## Security fixes

### Security patch versions

(2026-09-grafana-grafana-release-notes)

- 12.4.10, 13.0.8, and 13.2.1 fix CVE-2026-14199. The 12.4.10 and 13.0.8 release notes also list CVE-2026-19475, and the 13.0.8 and 13.2.1 release notes list CVE-2026-12704.
- 13.0.9, 13.1.6, and 13.2.2 fix CVE-2026-15815, CVE-2026-76154, and CVE-2026-79656.
- 12.4.12 fixes CVE-2026-13719, CVE-2026-13720, CVE-2026-81841, and CVE-2026-81842.

(2026-10-grafana-grafana-release-notes)

- 12.4.13, 13.0.11, 13.1.8, and 13.2.4 fix CVE-2026-15577, CVE-2026-33374, and CVE-2026-93294. Their Enterprise releases also fix SCIM CVE-2026-92539. The three 13.x releases also fix CVE-2026-95502.
- 13.0.12, 13.1.9, and 13.2.5 fix CVE-2026-100105, CVE-2026-88858, and CVE-2026-88967. The 13.2.5 notes also list CVE-2026-103506.
- 13.3.0 lists fixes for CVE-2026-100105, CVE-2026-13719, CVE-2026-13720, CVE-2026-15577, CVE-2026-17183, CVE-2026-33374, CVE-2026-81841, CVE-2026-88858, CVE-2026-88967, CVE-2026-93294, and CVE-2026-95502.

(2026-11-grafana-grafana-release-notes)

- 12.4.15 fixes CVE-2026-102589, CVE-2026-106472, CVE-2026-106475, CVE-2026-107365, CVE-2026-107509, CVE-2026-111000, CVE-2026-81843, and CVE-2026-82014.
- 13.0.13 and 13.1.10 fix CVE-2026-102589, CVE-2026-107365, CVE-2026-107509, CVE-2026-110992, CVE-2026-111024, CVE-2026-13721, and CVE-2026-14242. 13.0.13 also fixes CVE-2026-82014.
- 13.2.6 and 13.3.1 fix CVE-2026-102589, CVE-2026-107509, CVE-2026-110992, CVE-2026-111024, CVE-2026-13721, and CVE-2026-14242.
- 13.3.2 fixes CVE-2026-107561 and CVE-2026-88960.
