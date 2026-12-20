# Core HTTP and runtime behavior

## Request headers and framing

### HTTP/2 and HTTP/3 request header validation
Version boundary: Changed in 1.31.0

NGINX rejects HTTP/2 and HTTP/3 requests containing `Connection`, `Proxy-Connection`, `Keep-Alive`, `Transfer-Encoding`, or `Upgrade`. If a request includes `TE`, its value must be `trailers`.

Source: <https://nginx.org/en/CHANGES>

### Host and port validation
Version boundary: Changed in 1.29.4

NGINX validates host and port according to RFC 3986 in the request line, the `Host` header field, and the `:authority` pseudo-header field.

Source: <https://nginx.org/en/CHANGES>

### Host syntax in HTTP requests
Version boundary: Changed in freenginx 1.29.1

The `Host` request header undergoes stricter syntax checks. In the request line, hostnames can contain underscores and IPv6 addresses can include zone identifiers.

Source: nginx-freenginx-1.29.1-freenginx-changelog.md

### Matching `Host` and `:authority` in HTTP/2
Version boundary: Changed in 1.28.1

1.28.1 corrects HTTP/2 request handling when `Host` and `:authority` have equal values. The regression began in 1.17.9.

Source: nginx-1.28.1-changelog-stable-1.28.md

### HTTP/3 `Host` headers with a port
Version boundary: Changed in 1.28.1

1.28.1 corrects how HTTP/3 handles `Host` headers that include a port.

Source: nginx-1.28.1-changelog-stable-1.28.md

### Header lines without a colon
Version boundary: Changed in 1.31.9

NGINX no longer processes header lines that lack a colon.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### Repeated HTTP header lines
Version boundary: Changed in 1.23.0

NGINX combines same-name header lines when passing them to FastCGI, SCGI, and uWSGI backends and when reading them through Perl’s `$r->header_in()`. The same applies to the `$http_…`, `$sent_http_…`, `$sent_trailer_…`, `$upstream_http_…`, and `$upstream_trailer_…` variables.

Source: <https://nginx.org/en/CHANGES>

### Line endings in chunked bodies
Version boundary: Changed in 1.29.4

NGINX treats a lone LF as an error when it is used as a line terminator in a chunked request or response body.

Source: <https://nginx.org/en/CHANGES>

### Flood detection for chunked request bodies
Version boundary: Changed in 1.31.9

NGINX applies flood detection when reading chunked request bodies.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### HTTP header count limit
Version boundary: Added in 1.29.8

The `max_headers` directive sets a limit on the number of HTTP headers.

Source: <https://nginx.org/en/CHANGES>

## HTTP/2 priorities and settings

### Extensible HTTP/2 priorities
Version boundary: Added in 1.31.7

HTTP/2 supports the extensible prioritization scheme defined in RFC 9218. Version 1.31.8 corrects parsing of large integers in `Priority` on 32-bit platforms.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.7>, <https://github.com/nginx/nginx/releases/tag/release-1.31.8>

### Legacy HTTP/2 priority signals
Version boundary: Changed in 1.31.7

The HTTP/2 module now ignores RFC 7540 priority signals.

Source: <https://nginx.org/en/CHANGES>

### Unknown flags in HTTP/2 SETTINGS frames
Version boundary: Changed in 1.31.9

NGINX ignores unknown flags in HTTP/2 SETTINGS frames.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

## Routing, redirects, and subrequests

### Predicate locations
Version boundary: Added in 1.31.5

Predicate locations let NGINX use conditions when selecting a location for a request.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.5>

### Early request body reads
Version boundary: Added in 1.31.5

The `client_body_early_read` directive makes the request body available early enough to use it for routing.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.5>

### Error handling in location lookups
Version boundary: Changed in 1.31.6

An error while evaluating a predicate in a predicate location now propagates as an error. Nested lookup errors also propagate when the current level contains regular-expression or predicate locations.

Source: <https://nginx.org/en/CHANGES>

### Embedded Perl internal redirects
Version boundary: Changed in 1.17.2

`$r->internal_redirect()` expects an escaped URI, as in `$r->internal_redirect('/files/monthly%20report.pdf');`. It can also switch to a named location with `$r->internal_redirect('@fallback');`.

Source: <https://nginx.org/en/CHANGES>

### Escaped `X-Accel-Redirect` URIs
Version boundary: Changed in 1.5.9

NGINX expects an escaped URI in an upstream `X-Accel-Redirect` header. For a path containing a space, the backend can send `X-Accel-Redirect: /internal/monthly%20report.pdf`.

Source: <https://nginx.org/en/CHANGES>

### Content type across X-Accel-Redirect
Version boundary: Changed in 0.3.58

With `X-Accel-Redirect`, the redirected response inherits the `Content-Type` header from the first response.

Source: <https://nginx.org/en/CHANGES>

### Request methods on X-Accel-Redirect
Version boundary: Changed in 0.3.48

Among internal redirects, `X-Accel-Redirect` changes the request method to `GET` and preserves `HEAD`.

Source: <https://nginx.org/en/CHANGES-1.30>

### Responses from post_action
Version boundary: Changed in 0.3.24

NGINX withholds the response generated by `post_action` from the client.

Source: <https://nginx.org/en/CHANGES-1.30>

### Buffer sizing for in-memory subrequests
Version boundary: Added in 1.13.10

`subrequest_output_buffer_size 8k;` sets the buffer size only for subrequest response bodies stored in memory, such as those from SSI `include` with `set`. The default is one memory page, either 4K or 8K depending on the platform.

Source: <https://nginx.org/en/docs/http/ngx_http_core_module.html#subrequest_output_buffer_size>

### Subrequest nesting limit
Version boundary: Changed in 1.9.5

NGINX applies the subrequest limit to the depth of nested subrequests. The previous limit on simultaneous subrequests was removed.

Source: <https://nginx.org/en/CHANGES-1.30>

### Access checks on subrequests
Version boundary: Changed in 0.2.0

NGINX skips the address-based access checks from `ngx_http_access_module` and the HTTP Basic authentication checks from `ngx_http_auth_basic_module` when processing subrequests.

Source: <https://nginx.org/en/CHANGES>

### Missing Basic authentication password file
Version boundary: Changed in 0.7.42

If the file specified by `auth_basic_user_file` is missing, NGINX returns `403 Forbidden`. Earlier releases returned `500` in this case.

Source: <https://nginx.org/en/CHANGES>

## Header inheritance, cookies, and request variables

### Header and trailer inheritance
Version boundary: Added in 1.29.3

The `add_header_inherit` and `add_trailer_inherit` directives control how `add_header` and `add_trailer` settings are inherited from the enclosing configuration level.

Source: <https://nginx.org/en/CHANGES>

### Clearing the Last-Modified header
Version boundary: Added in 0.6.18

`add_header Last-Modified "";` removes the `Last-Modified` response header.

Source: <https://nginx.org/en/CHANGES-1.30>

### Request port variables
Version boundary: Added in 1.29.3

NGINX exposes the request port through `$request_port` and provides the companion variable `$is_request_port`. Both are available in subrequests as of 1.29.8.

Source: <https://nginx.org/en/CHANGES>

### Assignable header variables
Version boundary: Added in 0.5.20

The `set` directive can assign to `$http_…`, `$sent_http_…`, and `$upstream_http_…` variables, as in `set $http_x_route local;`.

Source: <https://nginx.org/en/CHANGES>

### Commas in cookie variables
Version boundary: Changed in 1.29.6

Commas in the `Cookie` request header no longer act as separators when NGINX evaluates `$cookie_...` variables.

Source: <https://nginx.org/en/CHANGES>

### Cookie variables after a nameless cookie
Version boundary: Changed in 1.31.9

The `$cookie_...` variables can find a named cookie that follows a cookie without a name.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

## Connection lifetime, request timing, and buffers

### Minimum client keepalive time during shutdown
Version boundary: Added in 1.27.4

`keepalive_min_timeout 10s;` prevents NGINX from closing a client keepalive connection during that period for connection reuse or graceful worker shutdown. The default is `0`.

Source: <https://nginx.org/en/docs/http/ngx_http_core_module.html#keepalive_min_timeout>

### TCP resets for `return 444`
Version boundary: Changed in 1.15.2

With `reset_timedout_connection on;`, NGINX also sends a TCP reset for connections closed by `return 444;`. Timed-out keepalive connections still close normally.

Source: <https://nginx.org/en/docs/http/ngx_http_core_module.html#reset_timedout_connection>

### Burst size for response rate limiting
Version boundary: Changed in freenginx 1.29.0

`limit_rate` now enforces the response rate using a leaky bucket. `limit_rate_after` specifies the allowed size of a traffic burst.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

### Request timing across system clock changes
Version boundary: Changed in freenginx 1.29.0

`$request_time` continues to report the correct elapsed time when the system clock changes during a request.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

### Minimum HTTP transfer rates
Version boundary: Added in freenginx 1.29.0

Use `send_min_rate` to set a minimum rate for sending responses and `client_body_min_rate` to set a minimum rate for reading client request bodies.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

### Send timeouts under TCP memory pressure on Linux
Version boundary: Changed in freenginx 1.29.0

This release works around a Linux condition where `send_timeout` could fail to take effect when the kernel reached its TCP memory limit.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

### Zero values in buffer-size directives
Version boundary: Changed in 1.31.7

NGINX rejects zero values in buffer-size directives.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.7>

## GeoIP, geo, and JSON

### Native GeoIP2 modules
Version boundary: Added in 1.31.7

NGINX adds native GeoIP2 modules for both HTTP and stream.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.7>

### MaxMind DB support in the existing GeoIP modules
Version boundary: Added in 1.31.7

The existing `ngx_http_geoip_module` and `ngx_stream_geoip_module` can read MaxMind DB (MMDB) databases.

Source: <https://nginx.org/en/CHANGES>

### GeoIP coordinates from MMDB
Version boundary: Changed in 1.31.9

NGINX rejects out-of-range coordinates returned by MMDB lookups.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### GeoIP2 support in the HTTP and stream GeoIP modules
Version boundary: Added in freenginx 1.29.4

The existing `ngx_http_geoip_module` and `ngx_stream_geoip_module` can use GeoIP2 databases in MaxMind DB (MMDB) format. This release also adds the `geoip_set` directive.

Source: nginx-freenginx-1.29.4-freenginx-changelog.md

### Volatile `geo` variables
Version boundary: Added in 1.29.3

The `geo` directive accepts the `volatile` parameter to make its variable non-cacheable.

Source: <https://nginx.org/en/CHANGES>

### Wildcard includes inside `geo`
Version boundary: Added in 1.29.8

The `include` directive inside a `geo` block accepts wildcard paths such as `include /etc/nginx/geo/*.conf;`.

Source: <https://nginx.org/en/CHANGES>

### Overriding geo variables
Version boundary: Changed in 0.2.2

The `set` directive can override a variable created by `geo`. For example, `set $region local;` in a location overrides a `$region` variable defined by `geo`.

Source: <https://nginx.org/en/CHANGES-1.30>

### HTTP JSON parser
Version boundary: Added in 1.31.5

NGINX adds `ngx_http_json_module` for JSON parsing.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.5>

## WebDAV, static content, and filters

### WebDAV source and destination checks
Version boundary: Changed in 1.31.0

`ngx_http_dav_module` rejects `COPY` and `MOVE` requests when the source and destination are the same resource or have a parent-child collection relationship.

Source: <https://nginx.org/en/CHANGES>

### WebDAV destination validation in `alias` locations
Version boundary: Changed in 1.31.7

NGINX validates WebDAV `COPY` and `MOVE` destinations in locations configured with `alias`. Version 1.31.8 restores the original request URI when WebDAV destination mapping fails.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.7>, <https://github.com/nginx/nginx/releases/tag/release-1.31.8>

### WebDAV `COPY` and `MOVE` in `alias` locations
Version boundary: Changed in freenginx 1.29.7

This release fixes a possible worker crash when `ngx_http_dav_module` handles `COPY` or `MOVE` in a location configured with `alias`.

Source: nginx-freenginx-1.29.7-freenginx-changelog.md

### POST requests for static files
Version boundary: Changed in 0.7.11

For a `POST` to a static file, NGINX returns `405 Method Not Allowed` only if the requested file exists.

Source: <https://nginx.org/en/CHANGES-1.30>

### Non-cacheable variables in index filenames
Version boundary: Changed in 1.31.9

The `index` directive correctly handles non-cacheable variables in index filenames.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### JavaScript and Markdown MIME defaults
Version boundary: Changed in freenginx 1.27.4

The bundled MIME mappings assign `text/javascript` to `.js` and `.mjs` and `text/markdown` to `.md` and `.markdown`. The default `charset_types` list now includes both media types.

Source: nginx-freenginx-1.27.4-freenginx-changelog.md

### Includes inside types blocks
Version boundary: Added in 0.5.17

A `types` block can include a file containing MIME type mappings. For example, `types { include extra-types.conf; }` can load a file containing `application/wasm wasm;`.

Source: <https://nginx.org/en/CHANGES-1.30>

### Gzip alerts with zlib-ng
Version boundary: Changed in freenginx 1.27.5

This release works around the `gzip filter failed to use preallocated memory` alerts that appeared when using zlib-ng.

Source: nginx-freenginx-1.27.5-freenginx-changelog.md

### Byte ranges for precompressed files
Version boundary: Added in 1.23.4

`ngx_http_gzip_static_module` supports byte-range requests when serving precompressed files.

Source: <https://nginx.org/en/CHANGES-1.30>

### JPEG metadata removal by the image filter
Version boundary: Changed in 0.8.31

`ngx_http_image_filter_module` always strips EXIF and other application-specific data when that data takes up more than 5% of the JPEG file.

Source: <https://nginx.org/en/CHANGES-1.30>

### Mainline XSLT external entity loading
Version boundary: Changed in 1.31.3

Mainline disables external entity loading in `ngx_http_xslt_filter_module` and adds `xml_external_entities` to control it.

Source: <https://nginx.org/en/CHANGES>

### External entities in the XSLT filter
Version boundary: Changed in freenginx 1.29.3

The HTTP XSLT filter disables loading external character entities declared in the internal DTD subset by default. `xml_external_entities` can enable loading them.

Source: nginx-freenginx-1.29.3-freenginx-changelog.md

## Control API and worker lifecycle

### Control API
Version boundary: Added in 1.31.5

The Control API can show the in-memory configuration and trigger a reload through HTTP requests.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.5>

### Control API sockets during binary upgrades
Version boundary: Changed in 1.31.6

NGINX fixes Control API socket inheritance during a binary upgrade.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.6>

### Control API socket setup errors
Version boundary: Changed in 1.31.8

The Control API logs errors that occur while setting up accepted sockets.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.8>

### Control API warning in single-process mode
Version boundary: Changed in 1.31.9

In single-process mode, NGINX emits the Control API warning only if the API is enabled.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### Control API builds on Solaris
Version boundary: Changed in 1.31.8

NGINX can now build on Solaris with `--with-control-api` enabled.

Source: <https://nginx.org/en/CHANGES>

### Supplementary group initialization failures
Version boundary: Changed in 1.31.9

NGINX treats a failure to initialize supplementary groups with `initgroups()` as fatal.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### `SIGWINCH` in daemon mode
Version boundary: Changed in 1.1.1

`SIGWINCH` works only when NGINX runs in daemon mode.

Source: <https://nginx.org/en/CHANGES-1.30>

## Runtime paths and embedded Perl

### Relative `working_directory` paths
Version boundary: Changed in 1.31.8

A relative path in `working_directory` now resolves from the NGINX prefix. Workers also stay running if the configured directory is invalid at startup or reconfiguration.

Source: <https://nginx.org/en/CHANGES>

### Relative paths in configuration directives
Version boundary: Changed in freenginx 1.29.3

This release corrects relative path handling in `working_directory`, `google_perftools_profiles`, `geoip_country`, `geoip_city`, `geoip_org`, and `xml_entities`.

Source: nginx-freenginx-1.29.3-freenginx-changelog.md

### Runtime directory as the installation prefix
Version boundary: Added in 0.7.53

Building with `./configure --prefix=` makes NGINX use the directory from which it was started as its prefix.

Source: <https://nginx.org/en/CHANGES>

### Paths relative to nginx.conf
Version boundary: Changed in 0.6.7

Relative paths in `include`, `auth_basic_user_file`, `perl_modules`, `ssl_certificate`, `ssl_certificate_key`, and `ssl_client_certificate` resolve from the directory containing `nginx.conf`. For example, `include conf.d/site.conf;` reads from the `conf.d` directory beside `nginx.conf`.

Source: <https://nginx.org/en/CHANGES>

### Root checks for variable access log paths
Version boundary: Changed in 0.7.6

When the `access_log` path contains variables, NGINX always checks whether the request's root directory exists before writing the log.

Source: <https://nginx.org/en/CHANGES-1.30>

### Perl handlers in limit_except
Version boundary: Added in 0.5.4

The `perl` directive can appear inside `limit_except` in a location, as in `limit_except GET { perl 'sub { return 204; }'; }`.

Source: <https://nginx.org/en/CHANGES>

### Perl variables absent from configuration
Version boundary: Changed in 0.5.3

Embedded Perl can use `$r->variable()` with variables that do not exist in the NGINX configuration. For example, `$r->variable('internal_note', 'checked');` sets the variable without a preceding declaration.

Source: <https://nginx.org/en/CHANGES>

### Reading request bodies in embedded Perl
Version boundary: Changed in 0.4.0

An embedded Perl handler must call `$r->has_request_body` to start reading the request body.

Source: <https://nginx.org/en/CHANGES-1.30>
