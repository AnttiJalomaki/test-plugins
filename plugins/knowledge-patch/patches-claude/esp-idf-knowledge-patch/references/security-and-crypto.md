# Security and Cryptography

## PSA Crypto, hardware keys, and Mbed TLS migration

### Mbed TLS 4, PSA initialization, and hardware ECDSA

*Attribution: 6.0.*

Port legacy Mbed TLS primitives to PSA Crypto. ESP-IDF initializes PSA in normal startup, so code that performs crypto, parses a certificate or key, or starts TLS before that initialization must call `psa_crypto_init()` itself. Replace the removed hardware-backed ECDSA context helpers and `esp_ecdsa_pk_conf_t` setup by populating an `esp_ecdsa_opaque_key_t` and importing it through `psa_import_key()`.

### Explicit SHA mode selection

*Attribution: 5.5.*

On targets with hardware SHA support, call `esp_sha_set_mode()` before `esp_sha_block()` or `esp_sha_dma()` to select the hash algorithm.

```c
esp_sha_set_mode(SHA2_256);
```

### TLS peer and RNG compatibility

*Attribution: 6.0.*

Update X.509 writers, cookie setup, ticket setup, and other affected callers to the prototypes that use the PSA RNG instead of application RNG callbacks. Update TLS or DTLS 1.2 peers that require finite-field DHE, RSA key exchange, or static ECDH, and replace certificates using curves below 250 bits.

### Mbed TLS configuration and headers

*Attribution: 6.0.*

ARIA and `secp192r1` are disabled by default. Mbed TLS threading now defaults to the pthread implementation, which provides thread-safe PSA key management and initialization. Use `aes/esp_aes.h`, `aes/esp_aes_gcm.h`, and `sha/sha_core.h` for the removed target-specific AES, GCM, and SHA headers. `sha/sha_core.h` also replaces the removed `sha/sha_block.h` and `sha/sha_dma.h`.

### Mbed TLS feature defaults

*Attribution: 5.4.0.*

`MBEDTLS_ECP_FIXED_POINT_OPTIM` and `MBEDTLS_SHA3_C` now default to off. Enable SHA-3 support if the application uses it, or enable fixed-point ECC optimization when software ECC performance matters.

### Mbed TLS filesystem functions

*Attribution: 5.4.0.*

Set `CONFIG_MBEDTLS_FS_IO=y` in projects that use the Mbed TLS file-based APIs.

### PSA persistent keys

*Attribution: 6.0.*

Initialize NVS before first use of PSA persistent keys. The ESP-IDF implementation of PSA Internal Trusted Storage stores this data in NVS and works without a filesystem.

### Persistent PSA opaque keys

*Attribution: 6.1.*

Re-import persistent PSA ECDSA and HMAC opaque keys stored by earlier ESP-IDF versions. Their storage format changed in v6.1.

### Hardware-backed HMAC through PSA

*Attribution: 6.0.0.*

Populate an `esp_hmac_opaque_key_t` and import it with `psa_import_key()` to use a hardware-backed HMAC key with the PSA MAC APIs.

### ESP-TLS Digital Signature peripheral

*Attribution: 6.0.0.*

Enable `CONFIG_MBEDTLS_HARDWARE_RSA_DS_PERIPHERAL=y` and supply `esp_tls_cfg_t.ds_data` to use RSA signing via the Digital Signature peripheral. The PSA driver replaces legacy Mbed TLS alternative hooks such as `esp_rsa_sign_alt()`.

## ESP-TLS, certificate verification, and trust stores

### ESP-TLS stack selection

*Attribution: 6.0.*

Built-in wolfSSL support was removed. Select the default Mbed TLS backend, or enable `CONFIG_ESP_TLS_CUSTOM_STACK`, implement `esp_tls_stack_ops_t`, and call `esp_tls_register_stack()` before creating connections. Replace `esp_tls_conn_http_new()` with `esp_tls_conn_http_new_sync()` or `esp_tls_conn_http_new_async()` and supply an `esp_tls_t` created with `esp_tls_init()`.

### Direct Mbed TLS hostname verification

*Attribution: 5.5.0.*

Before starting a connection that verifies the server certificate with Mbed TLS directly, call `mbedtls_ssl_set_hostname()` with the expected server hostname and check the result. ESP-TLS handles hostname setup for its callers.

### ESP-TLS server connections

*Attribution: 5.5.0.*

ESP-TLS can set a handshake timeout. Its server API supports asynchronous session creation and TLS-PSK authentication.

### TLS 1.3 dynamic buffers

*Attribution: 5.5.0.*

Mbed TLS supports dynamic buffers during TLS 1.3 handshakes.

### Secure elements across targets

*Attribution: 5.5.0.*

ESP-TLS secure-element support is available across all chip targets.

### ATECC608 with ESP-TLS

*Attribution: 6.0.0.*

The ATECC608 secure-element integration is unavailable in this release after the PSA migration. Treat firmware that requires ATECC608-backed TLS as incompatible with this release.

### Pre-generated certificate bundles

*Attribution: 5.4.0.*

The binary certificate bundle format changed. Rebuild pre-generated bundles with the 5.4 version of `gen_crt_bundle.py`, or let the ESP-IDF build generate and attach the bundle.

### TLS root certificate bundle

*Attribution: 6.0.0.*

The bundled Mbed TLS trust store drops deprecated CA certificates. Check endpoints that depend on the built-in bundle before deploying new firmware.

## Secure Boot restrictions and hardware Key Manager removal

### ECDSA Secure Boot V2 restrictions by release and target

*Attribution: 5.5.0-2, releases, 2026-09-espressif-esp-idf-release-notes, 2026-11-espressif-esp-idf-release-notes.*

ESP-IDF v5.5.5 disables ECDSA Secure Boot V2 on ESP32-H2, ESP32-C5, and ESP32-P4 because of a vulnerability in the ECDSA secure boot flow.

The ECDSA Secure Boot V2 restriction documented for v5.5.5 also applies in v6.1. [v6.1 change](https://github.com/espressif/esp-idf/commit/3664bd2d7e2242ba8c26e97a66a92954e76dc4c3)

ESP-IDF v5.2.8 and v5.3.6 disable ECDSA Secure Boot V2 on ESP32-H2, ESP32-C5, and ESP32-P4, as well as on the preview targets ESP32-H4, ESP32-S31, and ESP32-H21. [v5.2.8 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.2.8) · [v5.3.6 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.3.6)

ESP-IDF v5.4.5 disables ECDSA Secure Boot V2 on ESP32-H2. [v5.4.5 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.4.5)

### 192-bit Secure Boot curve removed

*Attribution: 6.1.*

Secure Boot drops support for the 192-bit ECDSA curve with the upgrade to Mbed TLS 4.1.0.

### Hardware Key Manager support removed

*Attribution: 2026-10-espressif-esp-idf-release-notes, 2026-11-espressif-esp-idf-release-notes.*

ESP-IDF v5.5.6 and v6.1.1 remove hardware Key Manager support on ESP32-C5, ESP32-P4, and ESP32-S31. [v5.5.6 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.5.6) · [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

## TEE attestation and secure storage

### Trusted Execution Environment on ESP32-C6

*Attribution: 5.5.0.*

ESP32-C6 supports ESP-TEE for applications that need to run security-sensitive operations in an isolated environment.

### TEE attestation

*Attribution: 6.0.0.*

Replace `esp_tee_att_generate_token()` with `psa_initial_attest_get_token_size()` for sizing the token buffer and `psa_initial_attest_get_token()` for obtaining the token.

### TEE secure-storage AES-GCM

*Attribution: 6.0.0.*

Pass the IV and its length explicitly to `esp_tee_sec_storage_aead_encrypt()` and `esp_tee_sec_storage_aead_decrypt()`. Keep the IV returned by encryption with the ciphertext so decryption can use it.

### TEE secure-storage ECDSA keys

*Attribution: 6.0.0.*

Select a secure-storage private key by setting `tee_key_id`. The `use_tee_sec_stg_key` flag was removed, and secure-storage operations no longer support `secp192r1` keys.

## BluFi, provisioning security, and NVS encryption

### BluFi protocol and client cryptography

*Attribution: 6.0, 6.0.0.*

In 6.0, upgrade the firmware and its BluFi client together. The BluFi protocol sub-version changed from `0x03` to `0x04` with the new PSA-backed security negotiation, so older clients may fail during negotiation.

For 6.0.0, custom BluFi clients need SHA-256, 3072-bit FFDHE keys, and AES-256 for the updated security negotiation.

### Security2 provisioning compatibility

*Attribution: 5.5.0.*

The Security2 scheme changed how it uses the AES-GCM IV. Update provisioning clients to match the device firmware’s 5.5 Security2 protocol.

### NVS encryption scheme

*Attribution: 6.0.*

HMAC-based NVS encryption is now the default when NVS encryption and flash encryption are enabled on a chip with HMAC support. For an existing installation that uses the flash-encryption-based scheme, keep it selected with `CONFIG_NVS_SEC_KEY_PROTECT_USING_FLASH_ENC=y`.

## OTA delivery, partition selection, and application metadata

### Pre-encrypted OTA example

*Attribution: 5.5.*

Find the `pre_encrypted_ota` example at `esp_encrypted_img/examples/pre_encrypted_ota` in the `idf-extra-components` repository.

### Resumable OTA downloads

*Attribution: 5.5.0.*

An OTA updater can resume a partially downloaded image after an error or reboot.

### OTA updates for data and boot partitions

*Attribution: 5.5.0.*

OTA can update partitions such as the bootloader, partition table, and NVS in addition to application slots. The partition table also supports the `primary` subtype for the `bootloader` and `partition_table` types.

### OTA chip-revision checks

*Attribution: 5.5.0.*

HTTPS OTA validates an image’s minimum and maximum chip revisions. Set both bounds to match the hardware revisions intended to receive the image.

### OTA begin and the previous boot slot

*Attribution: 5.5.0.*

`esp_ota_begin()` invalidates the OTA-data slot for the last booted app. Account for this if an update flow relies on that slot’s previous boot selection.

### Rollback without an immediate restart

*Attribution: 5.5.0.*

Use `esp_ota_mark_app_invalid_rollback()` to mark the application invalid for rollback and let the application choose when to restart.

### HTTPS OTA and application metadata

*Attribution: 6.0.*

Set `CONFIG_ESP_HTTPS_OTA_ENABLE_PARTIAL_DOWNLOAD=y` before enabling partial HTTP downloads in the OTA configuration. For application metadata, include `esp_app_desc.h` from `esp_app_format` and use `esp_app_get_description()` and `esp_app_get_elf_sha256()` in place of the removed OTA wrappers.

### Plain HTTP in HTTPS OTA

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

In v6.1.1 and v5.4.5, `esp_https_ota` rejects `http://` URLs by default. Explicitly enable HTTP downloads if your update server uses plain HTTP. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1) · [v5.4.5 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.4.5)
