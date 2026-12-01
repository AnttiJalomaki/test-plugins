# Security Advisories and Patch Floors

## Branch upgrade floors

### Security upgrade floors by branch

*Source: `2026-09-openssl-openssl-release-notes`.*

Upgrade the 3.4, 3.5, 3.6, and 4.0 branches to at least 3.4.8, 3.5.9, 3.6.5, and 4.0.3, respectively. Each release includes high-severity security fixes. [3.4.8 release](https://github.com/openssl/openssl/releases/tag/openssl-3.4.8) · [3.5.9 release](https://github.com/openssl/openssl/releases/tag/openssl-3.5.9) · [3.6.5 release](https://github.com/openssl/openssl/releases/tag/openssl-3.6.5) · [4.0.3 release](https://github.com/openssl/openssl/releases/tag/openssl-4.0.3)

### OpenSSL 4.0 security upgrade floor

*Source: `4.0.0`.*

Upgrade 4.0.0 or 4.0.1 deployments to at least 4.0.2. [4.0 advisory index](https://www.openssl-library.org/news/vulnerabilities-4.0/)

### OpenSSL 3.0 security upgrade floor

*Source: `3.0.21`.*

For deployments on the OpenSSL 3.0 branch, upgrade to at least 3.0.21 for fixes to
CVE-2026-45447, CVE-2026-34182, CVE-2026-45445, CVE-2026-7383, CVE-2026-9076,
CVE-2026-34180, CVE-2026-42766, CVE-2026-42770, and CVE-2026-45446.
[3.0.21 release](https://github.com/openssl/openssl/releases/tag/openssl-3.0.21)

### OpenSSL 3.4 security upgrade floor

*Source: `3.4.6`.*

For deployments on the OpenSSL 3.4 branch, upgrade to at least 3.4.6 for fixes to
CVE-2026-45447, CVE-2026-34182, CVE-2026-34183, CVE-2026-45445, CVE-2026-7383,
CVE-2026-9076, CVE-2026-34180, CVE-2026-34181, CVE-2026-42766, CVE-2026-42768,
CVE-2026-42769, CVE-2026-42770, and CVE-2026-45446.
[3.4.6 release](https://github.com/openssl/openssl/releases/tag/openssl-3.4.6)

### OpenSSL 3.5 security upgrade floor

*Source: `3.5.7`.*

For deployments on the OpenSSL 3.5 branch, upgrade to at least 3.5.7 for fixes to
CVE-2026-45447, CVE-2026-34182, CVE-2026-34183, CVE-2026-42764, CVE-2026-45445,
CVE-2026-7383, CVE-2026-9076, CVE-2026-34180, CVE-2026-34181, CVE-2026-42766,
CVE-2026-42767, CVE-2026-42768, CVE-2026-42769, CVE-2026-42770, and CVE-2026-45446.
[3.5.7 release](https://github.com/openssl/openssl/releases/tag/openssl-3.5.7)

### OpenSSL 3.6 security upgrade floor

*Source: `3.6.3`.*

For deployments on the OpenSSL 3.6 branch, upgrade to at least 3.6.3 for fixes to
CVE-2026-45447, CVE-2026-34182, CVE-2026-34183, CVE-2026-35188, CVE-2026-42764,
CVE-2026-45445, CVE-2026-7383, CVE-2026-9076, CVE-2026-34180, CVE-2026-34181,
CVE-2026-42765, CVE-2026-42766, CVE-2026-42767, CVE-2026-42768, CVE-2026-42769,
CVE-2026-42770, and CVE-2026-45446.
[3.6.3 release](https://github.com/openssl/openssl/releases/tag/openssl-3.6.3)

## TLS and DTLS negotiation and record handling

### TLS raw public keys with no certificate

*Source: `4.0.0`.*

For TLS clients or servers using raw public keys on 4.0.0 or 4.0.1, configure a certificate matching the local private key to avoid a crash during certificate signature algorithm negotiation. A self-signed certificate suffices, and key-only deployments require 4.0.2 for the fix. [CVE-2026-14457](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-14457)

### DTLS future-epoch buffering

*Source: `4.0.0`.*

Version 4.0.2 fixes excessive memory use when DTLS buffers future-epoch records during the handshake. Capping concurrent associations also bounds the total exposure on earlier 4.0 versions. [CVE-2026-54874](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-54874)

### TLS 1.3 group preference with `DEFAULT`

*Source: `security-advisories`.*

OpenSSL 3.5.0–3.5.5 and 3.6.0–3.6.1 flatten the preference tuples when a TLS server includes `DEFAULT` in a custom group list, so a client that supports a preferred hybrid group can still negotiate a classical group if it initially sends only a classical key share. Upgrade to 3.5.6 or 3.6.2 or later on the respective branch to preserve the tuples and allow a HelloRetryRequest for the preferred group, or use the built-in list as-is or spell out the tuples explicitly. [CVE-2026-2673](https://openssl-library.org/news/vulnerabilities/#CVE-2026-2673)

### Receiving compressed TLS certificates

*Source: `3.5.0`, `security-advisories`.*

The certificate size limit applies before decompression after the fixes in 3.3.6, 3.4.4, 3.5.5, and 3.6.1. On affected builds, TLS clients and servers that request client certificates can disable receive-side certificate compression with `SSL_CTX_set_options(ctx, SSL_OP_NO_RX_CERTIFICATE_COMPRESSION)`. [CVE-2025-66199](https://openssl-library.org/news/vulnerabilities/#CVE-2025-66199)

### TLS and DTLS raw public key verification

*Source: `security-advisories`.*

When authenticating a server with RFC 7250 raw public keys on 3.2.0–3.2.3, 3.3.0–3.3.2, or 3.4.0, a successful handshake under `SSL_VERIFY_PEER` can still leave a failed verification result. Upgrade to 3.2.4, 3.3.3, or 3.4.1 or later on the respective branch, or require `SSL_get_verify_result(ssl) == X509_V_OK` before using the connection. [CVE-2024-12797](https://openssl-library.org/news/vulnerabilities/#CVE-2024-12797)

### ALPN protocol list validation

*Source: `security-advisories`.*

When calling `SSL_select_next_proto()` for ALPN, pass the peer's list as the client argument, validate that the configured server list is nonempty, and handle `OPENSSL_NPN_NO_OVERLAP` without using the fallback output. The empty-client-list overread was fixed in 3.0.15, 3.1.7, 3.2.3, and 3.3.2 on the affected 3.x branches. [CVE-2024-5535](https://openssl-library.org/news/vulnerabilities/#CVE-2024-5535)

### DTLS retransmission and record handling

*Source: `2026-09-openssl-openssl-release-notes`.*

Versions 3.4.8, 3.5.9, 3.6.5, and 4.0.3 fix DTLS handshake retransmissions and a denial of service in DTLS 1.2 AEAD record handling. [CVE-2026-84782](https://openssl-library.org/news/vulnerabilities/#CVE-2026-84782) · [CVE-2026-75806](https://openssl-library.org/news/vulnerabilities/#CVE-2026-75806)

### Context switching during a TLS handshake

*Source: `2026-09-openssl-openssl-release-notes`.*

Versions 3.4.8, 3.5.9, 3.6.5, and 4.0.3 fix an out-of-bounds access that can follow a call to `SSL_set_SSL_CTX()` during a handshake. [CVE-2026-72897](https://openssl-library.org/news/vulnerabilities/#CVE-2026-72897)

## QUIC listeners, packets, and resource limits

### QUIC pending connection limit

*Source: `4.0.0`.*

Version 4.0.2 limits each QUIC listener to 256 connections waiting to be accepted by default. Applications can adjust the limit with `SSL_set_value_uint()`. [CVE-2026-14456](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-14456)

### QUIC listener address validation

*Source: `4.0.0`.*

Keep the default address validation on 4.0.0 listeners. Using `SSL_LISTENER_FLAG_NO_VALIDATE` with `SSL_new_listener()` exposes a crash in initial-packet processing that 4.0.1 fixes. [CVE-2026-42764](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-42764)

### QUIC packet handling fixes

*Source: `4.0.0`.*

Version 4.0.1 fixes memory exhaustion from `PATH_CHALLENGE` handling on clients and servers. Version 4.0.2 also fixes a listener double-free during connection creation and memory growth from retained ACK-only packet metadata. [4.0.1 release](https://github.com/openssl/openssl/releases/tag/openssl-4.0.1), [4.0.2 release](https://github.com/openssl/openssl/releases/tag/openssl-4.0.2)

### Cipher lookup on QUIC connections

*Source: `security-advisories`.*

Applications calling `SSL_CIPHER_find()` on QUIC connections should upgrade to the first fixed release on their branch, 3.3.6, 3.4.4, 3.5.5, or 3.6.1. The fix lets the caller handle an unrecognized cipher ID as a lookup failure. [CVE-2025-15468](https://openssl-library.org/news/vulnerabilities/#CVE-2025-15468)

### QUIC flow control and resource limits

*Source: `2026-09-openssl-openssl-release-notes`.*

Versions 3.4.8, 3.5.9, 3.6.5, and 4.0.3 enforce connection-level flow control for QUIC streams and fix excessive resource use in fragment reassembly, `STREAM` fragment metadata, and the `RETIRE_CONNECTION_ID` backlog. [CVE-2026-75804](https://openssl-library.org/news/vulnerabilities/#CVE-2026-75804) · [CVE-2026-42772](https://openssl-library.org/news/vulnerabilities/#CVE-2026-42772) · [CVE-2026-54873](https://openssl-library.org/news/vulnerabilities/#CVE-2026-54873) · [CVE-2026-84784](https://openssl-library.org/news/vulnerabilities/#CVE-2026-84784)

### QUIC anti-amplification accounting

*Source: `2026-09-openssl-openssl-release-notes`.*

Versions 3.5.9, 3.6.5, and 4.0.3 correct QUIC amplification credit accounting before peer address validation. [CVE-2026-35191](https://openssl-library.org/news/vulnerabilities/#CVE-2026-35191)

## CMS, PKCS#7, and timestamp verification

### PKCS#7 verification BIO ownership

*Source: `4.0.0`.*

Version 4.0.1 fixes a high-severity use-after-free in `PKCS7_verify()` that can occur when the function incorrectly frees a caller-owned BIO during PKCS#7 or S/MIME signature verification. [CVE-2026-45447](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-45447)

### CMS authenticated envelope validation

*Source: `4.0.0`.*

Version 4.0.1 tightens cipher and authentication-tag length validation for CMS `AuthEnvelopedData`. On 4.0.0, `CMS_decrypt()` can accept envelopes that use an unauthenticated cipher or an insecurely short tag. [CVE-2026-34182](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-34182)

### RSA recipient selection in CMS and PKCS#7

*Source: `4.0.0`.*

Version 4.0.1 enables implicit rejection for RSA PKCS#1 v1.5 key transport in `CMS_decrypt()` and `PKCS7_decrypt()`. Pass the recipient certificate to select the matching `RecipientInfo`, since omitting it can cause OpenSSL to select a substitute key and return invalid plaintext. [CVE-2026-42768](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-42768)

### Password-based CMS decryption

*Source: `4.0.0`.*

Version 4.0.1 fixes memory-access errors when processing malformed password-encrypted CMS messages. This includes password-recipient unwrapping through `CMS_decrypt_set1_password()` or `openssl cms -decrypt -pwri_password`. [CVE-2026-42766](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-42766), [CVE-2026-9076](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-9076)

### Padded AES key unwrapping in CMS

*Source: `4.0.0`.*

Version 4.0.2 fixes a heap overflow in `CMS_decrypt()` when unwrapping padded AES keys from externally supplied CMS messages. [CVE-2026-63072](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-63072)

### CMS AEAD parameter validation

*Source: `3.5.0`, `security-advisories`.*

The high-severity CMS `AuthEnvelopedData` and `EnvelopedData` parsing fix shipped in 3.0.19, 3.3.6, 3.4.4, 3.5.5, and 3.6.1. Patch the OpenSSL library even in FIPS deployments, since CMS parsing happens outside the FIPS module and the flaw can occur before message authentication. [CVE-2025-15467](https://openssl-library.org/news/vulnerabilities/#CVE-2025-15467)

### Timestamp and signed PKCS#7 verification

*Source: `security-advisories`.*

Upgrade to 3.0.19, 3.3.6, 3.4.4, 3.5.5, 3.6.1, or extended-support 1.1.1ze on the corresponding branch for validation fixes in `TS_RESP_verify_response()` and `PKCS7_digest_from_attributes()`, including when the latter is reached through signature verification. Extended-support 1.0.2 gets the PKCS#7 fix in 1.0.2zn. [CVE-2025-69420](https://openssl-library.org/news/vulnerabilities/#CVE-2025-69420) · [CVE-2026-22796](https://openssl-library.org/news/vulnerabilities/#CVE-2026-22796)

## PKCS#12 import and validation

### PBMAC1 key validation in PKCS#12

*Source: `4.0.0`.*

Version 4.0.1 rejects insecurely short HMAC keys in PBMAC1-protected PKCS#12 files. A file accepted by 4.0.0 can fail integrity validation after the upgrade. [CVE-2026-34181](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-34181)

### PBMAC1 checks during PKCS#12 import

*Source: `3.5.0`, `security-advisories`.*

The PBMAC1 fix validates the PBKDF2 salt type and derived key length during MAC verification of PKCS#12 files. The affected branches first receive the fix in 3.4.4, 3.5.5, and 3.6.1. [CVE-2025-11187](https://openssl-library.org/news/vulnerabilities/#CVE-2025-11187)

### PKCS#12 friendly names, encrypted contents, and attributes

*Source: `security-advisories`.*

The first fixes for these PKCS#12 import paths are in 3.0.19, 3.3.6, 3.4.4, 3.5.5, 3.6.1, and extended-support 1.1.1ze. Audit `PKCS12_get_friendlyname()` calls separately from `PKCS12_parse()` because friendly-name conversion uses a distinct path, and use 1.0.2zn or later on extended-support 1.0.2 for the encrypted-contents fix. [CVE-2025-69419](https://openssl-library.org/news/vulnerabilities/#CVE-2025-69419) · [CVE-2025-69421](https://openssl-library.org/news/vulnerabilities/#CVE-2025-69421) · [CVE-2026-22795](https://openssl-library.org/news/vulnerabilities/#CVE-2026-22795)

## Signature verification in the CLI

### One-shot signature verification in `openssl dgst`

*Source: `3.5.0`, `security-advisories`.*

Version 3.5.5 fixes silent truncation of inputs larger than 16 MiB on the `openssl dgst` one-shot path (CVE-2025-15469). OpenSSL 3.6.1 also fixes the one-shot CLI path used for Ed25519, Ed448, and ML-DSA. Reverify oversized files signed on an affected CLI with a full-message verifier, such as the library signing API's verification counterpart. [CVE-2025-15469](https://openssl-library.org/news/vulnerabilities/#CVE-2025-15469)

## Cipher authentication, key validation, and timing

### RFC 3211 unwrapping, ARM64 SM2 timing, and HTTP proxy exclusions

*Source: `3.5.0`.*

Version 3.5.4 fixes RFC 3211 KEK unwrapping (CVE-2025-9230), an SM2 timing side channel on 64-bit ARM (CVE-2025-9231), and an out-of-bounds read in the HTTP client's `no_proxy` handling (CVE-2025-9232).

*Source: `security-advisories`.*

The RFC 3211, ARM64 SM2, and HTTP proxy exclusion fixes also shipped in 3.2.6, 3.3.5, and 3.4.3. Version 3.0.18 fixes RFC 3211 and the HTTP issue, which concerns IPv6-literal URLs with `no_proxy` set and begins at 3.0.16, 3.2.4, and 3.3.3 on those branches. [CVE-2025-9230](https://openssl-library.org/news/vulnerabilities/#CVE-2025-9230) · [CVE-2025-9231](https://openssl-library.org/news/vulnerabilities/#CVE-2025-9231) · [CVE-2025-9232](https://openssl-library.org/news/vulnerabilities/#CVE-2025-9232)

### AES-OCB one-shot IV handling

*Source: `4.0.0`.*

On 4.0.0, `EVP_Cipher()` can discard the caller's AES-OCB IV, causing nonce reuse. Use `EVP_CipherUpdate()` and `EVP_CipherFinal_ex()` for AES-OCB, or upgrade to 4.0.1 for the one-shot fix. [CVE-2026-45445](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-45445)

### One-shot AEAD with empty ciphertext

*Source: `4.0.0`.*

Use 4.0.2 or later if decryption relies on `EVP_Cipher()` to verify tags on empty ChaCha20-Poly1305 or AES-OCB ciphertexts. The same release fixes tag checking for empty ciphertext in CCM mode. [CVE-2026-75803](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-75803), [4.0.2 release](https://github.com/openssl/openssl/releases/tag/openssl-4.0.2)

### Empty AES-SIV and AES-GCM-SIV messages

*Source: `4.0.0`.*

Version 4.0.1 fixes incorrect authentication of associated data when an application using AES-SIV or AES-GCM-SIV through EVP proceeds directly to `EVP_DecryptFinal_ex()` for an empty ciphertext. [CVE-2026-45446](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-45446)

### DHX subgroup validation

*Source: `4.0.0`.*

Use 4.0.1 or later for X9.42 DHX peer validation with `EVP_PKEY_derive_set_peer()`, particularly when using long-lived private keys. The fix checks subgroup membership against the local key parameters and also applies to the FIPS provider. [CVE-2026-42770](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-42770)

### AES-OCB through low-level APIs

*Source: `security-advisories`.*

Use EVP for OCB if calling `CRYPTO_ocb128_encrypt()` or `CRYPTO_ocb128_decrypt()` directly on a hardware-accelerated build, where a partial final block can be left unprotected. The low-level fixes first shipped in 3.0.19, 3.3.6, 3.4.4, 3.5.5, 3.6.1, and extended-support 1.1.1ze. [CVE-2025-69418](https://openssl-library.org/news/vulnerabilities/#CVE-2025-69418)

### ECDSA signing in the FIPS provider

*Source: `security-advisories`.*

The ECDSA timing fix also applies to the FIPS provider, including for NIST P-521 signing. The first fixed 3.x releases on the affected branches are 3.0.16, 3.1.8, 3.2.4, 3.3.3, and 3.4.1, so check the provider version separately when it is deployed independently of the library. [CVE-2024-13176](https://openssl-library.org/news/vulnerabilities/#CVE-2024-13176)

### Non-NIST EC and SM2 timing

*Source: `2026-09-openssl-openssl-release-notes`.*

Versions 3.4.8, 3.5.9, 3.6.5, and 4.0.3 fix timing side channels in non-NIST EC scalar multiplication and SM2 signature generation. They also fix non-constant-time SM2 scalar multiplication on ARM64 and RISC-V. [CVE-2026-54872](https://openssl-library.org/news/vulnerabilities/#CVE-2026-54872) · [CVE-2026-77696](https://openssl-library.org/news/vulnerabilities/#CVE-2026-77696) · [CVE-2026-54875](https://openssl-library.org/news/vulnerabilities/#CVE-2026-54875)

### AES-SIV authentication result

*Source: `2026-09-openssl-openssl-release-notes`.*

Versions 3.5.9, 3.6.5, and 4.0.3 fix an AES-SIV decryption bug where `EVP_DecryptFinal()` could report a stale success result after authentication failed. [3.5.9 release](https://github.com/openssl/openssl/releases/tag/openssl-3.5.9) · [3.6.5 release](https://github.com/openssl/openssl/releases/tag/openssl-3.6.5) · [4.0.3 release](https://github.com/openssl/openssl/releases/tag/openssl-4.0.3)

## Certificate, ASN.1, and OCSP validation

### Rejected certificate purposes

*Source: `3.5.0`.*

Use 3.5.1 or later when setting rejected purposes with `openssl x509`. In 3.5.0, asking the command to add a rejected purpose can add a trusted purpose (CVE-2025-4575).

### TLS client OCSP response handling

*Source: `4.0.0`.*

Version 4.0.1 fixes a TLS client double-free during stapled OCSP response checking. Version 4.0.2 fixes a separate leak when a response contains no entries and the client enables `X509_V_FLAG_OCSP_RESP_CHECK` or `X509_V_FLAG_OCSP_RESP_CHECK_ALL`. [CVE-2026-35188](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-35188), [CVE-2026-54876](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-54876)

### Whole-chain OCSP with partial chains

*Source: `4.0.0`.*

Use 4.0.1 or later when combining `X509_V_FLAG_OCSP_RESP_CHECK_ALL` with `X509_V_FLAG_PARTIAL_CHAIN`. On 4.0.0, verification can crash if the trusted anchor is not self-signed. [CVE-2026-42765](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-42765)

### Large ASN.1 inputs

*Source: `4.0.0`.*

Version 4.0.1 fixes an over-read in direct `d2i_*` parsing of DER primitive contents larger than 2 GiB on 64-bit Unix-like systems. It also fixes a separate overflow in multibyte string conversion affecting applications that accept very large inputs through `ASN1_mbstring_copy()`, `ASN1_mbstring_ncopy()`, or custom ASN.1 string types. [CVE-2026-34180](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-34180), [CVE-2026-7383](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-7383)

### X.509 email verification parameters

*Source: `4.0.0`.*

Version 4.0.1 corrects the local-part length used by `X509_VERIFY_PARAM_set1_email()` and `X509_VERIFY_PARAM_add1_email()`. On 4.0.0, the 64-octet local-part limit can be missed, and validation can read beyond the input. [CVE-2026-42771](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-42771)

### Enabling X.509 policy checking

*Source: `security-advisories`.*

When adding certificate policies with `X509_VERIFY_PARAM_add0_policy()`, enable checks explicitly with `X509_VERIFY_PARAM_set_flags(param, X509_V_FLAG_POLICY_CHECK)`. `X509_VERIFY_PARAM_set1_policies()` sets the list and enables checking in one call. [CVE-2023-0466](https://openssl-library.org/news/vulnerabilities/#CVE-2023-0466)

### Relative CRL distribution points

*Source: `2026-09-openssl-openssl-release-notes`.*

Versions 3.4.8, 3.5.9, 3.6.5, and 4.0.3 fix excessive memory allocation when processing relative CRL distribution points. [CVE-2026-35189](https://openssl-library.org/news/vulnerabilities/#CVE-2026-35189)

### Concurrent X.509 extension access

*Source: `2026-09-openssl-openssl-release-notes`.*

On the 4.0 branch, use 4.0.3 or later for the fix to a use-after-free in the X.509 extension cache under concurrent use. [CVE-2026-84783](https://openssl-library.org/news/vulnerabilities/#CVE-2026-84783)

## CMP and CRMF message processing

### CMP password protection

*Source: `4.0.0`.*

Version 4.0.2 fixes a crash when validating malformed password-based MAC parameters. This affects CMP servers that accept password-based protection and clients that verify it in server responses. [CVE-2026-63076](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-63076)

### CMP expected-sender checks

*Source: `4.0.0`.*

Version 4.0.2 fixes a response-validation crash that can affect CMP clients with an explicit expected sender or a pinned server certificate. With a pinned certificate, its subject is the default expected sender. [CVE-2026-63073](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-63073)

### CMP certificate caching

*Source: `4.0.0`.*

Version 4.0.2 discards `extraCerts` from rejected CMP messages. Servers that reuse an `OSSL_CMP_CTX` across requests can accumulate those certificates indefinitely on earlier 4.0 releases. [CVE-2026-63074](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-63074)

### CMP root CA rollover

*Source: `4.0.0`.*

Use 4.0.1 or later for CMP root CA rollover with `OSSL_CMP_get1_rootCaKeyUpdate()`. The fix restores verification of the `newWithOld` certificate against the old root. [CVE-2026-42769](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-42769)

### CRMF encrypted enrollment responses

*Source: `4.0.0`.*

Version 4.0.1 fixes a CMP client crash in CRMF `EncryptedValue` decryption when the response omits required cipher parameters. [CVE-2026-42767](https://www.openssl-library.org/news/vulnerabilities-4.0/#CVE-2026-42767)

### CMP client revocation responses

*Source: `2026-09-openssl-openssl-release-notes`.*

Versions 3.4.8, 3.5.9, 3.6.5, and 4.0.3 fix a crash when a CMP client handles a revocation response. [CVE-2026-75805](https://openssl-library.org/news/vulnerabilities/#CVE-2026-75805)

## BIO filters and partial writes

### Line-buffering BIOs over short-writing BIOs

*Source: `security-advisories`.*

Applications that explicitly stack `BIO_f_linebuffer()` over a BIO that can short-write should use 3.0.19, 3.3.6, 3.4.4, 3.5.5, or 3.6.1 or later on their respective branches. The fix also shipped in extended-support 1.1.1ze and 1.0.2zn. [CVE-2025-68160](https://openssl-library.org/news/vulnerabilities/#CVE-2025-68160)

### Base64 BIO short writes

*Source: `2026-09-openssl-openssl-release-notes`.*

Version 4.0.3 fixes a regression introduced in 4.0 where the base64 encoding BIO filter could lose encoded data if a downstream BIO accepted only part of a write. [4.0.3 release](https://github.com/openssl/openssl/releases/tag/openssl-4.0.3)
