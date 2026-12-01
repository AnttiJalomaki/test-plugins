# Networking, Crypto, and Processes

Select guidance by topic; release attributions identify when each change applies.

## cURL setup and capabilities

### Minimum libcurl version

PHP 8.4 requires libcurl 7.61.0 or later to build the cURL extension.

### cURL multi timeout validation (8.4-migration)

`curl_multi_select()` now throws `ValueError` when the timeout is below zero or above `PHP_INT_MAX`.

### cURL feature detection (8.4.0)

`curl_version()['feature_list']` maps feature names to booleans. Known but unsupported features appear with the value `false`.

### cURL HTTP/3 version requirements (8.4.0)

`CURLOPT_HTTP_VERSION` accepts `CURL_HTTP_VERSION_3` with libcurl 7.66 or later and `CURL_HTTP_VERSION_3ONLY` with libcurl 7.88 or later.

### cURL response compression on Windows

Windows builds gain Brotli and Zstandard support in PHP 8.3.31, 8.4.21, and 8.5.6. Setting `CURLOPT_ENCODING` to `''` lets libcurl advertise and decode the encodings enabled in the build.

### Clearing cURL credentials

PHP 8.3.22 fixes how the cURL extension passes `null` for `CURLOPT_USERPWD`, `CURLOPT_USERNAME`, and `CURLOPT_PASSWORD`. Use `null` to clear the relevant option on a reused handle without setting empty credentials.

### Persistent cURL share handles (8.5.0)

A cURL share handle can persist across PHP requests so transfers in later requests can reuse connections.

## cURL callbacks and request bodies

### cURL callback errors (2026-11-php-release-notes)

Exceptions from cURL callbacks now abort the request. An unexpected integer returned by a `CURLOPT_READFUNCTION` callback raises `ValueError`.

### cURL pre-request callback (8.4.0)

`CURLOPT_PREREQFUNCTION` runs after the connection is established and before cURL sends the request. Return `CURL_PREREQFUNC_OK` to proceed or `CURL_PREREQFUNC_ABORT` to stop the request.

### cURL debug callback (8.4.0)

`CURLOPT_DEBUGFUNCTION` takes a callback that receives a `CurlHandle`, an integer message type such as `CURLINFO_HEADER_OUT`, and the message string. Leave the separate `CURLINFO_HEADER_OUT` option unset on handles that use this callback.

### Rewinding streamed cURL request bodies (2026-11-php-release-notes)

Register `CURLOPT_SEEKFUNCTION` to let cURL rewind a streamed body for redirects, multi-pass authentication, or retries on reused connections. Return `CURL_SEEKFUNC_OK`, `CURL_SEEKFUNC_FAIL`, or `CURL_SEEKFUNC_CANTSEEK` to report the outcome.

### cURL transfer progress

PHP 8.2 adds `CURLOPT_XFERINFOFUNCTION`. Set `CURLOPT_NOPROGRESS` to `false` and register a callback that takes the handle, download total, downloaded bytes, upload total, and uploaded bytes. Return `0` to continue or a nonzero value to abort.

### Large cURL uploads (8.5.0)

Set `CURLOPT_INFILESIZE_LARGE` for upload sizes that can exceed the signed 32-bit limit imposed by `CURLOPT_INFILESIZE` on some systems, including some 64-bit systems.

## cURL transfer timing and diagnostics

### cURL request send time (8.4.0)

With libcurl 8.10.0 or later, `curl_getinfo()` reports `posttransfer_time_us`, the elapsed microseconds from the start until the last byte is sent, summed across followed redirects. Read the value directly with `curl_getinfo($handle, CURLINFO_POSTTRANSFER_TIME_T)`.

### cURL transfer diagnostics (8.5.0)

In `curl_getinfo()`, `CURLINFO_USED_PROXY` reports zero or nonzero with libcurl 8.7.0 or later. `CURLINFO_HTTPAUTH_USED` and `CURLINFO_PROXYAUTH_USED` report `CURLAUTH_*` bitmasks with libcurl 8.12.0 or later, and the same three results are available under the array keys `used_proxy`, `httpauth_used`, and `proxyauth_used`.

### cURL connection and queue information (8.5.0)

`curl_getinfo()` accepts `CURLINFO_CONN_ID` with libcurl 8.2.0 or later, also available under the array key `conn_id`. With libcurl 8.6.0 or later, pass `CURLINFO_QUEUE_TIME_T` to read the time spent in the connection queue in microseconds.

### cURL delivered size (2026-11-php-release-notes)

With libcurl 8.20.0 or later, pass `CURLINFO_SIZE_DELIVERED` to `curl_getinfo()` to retrieve the delivered size.

## Keys, signing, and password hashing

### OpenSSL shared-secret length (8.5-migration)

The `key_length` parameter to `openssl_pkey_derive()` is deprecated because it can be ignored or truncate the shared secret. Omit it to derive the full secret.

### RSA PKCS#1 decryption builds

The PHP 8.2.20 and 8.3.8 release notes require OpenSSL with implicit rejection for safe use of `openssl_private_decrypt()` with `OPENSSL_PKCS1_PADDING`. OpenSSL 3.2 includes it, and some distributions backport it to older builds.

### OpenSSL 4 compatibility

PHP 8.2.31 includes OpenSSL 4.0 compatibility fixes. Use PHP 8.2.31 or later on the 8.2 branch when building against OpenSSL 4.0.

### OpenSSL Curve25519 and Curve448 keys (8.4.0)

`openssl_pkey_new()` and `openssl_pkey_get_details()` recognize the key fields `x25519`, `ed25519`, `x448`, and `ed448`. `openssl_sign()` and `openssl_verify()` support Ed25519 and Ed448 keys.

### OpenSSL-backed Argon2 hashing (8.4.0)

OpenSSL-backed Argon2 password hashing requires a non-thread-safe PHP build and OpenSSL 3.2 or later.

### RSA encryption digest selection

In PHP 8.5, `openssl_public_encrypt()` and `openssl_private_decrypt()` accept the `digest_algo` argument. When using `OPENSSL_PKCS1_OAEP_PADDING`, pass the same digest, such as `digest_algo: 'sha256'`, to both calls.

### OpenSSL RSA-PSS salt length (2026-11-php-release-notes)

`openssl_sign()` and `openssl_verify()` accept a `salt_length` argument for RSA-PSS. Use the `OPENSSL_RSA_PSS_SALTLEN_*` constants to select a salt-length policy.

### Sodium library capabilities (2026-11-php-release-notes)

PHP exposes X-Wing and ML-KEM768 KEM support with libsodium 1.0.22 and IPcrypt and XOF support with libsodium 1.0.21. Password hashing argument-validation failures now throw `ValueError` in place of `SodiumException`.

## TLS and S/MIME

### S/MIME content types

PHP 8.3 adds `OPENSSL_CMS_OLDMIMETYPE` to select legacy MIME types for CMS output and `PKCS7_NOOLDMIMETYPE` to select the newer MIME types for PKCS#7 output.

### TLS session resumption and external PSKs (2026-11-php-release-notes)

TLS streams support session resumption with `Openssl\Session` and external pre-shared keys with `Openssl\Psk`. Each has corresponding stream context configuration.

### TLS 1.3 early data (2026-11-php-release-notes)

The TLS stream context accepts `early_data`, `max_early_data`, and `early_data_cb` for TLS 1.3 early data (0-RTT).

### Nonblocking TLS status (2026-11-php-release-notes)

The stream crypto status can expose OpenSSL's `WANT_READ` and `WANT_WRITE` states for a handshake or operation that needs the corresponding I/O readiness.

## Socket configuration and addressing

### Listening socket backlog

In PHP 8.4, `socket_create_listen()` defaults its backlog to `SOMAXCONN`. Pass the backlog explicitly if the application requires a fixed value.

### Socket creation flags

PHP 8.4 supports `SOCK_NONBLOCK` and `SOCK_CLOEXEC` in the type argument to `socket_create()` and `socket_create_pair()` where supported by the platform. For example, `socket_create(AF_UNIX, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0)` creates a nonblocking socket with close-on-exec set.

### TCP keepalive tuning

PHP 8.2 exposes `TCP_KEEPALIVE`, `TCP_KEEPIDLE`, `TCP_KEEPINTVL`, and `TCP_KEEPCNT` where the platform supports them. Enable `SO_KEEPALIVE` and use the available TCP options to tune idle time, probe interval, and probe count.

### Linux TCP acknowledgment timeout (2026-11-php-release-notes)

Set `TCP_USER_TIMEOUT` at `SOL_TCP` with `socket_set_option()` to limit how long transmitted data can remain unacknowledged, in milliseconds.

### Socket address lookup (2026-11-php-release-notes)

`socket_addrinfo_lookup()` supports `AF_UNSPEC` for the Internet address families and can report the lookup error code through a new optional parameter.

### Socket stream options (2026-11-php-release-notes)

The `socket` context accepts `so_rcvbuf` and `so_sndbuf` in bytes, plus `so_keepalive`, `tcp_keepidle`, `tcp_keepintvl`, `tcp_keepcnt`, `so_reuseaddr`, and `so_linger`. For example, use `stream_context_create(['socket' => ['so_keepalive' => true, 'tcp_keepidle' => 60]])`.

## HTTP streams and URI handling

### Objects in query strings (2026-11-php-release-notes)

`http_build_query()` deprecates passing an object as the data argument and treating nested object values as arrays. Convert the relevant objects with `get_object_vars()` before encoding the query.

### HTTP 308 redirects in streams

In PHP 8.1.20, the HTTP stream wrapper preserves `POST` and `PATCH` methods when following a 308 redirect.

### HTTP stream completion notifications

PHP 8.3 emits `STREAM_NOTIFY_COMPLETED` for HTTP streams. Handle that event in a stream context's `notification` callback when the application needs to detect transfer completion.

### Built-in URI support (8.5.0)

The URI extension is always enabled and handles RFC 3986 URIs and WHATWG URLs.

### URI and host classification (2026-11-php-release-notes)

Use `Uri\Rfc3986\Uri::getUriType()` for URI classification and `Uri\WhatWg\Url::isSpecialScheme()` for WHATWG special schemes. Both classes expose `getHostType()`.

### RFC 3986 URI construction (2026-11-php-release-notes)

The URI extension adds `Uri\Rfc3986\UriBuilder` for constructing RFC 3986 URIs.

## LDAP

### LDAP wallet and synchronous extended operations (8.4-migration)

Passing more than two arguments to `ldap_connect()` is deprecated. Use `ldap_connect_wallet()` for those calls and `ldap_exop_sync()` for calls that pass more than four arguments to `ldap_exop()`.

### LDAP wallet connections (8.5-migration)

Oracle wallet connections through `ldap_connect_wallet()` or the wallet overload of `ldap_connect()` are deprecated, along with the associated `GSLC_SSL_*` constants.

### Global LDAP options

In PHP 8.5, pass `null` as the connection to read a global LDAP option, as in `ldap_get_option(null, LDAP_OPT_PROTOCOL_VERSION, $version)`.

### LDAP trust configuration

PHP 8.3.22 restores `ldap_start_tls()` handling of `TLS_CACERT` from `ldaprc`. Deployments using this file can keep the CA path there.

## Processes and signals

### PCNTL signal masks and waits (8.4-migration)

`pcntl_sigprocmask()`, `pcntl_sigwaitinfo()`, and `pcntl_sigtimedwait()` now consistently return `false` on operation failure, throw `TypeError` for non-integer signal entries, and throw `ValueError` for invalid signal numbers or empty signal lists, except that an empty list is valid with `SIG_SETMASK`. `pcntl_sigprocmask()` also rejects modes other than `SIG_BLOCK`, `SIG_UNBLOCK`, and `SIG_SETMASK`, and `pcntl_sigtimedwait()` rejects negative seconds, nanoseconds outside 0–1,000,000,000, and a timeout with both components zero.

### PCNTL execution arguments (2026-11-php-release-notes)

`pcntl_exec()` throws `ValueError` when `$args` is not a list array. Supply arguments in sequential numeric order.

## Mail transport

### Sendmail transport failures (8.5.0)

When the sendmail transport reports an error or the process terminates unexpectedly, `mail()` emits a warning and returns `false`.

### Mail line-ending compatibility

PHP 8.2.4 adds `mail.mixed_lf_and_crlf`. Set `mail.mixed_lf_and_crlf = On` if the mail transport requires PHP's legacy mix of LF and CRLF line endings.

## SNMP

### SNMPv3 privacy protocols (2026-11-php-release-notes)

SNMPv3 accepts AES192, AES192C, AES256, and AES256C when the underlying library supports them.

### SNMP MIB and output options (2026-11-php-release-notes)

Use `snmp_init_mib()` to reset the MIB tree. Use `snmp_set_mib_option()`, `snmp_set_output_option()`, and `snmp_set_string_output_format()` for parsing and output controls, or `SNMP::setOidOutputFormat()` and `SNMP::setStringOutputFormat()` for formatting on an SNMP instance.
