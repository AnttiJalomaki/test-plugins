# NGINX Plus operations and modules

## Release support, upgrades, and replacements

### Release support windows
Version boundary: unversioned, documented as of 2026-12-20

Routine development for a release ends when its successor ships, and critical patches and security updates apply to the two most recent releases. Technical support runs for 24 months from the initial release date, and patch releases do not restart that period.

Source: <https://docs.nginx.com/nginx/releases/#support> <https://docs.nginx.com/nginx/releases/#technical-support-services>

### R36 platform changes
Version boundary: Changed in R36

R36 adds Debian 13, Rocky Linux 10, and SLES 16. It removes Alpine Linux 3.19 and deprecates Alpine Linux 3.20.

Source: <https://docs.nginx.com/nginx/releases/#r36>

### Repository migration before upgrading
Version boundary: Changed in R24

Package repositories are separated by operating system distribution and license subscription. Before upgrading from an earlier release, you must reconfigure the repository to point to the correct location.

Source: <https://docs.nginx.com/nginx/releases/#r24>

### OpenTracing module removal
Version boundary: Removed in R34

OpenTracing was deprecated in R31 and is no longer available in R34. The recommended replacement is the OpenTelemetry dynamic module, available as `nginx-plus-module-otel` from R29.

Source: <https://docs.nginx.com/nginx/releases/#r29> <https://docs.nginx.com/nginx/releases/#r31> <https://docs.nginx.com/nginx/releases/#r34>

### Replacement for the upstream and status APIs
Version boundary: Removed in R16

R13 introduces the NGINX Plus API as the replacement for `upstream_conf` and Extended Status. R15 is the last release to support the legacy APIs, and R16 no longer distributes their modules.

Source: <https://docs.nginx.com/nginx/releases/#r13> <https://docs.nginx.com/nginx/releases/#r15> <https://docs.nginx.com/nginx/releases/#r16>

### Replacement for the extras package
Version boundary: Removed in R11

R10 is the last release to include `nginx-plus-extras`. To upgrade, migrate to `nginx-plus` and install the dynamic modules you need.

Source: <https://docs.nginx.com/nginx/releases/#r10> <https://docs.nginx.com/nginx/releases/#r11>

### HTTP/3 and QUIC packaging
Version boundary: Changed in R30

R29 offered experimental HTTP/3 and QUIC support in the `nginx-plus-quic` package. R30 adds native HTTP/3 and QUIC support to NGINX Plus.

Source: <https://docs.nginx.com/nginx/releases/#r29> <https://docs.nginx.com/nginx/releases/#r30>

### Official container images
Version boundary: Added in R32

Official NGINX Plus container images are available starting in R32. R36 adds ACME, OpenTelemetry, and Prometheus exporter modules to the images with bundled modules.

Source: <https://docs.nginx.com/nginx/releases/#r32> <https://docs.nginx.com/nginx/releases/#r36>

## Licensing and usage reporting

### Per-instance JWT licensing
Version boundary: Changed in R33

Each instance requires a JWT obtained from MyF5, in `/etc/nginx/` on Linux, in `/usr/local/etc/nginx/` on FreeBSD, or at the path set with `mgmt { license_token /etc/nginx/subscription.jwt; }`. R35 adds automatic license renewal.

Source: <https://docs.nginx.com/nginx/releases/#r33> <https://docs.nginx.com/nginx/releases/#r35>

### Initial and hourly usage reporting
Version boundary: Changed in R33

The initial report should be sent at startup after installation or upgrade to R33, and NGINX Plus stops processing traffic if the licensing endpoint does not receive it unless a 180-day grace period is enabled with `enforce_initial_report`. Reports are sent hourly over a secure connection, with optional relay via NGINX Instance Manager for network-restricted deployments and proxy support added in R34.

Source: <https://docs.nginx.com/nginx/releases/#r33> <https://docs.nginx.com/nginx/releases/#r34>

## Authentication and TLS

### Native OpenID Connect
Version boundary: Added in R34

`ngx_http_oidc_module` provides native OIDC authentication. R35 adds relying-party-initiated logout and UserInfo endpoint support, and R36 adds PKCE, front-channel logout, and POST client authentication.

Source: <https://docs.nginx.com/nginx/releases/#r34> <https://docs.nginx.com/nginx/releases/#r35> <https://docs.nginx.com/nginx/releases/#r36>

### Access decisions from variables
Version boundary: Added in R35

The `auth_require` module can make access decisions from any variable available when it runs, including key-value and njs variables. It is designed primarily for authentication, especially with OIDC.

Source: <https://docs.nginx.com/nginx/releases/#r35>

### Encrypted and nested JWTs
Version boundary: Added in R24 for JWE and R25 for nested JWTs

R24 adds JSON Web Encryption support, and R25 adds `auth_jwt_type nested;` for signed-then-encrypted tokens. In R25, `$jwt_payload` returns the inner JWS token for a nested JWT or the JSON claims for JWE.

Source: <https://docs.nginx.com/nginx/releases/#r24> <https://docs.nginx.com/nginx/releases/#r25>

### Additional JWT validation conditions
Version boundary: Added in R25

`auth_jwt_require` specifies additional conditions for JWT validation. R27 lets you set the status returned when a condition fails, as in `auth_jwt_require $jwt_claim_sub error=403;`.

Source: <https://docs.nginx.com/nginx/releases/#r25> <https://docs.nginx.com/nginx/releases/#r27>

### Native ACME certificate automation
Version boundary: Added in R35

The ACME dynamic module supports automated certificate management through ACME. R36 adds support for configuring ACME challenges and for keys used in external account authorization.

Source: <https://docs.nginx.com/nginx/releases/#r35> <https://docs.nginx.com/nginx/releases/#r36>

### Loading certificates from key-value storage
Version boundary: Added in R18

Use the `data:` prefix to load a certificate from the value itself, as in `ssl_certificate data:$certificate;` where `$certificate` comes from the key-value store.

Source: <https://docs.nginx.com/nginx/releases/#r18>

### Default TLS protocols
Version boundary: Changed in R34

`ssl_protocols` defaults to TLS 1.2 and TLS 1.3 when the OpenSSL library supports them. With OpenSSL 1.0.0 or older, the defaults are TLS 1.0 and TLS 1.1.

Source: <https://docs.nginx.com/nginx/releases/#r34>

### TLS session key logging
Version boundary: Added in R33

`ssl_key_log /var/log/nginx/tls.keys;` in HTTP or stream writes client connection keys to a Wireshark-compatible `SSLKEYLOGFILE`. Use `proxy_ssl_key_log`, `grpc_ssl_key_log`, or `uwsgi_ssl_key_log` for the corresponding upstream connections.

Source: <https://docs.nginx.com/nginx/releases/#r33>

### Automatic TLS ticket-key rotation
Version boundary: Changed in R28

Using shared memory for `ssl_session_cache`, for example `ssl_session_cache shared:TLS:10m;`, enables automatic rotation of TLS session ticket encryption keys.

Source: <https://docs.nginx.com/nginx/releases/#r28>

## Upstream routing, affinity, and health checks

### Conditional access to upstream peers
Version boundary: Added in R36

`proxy_allow_upstream` specifies conditions for access to a proxied server, and `denied` is a retry condition in `proxy_next_upstream`, as in `proxy_next_upstream error timeout denied;`. FastCGI, gRPC, memcached, tunnel, SCGI, and uwsgi have corresponding controls.

Source: <https://docs.nginx.com/nginx/releases/#r36>

### Bind on each upstream connection attempt
Version boundary: Added in R36

`proxy_bind_dynamic on;` performs the bind operation on each upstream connection attempt. FastCGI, gRPC, memcached, tunnel, SCGI, and uwsgi have corresponding `*_bind_dynamic` directives.

Source: <https://docs.nginx.com/nginx/releases/#r36>

### A separate proxied request per peer
Version boundary: Added in R36

`proxy_request_dynamic on;` enables a separate request instance for each proxied server. FastCGI, gRPC, memcached, tunnel, SCGI, and uwsgi have corresponding `*_request_dynamic` directives.

Source: <https://docs.nginx.com/nginx/releases/#r36>

### Variable SameSite for affinity cookies
Version boundary: Changed in R28

A sticky cookie can take its `SameSite` value from a variable, as in `sticky cookie srv_id samesite=$affinity_samesite;` inside an `upstream` block. The literal settings `Strict`, `Lax`, and `None` remain supported.

Source: <https://docs.nginx.com/nginx/releases/#r28>

### Invalid upstream response framing
Version boundary: Changed in R28

NGINX Plus rejects upstream responses containing duplicate or invalid `Content-Length` or `Transfer-Encoding` fields, or both fields together. It ignores most other recognized duplicate upstream response headers with a warning.

Source: <https://docs.nginx.com/nginx/releases/#r28>

### Reusing HTTP health-check connections
Version boundary: Added in R27

For HTTP upstreams, `health_check keepalive_time=60s;` enables connection reuse for active checks and sets the time during which check requests can use a connection.

Source: <https://docs.nginx.com/nginx/releases/#r27>

### Mandatory health checks across reloads
Version boundary: Added in R24 for HTTP and R25 for stream

Newly added peers with `health_check mandatory;` must pass a check before serving traffic, a gate introduced in R12. Use `health_check mandatory persistent;` to preserve mandatory check status across a configuration reload.

Source: <https://docs.nginx.com/nginx/releases/#r12> <https://docs.nginx.com/nginx/releases/#r24> <https://docs.nginx.com/nginx/releases/#r25>

### Variables in active health-check matches
Version boundary: Added in R18

The HTTP health-check `match` block can use `require $check_ok;` to test an arbitrary variable as part of the match.

Source: <https://docs.nginx.com/nginx/releases/#r18>

### Closing active sessions to a removed stream peer
Version boundary: Added in R18

`proxy_session_drop on;` can close existing TCP or UDP sessions to a peer removed from an upstream group by a failed health check, an API call, or DNS re-resolution.

Source: <https://docs.nginx.com/nginx/releases/#r18>

## Stream modules, scripts, and shared configuration

### Handing stream connections to another listener
Version boundary: Added in R32

The `stream_pass` module hands an accepted connection directly to a configured listener in `http`, `stream`, `mail`, or a similar module.

Source: <https://docs.nginx.com/nginx/releases/#r32>

### MQTT stream modules and buffers
Version boundary: Added in R29

R29 adds the MQTT Preread and MQTT Filter modules. In R30, `mqtt_buffers` sets the number of MQTT Filter buffers allocated per connection and supersedes `mqtt_rewrite_buffer_size`.

Source: <https://docs.nginx.com/nginx/releases/#r29> <https://docs.nginx.com/nginx/releases/#r30>

### Cloud-specific PROXY protocol metadata
Version boundary: Added in R28

The HTTP and stream PROXY protocol vendor modules expose provider-specific v2 TLVs as variables for AWS, Google Cloud Platform, and Azure.

Source: <https://docs.nginx.com/nginx/releases/#r28>

### Sharing key-value and rate-limit state across a cluster
Version boundary: Added in R16

The stream Zone Synchronization module can share key-value store and request rate-limiting state across a cluster. R17 adds `zone_sync_ssl_server_name` to send SNI to cluster peers for server-name verification.

Source: <https://docs.nginx.com/nginx/releases/#r16> <https://docs.nginx.com/nginx/releases/#r17>

### Configuration synchronization from a primary node
Version boundary: Added in R12

The `nginx_sync` package synchronizes configuration across NGINX Plus instances from one primary node.

Source: <https://docs.nginx.com/nginx/releases/#r12>

### QuickJS in the CLI and modules
Version boundary: Added in R32

R32 adds QuickJS support to the njs CLI. R33 updates the njs module to 0.8.7 with QuickJS runtime support.

Source: <https://docs.nginx.com/nginx/releases/#r32> <https://docs.nginx.com/nginx/releases/#r33>

### Numeric range maps
Version boundary: Added in R36

The `num_map` module in both `http` and `stream` can assign a variable based on an exact numeric value or a range of numbers.

Source: <https://docs.nginx.com/nginx/releases/#r36>

### Key-value lookup modes and entry expiry
Version boundary: Added in R19 and R20

Use `keyval_zone zone=networks:1m type=ip;` for individual IP addresses and CIDR ranges in R19, or `type=prefix` for string prefix matching in R20. Since R19, each entry can override the zone's default expiration time at creation or on update.

Source: <https://docs.nginx.com/nginx/releases/#r19> <https://docs.nginx.com/nginx/releases/#r20>

## Monitoring

### Monitoring API versions
Version boundary: Changed in R25, R27, R28, and R30

API v7 in R25 adds per-status-code HTTP counts for upstreams, server zones, and location zones. API v8 in R27 adds TLS statistics for HTTP and stream upstreams and server zones, with extended TLS statistics in R28, and API v9 in R30 adds per-worker connection and request counters.

Source: <https://docs.nginx.com/nginx/releases/#r25> <https://docs.nginx.com/nginx/releases/#r27> <https://docs.nginx.com/nginx/releases/#r28> <https://docs.nginx.com/nginx/releases/#r30>
