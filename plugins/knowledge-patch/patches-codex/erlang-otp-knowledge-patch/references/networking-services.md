# Networking and Services

## Enabling SSH services and managing channels

### SSH daemon services require opt-in

*OTP 29.0.*

Shell access, exec, and SFTP are disabled by default. Pass the options for the services your daemon needs.

```erlang
ssh:daemon(Port, [{shell, {shell, start, []}},
                  {exec, erlang_eval},
                  {subsystems, [ssh_sftpd:subsystem_spec([])]} | Options]).
```

### SSH daemon capacity defaults

*Source batch: 2026-09-erlang-otp-release-notes.*

OTP 28.5.0.7 and 29.1.1 default to 256 channels per connection (`max_channels`), including session channels without an active subsystem, and 1024 concurrent connections (`max_sessions`). Set either limit explicitly in the daemon options, using `{max_channels, infinity}` or `{max_sessions, infinity}` to restore the previous unlimited setting for that option.

### SSH forwarding at the channel limit

*Source batch: 2026-10-erlang-otp-release-notes.*

In OTP 28.5.0.8 and 29.1.2, the SSH daemon rejects a `direct-tcpip` or `forwarded-tcpip` channel that would exceed `max_channels` with `SSH_MSG_CHANNEL_OPEN_FAILURE` and keeps the connection open. Applications that used disconnects to detect the limit must handle channel-open failures.

### SSH subsystem request ordering

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 28.5.0.7 and 29.1.1, the daemon accepts a `subsystem` request after an `env` or `pty-req` request on the same channel.

### One SSH subsystem per channel

*OTP 29.0.6.*

An SSH channel now accepts only one successful subsystem request. Open a separate channel for each additional subsystem.

### Optional SSH channel callbacks

*Source batch: 2026-10-erlang-otp-release-notes.*

SSH channel modules can omit `handle_call/3` and `handle_cast/2` without crashing the channel process when those callbacks are invoked. An `error:undef` raised inside an implemented callback propagates.

## Negotiating and validating SSH connections

### Hybrid SSH key exchange and preference

*OTP 28.4.*

SSH supports the `mlkem768x25519-sha256` key exchange, which combines ML-KEM-768 with X25519.

*OTP 29.0.*

SSH now prefers `mlkem768x25519-sha256` by default and can negotiate another algorithm with peers that lack support.

### OpenSSH 7.x authentication compatibility

*OTP 29.0.3.*

OTP SSH removes the SHA-1 authentication workaround for OpenSSH 7.x. Peers that relied on it may need an upgrade to authenticate successfully.

### SSH Diffie-Hellman value bounds

*OTP 29.0.4.*

SSH now requires both public values and the shared secret to be strictly greater than 1 and strictly less than `P - 1` on all Diffie-Hellman key-exchange paths, where `P` is the group prime.

### SSH group-exchange minimum and parameter checks

*OTP 29.0.4.*

The default minimum in `dh_gex_limits` is now 2048 bits on both the client and the server. During Diffie-Hellman group exchange, the client rejects server groups whose prime `P` is smaller than 2048 bits or whose generator `G` falls outside the open interval `(1, P - 1)`.

### SSH packet alignment enforcement

*OTP 29.0.5.*

The `ssh-6.0.4` patch, which can be applied independently on a full OTP 29 installation, makes SSH clients and servers reject incoming packets that violate the cipher block alignment required by RFC 4253 §6. AEAD and encrypt-then-MAC modes disconnect immediately, while other CBC modes use timing-safe packet discard so structural errors and MAC failures are indistinguishable before disconnecting.

### SSH hello-message size limit

*OTP 28.2.*

SSH enforces the hello-message size limit independently of the platform's socket-buffer sizing.

## Using SFTP and FTP

### SFTP readlink confinement

*OTP 29.0.2.*

SFTP `READLINK` respects the configured server root and withholds host filesystem paths outside it.

### SFTP `REALPATH` confinement

*OTP 29.0.3.*

SFTP `REALPATH` honors the configured server root when resolving parent-directory components, so its replies no longer reveal whether paths outside that root exist.

### SFTP read-size limit

*OTP 29.0.3.*

The SFTP server caps each read request at 255 KiB. Clients can split larger reads into requests of at most 255 KiB each.

### SFTP client results

*Source batch: 2026-10-erlang-otp-release-notes.*

`ssh_sftp` now treats an SFTP subsystem exit status of `0` as a normal stop. SFTP extension operations such as `statvfs@openssh.com` can now return the full binary reply payload.

### License text in SSH key fixtures

*OTP 28.3.*

Test files containing SSH keys can include the Erlang/OTP license text when read by `ssh_file`.

### FTP passive data connections

*OTP 29.0.2.*

The FTP client rejects passive-mode replies that direct the data connection to a different host from the control connection.

## Configuring HTTP servers

### HTTP server request timeouts

*OTP 29.0.6.*

The new `request_timeout` option limits idle time between reads of an HTTP request to 60 seconds by default, and the `keep_alive_timeout` timer now stops as soon as new data arrives. Set either option to `infinity` to disable its timer, and expect `408 Request Timeout` when the transfer rate falls below `min_bytes_per_second`.

### Stricter HTTP request headers

*OTP 29.0.6.*

`httpd` returns `400 Bad Request` for requests that include both `Transfer-Encoding` and `Content-Length`, use folded header lines, or put whitespace between a header name and its colon.

### Chunked HTTP request limits

*OTP 29.0.6.*

`httpd` enforces `max_body_size` as chunk data arrives and rejects the request as soon as the limit is exceeded. It returns an error and closes the connection immediately if a chunk size is invalid.

### HTTP server client limit

*OTP 29.0.6.*

`httpd` now enforces the default `max_clients` limit of 150 concurrent clients. Set `max_clients` explicitly on listeners that need a different limit.

### HTTP server socket options on fixed ports

*OTP 29.0.6.*

`httpd` can now start a listener on a fixed, nonzero port with `{socket_type, {ip_comm, SockOpts}}`.

### Per-directory HTTP authentication records

*OTP 29.0.6.*

The `dets` and `mnesia` backends for `mod_auth` now scope user and group records to each protected directory on a listener. Grant access for each directory that a user or group needs.

### Protected-directory path matching

*OTP 29.0.6.*

`mod_auth`, `mod_security`, and `mod_get` now collapse repeated slashes before checking paths against protected-directory patterns. They also normalize case on case-insensitive filesystems.

### HTTP/1.x OPTIONS handling

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `httpd` sends `OPTIONS` requests through its usual module pipeline. Add a module that handles the method to serve an OPTIONS response. Unhandled requests receive `501 Not Implemented`.

## Sending HTTP client requests

### Bounded HTTP client retries

*OTP 28.4.*

On a `Retry-After` response, `httpc` now retries once by default and returns the error response if the retry fails. Pass `{autoretry, Timeout}` in the HTTP options to `httpc:request/4` or `httpc:request/5` to configure retries.

```erlang
httpc:request(get, {"http://localhost:8080/", []}, [{autoretry, 5000}], []).
```

### Sensitive headers on redirects

*OTP 29.0.2.*

When a redirect changes the host or port, `httpc` removes the `authorization`, `proxy-authorization`, `cookie`, `referer`, and `origin` headers. If the destination requires authentication, send a separate request with credentials for that destination.

### URI credentials on HTTP redirects

*Source batch: 2026-10-erlang-otp-release-notes.*

`httpc` now clears the original request URI's userinfo credentials when a redirect changes the host or port. Redirects that keep both the host and port retain those credentials.

### HTTP client response-size limits

*OTP 29.0.6.*

`httpc` limits the total response header size to 10,240 bytes by default and also caps the response body. Use the `max_header_size` and `max_body_size` request options to override those limits. A `Content-Length` value must contain only digits.

## Parsing and composing URIs

### Five-digit URI port limit

*OTP 29.0.6.*

`uri_string:parse/1` and the `eldap` referral URL parser now reject port components longer than five digits, including any leading zeroes.

### Invalid URI character reporting

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `uri_string:parse/1` identifies the offending character in an error tuple. For example, `uri_string:parse("http://localhost/A|B")` returns `{error, invalid_uri, "|"}`.

### Invalid query input with Unicode encoding

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `uri_string:compose_query/2` returns `{error, invalid_input, Term}` for invalid input with either `{encoding, unicode}` or `{encoding, utf8}`.

## Using TCP, SCTP, and socket operations

### TCP keepalive and user timeout options

*OTP 28.3.*

`gen_tcp` supports `TCP_KEEPCNT`, `TCP_KEEPIDLE`, and `TCP_KEEPINTVL` to configure the number of keepalive probes, the idle time before probing, and the interval between probes. Both `gen_tcp` and `socket` support `TCP_USER_TIMEOUT` to limit how long transmitted data can remain unacknowledged.

### Batched socket messages

*OTP 29.0.*

The socket API supports `recvmmsg` and `sendmmsg` for receiving or sending multiple messages per call.

### IPv6 SCTP peeloff inherits socket options

*OTP 29.0.1.*

An IPv6 SCTP socket created by peeling off an association now inherits the parent socket's options.

### TCP option inheritance on accept

*OTP 29.0.2.*

Sockets accepted through the `gen_tcp_socket` backend now inherit the same listener options as sockets accepted through classic `gen_tcp`.

### TCP closure notification on send timeout

*OTP 29.0.4.*

When `send_timeout` is configured and `send_timeout_close` is `true`, a send timeout now delivers `{tcp_closed, Socket}`. Connection handlers can process that message through their usual socket-close path.

### TCP read-ahead default

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `gen_tcp` with the `socket` backend defaults to `{read_ahead, true}`. Set `{read_ahead, false}` explicitly to preserve the previous setting.

## Resolving DNS

### Per-call DNS resolver options

*OTP 28.1.*

Use `inet_res:gethostbyname/4`, `inet_res:getbyname/4`, or `inet_res:gethostbyaddr/3` to pass an option list that overrides resolver settings for that lookup.

### DNS error atoms and TSIG timestamps

*OTP 28.1.*

Update DNS error handlers to match the corrected atoms `notauth` and `notzone`. TSIG verification now checks the correct timestamp.

### DNS fallback to TCP

*OTP 29.0.3.*

The resolver retries over TCP when a UDP DNS response is truncated. DNS deployments that need to resolve these responses must allow TCP traffic to the resolver as well as UDP.

### DNS name decoding

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `inet_res` enforces a 255-octet DNS name limit and accepts compression pointers only to earlier positions in the message.

## Handling SNMP, Megaco, and ODBC data

### SNMP manager error responses

*OTP 29.0.1.*

`snmpm_usm:generate_outgoing_msg/5` can now form an error response for an unknown user or engine ID without crashing with `badmatch`.

### SNMP integer encoding limits

*OTP 29.0.6.*

The SNMP PDU decoder now accepts at most four bytes for `INTEGER`, five for `Counter32`, `Gauge32`/`Unsigned32`, and `TimeTicks`, and nine for `Counter64`. Check these encoded lengths when debugging rejected PDUs from an older peer.

### SNMP integer limits and decoder errors

*Source batch: 2026-10-erlang-otp-release-notes.*

`snmp_pdus` now applies each integer's BER byte limit to SNMPv3 headers, USM security parameters, and PDU metadata as well as varbinds. An oversized integer causes an exit, which `catch` returns as `{'EXIT', Reason}`, and the agent and manager count the discarded message in `snmpInASNParseErrs`.

### SNMPv3 reports for the discovery trigger user

*Source batch: 2026-10-erlang-otp-release-notes.*

When the username matches `trigger_username` and the engine ID is the agent's own, the SNMP agent returns `usmStatsUnknownUserNames`. For an unknown, nonempty engine ID with that username, it returns `usmStatsUnknownEngineIDs`.

### Megaco text decoder limits

*OTP 29.0.6.*

The Megaco text decoder caps each message at 100 KB and applies field-specific digit limits, such as 10 digits for `UINT32` and two for timer values.

### ODBC long-column buffer limit

*Source batch: 2026-09-erlang-otp-release-notes.*

The `max_long_column_size` option in `odbc-2.17.1` caps buffer allocation for long columns. [Option change](https://github.com/erlang/otp/pull/10297)
