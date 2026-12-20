# Core HTTP and runtime behavior

## Configuration migrations and validation

### Sticky upstream module build option

**NGINX 1.31.0:** Run `./configure --without-http_upstream_sticky_module` to disable the HTTP upstream sticky module at build time. The previous `--without-http_upstream_sticky` option is deprecated.

### Zero buffer sizes

1.31.7 rejects `0` in affected buffer-size directives. Replace any zero sizes flagged during configuration validation with positive values.

### Windows IOCP removal

Windows builds of 1.31.8 remove the `iocp` event module. If the `events` block explicitly selects `iocp`, remove that selection to use the default event method.

### Worker group initialization

Starting in 1.31.9, an `initgroups()` failure is fatal during worker initialization. Check supplementary group lookup for the configured worker account if workers fail to start after upgrading.

### Worker connection limit

0.2.0 renames `connections` to `worker_connections` and makes the value a count of connections per worker, replacing the socket descriptor number limit. For example, use `events { worker_connections 1024; }`.

### Combining access checks

0.6.25 replaces `satisfy_any` with `satisfy`. Migrate `satisfy_any on;` to `satisfy any;` to allow a request when any configured access check permits it.

### Server names in generated redirects

0.6.25 replaces the special `server_name *` setting with `server_name_in_redirect`. For example, `server_name_in_redirect on;` uses the primary configured name in NGINX-generated absolute redirects. Remove `optimize_server_names` when upgrading to 0.7.1.

### Open-file cache revalidation

0.6.23 renames `open_file_cache_retest` to `open_file_cache_valid`. For example, `open_file_cache_valid 30s;` sets the revalidation interval for cached file information.

### Legacy access log formats

0.5.0 removes `%name` fields from `log_format`. Use dollar-prefixed variables and account for the earlier renames of `$time_gmt` to `$time_local` in 0.3.12 and `$apache_bytes_sent` to `$body_bytes_sent` in 0.3.10, for example `log_format legacy '$time_local $body_bytes_sent';`.

### Explicit server certificate paths

0.7.14 removes the default paths for `ssl_certificate` and `ssl_certificate_key`. Set both paths explicitly when upgrading a TLS server that relied on those defaults.

## Request headers, authority, cookies, and body reads

### HTTP/2 and HTTP/3 request headers

**NGINX 1.31.0:** NGINX now rejects HTTP/2 and HTTP/3 requests containing `Connection`, `Proxy-Connection`, `Keep-Alive`, `Transfer-Encoding`, or `Upgrade`. It accepts `TE` only with the value `trailers`.

### Host headers in HTTP/2 and HTTP/3

1.28.1 fixes HTTP/2 requests that supply matching `Host` and `:authority` values, and HTTP/3 requests whose `Host` includes a port.

### Host and port validation

1.29.4 validates host and port syntax against RFC 3986 in the request line, `Host`, and `:authority`.

### Explicit request authority ports and subrequests

Since 1.29.3, `$request_port` takes the explicit port from the URI authority first and then from `Host`. `$is_request_port` supplies a colon only when that port is present.

```nginx
proxy_set_header Host $host$is_request_port$request_port;
```

Starting in 1.29.8, subrequests can use `$request_port` and `$is_request_port`.

### Request header count limit

1.29.8 adds `max_headers` to cap the number of request headers. For example, `max_headers 100;` sets a limit of 100.

### Chunked message line endings

Starting in 1.29.4, chunked request and response bodies require CRLF line terminators. A bare LF is an error.

### Headers without a colon

1.31.9 stops processing header lines that lack a colon.

### Chunked request body flood detection

1.31.9 adds flood detection while reading chunked request bodies.

### Early client request body reads

1.31.5 adds `client_body_early_read` to control early reading of the client request body.

### Cookie parsing and named-cookie lookup

Starting in 1.29.6, `$cookie_*` treats commas as part of cookie values. Check maps or routing rules that consume values containing commas when upgrading.

Starting in 1.31.9, `$cookie_*` can find a named cookie that follows a cookie without a name.

### HTTP/2 extensible priorities

Starting in 1.31.7, HTTP/2 clients can use RFC 9218 priority signals to guide response scheduling.

### Unknown HTTP/2 SETTINGS flags

1.31.9 ignores unknown flags on HTTP/2 SETTINGS frames.

### Repeated header fields

Since 1.23.0, NGINX combines same-name header fields for FastCGI, SCGI, and uWSGI backends and Perl's `$r->header_in()`. The HTTP header and trailer variables, including `$http_*`, `$sent_http_*`, and `$upstream_http_*`, also return combined values.

### Assignable header variables

Starting in 0.5.20, `set` can override the values read from `$http_*`, `$sent_http_*`, and `$upstream_http_*` variables. For example, `set $http_x_tenant default;` overrides the variable that represents the incoming `X-Tenant` header.

## Routing, redirects, access checks, and subrequests

### Predicate locations

1.31.5 adds predicate locations for conditional location selection.

### Server name captures on a dedicated listener

0.7.44 makes captures in a regular-expression `server_name` work even when its server is the only one configured for that address and port.

### Location matching on macOS and Cygwin

Starting in 0.7.7, prefix location matching on macOS and Cygwin is case-insensitive for single-byte locales.

### Missing Basic authentication password file

Starting in 0.7.42, a missing file configured by `auth_basic_user_file` produces HTTP 403. Earlier releases returned HTTP 500.

### POST requests for static files

Starting in 0.7.11, the static file handler returns 405 for a POST only when the requested file exists.

### Real IP on reused connections

Starting in 0.7.10, `ngx_http_realip_module` applies the configured client address replacement independently to each request on a keepalive connection.

### Named error handlers and request methods

Starting in 0.6.27, an `error_page` redirect to a named location preserves the request method. For example, `error_page 502 = @fallback;` allows the fallback to handle the original method. 0.7.12 fixes cases where an `error_page` redirect dropped the request body.

### Named handlers for post-request actions

Starting in 0.6.27, use `post_action @cleanup;` to run a named location after request processing. The action's response stays internal, and from 0.6.23 a client disconnect recorded as 499 skips the action.

### Client disconnects and error_page

Starting in 0.4.3, client disconnects recorded as status 499 bypass `error_page` handling.

### X-Accel-Redirect methods, content types, and targets

Starting in 0.3.48, an `X-Accel-Redirect` to a URI keeps `HEAD` and converts other request methods to `GET`. Starting in 0.3.58, the redirected response inherits the `Content-Type` supplied by the initial upstream response.

Starting in 1.5.9, send an escaped URI such as `X-Accel-Redirect: /files/report%20final.pdf`. Starting in 1.7.8, a backend can also select a named location with `X-Accel-Redirect: @fallback`.

### Subrequest nesting limit

Starting in 1.9.5, the subrequest limit applies to nesting depth. Sibling subrequests each have their own remaining depth allowance.

### Access checks on subrequests

Starting in 0.2.0, subrequests skip the access and Basic authentication checks performed by `ngx_http_access_module` and `ngx_http_auth_basic_module`.

### Non-cacheable variables in index entries

1.31.9 fixes evaluation of non-cacheable variables used in `index` entries.

## Response headers, files, maps, and filters

### Header and trailer inheritance controls

Starting in 1.29.3, use `add_header_inherit merge;` to keep inherited `add_header` entries alongside entries added in the current block. Use `add_trailer_inherit merge;` for trailers.

### Setting and clearing Last-Modified

Starting in 0.6.7, `add_header Last-Modified ...` can replace the existing field. `add_header Last-Modified '';` clears the field starting in 0.6.18, with the behavior restored in 0.7.45 after a regression.

### Fully allocated split-client distributions

Starting in 1.31.2, `split_clients` can assign every request using explicit percentages that total 100%.

```nginx
split_clients $request_id $variant {
    50% a;
    50% b;
}
```

### Wildcard includes in geo maps

Starting in 1.29.8, a `geo` block can load several mapping files with `include /etc/nginx/geo/*.conf;`.

### Noncacheable geo values

Starting in 1.29.3, put `volatile;` inside a `geo` block to reevaluate the result on subsequent reads of the variable.

### GeoIP2 modules, databases, and coordinate validation

**NGINX:** Mainline 1.31.7 adds native GeoIP2 modules for both `http` and `stream`.

**NGINX:** 1.31.9 rejects out-of-range coordinates returned by MMDB lookups.

**freenginx:** Starting in 1.29.4, `ngx_http_geoip_module` and `ngx_stream_geoip_module` support MaxMind DB (MMDB) files for GeoIP2. This release adds the `geoip_set` directive.

### External XSLT entities

**freenginx:** Beginning with 1.29.3, `ngx_http_xslt_filter_module` disables loading external character entities declared in the internal DTD subset by default. Enable it for transformations that require those entities.

```nginx
xml_external_entities on;
```

**NGINX:** Mainline adopts the external-entity default and the `xml_external_entities` opt-in in 1.31.3.

### EXSLT in XSLT stylesheets

Starting in 0.7.21, the HTTP XSLT module supports EXSLT extensions in stylesheets.

### Byte ranges for precompressed files

1.23.4 adds byte-range support to `ngx_http_gzip_static_module`, so it can serve ranges from precompressed files.

### Range requests for empty files

Since 1.13.2, a byte range starting at offset zero on an empty file returns `200`. Before that release it returned `416`.

### Degradation gzip mask

0.8.53 adds `gzip_disable degradation;` for disabling gzip when the degradation module reports a degraded state.

### HTTP JSON module

1.31.5 introduces `ngx_http_json_module`.

### File modification dates on WebDAV PUT

Starting in 0.4.0, a WebDAV PUT request can supply a `Date` header to set the uploaded file's modification time.

### WebDAV COPY and MOVE restrictions and alias handling

**NGINX 1.31.0:** `ngx_http_dav_module` now rejects `COPY` and `MOVE` when the source and destination are the same resource or have a parent-child collection relationship.

**NGINX:** 1.31.7 validates WebDAV `COPY` and `MOVE` destinations in `alias` locations. In 1.31.8, a destination mapping error leaves the request URI unchanged.

**freenginx:** 1.29.7 fixes a worker crash that could occur when `ngx_http_dav_module` handled `COPY` or `MOVE` in an `alias` location.

## SSI and embedded Perl

### SSI response capture limit

Since 1.13.10, the `set` parameter on an SSI `include` can capture an arbitrary subrequest response in a variable. Set `subrequest_output_buffer_size` to control the maximum captured response size.

### Entity escaping in SSI echo

Starting in 0.6.14, SSI `echo` uses entity escaping by default. To choose another encoding, set the command's `encoding` parameter, as in `<!--# echo var="document_uri" encoding="url" -->`.

### SSI include fallback

Starting in 0.3.55, use a named SSI `block` as the `stub` for an `include`. SSI renders that fallback when the included subrequest returns an empty result or encounters an error.

```html
<!--# block name="fallback" -->Unavailable<!--# endblock -->
<!--# include virtual="/fragment" stub="fallback" -->
```

### Waiting for an SSI subrequest

Starting in 0.3.44, `<!--# include virtual="/fragment" wait="yes" -->` suspends SSI processing until that subrequest finishes.

### Perl handlers in limit_except

Starting in 0.5.4, `perl` can select a handler inside `limit_except`, as in `limit_except GET { perl 'sub { return 403; }'; }`.

### Perl variables absent from configuration

Starting in 0.5.3, the Perl handler can use `$r->variable()` with names that have no declaration in the NGINX configuration. For example, `$r->variable("my_value", "example")` stores a value for the current request.

### Reading request bodies from Perl

Starting in 0.4.0, a Perl content handler initiates request body reading by calling `$r->has_request_body(\&handle_body)`, where `handle_body` runs after the body is available.

### Internal redirects from embedded Perl

Starting in 1.17.2, `$r->internal_redirect()` expects an escaped URI and can also target a named location. For example, use `$r->internal_redirect("/files/report%20final.pdf");` or `$r->internal_redirect("@fallback");`.

## Listeners, connection lifetime, and logging

### Minimum client keepalive timeout

Since 1.27.4, `keepalive_min_timeout` protects a reusable client connection from early server-side closure, including during graceful worker shutdown. It defaults to `0` and can be set in `http`, `server`, or `location`.

```nginx
keepalive_min_timeout 10s;
```

### Multipath TCP listeners

Since 1.29.7, `listen ... multipath` enables Multipath TCP on a listener. Adding or removing the parameter also enables `SO_REUSEPORT` on the socket.

```nginx
listen 8080 multipath;
```

### TCP keepalive on macOS listeners

**NGINX 1.29.0:** On macOS, the `listen` directive now accepts `so_keepalive` to control TCP keepalive on listening sockets.

```nginx
listen 8080 so_keepalive=on;
```

### Lingering close after pipelined requests

Starting in 1.23.4, HTTP connections that used pipelining get a lingering close under the default `lingering_close on` policy.

### Connection age in access logs

`$connection_time` gives the elapsed connection time in seconds with millisecond resolution and is available since 1.19.10.

### Method-specific access logs

Starting in 0.6.14, a location can set `access_log` inside `limit_except`. For example, `limit_except GET { access_log logs/changes.log combined; }` selects that log for requests outside GET and HEAD.

### Worker shutdown signal in daemon mode

Since 1.1.1, a master process running in daemon mode can use `SIGWINCH` to gracefully shut down its workers. The signal has no such effect for a foreground master.

### Startup error logging

Starting in 0.7.53, NGINX creates the log selected by `--error-log-path` at the beginning of startup and writes startup errors and warnings to both the error log and standard error.

## Builds, configuration paths, and runtime management

### GCC builds with HTTP/2 or HTTP/3

1.28.0 fixes GCC 15 builds with `ngx_http_v2_module` or `ngx_http_v3_module`. It also fixes HTTP/3 builds using GCC 14 or newer with `-O3 -flto`.

### Native Windows release build

The native Windows binary release is built with Windows SDK 10 starting with 1.28.1.

### NetBSD 10.0 builds

1.28.1 restores the ability to build on NetBSD 10.0.

### musl builds

1.27.5 restores the ability to build against musl libc.

### libatomic builds

1.27.0 fixes builds with GCC 14 and `--with-libatomic`. 1.27.4 fixes building libatomic from source with `--with-libatomic=DIR`.

### Homebrew on Apple Silicon

1.25.5 adds support for building with Homebrew on Apple Silicon.

### Binary compatibility for third-party modules using script codes

**NGINX 1.31.4:** 1.31.4 restores binary compatibility with third-party modules that use NGINX script codes. The regression was introduced in 1.31.3.

### Control API and runtime fixes

1.31.5 introduces a control API for managing NGINX.

1.31.6 fixes inheritance of the Control API socket during a live binary upgrade.

In 1.31.9, single-process mode emits a Control API warning only when the API is enabled.

### Current working directory as the runtime prefix

Starting in 0.7.53, building with `./configure --prefix=` makes NGINX use the directory it is launched from as its runtime prefix.

### Paths relative to nginx.conf

Starting in 0.6.7, relative paths in `include`, `auth_basic_user_file`, `perl_modules`, `ssl_certificate`, `ssl_certificate_key`, and `ssl_client_certificate` resolve from the directory containing the main configuration file.

### Relative paths in module configuration

**freenginx:** 1.29.3 corrects relative-path handling in `working_directory`, `google_perftools_profiles`, `geoip_country`, `geoip_city`, `geoip_org`, and `xml_entities`.

### Optional configuration includes

Starting in 0.6.30, an unmatched `include` glob succeeds. For example, `include conf.d/*.conf;` allows that directory to start empty.

### Unquoted braced variables in directive arguments

Starting in 1.13.8, a directive argument can start with an unquoted `${name}` reference. For example, `proxy_set_header X-Backend-Group ${hostname}-blue;` appends a suffix to the hostname.

### Online executable upgrades from 0.1.x

0.6.7 provides `make upgrade1` for upgrading a running 0.1.x installation.

## freenginx HTTP behavior

### JavaScript and Markdown MIME defaults

**freenginx:** In the bundled MIME mappings for 1.27.4, `.js` and `.mjs` map to `text/javascript`, and `.md` and `.markdown` map to `text/markdown`. Both media types are now included in the default `charset_types` list.

### Response rate limiting and burst size

**freenginx:** In 1.29.0, `limit_rate` uses a leaky bucket, and `limit_rate_after` sets the allowed burst size.

```nginx
limit_rate 256k;
limit_rate_after 512k;
```

### Minimum HTTP transfer rates

**freenginx:** 1.29.0 adds `send_min_rate` for sending responses to clients and `client_body_min_rate` for receiving request bodies.

```nginx
send_min_rate 1k;
client_body_min_rate 1k;
```

### Request timing across system clock changes

**freenginx:** Starting in 1.29.0, `$request_time` continues to report the correct elapsed time when the system clock changes during a request.

### Host header validation

**freenginx:** 1.29.1 applies stricter syntax checks to the `Host` request header.

### Hostnames in the request line

**freenginx:** 1.29.1 fixes request-line host parsing to accept underscores in hostnames and zone identifiers in IPv6 addresses.

## Source attribution

Release-note batches: 1.28.0, 1.29.0, 1.31.0, 1.31.4, 2026-09-nginx-nginx-release-notes, 2026-10-nginx-nginx-release-notes, 2026-11-nginx-nginx-release-notes. Individual fix versions are stated in the guidance above.
