# Networking and security

## Network clients and addresses

### URL schemes in HTTP password lookups
Version boundary: Changed in 3.15.0rc2

`urllib.request.HTTPPasswordMgr` matches credentials by URL scheme as well as URI. Credentials stored for an HTTPS URL no longer match HTTP, while entries registered without a scheme still match any scheme.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### HTTP tunnel header values
Version boundary: Changed in 3.15.1

`http.client.HTTPConnection.set_tunnel()` again accepts non-string header values such as integers or `None`. They are converted with `str()` when the request is sent.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Session cookies from curl and Wget
Version boundary: Changed in 3.15.1

`http.cookiejar.MozillaCookieJar` now reads session cookies written by curl and Wget, which use `0` in the expiration field.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### IMAP capabilities after authentication
Version boundary: Changed in 3.15.0b4

`imaplib` refreshes its cached capabilities after a successful `login()` or `authenticate()`, using the server’s `CAPABILITY` response or querying the server when it sends none. It also uses capabilities advertised in the greeting.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Scope IDs in expanded IPv6 addresses
Version boundary: Changed in 3.15.1

`IPv6Address.exploded` and `IPv6Interface.exploded` now support addresses with a scope ID and preserve it in the returned string.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## TLS certificate chains

### Distrusted intermediate CA keys
Version boundary: Changed in 3.15.2

`ssl` rejects TLS certificate chains that contain a distrusted eMudhra intermediate CA public key, including cross-signed certificates that reuse that key. Removing trust is primarily the job of the platform root store, with the built-in denylist serving as a last line of defense until the update reaches the trust store in use.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Client certificates after TLS session resumption
Version boundary: Changed in 3.15.2

On the server side, `ssl.SSLSocket.get_unverified_chain()` returns the client’s certificate when the session was resumed from a session ticket. It returns an empty list when the client sent no certificate.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## 3.15.0b3 (2026-06-23)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

### Empty and missing URI components
Version boundary: Added in 3.15.0a6

Pass `missing_as_none=True` to `urlparse()`, `urlsplit()`, or `urldefrag()` to distinguish a missing component from an explicitly empty one. Pass `keep_empty=True` to `urlunparse()` or `urlunsplit()` to preserve empty components when rebuilding the URI.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
