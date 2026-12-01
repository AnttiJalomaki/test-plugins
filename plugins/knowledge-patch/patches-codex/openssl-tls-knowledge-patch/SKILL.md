---
name: openssl-tls-knowledge-patch
description: OpenSSL
version: "4.1.0"
license: MIT
metadata:
  author: Nevaberry
---


# OpenSSL TLS Compatibility

Load this skill when migrating OpenSSL applications, configuring providers and
certificates, integrating TLS, DTLS, QUIC, or Linux kTLS, or assessing security
patch requirements. Use the topic references for complete conditions, examples,
and branch-specific fixes.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migration and Compatibility](references/migration-and-compatibility.md) | API removals, deprecations, build targets, packaging, library integrations, support policy |
| [TLS and QUIC](references/tls-and-quic.md) | TLS negotiation, sessions, QUIC streams and event loops, external stacks, DTLS listeners and caveats |
| [Providers, Cryptography, and FIPS](references/providers-crypto-and-fips.md) | Digests, opaque keys, signatures, post-quantum providers, entropy, FIPS deployment |
| [CLI, Configuration, and PKI](references/cli-config-and-pki.md) | Command behavior, configuration, certificate issuance and extensions, verification, CMP |
| [Linux Kernel TLS](references/kernel-tls.md) | Record I/O, key updates, payload limits, offload, counters |
| [Security Advisories and Patch Floors](references/security.md) | Branch upgrade floors, TLS/QUIC, CMS, PKCS#12, cipher authentication, certificate validation, BIO fixes |

## Breaking API changes and deprecations

OpenSSL 4.0 removes ENGINE support and always defines `OPENSSL_NO_ENGINE`.
Guard legacy ENGINE code with that macro when also targeting 3.x, and use
providers for integrations on 4.x.

`ASN1_STRING` becomes opaque in OpenSSL 4.0. Replace direct structure member
access with accessors. Added `const` qualifiers across public APIs require
updates to declarations, function pointers, and locals that relied on the
previous signatures.

OpenSSL 4.0 removes `BIO_f_reliable()`, `ERR_get_state()`,
`ERR_remove_state()`, and `ERR_remove_thread_state()`; `ERR_STATE` is always
opaque. All `BIO_meth_get_*()` functions are deprecated as of 3.5.0.
OpenSSL 3.6 deprecates the functions associated with `EVP_PKEY_ASN1_METHOD`.

Replace deprecated `TS_VERIFY_CTX_set_*()` calls with the corresponding
`TS_VERIFY_CTX_set0_*()` setters. In OpenSSL 4.0 use
`X509_check_certificate_times()`; `X509_cmp_time()`,
`X509_cmp_current_time()`, and `X509_cmp_timeframe()` are deprecated.

OpenSSL 4.0 stops registering `OPENSSL_cleanup()` via `atexit()` and uses a
global destructor where applicable. Applications that depend on cleanup
ordering should revisit their teardown.

## Build and protocol compatibility changes

OpenSSL 4.0 removes SSLv3 and the SSLv2-format ClientHello. Peers that send an
SSLv2-format hello must switch to a TLS-format ClientHello.

OpenSSL 4.0 disables RFC 8422-deprecated TLS curves and explicit EC curves by
default at build time. Enable `enable-tls-deprecated-ec` and
`enable-ec_explicit_curves` independently where compatibility requires them.

OpenSSL 4.1.0 removes the `no-ecdsa` and `no-ecdh` Configure options; use
`no-ec` to disable elliptic curve support altogether. It also removes
`VC-WIN64I` and `VC-CE`; scripts for those platforms must use a release that
still supplies the target.

OpenSSL 3.6 requires a C99 compiler and drops VxWorks targets. For `tsget`
deployments upgrading to 4.1.0, install `Net::Curl::Easy` from `Net-Curl`;
the utility switches from `WWW::Curl::Easy` to that module.

## Changed defaults and validation

SHAKE-128 and SHAKE-256 require an explicit output length. Set `xoflen`
before calling `EVP_DigestFinal()` or `EVP_DigestFinal_ex()` on an initialized
SHAKE context; the cryptography reference contains the parameter example.

The default encryption cipher for `openssl req`, `openssl cms`, and
`openssl smime` changed from `des-ede3-cbc` to `aes-256-cbc`.
The `openssl speed` HMAC benchmark now defaults to SHA-256 instead of MD5.

`openssl crl -verify` and `openssl req -verify` exit with status `1` when
verification fails. OpenSSL 4.0 removes `c_rehash` and
`openssl ca -msie-hack`; use `openssl rehash` to rebuild certificate-directory links.

`OPENSSL_sk_push()` and typed `sk_*_push()` wrappers return `0` for a null
stack; update checks that expected `-1`. `BIO_get_new_index()` returns `-1`
after exhausting its available indices, with up to 127 allocations before
reaching `BIO_TYPE_MASK`.

OpenSSL 4.0 adds authority key identifier checks under
`X509_V_FLAG_X509_STRICT` and additional CRL checks, so existing certificates
or CRLs can fail verification after upgrading. Its FIPS provider lower
bounds also apply to `PKCS5_PBKDF2_HMAC()`; calls below the minimums can fail.

## Security patch decisions

Upgrade the 3.4, 3.5, 3.6, and 4.0 branches to at least 3.4.8, 3.5.9,
3.6.5, and 4.0.3 respectively for the September high-severity security fixes.
The security reference retains the CVE-specific floors on other branches,
including the OpenSSL 3.0 upgrade to at least 3.0.21.

Patch the OpenSSL library even in FIPS deployments for the CMS AEAD parsing
flaw: CMS parsing happens outside the FIPS module, and the flaw can occur
before message authentication. Check independently deployed FIPS provider
versions separately for the ECDSA timing fix.

When calling `SSL_select_next_proto()` for ALPN, pass the peer's list as the
client argument, validate that the configured server list is nonempty, and
handle `OPENSSL_NPN_NO_OVERLAP` without using the fallback output.

For affected raw-public-key clients, a successful handshake under
`SSL_VERIFY_PEER` can still leave failed verification. Use the branch fixes
or require `SSL_get_verify_result(ssl) == X509_V_OK` before using the connection.
The security reference also covers the distinct key-only deployment crash.

## Provider and FIPS integration

With OpenSSL 3.5 or later, `oqsprovider` 0.9.0 or later disables its ML-KEM,
ML-DSA, SLH-DSA, and related hybrids at runtime when OpenSSL already provides
them. Keep the default provider loaded for native `ML-KEM-768` and `ML-DSA-65`.

The liboqs build and OpenSSL runtime determine the exposed algorithms.
Inspect them with `openssl list -kem-algorithms -provider oqsprovider` and
`openssl list -signature-algorithms -provider oqsprovider`. A single asterisk
marks a scheme disabled for TLS by default but configurable before building;
a double asterisk marks one incompatible with TLS 1.3 under RFC 8446.

The FIPS provider marks X25519 and X448 key exchange implementations
`fips=no`; fetching with `fips=yes` excludes them. Approval indicators let
applications check the approval status of a covered operation.

A newer OpenSSL build can load a separately built, validated FIPS provider.
Run `fipsinstall` on each target to perform self-tests and generate
`fipsmodule.cnf`, then check the loaded module with
`openssl list -provider fips -providers` using the deployment configuration.
A provider built with `enable-fips-jitter` additionally requires Entropy
Source Validation and CMVP validation for compliant operation.

## TLS negotiation and sessions

Default TLS 1.3 groups prefer hybrid post-quantum KEMs. Clients using the
defaults offer `X25519MLKEM768` and `X25519` key shares in their initial hello.
On 3.5.0–3.5.5 and 3.6.0–3.6.1, a server custom group list containing
`DEFAULT` flattens preference tuples. Upgrade to 3.5.6 or 3.6.2 or later on
the respective branch, use the built-in list as-is, or spell out the tuples.

Prefix optional entries with `?` in `SignatureAlgorithms`,
`ClientSignatureAlgorithms`, or corresponding string-list setters to skip
unknown entries while still applying the list.

`SSL_SESSION_get_time_ex()` and `SSL_SESSION_set_time_ex()` use `time_t` and
support dates past 2038 on 32-bit systems built with 64-bit time. Use
`SSL_CTX_flush_sessions_ex(ctx, cutoff)` with a `time_t` cutoff; the legacy
session time functions and `SSL_CTX_flush_sessions()` are deprecated.

## QUIC integration and event loops

On a client, first `SSL_write()` creates a client-initiated default stream;
first `SSL_read()` waits for a server-initiated stream. For protocols where
the server replies on the client's stream, write the request first.
Set `SSL_DEFAULT_STREAM_MODE_NONE` before connecting for multi-stream mode,
and pass the stream `SSL *` to stream operations.

The QUIC UDP socket must be nonblocking even when SSL calls block.
The SSL API defaults to blocking; use `SSL_set_blocking_mode(conn, 0)` for
nonblocking SSL calls. Replace `BIO_new_buffer_ssl_connect()` with
`BIO_new_ssl_connect()` and remove network `BIO_f_buffer()` filters.

For nonblocking stream I/O, `SSL_ERROR_WANT_READ` means no stream data is
available and `SSL_ERROR_WANT_WRITE` means its send buffer is full. For
pollable BIOs, obtain transport descriptors with `SSL_get_rpoll_descriptor()`
and `SSL_get_wpoll_descriptor()`, wait as requested by `SSL_net_read_desired()`
and `SSL_net_write_desired()`, and call `SSL_handle_events()` on readiness.
In an application-driven loop, refresh the deadline with `SSL_get_event_timeout()`
after each `SSL_handle_events()` or other SSL I/O call, and call
`SSL_handle_events()` when it expires. With nonpollable BIOs, also move datagrams
between the BIO and network and handle events after making incoming datagrams available.

External QUIC stacks can register `SSL_set_quic_tls_cbs()` for the TLS 1.3
handshake; this integration supports 0-RTT in 3.5.0. Stacks using the
BoringSSL-style API need an adapter for OpenSSL 3.5's different callbacks.
In 3.5.0, advance a connection returned by `SSL_accept_connection()` with
`SSL_do_handshake()`; `SSL_accept()` on that connection returns an error.

## DTLS listener caveats

OpenSSL 4.1.0 adds DTLS 1.3 and DTLS acceptance through the SSL listener API.
In 4.1.0, a received KeyUpdate drops other unacknowledged post-handshake
records from retransmission, so a lost `NewSessionTicket` can go unrecovered.
A server may abort a valid handshake with `unexpected_message` if an
acknowledgment of its first flight arrives before the client's response.

A permanent DTLS listener receive failure in 4.1.0 can surface as
`SSL_ERROR_WANT_READ`, while polling and subsequent accepts may miss it.
A retryable write failure on an accepted nonblocking connection can return
`SSL_ERROR_SYSCALL` where `SSL_ERROR_WANT_WRITE` is expected; treating it as
fatal can close a usable connection.

## Configuration and certificate issuance

Set `config_diagnostics = 1` in the default configuration section to make
`SSL_CTX_new()` and `SSL_CTX_new_ex()` fail on SSL configuration module errors.
Use explicit booleans for provider `activate` and `soft_load`: `1`, `yes`,
`true`, and `on` enable; `0`, `no`, `false`, and `off` disable. Words accept
lowercase or uppercase.

Use `-provparam [name:]key=value` after the relevant `-provider` options for
runtime UTF-8 string parameters. Omit the name to target all loaded providers;
put initialization-only parameters in the configuration file.

For `openssl req` certificate issuance, `-copy_extensions copy` and
`-copy_extensions copyall` both copy every CSR extension; the default ignores
them. `-addext` overrides the same OID from configuration, and each command-line
extension key can appear only once. The PKI reference supplies issuance and
extension examples, including internationalized mailboxes and policy qualifiers.

## Linux kTLS handoff

Use `recvmsg()` with ancillary space for `SOL_TLS` / `TLS_GET_RECORD_TYPE`
when receiving control records. Without that buffer a control record causes
an error; one receive returns bytes of only one record type.

After TLS 1.3 KeyUpdate, install crypto state with `setsockopt()` at `SOL_TLS`,
retain the version and cipher, and prevent key/nonce reuse in userspace.
Set `TLS_TX` after sending KeyUpdate and before the next outgoing record;
set `TLS_RX` after reading a peer KeyUpdate to clear `EKEYEXPIRED` and restore
`poll()` read readiness. With NIC offload and `TLS_TX_ZEROCOPY_RO`, keep
submitted file bytes immutable until transmission completes.
