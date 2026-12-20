# Credentials and Enrollment

## Service and boot credentials

### Encrypted credentials for user services
Version boundary: Added in v256

`systemd-creds` can encrypt and decrypt credentials for a specific unprivileged user with `--user` or `--uid=`. For example, `systemd-creds encrypt --user api-token api-token.cred` encrypts a credential for the calling user.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Encrypted input for systemd-creds cat
Version boundary: Changed in v257

`systemd-creds cat` now expects encrypted credentials in base64 form, the same format as `systemd-creds decrypt` and `LoadCredentialEncrypted=`. Convert credentials supplied as raw encrypted binary before passing them to `cat`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Credentials customize interactive shells
Version boundary: Added in v257

At login, the `shell.prompt.prefix`, `shell.prompt.suffix`, and `shell.welcome` credentials populate `SHELL_PROMPT_PREFIX`, `SHELL_PROMPT_SUFFIX`, and `SHELL_PROMPT_WELCOME` for use by `/etc/profile.d/70-systemd-shell-extra.sh`. For an elevated shell, `run0 --shell-prompt-prefix='[admin] '` overrides the default prompt prefix.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Device-restricted system services use the credential broker
Version boundary: Changed in v258

System units with `PrivateDevices=` enabled or device restrictions from `DeviceAllow=` or `DevicePolicy=` now decrypt encrypted service credentials through `systemd-creds.socket`. Systemd no longer extends their device allowlist to provide direct TPM access.

Source: systemd-v258-news.md

### Mount units accept credentials
Version boundary: Added in v258

Mount units now accept `SetCredential=`, `LoadCredential=`, `ImportCredential=`, and related options. For example, set `LoadCredential=mount-token:/etc/example/mount-token` in the unit's `[Mount]` section.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Credential decryption can explicitly reject null keys
Version boundary: Changed in v259

Use `systemd-creds decrypt --refuse-null` to reject null-key credentials even when UEFI Secure Boot is reported off. Automatic acceptance when Secure Boot is reported off applies only when neither `--refuse-null` nor `--allow-null` is supplied.

Source: systemd-v259-news.md

### Reloads can control credential and extension refresh
Version boundary: Added in v260

Use the `[Service]` setting `RefreshOnReload=` to control whether reloading the service also refreshes its credentials and extensions.

Source: systemd-v260-news.md

### Keyutil can extract X.509 certificates
Version boundary: Added in v260

The `systemd-keyutil extract-certificate` verb prints the X.509 certificate. The public key verb is now named `extract-public`, with `public` retained as a compatibility alias.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Polkit authorization for unprivileged password requests
Version boundary: Added in v260

A new polkit policy allows unprivileged callers to use `systemd-ask-password`.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### TPM-sealed credentials are pinned to the TPM storage root key
Version boundary: Changed in v262

New TPM-sealed credentials are tied to the TPM's storage root key and can be used when the owner hierarchy has a PIN. Older systemd versions cannot read credentials created this way. v262 continues to accept previously created credentials.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Boot credential acceptance policy
Version boundary: Added in v262

Set `systemd.credentials_boot_policy=` on the kernel command line to control null-key boot credentials. `strict` rejects them, `tofu` accepts them on first boot or when TPM2 is absent, `relaxed` accepts them when Secure Boot is disabled or TPM2 is absent and is the default, and `off` always accepts them. Host-key and TPM2-key credentials are unaffected.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Trusted initrd credentials and SEV-SNP delivery
Version boundary: Added in v262

Systemd imports `/.extra/system_credentials/` in the initrd as trusted credentials for `$CREDENTIALS_DIRECTORY` and `LoadCredential=`. `/.extra/credentials/` and `/.extra/global_credentials/` remain untrusted and go to `$ENCRYPTED_CREDENTIALS_DIRECTORY` for `LoadCredentialEncrypted=`.

With `systemd-vmspawn --coco=sev-snp`, vmspawn appends a cpio archive containing credentials under `/.extra/system_credentials/` to the initrd. The guest must support importing that directory. These credentials have integrity and attestability through the launch measurement, without confidentiality from the host or VMM.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Disk unlock and enrollment

### Cryptenroll can infer the target device
Version boundary: Changed in v256

With no device argument, `systemd-cryptenroll` derives the target from the block device backing `/var/`. If `/var/` resides on the root filesystem, that can select the root LUKS device.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### New TPM2 enrollments have an empty default PCR mask
Version boundary: Changed in v258

New TPM2 enrollments by `systemd-cryptenroll`, `systemd-repart`, and `systemd-creds` omit the former implicit binding to the current PCR 7 value. The release recommends a managed `systemd-pcrlock` policy for PCR 7 and supports combining it with a signed PCR 11 policy.

Source: systemd-v258-news.md

### Crypttab can pin the expected volume key
Version boundary: Added in v260

The `fixate-volume-key=` option in `/etc/crypttab` pins an encrypted volume to an entry using a hash derived from the volume key. `systemd-repart` can help generate this information.

Source: systemd-v260-news.md

### TPM token selection continues past mismatches
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

`systemd-cryptsetup` and `systemd-cryptenroll` continue to other TPM tokens after a mismatch. `systemd-cryptsetup` also skips tokens with JSON parsing errors.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### TPM2 PIN enrollment defaults to Argon2id
Version boundary: Changed in v262

`systemd-cryptenroll --tpm2-with-pin=yes` now derives key material with Argon2id. Use `--tpm2-with-pin=direct` for the legacy direct/PBKDF2-compatible mode. Tune Argon2id with `--tpm2-argon2id-memory=`, `--tpm2-argon2id-iterations=`, `--tpm2-argon2id-parallelism=`, and `--tpm2-argon2id-iter-time=`.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### First-boot wizard for enrolling extra unlock mechanisms
Version boundary: Added in v262

`systemd-cryptenroll-firstboot.service` provides an optional wizard to enroll additional recovery unlock mechanisms on systems configured for unattended TPM-based disk unlock.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
