# Security and Configuration

## TLS builds, negotiation, certificates, and ciphers

### OpenSSL required for TLS builds in 2.0[^batch-1]

Fluent Bit 2.0 removes mbedTLS support. If your source build linked against mbedTLS, link it against OpenSSL when upgrading.

### TLS protocol and cipher controls[^batch-2]

`tls.min_version` accepts `TLSv1.1`, `TLSv1.2`, or `TLSv1.3`, and `tls.max_version` accepts `TLSv1.2` or `TLSv1.3`. Use `tls.ciphers` to select the allowed ciphers for TLS through 1.2.

### TLS protocol negotiation and sessions[^batch-3]

ALPN replaces NPN for TLS application protocol negotiation. The TLS API adds session invalidation.

### Mutual TLS on inputs[^batch-4]

On a TLS-enabled input configured with `tls.crt_file` and `tls.key_file`, set `tls.verify_client_cert on` to require and validate the sender's certificate.

### TLS certificate revocation lists in 5.1.3[^batch-5]

Set `tls.crl_file` in a TLS-enabled plugin's configuration to check certificate revocation against a local certificate revocation list.

```yaml
tls.crl_file: /etc/fluent-bit/revoked.pem
```

## Input token validation and authentication responses

### OAuth 2.0 validation on HTTP-based inputs[^batch-4]

Inputs including `http` and `opentelemetry` can validate incoming bearer tokens with `oauth2.validate`, `oauth2.issuer`, and `oauth2.jwks_url`. Use `oauth2.allowed_audience`, `oauth2.allowed_clients`, and `oauth2.jwks_refresh_interval` to configure the accepted audiences and clients and how often the keys refresh.

```yaml
pipeline:
  inputs:
    - name: http
      oauth2.validate: true
      oauth2.issuer: https://issuer.example
      oauth2.jwks_url: https://issuer.example/jwks.json
```

### OAuth 2.0 JWKS buffer and deadlines in 5.2.0[^batch-6]

The `http` and `opentelemetry` inputs can configure the buffer size and limit for JWKS retrieval. JWKS requests enforce connection and response deadlines.

### Splunk HEC authentication responses[^batch-7]

The `splunk` input returns Splunk-compatible HTTP `401` or `403` responses for missing, malformed, or invalid HEC authentication.

## Secure Forward and output authentication

### Secure Forward handshake validation[^batch-7]

Secure `forward` inputs validate `PING` messages, and `forward` outputs verify the server digest in `PONG`. Configure a shared key when setting a username and password on a `forward` output.

### OpenTelemetry output request signing[^batch-3]

The `opentelemetry` output can authenticate requests using AWS Signature Version 4 (SigV4).

### OAuth 2.0 client credentials on HTTP outputs[^batch-4]

Set `oauth2.enable on` on the `http` output to enable client-credentials token acquisition. It supports `basic`, `post`, and `private_key_jwt` client authentication.

## YAML variables, generation, and anchors

### File-backed configuration variables[^batch-2]

A YAML `env` value starting with `file://` loads the variable from a file. Reference the resulting value as `${TOKEN}` elsewhere in the configuration.

```yaml
env:
  TOKEN: file://mysecret.txt
```

### YAML configuration from CLI options in 5.2.0[^batch-6]

Fluent Bit can generate a reusable YAML configuration from command-line options.

### YAML anchors in the service section in 5.2.1[^batch-6]

Fluent Bit avoids duplicate configuration entries when processing anchors in the YAML `service` section.

## JSON serialization and network configuration

### JSON Unicode escaping[^batch-3]

All plugins that emit JSON now honor `escape_unicode` when serializing strings.

### Network keepalive in 1.5[^batch-1]

Rename `keepalive` to `net.keepalive` when upgrading to 1.5. Network I/O keepalive is now enabled by default.

[^batch-1]: upgrade-notes.
[^batch-2]: 4.0.0.
[^batch-3]: 4.1.0.
[^batch-4]: 5.0-guide.
[^batch-5]: 2026-10-fluent-fluent-bit-release-notes.
[^batch-6]: 2026-11-fluent-fluent-bit-release-notes.
[^batch-7]: 5.0.9.
