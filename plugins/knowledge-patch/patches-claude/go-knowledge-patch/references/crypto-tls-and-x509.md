# Cryptography, TLS, and X.509

## Key operations, signatures, and cryptographic randomness

### Randomness in cryptographic tests

(1.26.0) Supplied readers are ignored by `dsa.GenerateKey`, `ecdh.Curve.GenerateKey`, `ecdsa.GenerateKey` and the randomized ECDSA signing APIs, `rand.Prime`, and RSA’s `GenerateKey`, `GenerateMultiPrimeKey`, and `EncryptPKCS1v15`. A nil reader in `ed25519.GenerateKey` now selects the built-in secure source even if `crypto/rand.Reader` was overridden. Use `testing/cryptotest.SetGlobalRandom` to make implicit cryptographic randomness deterministic for a test, or `GODEBUG=cryptocustomrand=1` for temporary compatibility.

### AES block methods

(1.24.0) `aes.NewCipher` now returns blocks that lack the previously available `NewCTR`, `NewGCM`, `NewCBCEncrypter`, and `NewCBCDecrypter` methods. Pass the block directly to package functions such as `cipher.NewGCM(block)`.

### Deterministic ECDSA signatures

(1.24.0) Pass a nil random reader to `(*ecdsa.PrivateKey).Sign` to use RFC 6979 deterministic signing, for example `key.Sign(nil, digest, crypto.SHA256)` for a SHA-256 digest.

### RSA private key validation

(1.24.0) `rsa.PrivateKey.Precompute` can run before `Validate`, and `x509.MarshalPKCS8PrivateKey` returns an error for an invalid RSA key. `x509.ParsePKCS1PrivateKey` and `x509.ParsePKCS8PrivateKey` now validate and use the encoded CRT values. Set `GODEBUG=x509rsacrt=0` to recompute those values when parsing.

### Raw ECDSA key encodings

(1.25.0) Use `ecdsa.ParseRawPrivateKey` and `(*ecdsa.PrivateKey).Bytes` for raw private keys. Use `ecdsa.ParseUncompressedPublicKey` and `(*ecdsa.PublicKey).Bytes` for uncompressed public keys.

### Message-oriented signing

(1.25.0) `crypto.SignMessage` passes the original message to a `crypto.MessageSigner` when available and falls back to `crypto.Signer.Sign` otherwise. `x509.CreateCertificate`, `CreateCertificateRequest`, and `CreateRevocationList` can now use signers that hash the message as part of the signing operation.

### Message-oriented signing in TLS

(1.26.0) For TLS 1.2 and later, a `tls.Certificate.PrivateKey` implementing `crypto.MessageSigner` receives the original message via `SignMessage`.

### Hybrid public-key encryption

(1.26.0) The standard-library package `crypto/hpke` implements RFC 9180 and supports post-quantum hybrid KEMs.

### ML-DSA signatures

(1.27) The new `crypto/mldsa` package implements the FIPS 204 post-quantum signature scheme. ML-DSA is supported by `crypto/x509` and `crypto/tls`.

### Hash state and extendable output

(1.25.0) All standard-library hash implementations now implement `hash.Cloner`, which copies the current state so subsequent writes can diverge. Use the `hash.XOF` interface for extendable-output functions such as SHAKE.

## TLS negotiation and key exchange

### Removed TLS compatibility settings

(1.27.0) The `tlsunsafeekm`, `tlsrsakex`, `tls3des`, `tls10server`, and `x509keypairleaf` GODEBUG settings were removed.

### Key exchange configuration and overrides

(1.24.0) `tls.Config.CurvePreferences` selects the enabled key exchanges when set. The TLS package determines their order.

(1.26.0) TLS now enables `tls.SecP256r1MLKEM768` and `tls.SecP384r1MLKEM1024` by default. To disable them, set `GODEBUG=tlssecpmlkem=0` or select the allowed groups explicitly in `tls.Config.CurvePreferences`.

(1.27.0) An explicit `tls.Config.CurvePreferences` list can enable hybrid key exchanges even when `GODEBUG=tlsmlkem=0` or `GODEBUG=tlssecpmlkem=0` is set. Those switches now affect only the default list used when `CurvePreferences` is nil.

### TLS negotiation defaults

(1.25.0) TLS servers now select the highest mutually supported protocol version, independent of the client's ordering. TLS 1.2 handshakes reject SHA-1 signatures by default (`GODEBUG=tlssha1=1` restores them), and FIPS 140-3 mode requires Extended Master Secret in TLS 1.2 and now allows Ed25519 and X25519MLKEM768.

### TLS handshake inspection and server ECH keys

(1.25.0) Read `tls.ConnectionState.CurveID` to identify the negotiated key exchange. Set `tls.Config.GetEncryptedClientHelloKeys` to select server keys when a client sends an Encrypted Client Hello extension.

## Certificate creation, parsing, and verification

### X.509 root overrides on Windows and macOS

(1.27.0) Setting `SSL_CERT_FILE` or `SSL_CERT_DIR` on Windows or macOS now loads roots from disk and selects Go's certificate verifier. Set `GODEBUG=x509sslcertoverrideplatform=0` to retain platform verification.

### CSR and CRL signing

(1.23.0) `x509.CreateCertificateRequest` and `x509.CreateRevocationList` return an error if a signature produced by the signer fails verification against its public key. `CreateCertificateRequest` now correctly supports RSA-PSS signature algorithms.

### X.509 certificate policies

(1.24.0) `x509.CreateCertificate` now reads policies from `Certificate.Policies` by default, and `GODEBUG=x509usepolicies=0` restores `Certificate.PolicyIdentifiers` as the input field. To constrain chain verification by acceptable policy OIDs, set `x509.VerifyOptions.CertificatePolicies`.

### Generated certificate key identifiers

(1.25.0) When `x509.CreateCertificate` generates a missing `SubjectKeyId`, it now uses truncated SHA-256. Set `GODEBUG=x509sha256skid=0` to select SHA-1.

### Stricter ASN.1 and certificate parsing

(1.25.0) `x509.ParseCertificate` rejects a negative `pathLenConstraint` in a Basic Constraints extension. It and `asn1.Unmarshal` and `asn1.UnmarshalWithParams` may also reject previously accepted malformed T61String and BMPString values.

### X.509 OID encoding

(1.23.0) `x509.OID` now implements `encoding.BinaryMarshaler`, `encoding.BinaryUnmarshaler`, `encoding.TextMarshaler`, and `encoding.TextUnmarshaler`. Use `x509.ParseOID` to construct one from a dotted string.

### X.509 distinguished name formatting

(1.27.0) The `crypto/x509/pkix` name format now renders string-valued attributes as text even for unrecognized OIDs. Code comparing rendered names can see different strings for attributes previously displayed as DER hex.

## FIPS modules and timing guarantees

### Selecting and inspecting a FIPS module

(1.26.0) Set `GOFIPS140=v1.26.0` at build time to select that frozen module, and use `fips140.Version()` to report the resolved version. Under `GODEBUG=fips140=only`, `fips140.WithoutEnforcement` can suspend strict checks for selected code, and `fips140.Enforced` reports whether they apply.

### Data-independent timing and inheritance

(1.24.0) Call `subtle.WithDataIndependentTiming(f)` to enable data-independent timing for supported instructions on ARM64 while `f` runs. Set `GODEBUG=dataindependenttiming=1` to enable the mode for the whole program.

(1.26.0) Goroutines started inside a `subtle.WithDataIndependentTiming` callback and their descendants inherit the mode for their lifetimes. C calls from that scope also inherit it, while calls from C into Go preserve the timing mode set by C for the duration of the Go call.

## Experimental secret cleanup

### Secret scopes and goroutine inheritance

(1.26.0) Build with `GOEXPERIMENT=runtimesecret` to use `runtime/secret` on Linux amd64 or arm64. The package can erase secret temporaries in registers, on the stack, and in new heap allocations.

(1.27.0) Goroutines started inside a `runtime/secret` scope now execute in secret mode themselves.
