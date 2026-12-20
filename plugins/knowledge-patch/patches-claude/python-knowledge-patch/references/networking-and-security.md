# Networking and security

## URLs and IP addresses

### Converting paths and complete file URLs
Version boundary: Added in 3.14.0b1

Use `add_scheme=True` with `urllib.request.pathname2url()` to produce a complete `file:` URL and `require_scheme=True` with `url2pathname()` to read it back.

```python
from urllib.request import pathname2url, url2pathname

url = pathname2url("/etc/hosts", add_scheme=True)  # On POSIX, file:///etc/hosts
assert url2pathname(url, require_scheme=True) == "/etc/hosts"
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Empty and missing URI components

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0a6

Pass `missing_as_none=True` to `urlparse()`, `urlsplit()`, or `urldefrag()` to distinguish a missing component from an explicitly empty one. Pass `keep_empty=True` to `urlunparse()` or `urlunsplit()` to preserve empty components when rebuilding the URI.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Scope IDs in expanded IPv6 addresses
Version boundary: Changed in 3.15.1

`IPv6Address.exploded` and `IPv6Interface.exploded` now support addresses with a scope ID and preserve it in the returned string.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## HTTP credentials, tunnels, and cookies

### URL schemes in HTTP password lookups
Version boundary: Changed in 3.15.0rc2

`urllib.request.HTTPPasswordMgr` matches credentials by URL scheme as well as URI. Credentials stored for an HTTPS URL no longer match HTTP, while entries registered without a scheme still match any scheme.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### HTTP Digest proxy authentication
Version boundary: Changed in 3.15.3

`urllib.request.ProxyDigestAuthHandler` looks up credentials by the proxy’s authority and raises `HTTPError` with status `407` if proxy authentication fails. Both it and `HTTPDigestAuthHandler` use the first Digest challenge across all corresponding authentication headers, including headers with multiple challenges.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### HTTP tunnel header values
Version boundary: Changed in 3.15.1

`http.client.HTTPConnection.set_tunnel()` again accepts non-string header values such as integers or `None`. They are converted with `str()` when the request is sent.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Session cookies from curl and Wget
Version boundary: Changed in 3.15.1

`http.cookiejar.MozillaCookieJar` now reads session cookies written by curl and Wget, which use `0` in the expiration field.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## TLS configuration and certificates

### TLS key agreement groups
Version boundary: Added in 3.15

`ssl.SSLContext.set_groups()` accepts multiple key agreement groups, including finite-field and post-quantum groups as well as ECDH curves. It can also control which key shares the context sends in the TLS handshake.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Distrusted intermediate CA keys
Version boundary: Changed in 3.15.2

`ssl` rejects TLS certificate chains that contain a distrusted eMudhra intermediate CA public key, including cross-signed certificates that reuse that key. Removing trust is primarily the job of the platform root store, with the built-in denylist serving as a last line of defense until the update reaches the trust store in use.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Client certificates after TLS session resumption
Version boundary: Changed in 3.15.2

On the server side, `ssl.SSLSocket.get_unverified_chain()` returns the client’s certificate when the session was resumed from a session ticket. It returns an empty list when the client sent no certificate.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## IMAP

### IMAP capabilities after authentication
Version boundary: Changed in 3.15.0b4

`imaplib` refreshes its cached capabilities after a successful `login()` or `authenticate()`, using the server’s `CAPABILITY` response or querying the server when it sends none. It also uses capabilities advertised in the greeting.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Assignments to IMAP4.file
Version boundary: Deprecated in 3.15

Changing `imaplib.IMAP4.file` leaves the current file open and is deprecated, with removal scheduled for 3.19. `read()` and `readline()` stopped using the property in 3.14.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Hash constructors

### Initial data in hashlib constructors
Version boundary: Deprecated in 3.15

The `string=` keyword for initial data in `hashlib` constructors is deprecated and scheduled for removal in 3.19. Pass the initial data positionally for compatibility with backends that handled `string=` inconsistently before 3.13.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>
