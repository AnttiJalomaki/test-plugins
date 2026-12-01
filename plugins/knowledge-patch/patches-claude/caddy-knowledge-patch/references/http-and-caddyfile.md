# HTTP and Caddyfile

Source-batch footnotes preserve attribution; versions in the guidance identify specific behavior changes.

## Passing blocks and invoking named routes

### Passing blocks to snippets[^source-1][^source-2][^source-3]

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

In 2.10.2, snippet imports preserve nested directives inside blocks passed through `{block}`. In 2.11.1, a snippet's `{block}` expands to nothing when the `import` call omits its block.

### Named-route imports and invocation[^source-4]

Caddyfile `import` works inside named routes. Invoking a named route also registers any named routes it invokes in turn.

### Quoted braces in Caddyfiles[^source-4]

A quoted brace is a literal argument. For example, `respond "{"` can return an opening brace as the response body.

## Matching requests and ordering handlers

### Wildcard paths in directive ordering[^source-5]

When sorting directives with path matchers that have different prefixes, Caddy compares the paths with the wildcard stripped.

### Matchers inside error routes[^source-5]

Directives inside `handle_errors` retain their own matchers. A path matcher on an error response directive still limits which requests receive that response.

### Host and path matching[^source-3]

Host matching is case-insensitive even for lists of more than 100 names. Path matching applies case normalization to escaped sequences as well.

### Method matcher normalization[^source-4]

Configured `method` values are normalized to uppercase, so `@reads method get` matches `GET`.

### URLPattern request matching[^source-4]

The `url_pattern` matcher uses the URLPattern standard and accepts named groups, wildcards, and regexp components. Named captures are available as `{http.url_pattern.<component>.<group>}`, and CEL expressions can use the `url_pattern` function.

```caddyfile
example.com {
    @product url_pattern https://example.com/products/:id
    respond @product "{http.url_pattern.pathname.id}"
}
```

### Placeholders in path matchers[^source-6]

In 2.11.9, a `path` pattern preserves placeholder spelling during lookup, so `{env.FOO}` resolves the uppercase environment key. The expanded pattern is then compared case-insensitively.

### Caddyfile evaluation order[^source-6]

`handle_errors` blocks with status codes and `vars` directives with non-path matchers follow Caddyfile order. Check overlapping status codes and repeated variable assignments on upgrade.

### Windows paths in 2.11.4[^source-7]

The HTTP `path` matcher treats backslashes as path separators on Windows.

### Windows path handling[^source-4]

On Windows, `path_regexp` now treats backslashes as path separators, matching the behavior of `path`. The file server rejects Windows 8.3 short names in every path component.

## Rewriting paths, queries, and placeholder values

### Conditional query delimiters[^source-1]

`{?query}` expands to the request query string with a leading `?` when the query is nonempty. Use `redir /old /new{?query} 308` to carry the query into a redirect without adding an empty delimiter.

### Host-label placeholders[^source-3]

`{label.N}` now returns a lowercase host label. Account for the normalized value when using a label to build paths or perform case-sensitive lookups.

### Placeholder expansion in vars_regexp[^source-8]

`vars_regexp` expands placeholders once. Placeholder text in an expanded value stays literal during matching.

### Literal variable values in 2.11.3[^source-7]

The `vars` matcher treats placeholder text within a resolved variable value as literal text.

### Literal query values in 2.11.4[^source-7]

When a rewrite injects a query value, placeholder text in that value stays literal after substitution.

### Query parameter renames in 2.11.3[^source-7]

A query rename leaves the query unchanged when the source key is absent.

### Rewrites of escaped paths[^source-8]

A rewrite still applies when the request path is a percent-escaped form of the target path.

### Paths after prefix and suffix stripping[^source-4]

`handle_path` and `uri strip_prefix` or `uri strip_suffix` canonicalize the resulting path before later handlers see it. Suffix stripping honors percent-encoding.

### Scoped query replacements[^source-4]

A keyed query replacement applies only to values of the specified key.

### Literal and absent request placeholders[^source-4]

2.11.6 preserves unknown placeholder text in static response headers, in `request_body set` and proxy `health_body` values, and in basic authentication credentials. In 2.11.7, `{http.request.cookie.*}` for a missing cookie and `{http.request.tls.*}` on plain HTTP resolve to empty strings even in places that preserve unknown placeholders.

### Protocol name placeholder[^source-4]

Use `{http.request.proto_name}` when a configuration needs the spec-compliant request protocol name.

### RFC 3339 time placeholder[^source-6]

Use `{time.now.rfc3339}` for the current time formatted as RFC 3339.

## Setting response headers and handling request bodies

### Response matching in headers in 2.9.1[^source-1]

Inside `header`, a `match` block defers the operation until the response is available and applies it only when the response matches.

```caddyfile
header {
    Cache-Control "no-store"
    match {
        status 5xx
    }
}
```

### Header replacement in 2.10.1[^source-2]

Header replacement expands placeholders in the search pattern, allowing the text to match to be selected at request time.

### Independent response header defaults[^source-6]

Each `?Field` in a `header` block checks whether its own field is absent and respects the block's response matcher.

### Multiple Set-Cookie response fields[^source-4]

In 2.11.7, the JSON `headers` handler sends each `Set-Cookie` value in `response.set` as a separate header field.

### Request-body replacement[^source-2]

Use `set` inside `request_body` to supply a replacement body to downstream handlers. The handler updates the content length for the replacement.

```caddyfile
request_body {
    set "replacement"
}
```

### Request body limits with placeholders[^source-4]

Reading an oversized request body through a placeholder now returns HTTP 413.

### Early request body size enforcement[^source-6]

`request_body` with `max_size` returns HTTP 413 immediately when the declared `Content-Length` exceeds the limit, including on routes where nothing reads the request body.

## Selecting files, listing directories, and hiding paths

### File fallback without an existence check[^source-1]

The `first_exist_fallback` policy makes the final `try_files` candidate unconditional. Earlier candidates still require a matching file.

```caddyfile
try_files {path} /index.html {
    policy first_exist_fallback
}
```

### Trailing slashes in file candidates[^source-6]

In 2.11.8, a `try_files` or `file` candidate ending in `/` can only match a directory. In 2.11.9, a candidate must end in `/` to match a directory, restoring PHP directory indexes at trailing-slash URLs that often returned 404 in 2.11.8.

### Invalid file paths in 2.10.1[^source-2]

The file server returns HTTP 400 for invalid paths.

### Directory listing limits[^source-1]

The experimental `file_limit 100` inside a file server's `browse` block caps the number of entries in a directory listing. The same block accepts a default sort, such as `sort name asc`.

### Plain-text directory listing timestamps[^source-6]

In 2.11.9, set `plain_time_format "2006-01-02 15:04"` inside the file server's `browse` block to choose the Go time layout for listings requested with `Accept: text/plain`.

### Content length for precompressed files[^source-5]

The file server now sends `Content-Length` for precompressed static files, giving clients the size of the encoded response body.

### File hiding and filesystem case[^source-8]

The filesystem's case sensitivity can affect which paths the `file_server` handler hides with `hide`.

### File-server hide lists[^source-4]

Repeated `hide` subdirectives in one `file_server` block append to the hide list.

### File server visibility[^source-6]

`hide` covers directory listings and excludes hidden precompressed sidecars from serving. When neither `HOME` nor `XDG_DATA_HOME` is set and Caddy uses `./caddy` as its data directory, the file server automatically hides that directory.

### Named filesystems[^source-9]

Declare a named instance of an installed filesystem plugin with the global `filesystem <name> <module>` option and select it for a site with `fs <name>`. Multiple named instances can use the same module.

## Compressing responses

### Compression preference in 2.11.4[^source-7]

When the client gives the encodings equal preference, `encode` now prefers configured Zstandard and Brotli encoders over gzip.

### Zstandard checksums in 2.11.3[^source-7]

The Zstandard HTTP response encoder allows its frame checksum to be configured.

### Server-sent events through compression[^source-4]

`encode` flushes server-sent event response headers immediately in 2.11.6, so a client can open the stream before the first event arrives.

### Compression and cache variation[^source-6]

`encode` honors `Cache-Control: no-transform` on responses and makes encoding decisions independently of that directive on requests. Responses eligible for encoding receive `Vary: Accept-Encoding` even when sent uncompressed. To keep excluding requests that carry the directive, use a matcher.

```caddyfile
@transformable not header Cache-Control *no-transform*
encode @transformable
```

## Authenticating requests

### Argon2id for basic authentication[^source-3]

Select `argon2id` as the `basic_auth` hash algorithm when the configured accounts use Argon2id password hashes.

### Rejected authentication identities in 2.11.4[^source-7]

Authentication exposes separate candidate placeholders for rejected identities. Use them to log the attempted identity on failed authentication and use the authenticated user placeholders on success.

## Validating configuration

### Unique configuration object IDs[^source-8]

Caddy rejects duplicate `@id` values in JSON configuration.

### Stricter configuration validation[^source-4]

2.11.6 rejects duplicate named routes, repeated `uri` settings in `forward_auth`, invalid `weighted_round_robin` weights, and non-integer `browse file_limit` values. It also rejects duplicate or ambiguous `map` inputs, malformed `map` destination placeholders, and package paths with ambiguous `@` version separators.

### Config validation in 2.11.8[^source-6]

Combine multiple `expression` lines in a single matcher set with `&&`. TLS policy match blocks keep repeated matcher lines where supported and reject repeated `sni_regexp`. Validation also rejects unknown TLS curves or protocol names, out-of-range `ip_mask` sizes, duplicate `basic_auth` usernames after placeholder expansion, and ports written with more than 11 characters.

---

[^source-1]: Source batch: `2.9.0`.
[^source-2]: Source batch: `2.10.0`.
[^source-3]: Source batch: `2.11.1`.
[^source-4]: Source batch: `2026-10-caddyserver-caddy-release-notes`.
[^source-5]: Source batch: `2.10.1`.
[^source-6]: Source batch: `2026-11-caddyserver-caddy-release-notes`.
[^source-7]: Source batch: `releases`.
[^source-8]: Source batch: `2.11.2`.
[^source-9]: Source batch: `global-and-tls-options`.
