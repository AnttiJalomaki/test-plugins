# Security, Configuration, and Lifecycle

## HTTP listener settings and defaults

### HTTP/2 input default in 3.0 [^upgrade-notes]

The `opentelemetry`, `splunk`, `elasticsearch`, and `http` inputs accept both HTTP/1.1 and HTTP/2 by default. Set `http2 off` in the affected input section if a client, reverse proxy, or load balancer has trouble with HTTP/2.

### Shared HTTP input listener settings (5.0-guide)

The `http`, `splunk`, `elasticsearch`, `opentelemetry`, and `prometheus_remote_write` inputs share the `http_server.*` settings: `http2`, `buffer_chunk_size`, `buffer_max_size`, `max_connections`, `workers`, `ingress_queue_event_limit`, and `ingress_queue_byte_limit`. Legacy per-plugin names such as `http2`, `buffer_chunk_size`, and `buffer_max_size` remain aliases.

```yaml
pipeline:
  inputs:
    - name: http
      http_server.workers: 2
      http_server.max_connections: 128
```

### Fragmented HTTP/1 header limits in 5.2.0 [^november-notes]

The shared HTTP server has configurable limits for parsing fragmented HTTP/1 request headers.

## TLS builds, protocols, and certificates

### OpenSSL required for TLS builds in 2.0 [^upgrade-notes]

Fluent Bit 2.0 removes mbedTLS support. If your source build linked against mbedTLS, link it against OpenSSL when upgrading.

### TLS protocol and cipher controls (4.0.0)

`tls.min_version` accepts `TLSv1.1`, `TLSv1.2`, or `TLSv1.3`, and `tls.max_version` accepts `TLSv1.2` or `TLSv1.3`. Use `tls.ciphers` to select the allowed ciphers for TLS through 1.2.

### TLS protocol negotiation and sessions (4.1.0)

ALPN replaces NPN for TLS application protocol negotiation. The TLS API adds session invalidation.

### Mutual TLS on inputs (5.0-guide)

On a TLS-enabled input configured with `tls.crt_file` and `tls.key_file`, set `tls.verify_client_cert on` to require and validate the sender's certificate.

### TLS certificate revocation lists in 5.1.3 [^october-notes]

Set `tls.crl_file` in a TLS-enabled plugin's configuration to check certificate revocation against a local certificate revocation list.

```yaml
tls.crl_file: /etc/fluent-bit/revoked.pem
```

## Incoming tokens and Forward authentication

### OAuth 2.0 validation on HTTP-based inputs (5.0-guide)

Inputs including `http` and `opentelemetry` can validate incoming bearer tokens with `oauth2.validate`, `oauth2.issuer`, and `oauth2.jwks_url`. Use `oauth2.allowed_audience`, `oauth2.allowed_clients`, and `oauth2.jwks_refresh_interval` to configure the accepted audiences and clients and how often the keys refresh.

```yaml
pipeline:
  inputs:
    - name: http
      oauth2.validate: true
      oauth2.issuer: https://issuer.example
      oauth2.jwks_url: https://issuer.example/jwks.json
```

### OAuth 2.0 JWKS buffer and deadlines in 5.2.0 [^november-notes]

The `http` and `opentelemetry` inputs can configure the buffer size and limit for JWKS retrieval. JWKS requests enforce connection and response deadlines.

### Secure Forward handshake validation (5.0.9)

Secure `forward` inputs validate `PING` messages, and `forward` outputs verify the server digest in `PONG`. Configure a shared key when setting a username and password on a `forward` output.

## YAML, service settings, and serialization

### File-backed configuration variables (4.0.0)

A YAML `env` value starting with `file://` loads the variable from a file. Reference the resulting value as `${TOKEN}` elsewhere in the configuration.

```yaml
env:
  TOKEN: file://mysecret.txt
```

### YAML configuration from CLI options in 5.2.0 [^november-notes]

Fluent Bit can generate a reusable YAML configuration from command-line options.

### YAML anchors in the service section in 5.2.1 [^november-notes]

Fluent Bit avoids duplicate configuration entries when processing anchors in the YAML `service` section.

### Log level from the environment and configuration in 5.1.2 [^september-notes]

Fluent Bit can start when `log_level` is supplied through both the environment and the configuration file.

### JSON Unicode escaping (4.1.0)

All plugins that emit JSON now honor `escape_unicode` when serializing strings.

### Network keepalive in 1.5 [^upgrade-notes]

Rename `keepalive` to `net.keepalive` when upgrading to 1.5. Network I/O keepalive is now enabled by default.

## Source builds and distribution packages

### Package name after 1.9.9 [^upgrade-notes]

Switch from `td-agent-bit` to `fluent-bit` when upgrading past 1.9.9.

### Ubuntu packages in 4.0 [^upgrade-notes]

Fluent Bit 4.0 drops official binary packages for Ubuntu 16.04 (Xenial), 18.04 (Bionic), and 20.04 (Focal). Upgrade the OS or build Fluent Bit from source.

### Kafka plugins on CentOS 7 and Amazon Linux 2 in 4.0 [^upgrade-notes]

The official packages for CentOS 7 and ARM64 Amazon Linux 2 disable both Kafka plugins. To use the Kafka input or output on these platforms, build Fluent Bit from source against a version of `librdkafka` compatible with the platform’s glibc.

### Kafka plugins on CentOS Stream 9 and 10 [^october-notes]

Fluent Bit packages for CentOS Stream 9 and 10 include Kafka input and output plugins starting in 5.1.3 and 5.0.11.

### Linux distribution compatibility (4.1.0)

Fluent Bit adds compatibility for Debian Trixie, Rocky Linux 10, AlmaLinux 10, and CentOS Stream 10.

### SASL dependencies on Rocky Linux and AlmaLinux (4.2.0)

Packaging for Rocky Linux and AlmaLinux now supplies the missing SASL dependencies.

### GPG key import redirects (4.2.0)

GPG key imports in the packaging workflow now follow redirects.

### Bullseye package builds in 5.1.4 [^october-notes]

Fluent Bit package builds for Bullseye use archived distribution repositories.

### libyaml discovery in 5.2.0 [^november-notes]

Source builds support `libyaml` discovery on systems without `pkg-config`.

### Experimental Zig plugins (4.0.0)

Support for plugins written in Zig is experimental and disabled by default. Enable it when building Fluent Bit.

## Process supervision and hot reload

### Supervisor mode (4.1.0)

A parent process monitors the Fluent Bit child process and manages recovery in supervisor mode.

### Hot reload watchdog (4.1.0)

A timeout watchdog guards hot reloads against stalls.

### Configuration path on hot reload in 5.1.2 [^september-notes]

Hot reload preserves the configuration file path.

[^upgrade-notes]: Source batch: `upgrade-notes`.
[^november-notes]: Source batch: `2026-11-fluent-fluent-bit-release-notes`.
[^october-notes]: Source batch: `2026-10-fluent-fluent-bit-release-notes`.
[^september-notes]: Source batch: `2026-09-fluent-fluent-bit-release-notes`.
