# Cryptography and Compression

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Crypto migrations, error handling, FIPS, and provider configuration](#crypto-migrations-error-handling-fips-and-provider-configuration)
- [Key formats, metadata, encapsulation, and agreement](#key-formats-metadata-encapsulation-and-agreement)
- [Signatures and authenticated encryption](#signatures-and-authenticated-encryption)
- [Hashing, key derivation, and UUIDs](#hashing-key-derivation-and-uuids)
- [Compression formats, dictionaries, and validation](#compression-formats-dictionaries-and-validation)
- [ZIP archives](#zip-archives)

## Crypto migrations, error handling, FIPS, and provider configuration

### Short GCM authentication tags

**Source batch: 26.0.0.**

A GCM decipher created without `authTagLength` now rejects short authentication tags as `DEP0182` reaches end of life. Set `authTagLength` to the tag size in bytes when creating the decipher. [GCM change](https://github.com/nodejs/node/pull/61084)

### Cryptography deprecations and removals

**Source batch: 25.0.0.**

Give SHAKE128 and SHAKE256 an explicit output length, for example `createHash('shake256', { outputLength: 32 })`, to avoid the new runtime deprecation. `ECDH#setPublicKey()` is runtime-deprecated, and the old RSA-PSS key generation options `hash` and `mgf1Hash` reached end of life in favor of `hashAlgorithm` and `mgf1HashAlgorithm`. [SHAKE lengths](https://github.com/nodejs/node/pull/59008) · [ECDH setter](https://github.com/nodejs/node/pull/58620) · [RSA-PSS options](https://github.com/nodejs/node/pull/58706)

### CryptoKey inputs

**Source batch: 25.9.0.**

Passing `CryptoKey` objects to `node:crypto` APIs is now documentation-deprecated. QUIC also removed `CryptoKey` support from the session `keys` option. [CryptoKey deprecation](https://github.com/nodejs/node/pull/62321) · [QUIC removal](https://github.com/nodejs/node/pull/62335)

### Repeated HMAC finalization

**Source batch: nodejs-24.20.0-changelog-part-001.**

24.18.0 adds documentation-only deprecation `DEP0206` for repeated `Hmac.digest()` calls. Finalize each HMAC once and keep the digest if it is needed again. [HMAC deprecation](https://github.com/nodejs/node/pull/63121)

### Changed error codes

**Source batch: 23.0.0.**

TLS PSK identity-hint failures now use `ERR_TLS_PSK_SET_IDENTITY_HINT_FAILED`, correcting the old `IDENTIY` spelling. `ERR_CRYPTO_SCRYPT_INVALID_PARAMETER` was removed, so update handlers that match that code.

### OpenSSL details on asynchronous crypto errors

**Source batch: 26.0.0.**

Errors from asynchronous crypto jobs now include available OpenSSL error details. [Async error details](https://github.com/nodejs/node/pull/62348)

### Argon2 in FIPS mode

**Source batch: 26.7.0.**

Argon2 now respects FIPS mode. Select a FIPS-approved key derivation function when running with FIPS enabled. [FIPS behavior](https://github.com/nodejs/node/pull/64776)

### Web Crypto in FIPS mode

**Source batch: 26.8.0.**

With FIPS mode enabled, Web Crypto now disables non-FIPS algorithm paths. Use FIPS-approved algorithms for workloads running in this mode. [Web Crypto FIPS enforcement](https://github.com/nodejs/node/pull/65172)

### Detecting BoringSSL builds

**Source batch: 24.2.0.**

Check `crypto.constants.OPENSSL_IS_BORINGSSL` before applying behavior specific to builds linked against BoringSSL.

### Algorithms in BoringSSL builds

**Source batch: 24.18.0.**

Builds linked against BoringSSL now support ML-DSA and ML-KEM, and offer AES-KW and ChaCha20-Poly1305 through Web Crypto. [BoringSSL algorithm support](https://github.com/nodejs/node/pull/63255)

### Empty OpenSSL configuration setting

**Source batch: nodejs-26.6.0-changelog-part-001.**

An explicitly empty `OPENSSL_CONF` skips OpenSSL configuration loading. On a POSIX shell, `OPENSSL_CONF= node app.js` applies that setting to one invocation. [OpenSSL configuration](https://github.com/nodejs/node/pull/64949)

## Key formats, metadata, encapsulation, and agreement

### Key encapsulation in `node:crypto`

**Source batch: 24.7.0.**

Call `encapsulate(publicKey)` to produce a shared key and ciphertext, then pass the ciphertext and the recipient's private key to `decapsulate()` to recover the same shared key. The key type selects ML-KEM, DHKEM, or RSASVE.

```js
import { decapsulate, encapsulate, generateKeyPairSync } from 'node:crypto';

const { publicKey, privateKey } = generateKeyPairSync('ml-kem-768');
const { sharedKey, ciphertext } = encapsulate(publicKey);
console.log(sharedKey.equals(decapsulate(privateKey, ciphertext))); // true
```

### Key agreement with Diffie–Hellman

**Source batch: 23.11.0.** Asynchronous Diffie–Hellman.

Pass an error-first callback as the second argument to `crypto.diffieHellman()` to compute the shared secret asynchronously. The callback receives the secret as a `Buffer`.

```js
import { diffieHellman, generateKeyPairSync } from 'node:crypto';

const { privateKey } = generateKeyPairSync('x25519');
const { publicKey } = generateKeyPairSync('x25519');
diffieHellman({ privateKey, publicKey }, (error, secret) => {
  if (error) throw error;
  console.log(secret.length);
});
```

**Source batch: 24.18.0.** Encoded keys for Diffie–Hellman.

`crypto.diffieHellman()` accepts encoded key data directly in `privateKey` and `publicKey`. This lets applications pass PEM keys without constructing `KeyObject` instances first. [Key input change](https://github.com/nodejs/node/pull/62527)

```js
import { diffieHellman, generateKeyPairSync } from 'node:crypto';

const alice = generateKeyPairSync('x25519');
const bob = generateKeyPairSync('x25519');
const secret = diffieHellman({
  privateKey: alice.privateKey.export({ type: 'pkcs8', format: 'pem' }),
  publicKey: bob.publicKey.export({ type: 'spki', format: 'pem' }),
});
```

### Raw key formats in `node:crypto`

**Source batch: 26.0.0.**

The `KeyObject` APIs support importing and exporting raw key material. Key-pair generation also accepts raw output formats. [Raw key formats](https://github.com/nodejs/node/pull/62240) · [Key generation](https://github.com/nodejs/node/pull/62480)

### Seed-only PKCS#8 export

**Source batch: 26.0.0.**

By default, PKCS#8 exports of ML-KEM and ML-DSA private keys encode only the seed. Check that systems consuming these exports accept the seed-only format. [Export default](https://github.com/nodejs/node/pull/62178)

### PKCS#8 seeds for ML-KEM and ML-DSA

**Source batch: 25.9.0.**

`SubtleCrypto.importKey()` requires a seed in PKCS#8 private keys for ML-KEM and ML-DSA. Imports of seedless keys are rejected. [Key import change](https://github.com/nodejs/node/pull/62218)

### ML-KEM and SLH-DSA JSON Web Keys

**Source batch: 24.18.0.**

ML-KEM and SLH-DSA keys now support JSON Web Key (`jwk`) import and export. [JWK support](https://github.com/nodejs/node/pull/62706)

### Private keys from OpenSSL STORE loaders

**Source batch: 26.7.0.**

Node.js can load private keys through OpenSSL STORE loaders. A configured loader can resolve a key URI for a scheme it supports. [Private key loading](https://github.com/nodejs/node/pull/63949)

### X.509 signature algorithms

**Source batch: 24.9.0.**

An `X509Certificate` exposes the certificate signature algorithm as a name in `signatureAlgorithm` and as an object identifier in `signatureAlgorithmOid`.

### Web Crypto key metadata

**Source batch: 23.4.0.** Stable object identity for CryptoKey properties.

Repeated reads of `key.usages` or `key.algorithm` return the same object for each property on a given `CryptoKey`.

**Source batch: 24.7.0.**

`CryptoKey.algorithm` and `CryptoKey.usages` expose cached copies of the key metadata. Web Crypto operations use the key's internal algorithm and usage records.

### Non-extractable Web Crypto keys

**Source batch: 26.0.0.**

Exporting a non-extractable `CryptoKey` rejects with a `DOMException` named `InvalidAccessError`. [Error name](https://github.com/nodejs/node/pull/60830)

## Signatures and authenticated encryption

### ML-DSA signing and verification

**Source batch: 24.6.0.**

`node:crypto` supports ML-DSA key objects for `sign()` and `verify()`. Choose `ml-dsa-44`, `ml-dsa-65`, or `ml-dsa-87` when generating the key pair and pass `null` as the algorithm to select signing by key type.

```js
import { generateKeyPairSync, sign, verify } from 'node:crypto';

const { privateKey, publicKey } = generateKeyPairSync('ml-dsa-65');
const message = Buffer.from('release manifest');
const signature = sign(null, message, privateKey);
console.log(verify(null, message, publicKey, signature)); // true
```

### Signature contexts

**Source batch: 24.8.0.** Ed448 and ML-DSA signature contexts.

Pass the same `context` bytes at signing and verification to bind a signature to an application or protocol. With `node:crypto`, put `context` in the key options. With Web Crypto, put it in the algorithm object passed to `subtle.sign()` and `subtle.verify()`, for example `{ name: 'ML-DSA-65', context }`.

```js
import { generateKeyPairSync, sign, verify } from 'node:crypto';

const { privateKey, publicKey } = generateKeyPairSync('ml-dsa-65');
const data = Buffer.from('release manifest');
const context = Buffer.from('release-signing');
const signature = sign(null, data, { key: privateKey, context });
console.log(verify(null, data, { key: publicKey, context }, signature)); // true
```

**Source batch: 26.0.0.** Ed25519 signature contexts.

Ed25519 supports a `context` parameter. Pass the same context bytes when signing and verifying. [Ed25519 change](https://github.com/nodejs/node/pull/62474)

```js
import { generateKeyPairSync, sign, verify } from 'node:crypto';

const { privateKey, publicKey } = generateKeyPairSync('ed25519');
const data = Buffer.from('release manifest');
const context = Buffer.from('release-signing');
const signature = sign(null, data, { key: privateKey, context });
console.log(verify(null, data, { key: publicKey, context }, signature));
```

### SLH-DSA signatures in `node:crypto`

**Source batch: 24.8.0.**

Generate an SLH-DSA key pair with a parameter set such as `generateKeyPairSync('slh-dsa-sha2-128s')`. Use the resulting key objects with the one-shot `sign()` and `verify()` functions, passing `null` as the algorithm to select it from the key.

### EdDSA verification

**Source batch: 26.5.0.**

EdDSA signature verification now rejects small-order points. [EdDSA verification change](https://github.com/nodejs/node/pull/64026)

### Stable Ed25519 and X25519 in WebCrypto

**Source batch: 23.5.0.**

WebCrypto use of `Ed25519` and `X25519` no longer emits an experimental warning.

### RSA-PSS salt length in 25.2.1

**Source batch: 25.2.0.**

25.2.1 restores the documented RSA-PSS default when `saltLength` is omitted. Pass `saltLength` explicitly when a signature protocol requires a specific value. [RSA-PSS default fix](https://github.com/nodejs/node/pull/60662)

### SIV and GCM-SIV ciphers

**Source batch: 26.8.0.**

`createCipheriv()` and `createDecipheriv()` in `node:crypto` now support SIV and GCM-SIV modes. Check `crypto.getCiphers()` for the cipher names available in the running build. [Cipher mode support](https://github.com/nodejs/node/pull/63411)

### RSA-OAEP MGF1 digest

**Source batch: 26.8.0.**

Use the RSA-OAEP `mgf1Hash` option when a peer requires a specific digest for the mask generation function. [RSA-OAEP option](https://github.com/nodejs/node/pull/65073)

### Web Crypto cipher output lengths

**Source batch: 26.3.1.**

Web Crypto now rejects cipher operations whose output length exceeds the supported range. [Cipher output length check](https://github.com/nodejs/node/commit/98fbc89211)

## Hashing, key derivation, and UUIDs

### One-shot hashes

**Source batch: 24.4.0.** Variable-length one-shot hashes.

Pass `outputLength` in the third argument to `crypto.hash()` to choose the digest length in bytes for an extendable-output function such as SHAKE256.

```js
import { hash } from 'node:crypto';

const digest = hash('shake256', 'hello', { outputLength: 32 });
console.log(digest.length); // 64 hex characters
```

**Source batch: 24.13.0.** Stable one-shot hashing in 24.13.1.

`crypto.hash()` is now stable. [Hash API stability](https://github.com/nodejs/node/pull/60994)

### Built-in Argon2

**Source batch: 24.7.0.**

Use `argon2()` with a callback or `argon2Sync()` to derive a raw key. Pass a random salt as `nonce` and set the memory cost in KiB.

```js
import { argon2Sync, randomBytes } from 'node:crypto';

const key = argon2Sync('argon2id', {
  message: Buffer.from('example password'),
  nonce: randomBytes(16),
  parallelism: 1,
  tagLength: 32,
  memory: 65536,
  passes: 3,
});
```

### Argon2 in Web Crypto

**Source batch: 24.8.0.**

Use `Argon2id`, `Argon2i`, or `Argon2d` for key derivation through `SubtleCrypto`. Import the password bytes as a `raw-secret` key and supply the salt and cost parameters when deriving bits.

```js
const { subtle } = crypto;
const password = new TextEncoder().encode('example password');
const key = await subtle.importKey('raw-secret', password, 'Argon2id', false, ['deriveBits']);
const bits = await subtle.deriveBits({
  name: 'Argon2id',
  nonce: crypto.getRandomValues(new Uint8Array(16)),
  memory: 65536,
  passes: 3,
  parallelism: 1,
}, key, 256);
```

### Stable Argon2 and key encapsulation

**Source batch: 26.4.0.**

The Argon2 and key encapsulation and decapsulation APIs in `node:crypto` are now stable. [Crypto API stability](https://github.com/nodejs/node/pull/63924)

### Modern algorithms in Web Crypto

**Source batch: 24.7.0.**

Web Crypto adds AES-OCB, ChaCha20-Poly1305, ML-DSA, ML-KEM, SHA-3, and SHAKE. Check support for an operation and algorithm with `SubtleCrypto.supports('digest', 'SHA3-256')`, for example, and derive a public key from an asymmetric private key with `subtle.getPublicKey(privateKey, keyUsages)`. Supply an explicit `length` when generating an HMAC key with a SHA-3 hash.

### Web Crypto KMAC and cSHAKE output lengths

**Source batch: 24.8.0.** KMAC in Web Crypto.

Use `KMAC128` or `KMAC256` with `subtle.sign()` and `subtle.verify()` to authenticate messages with a shared key. The signing algorithm object specifies the tag length in bits.

```js
const { subtle } = crypto;
const key = await subtle.generateKey({ name: 'KMAC128', length: 256 }, false, ['sign']);
const tag = await subtle.sign({ name: 'KMAC128', length: 256 }, key, new Uint8Array([1, 2, 3]));
```

**Source batch: 25.9.0.** Web Crypto output lengths for cSHAKE and KMAC.

Use `outputLength` in place of `length` in cSHAKE digest and KMAC operation parameters. KMAC key generation still uses `length` for the size of the key. [Parameter rename](https://github.com/nodejs/node/pull/61875)

```js
const key = await crypto.subtle.generateKey(
  { name: 'KMAC128', length: 256 }, false, ['sign']
)
const tag = await crypto.subtle.sign(
  { name: 'KMAC128', outputLength: 256 }, key, new Uint8Array([1, 2, 3])
)
```

### TurboSHAKE and KangarooTwelve

**Source batch: 25.9.0.**

Web Crypto supports TurboSHAKE and KangarooTwelve as extendable-output digest algorithms. [Web Crypto algorithms](https://github.com/nodejs/node/pull/62183)

### KangarooTwelve customization limit

**Source batch: 26.6.0.**

Keep the Web Crypto `KangarooTwelveParams.customization` value at 512 bytes or less. [Customization size limit](https://github.com/nodejs/node/pull/64557)

### Web Crypto derivation bit lengths

**Source batch: 23.3.0.** Zero-length HKDF and PBKDF2 derivation.

WebCrypto's `subtle.deriveBits()` accepts `0` as the bit length for both HKDF and PBKDF2 and returns an empty `ArrayBuffer`.

**Source batch: 23.4.0.** WebCrypto derivation with bit lengths.

For ECDH, X25519, and X448, `subtle.deriveBits()` accepts lengths such as 13 bits and returns the result in a whole-byte `ArrayBuffer`.

**Source batch: 26.4.0.** Non-byte-aligned Web Crypto lengths.

Web Crypto expands support for bit lengths that are not multiples of eight, including for cSHAKE. [Bit-length support](https://github.com/nodejs/node/pull/63988)

### Time-ordered UUIDs in 24.16.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

Generate a UUID version 7 with `randomUUIDv7()` from `node:crypto` when IDs should sort by their embedded millisecond timestamp. [UUIDv7 support](https://github.com/nodejs/node/pull/62553)

## Compression formats, dictionaries, and validation

### Zstandard compression and dictionaries

**Source batch: 23.8.0.** Experimental Zstandard compression.

`node:zlib` adds experimental Zstandard support, including the `createZstdCompress()` and `createZstdDecompress()` stream factories and one-shot functions.

```js
import { zstdCompressSync, zstdDecompressSync } from 'node:zlib';

const compressed = zstdCompressSync(Buffer.from('hello'));
console.log(zstdDecompressSync(compressed).toString()); // hello
```

**Source batch: 24.6.0.** Zstandard dictionaries.

Pass the same `dictionary` to compression and decompression in `node:zlib`.

```js
import { zstdCompressSync, zstdDecompressSync } from 'node:zlib';

const options = { dictionary: Buffer.from('level=info component=worker') };
const compressed = zstdCompressSync(Buffer.from('level=info component=worker job=42'), options);
console.log(zstdDecompressSync(compressed, options).toString());
```

**Source batch: 26.7.0.** ArrayBuffer dictionaries for Zstandard.

The `dictionary` option for Zstandard in `node:zlib` now accepts an `ArrayBuffer` directly. [Zstandard dictionary types](https://github.com/nodejs/node/pull/64599)

**Source batch: 26.7.0.** Zstandard pledged source size.

Pass a safe integer when setting `pledgedSrcSize` for Zstandard compression. [Source size validation](https://github.com/nodejs/node/pull/64604)

**Source batch: 26.6.0.** Truncated Zstandard input.

Zstandard decompression in `node:zlib` now rejects incomplete input. Handle a truncated frame as a decompression error. [Zstandard truncation checks](https://github.com/nodejs/node/pull/64593)

### Brotli Web Streams

**Source batch: 24.7.0.**

Use `new CompressionStream('brotli')` and `new DecompressionStream('brotli')` for Brotli in Web Streams pipelines.

### Brotli compression dictionaries in 24.15.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

`node:zlib` supports Brotli compression with a preset dictionary. [Brotli dictionary support](https://github.com/nodejs/node/pull/61763)

### Web decompression endings

**Source batch: 24.2.0.** Trailing bytes in Web decompression streams.

`DecompressionStream` rejects trailing junk after the compressed data. If a protocol appends its own trailer, separate that trailer before passing the compressed bytes into the stream.

**Source batch: 26.5.0.** Strict decompression endings.

Set `rejectGarbageAfterEnd: true` in `node:zlib` decompression options to reject trailing input. A gzip `DecompressionStream` now rejects an additional gzip member after the first one. [Decompression option and gzip member validation](https://github.com/nodejs/node/pull/64023)

### Zlib write buffer bounds

**Source batch: 22.23.2.**

Zlib now throws when a write uses an out-of-bounds buffer range. [Write buffer bounds check](https://github.com/nodejs/node/commit/0d072480c3)

### Compression stream flush kinds

**Source batch: 24.19.0.**

Compression streams in `node:zlib`, including Brotli streams, now validate flush kinds. Use the constants for the stream's compression format when specifying an explicit flush kind. [Flush kind validation](https://github.com/nodejs/node/pull/63746)

## ZIP archives

### ZIP archives in `node:zlib`

**Source batch: 26.8.0.**

Use `ZipFile` for file-backed archives, `ZipBuffer` for in-memory archives, and `ZipEntry` for individual members. `ZipFile.close()` waits for an in-progress read to finish. [ZIP API](https://github.com/nodejs/node/pull/64339) · [File lifetime](https://github.com/nodejs/node/pull/65016)
