# Networking and protocols

Attribution: **September notes** refers to `2026-09-erlang-otp-release-notes`.

Attribution: **October notes** refers to `2026-10-erlang-otp-release-notes`.

## HTTP server requests, limits, and methods

### HTTP server request timeouts (29.0.6)

The new `request_timeout` option limits idle time between reads of an HTTP request to 60 seconds by default, and the `keep_alive_timeout` timer now stops as soon as new data arrives. Set either option to `infinity` to disable its timer, and expect `408 Request Timeout` when the transfer rate falls below `min_bytes_per_second`.

### Stricter HTTP request headers (29.0.6)

`httpd` returns `400 Bad Request` for requests that include both `Transfer-Encoding` and `Content-Length`, use folded header lines, or put whitespace between a header name and its colon.

### Chunked HTTP request limits (29.0.6)

`httpd` enforces `max_body_size` as chunk data arrives and rejects the request as soon as the limit is exceeded. It returns an error and closes the connection immediately if a chunk size is invalid.

### HTTP server client limit (29.0.6)

`httpd` now enforces the default `max_clients` limit of 150 concurrent clients. Set `max_clients` explicitly on listeners that need a different limit.

### HTTP server socket options on fixed ports (29.0.6)

`httpd` can now start a listener on a fixed, nonzero port with `{socket_type, {ip_comm, SockOpts}}`.

### HTTP/1.x OPTIONS handling (September notes)

In OTP 29.1, `httpd` sends `OPTIONS` requests through its usual module pipeline. Add a module that handles the method to serve an OPTIONS response. Unhandled requests receive `501 Not Implemented`.

## HTTP protected directories

### Per-directory HTTP authentication records (29.0.6)

The `dets` and `mnesia` backends for `mod_auth` now scope user and group records to each protected directory on a listener. Grant access for each directory that a user or group needs.

### Protected-directory path matching (29.0.6)

`mod_auth`, `mod_security`, and `mod_get` now collapse repeated slashes before checking paths against protected-directory patterns. They also normalize case on case-insensitive filesystems.

## HTTP client redirects, retries, and response limits

### Sensitive headers on redirects (29.0.2)

When a redirect changes the host or port, `httpc` removes the `authorization`, `proxy-authorization`, `cookie`, `referer`, and `origin` headers. If the destination requires authentication, send a separate request with credentials for that destination.

### URI credentials on HTTP redirects (October notes)

`httpc` now clears the original request URI's userinfo credentials when a redirect changes the host or port. Redirects that keep both the host and port retain those credentials.

### Bounded HTTP client retries (28.4)

On a `Retry-After` response, `httpc` now retries once by default and returns the error response if the retry fails. Pass `{autoretry, Timeout}` in the HTTP options to `httpc:request/4` or `httpc:request/5` to configure retries.

```erlang
httpc:request(get, {"http://localhost:8080/", []}, [{autoretry, 5000}], []).
```

### HTTP client response-size limits (29.0.6)

`httpc` limits the total response header size to 10,240 bytes by default and also caps the response body. Use the `max_header_size` and `max_body_size` request options to override those limits. A `Content-Length` value must contain only digits.

## URI parsing and query errors

### Five-digit URI port limit (29.0.6)

`uri_string:parse/1` and the `eldap` referral URL parser now reject port components longer than five digits, including any leading zeroes.

### Invalid URI character reporting (September notes)

In OTP 29.1, `uri_string:parse/1` identifies the offending character in an error tuple. For example, `uri_string:parse("http://localhost/A|B")` returns `{error, invalid_uri, "|"}`.

### Invalid query input with Unicode encoding (September notes)

In OTP 29.1, `uri_string:compose_query/2` returns `{error, invalid_input, Term}` for invalid input with either `{encoding, unicode}` or `{encoding, utf8}`.

## TCP, SCTP, and socket operations

### TCP keepalive and user timeout options (28.3)

`gen_tcp` supports `TCP_KEEPCNT`, `TCP_KEEPIDLE`, and `TCP_KEEPINTVL` to configure the number of keepalive probes, the idle time before probing, and the interval between probes. Both `gen_tcp` and `socket` support `TCP_USER_TIMEOUT` to limit how long transmitted data can remain unacknowledged.

### Batched socket messages (29.0)

The socket API supports `recvmmsg` and `sendmmsg` for receiving or sending multiple messages per call.

### IPv6 SCTP peeloff inherits socket options (29.0.1)

An IPv6 SCTP socket created by peeling off an association now inherits the parent socket's options.

### TCP option inheritance on accept (29.0.2)

Sockets accepted through the `gen_tcp_socket` backend now inherit the same listener options as sockets accepted through classic `gen_tcp`.

### TCP closure notification on send timeout (29.0.4)

When `send_timeout` is configured and `send_timeout_close` is `true`, a send timeout now delivers `{tcp_closed, Socket}`. Connection handlers can process that message through their usual socket-close path.

### TCP read-ahead default (September notes)

In OTP 29.1, `gen_tcp` with the `socket` backend defaults to `{read_ahead, true}`. Set `{read_ahead, false}` explicitly to preserve the previous setting.

## DNS resolver options and validation

### Per-call DNS resolver options (28.1)

Use `inet_res:gethostbyname/4`, `inet_res:getbyname/4`, or `inet_res:gethostbyaddr/3` to pass an option list that overrides resolver settings for that lookup.

### DNS error atoms and TSIG timestamps (28.1)

Update DNS error handlers to match the corrected atoms `notauth` and `notzone`. TSIG verification now checks the correct timestamp.

### DNS fallback to TCP (29.0.3)

The resolver retries over TCP when a UDP DNS response is truncated. DNS deployments that need to resolve these responses must allow TCP traffic to the resolver as well as UDP.

### DNS name decoding (September notes)

In OTP 29.1, `inet_res` enforces a 255-octet DNS name limit and accepts compression pointers only to earlier positions in the message.

## FTP passive data connections

### FTP passive data connections (29.0.2)

The FTP client rejects passive-mode replies that direct the data connection to a different host from the control connection.

## Megaco message limits

### Megaco text decoder limits (29.0.6)

The Megaco text decoder caps each message at 100 KB and applies field-specific digit limits, such as 10 digits for `UINT32` and two for timer values.

## SNMP encoding, reports, and errors

### SNMP integer encoding limits (29.0.6)

The SNMP PDU decoder now accepts at most four bytes for `INTEGER`, five for `Counter32`, `Gauge32`/`Unsigned32`, and `TimeTicks`, and nine for `Counter64`. Check these encoded lengths when debugging rejected PDUs from an older peer.

### SNMP integer limits and decoder errors (October notes)

`snmp_pdus` now applies each integer's BER byte limit to SNMPv3 headers, USM security parameters, and PDU metadata as well as varbinds. An oversized integer causes an exit, which `catch` returns as `{'EXIT', Reason}`, and the agent and manager count the discarded message in `snmpInASNParseErrs`.

### SNMPv3 reports for the discovery trigger user (October notes)

When the username matches `trigger_username` and the engine ID is the agent's own, the SNMP agent returns `usmStatsUnknownUserNames`. For an unknown, nonempty engine ID with that username, it returns `usmStatsUnknownEngineIDs`.

### SNMP manager error responses (29.0.1)

`snmpm_usm:generate_outgoing_msg/5` can now form an error response for an unknown user or engine ID without crashing with `badmatch`.
