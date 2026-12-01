# HTTP and Caddyfile

Release-note attributions: October release notes: `2026-10-caddyserver-caddy-release-notes`; November release notes: `2026-11-caddyserver-caddy-release-notes`.

## Snippet blocks and named routes

### Passing blocks to snippets

**Blocks passed to snippets (2.9.0).**

An `import` call can pass a block of Caddyfile directives to a snippet. The snippet expands them where it uses `{block}`.

```caddyfile
(with_route) {
    route {
        {block}
    }
}

:8080 {
    import with_route {
        respond "OK"
    }
}
```

**Nested snippet blocks in 2.10.2.**

Snippet imports now preserve nested directives inside blocks passed through `{block}`.

**Optional snippet blocks (2.11.1).**

A snippet's `{block}` expands to nothing when the `import` call omits its block.

### Named-route imports and invocation (October release notes)

Caddyfile `import` works inside named routes. Invoking a named route also registers any named routes it invokes in turn.

### Quoted braces in Caddyfiles (October release notes)

A quoted brace is a literal argument. For example, `respond "{"` can return an opening brace as the response body.

## Directive order and configuration validation

### Wildcard paths in directive ordering (2.10.1)

When sorting directives with path matchers that have different prefixes, Caddy compares the paths with the wildcard stripped.

### Matchers inside error routes (2.10.1)

Directives inside `handle_errors` retain their own matchers. A path matcher on an error response directive still limits which requests receive that response.

### Caddyfile evaluation order (November release notes)

`handle_errors` blocks with status codes and `vars` directives with non-path matchers follow Caddyfile order. Check overlapping status codes and repeated variable assignments on upgrade.

### Stricter configuration validation (October release notes)

2.11.6 rejects duplicate named routes, repeated `uri` settings in `forward_auth`, invalid `weighted_round_robin` weights, and non-integer `browse file_limit` values. It also rejects duplicate or ambiguous `map` inputs, malformed `map` destination placeholders, and package paths with ambiguous `@` version separators.

### Config validation in 2.11.8 (November release notes)

Combine multiple `expression` lines in a single matcher set with `&&`. TLS policy match blocks keep repeated matcher lines where supported and reject repeated `sni_regexp`. Validation also rejects unknown TLS curves or protocol names, out-of-range `ip_mask` sizes, duplicate `basic_auth` usernames after placeholder expansion, and ports written with more than 11 characters.

### Unique configuration object IDs (2.11.2)

Caddy rejects duplicate `@id` values in JSON configuration.

## Request matchers and path normalization

### URLPattern request matching (October release notes)

The `url_pattern` matcher uses the URLPattern standard and accepts named groups, wildcards, and regexp components. Named captures are available as `{http.url_pattern.<component>.<group>}`, and CEL expressions can use the `url_pattern` function.

```caddyfile
example.com {
    @product url_pattern https://example.com/products/:id
    respond @product "{http.url_pattern.pathname.id}"
}
```

### Method matcher normalization (October release notes)

Configured `method` values are normalized to uppercase, so `@reads method get` matches `GET`.

### Host and path matching (2.11.1)

Host matching is case-insensitive even for lists of more than 100 names. Path matching applies case normalization to escaped sequences as well.

### Windows paths in 2.11.4

The HTTP `path` matcher treats backslashes as path separators on Windows.

### Windows path handling (October release notes)

On Windows, `path_regexp` now treats backslashes as path separators, matching the behavior of `path`. The file server rejects Windows 8.3 short names in every path component.

### Placeholders in path matchers (November release notes)

In 2.11.9, a `path` pattern preserves placeholder spelling during lookup, so `{env.FOO}` resolves the uppercase environment key. The expanded pattern is then compared case-insensitively.

## Path rewrites and query handling

### Conditional query delimiters (2.9.0)

`{?query}` expands to the request query string with a leading `?` when the query is nonempty. Use `redir /old /new{?query} 308` to carry the query into a redirect without adding an empty delimiter.

### Rewrites of escaped paths (2.11.2)

A rewrite still applies when the request path is a percent-escaped form of the target path.

### Paths after prefix and suffix stripping (October release notes)

`handle_path` and `uri strip_prefix` or `uri strip_suffix` canonicalize the resulting path before later handlers see it. Suffix stripping honors percent-encoding.

### Literal query values in 2.11.4

When a rewrite injects a query value, placeholder text in that value stays literal after substitution.

### Query parameter renames in 2.11.3

A query rename leaves the query unchanged when the source key is absent.

### Scoped query replacements (October release notes)

A keyed query replacement applies only to values of the specified key.

## Variables and request placeholders

### Host-label placeholders (2.11.1)

`{label.N}` now returns a lowercase host label. Account for the normalized value when using a label to build paths or perform case-sensitive lookups.

### Placeholder expansion in vars_regexp (2.11.2)

`vars_regexp` expands placeholders once. Placeholder text in an expanded value stays literal during matching.

### Literal variable values in 2.11.3

The `vars` matcher treats placeholder text within a resolved variable value as literal text.

### Protocol name placeholder (October release notes)

Use `{http.request.proto_name}` when a configuration needs the spec-compliant request protocol name.

### RFC 3339 time placeholder (November release notes)

Use `{time.now.rfc3339}` for the current time formatted as RFC 3339.

### Literal and absent request placeholders (October release notes)

2.11.6 preserves unknown placeholder text in static response headers, in `request_body set` and proxy `health_body` values, and in basic authentication credentials. In 2.11.7, `{http.request.cookie.*}` for a missing cookie and `{http.request.tls.*}` on plain HTTP resolve to empty strings even in places that preserve unknown placeholders.

## Response headers

### Response matching in headers in 2.9.1

Inside `header`, a `match` block defers the operation until the response is available and applies it only when the response matches.

```caddyfile
header {
    Cache-Control "no-store"
    match {
        status 5xx
    }
}
```

### Header replacement in 2.10.1

Header replacement expands placeholders in the search pattern, allowing the text to match to be selected at request time.

### Independent response header defaults (November release notes)

Each `?Field` in a `header` block checks whether its own field is absent and respects the block's response matcher.

### Multiple Set-Cookie response fields (October release notes)

In 2.11.7, the JSON `headers` handler sends each `Set-Cookie` value in `response.set` as a separate header field.

## Request body replacement and limits

### Request-body replacement (2.10.0)

Use `set` inside `request_body` to supply a replacement body to downstream handlers. The handler updates the content length for the replacement.

```caddyfile
request_body {
    set "replacement"
}
```

### Request body limits with placeholders (October release notes)

Reading an oversized request body through a placeholder now returns HTTP 413.

### Early request body size enforcement (November release notes)

`request_body` with `max_size` returns HTTP 413 immediately when the declared `Content-Length` exceeds the limit, including on routes where nothing reads the request body.

## Basic authentication and identity

### Argon2id for basic authentication (2.11.1)

Select `argon2id` as the `basic_auth` hash algorithm when the configured accounts use Argon2id password hashes.

### Rejected authentication identities in 2.11.4

Authentication exposes separate candidate placeholders for rejected identities. Use them to log the attempted identity on failed authentication and use the authenticated user placeholders on success.

## File candidates, directory listings, and visibility

### File fallback without an existence check (2.9.0)

The `first_exist_fallback` policy makes the final `try_files` candidate unconditional. Earlier candidates still require a matching file.

```caddyfile
try_files {path} /index.html {
    policy first_exist_fallback
}
```

### Trailing slashes in file candidates (November release notes)

In 2.11.8, a `try_files` or `file` candidate ending in `/` can only match a directory. In 2.11.9, a candidate must end in `/` to match a directory, restoring PHP directory indexes at trailing-slash URLs that often returned 404 in 2.11.8.

### Invalid file paths in 2.10.1

The file server returns HTTP 400 for invalid paths.

### Content length for precompressed files (2.10.1)

The file server now sends `Content-Length` for precompressed static files, giving clients the size of the encoded response body.

### Directory listing limits (2.9.0)

The experimental `file_limit 100` inside a file server's `browse` block caps the number of entries in a directory listing. The same block accepts a default sort, such as `sort name asc`.

### Plain-text directory listing timestamps (November release notes)

In 2.11.9, set `plain_time_format "2006-01-02 15:04"` inside the file server's `browse` block to choose the Go time layout for listings requested with `Accept: text/plain`.

### File hiding and filesystem case (2.11.2)

The filesystem's case sensitivity can affect which paths the `file_server` handler hides with `hide`.

### File-server hide lists (October release notes)

Repeated `hide` subdirectives in one `file_server` block append to the hide list.

### File server visibility (November release notes)

`hide` covers directory listings and excludes hidden precompressed sidecars from serving. When neither `HOME` nor `XDG_DATA_HOME` is set and Caddy uses `./caddy` as its data directory, the file server automatically hides that directory.

### Named filesystems

Declare a named instance of an installed filesystem plugin with the global `filesystem <name> <module>` option and select it for a site with `fs <name>`. Multiple named instances can use the same module.

## Response compression

### Compression preference in 2.11.4

When the client gives the encodings equal preference, `encode` now prefers configured Zstandard and Brotli encoders over gzip.

### Zstandard checksums in 2.11.3

The Zstandard HTTP response encoder allows its frame checksum to be configured.

### Server-sent events through compression (October release notes)

`encode` flushes server-sent event response headers immediately in 2.11.6, so a client can open the stream before the first event arrives.

### Compression and cache variation (November release notes)

`encode` honors `Cache-Control: no-transform` on responses and makes encoding decisions independently of that directive on requests. Responses eligible for encoding receive `Vary: Accept-Encoding` even when sent uncompressed. To keep excluding requests that carry the directive, use a matcher.

```caddyfile
@transformable not header Cache-Control *no-transform*
encode @transformable
```
