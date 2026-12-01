# Migration and Compatibility

Parenthetical batch identifiers attribute guidance; applicable versions and
fix versions are stated in each entry.

## Public API removals and deprecations

### ENGINE removal

OpenSSL 4.0 removes ENGINE support and always defines `OPENSSL_NO_ENGINE`. Guard legacy ENGINE code with that macro when also targeting 3.x, and use providers for integrations on 4.x.

### Opaque ASN.1 strings

`ASN1_STRING` becomes opaque in OpenSSL 4.0. Replace direct structure member access with the corresponding accessors.

### Const qualifiers in public APIs

OpenSSL 4.0 adds `const` qualifiers to arguments and return types across public APIs, including X.509 interfaces. Update declarations, function pointers, and locals that relied on the previous signatures.

### Certificate validity checks

In OpenSSL 4.0 use `X509_check_certificate_times()` to check certificate validity dates. `X509_cmp_time()`, `X509_cmp_current_time()`, and `X509_cmp_timeframe()` are deprecated.

### Removed BIO filter and error-state functions

OpenSSL 4.0 removes the `BIO_f_reliable()` filter and the `ERR_get_state()`, `ERR_remove_state()`, and `ERR_remove_thread_state()` functions. `ERR_STATE` is always opaque.

### Legacy public-key ASN.1 method deprecation

OpenSSL 3.6 deprecates the functions associated with `EVP_PKEY_ASN1_METHOD`, which affects applications that register custom ASN.1 methods for public keys.

### Deprecated BIO method getters (batch: 3.5.0)

All `BIO_meth_get_*()` functions are deprecated as of 3.5.0.

### Timestamp verification context setters (batch: 3.4.0)

Replace deprecated `TS_VERIFY_CTX_set_*()` calls with the corresponding `TS_VERIFY_CTX_set0_*()` setters when migrating timestamp verification code.

## Cleanup and return-value compatibility

### Automatic library cleanup (batch: 3.3.0)

The `atexit` configuration switch controls whether `OPENSSL_cleanup()` is registered to run when libcrypto is unloaded.

OpenSSL 4.0 stops registering `OPENSSL_cleanup()` via `atexit()`. Automatic cleanup now runs from a global destructor where applicable, so applications that depend on cleanup ordering should revisit their teardown.

### Null stack push result (batch: 3.3.0)

`OPENSSL_sk_push()` and the typed `sk_*_push()` wrappers now return `0` for a null stack. Update checks that expected `-1` for that input.

### BIO type index exhaustion (batch: 3.3.0)

`BIO_get_new_index()` returns `-1` once it exhausts the available indices. It can allocate up to 127 indices before reaching `BIO_TYPE_MASK`.

### ASN.1 time input lengths (batch: 3.3.0)

`d2i_ASN1_GENERALIZEDTIME()`, `d2i_ASN1_UTCTIME()`, and `ASN1_TIME_check()` now enforce the minimum input lengths specified by X.690.

### HTTP response header limit (batch: 3.3.0)

The HTTP client limits responses to 256 header lines by default.

### Release-build version number (batch: 3.5.0)

Version 3.5.4 restores the earlier 3.x semantics of the synthesized `OPENSSL_VERSION_NUMBER` in release builds. This restores compatibility for applications that rely on the documented encoding.

## Build options and platform support

### Elliptic curve build options (batch: 2026-10-openssl-openssl-release-notes)

OpenSSL 4.1.0 removes the `no-ecdsa` and `no-ecdh` Configure options. Use `no-ec` to disable elliptic curve support altogether.

```sh
./Configure no-ec
```

### Deprecated TLS groups and explicit EC curves (batch: 3.5.0)

Use `no-tls-deprecated-ec` to disable TLS groups deprecated by RFC 8422.

```sh
./Configure no-tls-deprecated-ec
```

OpenSSL 4.0 disables RFC 8422-deprecated TLS curves and explicit EC curves at build time by default. Where compatibility requires them, enable the corresponding options independently. This build enables both.

```sh
./Configure enable-tls-deprecated-ec enable-ec_explicit_curves
```

### OpenSSL 3.6 build requirements

Building OpenSSL 3.6 requires a compiler with C99 support. The release drops VxWorks targets.

### OpenSSL 4.0 platform builds

Windows builds can use either static or dynamic Visual C++ runtime linkage. The `darwin-i386`, `darwin-ppc`, and `darwin-ppc64` targets and their `-cc` variants are removed.

### Windows builds with MSVC 2013 (batch: 2026-10-openssl-openssl-release-notes)

OpenSSL 4.1.0 adds `VC-WIN32-MSVC2013` for 32-bit Windows and `VC-WIN64A-MSVC2013` for x64 Windows. These targets supply the C99 compatibility functions needed by MSVC 2013.

```bat
perl Configure VC-WIN64A-MSVC2013
```

### Removed Windows build targets (batch: 2026-10-openssl-openssl-release-notes)

OpenSSL 4.1.0 removes `VC-WIN64I` for Windows on Itanium and `VC-CE` for Windows CE. Build scripts targeting either platform must use a release that still supplies the target.

### Perl dependency for `tsget` (batch: 2026-10-openssl-openssl-release-notes)

Install `Net::Curl::Easy` from the `Net-Curl` CPAN distribution before upgrading deployments that use `tsget`. OpenSSL 4.1.0 switches the utility from `WWW::Curl::Easy` to that module.

### Elbrus2000 builds (batch: 2026-10-openssl-openssl-release-notes)

OpenSSL 4.1.0 adds initial support for the Elbrus2000 (`e2k`) architecture.

### CMake package exports (batch: 3.3.0)

OpenSSL supplies a CMake package exporter on Unix and Windows alongside its pkg-config exporter.

### Runtime directory selection on Windows (batch: 3.4.0)

Windows installations can set `OPENSSLDIR`, `ENGINESDIR`, and `MODULESDIR` at runtime through registry keys. This allows deployments to relocate the configuration, engines, and provider modules after the build.

### Fedora 41 ENGINE development headers (batch: 4.0-guide)

Fedora Linux 41 moves `<openssl/engine.h>` from `openssl-devel` to `openssl-engine-devel`, which declares `Provides: deprecated()`, and existing ENGINE applications can still use the `ENGINE_*` symbols exported by `libcrypto.so`. Fedora packaging rules allow the build dependency below for existing RPMs that still need the header and bar new packages from depending on deprecated packages.

```spec
BuildRequires: openssl-engine-devel
```

## Support and compatibility policy

### OpenSSL support windows

The published strategy lists 3.5 LTS support through 2030-04-08. Its end-of-support dates are 2026-04-09 for 3.3, 2026-09-07 for 3.0 LTS, 2026-10-22 for 3.4, and 2026-11-01 for 3.6. LTS releases get at least five years of support with only security fixes guaranteed in the final year, and non-LTS releases after 3.5 get 13 months of support. (Release strategy.)

### Accessor backports and public API removals

Minor and patch releases preserve API and ABI compatibility, and patch releases can backport accessors. When a major release makes a structure opaque, required new accessors are added in feature releases of the current LTS and supported intermediate branches. Public interface removal requires a replacement in a stable LTS release and at least five years of documented deprecation. (Release strategy.)

## TLS library and HAProxy migrations

### HAProxy with AWS-LC

When switching an HAProxy build from OpenSSL to AWS-LC, check for configurations that depend on CCM or finite-field DHE cipher suites or on ENGINE integration. Those facilities are unavailable in the AWS-LC integration. [AWS-LC compatibility](https://www.haproxy.com/blog/state-of-ssl-stacks#aws-lc)

### HAProxy with LibreSSL

HAProxy's LibreSSL QUIC port worked with LibreSSL 3.6.0. LibreSSL omits TLS early data, so this backend lacks 0-RTT. [LibreSSL compatibility](https://www.haproxy.com/blog/state-of-ssl-stacks#libressl)

### HAProxy with wolfSSL

The HAProxy port was usable for simple deployments by wolfSSL 5.6.6. The Debian and Ubuntu packages described in the comparison omit build options required by HAProxy, so those deployments need a separate wolfSSL build. [wolfSSL compatibility](https://www.haproxy.com/blog/state-of-ssl-stacks#wolfssl)

### Rustls migration from OpenSSL

The `rustls-openssl-compat` ABI was too incomplete for HAProxy in the reported integration. Rustls exposes its own C and Rust APIs, so using those interfaces requires porting the TLS integration. [HAProxy integration](https://www.haproxy.com/blog/state-of-ssl-stacks#other-libraries) · [Rustls APIs](https://www.memorysafety.org/blog/rustls-performance-outperforms/#try-rustls)

### Rustls backend and TLS features

Rustls defaults to the `aws-lc-rs` cryptographic backend. It offers FIPS support, post-quantum key exchange, client-side ECH, and OS trust verifier support. [Rustls features](https://www.memorysafety.org/blog/rustls-performance-outperforms/#try-rustls) · [Default backend](https://www.memorysafety.org/blog/rustls-performance-outperforms/#thank-you)
