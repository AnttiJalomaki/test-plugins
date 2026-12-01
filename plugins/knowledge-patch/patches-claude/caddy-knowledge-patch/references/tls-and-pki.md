# TLS and PKI

Source-batch footnotes preserve attribution; versions in the guidance identify specific behavior changes.

## Controlling certificate automation and renewal

### Removed TLS automation options[^source-1]

Remove the deprecated `rate_limit` and `burst` settings from TLS automation configuration before upgrading.

### Certificate renewal controls[^source-2]

Use the global `renewal_window_ratio` option to set the fraction of a managed certificate's lifetime during which renewal can begin. Each local PKI CA can set its own `renewal_window_ratio` and `maintenance_interval`.

### Requested ACME certificate lifetime[^source-3]

The experimental global `cert_lifetime 30d` requests a particular validity period from the ACME CA. The CA must support the requested lifetime, and Caddy uses its system clock to calculate the order's `notAfter`.

### Preferred certificate chains[^source-3]

The global `preferred_chains smallest` favors the smallest chain by byte size. A `preferred_chains` block can select the first chain matching `root_common_name` or `any_common_name`, and issuer-level preferences override the global setting.

### On-demand TLS authorization modules[^source-3]

In the global `on_demand_tls` block, use `permission <module>` to delegate authorization of certificate names to a module implementing `caddytls.OnDemandPermission`.

## Matching handshakes and choosing TLS policies

### TLS handshake policies[^source-1]

TLS handshake matching gains `sni_regexp` for matching the ClientHello server name with a regular expression. Caddyfile module configurations can express handshake matchers, TLS connection policies, and certificate-selection policies.

### Default TLS key exchange[^source-4]

The hybrid post-quantum group `x25519mlkem768` is enabled by default.

### Fallback SNI[^source-3]

The experimental global `fallback_sni origin.example.net` substitutes that name for certificate selection when the client's SNI matches none of the cached certificates. Caddy must manage a certificate for the fallback name.

### Internationalized SNI in 2.11.4[^source-5]

TLS connection policies can match internationalized domain names against the client’s SNI.

### TLS matching[^source-6]

TLS connection policies support the `not` handshake matcher. In HTTP CEL expressions, use `tls()`, `tls('complete')`, or `tls('early_data')` to match the request's TLS state, for example `@early expression tls('early_data')`.

### TLS policy precedence[^source-6]

An ECH public name with its own site block uses that site's TLS settings. Sites spanning multiple listener addresses keep each listener's TLS connection policy, and merged certificate automation policies retain exact-name precedence over wildcard policies.

## Verifying client certificates and selecting trust roots

### Client authentication defaults and trust pools[^source-3]

With a `trust_pool`, `client_auth` defaults to `require_and_verify`. Without one it defaults to `require`, which checks certificate presence alone. For custom roots use `trust_pool file /etc/caddy/client-ca.pem`, `trust_pool pki_root local` for a named CA in Caddy's PKI app, or `trust_pool storage pki/client-ca.pem` for a PEM certificate at a storage key.

### Client-certificate leaf verification in 2.10.1[^source-4]

The Caddyfile `client_auth` block can configure the `leaf` verifier for matching a presented client certificate against trusted leaf certificates.

### Remote client trust roots[^source-3]

Inside `client_auth`, `trust_pool http https://trust.example.net/client-ca.pem` fetches trust roots from an HTTP endpoint. In that provider's optional `tls` block, `ca file /etc/caddy/trust-endpoint-ca.pem` supplies the CA used to verify the HTTPS endpoint itself.

### System and combined trust pools in 2.11.3[^source-5]

Use `trust_pool system` to use the operating system’s trusted roots. The `combined` CA pool module merges trust roots from multiple CA pool sources, such as system and private roots.

### Client CA configuration errors[^source-2]

TLS client-auth provisioning now fails if a configured CA certificate file is missing or malformed.

### Client authentication on specific hostnames[^source-7]

A site with its own hostname block no longer inherits `client_auth` from a covering wildcard site. Configure `client_auth` explicitly on each specific site that requires mutual TLS.

### Client authentication policy changes[^source-6]

With a configured verifier, `client_auth request` and `verify_if_given` now allow clients that present no certificate. In 2.11.9, Caddyfile adaptation rejects conflicting `client_auth` settings in site blocks whose TLS connection policies merge for the same hostname.

### SNI and Host enforcement for client authentication[^source-3]

TLS client authentication automatically enables `strict_sni_host`, which returns HTTP 421 when the request Host differs from the TLS server name. In a `servers` block, use `strict_sni_host on` to enable the check explicitly or `strict_sni_host insecure_off` to override the automatic setting.

## Using certificate managers and local issuers

### HTTP certificate managers[^source-3]

In a site's `tls` block, `get_certificate http http://localhost:9007/certs` fetches an externally managed certificate at handshake time and implicitly enables on-demand mode. The query includes `server_name` and comma-separated hex IDs in `signature_schemes` and `cipher_suites`, and the service must return HTTP 200 with a PEM bundle containing the certificate chain and its private key.

### HTTP certificate-manager IP metadata[^source-4]

HTTP certificate-manager requests gained `remote_ip` metadata in 2.10.0. Version 2.10.1 corrects the assignment of the local address to `local_ip`.

### Supplying local CA keys[^source-3]

In the global `pki` configuration, a `ca` can take `root` and `intermediate` blocks with separate `cert` and `key` paths. Both default to `format pem_file`, and Caddy generates and manages a key pair for either block you omit.

### Local CA signing chains[^source-2]

A PKI CA can use more than one intermediate certificate in its signing chain.

### Internal issuer lifetime[^source-3]

Set `lifetime 24h` inside an `issuer internal` block to override the default 12-hour validity of its leaf certificates. Choose a duration shorter than the intermediate CA certificate's lifetime.

### Trust installation for explicitly configured internal issuers[^source-7]

The global `skip_install_trust` option now applies when a site explicitly configures an internal TLS issuer.

## Managing TLS storage and diagnostics

### TLS storage controls[^source-1]

Set the global `storage_clean_interval` to a negative duration, such as `-1s`, to disable periodic cleaning. The TLS app also exposes `disable_storage_check` to skip storage readiness checks.

### Storage cleaning schedule[^source-3]

With periodic cleaning enabled, Caddy cleans storage at startup and defaults to `storage_clean_interval 24h`. It skips the next scheduled cleanup if the previous scan took at least half the interval.

### TLS key logging[^source-3]

In a site's `tls` block, `insecure_secrets_log /path/to/keys.log` writes secrets in NSS key log format so diagnostic tools can decrypt captured TLS traffic.

---

[^source-1]: Source batch: `2.9.0`.
[^source-2]: Source batch: `2.11.1`.
[^source-3]: Source batch: `global-and-tls-options`.
[^source-4]: Source batch: `2.10.0`.
[^source-5]: Source batch: `releases`.
[^source-6]: Source batch: `2026-11-caddyserver-caddy-release-notes`.
[^source-7]: Source batch: `2026-10-caddyserver-caddy-release-notes`.
