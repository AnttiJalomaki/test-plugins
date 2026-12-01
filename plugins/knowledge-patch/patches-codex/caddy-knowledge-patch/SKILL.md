---
name: caddy-knowledge-patch
description: Caddy
version: "2.11.9"
license: MIT
metadata:
  author: Nevaberry
---


# Caddy Knowledge Patch

Load this skill when upgrading Caddy, editing Caddyfile or JSON configuration,
working on extensions, or diagnosing routing, proxy, TLS, and server behavior.
Use the quick reference for common changes and the topic references for details.
Reference entries retain version-specific behavior where it changed over time.

## Reference index

| Reference | Topics |
| --- | --- |
| [Automatic HTTPS and ECH](references/automatic-https-and-ech.md) | Certificate automation, DNS providers, ACME challenges, redirects, renewal, storage, ECH publication and rotation |
| [HTTP and Caddyfile](references/http-and-caddyfile.md) | Snippets, named routes, ordering, validation, matchers, rewrites, placeholders, headers, bodies, authentication, files, compression |
| [Observability and extensions](references/observability-and-extensions.md) | Logs, metrics, tracing, CLI, build requirements, extension APIs, certificate events |
| [Reverse proxy](references/reverse-proxy.md) | Upstream headers, forward authentication, retries, health checks, TLS transport, streaming, WebSockets, FastCGI and PHP |
| [Server operations](references/server-operations.md) | Timeouts, request limits, listeners, trusted proxies, keepalive, early data, reloads, shutdown, admin API |
| [TLS and PKI](references/tls-and-pki.md) | Handshake policies, client authentication, trust pools, external certificate managers, local CAs, key logging |

## Breaking changes and deprecations

- Remove deprecated `rate_limit` and `burst` settings from TLS automation configuration.
- Managed wildcard certificates cover matching configured subdomains by default.
  Remove `auto_https prefer_wildcard` on upgrade. Set `force_automate` in a site's
  `tls` block to obtain an individual certificate for a covered site.
- Use `roll_compression` in place of deprecated `roll_gzip`; rotated logs can use Zstandard.
- The reverse proxy identifies itself through `Via`. Update checks that relied
  on its extra `Server` header.
- `reverse_proxy` sets `Host` to `{upstream_hostport}` by default for HTTPS
  upstreams. If a backend routes on the original incoming host and port, preserve them:

```caddyfile
reverse_proxy https://backend.example.net {
    header_up Host {http.request.hostport}
}
```

- `forward_auth` clears client-supplied destination headers named in `copy_headers`.
  When an authorization response omits a configured source header, the corresponding
  destination header is absent from the downstream request.
- A specific hostname site no longer inherits `client_auth` from a covering
  wildcard site. Configure it explicitly on each specific site requiring mutual TLS.
- Conflicting `client_auth` settings in site blocks whose TLS connection policies
  merge for the same hostname are rejected during adaptation in 2.11.9.
- Incoming header names with underscores or dots are dropped. Use hyphenated
  names, or list legacy fields under `servers` with `expected_underscore_headers`
  or `expected_dot_headers`.
- The default `php_fastcgi` fallback sends missing paths to PHP as `index.php`
  even when that file is absent. Review its FastCGI try policy if the site relies
  on the file server's 404 for such paths.
- In 2.11.9, a `try_files` or `file` candidate must end in `/` to match a directory.
  This restores PHP directory indexes at trailing-slash URLs that often returned
  404 in 2.11.8.
- DNS provider modules in custom builds need the libdns 1.0 beta APIs; upgrade
  the provider along with Caddy when rebuilding. Extensions using `Event` should
  reference `caddy.Event` in the core package.

## Configuration checks and evaluation order

Duplicate JSON `@id` values, duplicate named routes, repeated `uri` settings in
`forward_auth`, invalid `weighted_round_robin` weights, and non-integer
`browse file_limit` values are rejected. Duplicate or ambiguous `map` inputs,
malformed `map` destination placeholders, and package paths with ambiguous `@`
version separators are also rejected.

Combine multiple `expression` lines in one matcher set with `&&`.
TLS policy match blocks keep repeated matcher lines where supported and reject
repeated `sni_regexp`. Validation rejects unknown TLS curves or protocol names,
out-of-range `ip_mask` sizes, duplicate `basic_auth` usernames after placeholder
expansion, and ports written with more than 11 characters.

`handle_errors` blocks with status codes and `vars` directives with non-path
matchers follow Caddyfile order. Check overlapping codes and repeated assignments
on upgrade. Directives within `handle_errors` retain their own matchers.

## Timeouts and request limits

HTTP servers default to one minute for reading request headers; `read_header`
in the server's `timeouts` block sets a different deadline.
`read_body_idle` and `write_idle` default to one minute without progress and
support optional minimum transfer rates.

```caddyfile
{
    servers {
        timeouts {
            read_body_idle 2m
            write_idle 2m
        }
    }
}
```

A route's `timeouts` overrides server-wide idle timers; the innermost nested
`timeouts` wins. A negative idle timeout disables that timer. Handler-set
deadlines cap the effective timeout. The HTTP/2 read timer runs only while a
body read is in progress.

Upgrade from 2.11.6 to 2.11.7 for fixes to HTTP/2 proxy crashes and HTTP/1.1 streams
cut short after a request body, and to let HTTP/2 streams pause between writes
without hitting `write_idle`.

Request headers default to a 16 KiB limit; oversized headers receive 431.
Use `max_header_size 32KB` inside the applicable `servers` block to raise it.
`request_body` with `max_size` returns 413 immediately when the declared
`Content-Length` exceeds the limit, even if nothing reads the request body.
Reading an oversized body through a placeholder also returns 413.

## Routing, bodies, and response headers

`url_pattern` accepts URLPattern named groups, wildcards, and regexp components.
Captures use `{http.url_pattern.<component>.<group>}`; CEL expressions can use
the `url_pattern` function.

```caddyfile
example.com {
    @product url_pattern https://example.com/products/:id
    respond @product "{http.url_pattern.pathname.id}"
}
```

Use `redir /old /new{?query} 308` to carry a query into a redirect without an
empty delimiter. `request_body` accepts `set` to replace the body for downstream
handlers and updates the content length.

Inside `header`, a `match` block defers operations until the response is available
and applies them only to matching responses. Each `?Field` checks its own field's
absence and respects the block's response matcher. The JSON `headers` handler
sends each `Set-Cookie` value in `response.set` as a separate field.

`encode` honors response `Cache-Control: no-transform` independently of that
directive on requests. Eligible responses receive `Vary: Accept-Encoding` even
when uncompressed. To keep excluding requests that carry the directive:

```caddyfile
@transformable not header Cache-Control *no-transform*
encode @transformable
```

## DNS, certificate automation, and ECH

Use global `dns` or JSON `apps.tls.dns` for a shared DNS provider. With it configured,
`acme_dns` without arguments selects that provider for ACME DNS challenges; an
explicit `acme_dns` provider takes precedence. `tls_resolvers` supplies challenge
resolvers across sites.

Global `ech` takes a public name resolving to the server. Caddy obtains its
certificate and uses the DNS provider to publish the `ech` parameter in protected
sites' HTTPS records. Publication requires an existing DNS record for each site
and skips CNAME aliases. Use a nonempty public name.

ECH key rotation is automatic. Previous keys remain usable for a transition
period, and shared-storage instances coordinate configurations. To retry DNS
publication, clear only publication data in the metadata sidecar; deleting the
whole sidecar can reset the key-rotation schedule.

Use global `tls_automate_names cert.example.com` to automate a certificate
independently of HTTP site routing. Configuration changes cancel in-flight
certificate work; batch frequent changes into fewer reloads so issuance can finish.

## Client authentication and trusted proxies

With a `trust_pool`, `client_auth` defaults to `require_and_verify`; without one,
it defaults to `require`, checking certificate presence alone. With a configured
verifier, `client_auth request` and `verify_if_given` allow clients with no certificate.

TLS client authentication automatically enables `strict_sni_host`, returning 421
when the request Host differs from the TLS server name. A `servers` block accepts
`strict_sni_host on` or `strict_sni_host insecure_off` to control the check.

With trusted proxies configured, `trusted_proxies_strict` scans forwarded IPs
right to left and selects the first untrusted address. The default scans left to
right. `trusted_proxies_unix` trusts `X-Forwarded-*` headers from Unix-socket proxies.
The PROXY protocol wrapper can change the peer address before IP matching and
trusted-proxy handling; its `allow` and `fallback_policy` control accepted peers.

## Proxy health, retries, and streams

`health_upstream` sends active checks to a separate endpoint, retaining the
backend address in `{http.reverse_proxy.active.target_upstream}`. Active health
is tracked per distinct check configuration; handlers sharing a backend can use
different probes without sharing failing health state.

`lb_retry_match` can inspect upstream response status. Request-only CEL expressions
no longer retry successful responses; reference response data to enable such retries.
Dial failures to FastCGI backends or through a forward proxy follow normal dial
retry rules. An upstream dial failure leaves the request body open for the next attempt.

An upstream `Incremental: ?1` response forwards immediately, as with
`flush_interval -1`, and streams through `encode`. If `request_buffers` or
`response_buffers` prevents this, the proxy returns 501. Set `proxy_status_name edge`
to include a `Proxy-Status` header explaining the refusal.
`encode` flushes server-sent event response headers before the first event arrives.

## Logs, metrics, CLI, and server lifecycle

`log_append` can record `{http.response.body}` and the request body, including
`{http.request.body_base64}` for binary input. Its `early` option evaluates before
downstream handlers. `log_level` with a matcher sets a request's access log level.
The `set_cookie` filter handles response `Set-Cookie` fields; the `query` filter
can hash selected query parameter values.

Put `metrics` in the global options block, outside `servers`; `per_host` adds
hostname labels. With per-host metrics enabled, `observe_catchall_hosts` opts in
to individual labels for catch-all traffic. Metrics can be pushed to an
OpenTelemetry collector using OTLP.

`caddy adapt` can read configuration from standard input.
`caddy fmt --config ./Caddyfile` selects one file; multiple positional config paths
fail. `caddy list-modules --json` exposes the module inventory. `caddy run` sets
Go's `GOMEMLIMIT` automatically.

`SIGUSR1` rereads the configuration file specified on the command line at startup.
Changing the running configuration through the admin API disables signal-based
reloads. Invalid configuration sent to `POST /load` returns 400 with one valid
JSON body including warnings. Graceful shutdown waits for HTTP servers from
previous configurations, allowing their long-lived responses to drain.
