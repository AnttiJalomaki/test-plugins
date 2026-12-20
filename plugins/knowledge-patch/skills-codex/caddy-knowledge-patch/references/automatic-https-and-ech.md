# Automatic HTTPS and ECH

## Certificate automation and wildcard selection

### Wildcard certificate preference
Version boundary: Added in 2.9.0

Set `auto_https prefer_wildcard` in the global options block to prefer a configured wildcard certificate for a covered hostname.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Wildcard certificate selection
Version boundary: Changed in 2.10.0

Caddy now uses configured wildcard certificates for covered subdomains by default. To obtain an individual certificate, set `force_automate` in the site's `tls` block. The experimental `auto_https prefer_wildcard` option was removed.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Certificate management without a site block
Version boundary: Added in 2.11.6

Use the global `tls_automate_names` option to manage certificates for names without site blocks.

```caddyfile
{
    tls_automate_names cert.example.com
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Certificate automation in JSON
Version boundary: unversioned, documented as of 2026-12-20

Top-level HTTP route `host` matchers and the `apps.tls.certificates.automate` loader can supply names for automatic HTTPS. Set `automatic_https.ignore_loaded_certificates` to `true` on an HTTP server to keep names eligible for automation when their certificates were loaded manually.

Source: <https://caddyserver.com/docs/automatic-https>

### Tailscale certificate retrieval
Version boundary: unversioned, documented as of 2026-12-20

Caddy leaves certificate management for `.ts.net` names to Tailscale and attempts to fetch the certificate from the local Tailscale instance during the TLS handshake. Tailscale HTTPS must be enabled, and Caddy must run as root or have permission from `tailscaled` to fetch certificates.

Source: <https://caddyserver.com/docs/automatic-https>

## HTTP-to-HTTPS redirects

### Automatic HTTPS redirect priority
Version boundary: Changed in 2.11.2

Caddy orders automatic HTTP-to-HTTPS redirects by host specificity. When redirect routes overlap, the more specific host takes precedence.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Redirect placement among explicit HTTP routes
Version boundary: unversioned, documented as of 2026-12-20

On a server already listening on the HTTP port, Caddy inserts automatic HTTPS redirects after routes with a host matcher and before a user-defined catch-all route.

Source: <https://caddyserver.com/docs/automatic-https>

### Server options on automatic HTTP listeners
Version boundary: unversioned, documented as of 2026-12-20

The Caddyfile adapter applies `servers` options only to listeners produced by site blocks. To apply settings to the HTTP listener used by Automatic HTTPS, declare an HTTP site so the listener exists during adaptation.

```caddyfile
{
    servers :80 {
        name http
    }
}

example.com {
    respond "OK"
}

http:// {
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#server-options>

### Redirecting plaintext on a TLS port
Version boundary: unversioned, documented as of 2026-12-20

Use the `http_redirect` listener wrapper to redirect plaintext HTTP requests that arrive on a TLS port. It must precede the `tls` wrapper.

```caddyfile
{
    servers {
        listener_wrappers {
            http_redirect
            tls
        }
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#http-redirect>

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

## ACME issuer settings, challenges, and retries

### TLS automation rate-limit fields
Version boundary: Removed in 2.9.0

The deprecated `rate_limit` and `burst` configuration fields have been removed from TLS automation.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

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

## Encrypted ClientHello

### Automated Encrypted ClientHello
Version boundary: Added in 2.10.0

Set the global `ech` option to a public name that should point to your server, so Caddy can obtain a certificate for it. Automatic publication requires a DNS provider module built into Caddy and configured to publish HTTPS records for the protected sites. A protected name must already have a record in its zone, and Caddy skips automatic publication for names with a CNAME.

```caddyfile
{
    dns cloudflare {env.CLOUDFLARE_API_KEY}
    ech ech.example.net
}

example.com {
    respond "OK"
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### ECH key rotation and status
Version boundary: Changed in 2.11.1

Caddy rotates Encrypted ClientHello keys automatically. It also exposes ECH status in logs and through a request placeholder.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### ECH retry configurations
Version boundary: Changed in 2.11.8

When Caddy rejects an ECH offer, it sends retry configurations so clients with stale configurations can recover.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### ECH public name in JSON
Version boundary: unversioned, documented as of 2026-12-20

In a JSON `tls` app with a DNS provider configured, set the ECH public name in `encrypted_client_hello.configs`. ECH requires a public name of at least one byte, and Caddy currently accepts an empty name.

```json
{
  "encrypted_client_hello": {
    "configs": [{"public_name": "ech.example.com"}]
  }
}
```

Source: <https://caddyserver.com/docs/automatic-https>

### ECH publication for wildcard DNS
Version boundary: unversioned, documented as of 2026-12-20

If protected sites use only a wildcard DNS record, the wildcard name must also appear in Caddy's config for automatic ECH publication.

Source: <https://caddyserver.com/docs/automatic-https>

### Resetting ECH publication state
Version boundary: unversioned, documented as of 2026-12-20

To reset DNS publication state, you can clear the publication data in the ECH metadata sidecar stored under `ech/configs`. Deleting the sidecar also resets publication state and may reset when Caddy rotates the key.

Source: <https://caddyserver.com/docs/automatic-https>
