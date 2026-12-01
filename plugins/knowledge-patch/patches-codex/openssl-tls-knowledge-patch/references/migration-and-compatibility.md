# Migration and Compatibility

## API removals, deprecations, and changed behavior

### Automatic library cleanup and ordering

*Source: `3.3.0`.*

The `atexit` configuration switch controls whether `OPENSSL_cleanup()` is registered to run when libcrypto is unloaded.

*Source: `project-news`.*

OpenSSL 4.0 stops registering `OPENSSL_cleanup()` via `atexit()`. Automatic cleanup now runs from a global destructor where applicable, so applications that depend on cleanup ordering should revisit their teardown.

### ASN.1 time input lengths

*Source: `3.3.0`.*

`d2i_ASN1_GENERALIZEDTIME()`, `d2i_ASN1_UTCTIME()`, and `ASN1_TIME_check()` now enforce the minimum input lengths specified by X.690.

### Null stack push result

*Source: `3.3.0`.*

`OPENSSL_sk_push()` and the typed `sk_*_push()` wrappers now return `0` for a null stack. Update checks that expected `-1` for that input.

### HTTP response header limit

*Source: `3.3.0`.*

The HTTP client limits responses to 256 header lines by default.

### BIO type index exhaustion

*Source: `3.3.0`.*

`BIO_get_new_index()` returns `-1` once it exhausts the available indices. It can allocate up to 127 indices before reaching `BIO_TYPE_MASK`.

### Timestamp verification context setters

*Source: `3.4.0`.*

Replace deprecated `TS_VERIFY_CTX_set_*()` calls with the corresponding `TS_VERIFY_CTX_set0_*()` setters when migrating timestamp verification code.

### Deprecated BIO method getters

*Source: `3.5.0`.*

All `BIO_meth_get_*()` functions are deprecated as of 3.5.0.

### Release-build version number

*Source: `3.5.0`.*

Version 3.5.4 restores the earlier 3.x semantics of the synthesized `OPENSSL_VERSION_NUMBER` in release builds. This restores compatibility for applications that rely on the documented encoding.

### Legacy public-key ASN.1 method deprecation

*Source: `project-news`.*

OpenSSL 3.6 deprecates the functions associated with `EVP_PKEY_ASN1_METHOD`, which affects applications that register custom ASN.1 methods for public keys.

### Opaque ASN.1 strings

*Source: `project-news`.*

`ASN1_STRING` becomes opaque in OpenSSL 4.0. Replace direct structure member access with the corresponding accessors.

### Const qualifiers in public APIs

*Source: `project-news`.*

OpenSSL 4.0 adds `const` qualifiers to arguments and return types across public APIs, including X.509 interfaces. Update declarations, function pointers, and locals that relied on the previous signatures.

### Legacy SSL handshakes

*Source: `project-news`.*

OpenSSL 4.0 removes support for SSLv3 and for the SSLv2-format ClientHello. Peers that send an SSLv2-format hello must switch to a TLS-format ClientHello.

### ENGINE removal

*Source: `project-news`.*

OpenSSL 4.0 removes ENGINE support and always defines `OPENSSL_NO_ENGINE`. Guard legacy ENGINE code with that macro when also targeting 3.x, and use providers for integrations on 4.x.

### Removed BIO filter and error-state functions

*Source: `project-news`.*

OpenSSL 4.0 removes the `BIO_f_reliable()` filter and the `ERR_get_state()`, `ERR_remove_state()`, and `ERR_remove_thread_state()` functions. `ERR_STATE` is always opaque.

## Build targets, packaging, and dependencies

### CMake package exports

*Source: `3.3.0`.*

OpenSSL supplies a CMake package exporter on Unix and Windows alongside its pkg-config exporter.

### Runtime directory selection on Windows

*Source: `3.4.0`.*

Windows installations can set `OPENSSLDIR`, `ENGINESDIR`, and `MODULESDIR` at runtime through registry keys. This allows deployments to relocate the configuration, engines, and provider modules after the build.

### Build without deprecated TLS EC groups

*Source: `3.5.0`.*

Use `no-tls-deprecated-ec` to disable TLS groups deprecated by RFC 8422.

```sh
./Configure no-tls-deprecated-ec
```

### Fedora 41 ENGINE development headers

*Source: `4.0-guide`.*

Fedora Linux 41 moves `<openssl/engine.h>` from `openssl-devel` to `openssl-engine-devel`, which declares `Provides: deprecated()`, and existing ENGINE applications can still use the `ENGINE_*` symbols exported by `libcrypto.so`. Fedora packaging rules allow the build dependency below for existing RPMs that still need the header and bar new packages from depending on deprecated packages.

```spec
BuildRequires: openssl-engine-devel
```

### OpenSSL 3.6 build requirements

*Source: `project-news`.*

Building OpenSSL 3.6 requires a compiler with C99 support. The release drops VxWorks targets.

### EC compatibility build switches

*Source: `project-news`.*

OpenSSL 4.0 disables RFC 8422-deprecated TLS curves and explicit EC curves at build time by default. Where compatibility requires them, enable the corresponding options independently. This build enables both.

```sh
./Configure enable-tls-deprecated-ec enable-ec_explicit_curves
```

### OpenSSL 4.0 platform builds

*Source: `project-news`.*

Windows builds can use either static or dynamic Visual C++ runtime linkage. The `darwin-i386`, `darwin-ppc`, and `darwin-ppc64` targets and their `-cc` variants are removed.

### Windows builds with MSVC 2013

*Source: `2026-10-openssl-openssl-release-notes`.*

OpenSSL 4.1.0 adds `VC-WIN32-MSVC2013` for 32-bit Windows and `VC-WIN64A-MSVC2013` for x64 Windows. These targets supply the C99 compatibility functions needed by MSVC 2013.

```bat
perl Configure VC-WIN64A-MSVC2013
```

### Removed Windows build targets

*Source: `2026-10-openssl-openssl-release-notes`.*

OpenSSL 4.1.0 removes `VC-WIN64I` for Windows on Itanium and `VC-CE` for Windows CE. Build scripts targeting either platform must use a release that still supplies the target.

### Elliptic curve build options

*Source: `2026-10-openssl-openssl-release-notes`.*

OpenSSL 4.1.0 removes the `no-ecdsa` and `no-ecdh` Configure options. Use `no-ec` to disable elliptic curve support altogether.

```sh
./Configure no-ec
```

### Perl dependency for `tsget`

*Source: `2026-10-openssl-openssl-release-notes`.*

Install `Net::Curl::Easy` from the `Net-Curl` CPAN distribution before upgrading deployments that use `tsget`. OpenSSL 4.1.0 switches the utility from `WWW::Curl::Easy` to that module.

### Elbrus2000 builds

*Source: `2026-10-openssl-openssl-release-notes`.*

OpenSSL 4.1.0 adds initial support for the Elbrus2000 (`e2k`) architecture.

## TLS library integration

### HAProxy limited QUIC with stock OpenSSL

*Source: `tls-library-comparisons`.*

HAProxy's `limited-quic` option enables server-side QUIC on the frontend with unpatched OpenSSL. This mode omits 0-RTT early data. [HAProxy recommendations](https://www.haproxy.com/blog/state-of-ssl-stacks#recommendations-for-haproxy-users)

### HAProxy with AWS-LC

*Source: `tls-library-comparisons`.*

When switching an HAProxy build from OpenSSL to AWS-LC, check for configurations that depend on CCM or finite-field DHE cipher suites or on ENGINE integration. Those facilities are unavailable in the AWS-LC integration. [AWS-LC compatibility](https://www.haproxy.com/blog/state-of-ssl-stacks#aws-lc)

### HAProxy with LibreSSL

*Source: `tls-library-comparisons`.*

HAProxy's LibreSSL QUIC port worked with LibreSSL 3.6.0. LibreSSL omits TLS early data, so this backend lacks 0-RTT. [LibreSSL compatibility](https://www.haproxy.com/blog/state-of-ssl-stacks#libressl)

### HAProxy with wolfSSL

*Source: `tls-library-comparisons`.*

The HAProxy port was usable for simple deployments by wolfSSL 5.6.6. The Debian and Ubuntu packages described in the comparison omit build options required by HAProxy, so those deployments need a separate wolfSSL build. [wolfSSL compatibility](https://www.haproxy.com/blog/state-of-ssl-stacks#wolfssl)

### Rustls migration from OpenSSL

*Source: `tls-library-comparisons`.*

The `rustls-openssl-compat` ABI was too incomplete for HAProxy in the reported integration. Rustls exposes its own C and Rust APIs, so using those interfaces requires porting the TLS integration. [HAProxy integration](https://www.haproxy.com/blog/state-of-ssl-stacks#other-libraries) · [Rustls APIs](https://www.memorysafety.org/blog/rustls-performance-outperforms/#try-rustls)

### Rustls backend and TLS features

*Source: `tls-library-comparisons`.*

Rustls defaults to the `aws-lc-rs` cryptographic backend. It offers FIPS support, post-quantum key exchange, client-side ECH, and OS trust verifier support. [Rustls features](https://www.memorysafety.org/blog/rustls-performance-outperforms/#try-rustls) · [Default backend](https://www.memorysafety.org/blog/rustls-performance-outperforms/#thank-you)

## Support and compatibility policy

### OpenSSL support windows

*Source: `project-news`.*

The published strategy lists 3.5 LTS support through 2030-04-08. Its end-of-support dates are 2026-04-09 for 3.3, 2026-09-07 for 3.0 LTS, 2026-10-22 for 3.4, and 2026-11-01 for 3.6. LTS releases get at least five years of support with only security fixes guaranteed in the final year, and non-LTS releases after 3.5 get 13 months of support.

### Accessor backports and public API removals

*Source: `project-news`.*

Minor and patch releases preserve API and ABI compatibility, and patch releases can backport accessors. When a major release makes a structure opaque, required new accessors are added in feature releases of the current LTS and supported intermediate branches. Public interface removal requires a replacement in a stable LTS release and at least five years of documented deprecation.
