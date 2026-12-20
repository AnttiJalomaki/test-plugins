# Cryptography, Certificates, and Keys

## Key exchange and algorithm validation

### Finite-field Diffie–Hellman defaults and moduli
Version boundary: Changed in 10.0

The server's default `KexAlgorithms` drops `diffie-hellman-group*` and `diffie-hellman-group-exchange-*`, both of which remain in the client's default list. When group exchange is enabled, `sshd` falls back to compiled-in groups only if the moduli file is absent. An existing file without a group in the client's requested range can cause the connection to fail.

Source: <https://www.openssh.org/txt/release-10.0>

### Cipher and MAC list validation
Version boundary: Changed in 10.4

`ssh` and `sshd` reject invalid cipher or MAC lists supplied in configuration files or on the command line, catching errors that could previously surface later at runtime.

Source: <https://www.openssh.com/txt/release-10.4>

### Server warnings for non-post-quantum key exchange
Version boundary: Added in 10.6

`WarnWeakCrypto` is now available in `sshd_config` and enabled by default. It logs when a client uses a key agreement scheme that is not post-quantum safe.

Source: <https://www.openssh.com/releasenotes.html>

## Signatures and certificates

### RSA message signing with SHA-256
Version boundary: Changed in 10.0

For RSA keys, `ssh-keygen -Y sign` uses the requested hash to select the RSA signature algorithm. For example, `ssh-keygen -Y sign -f rsa_key -n file -O hashalg=sha256 message.txt` selects `rsa-sha2-256` for a signing backend that supports SHA-256 only.

Source: <https://www.openssh.org/txt/release-10.0>

### Certificate principal matching
Version boundary: Changed in 10.3

For CAs trusted via `authorized_keys`, a certificate with an empty principals section never matches a `principals=` restriction, and matching uses individual certificate principal entries. Wildcards are supported in host certificate principals. User certificate principals are matched without wildcard interpretation.

Source: <https://www.openssh.org/txt/release-10.3>

### ECDSA authentication allow-lists
Version boundary: Changed in 10.3

`sshd` enforces each listed ECDSA algorithm in `PubkeyAcceptedAlgorithms` and `HostbasedAcceptedAlgorithms` separately. For example, an allow-list containing only `ecdsa-sha2-nistp384` matches that ECDSA variant alone.

Source: <https://www.openssh.org/txt/release-10.3>

### Multiple revocation files
Version boundary: Added in 10.3

`RevokedHostKeys` in `ssh_config` and `RevokedKeys` in `sshd_config` accept multiple files in a single directive, for example `RevokedKeys /etc/ssh/local.krl /etc/ssh/site.krl`.

Source: <https://www.openssh.org/txt/release-10.3>

### WebAuthn signature acceptance
Version boundary: Changed in 10.3

FIDO/WebAuthn signatures are accepted by default, with certificate handling support.

Source: <https://www.openssh.org/txt/release-10.3>

### Experimental ML-DSA 44 and Ed25519 signatures
Version boundary: Added in 10.4

OpenSSH adds an experimental composite signature scheme combining ML-DSA 44 and Ed25519. It is off by default and requires adding the algorithm to the relevant lists, such as `HostKeyAlgorithms` for host keys and `PubkeyAcceptedAlgorithms` for user authentication. Generate a key with `ssh-keygen -t mldsa44-ed25519`.

Source: <https://www.openssh.com/txt/release-10.4>

### Hybrid post-quantum signatures enabled
Version boundary: Changed in 10.6

OpenSSH enables the hybrid `ssh-mldsa44-ed25519` signature algorithm and drops the experimental `@openssh.com` suffix. Keys generated with the experimental implementation must be regenerated or removed.

Source: <https://www.openssh.com/releasenotes.html>

### Hybrid post-quantum CA signatures
Version boundary: Changed in 10.6p2

`ssh` and `sshd` allow `ssh-mldsa44-ed25519` as a CA signature algorithm for SSH certificates.

Source: <https://www.openssh.com/releasenotes.html>

### Certificate dates and daylight saving time
Version boundary: Changed in 10.6

`ssh-keygen` now accounts for daylight saving time correctly when converting certificate validity dates. Expiry times could previously be off by up to an hour, or up to two hours in `Antarctica/Troll`.

Source: <https://www.openssh.com/releasenotes.html>

## FIDO and PKCS#11 keys

### FIDO key enrollment without attestation
Version boundary: Changed in 10.0

`ssh-keygen` can enroll keys on FIDO authenticators that return no attestation data, such as recent Windows Hello implementations.

Source: <https://www.openssh.org/txt/release-10.0>

### Ed25519 keys on PKCS#11 tokens
Version boundary: Added in 10.1

`ssh` and `ssh-agent` can use Ed25519 keys hosted on PKCS#11 tokens.

Source: <https://www.openssh.org/txt/release-10.1>

### `ssh-keygen` with token or agent keys
Version boundary: Changed in 10.2

`ssh-keygen` fixes failed downloads of keys from PKCS#11 tokens and failed CA signing when the CA key is held by `ssh-agent`.

Source: <https://www.openssh.org/txt/release-10.2>

### Mixed-type resident FIDO keys
Version boundary: Changed in 10.4

`ssh-keygen` and `ssh-add` now skip unsupported key types and continue downloading resident keys from the FIDO token.

Source: <https://www.openssh.com/txt/release-10.4>

### Skip optional token PIN prompts
Version boundary: Added in 10.6

`ssh-add -P` skips PIN entry for FIDO and PKCS#11 tokens that do not require a PIN.

Source: <https://www.openssh.com/releasenotes.html>

### User verification for resident FIDO keys
Version boundary: Changed in 10.6

`ssh-keygen` and `ssh-add` now preserve PIN or biometric verification requirements when loading resident FIDO keys, according to the credential's `credProtect` policy.

Source: <https://www.openssh.com/releasenotes.html>

## Key formats and private-key KDF

### Ed25519 output in PKCS#8 format
Version boundary: Added in 10.3

`ssh-keygen` can write Ed25519 keys in PKCS#8 format using `-m PKCS8`.

Source: <https://www.openssh.org/txt/release-10.3>

### Hexadecimal public-key export
Version boundary: Added in 10.6

`ssh-keygen -em hexdump -f id_ed25519.pub` exports the SSH wire-format key blob as hexadecimal.

Source: <https://www.openssh.com/releasenotes.html>

### Private-key KDF rounds
Version boundary: Changed in 10.6

OpenSSH-format private keys have a cap of 1M KDF rounds when written or loaded. `ssh-keygen` raises the default from 24 to 32 rounds.

Source: <https://www.openssh.com/releasenotes.html>
