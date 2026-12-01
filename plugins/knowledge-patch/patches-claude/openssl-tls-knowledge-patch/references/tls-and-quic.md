# TLS and QUIC

Parenthetical batch identifiers attribute guidance; applicable versions and
fix versions are stated in each entry.

## TLS negotiation and handshake compatibility

### Legacy SSL handshakes

OpenSSL 4.0 removes support for SSLv3 and for the SSLv2-format ClientHello. Peers that send an SSLv2-format hello must switch to a TLS-format ClientHello.

### TLS 1.3 groups and key shares (batch: 3.5.0)

The default supported-groups list prefers hybrid post-quantum KEM groups. Clients using the defaults offer two key shares in their initial ClientHello, `X25519MLKEM768` and `X25519`.

### Optional TLS signature algorithms (batch: 3.3.0)

Prefix an entry with `?` in `SignatureAlgorithms`, `ClientSignatureAlgorithms`, or the corresponding string-list setters. OpenSSL skips unknown entries with that prefix and still applies the list.

```ini
SignatureAlgorithms = ?ed25519:rsa_pss_rsae_sha256
```

### PSK-only TLS 1.3 resumption preference (batch: 3.3.0)

`SSL_OP_PREFER_NO_DHE_KEX` lets a TLS 1.3 server prefer PSK-only session resumption when both PSK-only and PSK-with-DHE modes are available.

### TLS 1.2 exporter context length (batch: 3.3.0)

TLS 1.2 keying material exporters now accept longer application contexts.

### ClientHello renegotiation signaling (batch: 3.4.0)

A TLS client configured with a minimum version above TLS 1.0 now sends an empty `renegotiation_info` extension in its initial ClientHello. Earlier releases signaled secure renegotiation for these connections with `TLS_EMPTY_RENEGOTIATION_INFO_SCSV`.

### TLS 1.3 integrity-only cipher suites (batch: 3.4.0)

`TLS_SHA256_SHA256` and `TLS_SHA384_SHA384` implement RFC 9150. They authenticate records while leaving payloads readable on the wire.

### Encrypted Client Hello

OpenSSL 4.0 adds RFC 9849 Encrypted Client Hello support. The source tree's `doc/designs/ech-api.md` describes the API.

### TLS SM2 schemes and hybrid group

OpenSSL 4.0 adds RFC 8998 support, including the `sm2sig_sm3` signature scheme and `curveSM2` key exchange group. It also supports the hybrid `curveSM2MLKEM768` group.

### TLS 1.2 named finite-field Diffie–Hellman groups

OpenSSL 4.0 adds RFC 7919 negotiation of named FFDHE groups to TLS 1.2.

### TLS GREASE (batch: 2026-10-openssl-openssl-release-notes)

OpenSSL 4.1.0 adds support for GREASE, which uses reserved TLS values to exercise peer handling of unknown protocol identifiers. [RFC 8701](https://datatracker.ietf.org/doc/html/rfc8701)

## Sessions and verification regressions

### Session timestamps and cache flushing with time_t (batch: 3.3.0, 3.4.0)

`SSL_SESSION_get_time_ex()` and `SSL_SESSION_set_time_ex()` use `time_t` and support dates past 2038 on 32-bit systems built with 64-bit time.

Use `SSL_CTX_flush_sessions_ex(ctx, cutoff)` with a `time_t` cutoff to flush expired sessions. OpenSSL deprecates `SSL_CTX_flush_sessions()` and the legacy `SSL_SESSION_get_time()` and `SSL_SESSION_set_time()` functions.

### OpenSSL 3.6.0 CRL and OCSP regressions

OpenSSL 3.6.1 restores the pre-3.6.0 handling of `X509_V_FLAG_CRL_CHECK_ALL` and fixes a stapling regression that caused TLS handshakes to fail between 3.6.0 servers and some clients.

## External QUIC stacks and API compatibility

### External QUIC handshakes, early data, and callback adapters (batch: 3.5-guide, 3.5.0)

OpenSSL 3.5 lets a third-party QUIC stack use libssl for the TLS 1.3 handshake. Register the callbacks with `SSL_set_quic_tls_cbs()` so the QUIC stack can carry the handshake messages in its own transport. [Callback API](https://docs.openssl.org/master/man3/SSL_set_quic_tls_cbs/)

The TLS integration for external QUIC stacks supports 0-RTT early data in 3.5.0.

QuicTLS, LibreSSL, wolfSSL, and AWS-LC implement the BoringSSL-style QUIC handshake API. A QUIC stack written for that API needs an adapter for OpenSSL 3.5's different callback interface. [QUIC API families](https://www.haproxy.com/blog/state-of-ssl-stacks#an-introduction-to-quic-and-how-it-relates-to-ssl-libraries) · [OpenSSL 3.5 compatibility](https://www.haproxy.com/blog/state-of-ssl-stacks#hopes)

### HAProxy limited QUIC with stock OpenSSL

HAProxy's `limited-quic` option enables server-side QUIC on the frontend with unpatched OpenSSL. This mode omits 0-RTT early data. [HAProxy recommendations](https://www.haproxy.com/blog/state-of-ssl-stacks#recommendations-for-haproxy-users)

## QUIC stream selection and connection setup

### Default stream selection on first I/O

The first `SSL_write()` on a client connection creates a client-initiated default stream. Calling `SSL_read()` first makes the client wait for a server-initiated stream, so for a protocol where the server replies on a client-initiated stream, write the request first. [Default stream mode](https://docs.openssl.org/3.3/man7/openssl-quic/#default-stream-mode)

### Explicit streams in default stream mode

Calling `SSL_new_stream()` or `SSL_accept_stream()` before a default stream is attached prevents the connection from ever creating one. If you keep default stream mode and also accept additional peer streams, change the incoming stream policy with `SSL_set_incoming_stream_policy()`. [Default stream mode](https://docs.openssl.org/3.3/man7/openssl-quic/#default-stream-mode)

### Selecting multi-stream mode before connecting

Set `SSL_DEFAULT_STREAM_MODE_NONE` before initiating the connection. In this mode, pass the stream `SSL *` returned by `SSL_new_stream()` or `SSL_accept_stream()` to stream operations such as `SSL_read()`, `SSL_write()`, and `SSL_get_stream_id()`. [Multi-stream mode](https://docs.openssl.org/3.3/man7/openssl-quic/#multi-stream-mode)

```c
#include <openssl/ssl.h>

/* conn is a configured QUIC client in blocking mode. */
SSL *connect_and_open_stream(SSL *conn)
{
    if (!SSL_set_default_stream_mode(conn, SSL_DEFAULT_STREAM_MODE_NONE))
        return NULL;
    if (SSL_connect(conn) != 1)
        return NULL;
    return SSL_new_stream(conn, 0);
}
```

### UDP transport and SSL blocking mode

On a QUIC connection, `SSL_set_fd()` wraps the UDP socket in a datagram BIO, and the socket must be nonblocking even when the SSL calls block. The SSL API defaults to blocking, so call `SSL_set_blocking_mode(conn, 0)` for nonblocking SSL calls. [BIO and blocking requirements](https://docs.openssl.org/3.3/man7/openssl-quic/#changes-to-existing-apis)

### Initial peer address

Set the destination with `SSL_set1_initial_peer_addr()` before starting an outgoing connection whenever the initial peer address cannot be autodetected. [Initial peer address](https://docs.openssl.org/3.3/man7/openssl-quic/#quic-specific-apis)

### TLS configuration on the 3.3 QUIC client

The client method sets the endpoint role, so connection setup can omit `SSL_set_connect_state()`, and the TLS version setters are ignored because the handshake uses TLS 1.3. Read-ahead setters are no-ops, and TLS early data, `SSL_MODE_AUTO_RETRY`, libssl async operations, and CCM cipher suites are unavailable on this client. [TLS API differences](https://docs.openssl.org/3.3/man7/openssl-quic/#changes-to-existing-apis)

### Server-side QUIC handshake workaround (batch: 3.5.0)

In 3.5.0, advance the handshake on a connection returned by `SSL_accept_connection()` with `SSL_do_handshake()`. Calling `SSL_accept()` on that connection returns an error.

## Datagram BIO integration

### Migration from buffered TLS BIOs

Replace `BIO_new_buffer_ssl_connect()` with `BIO_new_ssl_connect()`, which selects a datagram BIO for QUIC. Remove `BIO_f_buffer()` filters from the network BIO chain so it keeps datagram semantics. [BIO migration](https://docs.openssl.org/3.3/man7/openssl-quic/#considerations-for-existing-applications)

### Application-managed datagram BIOs

Use `BIO_s_dgram_pair()` when the application pumps datagrams between libssl and the network, or `BIO_s_dgram_mem()` for a unidirectional memory BIO. A custom BIO must implement nonblocking `BIO_sendmmsg()` and `BIO_recvmmsg()` and must expose read and write poll descriptors if the application wants blocking SSL calls. [Datagram BIO options](https://docs.openssl.org/3.3/man7/openssl-quic/#changes-to-existing-apis) · [Custom BIO requirements](https://docs.openssl.org/3.3/man7/openssl-quic/#considerations-for-existing-applications)

### Datagram pair truncation and address metadata

A datagram pair silently truncates oversized receives by default, so enable `BIO_dgram_set_no_trunc()` to detect undersized buffers. Use `BIO_dgram_set_caps()` to tell the other end whether it can exchange local or peer addresses with the datagrams. [Datagram BIO controls](https://docs.openssl.org/3.3/man7/openssl-quic/#quic-specific-apis)

## QUIC event loops, buffering, and shutdown

### QUIC idle timeout and stream availability (batch: 3.3.0)

Applications can configure the negotiated QUIC idle timeout and query how many additional streams the connection can currently open.

### QUIC event processing (batch: 3.3.0)

Applications that drive QUIC events from their own event loop can disable implicit event processing on QUIC SSL objects.

### QUIC stream write buffers (batch: 3.3.0)

Applications can query a QUIC stream’s write-buffer capacity and current usage when deciding how much more data to queue.

### QUIC polling (batch: 3.3.0)

OpenSSL adds limited support for nonblocking polling of both QUIC connection and stream objects.

### Stream backpressure and UDP readiness

For nonblocking stream I/O, `SSL_ERROR_WANT_READ` means the stream has no data available and `SSL_ERROR_WANT_WRITE` means its send buffer is full. For a pollable BIO, get the transport descriptors with `SSL_get_rpoll_descriptor()` and `SSL_get_wpoll_descriptor()`, wait in the directions requested by `SSL_net_read_desired()` and `SSL_net_write_desired()`, and call `SSL_handle_events()` on readiness. [I/O result semantics](https://docs.openssl.org/3.3/man7/openssl-quic/#changes-to-existing-apis) · [Application-driven event loop](https://docs.openssl.org/3.3/man7/openssl-quic/#application-driven-event-loops)

### Event deadlines and nonpollable transports

After each `SSL_handle_events()` or other SSL I/O call in an application-driven loop, refresh the deadline with `SSL_get_event_timeout()` and call `SSL_handle_events()` when it expires. With a nonpollable BIO, also move datagrams between the BIO and the network yourself and call `SSL_handle_events()` after making incoming datagrams available. [Application-driven event loop](https://docs.openssl.org/3.3/man7/openssl-quic/#application-driven-event-loops)

### Thread-assisted timeouts

Pass `OSSL_QUIC_client_thread_method()` to `SSL_CTX_new()` to have a background thread service QUIC timers while the application is idle. Continue to synchronize concurrent calls to the public SSL API on the same connection. [Thread-assisted mode](https://docs.openssl.org/3.3/man7/openssl-quic/#thread-assisted-mode)

### QUIC connection shutdown

A full `SSL_shutdown()` can take time to complete. `SSL_shutdown_ex()` lets the application supply a QUIC application error code and choose a faster shutdown that relaxes the RFC shutdown procedure. [Shutdown behavior](https://docs.openssl.org/3.3/man7/openssl-quic/#quic-specific-apis)

### Directional stream reset diagnostics

`SSL_stream_reset()` aborts the sending half with `RESET_STREAM`. For a peer-initiated abort, use `SSL_get_stream_read_state()` and `SSL_get_stream_read_error_code()` or their write-side equivalents to inspect the affected direction and the peer's application error code. [Stream state and errors](https://docs.openssl.org/3.3/man7/openssl-quic/#quic-specific-apis)

## DTLS listener support and operational limitations

### DTLS 1.3 (batch: 2026-10-openssl-openssl-release-notes)

OpenSSL 4.1.0 adds DTLS 1.3 support. See `ossl-guide-dtlsv13(7)` for the library guide. [RFC 9147](https://datatracker.ietf.org/doc/html/rfc9147)

### DTLS in the SSL listener API (batch: 2026-10-openssl-openssl-release-notes)

OpenSSL 4.1.0 lets applications accept DTLS connections through the SSL listener API.

### DTLS 1.3 retransmission after KeyUpdate (batch: 2026-10-openssl-openssl-release-notes)

In 4.1.0, receiving a DTLS 1.3 KeyUpdate drops other unacknowledged post-handshake records from the retransmission buffer. A lost `NewSessionTicket` can therefore go unrecovered. [Issue 32878](https://github.com/openssl/openssl/issues/32878)

### DTLS listener receive failures (batch: 2026-10-openssl-openssl-release-notes)

In 4.1.0, a permanent DTLS listener receive failure can surface as `SSL_ERROR_WANT_READ` on an accepted connection. Polling and subsequent accept calls may also miss the failure, leaving an event loop waiting indefinitely. [Issue 33277](https://github.com/openssl/openssl/issues/33277)

### DTLS listener nonblocking write errors (batch: 2026-10-openssl-openssl-release-notes)

In 4.1.0, a retryable write failure on a nonblocking connection accepted by a DTLS listener can return `SSL_ERROR_SYSCALL` where `SSL_ERROR_WANT_WRITE` is expected. Treating that result as fatal can close a usable connection. [Issue 33278](https://github.com/openssl/openssl/issues/33278)

### DTLS 1.3 handshake acknowledgments (batch: 2026-10-openssl-openssl-release-notes)

In 4.1.0, a DTLS 1.3 server may abort a valid handshake with an `unexpected_message` alert when an acknowledgment of the server's first flight arrives before the client's handshake response. This can surface after packet loss or while the client prepares its authentication response. [Issue 33242](https://github.com/openssl/openssl/issues/33242)
