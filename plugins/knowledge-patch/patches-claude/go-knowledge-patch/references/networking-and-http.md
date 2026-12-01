# Networking and HTTP

## DNS, addresses, and sockets

### Inspectable DNS failures

(1.23.0) `net.DNSError` now wraps timeout and cancellation causes, so callers can use checks such as `errors.Is(err, context.DeadlineExceeded)` or `errors.Is(err, context.Canceled)`.

### EDNS0 compatibility

(1.23.0) Set `GODEBUG=netedns0=0` to omit the EDNS0 additional record from DNS requests when a resolver fails to handle it.

### IP-like names in MX records

(1.25.0) `net.LookupMX` and `(*net.Resolver).LookupMX` now return DNS names that look like IP addresses as well as other domain names.

### IPv4 address comparison in `netip`

(1.23.0) `reflect.DeepEqual` now distinguishes an IPv4 `netip.Addr` from its IPv4-mapped IPv6 form, matching `==` and `Addr.Compare`.

### Multipath TCP listeners

(1.24.0) `net.ListenConfig` now uses Multipath TCP by default on systems that support it, currently Linux.

### Windows socket options

(1.23.0) `syscall.GetsockoptInt` is now supported on Windows, where `syscall.WSAENOPROTOOPT` is also defined.

### Windows socket support

(1.25.0) On Windows, `net.ListenMulticastUDP` accepts IPv6 addresses. `net.FileConn`, `net.FilePacketConn`, and `net.FileListener` now convert socket files to network objects, and the corresponding `File` methods convert supported connections and listeners back to files.

## Server routing, file responses, and proxies

### Reverse proxy request rewriting

(1.26.0) `httputil.ReverseProxy.Director` is deprecated. Use `ReverseProxy.Rewrite` to inspect the original request and modify the outbound request after hop-by-hop headers have been removed.

### ServeMux trailing-slash redirects

(1.26.0) `http.ServeMux` now uses 307 Temporary Redirect for trailing-slash redirects, preserving the request method when a client follows the redirect.

### Headers on file-serving errors

(1.23.0) `http.ServeContent`, `http.ServeFile`, and `http.ServeFileFS` strip `Cache-Control`, `Content-Encoding`, `ETag`, and `Last-Modified` when serving an error. Set `GODEBUG=httpservecontentkeepheaders=1` to preserve those headers for middleware that depends on them.

## HTTP clients, URLs, and connection reuse

### Colons in URL hosts

(1.26.0) `url.Parse` now rejects malformed hosts such as `http://::1/` and `http://localhost:80:80/`. Write IPv6 literals with brackets, as in `http://[::1]/`, or set `GODEBUG=urlstrictcolons=0` for temporary compatibility.

### HTTP client cookie scope

(1.26.0) When `http.Request.Host` is set, `http.Client` uses that host for cookie jar lookups and updates, even if the request URL points to a different connection address.

### Explicit HTTP client connections

(1.26.0) Use `(*http.Transport).NewClientConn` when you need to open a connection and manage it yourself. `Transport.RoundTrip` continues to manage pooled connections.

### HTTP/1 response body draining

(1.27.0) Closing an HTTP/1 response body now drains a bounded amount of unread content so the client can reuse the connection. Set `http.Transport.DisableKeepAlives` to `true` when connection reuse is unwanted.

### HTTP informational response limits

(1.24.0) `http.Transport` now applies `MaxResponseHeaderBytes` to the cumulative size of 1xx responses. A request with a `ClientTrace.Got1xxResponse` hook can receive any number of informational responses, and the hook can return an error to abort the request.

## HTTP/2 and TLS connection integration

### Cleartext HTTP/2

(1.24.0) Set `http.Server.Protocols` to allow unencrypted HTTP/2, optionally alongside HTTP/1 on the same port. On a client, enable only `UnencryptedHTTP2` in `http.Transport.Protocols` to use prior-knowledge HTTP/2 for `http://` URLs.

### HTTP/2 stream limits

(1.26.0) Set `http.HTTP2Config.StrictMaxConcurrentRequests` to `true` to wait for a stream slot when an existing HTTP/2 connection reaches its limit.

### HTTP/2 client priority signals

(1.27.0) The HTTP/2 server now honors RFC 9218 client priority signals when scheduling streams.

### ALPN on custom TLS connections

(1.27.0) Custom TLS connections supplied to `net/http` can participate in ALPN negotiation by exposing a `ConnectionState() tls.ConnectionState` method.

## HTTP testing

### Hostnames in HTTP tests

(1.26.0) The client from `httptest.Server.Client()` sends requests for `example.com` and its subdomains to the test server. This lets tests use those hostnames directly in request URLs.

### In-memory HTTP test servers

(1.27) Use `httptest.NewTestServer` for HTTP tests inside a `testing/synctest` bubble. It runs on an in-memory fake network.
