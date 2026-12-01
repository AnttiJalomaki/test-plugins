# Cryptography, TLS, certificates, SSH, and SFTP

Attribution: **September notes** refers to `2026-09-erlang-otp-release-notes`.

Attribution: **October notes** refers to `2026-10-erlang-otp-release-notes`.

## Cryptographic algorithms and key exchange

### Post-quantum cryptography with OpenSSL 3.5 (28.1)

Build OTP with OpenSSL 3.5 to enable ML-DSA and ML-KEM support in `crypto`, `public_key`, and `ssl`. Use `mldsa44`, `mldsa65`, or `mldsa87` with `crypto:sign/4` and `crypto:verify/5`, and `mlkem512`, `mlkem768`, or `mlkem1024` with `crypto:encapsulate_key/2` and `crypto:decapsulate_key/3`.

### Hybrid ML-KEM groups in TLS 1.3 (28.3)

`ssl` supports three hybrid ML-KEM key exchange groups in TLS 1.3. To select them explicitly, pass this option in the TLS options list.

```erlang
[{supported_groups, [x25519mlkem768, secp384r1mlkem1024, secp256r1mlkem768]}]
```

### SLH-DSA signatures (28.3)

`public_key` and `ssl` now support the post-quantum signature algorithm SLH-DSA.

### TLS post-quantum preferences (29.0)

The default `ssl` key exchange preference now starts with `x25519mlkem768`, and `secp384r1mlkem1024`, `secp256r1mlkem768`, `mlkem1024`, `mlkem768`, and `mlkem512` require explicit configuration. With matching certificates, ML-DSA signatures rank first, followed by `slh_dsa_sha2_256f`, with other SLH-DSA variants at the end of the preference list.

### Negotiated TLS 1.3 group (September notes)

In OTP 29.1, request the negotiated key exchange group for an established socket with `ssl:connection_information(Socket, [selected_group])`.

### ECDHE-PSK with ChaCha20-Poly1305 (September notes)

OTP 29.1 adds support for ECDHE-PSK cipher suites that use ChaCha20-Poly1305 in TLS 1.2 and earlier.

### TLS 1.3 Brainpool groups (September notes)

OTP 28.5.0.7 and 29.1.1 add support for Brainpool key exchange groups in TLS 1.3.

### Explicit TLS Diffie–Hellman parameters (October notes)

`ssl` again honors custom Diffie–Hellman parameters configured with `dh` or `dhfile`.

### Hybrid post-quantum SSH key exchange (28.4)

SSH supports the `mlkem768x25519-sha256` key exchange, which combines ML-KEM-768 with X25519.

### Default SSH key exchange preference (29.0)

SSH now prefers `mlkem768x25519-sha256` by default and can negotiate another algorithm with peers that lack support.

### Structured errors for unsupported EdDH and EdDSA (29.0.3)

`crypto:compute_key/4` and `crypto:generate_key/2,3` raise `error:{notsup, Info, Description}` when the crypto backend lacks the requested EdDH or EdDSA support. Match the three-element reason when handling this case.

```erlang
try crypto:generate_key(eddsa, ed25519) of
    KeyPair -> {ok, KeyPair}
catch
    error:{notsup, Info, Description} -> {error, {notsup, Info, Description}}
end.
```

## Certificate validation and revocation

### Hostname verification requires a subject alternative name (29.0.1)

`public_key` now follows RFC 9525 and requires a matching subject alternative name (SAN) for hostname verification. Replace certificates that authenticated solely through their subject common name with certificates whose SAN matches the hostname.

### Separate name-constraint errors (29.0.1)

`public_key` now reports name-constraint failures for subject names and subject alternative names separately, and `ssl` reflects that distinction. Review error-handling patterns for both libraries when upgrading.

### Certificate-path basic constraints (29.0.1)

`public_key` corrects RFC 5280 basic-constraint checks in certificate-path validation, which can change the validation result for existing chains.

### X.509 v1 and v2 issuer certificates (October notes)

During `public_key` path validation, an X.509 v1 or v2 certificate in issuer position is now rejected with `{bad_cert, missing_basic_constraint}`. These certificate versions are still eligible as leaf certificates.

### X.509 domain component encoding (September notes)

In OTP 29.1, `public_key` can handle certificate domain components encoded as `PrintableString`, which some issuers use where `IA5String` is expected.

### Certificate policy-tree limit (29.0.4)

Certificate path validation in `public_key` and `ssl` rejects chains whose policy tree exceeds the node-count limit with `{bad_cert, policy_tree_exceeded}`.

### Certificate common-name length (29.0.6)

`public_key-1.21.5` restores relaxed length handling for certificate `CommonName` values.

### OCSP responder certificate expiration (29.0.1)

OCSP validation now rejects expired responder certificates.

### OCSP response-size limit (29.0.3)

Responses larger than 100 KB are rejected before ASN.1 decoding.

### HTTP fetching of certificate revocation lists (29.0.6)

When optional HTTP fetching of certificate revocation lists is enabled, internal and loopback IP addresses are blocked by default. Use `allowed_hosts` to restrict the hosts the fetcher may contact.

### Earlier TLS PEM validation (28.1)

TLS servers fail earlier if a configured PEM file is missing or invalid.

### Incomplete TLS certificate chains (October notes)

When `ssl` finds no path through an incomplete peer-supplied certificate chain, it again falls back to a trust-store lookup.

### PKICMP ASN.1 support (28.2)

`public_key` supports the Public-Key Infrastructure Certificate Management Protocol (PKICMP) ASN.1 specification.

## TLS handshake validation

### TLS 1.3 handshake handling (28.2)

TLS 1.3 rejects duplicate `change_cipher_spec` messages and a second Certificate message with the `unexpected_message` alert. When a ClientHello includes the pre-shared-key extension, OTP sends that extension last.

### TLS alerts for rejected clients (29.0.1)

SSL servers now send a TLS alert for some bad-client connections that previously closed silently.

### TLS client handshake validation (29.0.3)

TLS clients reject plaintext application data received during the handshake. TLS 1.3 clients also reject a second `HelloRetryRequest`.

### TLS pre-shared key alert (29.0.3)

A mismatch between TLS pre-shared key identities and binders now produces an `illegal_parameter` alert.

### TLS client algorithm-selection checks (29.0.4)

For TLS versions before 1.3, the `ssl` client now rejects a server that selects an algorithm the client did not offer.

### Unsolicited TLS 1.3 pre-shared keys (September notes)

In OTP 28.5.0.7 and 29.1.1, TLS 1.3 clients reject an unsolicited `pre_shared_key` extension from the server.

### Undecodable TLS certificate authority names (September notes)

`ssl` in OTP 29.1 and 28.5.0.7 skips individual names it cannot decode in the `certificate_authorities` hint.

### TLS 1.3 handshake extension validation (October notes)

TLS 1.3 now checks extension encodings against their handshake message type. Automatic client ticket management ignores a `NewSessionTicket` whose `early_data` extension has the wrong format for that message.

## TLS sessions and tickets

### TLS 1.2 session reuse with peer verification (29.0.6)

TLS 1.2 servers configured with `{verify, verify_peer}` now default to `{reuse_sessions, false}`. Pass `{reuse_sessions, true}` to opt in explicitly.

### TLS session resumption and SNI (October notes)

TLS 1.2 and DTLS 1.2 servers resume a cached session only when the requested SNI matches the original SNI, including when both handshakes omit it. A mismatch triggers a full handshake, and an SNI virtual service that sets `{verify, verify_peer}` needs an explicit `{reuse_sessions, true}` to enable resumption even when the listener defaults to reuse.

### TLS 1.3 stateless ticket validation (29.0.3)

The server checks stateless session tickets against its lifetime and freshness data even if the client reports a ticket age of zero.

### Single-use automatic TLS 1.3 tickets (October notes)

With `{session_tickets, auto}`, a TLS 1.3 client removes a stored session ticket as soon as it offers the ticket for resumption. Concurrent connections each get a separate ticket when enough tickets are available.

## TLS distribution

### Same-LAN checks for TLS distribution (29.0.2)

With `check_ip` enabled, Erlang distribution over TLS now rejects node connections from outside the same LAN. Verify that peers expected to connect satisfy the LAN restriction before upgrading.

### TLS distribution defaults to TLS 1.3 (29.0.6)

Erlang distribution over TLS now prefers TLS 1.3 by default and retains TLS 1.2 as a fallback for rolling upgrades.

## SSH daemon services and capacity

### SSH daemon services require opt-in (29.0)

Shell access, exec, and SFTP are disabled by default. Pass the options for the services your daemon needs.

```erlang
ssh:daemon(Port, [{shell, {shell, start, []}},
                  {exec, erlang_eval},
                  {subsystems, [ssh_sftpd:subsystem_spec([])]} | Options]).
```

### SSH daemon capacity defaults (September notes)

OTP 28.5.0.7 and 29.1.1 default to 256 channels per connection (`max_channels`), including session channels without an active subsystem, and 1024 concurrent connections (`max_sessions`). Set either limit explicitly in the daemon options, using `{max_channels, infinity}` or `{max_sessions, infinity}` to restore the previous unlimited setting for that option.

### SSH forwarding at the channel limit (October notes)

In OTP 28.5.0.8 and 29.1.2, the SSH daemon rejects a `direct-tcpip` or `forwarded-tcpip` channel that would exceed `max_channels` with `SSH_MSG_CHANNEL_OPEN_FAILURE` and keeps the connection open. Applications that used disconnects to detect the limit must handle channel-open failures.

### SSH subsystem request ordering (September notes)

In OTP 28.5.0.7 and 29.1.1, the daemon accepts a `subsystem` request after an `env` or `pty-req` request on the same channel.

### One SSH subsystem per channel (29.0.6)

An SSH channel now accepts only one successful subsystem request. Open a separate channel for each additional subsystem.

### Optional SSH channel callbacks (October notes)

SSH channel modules can omit `handle_call/3` and `handle_cast/2` without crashing the channel process when those callbacks are invoked. An `error:undef` raised inside an implemented callback propagates.

## SSH authentication and packet validation

### OpenSSH 7.x authentication compatibility (29.0.3)

OTP SSH removes the SHA-1 authentication workaround for OpenSSH 7.x. Peers that relied on it may need an upgrade to authenticate successfully.

### SSH Diffie-Hellman value bounds (29.0.4)

SSH now requires both public values and the shared secret to be strictly greater than 1 and strictly less than `P - 1` on all Diffie-Hellman key-exchange paths, where `P` is the group prime.

### SSH group-exchange minimum and parameter checks (29.0.4)

The default minimum in `dh_gex_limits` is now 2048 bits on both the client and the server. During Diffie-Hellman group exchange, the client rejects server groups whose prime `P` is smaller than 2048 bits or whose generator `G` falls outside the open interval `(1, P - 1)`.

### SSH packet alignment enforcement (29.0.5)

The `ssh-6.0.4` patch, which can be applied independently on a full OTP 29 installation, makes SSH clients and servers reject incoming packets that violate the cipher block alignment required by RFC 4253 §6. AEAD and encrypt-then-MAC modes disconnect immediately, while other CBC modes use timing-safe packet discard so structural errors and MAC failures are indistinguishable before disconnecting.

### SSH hello-message size limit (28.2)

SSH enforces the hello-message size limit independently of the platform's socket-buffer sizing.

## SFTP confinement, reads, and results

### SFTP readlink confinement (29.0.2)

SFTP `READLINK` respects the configured server root and withholds host filesystem paths outside it.

### SFTP `REALPATH` confinement (29.0.3)

SFTP `REALPATH` honors the configured server root when resolving parent-directory components, so its replies no longer reveal whether paths outside that root exist.

### SFTP read-size limit (29.0.3)

The SFTP server caps each read request at 255 KiB. Clients can split larger reads into requests of at most 255 KiB each.

### SFTP client results (October notes)

`ssh_sftp` now treats an SFTP subsystem exit status of `0` as a normal stop. SFTP extension operations such as `statvfs@openssh.com` can now return the full binary reply payload.

### License text in SSH key fixtures (28.3)

Test files containing SSH keys can include the Erlang/OTP license text when read by `ssh_file`.
