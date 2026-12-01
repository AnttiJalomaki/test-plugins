# Routing and Health Checks

## Backend balancing and connection pools

### Random balancing defaults and tie-breaking

(3.3.0)

Backends without a `balance` directive now use `random`, which draws two servers and chooses the less loaded one. Set `balance roundrobin` explicitly to retain round-robin scheduling.

(3.3.3)

When sampled servers have the same current load, `balance random` now favors the server with the lower recent request rate.

### Affinity when consistent-hash servers are full

(3.2.0-update-2)

With consistent hashing, `hash-preserve-affinity` controls whether a request stays with its hash-selected server when the server reaches its connection limit or its queue fills up. The policy can allow routing to an available server in those cases.

### Hash keys for dynamic servers

(3.3.3)

Servers added through the Runtime API now honor their configured `hash-key` in backends that use consistent hashing.

### Server ID width in hash keys

(3.3.3)

With the default `hash-key id`, consistent hashing and `balance random` use only the lowest 28 bits of each server ID. Keep server IDs below `268435456` to avoid collisions from truncation.

### Connection-based server limits

(3.2.0)

Add `strict-maxconn` to a server definition to apply `maxconn` to TCP connections. For example, `server app 127.0.0.1:8080 maxconn 30 strict-maxconn` caps the server's TCP connection count at 30.

### Idle server connection sharing and cleanup

(3.2.0-update-2)

Reverse-HTTP backends can reuse an idle connection from another thread group as a last resort when the local group has none available.

(3.4.0)

Set global `tune.idle-pool.shared` to `on` for sharing within a thread group, `full` for sharing across all threads, or `off` to disable sharing. This deprecates `tune.takeover-other-tg-connections`.

(3.3.0-update-2)

Idle server connections can now be purged with `http-reuse never` or when Basic Authentication is used. This improves connection cleanup when removing servers through the Runtime API.

### SPOA backends and idle connection sharing

(3.1.0)

Use `mode spop` for backends that talk to SPOA agents. The mode accepts existing agents and supports the usual backend load-balancing algorithms.

```haproxy
backend spoe_agents
    mode spop
    server agent1 127.0.0.1:12345
```

(3.1.0-update-2)

In a `mode spop` backend, a thread can reuse an idle connection to a SPOA agent that another thread opened.

## Per-request controls and routing samples

### Aborted client requests

(3.3.0)

`option abortonclose` is now on by default in HTTP backends. It can stop processing a request before forwarding it when the client disconnects. Set it in a frontend to skip the TLS handshake for connections that have already closed.

### Per-request retry counts

(3.1.0)

Apply `set-retries` in a `tcp-request` or `http-request` rule to change the retry count at runtime.

```haproxy
    http-request set-retries 1 if { path_beg /status }
```

### Retrying HTTP 421

(3.2.0)

Use `retry-on 421` in a backend to retry requests when an upstream returns 421 Misdirected Request.

### Per-request connect, queue, and tarpit timeouts

(3.4)

`http-request set-timeout` now accepts `connect`, `queue`, and `tarpit`, for example `http-request set-timeout connect 500ms if { path /health }`. The `be_connect_timeout`, `be_queue_timeout`, and `be_tarpit_timeout` fetches return the corresponding backend configuration values in milliseconds.

### Stream overrides survive backend selection

(3.4.3)

Per-stream timeouts and retry counts set by `set-timeout` and `set-retries` before backend selection now carry into the selected backend.

### Request and response pauses

(3.2.0)

Use `http-request pause 250ms` or `http-response pause 250ms` to delay rule processing. Both actions also accept an expression that returns milliseconds.

### Frontend existence converter

(3.4.0)

`fe_exists` tests whether a string sample names a configured frontend, for example `str(site),fe_exists`.

### Timeout, certificate, and thread-group fetches

(3.4.0)

`cur_connect_timeout`, `cur_queue_timeout`, and `cur_tarpit_timeout` return the active stream timeouts in milliseconds, while `fe_tarpit_timeout` returns the frontend's configured tarpit timeout in milliseconds. `ssl_fc_crtname` returns the selected frontend TLS certificate name, and `tgroup` returns the executing thread's zero-based group index.

### Session rate limits across thread groups

(2026-11-haproxy-release-notes)

From 3.4.8, `rate-limit sessions` enforces the listener's session limit across thread groups.

## Health checks and server initialization

### Host headers in legacy HTTP checks

(3.1.0)

`option httpchk` now supports a Host header for the health-check request.

### Health-gated server initialization

(3.1.0)

Use the server's `init-state` setting to keep it down at startup or after leaving maintenance until its first successful health check.

### Health checks on idle connections

(3.2.0)

Use `server app 127.0.0.1:8080 check check-reuse-pool` to allow health checks to reuse idle server connections, including persistent reverse-HTTP connections.

### Reusable health checks

(3.4.0)

Define checks in a named `healthcheck` section and select one per server with `check healthcheck <name>`. Checks can be shared across backends and support the usual check types and `http-check` or `tcp-check` actions.

```haproxy
healthcheck app_check
    type httpchk
    http-check connect
    http-check send meth HEAD uri /health ver HTTP/1.1 hdr Host example.com

backend app
    mode http
    server app1 127.0.0.1:8080 check healthcheck app_check
```

## Runtime backend creation and publication

### Runtime backend lifecycle

(3.4.0)

Create a backend from named defaults on the admin socket and publish it once its servers are ready to receive traffic. With `defaults web_defaults` and a frontend routing through `use_backend %[path,map_beg(virt@paths.map)]`, add the route after publishing and wait for the server and backend to become removable during teardown.

```text
add backend test_backend from web_defaults mode http
add server test_backend/app 127.0.0.1:3000 check
enable server test_backend/app
enable health test_backend/app
publish backend test_backend
add map virt@paths.map /test test_backend

set server test_backend/app state maint
wait 2s srv-removable test_backend/app; del server test_backend/app
unpublish backend test_backend
wait 2s be-removable test_backend; del backend test_backend
del map virt@paths.map /test
```

### Backend selection and defaults retention

(3.4.0)

`default_backend` and `use_backend` skip disabled or unpublished targets by default. Use `force-be-switch` to allow those targets, and set `tune.defaults.purge` in `global` if you want to free the named defaults retained for runtime backend creation.

### Start a configured backend unpublished

(2026-08-haproxy-release-notes)

Set `unpublished` in a `backend` section to start it unpublished. Publish it through the Runtime API when it is ready for traffic.

```haproxy
backend staged
    unpublished
    server app 192.0.2.10:8080
```

### Dynamic server option help

(3.2.0-update-2)

Run `add server help` on the Runtime API to list the supported options for dynamically added servers.

## Stick-table state and counters

### Peer stick-table expiration

(3.2.0)

The receiving peer's locally configured expiration now bounds the lifetime of synchronized stick-table entries.

### Backend connection and stick-table fetches

(3.2.0)

`bc_reused` indicates whether the request used a pooled backend connection, and `sc_key(<ctr>)` gives the key of a tracked counter. `table_clr_gpc(<idx>[,<table>])` returns the previous counter value when clearing it, and `table_inc_gpc(<idx>[,<table>])` returns the incremented value.

### Runtime access to counter and tag arrays

(3.2.0-update-2)

The Runtime API commands `show table`, `set table`, and `clear table` now support indexed stick-table data in `gpc`, `gpc_rate`, and `gpt` arrays.

### Stick-table key size

(2026-10-haproxy-release-notes)

HAProxy now limits stick-table key sizes to what fits in a buffer, accounting for the size of the wire-encoded key.

### Stick-table tracker counts

(2026-10-haproxy-release-notes)

`table_trackers()` now excludes its own lookup from the tracker count.

### Runtime stick-table updates without a key

(2026-11-haproxy-release-notes)

In 3.4.9, omitting the key from `set table` leaves the table intact. Specify the key when updating an entry.

## Enterprise route health, GSLB, and UDP routing

### Native BGP route health injection

(enterprise-3.2)

Use an `rhi-bgp` section for in-process BGP peering and route announcements, with `log global` to use the proxy's logging configuration. This example announces the VIP only while at least one checked backend server is healthy.

```haproxy
rhi-bgp dc1
    hold-time 30
    timeout connect 1s
    timeout open 5s
    timeout reconnect 1s
    timeout keepalive 10s
    timeout min-update-interval 3s
    timeout graceful-restart 5s
    log global
    local-id 192.168.0.101
    local-as 65001
    neighbor 192.168.0.1:179 as 65001
    next-hop-ipv4 192.168.0.101
    acl backend_is_up nbsrv(webservers) gt 0
    rhi-announce addrs 192.168.1.10/32 if backend_is_up

frontend www
    bind 192.168.1.10:80 name http
    default_backend webservers

backend webservers
    server web1 192.168.0.102:80 check
    server web2 192.168.0.103:80 check
```

### GSLB configuration and HTTPS health checks

(enterprise-3.2)

Split GSLB configuration across files by zone or region. GSLB health checks can now use HTTPS to reach data centers.

### UDP ACL routing

(enterprise-3.2)

Use source or destination IP fetches in UDP ACLs and select servers with `use-server`. Add these rules and server definitions to a UDP listener for split-horizon DNS.

```haproxy
udp-lb dns
    acl local src 10.0.0.0/24
    use-server dns1 if local
    use-server dns2 if !local
    server dns1 10.0.0.10:53 check
    server dns2 10.0.0.11:53 check
```

### UDP session persistence

(enterprise-3.2)

Configure session persistence in the UDP Module to keep a client's UDP session on the same backend server.

## Unified Gateway routing and backend reconciliation

### Native configuration overrides

(unified-gateway-1.0)

Use `Global` overrides for process-wide settings such as connection limits, TLS ciphers, and DH parameters, `Defaults` overrides for inherited frontend and backend timeouts and connection handling, and `Backend` overrides for a Service's balancing, health checks, and server options. Beta deployments can migrate `Global` and `Defaults` overrides from ConfigMap mounts to Kubernetes resources that the controller picks up after `kubectl apply`.

### HTTPRoute and TLSRoute listeners

(unified-gateway-1.0)

Use `HTTPRoute` for HTTP and HTTPS with TLS termination, and `TLSRoute` for TLS passthrough routed by the SNI hostname in the ClientHello. The controller generates frontends from Gateway and Route resources, and a single Gateway can have both listener types.

### Backend scaling without reloads

(unified-gateway-1.0)

The controller watches the Kubernetes Endpoints API for each Service referenced by a route and reconciles pod IPs in the running proxy through the Runtime API. During scale-in, connections to departing pods can finish before their backend server entries are removed.

### Session persistence

(unified-gateway-1.0)

Use session persistence to keep a client's requests on the same backend pod for stateful applications.

## Fusion service discovery and generated configuration

### Consul Enterprise discovery

(fusion-2.0)

Fusion service discovery supports Consul Enterprise partitions and namespaces. The Consul integration also supports the key-value store.

### Metadata-driven configuration

(fusion-2.0)

Use variable and map transformers to map Consul tags and service metadata key-value pairs, or Kubernetes annotations, version tags, and canary labels, to proxy configuration directives. Conditional automation controls which configuration is generated.
