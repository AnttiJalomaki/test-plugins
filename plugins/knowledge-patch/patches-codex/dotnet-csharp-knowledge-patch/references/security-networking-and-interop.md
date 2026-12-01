# Security, Networking, and Interop

## Security servicing and installation

### Security servicing update

*Source: `10.0.11`.*

Update .NET 10 deployments to runtime `10.0.11` for fixes to
CVE-2026-62898, CVE-2026-62899, CVE-2026-62900, CVE-2026-62901,
CVE-2026-62886, CVE-2026-62871, CVE-2026-70354, CVE-2026-62902,
CVE-2026-62897, and CVE-2026-62909.

### SDKs that include runtime 10.0.11

*Source: `10.0.11`.*

SDK versions `10.0.400`, `10.0.303`, and `10.0.111` include runtime `10.0.11`.

### Visual Studio version on Windows

*Source: `10.0.11`.*

The release recommends installing the latest update to Visual Studio 18.9 on Windows.

## Certificate export, key wrapping, and signers

### PKCS#12 export algorithms

*Source: `10.0`.*

Use `certificate.ExportPkcs12(Pkcs12ExportPbeParameters.Pbes2Aes256Sha256, password)` to select AES-256 and SHA-256 for a PFX. Use `Pkcs12TripleDesSha1` for legacy readers or pass a `PbeParameters` object to select the algorithms and iteration count explicitly.

### AES Key Wrap with Padding

*Source: `10.0`.*

Use `Aes.DecryptKeyWrapPadded` to unwrap an RFC 5649 key. Set the key-encryption key on the `Aes` instance and read the returned number of bytes from the destination span.

```csharp
using var aes = Aes.Create();
aes.SetKey(keyEncryptionKey);
int length = aes.DecryptKeyWrapPadded(wrappedKey, destination);
```

### Unpadded AES Key Wrap

*Source: `2026-12-net-and-c-documentation`.*

Use `Aes.EncryptKeyWrap` and `Aes.DecryptKeyWrap` when the key format calls for unpadded AES Key Wrap.

### Nullable COSE signer key

*Source: `10.0-guides`.*

Check `CoseSigner.Key` for null before dereferencing it. A signer can now expose a null key.

## Post-quantum cryptography and key agreement

### Post-quantum private-key names

*Source: `10.0-guides`.*

Replace `SecretKey` with `PrivateKey` in references to the renamed `MLDsa` and `SlhDsa` members.

### Post-quantum keys and platform support

*Source: `10.0`.*

`MLKem`, `MLDsa`, and `SlhDsa` generate and import keys through static methods such as `MLKem.GenerateKey(MLKemAlgorithm.MLKem768)`. Check the type's `IsSupported` property first because platform support requires OpenSSL 3.5+ or Windows CNG with post-quantum support. `MLDsa`, `SlhDsa`, and `CompositeMLDsa` carry the experimental diagnostic `SYSLIB5006`, and some `MLKem` methods are also experimental.

### Prehashed and external-mu ML-DSA

*Source: `10.0`.*

`SignPreHash` and `VerifyPreHash` take a digest and its dotted-decimal algorithm OID. For example, call `key.SignPreHash(SHA3_256.HashData(data), "2.16.840.1.101.3.4.2.8")`. Use `SignMu(externalMu)` and `VerifyMu(externalMu, signature)` when the caller provides the external mu value.

### Composite ML-DSA

*Source: `10.0`.*

Use `CompositeMLDsa` for the supported ML-DSA/RSA combinations. For example, generate a signing key with `CompositeMLDsa.GenerateKey(CompositeMLDsaAlgorithm.MLDsa65WithRSA4096Pss)` and sign with `key.SignData(data)`.

### HPKE and ML-KEM

*Source: `2026-12-net-and-c-documentation`.*

.NET 11 exposes experimental composite ML-KEM and Hybrid Public Key Encryption APIs, with managed HPKE implementations for supported suites. `EnvelopedCms` also supports ML-KEM recipients.

### X25519 key exchange

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

Use `System.Security.Cryptography.X25519DiffieHellman` for X25519 key agreement.

## Native cryptography and library lookup

### OpenSSL platform requirements

*Source: `10.0-guides`.*

Unix deployments that use OpenSSL require version 1.1.1 or later. Switch macOS callers of OpenSSL cryptographic primitives to platform-neutral APIs.

### Native library version overrides

*Source: `10.0-guides`.*

Update launch environments to use `DOTNET_OPENSSL_VERSION_OVERRIDE` for OpenSSL and `DOTNET_ICU_VERSION_OVERRIDE` for ICU.

### Native library search paths

*Source: `10.0-guides`.*

Single-file deployment drops the executable-directory search for native libraries. `DllImportSearchPath.AssemblyDirectory` restricts lookup to the assembly directory, so configure an explicit search location if deployment depended on the previous probing behavior.

## TLS, HTTP, DNS, and QUIC

### Opt-in TLS 1.3 for macOS clients

*Source: `10.0`.*

Set `AppContext.SetSwitch("System.Net.Security.UseNetworkFramework", true)` or launch with `DOTNET_SYSTEM_NET_SECURITY_USENETWORKFRAMEWORK=1` to enable Network.framework-backed client TLS for `SslStream` and `HttpClient`. The new stack may drop TLS 1.0 and 1.1 support and may reject some Unicode hostnames, for which ASCII A-labels are preferable.

### Caller-driven TLS sessions

*Source: `2026-12-net-and-c-documentation`.*

`TlsBufferSession` and `TlsSocketSession` provide experimental APIs for applications that drive the TLS session themselves.

### HTTP/3 in trimmed apps

*Source: `10.0-guides`.*

Publishing with `<PublishTrimmed>true</PublishTrimmed>` disables HTTP/3 support by default.

### Browser HTTP responses

*Source: `10.0-guides`.*

Browser HTTP clients stream response bodies by default. Code that needs the complete body in memory can explicitly buffer the response content.

### HTTP connection behavior

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

HTTP/2 automatically downgrades for Windows authentication. HTTP clients can also use request-body compression wrappers and configure connection eviction.

### Initial HTTP/2 stream limit

*Source: `2026-12-net-and-c-documentation`.*

Set `SocketsHttpHandler.InitialHttp2MaxConcurrentStreams` to cap HTTP/2 stream concurrency before the server sends its `SETTINGS` frame.

### Typed DNS resolution

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

The networking libraries expose typed DNS record resolution APIs.

### QUIC stream priority

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

Use `QuicStream.Priority` to set stream priority for HTTP/3 traffic.
