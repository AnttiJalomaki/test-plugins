# Upgrades and Operations

## Deprecations and configuration migration

### Program sections, native mailers and OpenTracing (3.1.0; breaking-changes; 3.3.0; 3.4.0-update-2)

The `program` section and legacy C-based mailers are deprecated in 3.1.0 and scheduled for removal in 3.3. Move commands from the `program` section into a service manager. For the Data Plane API, the service manager can start it before HAProxy.

Lua mailers replace the C implementation. Load `examples/lua/mailers.lua`, available since 2.8, to keep using your existing `mailers` configuration after the native implementation is removed. In 3.3.0, a `mailers` section emits a warning if the Lua mailer implementation has not been loaded.

The `opentracing` filter is scheduled for deprecation in 3.3 and removal in 3.5. Migrate configurations that use OpenTracing before upgrading to 3.5.

### Deprecation warning control (3.1.0)

Set `expose-deprecated-directives` in `global` to suppress deprecation warnings.

```haproxy
global
    expose-deprecated-directives
```

### Unique proxy and server names (3.1.0; breaking-changes)

Duplicate names across proxy families such as `frontend`, `listen`, `backend`, `defaults`, and `log-forward`, as well as duplicate server names, trigger deprecation warnings in 3.1.0 and are scheduled to become errors in 3.3. Give each server a unique name within its backend, even when the servers have distinct numeric `id` values.

### Environment variables and empty configuration arguments (3.2.0; 3.3.0-update-2)

**3.2.0:** Empty arguments now warn, including double-quoted environment variables that expand to an empty string. Use `${NAME[*]}` for optional expansion. Empty arguments are scheduled to become errors in the next release.

**3.3.0-update-2:** An unresolved configuration variable such as `${NAME}` now raises an error even at the end of a line, and the parser suggests similar variable names. Empty expansions preserve configuration arguments later on the same line.

### Master-worker startup, removal scope and failure handling (3.3.0; enterprise-3.3-and-aloha-18.0; breaking-changes; upgrade-compatibility)

Use `-W` or `-Ws` to enable master-worker mode because the global `master-worker` directive is deprecated in 3.3.0. Enterprise 3.3 still accepts the deprecated keyword; its release announcement schedules removal for 3.5. The planned 3.5 removal applies to the standalone `master-worker` directive. Configurations can retain `master-worker no-exit-on-failure`.

The global `master-worker no-exit-on-failure` directive requires `-W` or `-Ws` on the startup command line and keeps the remaining workers running when a worker segfaults. The default `mworker-max-reloads` is 50.

### Legacy backend routing migration (3.3.0; breaking-changes)

**3.3.0:** Using `dispatch` or `option transparent` in a backend now emits a deprecation warning.

**breaking-changes:** Replace `dispatch` with a `server` line using the same address before its planned removal in 3.5. Set `weight 0` on any existing servers in that backend to preserve dispatch as the default destination.

```haproxy
backend legacy_dispatch
    server dispatch 192.0.2.10:8080
```

**breaking-changes:** The legacy backend directives `transparent` and `option transparent` are scheduled for removal in 3.5. Use a server with address `0.0.0.0` to route to the original TPROXY destination.

```haproxy
backend original_destination
    server original_dst 0.0.0.0
```

### Frontend and backend QUIC directive migration (3.3.0; breaking-changes)

Replace `no-quic` with `tune.quic.listen off` in `global` to disable QUIC on all frontend listeners. Use `tune.quic.listen on` to enable it. In 3.3.0, the `tune.quic.frontend` prefix is deprecated in favor of `tune.quic.fe`.

Most global QUIC tuning options now have separate frontend and backend forms. Use the replacement named in the 3.3 startup warning before the old keyword's planned removal in 3.5.

### OpenSSL 1.0.2 build support (breaking-changes)

HAProxy 3.5 is slated to drop build support for OpenSSL 1.0.2, potentially without a separate deprecation release.

### Experimental directive cleanup (3.3.0)

`tune.disable-fast-forward` no longer requires `expose-experimental-directives`. HAProxy warns when `expose-experimental-directives` is set and the configuration uses no experimental features.

### Compatibility between LTS branches (breaking-changes; upgrade-compatibility)

**breaking-changes:** The next LTS preserves supported features from the preceding non-LTS branch and keeps configurations that loaded without warnings compatible with `zero-warning`. Deprecations generally become warnings in a non-LTS branch and configuration errors in the next non-LTS branch, at least a year later.

**upgrade-compatibility:** The project aims to introduce replacements early enough for a single configuration to load with `zero-warning` on consecutive LTS branches. If you switch between those branches, use the replacement once both accept it.

## Process startup and service management

### Worker-owned configuration parsing (3.1.0)

In master-worker mode, the worker parses the configuration during startup and reloads.

### Root startup warning (3.3.0)

Startup warns when HAProxy runs as root and the global `user` directive is missing. Set `user` to the account that should run HAProxy after initialization.

### User and group lookup in static builds (3.3.0)

A static build can warn at startup about `user` and `group` lookup through libc. Configure numeric `uid` and `gid` in that case.

### Daemon warning with systemd (3.3.0-update-2)

HAProxy warns if the global `daemon` directive is used with `-Ws`. Omit `daemon` when the systemd unit starts HAProxy with `-Ws` and supervises it in the foreground.

### Configuration fragments in the systemd unit (release-status)

The systemd unit shipped with 3.4.0 loads configuration fragments from `conf.d`.

## CPU topology, affinity and listener limits

### Automatic CPU placement and selection (3.2.0; 3.2.0-update-2; 3.3.0)

In 3.2.0, automatic placement uses CPU topology and defaults to CPUs from one NUMA node. Using more than 64 threads still requires explicit configuration. The default limits rise from 256 to 1024 threads and from 16 to 32 thread groups.

Use `cpu-set` to include or exclude CPUs before `cpu-policy` assigns threads and thread groups. The 3.2.0-update-2 default policy is `first-usable-node`. Use `performance` for topology-based grouping and to select performance cores on heterogeneous systems. Run `haproxy -f /etc/haproxy/haproxy.cfg -dc -c` to display the resulting bindings.

```haproxy
global
    cpu-set only-node 0 only-thread 0
    cpu-policy performance
```

In 3.3.0, `cpu-policy` defaults to `performance`, which selects performance cores on systems with mixed core types. Automatic placement can use all available NUMA nodes and more than 64 threads.

### CPU affinity masks (3.2)

Use `cpu-set drop-cpu 0-1` to exclude CPU IDs 0 and 1 or `cpu-set only-cpu 2-7` to restrict HAProxy to IDs 2 through 7. Use `cpu-set reset` to clear an inherited affinity mask set by a tool such as `taskset`.

### CPU placement on hybrid processors (3.3.3)

The `performance` and `efficiency` CPU policies now use physical core counts to distinguish core types. This can change thread placement on hybrid processors.

### CPU affinity modes (3.4)

The global `cpu-affinity` setting defaults to `per-group`, which allows a thread to use any CPU assigned to its group. Use `per-core` for one physical core's hardware threads, `per-thread` for one hardware thread, `per-ccx` for one CCX, or `per-group loose` to let groups that share a CPU list use the entire list.

### Threads per physical core (3.4)

`cpu-policy performance threads-per-core 1` starts one HAProxy thread per selected physical core on SMT systems and makes `per-core` the affinity default unless explicitly overridden. The default `threads-per-core auto` uses each selected hardware thread.

### Thread-group size cap (3.4.0)

Set `max-threads-per-group` in `global` to cap the size of automatically configured thread groups. The default cap is 16. For example, pair `cpu-affinity per-ccx` with `max-threads-per-group 4` on a system with four cores per CCX.

### Thread-group range validation (3.3.0)

If a `thread-groups` range exceeds `nbthreads`, startup warns and drops the out-of-range threads. Startup fails if the group has no threads left.

### Session rate limits across thread groups (2026-11-haproxy-release-notes)

From 3.4.8, `rate-limit sessions` enforces the listener's session limit across thread groups.

## Builds, packages and development tools

### Linux build targets (3.3.0; 3.3.0-update-2)

**3.3.0:** The `linux-glibc` build target now requires Linux 4.17 or newer for kernel TLS support.

**3.3.0-update-2:** Use `make TARGET=linux-glibc-legacy` to build for Linux kernels older than 4.17.

### AWS-LC package channel (3.3)

The separate performance package channel offers binaries built with AWS-LC for Ubuntu 24.04, Debian 12, and Debian 13. At the 3.3 announcement, the channel carried 3.2 packages, with 3.3 packages and AWS-LC Docker images due later. [Downloads](https://www.haproxy.com/downloads)

### Version flags (3.3.0)

Use `haproxy -vq` for the version, `haproxy -vqs` for the short version, or `haproxy -vqb` for the branch.

### halog installation target (3.3.0)

Use `make install-admin` to build and install `halog`.

### Unit-test entry points (3.2)

With a build compiled with `-DDEBUG_UNIT`, pass `-U <function>` to run a unit-test function after configuration parsing. Use `make unit-tests` to run the unit tests from the source tree.

### HATerm test server (3.4)

The source tree includes `haterm`, a configurable test server for HTTP/1, HTTP/2, and HTTP/3 workloads over TCP, TLS, or QUIC as appropriate. [Usage documentation](https://github.com/haproxy/haproxy/blob/master/doc/haterm.txt)

## Maintenance, releases and bug handling

### Support windows and patch levels (branch-maintenance)

Even-numbered branches are LTS and receive five years of maintenance. Odd-numbered stable branches are maintained for 12–18 months, with timing based on user feedback. Stay on the latest released patch for your supported branch and retest on that patch before reporting a bug.

### Pending backports and released fixes (branch-maintenance)

Read a branch bug page’s “known bugs” total as the count of fixes queued in that branch since its latest release. Fixes land in development first and are backported in batches. Check whether a development fix applies to your branch, then check the release changelog to confirm which patch includes it.

### Severity and upgrade timing (branch-maintenance)

`MINOR` issues have limited impact and easy mitigations. `MEDIUM` issues may require configuration changes or temporarily disabling a feature. `MAJOR` issues threaten near-term reliability and are difficult to work around without losing performance or functionality, so plan an upgrade as soon as possible. `CRITICAL` issues require an immediate upgrade for reliability or security, and the project cuts a release even for a single critical fix.

### July 2026 support snapshot (branch-maintenance)

On 2026-07-28, the published matrix listed 3.4.2, 3.3.12, 3.2.21, 3.0.25, 2.8.26, and 2.6.31 as the latest patches for their branches. LTS end of life was scheduled for 3.4 in 2031 Q2, 3.2 in 2030 Q2, and 3.0 in 2029 Q2. Stable 3.3 was scheduled to reach end of life in 2027 Q1. Branches 2.8 and 2.6 were already receiving critical fixes only, with end of life in 2028 Q2 and 2027 Q2, respectively. Branches 3.1 and 2.4 were unmaintained, and 3.5 was still in development.

### August maintenance releases (release-status)

The release index lists `3.4.4`, `3.3.14`, `3.2.23`, `3.0.27`, `2.8.28`, and `2.6.33` as the maintenance patches released on 2026-08-27.

### 3.5 release schedule (release-status)

The development release dated 2026-09-03 is `3.5-dev6`. The release index targets 2026 Q4 for the 3.5 stable release and 2028 Q1 for end of life.

## Fusion control-plane management

### Enterprise load balancer compatibility (fusion-2.0)

Fusion 2.0 adds support for managing Enterprise load balancer versions 3.1 and 3.2.

### Centralized Security Profiles (fusion-2.0)

Apply the supplied default Security Profile to an application or define a reusable custom profile. Fusion can centrally coordinate Bot Management, WAF, the Global Profiling Engine, ACLs, CAPTCHA, allowlists, and denylists.

### Threat-Response Matrix (fusion-2.0)

In the web UI, connect Monitored Signals to Decisions using thresholds and logical operators, with a recommended Decision available for each signal. Use Learning Mode to observe a profile's effect on live traffic, then switch to Enforcement Mode to apply its decisions.

### Consul Enterprise discovery (fusion-2.0)

Fusion service discovery supports Consul Enterprise partitions and namespaces. The Consul integration also supports the key-value store.

### Metadata-driven configuration (fusion-2.0)

Use variable and map transformers to map Consul tags and service metadata key-value pairs, or Kubernetes annotations, version tags, and canary labels, to proxy configuration directives. Conditional automation controls which configuration is generated.

### Kubernetes control-plane deployment (fusion-2.0)

Install the Fusion Operator by applying its manifest with `kubectl apply`. The operator configures images and provisions the Fusion control plane and its databases inside the cluster.

### Declarative resource management (fusion-2.0)

Use the official Terraform provider or the enhanced Ansible playbook support to declare the state of managed clusters, groups, and configuration objects down to individual frontends and backends.

### OIDC group-to-role mapping (fusion-2.0)

Configure mappings from identity-provider groups to Fusion RBAC roles. At login, Fusion reads the group claims in the OIDC token and assigns the mapped roles.

### Fusion API v2 (fusion-2.0)

Fusion 2.0 introduces API v2 for control-plane integrations. [API reference](https://customer-docs.haproxy.com/haproxy-fusion-api/)

### LTS lifecycle (fusion-2.0)

Starting with 2.0, every Fusion release is LTS with two years of active support followed by six months of migration support.
