# Upgrades, Security, and Configuration

## Security fixes and release selection

### Channel and Presence security upgrade

Source batch: `2026-11-phoenixframework-phoenix-release-notes`.

Upgrade to Phoenix 1.8.17 for fixes to topic-wide denial of service caused by channel serialization failures and a Presence tracker crash involving presence keys. [CVE-2026-129344](https://github.com/phoenixframework/phoenix/security/advisories/GHSA-5vmc-qgf8-rw36) · [CVE-2026-128361](https://github.com/phoenixframework/phoenix/security/advisories/GHSA-pvfx-rx4x-phrr)

### Choosing a 1.7-series upgrade

Source batch: `1.7.22`.

Hex flags Phoenix 1.7.22 and 1.7.23 for known vulnerabilities. If you need to stay on the 1.7 series, prefer 1.7.24 and check the affected version ranges in the [Phoenix security advisories](https://hex.pm/packages/phoenix/advisories).

### Choosing an upgrade from Phoenix 1.8.7 or 1.8.8

Source batch: `1.8.0-2`.

Hex flags Phoenix 1.8.7 and 1.8.8 for known vulnerabilities. Among 1.8.7 through 1.8.9, prefer 1.8.9 and check the affected version ranges before deploying. [Phoenix security advisories](https://hex.pm/packages/phoenix/advisories)

### Choosing a 1.5-series upgrade

Source batch: `1.5.15`.

Hex lists Phoenix 1.5.15 as the latest 1.5 release and flags it for known vulnerabilities. Check the affected version ranges before choosing an upgrade from 1.5. [Phoenix security advisories](https://hex.pm/packages/phoenix/advisories)

### Choosing a 1.6-series upgrade

Source batch: `1.6.17`.

For an application staying on Phoenix 1.6, the latest patch release listed on Hex is 1.6.17. [Phoenix 1.6.17 on Hex](https://hex.pm/packages/phoenix/1.6.17)

### Phoenix version selection from Hex vulnerability flags

Source batch: `hex-versions`.

Hex flags Phoenix 1.8.0–1.8.6, 1.7.0–1.7.21, 1.6.0–1.6.16, 1.5.0–1.5.14, and 1.4.4–1.4.18, along with every release candidate in the status table. The status column is blank for 1.6.17 and 1.8.10–1.8.13. [Phoenix versions on Hex](https://hex.pm/packages/phoenix/versions)

## Runtime and endpoint configuration

### Minimum Erlang runtime

Source batch: `1.8.0`.

Phoenix 1.8 requires Erlang/OTP 25 or later.

### Endpoint compile-time configuration

Source batch: `1.8.0`.

Replace references to the injected endpoint `config` variable with `Application.compile_env/3` at module scope. Keep settings read this way consistent between compilation and boot.

```elixir
@endpoint_config Application.compile_env(:my_app, __MODULE__, [])
```

### Boot with Mix available in 1.8.11

Source batch: `1.8.10`.

Phoenix 1.8.11 can boot when Mix is available but the Mix application has yet to start.

## Browser security and log filtering

### Secure browser headers

Source batch: `1.8.0`.

`put_secure_browser_headers` defaults to the CSP `base-uri 'self'; frame-ancestors 'self';` when no policy is set. To embed the app on another origin, set your own `frame-ancestors` policy and account for the removal of the default `x-frame-options` and `x-download-options` headers.

### Token filtering in 1.8.7

Source batch: `1.8.0`.

Phoenix filters parameters matching `token` in logs by default, alongside `password`, starting in 1.8.7.
