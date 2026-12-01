# Upgrades and Maintenance

## Deprecations and configuration migration

### Program, native mailers, and OpenTracing migration

(3.1.0)

The `program` section and legacy C-based mailers are deprecated in 3.1 and scheduled for removal in 3.3, with Lua mailers replacing the C implementation. The `opentracing` filter is scheduled for deprecation in 3.3 and removal in 3.5.

(breaking-changes)

Move commands from the `program` section into a service manager. For the Data Plane API, the service manager can start it before HAProxy.

(3.3.0)

A `mailers` section emits a warning if the Lua mailer implementation has not been loaded.

(breaking-changes)

Load `examples/lua/mailers.lua`, available since 2.8, to keep using your existing `mailers` configuration after the native implementation is removed.

(3.4.0-update-2)

Migrate configurations that use OpenTracing before upgrading to 3.5.

### Unique proxy and server names

(3.1.0)

Duplicate names across proxy families such as `frontend`, `listen`, `backend`, `defaults`, and `log-forward`, as well as duplicate server names, trigger deprecation warnings in 3.1 and are scheduled to become errors in 3.3.

(breaking-changes)

Give each server a unique name within its backend, even when the servers have distinct numeric `id` values.

### Master-worker startup, failure handling, and removal scope

(3.3.0)

Use `-W` or `-Ws` to enable master-worker mode because the global `master-worker` directive is deprecated. `master-worker no-exit-on-failure` keeps the remaining workers running when a worker segfaults. The default `mworker-max-reloads` is 50.

(breaking-changes)

The global `master-worker no-exit-on-failure` directive requires `-W` or `-Ws` on the startup command line.

(enterprise-3.3-and-aloha-18.0)

Enterprise 3.3 still accepts the deprecated `master-worker` configuration keyword. The Enterprise 3.3 release announcement schedules its removal for 3.5.

(upgrade-compatibility)

The planned 3.5 removal applies to the standalone `master-worker` directive. Configurations can retain `master-worker no-exit-on-failure`.

### Legacy backend routing migration

(3.3.0)

Using `dispatch` or `option transparent` in a backend now emits a deprecation warning.

(breaking-changes)

Replace `dispatch` with a `server` line using the same address before its planned removal in 3.5. Set `weight 0` on any existing servers in that backend to preserve dispatch as the default destination.

```haproxy
backend legacy_dispatch
    server dispatch 192.0.2.10:8080
```

(breaking-changes)

The legacy backend directives `transparent` and `option transparent` are scheduled for removal in 3.5. Use a server with address `0.0.0.0` to route to the original TPROXY destination.

```haproxy
backend original_destination
    server original_dst 0.0.0.0
```

### Frontend QUIC keyword migration

(3.3.0)

Replace `no-quic` with `tune.quic.listen off` in `global` to disable QUIC on all frontend listeners. Use `tune.quic.listen on` to enable it. The `tune.quic.frontend` prefix is deprecated in favor of `tune.quic.fe`.

(breaking-changes)

Most global QUIC tuning options now have separate frontend and backend forms. Use the replacement named in the 3.3 startup warning before the old keyword's planned removal in 3.5.

### Deprecation warning control

(3.1.0)

Set `expose-deprecated-directives` in `global` to suppress deprecation warnings.

```haproxy
global
    expose-deprecated-directives
```

### Experimental directive cleanup

(3.3.0)

`tune.disable-fast-forward` no longer requires `expose-experimental-directives`. HAProxy warns when `expose-experimental-directives` is set and the configuration uses no experimental features.

### Configuration compatibility across branches

(breaking-changes)

The next LTS preserves supported features from the preceding non-LTS branch and keeps configurations that loaded without warnings compatible with `zero-warning`. Deprecations generally become warnings in a non-LTS branch and configuration errors in the next non-LTS branch, at least a year later.

(upgrade-compatibility)

The project aims to introduce replacements early enough for a single configuration to load with `zero-warning` on consecutive LTS branches. If you switch between those branches, use the replacement once both accept it.

## Startup, parsing, and validation

### Worker-owned configuration parsing

(3.1.0)

In master-worker mode, the worker parses the configuration during startup and reloads.

### Root startup warning

(3.3.0)

Startup warns when HAProxy runs as root and the global `user` directive is missing. Set `user` to the account that should run HAProxy after initialization.

### Daemon warning with systemd

(3.3.0-update-2)

HAProxy warns if the global `daemon` directive is used with `-Ws`. Omit `daemon` when the systemd unit starts HAProxy with `-Ws` and supervises it in the foreground.

### Configuration fragments in the systemd unit

(release-status)

The systemd unit shipped with 3.4.0 loads configuration fragments from `conf.d`.

### Empty and unresolved configuration arguments

(3.2.0)

Empty arguments now warn, including double-quoted environment variables that expand to an empty string. Use `${NAME[*]}` for optional expansion. Empty arguments are scheduled to become errors in the next release.

(3.3.0-update-2)

An unresolved configuration variable such as `${NAME}` now raises an error even at the end of a line, and the parser suggests similar variable names. Empty expansions preserve configuration arguments later on the same line.

### User and group lookup in static builds

(3.3.0)

A static build can warn at startup about `user` and `group` lookup through libc. Configure numeric `uid` and `gid` in that case.

### Thread-group range validation

(3.3.0)

If a `thread-groups` range exceeds `nbthreads`, startup warns and drops the out-of-range threads. Startup fails if the group has no threads left.

### Server-name header restrictions

(3.3.0)

`http-send-name-header` now rejects `connection`, `content-length`, `host`, and `transfer-encoding` as its output header.

### ACL match-type validation

(3.3.0)

An ACL may specify only one `-m` match type. HAProxy also warns when the fetch keyword implies a different match type, as in `path_beg -m reg`.

### Capture slot validation

(3.4.3)

`capture.req.hdr`, `capture.res.hdr`, and HTTP `capture` actions now reject negative capture IDs.

### Bounds checks for configured indexes

(2026-11-haproxy-release-notes)

3.4.9 rejects negative capture lengths, negative stick-counter IDs in `sc-*` actions, and invalid `gpc` and `gpt` array indexes.

### Extra arguments in backend declarations

(2026-10-haproxy-release-notes)

The configuration parser now rejects extra arguments in `backend` section declarations.

### Combining localpeer with the startup flag

(2026-10-haproxy-release-notes)

HAProxy now accepts a configured `localpeer` together with the `-L` command-line flag and emits a warning.

## Builds, packages, and test tools

### Linux build targets

(3.3.0)

The `linux-glibc` build target now requires Linux 4.17 or newer for kernel TLS support.

(3.3.0-update-2)

Use `make TARGET=linux-glibc-legacy` to build for Linux kernels older than 4.17.

### OpenSSL 1.0.2 build support

(breaking-changes)

HAProxy 3.5 is slated to drop build support for OpenSSL 1.0.2, potentially without a separate deprecation release.

### AWS-LC package channel

(3.3)

The separate performance package channel offers binaries built with AWS-LC for Ubuntu 24.04, Debian 12, and Debian 13. At the 3.3 announcement, the channel carried 3.2 packages, with 3.3 packages and AWS-LC Docker images due later. [Downloads](https://www.haproxy.com/downloads)

### Version flags

(3.3.0)

Use `haproxy -vq` for the version, `haproxy -vqs` for the short version, or `haproxy -vqb` for the branch.

### halog installation target

(3.3.0)

Use `make install-admin` to build and install `halog`.

### Unit-test entry points

(3.2)

With a build compiled with `-DDEBUG_UNIT`, pass `-U <function>` to run a unit-test function after configuration parsing. Use `make unit-tests` to run the unit tests from the source tree.

### HATerm test server

(3.4)

The source tree includes `haterm`, a configurable test server for HTTP/1, HTTP/2, and HTTP/3 workloads over TCP, TLS, or QUIC as appropriate. [Usage documentation](https://github.com/haproxy/haproxy/blob/master/doc/haterm.txt)

## Maintenance policy and release status

### Support windows and patch levels

(branch-maintenance)

Even-numbered branches are LTS and receive five years of maintenance. Odd-numbered stable branches are maintained for 12–18 months, with timing based on user feedback. Stay on the latest released patch for your supported branch and retest on that patch before reporting a bug.

### Severity and upgrade timing

(branch-maintenance)

`MINOR` issues have limited impact and easy mitigations. `MEDIUM` issues may require configuration changes or temporarily disabling a feature. `MAJOR` issues threaten near-term reliability and are difficult to work around without losing performance or functionality, so plan an upgrade as soon as possible. `CRITICAL` issues require an immediate upgrade for reliability or security, and the project cuts a release even for a single critical fix.

### Pending backports and released fixes

(branch-maintenance)

Read a branch bug page’s “known bugs” total as the count of fixes queued in that branch since its latest release. Fixes land in development first and are backported in batches. Check whether a development fix applies to your branch, then check the release changelog to confirm which patch includes it.

### July 2026 support snapshot

(branch-maintenance)

On 2026-07-28, the published matrix listed 3.4.2, 3.3.12, 3.2.21, 3.0.25, 2.8.26, and 2.6.31 as the latest patches for their branches. LTS end of life was scheduled for 3.4 in 2031 Q2, 3.2 in 2030 Q2, and 3.0 in 2029 Q2. Stable 3.3 was scheduled to reach end of life in 2027 Q1. Branches 2.8 and 2.6 were already receiving critical fixes only, with end of life in 2028 Q2 and 2027 Q2, respectively. Branches 3.1 and 2.4 were unmaintained, and 3.5 was still in development.

### August maintenance releases

(release-status)

The release index lists `3.4.4`, `3.3.14`, `3.2.23`, `3.0.27`, `2.8.28`, and `2.6.33` as the maintenance patches released on 2026-08-27.

### 3.5 release schedule

(release-status)

The development release dated 2026-09-03 is `3.5-dev6`. The release index targets 2026 Q4 for the 3.5 stable release and 2028 Q1 for end of life.

### QUIC security fixes and branch-specific patch levels

(3.3.3)

Upgrade deployments with QUIC listeners to 3.3.3 to fix two remote crash vulnerabilities, CVE-2026-26080 and CVE-2026-26081. If the upgrade must wait, set `tune.quic.listen off` in `global` to mitigate both issues.

(release-status)

The first releases with the fix for CVE-2026-26081 on branches 3.0 and 3.1 are `3.0.12` and `3.1.14`, respectively. On branch 3.2, `3.2.12` fixes both CVE-2026-26080 and CVE-2026-26081.

## Kubernetes Ingress Controller upgrade compatibility

### TCP resource class filtering

(kubernetes-ingress-controller-3.1)

Before upgrading from 3.0 or earlier with the controller's `ingress.class` flag set, add the matching `ingress.class` annotation to each existing TCP custom resource. With that flag set in 3.1, the controller removes the generated HAProxy frontends and backends for unannotated TCP resources unless `empty-ingress-class` is enabled.

### Version compatibility

(kubernetes-ingress-controller-3.1)

Controller 3.1 bundles HAProxy 3.1, and its tested Kubernetes versions include 1.32. The controller's [end-of-life table](https://www.haproxy.com/documentation/kubernetes-ingress/community/end-of-life-dates/) lists the versions supported in parallel.

## Unified Gateway installation and upgrades

### Gateway API compatibility

(unified-gateway-1.0)

Unified Gateway 1.0 uses the HAProxy 3.2 LTS data plane and supports Kubernetes Gateway API versions 1.3, 1.4, and 1.5.

### Helm installation and CRD lifecycle

(unified-gateway-1.0)

Install the upstream Gateway API CRDs before the chart. Enable `crds.install` to install and track the `Backend`, `HugConf`, and `HugGate` CRDs in the Helm release, and enable `gatewayClass.create` to create the `haproxy` GatewayClass.

```sh
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.0/experimental-install.yaml
helm repo add haproxytech https://haproxytech.github.io/helm-charts
helm install haproxy-unified-gateway haproxytech/haproxy-unified-gateway \
  --namespace haproxy-unified-gateway --create-namespace \
  --set crds.install=true --set gatewayClass.create=true
```

### Chart and controller image upgrades

(unified-gateway-1.0)

`helm upgrade --version` selects the chart version, and the chart applies updated gateway CRD schemas before rolling out the controller. An explicit `image.tag` in `values.yaml` pins the controller image across chart upgrades, so update the tag to select a new image or remove it to follow the chart's `appVersion`.

```sh
helm upgrade haproxy-unified-gateway haproxytech/haproxy-unified-gateway \
  --namespace haproxy-unified-gateway --values values.yaml --version 1.1.0
```

## Fusion deployment and control-plane integrations

### Enterprise load balancer compatibility

(fusion-2.0)

Fusion 2.0 adds support for managing Enterprise load balancer versions 3.1 and 3.2.

### Kubernetes control-plane deployment

(fusion-2.0)

Install the Fusion Operator by applying its manifest with `kubectl apply`. The operator configures images and provisions the Fusion control plane and its databases inside the cluster.

### Declarative resource management

(fusion-2.0)

Use the official Terraform provider or the enhanced Ansible playbook support to declare the state of managed clusters, groups, and configuration objects down to individual frontends and backends.

### Fusion API v2

(fusion-2.0)

Fusion 2.0 introduces API v2 for control-plane integrations. [API reference](https://customer-docs.haproxy.com/haproxy-fusion-api/)

### LTS lifecycle

(fusion-2.0)

Starting with 2.0, every Fusion release is LTS with two years of active support followed by six months of migration support.

## Enterprise Data Plane API client migration

### Certificate-load API paths require the parent store

(enterprise-3.3-and-aloha-18.0)

Enterprise Data Plane API 3.3 requires the parent `crt-store` name in the path for every certificate-load operation. Update clients to use these routes when upgrading.

```text
GET    /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads
POST   /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads
GET    /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads/{certificate}
PUT    /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads/{certificate}
DELETE /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads/{certificate}
```

### Data Plane API endpoint removals

(enterprise-3.3-and-aloha-18.0)

The `/services/git` configuration management endpoints and `/services/aloha` service management endpoints are deprecated but still functional in Enterprise Data Plane API 3.3.0. Migrate workflows that use either group before upgrading to API 3.4.0, which removes both.
