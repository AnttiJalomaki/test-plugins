# Runtime API and Lua

## Runtime sessions, payloads and object inspection

### Persistent Master CLI worker sessions (3.2.0)

Use `@@1` to stay attached to worker 1 and inherit the master's interaction mode. Use `prompt i` for interactive sessions without prompts, `prompt p` to show prompts, or `prompt n` for non-interactive mode. The `dpapi` event ring carries ACME notifications for the Data Plane API.

### Runtime API payload size (3.4)

Set the global `tune.cli.max-payload-size` directive to cap the payload size accepted by the Runtime API.

### Full Runtime API command lines (2026-10-haproxy-release-notes)

The Runtime API now recognizes the final command on an input line that is exactly `tune.bufsize` bytes long.

### Slash-prefixed file descriptor queries (2026-08-haproxy-release-notes)

The Runtime API accepts the slash-prefixed descriptor form of `show fd`, for example `show fd /42`.

### Filtering active streams (3.2.0-update-2; 3.2)

The Runtime API command `show sess` can filter active streams by frontend, backend, or server. These filters were also backported to the 3.1 branch.

### Runtime CPU placement and list churn (3.3.0)

`show dev` reports thread-to-CPU bindings. `show info` reports the number of lines added to and removed from maps and ACLs.

### Runtime map entry count (3.4)

`show map` includes `entry_cnt` in each map's listing, so a client can read the number of entries without fetching the entries.

### Multiline Runtime map and ACL updates (2026-11-haproxy-release-notes)

In 3.4.9, newline-delimited payloads to `add map` and `add acl` are split into separate keys.

### QUIC connection and stream diagnostics (3.2.0-update-2; 3.3.0-update-2)

**3.2.0-update-2:** Run `show quic stream` on the Runtime API to list individual active QUIC streams.

**3.3.0-update-2:** The Runtime API command `show quic` now lists backend connections and marks them in its output. It also accepts a `clo` filter.

## Runtime certificate management and inspection

### Adding listener certificates and aliases (3.2.0-update-2; 3.3.0)

**3.2.0-update-2:** The `add ssl crt-list` Runtime API command can add certificates to listeners without an explicit `crt-list` in the configuration, including frontends whose `ssl-f-use` directives create an internal list.

**3.3.0:** `add ssl crt-list` now accepts in-memory certificate aliases created with `crt-store`. It no longer verifies that a certificate path matches its in-memory name, so verify the path when supplying a path instead of an alias.

### Certificate and SNI inspection (3.2.0-update-2; 3.2; 2026-08-haproxy-release-notes)

**3.2.0-update-2:** `show ssl cert` now lists all filenames associated with each certificate. Use `show ssl sni` to see effective SNI matches per listener, including negative filters, certificate types, filenames, and validity dates. Add `-A` to show expired or soon-to-expire certificates.

**3.2:** `show ssl sni` returns tab-delimited fields. Split on tabs when parsing the response because certificate dates contain spaces.

**2026-08-haproxy-release-notes:** `show ssl sni -f <frontend>` now detects when the named frontend is missing.

### Certificate export helper (3.3.0)

Use `haproxy-dump-certs` to save certificates from the stats or master socket to the filesystem.

### Interrupted TLS Runtime API transactions (2026-11-haproxy-release-notes)

3.4.8 resets the pending certificate transaction when `commit ssl cert` is interrupted. 3.4.9 also resets interrupted CA and CRL commits.

## Lua configuration and event-driven services

### Lua 5.5 and standard-library loading (3.4)

Builds can use Lua 5.5. Set the global `tune.lua.openlibs` directive to choose which standard libraries scripts can use, such as omitting `os` and `io` to remove their process and file APIs, `package` to prevent loading native modules through `require()`, or `debug` to disable its introspection APIs.

### Lua boolean conversion and configuration order (3.2.0; 3.2.0-update-2)

Set `tune.lua.bool-sample-conversion normal` in `global` to receive Lua booleans from boolean fetches. The default still converts them to integers 0 and 1. Place `tune.lua.bool-sample-conversion` before `lua-load`; a later setting emits a warning and is ignored.

### Lua pattern references (3.2.0)

Use `core.get_patref` to update a loaded ACL or map. The reference supports bulk additions with `add_bulk`, replacing a whole set with `prepare()` and `commit()`, and event callbacks.

```lua
local paths = core.get_patref("virt@cached_paths.txt")
if paths then
    paths:add("/status")
end
```

### Lua TCP receive timeouts (3.2.0)

`AppletTCP:receive()` accepts an optional timeout so a TCP service can resume periodic work while waiting for input.

### Event-driven Lua applets (3.2.0-update-2)

`AppletTCP:try_receive()` reads available data without waiting. Use `core.wait()` to yield until an event or an optional timeout, and `Queue.alarm()` to wake a task across Lua contexts.

### Scoped variable dumps (3.4)

Use `dump_all_vars` to list variables in a scope, with optional name-prefix filtering and a configurable delimiter.

## Lua HTTP filters and clients

### Lua filter payload lengths (3.2.0-update-2)

Use `HTTPMessage.set_body_len()` in an HTTP filter to change the advertised length when rewriting a body. It can switch to chunked framing when the final length is unknown.

### Lua filter input state (2026-11-haproxy-release-notes)

In 3.4.9, `HTTPMessage.eom`, `HTTPMessage.may_recv`, and `Channel.may_recv` reflect the data visible to the current filter. `HTTPMessage.set_eom` and `HTTPMessage.unset_eom` are restricted to visible data, and `HTTPMessage.closed()` checks whether input has closed.

### Empty Lua HTTP message copies (2026-09-haproxy-release-notes)

Lua HTTP message duplication now consistently returns `nil` when there is no data to copy.

### Lua HTTP clients are single use (3.2.0-update-2)

Create a fresh Lua HTTP client object for each request. Reusing an instance now raises an error.

### Lua HTTP client header limits (2026-11-haproxy-release-notes)

In 3.4.9, the Lua HTTP client raises an error when a request supplies too many headers.

### Internal HTTP client request framing (3.3.0-update-2)

The internal HTTP client sends a `Content-Length` header for requests whose payload length is known. Those requests can now reach servers that reject chunked request bodies.

## Enterprise Data Plane API migration

### Certificate-load API paths require the parent store (enterprise-3.3-and-aloha-18.0)

Enterprise Data Plane API 3.3 requires the parent `crt-store` name in the path for every certificate-load operation. Update clients to use these routes when upgrading.

```text
GET    /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads
POST   /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads
GET    /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads/{certificate}
PUT    /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads/{certificate}
DELETE /services/haproxy/configuration/crt_stores/{crt_store}/crt_loads/{certificate}
```

### Data Plane API endpoint removals (enterprise-3.3-and-aloha-18.0)

The `/services/git` configuration management endpoints and `/services/aloha` service management endpoints are deprecated but still functional in Enterprise Data Plane API 3.3.0. Migrate workflows that use either group before upgrading to API 3.4.0, which removes both.
