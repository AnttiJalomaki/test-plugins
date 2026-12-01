# Cryptography, TLS, and Certificates

## Validating certificates and names

### Hostname verification requires a subject alternative name

*OTP 29.0.1.*

`public_key` now follows RFC 9525 and requires a matching subject alternative name (SAN) for hostname verification. Replace certificates that authenticated solely through their subject common name with certificates whose SAN matches the hostname.

### Separate name-constraint errors

*OTP 29.0.1.*

`public_key` now reports name-constraint failures for subject names and subject alternative names separately, and `ssl` reflects that distinction. Review error-handling patterns for both libraries when upgrading.

### Certificate-path basic constraints

*OTP 29.0.1.*

`public_key` corrects RFC 5280 basic-constraint checks in certificate-path validation, which can change the validation result for existing chains.

### X.509 v1 and v2 issuer certificates

*Source batch: 2026-10-erlang-otp-release-notes.*

During `public_key` path validation, an X.509 v1 or v2 certificate in issuer position is now rejected with `{bad_cert, missing_basic_constraint}`. These certificate versions are still eligible as leaf certificates.

### Certificate policy-tree limit

*OTP 29.0.4.*

Certificate path validation in `public_key` and `ssl` rejects chains whose policy tree exceeds the node-count limit with `{bad_cert, policy_tree_exceeded}`.

### Certificate common-name length

*OTP 29.0.6.*

`public_key-1.21.5` restores relaxed length handling for certificate `CommonName` values.

### X.509 domain component encoding

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `public_key` can handle certificate domain components encoded as `PrintableString`, which some issuers use where `IA5String` is expected.

### Incomplete TLS certificate chains

*Source batch: 2026-10-erlang-otp-release-notes.*

When `ssl` finds no path through an incomplete peer-supplied certificate chain, it again falls back to a trust-store lookup.

## Checking revocation and OCSP

### OCSP responder certificate expiration

*OTP 29.0.1.*

OCSP validation now rejects expired responder certificates.

### OCSP response-size limit

*OTP 29.0.3.*

Responses larger than 100 KB are rejected before ASN.1 decoding.

### HTTP fetching of certificate revocation lists

*OTP 29.0.6.*

When optional HTTP fetching of certificate revocation lists is enabled, internal and loopback IP addresses are blocked by default. Use `allowed_hosts` to restrict the hosts the fetcher may contact.

## Using cryptography and ASN.1

### Post-quantum cryptography with OpenSSL 3.5

*OTP 28.1.*

Build OTP with OpenSSL 3.5 to enable ML-DSA and ML-KEM support in `crypto`, `public_key`, and `ssl`. Use `mldsa44`, `mldsa65`, or `mldsa87` with `crypto:sign/4` and `crypto:verify/5`, and `mlkem512`, `mlkem768`, or `mlkem1024` with `crypto:encapsulate_key/2` and `crypto:decapsulate_key/3`.

### PKICMP ASN.1 support

*OTP 28.2.*

`public_key` supports the Public-Key Infrastructure Certificate Management Protocol (PKICMP) ASN.1 specification.

### Structured errors for unsupported EdDH and EdDSA

*OTP 29.0.3.*

`crypto:compute_key/4` and `crypto:generate_key/2,3` raise `error:{notsup, Info, Description}` when the crypto backend lacks the requested EdDH or EdDSA support. Match the three-element reason when handling this case.

```erlang
try crypto:generate_key(eddsa, ed25519) of
    KeyPair -> {ok, KeyPair}
catch
    error:{notsup, Info, Description} -> {error, {notsup, Info, Description}}
end.
```

### ASN.1 BIT STRING encoding with legacy options

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, the ASN.1 encoder accepts the modern Erlang bitstring representation even when legacy options are enabled. This also applies to the JSON Encoding Rules (JER) backend.

### JSON encoding of ASN.1 ENUMERATED values

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 28.5.0.7 and 29.1.1, the JER backend encodes the ENUMERATED labels `true`, `false`, and `null` as JSON strings.

## Selecting TLS groups and algorithms

### Hybrid ML-KEM groups in TLS 1.3

*OTP 28.3.*

`ssl` supports three hybrid ML-KEM key exchange groups in TLS 1.3. To select them explicitly, pass this option in the TLS options list.

```erlang
[{supported_groups, [x25519mlkem768, secp384r1mlkem1024, secp256r1mlkem768]}]
```

### SLH-DSA signatures

*OTP 28.3.*

`public_key` and `ssl` now support the post-quantum signature algorithm SLH-DSA.

### TLS post-quantum preferences

*OTP 29.0.*

The default `ssl` key exchange preference now starts with `x25519mlkem768`, and `secp384r1mlkem1024`, `secp256r1mlkem768`, `mlkem1024`, `mlkem768`, and `mlkem512` require explicit configuration. With matching certificates, ML-DSA signatures rank first, followed by `slh_dsa_sha2_256f`, with other SLH-DSA variants at the end of the preference list.

### Negotiated TLS 1.3 group

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, request the negotiated key exchange group for an established socket with `ssl:connection_information(Socket, [selected_group])`.

### ECDHE-PSK with ChaCha20-Poly1305

*Source batch: 2026-09-erlang-otp-release-notes.*

OTP 29.1 adds support for ECDHE-PSK cipher suites that use ChaCha20-Poly1305 in TLS 1.2 and earlier.

### TLS 1.3 Brainpool groups

*Source batch: 2026-09-erlang-otp-release-notes.*

OTP 28.5.0.7 and 29.1.1 add support for Brainpool key exchange groups in TLS 1.3.

### Explicit TLS Diffie–Hellman parameters

*Source batch: 2026-10-erlang-otp-release-notes.*

`ssl` again honors custom Diffie–Hellman parameters configured with `dh` or `dhfile`.

## Validating TLS handshakes

### Earlier TLS PEM validation

*OTP 28.1.*

TLS servers fail earlier if a configured PEM file is missing or invalid.

### TLS 1.3 handshake handling

*OTP 28.2.*

TLS 1.3 rejects duplicate `change_cipher_spec` messages and a second Certificate message with the `unexpected_message` alert. When a ClientHello includes the pre-shared-key extension, OTP sends that extension last.

### TLS alerts for rejected clients

*OTP 29.0.1.*

SSL servers now send a TLS alert for some bad-client connections that previously closed silently.

### TLS client handshake validation

*OTP 29.0.3.*

TLS clients reject plaintext application data received during the handshake. TLS 1.3 clients also reject a second `HelloRetryRequest`.

### TLS pre-shared key alert

*OTP 29.0.3.*

A mismatch between TLS pre-shared key identities and binders now produces an `illegal_parameter` alert.

### TLS client algorithm-selection checks

*OTP 29.0.4.*

For TLS versions before 1.3, the `ssl` client now rejects a server that selects an algorithm the client did not offer.

### Unsolicited TLS 1.3 pre-shared keys

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 28.5.0.7 and 29.1.1, TLS 1.3 clients reject an unsolicited `pre_shared_key` extension from the server.

### Undecodable TLS certificate authority names

*Source batch: 2026-09-erlang-otp-release-notes.*

`ssl` in OTP 29.1 and 28.5.0.7 skips individual names it cannot decode in the `certificate_authorities` hint.

### TLS 1.3 handshake extension validation

*Source batch: 2026-10-erlang-otp-release-notes.*

TLS 1.3 now checks extension encodings against their handshake message type. Automatic client ticket management ignores a `NewSessionTicket` whose `early_data` extension has the wrong format for that message.

## Reusing TLS sessions and tickets

### TLS 1.3 stateless ticket validation

*OTP 29.0.3.*

The server checks stateless session tickets against its lifetime and freshness data even if the client reports a ticket age of zero.

### TLS 1.2 session reuse with peer verification

*OTP 29.0.6.*

TLS 1.2 servers configured with `{verify, verify_peer}` now default to `{reuse_sessions, false}`. Pass `{reuse_sessions, true}` to opt in explicitly.

### TLS session resumption and SNI

*Source batch: 2026-10-erlang-otp-release-notes.*

TLS 1.2 and DTLS 1.2 servers resume a cached session only when the requested SNI matches the original SNI, including when both handshakes omit it. A mismatch triggers a full handshake, and an SNI virtual service that sets `{verify, verify_peer}` needs an explicit `{reuse_sessions, true}` to enable resumption even when the listener defaults to reuse.

### Single-use automatic TLS 1.3 tickets

*Source batch: 2026-10-erlang-otp-release-notes.*

With `{session_tickets, auto}`, a TLS 1.3 client removes a stored session ticket as soon as it offers the ticket for resumption. Concurrent connections each get a separate ticket when enough tickets are available.

## Running Erlang distribution over TLS

### Same-LAN checks for TLS distribution

*OTP 29.0.2.*

With `check_ip` enabled, Erlang distribution over TLS now rejects node connections from outside the same LAN. Verify that peers expected to connect satisfy the LAN restriction before upgrading.

### TLS distribution defaults to TLS 1.3

*OTP 29.0.6.*

Erlang distribution over TLS now prefers TLS 1.3 by default and retains TLS 1.2 as a fallback for rolling upgrades.
