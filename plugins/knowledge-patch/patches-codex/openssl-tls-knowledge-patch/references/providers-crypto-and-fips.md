# Providers, Cryptography, and FIPS

## Digests and key derivation

### Variable-length BLAKE2s output

*Source: `3.3.0`.*

The BLAKE2s implementation supports selecting the digest output length, matching BLAKE2b’s configurability.

### Explicit SHAKE output length

*Source: `3.4.0`.*

SHAKE-128 and SHAKE-256 now require an explicit output length. Set `xoflen` before calling `EVP_DigestFinal()` or `EVP_DigestFinal_ex()` on an initialized SHAKE context.

```c
unsigned char digest[32];
size_t xoflen = sizeof(digest);
OSSL_PARAM params[] = {
    OSSL_PARAM_construct_size_t("xoflen", &xoflen),
    OSSL_PARAM_construct_end()
};

if (EVP_MD_CTX_set_params(ctx, params) != 1 ||
    EVP_DigestFinal_ex(ctx, digest, NULL) != 1)
    return 0;
```

### Additional digests and key derivation algorithms

*Source: `project-news`.*

OpenSSL 4.0 adds the SP 800-185 customizable SHAKE function cSHAKE and the `ML-DSA-MU` digest for computing the ML-DSA message representative. It also adds KDF support for SNMP and SRTP.

### IKEv2 key derivation

*Source: `2026-10-openssl-openssl-release-notes`.*

OpenSSL 4.1.0 adds an IKEv2 key derivation function.

## Key import, opaque keys, and cipher processing

### RSA CRT parameters on key import

*Source: `3.3.0`.*

`EVP_PKEY_fromdata()` can derive RSA CRT parameters when the import requests derivation.

### Opaque symmetric keys and derivation

*Source: `3.5.0`.*

`EVP_SKEY` represents a symmetric key as an opaque object that applications can use with supporting APIs.

*Source: `project-news`.*

OpenSSL 3.6 lets supporting KDFs take an `EVP_SKEY` through `EVP_KDF_CTX_set_SKEY()`. Use `EVP_KDF_derive_SKEY()` or `EVP_PKEY_derive_SKEY()` to receive the derived key as an opaque object from a supporting implementation.

### Provider cipher pipelining

*Source: `3.5.0`.*

Provider-backed cipher algorithms can expose pipelining through the cipher API for processing multiple buffers in one call.

### NIST security categories for keys

*Source: `project-news`.*

OpenSSL 3.6 adds NIST security category information to `EVP_PKEY` objects for applications that enforce category-based key requirements.

## Signature implementations

### Directly fetched composite signatures

*Source: `3.4.0`.*

Applications can fetch a signature and digest combination such as `RSA-SHA2-256` as a single `EVP_SIGNATURE` implementation.

```c
EVP_SIGNATURE *signature = EVP_SIGNATURE_fetch(NULL, "RSA-SHA2-256", NULL);
```

### LMS signature verification

*Source: `project-news`.*

OpenSSL 3.6 supports verification of LMS signatures under SP 800-208 in both the default and FIPS providers.

## Post-quantum provider integration

### Native PQC alongside `oqsprovider`

*Source: `3.5-guide`.*

With OpenSSL 3.5 or later, `oqsprovider` 0.9.0 or later disables its ML-KEM, ML-DSA, SLH-DSA, and related hybrid implementations at runtime when OpenSSL already provides them. Keep the default provider loaded to use native algorithms such as `ML-KEM-768` and `ML-DSA-65`.

### Discovering enabled `oqsprovider` algorithms

*Source: `3.5-guide`.*

The liboqs build and the OpenSSL runtime determine which algorithms `oqsprovider` exposes. Check the installed provider for KEMs and for signature families such as MAYO, CROSS, UOV, and SNOVA.

```sh
openssl list -kem-algorithms -provider oqsprovider
openssl list -signature-algorithms -provider oqsprovider
```

### TLS eligibility of `oqsprovider` algorithms

*Source: `3.5-guide`.*

A single asterisk in the provider's algorithm list marks a scheme that is disabled for TLS by default and can be enabled in the pre-build configuration. A double asterisk marks a scheme that cannot be enabled for TLS 1.3 because it is incompatible with RFC 8446. [Algorithm configuration](https://github.com/open-quantum-safe/oqs-provider/blob/main/CONFIGURE.md#pre-build-configuration)

### Inspecting TLS signature schemes

*Source: `3.5-guide`.*

On OpenSSL 3.4 or later, use `openssl list -tls-signature-algorithms` to inspect the available TLS signature schemes. Some TLS servers impose a limit of 64 schemes, which matters when enabling many additional provider algorithms.

```sh
openssl list -tls-signature-algorithms -provider default -provider oqsprovider
```

### Testing provider KEMs with `pkeyutl`

*Source: `3.5-guide`.*

To test encapsulation with `openssl pkeyutl -encap` and decapsulation with `-decap`, use OpenSSL 3.4 or later and build `oqsprovider` with KEM encoding and decoding support. [KEM encoder configuration](https://github.com/open-quantum-safe/oqs-provider/blob/main/CONFIGURE.md#oqs_kem_encoders)

### Hybrid-signature input in OpenSSL 3.4 and later

*Source: `3.5-guide`.*

With `oqsprovider`, hybrid component hashing occurs on the message-sign and message-verify paths (`EVP_PKEY_OP_SIGNMSG` and `EVP_PKEY_OP_VERIFYMSG`). If calling `EVP_PKEY_sign_init()` directly, supply input of the length the hybrid scheme expects.

### Signature context strings

*Source: `3.5-guide`.*

OpenSSL 3.2 or later supports `OSSL_SIGNATURE_PARAM_CONTEXT_STRING` with `oqsprovider`. Support depends on the signature algorithm and is available for some standalone PQ signatures with liboqs 0.12 or later.

### FrodoKEM names with liboqs 0.16

*Source: `3.5-guide`.*

With liboqs 0.16.0, `frodo640aes` selects the new salted variant. Use `efrodo640aes` for the original ephemeral variant that earlier liboqs versions exposed as `frodo640aes`.

### Building `oqsprovider` against a specific OpenSSL installation

*Source: `3.5-guide`.*

The `scripts/fullbuild.sh` and `scripts/runtests.sh` helpers target OpenSSL `master` by default, and installation is a separate `cmake --install _build` step. When building against OpenSSL and liboqs installed outside the standard search paths, point CMake to them explicitly.

```sh
cmake -S . -B _build -DOPENSSL_ROOT_DIR=/opt/openssl-3.5 \
  -Dliboqs_DIR=/opt/liboqs/lib/cmake/liboqs
cmake --build _build
cmake --install _build
```

## FIPS properties, validation, entropy, and self-tests

### X25519 and X448 FIPS properties

*Source: `3.4.0`.*

The FIPS provider marks its X25519 and X448 key exchange implementations `fips=no`. A fetch requiring `fips=yes` excludes these implementations.

### FIPS approval indicators

*Source: `3.4.0`.*

The FIPS provider exposes indicators that applications can use to check the approval status of a covered operation.

### Jitter entropy and FIPS validation

*Source: `3.4.0`.*

`JITTER` is an optional random seed source backed by a statically linked jitterentropy library.

*Source: `3.5.0`.*

Use `enable-fips-jitter` when configuring the build to make the FIPS provider use the `JITTER` seed source.

```sh
./Configure enable-fips-jitter
```

*Source: `current-cli-and-config`.*

A FIPS provider built with `enable-fips-jitter` requires an additional Entropy Source Validation (ESV) assessment and CMVP validation for compliant operation.

### FIPS pairwise consistency tests

*Source: `3.5.0`.*

The FIPS provider in 3.5.2 performs pairwise consistency tests on imported RSA, EC, and ECX keys. Version 3.5.3 removes those import tests and adds a pairwise consistency test to DH key generation.

### Provider selection for random bytes

*Source: `current-cli-and-config`.*

In the random configuration section, `random_provider` routes `RAND_bytes()` calls to the named provider. It defaults to `fips` and falls back to the built-in entropy sources if the selected provider is unloaded.

```ini
openssl_conf = openssl_init

[openssl_init]
random = rng

[rng]
random_provider = fips
```

### Validated FIPS module deployment

*Source: `current-cli-and-config`.*

A newer OpenSSL build can load a separately built, validated FIPS provider. Run `fipsinstall` on each target to perform the self-tests and generate `fipsmodule.cnf`, then, with the configuration in use, check the loaded module version with `openssl list -provider fips -providers`.

```sh
openssl fipsinstall -module /opt/openssl-fips/fips.so -out fipsmodule.cnf
```

### Deterministic ECDSA in the FIPS provider

*Source: `project-news`.*

The OpenSSL 3.6 FIPS provider supports FIPS 186-5 deterministic ECDSA signature generation.

### PBKDF2 bounds in the FIPS provider

*Source: `project-news`.*

OpenSSL 4.0 enforces the FIPS provider's lower bounds when an application calls `PKCS5_PBKDF2_HMAC()`. Calls using parameters below the provider's minimums can now fail.

### Deferred FIPS self-tests

*Source: `project-news`.*

With OpenSSL 4.0, pass `-defer_tests` to `openssl fipsinstall` to have the FIPS module run self-tests as needed after installation.

```sh
openssl fipsinstall -module ./fips.so -out fipsmodule.cnf -defer_tests
```
