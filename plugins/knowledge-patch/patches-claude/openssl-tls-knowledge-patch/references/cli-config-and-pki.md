# CLI, Configuration, and PKI

Parenthetical batch identifiers attribute guidance; applicable versions and
fix versions are stated in each entry.

## CLI defaults, output, and removed tools

### CLI encryption defaults (batch: 3.5.0)

The default encryption cipher for `openssl req`, `openssl cms`, and `openssl smime` changed from `des-ede3-cbc` to `aes-256-cbc`.

### Removed CLI options and tools

OpenSSL 4.0 removes the `c_rehash` script and the `openssl ca -msie-hack` option. Use `openssl rehash` to rebuild certificate-directory links.

### Hexadecimal output for key data and signatures

OpenSSL 4.0 omits the extra leading `00:` when the most significant byte of a printed key value is at least `0x80`. Hex dumps now wrap at 24 bytes for signatures and 16 bytes elsewhere, so scripts comparing textual dumps can see differences for the same key or signature.

### HMAC benchmark default (batch: 3.3.0)

The `hmac` benchmark in `openssl speed` now defaults to SHA-256. Its previous default was MD5.

### Verification exit status (batch: 3.3.0)

`openssl crl -verify` and `openssl req -verify` now exit with status `1` when verification fails, so scripts can use the exit status to detect failure.

### CLI command availability probes

`openssl no-aes-256-cbc` exits `1` and prints `aes-256-cbc` if that cipher command exists. It exits `0` and prints `no-aes-256-cbc` if the command is absent.

### KECCAK digest commands

The OpenSSL 3.6 CLI exposes `keccak-224`, `keccak-256`, `keccak-384`, and `keccak-512` as digest commands, for example `openssl keccak-256 input.bin`.

### Interactive private-key encryption (batch: 4.0.0)

Use 4.0.1 or later when `openssl pkey` encrypts a private key with a password provided interactively. The password prompt path can crash in 4.0.0. [4.0.1 release](https://github.com/openssl/openssl/releases/tag/openssl-4.0.1)

### Advanced TLS client input (batch: 4.0.0)

Use 4.0.1 or later for `openssl s_client -adv` when feeding input in 16 KiB blocks. A single 16,384-byte read can prematurely end the session in 4.0.0. [4.0.1 release](https://github.com/openssl/openssl/releases/tag/openssl-4.0.1)

## Configuration and providers

### Provider configuration booleans (batch: 3.3.0)

Use explicit booleans for `activate` and `soft_load` in provider sections of `openssl.cnf`. `1`, `yes`, `true`, and `on` enable a setting, while `0`, `no`, `false`, and `off` disable it. The words can be lowercase or uppercase.

### Runtime provider parameters

Use `-provparam [name:]key=value` after the relevant `-provider` options to set UTF-8 string parameters that a provider reads at runtime. Omit the name to target all loaded providers and put initialization-only parameters in the config file.

```sh
openssl list -provider "$provider" -provparam "$provider:$key=$value" -providers
```

### Configuration include paths

Relative `.include` paths use `OPENSSL_CONF_INCLUDE` or, when it is unset, `.pragma includedir`, with any remaining relative path resolved from the working directory. On POSIX, directory includes load only `.cnf` and `.conf` files and ignore nested directory includes. Use `.pragma abspath:on` to enforce absolute include paths.

```ini
.pragma includedir:/etc/ssl
.include conf.d
```

### Defaults for environment variables in configuration

Define a fallback in the default section before expanding `$ENV::name` so the configuration loads even when the variable is unset.

```ini
TMP = /tmp
tempfile = ${ENV::TMP}/openssl.tmp
```

### SSL configuration diagnostics (batch: 3.4.0)

Set `config_diagnostics = 1` in the default section of `openssl.cnf` to make `SSL_CTX_new()` and `SSL_CTX_new_ex()` fail when the SSL configuration module encounters an error.

### Expanded configuration output

OpenSSL 3.6 adds `openssl configutl` to process an OpenSSL configuration file and dump the resulting equivalent configuration.

## Certificate creation and extensions

### Certificate version and key identifier defaults

Since OpenSSL 3.2, `openssl req -x509` defaults to X.509 v3 with a hashed subject key identifier and an authority key identifier for issuer-signed certificates. `-x509v1` implies `-x509` and produces a v1 certificate only when no extensions are supplied.

### Key generation from existing parameters

With `openssl req -newkey param:file`, a parameter file or X.509 certificate supplies the algorithm and parameters for generating a fresh key. Use `-newkey algname:file` to require a matching algorithm explicitly.

```sh
openssl req -newkey param:ec-cert.pem -subj /CN=example.com -keyout key.pem -out request.csr
```

### CSR extension copying and overrides

When issuing a certificate with `openssl req`, both `-copy_extensions copy` and `-copy_extensions copyall` copy every CSR extension, and the default ignores them. An extension passed with `-addext` overrides an extension with the same OID from the config file, and each command-line extension key can appear only once.

```sh
openssl req -in request.csr -CA ca.pem -CAkey ca.key -copy_extensions copy -out cert.pem
```

### Certificate issuer and subject overrides (batch: 3.3.0)

When creating a certificate with `openssl x509`, use `-set_issuer` or `-set_subject` to set the corresponding distinguished name. `-subj` is an alias for `-set_subject`.

```sh
openssl x509 -new -key key.pem -set_subject /CN=example.com -out cert.pem
```

### Explicit certificate validity dates (batch: 3.4.0)

Use `-not_before` and `-not_after` with `openssl req` or `openssl x509` to set the start and end of certificate validity explicitly.

```sh
openssl req -new -x509 -key key.pem -subj /CN=example.com   -not_before 20241022000000Z -not_after 20251022000000Z -out cert.pem
```

### Internationalized mailbox subject alternative names

Encode a mailbox with a non-ASCII local part as a `SmtpUTF8Mailbox` `otherName`. Use a separate section to keep the comma in the ASN.1 format directive inside the extension value.

```ini
[extensions]
subjectAltName = @alt_names

[alt_names]
otherName = 1.3.6.1.5.5.7.8.9;FORMAT:UTF8,UTF8String:δοκιμή@example.com
```

### Structured CRL distribution points

A bare section name in `crlDistributionPoints` lets you specify a distribution point with revocation reasons or a separate CRL issuer. Use either `fullname` or `relativename` for the point's name.

```ini
[extensions]
crlDistributionPoints = distribution_point

[distribution_point]
fullname = URI:http://example.com/issuer.crl
reasons = keyCompromise, CACompromise
```

### Certificate policy qualifiers

Use `@section` in `certificatePolicies` to attach CPS URIs or user notices to a policy OID. Supply `organization` and `noticeNumbers` together if the user notice includes either field.

```ini
[extensions]
certificatePolicies = @policy

[policy]
policyIdentifier = 1.3.5.8
CPS.1 = https://example.com/cps
userNotice.1 = @notice

[notice]
explicitText = "UTF8:Example policy"
```

## Certificate verification and store access

### Stricter X.509 and CRL verification

OpenSSL 4.0 adds authority key identifier checks under `X509_V_FLAG_X509_STRICT` and additional checks during CRL verification. Existing certificates or CRLs can fail verification after the upgrade.

### Thread-safe X.509 store snapshots

OpenSSL 3.3 adds `X509_STORE_get1_objects()` to obtain a caller-owned snapshot of the store's objects. Use it when other threads can modify the store while the caller inspects its contents.

### Enabling X.509 policy checking

When adding certificate policies with `X509_VERIFY_PARAM_add0_policy()`, enable checks explicitly with `X509_VERIFY_PARAM_set_flags(param, X509_V_FLAG_POLICY_CHECK)`. `X509_VERIFY_PARAM_set1_policies()` sets the list and enables checking in one call. [CVE-2023-0466](https://openssl-library.org/news/vulnerabilities/#CVE-2023-0466)

## Certificate containers and enrollment

### PBMAC1 in PKCS#12 (batch: 3.4.0)

PKCS#12 supports PBMAC1 (RFC 9579) for password-based integrity protection.

### Attribute certificates (batch: 3.4.0)

OpenSSL adds initial support for RFC 5755 attribute certificates and related X.509v3 extensions, allowing applications to work with certificates that carry a holder's authorization attributes.

### CMP profiles, deferred enrollment, and request templates

OpenSSL 3.3 supports certificate profiles and extended delayed delivery in CMP enrollment. OpenSSL 3.4 lets CMP clients retrieve certificate request templates from the server.

### CRL requests in CMP (batch: 3.4.0)

CMP clients can request certificate revocation lists from the CMP server.

### CMP central key generation (batch: 3.5.0)

CMP enrollment supports asking the server to generate the enrolled key pair.
