# Operations and Observability

## Upgrade support and repo-server availability

### Argo CD 3.3 end of life

*Source batch: 2026-11-argoproj-argo-cd-release-notes-1.*

Argo CD 3.3.19 is the final 3.3 release. Bug fixes and security updates for the series end on November 3, 2026. The release notice lists 3.4.13, 3.5.7, and 3.6.0 as upgrade targets. [Release notice](https://github.com/argoproj/argo-cd/releases/tag/v3.3.19)

### Large monorepo upgrade issue

*Source batch: 3.2.0.*

In 3.2.0, large monorepos can trigger repo-server lock contention that requires restarting repo-server pods. The release notes identify the next patch as the target for the fix. [Change #25127](https://github.com/argoproj/argo-cd/pull/25127)

## Redis storage and access

### Resource health in Redis

*Source batch: 3.0.0.*

The application controller stores managed resource health in Redis by default. Integrations that read per-resource health from Application status can get it from the application resource tree.

### Redis compression CLI flag

*Source batch: 3.0.0.*

Use the global `--redis-compress` flag to match the cache compression used by the controller. For a cache using gzip, run `argocd --core --redis-compress gzip app resources storefront`.

### Redis Sentinel and key prefixes

*Source batch: 2026-11-argoproj-argo-cd-release-notes-2.*

Configure Redis Sentinel with `REDIS_SENTINEL` and `REDIS_SENTINELMASTER`. Redis keys can also be given a configurable prefix, allowing deployments to use distinct key spaces on a shared Redis instance. [Sentinel #28391](https://github.com/argoproj/argo-cd/pull/28391) · [Key prefixes #26169](https://github.com/argoproj/argo-cd/pull/26169)

## WebSockets and server health probes

### WebSocket transport for port forwarding and exec

*Source batch: 3.0.0.*

Argo CD uses WebSockets for Kubernetes port forwarding and pod exec. Proxies on those paths need to pass WebSocket upgrades.

### gRPC server health checks

*Source batch: 3.2.0.*

`argocd-server` supports gRPC health checks, so gRPC clients and load balancers can probe server health over gRPC. [Change #24276](https://github.com/argoproj/argo-cd/pull/24276)

*Source batch: 2026-11-argoproj-argo-cd-release-notes-1.*

The Argo CD server's gRPC health check accepts unauthenticated probes in 3.3.19, 3.4.13, and 3.5.7. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

## Profiling and tracing

### Repo-server pprof configuration

*Source batch: 3.3.13.*

Repo-server now mounts `argocd-cmd-params-cm`. Registering pprof endpoints from that ConfigMap requires the follow-up fix in 3.3.14.

### ApplicationSet controller profiling

*Source batch: 3.2.0.*

The ApplicationSet controller supports pprof endpoints for collecting runtime profiles. [Change #25051](https://github.com/argoproj/argo-cd/pull/25051)

### HTTP trace propagation

*Source batch: 3.2.0.*

HTTP requests propagate OpenTelemetry trace context so their spans can be correlated with the originating trace. [Change #23029](https://github.com/argoproj/argo-cd/pull/23029)

### OpenTelemetry exporter configuration

*Source batch: 2026-11-argoproj-argo-cd-release-notes-2.*

Argo CD honors standard OTLP TLS and header environment settings and supports using certificates from `argocd-tls-certs-cm`. Repo-server also honors `ARGOCD_REPO_SERVER_OTLP_HEADERS`, and span sampling is configurable. [OTLP settings #30334](https://github.com/argoproj/argo-cd/pull/30334) · [Repo-server headers #28698](https://github.com/argoproj/argo-cd/pull/28698) · [Sampling #28396](https://github.com/argoproj/argo-cd/pull/28396)

## Metrics and Application observability

### GitHub API rate limit metrics

*Source batch: 3.1.0.*

Argo CD exposes GitHub API rate-limit metrics, so operators can monitor quota consumption through their metrics collection. [Change #22864](https://github.com/argoproj/argo-cd/pull/22864)

### User-count metrics

*Source batch: 3.2.0.*

Argo CD exports metrics that track the number of users. [Change #23343](https://github.com/argoproj/argo-cd/pull/23343)

### Application operation phase in metrics

*Source batch: 2026-11-argoproj-argo-cd-release-notes-2.*

The `argocd_app_info` metric exposes the Application operation phase for queries and alerts. [Change #28719](https://github.com/argoproj/argo-cd/pull/28719)

### Application health transitions

*Source batch: 2026-11-argoproj-argo-cd-release-notes-2.*

Argo CD reports which resources caused an Application's health to change. [Change #28455](https://github.com/argoproj/argo-cd/pull/28455)

### Node labels in the Application pod view

*Source batch: 3.1.0.*

Argo CD can optionally propagate node labels to the Application pod view so operators can see labels of the nodes hosting its pods. [Change #23260](https://github.com/argoproj/argo-cd/pull/23260)
