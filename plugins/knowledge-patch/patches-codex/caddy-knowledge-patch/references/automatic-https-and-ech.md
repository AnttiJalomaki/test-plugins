# Automatic HTTPS and ECH

Release-note attributions: October release notes: `2026-10-caddyserver-caddy-release-notes`.

## Certificate selection and automation

### Removed TLS automation options (2.9.0)

Remove the deprecated `rate_limit` and `burst` settings from TLS automation configuration before upgrading.

### Wildcard certificates and per-site automation

**Certificate automation controls (2.9.0).**

The global `auto_https prefer_wildcard` option favors a configured wildcard certificate over a separate certificate for a covered hostname. The experimental `force_automate` option in a site's `tls` block forces automation for that site's names.

**Wildcard certificate selection (2.10.0).**

Managed wildcard certificates now cover matching configured subdomains by default. Remove the former `auto_https prefer_wildcard` option on upgrade. To obtain an individual certificate for a covered site, set `force_automate` in its `tls` block.

### Certificate automation in JSON

A top-level JSON route's `host` matcher supplies names for certificate automation. To automate names already covered by manually loaded certificates, set `automatic_https.ignore_loaded_certificates` to `true` on the HTTP server.

### Certificate automation for names without site blocks (October release notes)

Set `tls_automate_names cert.example.com` in the global options block to manage a certificate for that name independently of HTTP site routing.

### On-demand TLS authorization modules

In the global `on_demand_tls` block, use `permission <module>` to delegate authorization of certificate names to a module implementing `caddytls.OnDemandPermission`.

### Tailscale issuer selection in 2.11.3

Implicit certificate automation policies for names under `ts.net` use Tailscale without falling back to ACME.

## Automatic redirect placement

### Redirect placement among explicit routes

On a server already listening on the HTTP port, Caddy inserts its automatic HTTPS redirects after explicit routes with host matchers and before a user-defined catch-all route.

### Automatic HTTPS redirect precedence (2.11.2)

Automatic HTTP-to-HTTPS redirects match more specific hosts first, so an exact host's redirect takes precedence over a wildcard host's redirect.

## DNS providers and ACME challenges

### Global DNS provider (2.10.0)

Use the global Caddyfile `dns` option or JSON `apps.tls.dns` to configure a shared DNS provider. ACME DNS challenges and ECH publication can reuse it.

### Selecting the global provider with `acme_dns` (2.10.1)

With a global `dns` provider configured, use `acme_dns` without arguments to select it for ACME DNS challenges.

```caddyfile
{
    dns cloudflare {env.CLOUDFLARE_API_KEY}
    acme_dns
}
```

### Global ACME DNS provider precedence (2.11.1)

An explicit provider configured with `acme_dns` takes precedence over the shared `dns` provider for ACME DNS challenges.

### Global ACME DNS resolvers (2.11.2)

The global `tls_resolvers` option supplies DNS resolvers for ACME DNS challenges across sites.

```caddyfile
{
    tls_resolvers 1.1.1.1:53
}
```

### Delegated DNS-01 challenge names

Set `dns_challenge_override_domain example-com.validation.example.net` in the site's `tls` block to the exact target of the `_acme-challenge` CNAME. Configure the DNS provider for the target zone and include any `_acme-challenge` label that already appears in the target name.

### DNS-01 propagation checks

Set `propagation_timeout -1` inside `tls` or `issuer acme` to skip checks for DNS TXT propagation. The default timeout is two minutes, and `propagation_delay` adds a wait before checking begins.

### DNS challenge validation

Version 2.10.1 validates TLS DNS challenge options during Caddyfile adaptation. Version 2.10.2 fixes a regression in the global `acme_dns` option.

### ACME placeholders in 2.11.3

Caddy expands placeholders in ACME credentials and in `dns_challenge_override_domain`, so the DNS-01 validation name can come from an environment placeholder.

### ACME challenge binding (2.11.1)

Caddyfile `default_bind` also sets the bind host for ACME challenge listeners created from the global issuer defaults.

### ACME defaults in TLS shortcuts in 2.11.3

Caddyfile `tls` shortcuts inherit the global ACME issuer settings.

## Issuance, certificate chains, and retries

### ACME challenge defaults

Caddy initially chooses at random between HTTP-01 and TLS-ALPN-01, then learns which challenge succeeds most often and gives it preference. Enabling DNS-01 disables those two challenges by default.

### Distributed ACME challenge solving in 2.11

Distributed solving can be disabled for challenges other than HTTP-01. HTTP-01 continues to use distributed solving.

### ACME profiles (2.10.0)

ACME issuance can select a profile offered by the CA. A profile can request properties such as shorter certificate lifetimes.

### Requested ACME certificate lifetime

The experimental global `cert_lifetime 30d` requests a particular validity period from the ACME CA. The CA must support the requested lifetime, and Caddy uses its system clock to calculate the order's `notAfter`.

### Preferred certificate chains

The global `preferred_chains smallest` favors the smallest chain by byte size. A `preferred_chains` block can select the first chain matching `root_common_name` or `any_common_name`, and issuer-level preferences override the global setting.

### Background certificate retries

When issuance or renewal fails, Caddy retries briefly, tries the remaining enabled challenges, and then moves on to the next configured issuer. It uses Let's Encrypt's staging endpoint during retries with that issuer and backs off exponentially after exhausting all issuers, with up to one day between attempts and retries for up to 30 days.

### Certificate acquisition during reloads

Configuration changes cancel in-flight certificate work, including ACME transactions. Batch frequent changes into fewer reloads to give background issuance time to finish.

## Renewal and certificate storage

### Certificate renewal controls (2.11.1)

Use the global `renewal_window_ratio` option to set the fraction of a managed certificate's lifetime during which renewal can begin. Each local PKI CA can set its own `renewal_window_ratio` and `maintenance_interval`.

### Storage cleaning and readiness

**TLS storage controls (2.9.0).**

Set the global `storage_clean_interval` to a negative duration, such as `-1s`, to disable periodic cleaning. The TLS app also exposes `disable_storage_check` to skip storage readiness checks.

**Storage cleaning schedule.**

With periodic cleaning enabled, Caddy cleans storage at startup and defaults to `storage_clean_interval 24h`. It skips the next scheduled cleanup if the previous scan took at least half the interval.

## ECH publication and key rotation

### Automated Encrypted ClientHello (2.10.0)

Set the global `ech` option to a public name that resolves to the server. Caddy obtains a certificate for that name and uses the configured DNS provider module to publish the `ech` parameter in the protected sites' HTTPS records. Automatic publication requires an existing DNS record for each site and skips CNAME aliases.

```caddyfile
{
    dns cloudflare {env.CLOUDFLARE_API_KEY}
    ech ech.example.net
}

example.com {
    respond "OK"
}
```

### ECH configuration in JSON

With a DNS provider configured in `apps.tls.dns`, add this field to the TLS app to enable ECH publication for the configured sites.

```json
{
  "encrypted_client_hello": {
    "configs": [
      { "public_name": "ech.example.net" }
    ]
  }
}
```

### ECH publication with wildcard DNS

If subdomains rely solely on a wildcard A or AAAA record, include the wildcard name itself in Caddy's configuration, such as `*.example.com`, so Caddy can publish an HTTPS record for it.

### ECH public-name validation

Use a nonempty ECH public name. Caddy currently accepts an empty name, which can produce a published ECH configuration that clients reject.

### Automatic ECH key rotation (2.11.1)

With ECH configured, key rotation is automatic. A request placeholder and the access log expose whether the TLS connection used ECH.

### ECH recovery after key rotation

Caddy keeps previous ECH keys usable for a transition period. A client with a stale config can retrieve the current config through a handshake authenticated by the public name's certificate, then retry with the updated config.

### ECH publication state

ECH configurations live under `ech/configs` in the configured storage, and instances using shared storage coordinate their ECH configurations. To retry DNS publication, clear only the publication data in the metadata sidecar, since deleting the entire sidecar can also reset the key-rotation schedule.

### ECH over QUIC in 2.11.3

The QUIC listener receives ECH keys, enabling ECH for HTTP/3 connections. Caddy also adds an `alpn` parameter to the HTTPS DNS records it manages.
