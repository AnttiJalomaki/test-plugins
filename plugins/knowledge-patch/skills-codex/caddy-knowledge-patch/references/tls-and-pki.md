# TLS and PKI

Release-note attributions: October release notes: `2026-10-caddyserver-caddy-release-notes`; November release notes: `2026-11-caddyserver-caddy-release-notes`.

## Key exchange, handshake matching, and policy precedence

### Default TLS key exchange (2.10.0)

The hybrid post-quantum group `x25519mlkem768` is enabled by default.

### TLS handshake policies (2.9.0)

TLS handshake matching gains `sni_regexp` for matching the ClientHello server name with a regular expression. Caddyfile module configurations can express handshake matchers, TLS connection policies, and certificate-selection policies.

### Internationalized SNI in 2.11.4

TLS connection policies can match internationalized domain names against the client’s SNI.

### TLS matching (November release notes)

TLS connection policies support the `not` handshake matcher. In HTTP CEL expressions, use `tls()`, `tls('complete')`, or `tls('early_data')` to match the request's TLS state, for example `@early expression tls('early_data')`.

### Fallback SNI

The experimental global `fallback_sni origin.example.net` substitutes that name for certificate selection when the client's SNI matches none of the cached certificates. Caddy must manage a certificate for the fallback name.

### TLS policy precedence (November release notes)

An ECH public name with its own site block uses that site's TLS settings. Sites spanning multiple listener addresses keep each listener's TLS connection policy, and merged certificate automation policies retain exact-name precedence over wildcard policies.

## Client authentication and trust pools

### Client authentication defaults and trust pools

With a `trust_pool`, `client_auth` defaults to `require_and_verify`. Without one it defaults to `require`, which checks certificate presence alone. For custom roots use `trust_pool file /etc/caddy/client-ca.pem`, `trust_pool pki_root local` for a named CA in Caddy's PKI app, or `trust_pool storage pki/client-ca.pem` for a PEM certificate at a storage key.

### Client-certificate leaf verification in 2.10.1

The Caddyfile `client_auth` block can configure the `leaf` verifier for matching a presented client certificate against trusted leaf certificates.

### Remote client trust roots

Inside `client_auth`, `trust_pool http https://trust.example.net/client-ca.pem` fetches trust roots from an HTTP endpoint. In that provider's optional `tls` block, `ca file /etc/caddy/trust-endpoint-ca.pem` supplies the CA used to verify the HTTPS endpoint itself.

### System and combined trust pools in 2.11.3

Use `trust_pool system` to use the operating system’s trusted roots. The `combined` CA pool module merges trust roots from multiple CA pool sources, such as system and private roots.

### Client CA configuration errors (2.11.1)

TLS client-auth provisioning now fails if a configured CA certificate file is missing or malformed.

### Client authentication on specific hostnames (October release notes)

A site with its own hostname block no longer inherits `client_auth` from a covering wildcard site. Configure `client_auth` explicitly on each specific site that requires mutual TLS.

### Client authentication policy changes (November release notes)

With a configured verifier, `client_auth request` and `verify_if_given` now allow clients that present no certificate. In 2.11.9, Caddyfile adaptation rejects conflicting `client_auth` settings in site blocks whose TLS connection policies merge for the same hostname.

### SNI and Host enforcement for client authentication

TLS client authentication automatically enables `strict_sni_host`, which returns HTTP 421 when the request Host differs from the TLS server name. In a `servers` block, use `strict_sni_host on` to enable the check explicitly or `strict_sni_host insecure_off` to override the automatic setting.

## External certificate managers

### HTTP certificate managers

In a site's `tls` block, `get_certificate http http://localhost:9007/certs` fetches an externally managed certificate at handshake time and implicitly enables on-demand mode. The query includes `server_name` and comma-separated hex IDs in `signature_schemes` and `cipher_suites`, and the service must return HTTP 200 with a PEM bundle containing the certificate chain and its private key.

### HTTP certificate-manager IP metadata (2.10.0)

HTTP certificate-manager requests gained `remote_ip` metadata in 2.10.0. Version 2.10.1 corrects the assignment of the local address to `local_ip`.

## Local certificate authorities and trust installation

### Supplying local CA keys

In the global `pki` configuration, a `ca` can take `root` and `intermediate` blocks with separate `cert` and `key` paths. Both default to `format pem_file`, and Caddy generates and manages a key pair for either block you omit.

### Local CA signing chains (2.11.1)

A PKI CA can use more than one intermediate certificate in its signing chain.

### Internal issuer lifetime

Set `lifetime 24h` inside an `issuer internal` block to override the default 12-hour validity of its leaf certificates. Choose a duration shorter than the intermediate CA certificate's lifetime.

### Trust installation for explicitly configured internal issuers (October release notes)

The global `skip_install_trust` option now applies when a site explicitly configures an internal TLS issuer.

## TLS diagnostics

### TLS key logging

In a site's `tls` block, `insecure_secrets_log /path/to/keys.log` writes secrets in NSS key log format so diagnostic tools can decrypt captured TLS traffic.
