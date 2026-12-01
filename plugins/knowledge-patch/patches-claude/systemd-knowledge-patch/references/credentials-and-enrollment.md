# Credentials and Enrollment

## Null-key decoding and boot policy

### Null-key credential decoding requires opt-in (256)

`systemd-creds --with-key=null` is the new name for the fixed-key `tpm2-absent` mode. Treat those credentials as unauthenticated plaintext. Decoding them with `systemd-creds decrypt` requires `--allow-null`.

### Credential decryption can explicitly reject null keys (259)

Use `systemd-creds decrypt --refuse-null` to reject null-key credentials even with Secure Boot off, or `--allow-null` to accept them explicitly. With neither switch set, decryption still accepts null keys when UEFI Secure Boot is reported off. The Varlink `Decrypt()` call offers equivalent controls.

### Boot credential policy can restrict the null key (2026-09-systemd-systemd-release-notes)

Set `systemd.credentials_boot_policy=strict` to reject null-key boot credentials, or use `tofu` to accept them on first boot or when TPM2 is absent. The default `relaxed` accepts them when Secure Boot is disabled or TPM2 is absent, and `off` always accepts them. The policy applies only to null-key credentials.

## Encrypted credential encoding and TPM format compatibility

### Encrypted credentials use base64 with systemd-creds cat (257)

`systemd-creds cat` now expects encrypted credentials in the same base64 format as `decrypt` and `LoadCredentialEncrypted=`. Update producers that still write the raw encrypted blob.

### TPM-sealed credentials use the storage root key (2026-09-systemd-systemd-release-notes)

New TPM-sealed credentials are pinned to the TPM storage root key, which allows their use with a PIN-protected owner hierarchy. Keep a compatible credential if the system must boot with an older systemd release, since older releases cannot read the new format and v262 can read both formats.

## User credentials and sandboxed decryption

### Encrypted credentials can target an unprivileged user (256)

Use `systemd-creds encrypt --user input.txt secret.cred` to prepare a user-scoped credential. The `--uid=` option targets a specific user.

### Sandboxed services use the credential broker (258)

Units with `PrivateDevices=`, `DevicePolicy=`, or `DeviceAllow=` use `systemd-creds.socket` to decrypt their credentials, so systemd no longer adds TPM device access to their allowlists. User services can now load encrypted service credentials, including TPM-backed credentials.

## Importing and supplying credentials

### Imported credentials can be renamed (257)

Use `ImportCredential=upstream-token:app-token` in `[Service]` to expose an imported credential under the name the service expects.

### Socket-backed credentials in credential directories (258.10-261.2)

The service manager can obtain credentials by connecting to sockets found in credential directories.

### Mount units can consume credentials (258-release-notes)

Set `LoadCredential=`, `SetCredential=`, or `ImportCredential=` in `[Mount]` to provide data to a mount helper through the same credential mechanism used by services.

### Device and network configuration from credentials (256-release-notes)

`systemd-udev-load-credentials.service` loads udev rules and `udev.conf` drop-ins from credentials. `systemd-network-generator` also accepts `.netdev`, `.link`, `.network`, and `networkd.conf` configuration from system credentials, and networkd can obtain WireGuard secrets from credentials.

### Initrd can carry trusted system credentials (2026-09-systemd-systemd-release-notes)

Place credentials in `/.extra/system_credentials/` in the initrd to make them available through `$CREDENTIALS_DIRECTORY` and `LoadCredential=`. With `systemd-vmspawn --coco=sev-snp`, vmspawn appends the credentials there in a cpio archive covered by the launch measurement, so the guest needs support for this path and the host or VMM can still read the credentials.

## Encryption key selection and automatic TPM fallback

### Varlink credential encryption can select its key binding (259-release-notes)

Set `withKey` in the Varlink `Encrypt()` request to select what the credential is bound to, using the same mode as the CLI's `--with-key=` option.

### TPM sealing in automatic credential mode (258.10-261.2)

With `systemd-creds encrypt --with-key=auto`, TPM2 sealing failure alone no longer prevents encryption. Select an explicit TPM2 key mode when sealing to the TPM is required.

## Enrollment target and TPM token selection

### Cryptenroll can infer the enrollment device (256)

With no device argument, `systemd-cryptenroll` derives it from the block device backing `/var`. Supply the target explicitly when enrolling a different LUKS volume.

### TPM token selection on LUKS volumes (258.10-261.2)

Cryptsetup and cryptenroll continue to the next TPM token when the current token does not match the local TPM. Cryptsetup also skips tokens whose JSON cannot be parsed.

## TPM unlock, PCR defaults, and combined policies

### TPM2 can unlock a volume during enrollment (256-release-notes)

`systemd-cryptenroll` can unlock a LUKS volume with an existing TPM2 enrollment while adding a new slot. New PIN-less TPM enrollments opt out of dictionary-attack protection to avoid lockouts after unexpected PCR changes.

### TPM enrollments start with an empty PCR mask (258)

New TPM enrollments made by `systemd-cryptenroll`, `systemd-repart`, and `systemd-creds` default to an empty mask. Use a managed `systemd-pcrlock` policy when enrollment must depend on PCR 7, so routine Secure Boot policy changes can be handled without pinning one literal measurement.

### Disk unlock can require both vendor and local PCR policies (257)

Systemd-cryptenroll and systemd-cryptsetup can combine a signed PCR policy with a local systemd-pcrlock policy, binding unlock to both the vendor's trusted OS measurements and locally managed measurements.

## TPM PINs and unattended enrollment

### TPM2 PIN enrollment defaults to Argon2id (2026-09-systemd-systemd-release-notes)

`systemd-cryptenroll --tpm2-with-pin=yes` now uses Argon2id. Use `--tpm2-with-pin=direct` for the legacy mode, or tune Argon2id with `--tpm2-argon2id-memory=`, `--tpm2-argon2id-iterations=`, `--tpm2-argon2id-parallelism=`, and `--tpm2-argon2id-iter-time=`.

### Cryptenroll supports unattended unlock during enrollment (2026-09-systemd-systemd-release-notes)

`systemd-cryptenroll --unlock-empty` attempts an empty passphrase without prompting. `--unlock-headless` selects `--unlock-tpm2` when a TPM is available and `--unlock-empty` otherwise. The optional `systemd-cryptenroll-firstboot.service` offers additional recovery enrollment for unattended TPM-encrypted systems.

## PKCS#11 and FIDO2 enrollment and verification

### PKCS#11 enrollment accepts EC and bare public keys (256-release-notes)

`systemd-cryptenroll` can enroll a PKCS#11 public key directly. Both enrollment and unlocking now support PKCS#11 EC keys alongside RSA.

### Crypttab can control FIDO2 verification (257-release-notes)

Use `fido2-pin=`, `fido2-up=`, and `fido2-uv=` to control the PIN prompt, user-presence check, and user verification independently. For example, `fido2-uv=yes` requests user verification when unlocking the volume.

## Crypttab keyrings, password caches, and key pinning

### Crypttab can link a volume key into a keyring (256-release-notes)

Add the `link-volume-key=` option to a `crypttab` entry to put the volume key in a kernel keyring when cryptsetup opens the volume.

### Crypttab can reuse an unlock password without caching new ones (257)

Add `password-cache=read-only` to a crypttab entry to read cached passwords without storing a newly entered password. Use `password-cache=no` to disable both.

### Crypttab can pin the expected volume key (260)

Use `fixate-volume-key=` in `/etc/crypttab` to pin an entry to a hash derived from the encrypted volume's key. Repart can help generate the pin.

## Crypttab keyslot and volume-key measurements

### Crypttab can measure the unlocking keyslot into an NvPCR (259)

Set `tpm2-measure-keyslot-nvpcr=cryptsetup` in a `crypttab` entry's options to measure the LUKS keyslot used for unlock into that NvPCR. GPT auto-discovery uses the `cryptsetup` NvPCR for its generated configuration.

### Crypttab volume-key measurement chooses PCR banks automatically (2026-09-systemd-systemd-release-notes)

Remove `tpm2-measure-bank=` from `/etc/crypttab`. The option has no effect because systemd-pcrextend selects all suitable banks for volume-key measurements.

## Certificate and public key extraction

### Keyutil extraction verbs (260-release-notes)

Use `systemd-keyutil extract-certificate` to print the X.509 certificate. The `public` verb has been renamed to `extract-public`, with `public` still accepted as an alias.
