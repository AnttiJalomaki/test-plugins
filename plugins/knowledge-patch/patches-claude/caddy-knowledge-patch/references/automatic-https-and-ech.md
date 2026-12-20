# Automatic HTTPS and ECH

## Managed names and wildcard certificates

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

### Local names and automatic root trust
Version boundary: unversioned, documented as of 2026-12-20

Caddy uses its local CA by default for names ending in `.localhost`, `.local`, `.internal`, or `.home.arpa`. In JSON, set `"install_trust": false` on a PKI CA to disable automatic installation of its root in the local trust store.

Source: <https://caddyserver.com/docs/automatic-https>

## HTTP-to-HTTPS redirects and listeners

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
