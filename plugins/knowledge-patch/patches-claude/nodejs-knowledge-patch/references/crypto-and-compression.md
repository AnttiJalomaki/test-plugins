# Cryptography and Compression

## Cryptography and key management

### Asynchronous Diffie–Hellman
Version boundary: Added in 23.11.0

Pass an optional `(err, secret)` callback as the second argument to `crypto.diffieHellman({ privateKey, publicKey }, callback)` to compute the shared secret asynchronously.

Source: <https://nodejs.org/en/blog/release/v23.11.0#notable-changes>

### Output length for one-shot XOF hashes
Version boundary: Added in 24.4.0

Pass `outputLength` in the options object to set the digest length in bytes for an extendable-output function. For example, `hash('shake256', 'message', { outputLength: 32 })` uses `hash` from `node:crypto` to produce a 32-byte digest.

Source: <https://nodejs.org/en/blog/release/v24.4.0#notable-changes>

### ML-DSA signing and verification
Version boundary: Added in 24.6.0

`node:crypto` supports ML-DSA keys as `KeyObject` instances and can use those keys with `sign()` and `verify()`.

Source: <https://nodejs.org/en/blog/release/v24.6.0#notable-changes>

### Key encapsulation in `node:crypto`
Version boundary: Added in 24.7.0

`crypto.encapsulate()` and `crypto.decapsulate()` support ML-KEM, DHKEM, and RSASVE. Node.js also supports ML-KEM keys as `KeyObject` instances.

Source: <https://nodejs.org/en/blog/release/v24.7.0#commits>

### Argon2 key derivation
Version boundary: Added in 24.7.0

`node:crypto` provides asynchronous `argon2()` and synchronous `argon2Sync()` for Argon2 key derivation.

Source: <https://nodejs.org/en/blog/release/v24.7.0#other-notable-changes>

### Ed448 and ML-DSA signature contexts
Version boundary: Added in 24.8.0

Both `node:crypto` and Web Crypto accept a `context` parameter for Ed448 and ML-DSA signatures.

Source: <https://nodejs.org/en/blog/release/v24.8.0#other-notable-changes>

### SLH-DSA in `node:crypto`
Version boundary: Added in 24.8.0

SLH-DSA keys are supported as `KeyObject` instances and can be used with `crypto.sign()` and `crypto.verify()`.

Source: <https://nodejs.org/en/blog/release/v24.8.0#other-notable-changes>

### X.509 signature algorithm
Version boundary: Added in 24.9.0

Read `x509.signatureAlgorithm` on an `X509Certificate` to identify the algorithm used to sign the certificate.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### Default RSA-PSS salt length
Version boundary: Changed in 24.12.0

Node.js now uses the documented RSA-PSS salt length default when `saltLength` is omitted.

Source: <https://nodejs.org/en/blog/release/v24.12.0#commits>

### UUID version 7 generation
Version boundary: Added in 24.16.0

`randomUUIDv7()` from `node:crypto` generates UUIDs with a timestamp from a non-monotonic clock. Successive calls can produce IDs that sort out of generation order.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Key data in `crypto.diffieHellman()`
Version boundary: Changed in 24.18.0

`crypto.diffieHellman()` can now accept key data directly for its private and public keys.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Documentation-only deprecation for `Hmac.digest()`
Version boundary: Deprecated in 24.18.0

The deprecation associated with `Hmac.digest()` is documentation-only and is tracked as `DEP0206`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### `CryptoKey` in classic crypto APIs
Version boundary: Deprecated in 25.9.0

Passing Web Crypto `CryptoKey` objects to the classic `node:crypto` APIs is deprecated.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Short GCM authentication tags
Version boundary: Removed in 26.0.0

Implicit acceptance of GCM authentication tags shorter than 128 bits without an explicit `authTagLength` has reached end-of-life under DEP0182.

Source: <https://nodejs.org/en/blog/release/v26.0.0#deprecations-and-removals>

### Default PKCS#8 export for ML-KEM and ML-DSA
Version boundary: Changed in 26.0.0

PKCS#8 exports of ML-KEM and ML-DSA private keys default to seed-only encoding.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### Raw key formats in node:crypto
Version boundary: Added in 26.0.0

The `KeyObject` APIs support raw key formats. Key generation also recognizes raw formats.

Source: <https://nodejs.org/en/blog/release/v26.0.0>

### Ed25519 signature context
Version boundary: Added in 26.0.0

Ed25519 supports a signature `context` parameter.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-patch-commits>

### Stable Argon2 and key encapsulation
Version boundary: Changed in 26.4.0

Argon2, key encapsulation, and key decapsulation in `node:crypto` are now marked stable.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Private keys from OpenSSL STORE loaders
Version boundary: Added in 26.7.0

Node.js can load private keys through OpenSSL STORE loaders.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### OpenSSL errors from key derivation
Version boundary: Changed in 26.7.0

`node:crypto` preserves OpenSSL error details when OpenSSL-backed key derivation fails.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Argon2 in FIPS mode
Version boundary: Changed in 26.7.0

Argon2 key derivation now respects FIPS mode.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### SIV and GCM-SIV ciphers
Version boundary: Added in 26.8.0

The `Cipher` and `Decipher` APIs in `node:crypto` support SIV and GCM-SIV modes.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### RSA-OAEP MGF1 hash option
Version boundary: Added in 26.8.0

The RSA-OAEP option `mgf1Hash` selects the hash used by MGF1.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Empty OpenSSL configuration variable
Version boundary: unversioned, documented as of 2026-08-26

An explicitly empty `OPENSSL_CONF` skips OpenSSL configuration loading, as in `OPENSSL_CONF= node app.js`.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Default OpenSSL security level
Version boundary: unversioned, documented as of 2026-12-20

The 24.8.0 changelog documents OpenSSL security level 2 as the default.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## Web Crypto

### Zero-length Web Crypto derivation
Version boundary: Changed in 23.3.0

`SubtleCrypto.deriveBits()` now accepts `0` as the requested bit length for HKDF and PBKDF2.

Source: <https://nodejs.org/en/blog/release/v23.3.0#commits>

### Web Crypto key property identity
Version boundary: Changed in 23.4.0

Repeated reads of `CryptoKey.usages` or `CryptoKey.algorithm` on the same key return the same object for the respective property.

Source: nodejs-23.4.0-changelog-v23.md

### Web Crypto bit lengths
Version boundary: Changed in 23.4.0

`SubtleCrypto.deriveBits()` can accept a bit length that is not a multiple of eight.

Source: nodejs-23.4.0-changelog-v23.md

### Stable Ed25519 and X25519 in Web Crypto
Version boundary: Changed in 23.5.0

The Web Crypto algorithm identifiers `Ed25519` and `X25519` are now stable and no longer emit `ExperimentalWarning` when used.

Source: nodejs-23.5.0-changelog-v23.md

### Modern algorithms in Web Crypto
Version boundary: Added in 24.7.0

Node.js implements AES-OCB, ChaCha20-Poly1305, ML-DSA, ML-KEM, SHA-3, SHAKE, and `subtle.getPublicKey()` from the Web Crypto extension under incubation. Use the static `SubtleCrypto.supports()` method to check support for an operation and algorithm.

Source: <https://nodejs.org/en/blog/release/v24.7.0#modern-algorithms-in-web-cryptography-api>

### HMAC keys with SHA-3 in Web Crypto
Version boundary: Added in 24.7.0

Web Crypto requires an explicit HMAC key length with SHA-3 hashes.

Source: <https://nodejs.org/en/blog/release/v24.7.0#commits>

### Web Crypto key metadata
Version boundary: Changed in 24.7.0

`CryptoKey.algorithm` and `CryptoKey.usages` return cached copies. Mutating those copies leaves the key metadata used by Web Crypto operations intact.

Source: <https://nodejs.org/en/blog/release/v24.7.0#commits>

### KMAC in Web Crypto
Version boundary: Added in 24.8.0

Node.js Web Crypto supports the KMAC message authentication algorithms.

Source: <https://nodejs.org/en/blog/release/v24.8.0#other-notable-changes>

### Argon2 in Web Crypto
Version boundary: Added in 24.8.0

Node.js Web Crypto supports Argon2 for key derivation.

Source: <https://nodejs.org/en/blog/release/v24.8.0#other-notable-changes>

### JWK support for ML-KEM and SLH-DSA
Version boundary: Added in 24.18.0

Node.js supports JSON Web Keys for ML-KEM and SLH-DSA. ML-KEM JWKs with duplicate entries in `key_ops` are rejected.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### TurboSHAKE and KangarooTwelve in Web Crypto
Version boundary: Added in 25.9.0

Node.js Web Crypto supports the TurboSHAKE and KangarooTwelve algorithms.

Source: <https://nodejs.org/en/blog/release/v25.9.0#other-notable-changes>

### Web Crypto output length options
Version boundary: Changed in 25.9.0

Use `outputLength` in place of `length` in `CShakeParams` and `KmacParams`.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Seed requirement for Web Crypto PKCS#8 imports
Version boundary: Changed in 25.9.0

`SubtleCrypto` rejects ML-KEM and ML-DSA PKCS#8 key imports without a seed.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Web Crypto cipher output lengths
Version boundary: Changed in 26.3.1

Web Crypto now validates the output length of cipher operations (CVE-2026-48933).

Source: <https://nodejs.org/en/blog/release/v26.3.1>

### KangarooTwelve customization length
Version boundary: Changed in 26.6.0

Web Crypto limits `KangarooTwelveParams.customization` to 512 bytes.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Web Crypto in FIPS mode
Version boundary: Changed in 26.8.0

FIPS mode disables non-FIPS Web Crypto paths.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

## Compression and archives

### Out-of-bounds zlib write buffers
Version boundary: Changed in 22.23.2

A zlib write now throws if its write buffer is out of bounds.

Source: <https://raw.githubusercontent.com/nodejs/node/v22.23.2/doc/changelogs/CHANGELOG_V22.md>

### Experimental Zstandard streams
Version boundary: Added in 23.8.0

`node:zlib` supports Zstandard compression and decompression streams. The new Zstandard functions are experimental.

Source: <https://nodejs.org/en/blog/release/v23.8.0#support-for-the-zstd-compression-algorithm>

### Zstandard dictionaries
Version boundary: Added in 24.6.0

`zstdCompress()` and `zstdDecompress()` in `node:zlib` now accept dictionaries.

Source: <https://nodejs.org/en/blog/release/v24.6.0#notable-changes>

### Brotli in Web Streams
Version boundary: Added in 24.7.0

Use `new CompressionStream('brotli')` and `new DecompressionStream('brotli')` for Brotli compression and decompression in Web Streams.

Source: <https://nodejs.org/en/blog/release/v24.7.0#other-notable-changes>

### Brotli compression dictionaries
Version boundary: Added in 24.15.0

The Brotli APIs in `node:zlib` support preset compression dictionaries.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Compression stream flush validation
Version boundary: Changed in 24.19.0

`node:zlib` now validates the flush kind across its compression stream types, including Brotli streams.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Rejecting trailing compressed data
Version boundary: Added in 26.5.0

`node:zlib` exposes the `rejectGarbageAfterEnd` option for rejecting trailing data after the end of a compressed stream.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Trailing gzip members in Web Streams
Version boundary: Changed in 26.5.0

`DecompressionStream('gzip')` now rejects additional gzip members after the first member.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Truncated Zstandard input
Version boundary: Changed in 26.6.0

`node:zlib` rejects truncated Zstandard input.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Zstandard pledged source size validation
Version boundary: Changed in 26.7.0

When supplied, the Zstandard `pledgedSrcSize` option must be a safe integer.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Zstandard dictionaries from ArrayBuffers
Version boundary: Changed in 26.7.0

Zstandard accepts an `ArrayBuffer` as a dictionary.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### ZIP archive APIs
Version boundary: Added in 26.8.0

`node:zlib` exposes `ZipEntry`, `ZipFile`, and `ZipBuffer` for working with ZIP archives.

Source: <https://nodejs.org/en/blog/release/v26.8.0>
