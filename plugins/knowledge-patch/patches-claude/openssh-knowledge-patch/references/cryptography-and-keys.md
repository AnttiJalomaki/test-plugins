# Cryptography, Certificates, and Keys

## Selecting signatures, key exchange, and ciphers

### Experimental ML-DSA 44 and Ed25519 signatures

*(10.4)*

10.4 adds an experimental composite signature scheme combining ML-DSA 44 and Ed25519. To use it, explicitly add the algorithm to the relevant allow-lists, such as `HostKeyAlgorithms` for host authentication and `PubkeyAcceptedAlgorithms` for user authentication.

```sh
ssh-keygen -t mldsa44-ed25519
```

### Hybrid post-quantum signatures enabled

*(OpenSSH 10.6; 2026-10-openssh-release-notes)*

10.6 enables `ssh-mldsa44-ed25519` by default. Regenerate or remove keys from the 10.4 experimental implementation and replace the old `@openssh.com` algorithm spelling in explicit allow-lists.

### Hybrid post-quantum CA signatures

*(OpenSSH 10.6p2; 2026-11-openssh-release-notes)*

In 10.6p2, `ssh` accepts `ssh-mldsa44-ed25519` CA signatures on host certificates by default, and `sshd` does the same for user certificates.

### Finite-field Diffie–Hellman

*(10.0-10.3)*

10.0 removes finite-field Diffie–Hellman from the default server `KexAlgorithms`. To accommodate a peer that requires a fixed group, explicitly enable the required method on the server, for example `KexAlgorithms +diffie-hellman-group14-sha256`. For group exchange, compiled-in groups are used as a fallback only if the moduli file is absent. If the file exists, it must contain a group in the client's requested range.

### Server warnings for non-post-quantum key exchange

*(OpenSSH 10.6; 2026-10-openssh-release-notes)*

`sshd` now logs when a client negotiates a key exchange that lacks post-quantum protection. The warning is enabled by default and can be disabled with `WarnWeakCrypto no` in `sshd_config`.

### Client cipher preference

*(10.0-10.3)*

The 10.0 client prefers ChaCha20-Poly1305, followed by AES-GCM and then AES-CTR.

### ECDSA authentication allow-lists

*(10.0-10.3)*

In 10.3, `PubkeyAcceptedAlgorithms` and `HostbasedAcceptedAlgorithms` enforce the exact ECDSA variants listed, so an allow-list containing only `ecdsa-sha2-nistp384` restricts ECDSA authentication to that curve.

### WebAuthn signatures

*(10.0-10.3)*

10.3 completes support for FIDO WebAuthn signatures, including certificate handling, and enables acceptance of this signature format by default.

## Using token and resident keys

### Ed25519 token and export support

*(10.0-10.3)*

10.1 adds Ed25519 keys on PKCS#11 tokens to `ssh` and `ssh-agent`. 10.3 adds Ed25519 PKCS#8 output, for example `ssh-keygen -e -m PKCS8 -f ~/.ssh/id_ed25519.pub`.

### Mixed-type FIDO resident keys

*(10.4)*

When downloading resident keys from a FIDO token, `ssh-keygen` and `ssh-add` now skip unsupported key types and continue processing the remaining keys.

### PIN entry when loading token keys

*(OpenSSH 10.6; 2026-10-openssh-release-notes)*

Use `ssh-add -P` to skip PIN entry when loading from FIDO or PKCS#11 tokens that permit it, for example `ssh-add -P -K` for FIDO resident keys.

### User verification for resident FIDO keys

*(OpenSSH 10.6; 2026-10-openssh-release-notes)*

When importing resident keys, `ssh-keygen` and `ssh-add` check the credential's `credProtect` policy and preserve any requirement for PIN or biometric verification.

## Validating certificates

### User certificate principal matching

*(10.0-10.3)*

In 10.3, a user certificate checked against an `authorized_keys` `principals=` restriction must contain a matching principal. Each certificate principal is checked as one name, including any embedded commas. Wildcards in certificate principals apply to host certificates only.

### Certificate validity and daylight saving time

*(OpenSSH 10.6; 2026-10-openssh-release-notes)*

`ssh-keygen` now accounts for daylight saving time when converting local dates for certificate validity, correcting expiry times that could previously be off by an hour or more.

## Signing, exporting, and storing key material

### RSA signatures with SHA-256

*(10.0-10.3)*

In 10.0, `ssh-keygen -Y sign` selects the RSA signature algorithm from the requested hash. For a signing backend that only supports SHA-256, use `ssh-keygen -Y sign -f ~/.ssh/id_rsa -n file -Ohashalg=sha256 artifact`.

### Hexadecimal public-key export

*(OpenSSH 10.6; 2026-10-openssh-release-notes)*

Use `ssh-keygen -e -m hexdump -f ~/.ssh/id_ed25519.pub` to print the SSH wire-format key blob in hexadecimal.

### Private-key KDF rounds

*(OpenSSH 10.6; 2026-10-openssh-release-notes)*

`ssh-keygen` now defaults to 32 KDF rounds, up from 24. Reading and writing OpenSSH-format private keys is subject to a 1M-round limit.

### Screened moduli on standard output

*(10.0-10.3)*

In 10.0, `ssh-keygen -M screen -f candidates -` writes screened moduli to standard output.
