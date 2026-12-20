# HTTP and Caddyfile

## Snippets and named routes

### Blocks passed to Caddyfile snippets
Version boundary: Added in 2.9.0

A snippet can use `{block}` to insert directives supplied in a block on its `import` call.

```caddyfile
(route_handler) {
    route {
        {block}
    }
}

example.com {
    import route_handler {
        respond "OK"
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Nested blocks in snippet imports
Version boundary: Changed in 2.10.2

An imported snippet's `{block}` can now expand caller-supplied directives with nested blocks.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.2>

### Optional blocks on snippet imports
Version boundary: Changed in 2.11.1

An imported snippet containing `{block}` can be called without a block. The placeholder then expands to nothing.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Imports inside named routes
Version boundary: Changed in 2.11.6

The Caddyfile now expands `import` inside named route definitions. Named routes invoked by other named routes are also registered transitively.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Quoted braces in Caddyfiles
Version boundary: Changed in 2.11.6

Quoted braces are literal arguments. For example, `respond "}"` passes the closing brace as the response body.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

## Route ordering and configuration validation

### Wildcard paths in route ordering
Version boundary: Changed in 2.10.1

When sorting routes whose path matcher prefixes differ, Caddy compares the paths with their wildcards stripped.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Matchers inside error routes
Version boundary: Changed in 2.10.1

A Caddyfile error handler preserves matchers on the directives inside it, so those directives still run only when their own matchers match.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Stricter configuration validation
Version boundary: Changed in 2.11.6

Caddy rejects duplicate named routes or `forward_auth` `uri` subdirectives, invalid `weighted_round_robin` weights, and non-integer `browse` `file_limit` values. It also rejects duplicate or ambiguous `map` inputs, malformed `map` destination placeholders, and module paths with ambiguous `@` version separators.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Stricter configuration validation
Version boundary: Changed in 2.11.8

Caddy rejects unknown TLS `curves`, `protocol_min` and `protocol_max` names, out-of-range `ip_mask` sizes, `basic_auth` usernames that collide after placeholder expansion, and ports longer than 11 characters. A matcher set accepts one `expression` line. Combine multiple conditions with `&&`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Caddyfile evaluation order
Version boundary: Changed in 2.11.8

`handle_errors` blocks with status codes and `vars` with non-path matchers follow Caddyfile order. Once a route in a group matches, Caddy skips the matchers on the group's remaining routes.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## Request matchers and host validation

### IP matchers and early data
Version boundary: Changed in 2.9.0

IP matchers reject TLS 0-RTT early data. When Caddy proxies a request received as early data, it sets the `Early-Data` header.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Empty Host check
Version boundary: Changed in 2.11.2

Caddy applies its empty `Host` check only to HTTP/1.1 requests.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Placeholder expansion in `vars_regexp`
Version boundary: Changed in 2.11.2

`vars_regexp` expands placeholders once.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### URLPattern request matching
Version boundary: Added in 2.11.6

The `url_pattern` matcher uses WHATWG URLPattern syntax, including named groups, wildcards, and regular expression components. A match exposes groups as `{http.url_pattern.<component>.<group>}`, so a handler can read the `slug` group of a matched pathname with `respond "{http.url_pattern.pathname.slug}"`. CEL expressions can also use the `url_pattern` function.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Method matcher normalization
Version boundary: Changed in 2.11.6

Caddy uppercases configured method names, so `method get` matches `GET` requests.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### TLS state in CEL request matchers
Version boundary: Added in 2.11.8

CEL request matchers can call `tls()`, `tls('complete')`, or `tls('early_data')`. For example, `@early expression tls('early_data')` defines a named matcher for TLS early data.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Request host validation
Version boundary: Changed in 2.11.8

Requests with invalid or dots-only hostnames receive HTTP 400 before routing on every HTTP protocol.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Placeholders in path matchers
Version boundary: Changed in 2.11.9

`path` preserves a placeholder's name when looking it up, so `{env.FOO}` resolves as written. Caddy then compares its expanded value against the request path case-insensitively.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.9>

## Rewrites and placeholders

### Conditional query placeholder
Version boundary: Added in 2.9.0

`{?query}` includes the leading `?` only when the query string is present. For example, `redir /new{?query}` carries the original query to the new path.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Rewriting escaped paths
Version boundary: Changed in 2.11.2

The `rewrite` handler now applies the rewrite when the current URI path is an escaped form of the target path.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Placeholder expansion in query rewrites
Version boundary: Changed in 2.11.4

When `rewrite` injects a query value, any placeholder text in that value stays literal after the initial expansion.

Source: <https://github.com/caddyserver/caddy/releases>

### Paths after prefix and suffix stripping
Version boundary: Changed in 2.11.6

`handle_path` and the `strip_prefix` and `strip_suffix` operations of `uri` now canonicalize the resulting path before subsequent handlers use it.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Absent cookie and TLS placeholders
Version boundary: Changed in 2.11.7

A missing `{http.request.cookie.*}` value and `{http.request.tls.*}` on plain HTTP resolve to empty strings again, including in response headers that preserve unknown placeholders.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.7>

### RFC 3339 time placeholder
Version boundary: Added in 2.11.8

`{time.now.rfc3339}` expands to the current time in RFC 3339 format.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## Response headers

### Response matching in header rules
Version boundary: Added in 2.9.1

The `header` directive can use a `match` block to apply changes conditionally based on the response.

```caddyfile
header {
    match {
        status 404
    }
    Cache-Control "no-store"
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.1>

### Placeholders in header replacement patterns
Version boundary: Changed in 2.10.1

Header replacements now expand placeholders in the search pattern.

Source: <https://github.com/caddyserver/caddy/releases>

### Multiple Set-Cookie response fields
Version boundary: Changed in 2.11.7

In the JSON headers handler, multiple `Set-Cookie` values in `set` are sent as separate response header fields.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.7>

### Independent response header defaults
Version boundary: Changed in 2.11.8

Each `?Field` default in a `header` block checks whether its own field is absent and observes the block's `match` condition.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## Request bodies

### Request-body replacement
Version boundary: Added in 2.10.0

Use `set` in a `request_body` block to replace the body before passing the request upstream. Caddy updates the request's content length to match the replacement.

```caddyfile
request_body {
    set "replacement body"
}
reverse_proxy 127.0.0.1:8080
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Request body limits through placeholders
Version boundary: Changed in 2.11.6

Caddy returns HTTP 413 when evaluating a request-body placeholder encounters a body that exceeds the configured limit.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Early request body size enforcement
Version boundary: Changed in 2.11.8

`request_body` with `max_size` returns HTTP 413 as soon as the declared `Content-Length` exceeds the limit, even if no handler would read the body.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## Static files and directory listings

### Directory listing limit
Version boundary: Added in 2.9.0

The experimental `file_limit` option limits the entries read for a directory listing. Set it inside the `browse` block, for example `file_limit 1000`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Invalid file paths return HTTP 400
Version boundary: Changed in 2.10.1

The file server returns HTTP 400 for invalid path errors, which it maps to `fs.ErrInvalid`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Content length for precompressed files
Version boundary: Changed in 2.10.1

The file server sends a `Content-Length` header when serving a precompressed static file.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Case sensitivity of file hiding
Version boundary: unversioned, documented as of 2026-02-23

Filesystem case sensitivity may affect which paths the `file_server` handler's `hide` option hides.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### File server visibility
Version boundary: Changed in 2.11.8

`file_server` hides Caddy's data directory even when it falls back to relative `./caddy`. The `hide` rules also apply to `browse` entries and precompressed sidecar files.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### File server pass-through below a regular file
Version boundary: Changed in 2.11.8

A path below a regular file now counts as not found, so `file_server` returns HTTP 404 or passes the request to the next handler when `pass_thru` is set.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Plain-text directory listing timestamps
Version boundary: Added in 2.11.9

`plain_time_format` sets the timestamp layout for `file_server` browse listings requested with `Accept: text/plain`.

```caddyfile
file_server {
    browse {
        plain_time_format "2006-01-02 15:04:05"
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.9>

## File candidates and PHP routing

### File fallback without checking the last candidate
Version boundary: Added in 2.9.0

The `first_exist_fallback` policy in `try_files` selects the first existing candidate and uses the last candidate without checking for its existence if the previous candidates are absent.

```caddyfile
try_files {path} /index.php {
    policy first_exist_fallback
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### PHP front-controller fallback
Version boundary: Changed in 2.11.8

With the default `php_fastcgi` fallback, Caddy sends requests for missing paths to PHP as `index.php` even when that file is absent. `PATH_INFO` and `DOCUMENT_URI` use the normalized path, and `REQUEST_URI` retains the original request URI. FastCGI derives `SCRIPT_FILENAME` from the same normalized path used by path matchers.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Trailing slashes in file candidates
Version boundary: Changed in 2.11.8

A `try_files` or `file` candidate ending in `/` can match only a directory.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Directory matches and PHP indexes
Version boundary: Changed in 2.11.9

A `try_files` pattern must end in `/` to match a directory. This restores PHP directory index handling for trailing-slash requests that matched the directory itself in 2.11.8.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.9>

## Response encoding and compression

### Zstandard response checksums
Version boundary: Added in 2.11.3

The HTTP `zstd` encoder can be configured to include or omit frame checksums.

Source: <https://github.com/caddyserver/caddy/releases>

### Compression negotiation preference
Version boundary: Changed in 2.11.4

`encode` prefers `zstd` and `br` over `gzip` during content negotiation.

Source: <https://github.com/caddyserver/caddy/releases>

### Server-sent events through encoding
Version boundary: Changed in 2.11.6

Server-sent events now stream immediately through `encode`, which flushes the response headers immediately.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Compression and cache variation
Version boundary: Changed in 2.11.8

`encode` honors `Cache-Control: no-transform` on responses and ignores it on requests. Responses eligible for encoding get `Vary: Accept-Encoding` even if sent uncompressed. Encoding negotiation reads all `Accept-Encoding` and `Cache-Control` field lines. Conditional requests can receive a 304 from matching entity-tag lists or weak tags in `If-None-Match`.

To keep honoring the request directive, use this matcher with `encode`.

```caddyfile
@transformable not header Cache-Control *no-transform*
encode @transformable
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## HTTP authentication

### Argon2id password hashes
Version boundary: Added in 2.11.1

`basic_auth` can verify Argon2id password hashes. This example reads Alice's encoded hash from the environment.

```caddyfile
basic_auth argon2id {
    alice {$ALICE_PASSWORD_HASH}
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Rejected authentication identities
Version boundary: Added in 2.11.4

Authentication exposes rejected identities through dedicated candidate placeholders. The ordinary authenticated-user placeholders are for accepted identities.

Source: <https://github.com/caddyserver/caddy/releases>
