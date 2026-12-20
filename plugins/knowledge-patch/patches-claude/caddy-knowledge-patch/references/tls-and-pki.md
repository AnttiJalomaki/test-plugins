# TLS and PKI

## ACME DNS providers and resolvers

### Global DNS provider
Version boundary: Added in 2.10.0

Configure a shared DNS provider with the global `dns` Caddyfile option or the `dns` field in the JSON `tls` app. ACME DNS challenges and ECH publication can use this provider.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### ACME challenges using the global DNS provider
Version boundary: Changed in 2.10.1

With `dns` configured in the global options block, add `acme_dns` on its own line in the same block to use that provider for ACME DNS challenges.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### ACME DNS provider precedence
Version boundary: Changed in 2.11.1

An explicit provider in the global `acme_dns` option takes precedence over the shared `dns` provider for ACME DNS challenges.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Global ACME DNS challenge resolvers
Version boundary: Added in 2.11.2

Set `tls_resolvers` in the global options block to choose DNS resolvers for ACME DNS challenges across sites.

```caddyfile
{
    tls_resolvers 1.1.1.1
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Placeholders in the DNS challenge override domain
Version boundary: Changed in 2.11.3

Caddy expands placeholders in `dns_challenge_override_domain` before using it as the challenge target.

Source: <https://github.com/caddyserver/caddy/releases>

### Delegating an ACME DNS challenge
Version boundary: unversioned, documented as of 2026-12-20

To delegate the example's DNS challenge, point the CNAME at `_acme-challenge.example.com` to `_acme-challenge.example.net`, where the configured DNS provider can create the TXT record. Set `dns_challenge_override_domain` to the complete CNAME target because Caddy uses the name as written.

```caddyfile
example.com {
    tls {
        dns cloudflare {env.CLOUDFLARE_API_TOKEN}
        dns_challenge_override_domain _acme-challenge.example.net
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/directives/tls#syntax>

## ACME issuance and certificate renewal

### TLS automation rate-limit fields
Version boundary: Removed in 2.9.0

The deprecated `rate_limit` and `burst` configuration fields have been removed from TLS automation.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### ACME certificate profiles
Version boundary: Added in 2.10.0

Caddy can select an ACME profile to request issuer-defined certificate properties, such as a shorter lifetime. ACME profiles are an experimental draft feature.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Certificate renewal settings
Version boundary: Added in 2.11.1

The global Caddyfile option `renewal_window_ratio` sets the fraction of a certificate's lifetime during which it can renew. Each internal PKI CA can also set its own `maintenance_interval` and `renewal_window_ratio`.

```caddyfile
{
    renewal_window_ratio 0.3
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### ACME settings inherited by TLS shortcuts
Version boundary: Changed in 2.11.3

Caddyfile `tls` shortcuts that configure an ACME issuer inherit the global ACME issuer settings.

Source: <https://github.com/caddyserver/caddy/releases>

### ACME challenge selection
Version boundary: unversioned, documented as of 2026-12-20

When multiple challenges are enabled, Caddy initially chooses one at random, then learns which succeeds most often and prefers it while retaining fallback. HTTP-01 and TLS-ALPN-01 are enabled by default, and enabling DNS-01 disables the other challenges by default.

Source: <https://caddyserver.com/docs/automatic-https>

### Background certificate retries
Version boundary: unversioned, documented as of 2026-12-20

After one brief retry, Caddy tries the remaining enabled challenges and then the remaining configured issuers before backing off exponentially for up to 30 days, with at most one day between attempts. Retries with Let's Encrypt use its staging environment.

Source: <https://caddyserver.com/docs/automatic-https>

### Certificate issuance during configuration reloads
Version boundary: unversioned, documented as of 2026-12-20

Config changes abort in-flight tasks, including ACME transactions. Consider batching changes to give Caddy time to finish obtaining certificates in the background.

Source: <https://caddyserver.com/docs/automatic-https>

### Built-in ACME rate limit
Version boundary: unversioned, documented as of 2026-12-20

Caddy limits ACME to 10 attempts per account per 10 seconds, in addition to operator-configured and CA limits.

Source: <https://caddyserver.com/docs/automatic-https>

### Requested ACME certificate lifetime
Version boundary: unversioned, documented as of 2026-12-20

The experimental global option `cert_lifetime 30d` requests a validity period through the ACME order's `notAfter` field, so the server clock must be reasonably synchronized. Support varies by CA, and the default `0` leaves the lifetime to the CA.

Source: <https://caddyserver.com/docs/caddyfile/options#cert-lifetime>

### Preferred certificate chains
Version boundary: unversioned, documented as of 2026-12-20

When the CA offers multiple chains, `preferred_chains smallest` prefers the fewest bytes, and `root_common_name` or `any_common_name` selects the first chain with a matching root or issuer, respectively. An issuer's own `preferred_chains` overrides the global setting.

```caddyfile
{
    preferred_chains {
        root_common_name "ISRG Root X2"
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#preferred-chains>

## Internal CA chains and trust

### Internal CA signing chains
Version boundary: Added in 2.11.1

A Caddy PKI signing chain can include multiple intermediate certificates.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Trust installation for explicit internal issuers
Version boundary: Changed in 2.11.6

The global `skip_install_trust` option now also applies when a site explicitly configures `tls internal`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

## External certificate managers

### HTTP certificate-manager IP metadata
Version boundary: Changed in 2.10.1

Requests to the HTTP certificate manager report the local address as `local_ip`, replacing the `remote_ip` field introduced in 2.10.0.

Source: <https://github.com/caddyserver/caddy/releases>

### Certificates fetched during the TLS handshake
Version boundary: unversioned, documented as of 2026-12-20

`get_certificate http` enables on-demand fetching from an external certificate manager. Caddy passes the handshake's SNI as `server_name` and requires an HTTP 200 response with the full PEM certificate chain, including intermediates, and the private key.

```caddyfile
https:// {
    tls {
        get_certificate http http://localhost:9007/certs
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/directives/tls#http-1>

## TLS handshake policies

### Default TLS key exchange
Version boundary: Changed in 2.10.0

The default TLS key exchange groups now include the standardized hybrid group `x25519mlkem768`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Internationalized names in TLS policies
Version boundary: Changed in 2.11.4

TLS connection policies can match SNI for internationalized domain names.

Source: <https://github.com/caddyserver/caddy/releases>

### Negated TLS handshake matching
Version boundary: Added in 2.11.8

Use `not` inside a TLS connection policy's `match` block to negate a handshake match.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Repeated TLS policy matchers
Version boundary: Changed in 2.11.8

Caddy now applies repeated matcher lines in a TLS policy `match` block. Repeating `sni_regexp` in the same block is a configuration error.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### TLS policies across listeners and hostnames
Version boundary: Changed in 2.11.8

A site's policy stays separate on each listener address, including its client authentication settings. An ECH public name with its own site block keeps its TLS settings, and merged certificate automation policies retain the more specific domain's precedence over a wildcard.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Fallback SNI
Version boundary: unversioned, documented as of 2026-12-20

The experimental global option `fallback_sni example.com` substitutes that name when the client's SNI matches no cached certificate. Caddy must manage a certificate for the fallback name.

Source: <https://caddyserver.com/docs/caddyfile/options#fallback-sni>

## Client authentication and trust pools

### Client certificate leaf verification in the Caddyfile
Version boundary: Added in 2.10.1

The Caddyfile's `client_auth` block can configure a verifier for the leaf client certificate.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Client-authentication CA file validation
Version boundary: Changed in 2.11.1

Client TLS authentication now fails to provision if its configured CA certificate file is missing or malformed.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### System and combined CA pools
Version boundary: Added in 2.11.3

Use the `system` CA pool module for the platform trust store. The `combined` module lets a TLS configuration draw trusted CAs from multiple pools.

Source: <https://github.com/caddyserver/caddy/releases>

### Client authentication on specific hostnames
Version boundary: Changed in 2.11.6

A wildcard site's `client_auth` now leaves more specific hostnames with their own site blocks unaffected. If a specific site relied on the wildcard's mTLS requirement, configure `client_auth` on that site explicitly.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Optional client certificates with verifiers
Version boundary: Changed in 2.11.8

With a client certificate verifier configured, `client_auth` modes `request` and `verify_if_given` now allow clients to omit their certificate.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Conflicting client authentication policies
Version boundary: Changed in 2.11.9

The Caddyfile adapter rejects conflicting `client_auth` settings when site blocks share a TLS connection policy for the same hostname.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.9>

### Host and SNI matching with client authentication
Version boundary: unversioned, documented as of 2026-12-20

Caddy automatically enables `strict_sni_host` when TLS client authentication is configured. A request whose `Host` differs from the name in the TLS ClientHello receives HTTP 421.

Source: <https://caddyserver.com/docs/caddyfile/options#strict-sni-host>

### Default client certificate verification mode
Version boundary: unversioned, documented as of 2026-12-20

A `client_auth` block with a `trust_pool` defaults to `require_and_verify`. Without a trust pool, it defaults to `require`, which checks only that a client certificate is present.

Source: <https://caddyserver.com/docs/caddyfile/directives/tls#syntax>

### Client trust roots from HTTP endpoints
Version boundary: unversioned, documented as of 2026-12-20

The `trust_pool http` provider fetches trusted certificates from one or more endpoints. Its optional `tls` block controls connections to those endpoints, and `ca` configures the trust provider for those connections.

```caddyfile
example.com {
    tls {
        client_auth {
            trust_pool http https://pki.example.net/client-ca.pem {
                tls {
                    ca file /etc/caddy/pki-service-ca.pem
                }
            }
        }
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/directives/tls#http>
