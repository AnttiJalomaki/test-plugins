# Networking, Crypto, Patterns, and I/O

## cURL requests, callbacks, and diagnostics

### cURL multi timeout validation (8.4-migration)

`curl_multi_select()` now throws `ValueError` when the timeout is below zero or above `PHP_INT_MAX`.

### cURL callback errors (2026-11-php-release-notes)

Exceptions from cURL callbacks now abort the request. An unexpected integer returned by a `CURLOPT_READFUNCTION` callback raises `ValueError`.

### cURL feature detection (8.4.0)

`curl_version()['feature_list']` maps feature names to booleans. Known but unsupported features appear with the value `false`.

### cURL HTTP/3 version requirements (8.4.0)

`CURLOPT_HTTP_VERSION` accepts `CURL_HTTP_VERSION_3` with libcurl 7.66 or later and `CURL_HTTP_VERSION_3ONLY` with libcurl 7.88 or later.

### cURL response compression on Windows

Windows builds gain Brotli and Zstandard support in PHP 8.3.31, 8.4.21, and 8.5.6. Setting `CURLOPT_ENCODING` to `''` lets libcurl advertise and decode the encodings enabled in the build.

### cURL pre-request callback (8.4.0)

`CURLOPT_PREREQFUNCTION` runs after the connection is established and before cURL sends the request. Return `CURL_PREREQFUNC_OK` to proceed or `CURL_PREREQFUNC_ABORT` to stop the request.

### cURL debug callback (8.4.0)

`CURLOPT_DEBUGFUNCTION` takes a callback that receives a `CurlHandle`, an integer message type such as `CURLINFO_HEADER_OUT`, and the message string. Leave the separate `CURLINFO_HEADER_OUT` option unset on handles that use this callback.

### cURL transfer progress

PHP 8.2 adds `CURLOPT_XFERINFOFUNCTION`. Set `CURLOPT_NOPROGRESS` to `false` and register a callback that takes the handle, download total, downloaded bytes, upload total, and uploaded bytes. Return `0` to continue or a nonzero value to abort.

### Rewinding streamed cURL request bodies (2026-11-php-release-notes)

Register `CURLOPT_SEEKFUNCTION` to let cURL rewind a streamed body for redirects, multi-pass authentication, or retries on reused connections. Return `CURL_SEEKFUNC_OK`, `CURL_SEEKFUNC_FAIL`, or `CURL_SEEKFUNC_CANTSEEK` to report the outcome.

### Clearing cURL credentials

PHP 8.3.22 fixes how the cURL extension passes `null` for `CURLOPT_USERPWD`, `CURLOPT_USERNAME`, and `CURLOPT_PASSWORD`. Use `null` to clear the relevant option on a reused handle without setting empty credentials.

### Persistent cURL share handles (8.5.0)

A cURL share handle can persist across PHP requests so transfers in later requests can reuse connections.

### Large cURL uploads (8.5.0)

Set `CURLOPT_INFILESIZE_LARGE` for upload sizes that can exceed the signed 32-bit limit imposed by `CURLOPT_INFILESIZE` on some systems, including some 64-bit systems.

### cURL request send time (8.4.0)

With libcurl 8.10.0 or later, `curl_getinfo()` reports `posttransfer_time_us`, the elapsed microseconds from the start until the last byte is sent, summed across followed redirects. Read the value directly with `curl_getinfo($handle, CURLINFO_POSTTRANSFER_TIME_T)`.

### cURL transfer diagnostics (8.5.0)

In `curl_getinfo()`, `CURLINFO_USED_PROXY` reports zero or nonzero with libcurl 8.7.0 or later. `CURLINFO_HTTPAUTH_USED` and `CURLINFO_PROXYAUTH_USED` report `CURLAUTH_*` bitmasks with libcurl 8.12.0 or later, and the same three results are available under the array keys `used_proxy`, `httpauth_used`, and `proxyauth_used`.

### cURL connection and queue information (8.5.0)

`curl_getinfo()` accepts `CURLINFO_CONN_ID` with libcurl 8.2.0 or later, also available under the array key `conn_id`. With libcurl 8.6.0 or later, pass `CURLINFO_QUEUE_TIME_T` to read the time spent in the connection queue in microseconds.

### cURL delivered size (2026-11-php-release-notes)

With libcurl 8.20.0 or later, pass `CURLINFO_SIZE_DELIVERED` to `curl_getinfo()` to retrieve the delivered size.

## OpenSSL, TLS, and Sodium

### OpenSSL shared-secret length (8.5-migration)

The `key_length` parameter to `openssl_pkey_derive()` is deprecated because it can be ignored or truncate the shared secret. Omit it to derive the full secret.

### RSA PKCS#1 decryption builds

The PHP 8.2.20 and 8.3.8 release notes require OpenSSL with implicit rejection for safe use of `openssl_private_decrypt()` with `OPENSSL_PKCS1_PADDING`. OpenSSL 3.2 includes it, and some distributions backport it to older builds.

### OpenSSL 4 compatibility

PHP 8.2.31 includes OpenSSL 4.0 compatibility fixes. Use PHP 8.2.31 or later on the 8.2 branch when building against OpenSSL 4.0.

### RSA encryption digest selection

In PHP 8.5, `openssl_public_encrypt()` and `openssl_private_decrypt()` accept the `digest_algo` argument. When using `OPENSSL_PKCS1_OAEP_PADDING`, pass the same digest, such as `digest_algo: 'sha256'`, to both calls.

### OpenSSL RSA-PSS salt length (2026-11-php-release-notes)

`openssl_sign()` and `openssl_verify()` accept a `salt_length` argument for RSA-PSS. Use the `OPENSSL_RSA_PSS_SALTLEN_*` constants to select a salt-length policy.

### OpenSSL Curve25519 and Curve448 keys (8.4.0)

`openssl_pkey_new()` and `openssl_pkey_get_details()` recognize the key fields `x25519`, `ed25519`, `x448`, and `ed448`. `openssl_sign()` and `openssl_verify()` support Ed25519 and Ed448 keys.

### OpenSSL-backed Argon2 hashing (8.4.0)

OpenSSL-backed Argon2 password hashing requires a non-thread-safe PHP build and OpenSSL 3.2 or later.

### S/MIME content types

PHP 8.3 adds `OPENSSL_CMS_OLDMIMETYPE` to select legacy MIME types for CMS output and `PKCS7_NOOLDMIMETYPE` to select the newer MIME types for PKCS#7 output.

### TLS session resumption and external PSKs (2026-11-php-release-notes)

TLS streams support session resumption with `Openssl\Session` and external pre-shared keys with `Openssl\Psk`. Each has corresponding stream context configuration.

### TLS 1.3 early data (2026-11-php-release-notes)

The TLS stream context accepts `early_data`, `max_early_data`, and `early_data_cb` for TLS 1.3 early data (0-RTT).

### Nonblocking TLS status (2026-11-php-release-notes)

The stream crypto status can expose OpenSSL's `WANT_READ` and `WANT_WRITE` states for a handshake or operation that needs the corresponding I/O readiness.

### Sodium library capabilities (2026-11-php-release-notes)

PHP exposes X-Wing and ML-KEM768 KEM support with libsodium 1.0.22 and IPcrypt and XOF support with libsodium 1.0.21. Password hashing argument-validation failures now throw `ValueError` in place of `SodiumException`.

## Regular expressions

### PCRE open lower bounds (8.4-migration)

Bundled PCRE2 10.44 parses `{,3}` as a quantifier with a lower bound of zero. Escape the braces in patterns that need to match that text literally.

### PCRE brace spacing and capture names (8.4.0)

Bundled PCRE2 10.44 accepts spaces inside braces in Perl-compatible constructs such as `a{ 2,3 }` and raises the limit on named capture group names from 32 to 128.

### PCRE lookaround patterns (8.5-migration)

PCRE is now compiled without `PCRE2_EXTRA_ALLOW_LOOKAROUND_BSK`, so patterns that use `\K` inside a lookaround are rejected.

### Byte matching in UTF-8 regexes

PHP 8.4.25 and 8.5.10 forbid `\C` in UTF-8 patterns such as `/\C/u`. Use `.` to match a Unicode character, with the `s` modifier if it should also match newlines. Use byte mode for patterns that need to consume individual bytes.

### Literal NUL bytes in regex patterns

PHP 8.2 accepts a literal NUL byte inside a regex pattern. For example, `preg_match("/a\0b/", "a\0b")` returns `1`.

## Sockets and TCP options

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

## Streams, files, and CSV

### Temporary filenames (8.4-migration)

Files created by `tempnam()` and uploaded files have names that are 13 bytes longer. The total length still depends on the platform.

### Stream filter bucket objects (8.4-migration)

`stream_bucket_make_writeable()` and `stream_bucket_new()` now return `StreamBucket` objects. Update type declarations and checks that expect `stdClass`.

### Stream context option arrays (8.4-migration)

The two-argument form of `stream_context_set_option()` is deprecated. Pass the context and options array to `stream_context_set_options()`.

### Stream filter counts (2026-11-php-release-notes)

Using more than 16 filters in a `php://filter` URL is deprecated unless the filter limit is configured. For example, create the context with `stream_context_create(['filter' => ['max_filter_count' => 24]])`.

### Stream error handling (2026-11-php-release-notes)

Configure the stream context options `error_mode`, `error_store`, and `error_handler` to control stream errors. The API adds `StreamError`, `StreamException`, the enums `StreamErrorMode`, `StreamErrorStore`, and `StreamErrorCode`, and the functions `stream_last_errors()` and `stream_clear_errors()`.

### Selecting filtered streams (2026-11-php-release-notes)

Filtered streams can now be passed to `stream_select()` when the underlying stream can supply a file descriptor.

### HTTP stream completion notifications

PHP 8.3 emits `STREAM_NOTIFY_COMPLETED` for HTTP streams. Handle that event in a stream context's `notification` callback when the application needs to detect transfer completion.

### HTTP 308 redirects in streams

In PHP 8.1.20, the HTTP stream wrapper preserves `POST` and `PATCH` methods when following a 308 redirect.

### Explicit directory handles

PHP 8.5 deprecates passing `null` to `readdir()`, `rewinddir()`, and `closedir()` to use the last directory opened. Pass the handle returned by `opendir()` to each call.

### NUL bytes in path and environment arguments (2026-11-php-release-notes)

Filesystem metadata and path predicates such as `stat()`, `filesize()`, and `is_file()` now throw `ValueError` for filenames containing NUL bytes. The same applies to the first argument of `getenv()` and `putenv()` and the working directory argument to `proc_open()`.

### SplFileObject CSV escapes (8.4-migration)

When calling `SplFileObject::setCsvControl()`, `fputcsv()`, or `fgetcsv()`, relying on the built-in escape default is deprecated. An escape supplied through `setCsvControl()` can still serve as the default for subsequent reads and writes.

### CSV string parsing (8.4-migration)

`str_getcsv()` now throws `ValueError` unless the separator and enclosure are one byte each and the escape is either one byte or an empty string.

### SplFileObject CSV deprecations (2026-11-php-release-notes)

`SplFileObject::fgetcsv()`, `fputcsv()`, `setCsvControl()`, and `getCsvControl()` are deprecated. Use the standalone CSV functions with an open stream for CSV reads and writes.

### Endianness in binary format strings (2026-11-php-release-notes)

`pack()` and `unpack()` accept `<` and `>` endianness modifiers for little- and big-endian format codes.

## URI handling and query strings

### Built-in URI support (8.5.0)

The URI extension is always enabled and handles RFC 3986 URIs and WHATWG URLs.

### URI and host classification (2026-11-php-release-notes)

Use `Uri\Rfc3986\Uri::getUriType()` for URI classification and `Uri\WhatWg\Url::isSpecialScheme()` for WHATWG special schemes. Both classes expose `getHostType()`.

### RFC 3986 URI construction (2026-11-php-release-notes)

The URI extension adds `Uri\Rfc3986\UriBuilder` for constructing RFC 3986 URIs.

### Objects in query strings (2026-11-php-release-notes)

`http_build_query()` deprecates passing an object as the data argument and treating nested object values as arrays. Convert the relevant objects with `get_object_vars()` before encoding the query.

## Mail transport

### Sendmail transport failures (8.5.0)

When the sendmail transport reports an error or the process terminates unexpectedly, `mail()` emits a warning and returns `false`.

### Mail line-ending compatibility

PHP 8.2.4 adds `mail.mixed_lf_and_crlf`. Set `mail.mixed_lf_and_crlf = On` if the mail transport requires PHP's legacy mix of LF and CRLF line endings.

## Archives and compression

### ZIP build requirements (2026-11-php-release-notes)

Build the ZIP extension with libzip 1.0.0 or later, excluding 1.12.0. Windows configuration also rejects libzip 1.3.1 and 1.7.0.

### ZIP extension on Windows

PHP 8.2 builds ZIP as a DLL by default on Windows. Enable it with `extension=zip` in `php.ini` if the installation needs ZIP support.

### Truncated ZIP error (8.4.0)

With libzip 1.11 or later, `ZipArchive::ER_TRUNCATED_ZIP` identifies a truncated ZIP archive.

### Seeking within ZIP entry streams

With libzip 1.9.1 or later, PHP 8.2 supports `fseek()` on ZIP entry streams when the entry permits seeking.

### ZIP options when adding matching files

PHP 8.0 lets `ZipArchive::addGlob()` and `addPattern()` take compression, encryption, and entry flags in the options array. For example, use `$zip->addGlob('*.txt', 0, ['comp_method' => ZipArchive::CM_DEFLATE])` on an open archive.

### ZIP status after close

In PHP 8.0, `ZipArchive::$status`, `ZipArchive::$statusSys`, and `ZipArchive::getStatusString()` remain readable after `close()`, so they can be used to diagnose a close failure.

### In-memory ZIP archives (2026-11-php-release-notes)

Use `ZipArchive::openString()` to open an archive from bytes held in a string.

### ZIP archive serialization (2026-11-php-release-notes)

`serialize()` and `unserialize()` now throw for `ZipArchive` instances unless a subclass provides the corresponding `__serialize()` or `__unserialize()` override.

### Phar archive detection (2026-11-php-release-notes)

An included path must have an actual `.phar` filename extension for automatic Phar detection. A directory name or a non-extension occurrence of `.phar` in the path no longer triggers detection.

### Phar signing algorithms

PHP 8.1 uses SHA-256 as the default Phar signature algorithm. It also adds `Phar::OPENSSL_SHA256` and `Phar::OPENSSL_SHA512` for selecting an OpenSSL signature via `Phar::setSignatureAlgorithm()`.

### Boolean gzip include-path arguments

In PHP 8.5, the `use_include_path` argument to `gzfile()`, `gzopen()`, and `readgzfile()` is a boolean. Pass `true` or `false` in strictly typed code.

### Compression option arrays (2026-11-php-release-notes)

Object options for bzip2 and zlib stream filters and for `deflate_init()` and `inflate_init()` are deprecated. Pass arrays, with integer values for deflate's `level`, `memory`, `window`, and `strategy` and inflate's `window` when set.

### Zlib stream locking (8.5.0)

`flock()` can now lock zlib streams.
