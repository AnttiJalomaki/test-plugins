# TLS and Certificates

## Certificate policies, keys, and SNI

### Frontend certificate policies

(3.2.0)

Use one `ssl-f-use` line per certificate to set its TLS policy inline, including TLS version limits, ALPN, ciphers, and signature algorithms. Frontend listeners, including separate TCP and QUIC binds, can share these definitions.

```haproxy
crt-store site_certs
    crt-base /etc/haproxy/certs/
    key-base /etc/haproxy/keys/
    load crt example.com.crt key example.com.key alias example

frontend https
    bind :443 ssl
    ssl-f-use crt @site_certs/example ssl-min-ver TLSv1.3
```

### Listener defaults for strict SNI

(3.2.0-update-2)

Set `ssl-default-bind-options strict-sni` in `global` to require matching SNI across TLS listeners.

### Strict SNI with a default certificate

(3.3.0)

Combining `strict-sni` and `default-crt` on a frontend `bind` now emits a warning. Choose the policy the listener needs for unmatched names.

### Negative-only certificate filters

(3.2.0-update-2)

Certificate-list entries that contain only negative SNI filters now trigger a warning. Include a positive filter for the names the entry should match.

### Automatic upstream SNI

(3.3.0)

HAProxy now derives upstream TLS SNI from the HTTP `Host` header by default. Use `no-sni-auto` on the `server` line to disable it or `sni-auto` to enable it explicitly. Set `check-sni-auto` or `no-check-sni-auto` separately to control automatic SNI for health checks.

### Encrypted private keys

(3.3.0)

Set the global `ssl-passphrase-cmd` directive to the script that returns the passphrase for an encrypted TLS private key. HAProxy tries previously retrieved passphrases before invoking the script again.

### System CA directory override

(3.3.3)

When loading trusted CAs via `@system-ca`, HAProxy now honors `SSL_CERT_DIR` in its startup environment as the directory override.

### Explicit dummy certificate generation

(3.4)

Add `generate-dummy` to a `crt-store` load entry to generate a self-signed certificate and key at startup, for example `load crt dummy.pem generate-dummy keytype RSA bits 2048`. For an ECDSA key, select the curve with `curves`.

### Encrypted Client Hello and key-store validation

(3.3.0)

Use the `ech` bind argument with `expose-experimental-directives` in `global`, and publish the ECH public key in DNS so clients can encrypt fields such as SNI in the ClientHello.

(2026-08-haproxy-release-notes)

An ECH key store must contain at least one usable private key. HAProxy now reports errors encountered while loading ECH keys.

### Embedded NULs in certificate names

(2026-08-haproxy-release-notes)

HAProxy rejects server certificate names containing an embedded NUL. The `ssl_*_dn` fetches also reject embedded NULs in full distinguished names and individual entries.

## Runtime certificate management and inspection

### Adding listener certificates and aliases

(3.2.0-update-2)

The `add ssl crt-list` Runtime API command can add certificates to listeners without an explicit `crt-list` in the configuration, including frontends whose `ssl-f-use` directives create an internal list.

(3.3.0)

`add ssl crt-list` now accepts in-memory certificate aliases created with `crt-store`. It no longer verifies that a certificate path matches its in-memory name, so verify the path when supplying a path instead of an alias.

### Certificate and SNI inspection

(3.2.0-update-2)

`show ssl cert` now lists all filenames associated with each certificate. Use `show ssl sni` to see effective SNI matches per listener, including negative filters, certificate types, filenames, and validity dates. Add `-A` to show expired or soon-to-expire certificates.

(3.2)

`show ssl sni` returns tab-delimited fields. Split on tabs when parsing the response because certificate dates contain spaces.

(2026-08-haproxy-release-notes)

`show ssl sni -f <frontend>` now detects when the named frontend is missing.

### Certificate export helper

(3.3.0)

Use `haproxy-dump-certs` to save certificates from the stats or master socket to the filesystem.

### Interrupted TLS Runtime API transactions

(2026-11-haproxy-release-notes)

3.4.8 resets the pending certificate transaction when `commit ssl cert` is interrupted. 3.4.9 also resets interrupted CA and CRL commits.

### Live certificate updates

(kubernetes-ingress-controller-3.1)

The controller now applies certificate updates through the HAProxy Runtime API without a proxy reload.

## ACME issuance, renewal, and persistence

### Experimental ACME with HTTP-01

(3.2.0)

Enable experimental directives for a single-instance deployment. Connect an `acme` section to a `crt-store` entry with its requested domains, and serve the token and map value over HTTP before any HTTPS redirect.

```haproxy
global
    expose-experimental-directives
    stats socket /var/run/haproxy.sock mode 660 level admin

acme staging
    directory https://acme-staging-v02.api.letsencrypt.org/directory
    account-key /etc/haproxy/account.key
    contact admin@example.com
    challenge HTTP-01
    keytype RSA
    bits 2048
    map virt@acme

crt-store site_certs
    crt-base /etc/haproxy/
    load crt example.com.pem acme staging domains example.com alias example

frontend site
    mode http
    bind :80
    bind :443 ssl
    ssl-f-use crt @site_certs/example
    http-request return status 200 content-type text/plain lf-string "%[path,field(-1,/)].%[path,field(-1,/),map(virt@acme)]\n" if { path_beg /.well-known/acme-challenge/ }
```

On the admin socket, run `acme renew @site_certs/example` and inspect active tasks with `acme status`. Certificates are kept in memory by default. Write the output of `dump ssl cert @site_certs/example` to `/etc/haproxy/example.com.pem` to persist it.

### ACME certificate bootstrap and inline configuration

(3.2)

For first issuance in 3.2, seed the configured certificate path with a self-signed certificate and its private key in a PEM file. HAProxy generates an ACME account key if `account-key` is omitted.

For a frontend that manages its certificate directly, put the certificate arguments on `ssl-f-use`.

```haproxy
    ssl-f-use crt /etc/haproxy/example.com.pem acme staging domains example.com
```

### ACME startup certificate generation

(3.3.0-update-2)

When an ACME-managed certificate is missing on disk, HAProxy generates an initial certificate at startup. A fresh deployment can start before the CA issues its first certificate.

### ACME renewal scheduler

(3.2)

The scheduler starts with HAProxy and automatically renews managed certificates seven days before expiration. Disable the scheduler in `global` with `acme.scheduler off`.

### ACME DNS-01 and certificate storage

(3.3.0)

DNS-01 validation uses Data Plane API 3.3 to publish the challenge TXT record through the DNS provider. The API can also save issued certificates to disk for single-instance deployments. Synchronize certificates across instances separately in a cluster.

### Persistent ACME DNS authorization

(3.4)

Use `challenge DNS-PERSIST-01` with a CA that supports it to authorize issuance and renewals using a persistent DNS TXT record identifying the CA and ACME account.

### DNS-01 readiness and matching

(3.4)

In an `acme` section, set `challenge-ready dns` for local TXT resolution, `cli` for an external check, `delay` for a fixed wait, or `none` for immediate validation. Set the wait with `dns-delay` or bound TXT resolution with `dns-timeout`.

(2026-11-haproxy-release-notes)

3.4.9 checks all returned TXT records for a DNS challenge match. Readiness acknowledgements match the exact domain and distinguish wildcard challenges from ordinary ones in the Runtime API and Lua.

### ACME certificate profiles

(3.4)

Set `profile <ca-profile>` in an `acme` section to request a specific certificate profile offered by the CA.

### ACME IP address certificates

(3.4)

Add an argument such as `ips 192.0.2.10` to the ACME-managed `load` entry in `crt-store` to request an IP address in the certificate's Subject Alternative Name field.

### ACME External Account Binding

(3.4)

Set `eab-key-id` and `eab-mac-key` in the `acme` section to the paths of the CA-provided credential files used during account creation. `eab-mac-alg` defaults to HS256 and can select another algorithm supported by the CA and the supplied MAC key.

### Generated ACME account key permissions

(2026-08-haproxy-release-notes)

HAProxy applies stricter file permissions when it generates an ACME account key.

## TLS libraries, transport, and session security

### Default TLS library

(enterprise-3.2)

AWS-LC replaces OpenSSL as the default TLS library in Enterprise 3.2 and supports QUIC.

### OpenSSL 4.0 compatibility

(release-status)

HAProxy 3.4.0 supports OpenSSL 4.0 as its TLS library.

### TLS-library preprocessor conditions

(3.3.0-update-2)

Use `awslc_api_atleast(<ver>)` for an AWS-LC API version at or above the threshold, `awslc_api_before(<ver>)` for one strictly below it, and `ssllib_name_startswith(<name>)` to match a prefix of the linked TLS library’s name.

```haproxy
global
.if ssllib_name_startswith("OpenSSL")
    ssl-default-bind-options ssl-min-ver TLSv1.3
.endif
```

### Experimental kernel TLS and library compatibility

(3.3.0-update-2)

Enable `expose-experimental-directives` in `global` and add `ktls on` to each TLS listener or server that should use kernel TLS after the handshake. With kTLS active on both sides, `option splice-auto` enables TCP splicing. The `linux-glibc` target builds with kTLS and splicing support, and kTLS requires OpenSSL 3.x or a recent AWS-LC build.

```haproxy
global
    expose-experimental-directives

frontend incoming_tls
    mode tcp
    bind :443 ssl crt /etc/haproxy/site.pem ktls on
    option splice-auto
    default_backend upstream_tls

backend upstream_tls
    mode tcp
    server app 192.0.2.10:443 ssl verify required ca-file /etc/haproxy/ca.pem ktls on
```

(2026-11-haproxy-release-notes)

3.4.8 automatically disables kTLS on affected OpenSSL versions, including when the configuration enables it explicitly.

### TLS certificate compression

(3.4)

The global setting `tune.ssl.certificate-compression auto` follows the TLS library's RFC 8879 compression configuration and is the default. Set it to `off` to disable certificate compression.

### Per-certificate TLS settings with AWS-LC

(2026-10-haproxy-release-notes)

On AWS-LC builds, `ciphers` and `curves` settings on `crt-list` entries now take effect.

### Signed certificate timestamps

(2026-11-haproxy-release-notes)

3.4.8 adds support for `.sctl` files on AWS-LC builds and for sending their signed certificate timestamps in TLS 1.3 Certificate messages. Custom TLS extension support is disabled on wolfSSL builds.

### OCSP update timeout

(2026-11-haproxy-release-notes)

In 3.4.8, set `ocsp-update.timeout` in `global` to bound the time spent fetching a stapled OCSP response.

```haproxy
global
    ocsp-update.timeout 5s
```

### TLS 1.3 KeyUpdate rate limiting

(3.4.3)

Use the global `tune.ssl.keyupdate-rate-limit` directive to limit the rate of TLS 1.3 KeyUpdate messages.

### TLS 1.3 session lifetime

(2026-08-haproxy-release-notes)

`tune.ssl.lifetime` now limits the lifetime across TLS 1.3 session renewals, including on BoringSSL and AWS-LC builds. The TLS 1.3 timeout clamp is disabled on wolfSSL builds.

### TLS session resumption scope

(2026-08-haproxy-release-notes)

TLS session resumption is now scoped to the X.509 server certificate, the `crt-list` filter, and the authentication policy.

## ClientHello samples

### Binary TLS ClientHello lists

(3.2.0)

Use `req.ssl_cipherlist`, `req.ssl_keyshare_groups`, `req.ssl_sigalgs`, and `req.ssl_supported_groups` to fetch the corresponding ClientHello lists as binary data.

### ClientHello elliptic-curve extension samples

(2026-10-haproxy-release-notes)

The `req.ssl_ec_ext` fetch now consistently reports a Boolean value.

## JWT, JWE, and cryptographic converters

### Default JWT signature verification

(2026-10-haproxy-release-notes)

HAProxy 3.4.7 rejects the `none` algorithm by default in `jwt_verify`. Rules that use this converter to verify unsigned JWTs will now reject them.

### JWT verification with stored certificates

(3.3.0-update-2)

The `jwt_verify_cert()` converter verifies a JWT signature with the public key in an X.509 certificate. Mark the certificate’s `crt-store` entry with `jwt on` so it can be used for verification and managed through the Runtime API.

```haproxy
crt-store jwt_keys
    load crt /etc/haproxy/jwt/idp.pem jwt on
```

### JWT decryption converters

(3.4.0)

Use `jwt_decrypt_cert` with a certificate, `jwt_decrypt_secret` with a base64-encoded secret, or `jwt_decrypt_jwk` with a JSON Web Key to decrypt a JWT sample.

### JWT certificate registration

(2026-11-haproxy-release-notes)

In 3.4.9, JWT verification and decryption both look up certificates in the JWT registry. Register certificates used for decryption with `jwt on`. Adding a certificate to a listener with `add ssl crt-list` now preserves its `crt-store` settings, including the JWT flag.

### JWE algorithm allowlists

(3.4)

Set the global `jwt.decrypt_alg_list` and `jwt.decrypt_enc_list` directives to colon-separated allowlists for the JWE `alg` and `enc` fields, respectively. The certificate-based `jwt_decrypt_cert` converter uses ECDH-ES with an EC certificate.

### JWE algorithms and encrypted keys

(2026-11-haproxy-release-notes)

3.4.9 requires exact `alg` and `enc` names in JWE tokens and accepts only the exact word `ALL` as the wildcard in `jwt.decrypt_alg_list` and `jwt.decrypt_enc_list`. The `dir` and `ECDH-ES` algorithms require an empty encrypted-key field.

### JWT signature inputs

(2026-11-haproxy-release-notes)

3.4.9 uses the full binary HMAC secret, including bytes after a NUL, and `jwt_verify` enforces the ECDSA signature length for the selected algorithm.

### JWE secret length

(2026-08-haproxy-release-notes)

`jwt_decrypt_secret` validates the decoded secret length against the token’s algorithm.

### JWT queries without a path

(2026-10-haproxy-release-notes)

JWT query converters return the entire decoded JWT part when the query path is omitted.

### AES-GCM authenticated data and tag length

(3.3.0)

`aes_gcm_enc` and `aes_gcm_dec` now accept an optional AAD argument.

(2026-08-haproxy-release-notes)

`aes_gcm_dec` now requires a full-length authentication tag.

### AES-CBC converters

(3.4.0)

`aes_cbc_enc` and `aes_cbc_dec` encrypt and decrypt raw bytes with AES-CBC. The `bits` argument selects 128, 192, or 256 bits.
