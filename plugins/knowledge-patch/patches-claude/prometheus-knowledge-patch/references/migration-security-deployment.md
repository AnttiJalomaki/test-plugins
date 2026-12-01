# Migration, Security, and Deployment

## Startup flags and upgrade contracts

### Removed command-line flags

(3.0.0)

Remove `--storage.tsdb.allow-overlapping-blocks`, `--alertmanager.timeout`, and `--storage.tsdb.retention` from Prometheus startup arguments when upgrading.

### PromQL feature flags removed

(3-migration)

Remove `promql-at-modifier` and `promql-negative-offset` from `--enable-feature`. Prometheus 3 enables both behaviors by default and logs a warning if those flag names are still passed.

### Agent and remote-write receiver flags

(3-migration)

Replace `--enable-feature=agent` with `--agent` and `--enable-feature=remote-write-receiver` with `--web.enable-remote-write-receiver` to keep those modes enabled across the upgrade.

### External label environment expansion

(3-migration)

Prometheus 3 expands `$VAR` and `${VAR}` in `global.external_labels` by default, so remove `expand-external-labels` from `--enable-feature`. An undefined variable expands to an empty string, and `$$` produces a literal dollar sign.

```yaml
global:
  external_labels:
    cluster: '${CLUSTER}'
    literal: '$$CLUSTER'
```

### Alertmanager version floor

(3.0-migration)

Prometheus 3 requires Alertmanager 0.16.0 or later and uses the v2 API. Change explicit `api_version: v1` settings under `alerting.alertmanagers` to `api_version: v2`.

### TSDB downgrade floor

(3-migration)

Prometheus 2.55 is the oldest version that can read a Prometheus 3.0 TSDB. To verify a rollback target, you can upgrade to 2.55 and check it against the existing data before moving to 3.0.

### Long-term support

(3.5.0-update-2)

The 3.5 release line is designated Long Term Support (LTS).

## Process resources and logs

### Automatic Go resource settings

(3.0-migration)

Prometheus derives `GOMEMLIMIT` from the Linux container memory limit, falling back to total system memory, and derives `GOMAXPROCS` from the container CPU quota. Disable the respective settings with `--no-auto-gomemlimit` and `--no-auto-gomaxprocs`.

### Runtime memory-limit refresh

(2026-09-prometheus-prometheus-release-notes)

Set `--auto-gomemlimit.refresh-interval` to periodically redetect the container or system memory limit and update `GOMEMLIMIT` while Prometheus runs.

### Startup garbage collection settings

(3.5.0)

Prometheus applies its `GOGC` setting before loading the TSDB. When the YAML configuration omits the `runtime` block, Prometheus honors the `GOGC` environment variable.

### Garbage collection with an empty configuration

(3.3.0-update-2)

An empty configuration uses the default Go garbage collection setting (`GoGC`).

### Log parser compatibility

(3.0-migration)

Update log consumers to read `time` and `source` in place of `ts` and `caller`, and expect uppercase levels such as `INFO`. Timestamps can carry a numeric timezone offset, and `source` can include a full file path and line number.

### Reloadable process log level

(2026-09-prometheus-prometheus-release-notes)

In 3.15.0, set `runtime.log_level` for the process log level in place of the deprecated `--log.level` flag. Configuration reloads apply the new level.

```yaml
runtime:
  log_level: debug
```

## Container images and source builds

### Writable container data directory

(3.3.0)

The Docker image makes `/prometheus` writable for TSDB data.

### Distroless container image

(3.10.0)

The `-distroless` image runs as UID/GID `65532:65532`. It has no `VOLUME` declaration, so mount `/prometheus` explicitly to persist data and give this identity write access to any reused named volume or bind mount.

```sh
docker run --rm -v prometheus-data:/prometheus alpine chown -R 65532:65532 /prometheus
docker run -v prometheus-data:/prometheus prom/prometheus:latest-distroless
```

### BusyBox container tags

(3.10.0-update-2)

The unsuffixed image tag `prom/prometheus:latest` uses BusyBox by default. Use `prom/prometheus:latest-busybox` to select the BusyBox variant explicitly.

### OCI labels on the container image

(3.8.0-update-2)

The Prometheus container image includes OpenContainers (OCI) labels that deployment tooling can read from its image metadata.

### Container images on GitHub Container Registry

(3.13.0)

Prometheus container images are also published to `ghcr.io`.

### Go version required for source builds

(2026-10-prometheus-prometheus-release-notes)

Building Prometheus 3.13.5 from source requires Go 1.26 or later.

### AIX PowerPC builds

(3.12.0)

Prometheus supports building from source for AIX with `GOOS=aix GOARCH=ppc64`.

### Service-discovery build tags

(3.10.0)

Build with `remove_all_sd` to omit the removable service-discovery providers. Add an `enable_<name>_sd` tag for each provider your configuration uses.

```sh
go build -tags='remove_all_sd enable_kubernetes_sd' ./cmd/prometheus
```

### Third-party UI licenses

(3.13.0)

Retrieve third-party npm licenses from `/assets/third-party-licenses.txt`. Prometheus embeds them in the binary, replacing the `npm_licenses.tar.bz2` archive in release tarballs and container images.

## Authentication and web routing

### Credentials on cross-host redirects

(3.13.0)

Prometheus strips Authorization credentials and configured headers when following redirects to a different host. If scraping, remote read or write, alerting, or service discovery needs authentication at the destination, configure its URL directly.

### JWT bearer OAuth2 grants

(3.8.0)

OAuth2 token requests can use a JWT assertion as the authorization grant under RFC 7523 §3.1.

### Web redirects with a route prefix

(3.7.0)

Version 3.7.0 redirects to the path in `--web.external-url` when `--web.route-prefix` is configured. Version 3.7.3 restores the previous redirect behavior.

### Default external URL scheme with TLS

(2026-11-prometheus-prometheus-release-notes)

When the configuration passed to `--web.config.file` enables TLS, Prometheus defaults the scheme of an inferred `--web.external-url` to `https`.

## Security and trust updates

### 3.11 security updates

(3.11.0)

Upgrade to 3.11.3 for fixes covering Azure AD OAuth client secret exposure through `/-/config`, oversized compressed remote-read requests, and stored XSS in the legacy heatmap. The 3.11.2 release fixes stored XSS in UI tooltips and the metrics explorer.

### STACKIT discovery secret redaction

(3.12.0)

Version 3.12.0 fixes plaintext exposure of STACKIT service-discovery secrets through `/-/config` (GHSA-39j6-789q-qxvh).

### Web UI security update

(3.13.0)

Version 3.13.0 fixes the web UI cross-site scripting vulnerability CVE-2026-44990 through an update to `sanitize-html`.

### Security updates in 3.13.2

(3.13.2-3.14.0)

Prometheus 3.13.2 updates dependencies to address CVE-2026-56852 and GHSA-hrxh-6v49-42gf.

### Security updates in 3.13.3

(2026-09-prometheus-prometheus-release-notes)

Prometheus 3.13.3 updates compression and cryptography dependencies to address GO-2026-5841 and GO-2026-6303.

### HTTP/2 memory exhaustion in 3.13.4

(2026-10-prometheus-prometheus-release-notes)

Prometheus 3.13.4 updates gRPC to v1.83.1 to fix memory exhaustion from fragmented HTTP/2 DATA frames (GO-2026-6348).

### Container CA trust changes

(2026-10-prometheus-prometheus-release-notes)

The 3.13.5 and 3.15.1 container images remove trust for `emSign ECC Root CA - G3` and `Comodo AAA Services root`. TLS connections that rely on either root can fail certificate verification in those containers.

### Go standard-library security fixes

(2026-10-prometheus-prometheus-release-notes)

Prometheus 3.13.5 is built with Go 1.26.10 and 3.15.1 with Go 1.27.3 to pick up fixes in `net/http`, `net/textproto`, `crypto/tls`, and `html/template`.

### HTTP/2 security fixes in 3.13.5 and 3.15.1

(2026-10-prometheus-prometheus-release-notes)

Both releases update `golang.org/x/net` to v0.60.0 to address GO-2026-6603, GO-2026-6610, GO-2026-6611, GO-2026-6612, and GO-2026-6617.

### Exporter endpoint URLs in logs

(2026-10-prometheus-prometheus-release-notes)

Prometheus 3.13.5 updates OpenTelemetry to v1.45.0 to prevent exporter endpoint URLs from leaking into info logs (GO-2026-6505).
