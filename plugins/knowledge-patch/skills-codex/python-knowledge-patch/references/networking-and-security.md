# Networking and security

## Email addresses and IMAP authentication

### Strict address parsing compatibility (3.13.0)

`email.utils.parseaddr()` and `getaddresses()` reject more malformed input by default. Check `getattr(email.utils, "supports_strict_parsing", False)` before passing `strict=False` when supporting runtimes where the keyword may be unavailable.

### Email with non-ASCII mailboxes (whatsnew-3.15)

Email generators now raise an error if an address header contains a non-ASCII mailbox that the policy cannot serialize faithfully. Use an `EmailPolicy` with `utf8=True` for messages that will be sent through a transport supporting internationalized addresses.

### IMAP login error messages (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Exceptions raised by `imaplib.IMAP4.login()` carry text messages. Code reading an exception's message argument can use the string directly.

### IMAP capabilities after authentication (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`IMAP4.login()` and `IMAP4.authenticate()` now refresh the cached capabilities using the server response or a follow-up `CAPABILITY` query. Read `client.capabilities` after authentication for extensions that the server only advertises then.

## URLs, credentials, robots rules, and IP addresses

### File URL conversion (3.14.0)

Use `urllib.request.pathname2url(path, add_scheme=True)` to produce a complete file URL and `urllib.request.url2pathname(url, require_scheme=True)` to require its scheme on input. `url2pathname()` also accepts `resolve_host=True` to check the URL's host by name resolution.

### Absent and empty URL components (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Use `urlsplit(url, missing_as_none=True)` or `urlparse(url, missing_as_none=True)` to distinguish an absent query or fragment from an explicitly empty one. Pass `keep_empty=True` to `urlunsplit()` or `urlunparse()` to preserve delimiters for empty components when rebuilding the URL.

### URL schemes in HTTP credential matching (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`urllib.request.HTTPPasswordMgr` matches credentials registered for a URL with an explicit scheme only against that scheme. Entries registered without a scheme can still match any scheme.

### Robots rules when retrieval fails (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`urllib.robotparser` supports RFC 9309 and now disallows access when network or server errors make `robots.txt` unreachable. When matching rules it preserves a trailing `?` and distinguishes literal query delimiters from percent-encoded characters.

### Scoped IPv6 addresses in expanded form (2026-10-python-release-notes-1)

`IPv6Address.exploded` and `IPv6Interface.exploded` now expand addresses with a scope ID and preserve the scope in the result.

## HTTP response configuration

### Static HTTP response headers and types (whatsnew-3.15)

`SimpleHTTPRequestHandler` accepts `extra_response_headers=` and exposes `default_content_type` for files with unknown extensions. The CLI exposes both controls, as in `python -m http.server -H 'Cache-Control: no-store' --content-type application/octet-stream`.

### HTTP response limits (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`HTTPConnection` and `HTTPSConnection` accept `max_response_headers=`, which caps both response headers and chunked trailer lines at 100 by default. For example, `HTTPSConnection('example.org', max_response_headers=200)` raises those caps while the interim response limit stays at 100.

## Cookie files and policy

### Session cookies in curl and Wget files (2026-10-python-release-notes-1)

`http.cookiejar.MozillaCookieJar` now recognizes `0` in the expiration field as the session-cookie marker used in curl and Wget cookie files.

### Cookies with negative versions (2026-10-python-release-notes-2)

`http.cookiejar.DefaultCookiePolicy` now ignores cookies whose `Version` attribute is negative.

## TLS negotiation, authentication, and trust

### TLS negotiation settings (whatsnew-3.15)

Use `SSLContext.set_ciphersuites()` for TLS 1.3 and `SSLContext.set_ciphers()` for TLS 1.2 and earlier. Use `SSLContext.set_groups()` to configure multiple key-agreement groups and key shares, `SSLContext.get_groups()` to list available groups for the configured TLS versions with OpenSSL 3.5 or later, and `SSLSocket.group()` to inspect the negotiated group with OpenSSL 3.2 or later.

### TLS signature algorithms (whatsnew-3.15)

`SSLContext.set_client_sigalgs()` controls certificate-based client authentication algorithms, and `set_server_sigalgs()` controls the server handshake signature algorithms. `ssl.get_sigalgs()` lists available algorithms with OpenSSL 3.4 or later, and `SSLSocket.client_sigalg()` and `.server_sigalg()` report negotiated algorithms with OpenSSL 3.5 or later.

### TLS distrust of compromised intermediate CA keys (2026-10-python-release-notes-2)

`ssl` rejects certificate chains containing an intermediate CA key on its built-in denylist. The check matches the SHA-256 digest of `SubjectPublicKeyInfo`, so it also rejects cross-signed certificates that reuse those keys.

### Client certificate chains after TLS session resumption (2026-10-python-release-notes-2)

On a TLS server, `ssl.SSLSocket.get_unverified_chain()` returns the client certificate when the session was resumed from a ticket. It returns `[]` if the client supplied no certificate.
