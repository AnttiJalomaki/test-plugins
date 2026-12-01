# Cryptography and Security

## TLS backend and PSA migration

### ESP-TLS stack selection (6.0)

Built-in wolfSSL support was removed. Select the default Mbed TLS backend, or enable `CONFIG_ESP_TLS_CUSTOM_STACK`, implement `esp_tls_stack_ops_t`, and call `esp_tls_register_stack()` before creating connections. Replace `esp_tls_conn_http_new()` with `esp_tls_conn_http_new_sync()` or `esp_tls_conn_http_new_async()` and supply an `esp_tls_t` created with `esp_tls_init()`.

### Mbed TLS 4, PSA initialization, and hardware ECDSA (6.0)

Port legacy Mbed TLS primitives to PSA Crypto. ESP-IDF initializes PSA in normal startup, so code that performs crypto, parses a certificate or key, or starts TLS before that initialization must call `psa_crypto_init()` itself. Replace the removed hardware-backed ECDSA context helpers and `esp_ecdsa_pk_conf_t` setup by populating an `esp_ecdsa_opaque_key_t` and importing it through `psa_import_key()`.

### TLS peer and RNG compatibility (6.0)

Update X.509 writers, cookie setup, ticket setup, and other affected callers to the prototypes that use the PSA RNG instead of application RNG callbacks. Update TLS or DTLS 1.2 peers that require finite-field DHE, RSA key exchange, or static ECDH, and replace certificates using curves below 250 bits.

### Mbed TLS configuration and headers (6.0)

ARIA and `secp192r1` are disabled by default. Mbed TLS threading now defaults to the pthread implementation, which provides thread-safe PSA key management and initialization. Use `aes/esp_aes.h`, `aes/esp_aes_gcm.h`, and `sha/sha_core.h` for the removed target-specific AES, GCM, and SHA headers. `sha/sha_core.h` also replaces the removed `sha/sha_block.h` and `sha/sha_dma.h`.

### PSA persistent keys (6.0)

Initialize NVS before first use of PSA persistent keys. The ESP-IDF implementation of PSA Internal Trusted Storage stores this data in NVS and works without a filesystem.

### Persistent PSA opaque keys (6.1)

Re-import persistent PSA ECDSA and HMAC opaque keys stored by earlier ESP-IDF versions. Their storage format changed in v6.1.

### Hardware-backed HMAC through PSA (6.0.0)

Populate an `esp_hmac_opaque_key_t` and import it with `psa_import_key()` to use a hardware-backed HMAC key with the PSA MAC APIs.

### ESP-TLS Digital Signature peripheral (6.0.0)

Enable `CONFIG_MBEDTLS_HARDWARE_RSA_DS_PERIPHERAL=y` and supply `esp_tls_cfg_t.ds_data` to use RSA signing via the Digital Signature peripheral. The PSA driver replaces legacy Mbed TLS alternative hooks such as `esp_rsa_sign_alt()`.

## TLS verification, certificates, and buffers

### Direct Mbed TLS hostname verification (5.5.0)

Before starting a connection that verifies the server certificate with Mbed TLS directly, call `mbedtls_ssl_set_hostname()` with the expected server hostname and check the result. ESP-TLS handles hostname setup for its callers.

### Pre-generated certificate bundles (5.4.0)

The binary certificate bundle format changed. Rebuild pre-generated bundles with the 5.4 version of `gen_crt_bundle.py`, or let the ESP-IDF build generate and attach the bundle.

### TLS root certificate bundle (6.0.0)

The bundled Mbed TLS trust store drops deprecated CA certificates. Check endpoints that depend on the built-in bundle before deploying new firmware.

### ESP-TLS server connections (5.5.0)

ESP-TLS can set a handshake timeout. Its server API supports asynchronous session creation and TLS-PSK authentication.

### TLS 1.3 dynamic buffers (5.5.0)

Mbed TLS supports dynamic buffers during TLS 1.3 handshakes.

### Mbed TLS feature defaults (5.4.0)

`MBEDTLS_ECP_FIXED_POINT_OPTIM` and `MBEDTLS_SHA3_C` now default to off. Enable SHA-3 support if the application uses it, or enable fixed-point ECC optimization when software ECC performance matters.

### Mbed TLS filesystem functions (5.4.0)

Set `CONFIG_MBEDTLS_FS_IO=y` in projects that use the Mbed TLS file-based APIs.

### Secure-element target support and ATECC608 compatibility (5.5.0; 6.0.0)

**5.5.0:** ESP-TLS secure-element support is available across all chip targets.

**6.0.0:** The ATECC608 secure-element integration is unavailable in this release after the PSA migration. Treat firmware that requires ATECC608-backed TLS as incompatible with this release.

## Hardware SHA and Key Manager

### Explicit SHA mode selection (5.5)

On targets with hardware SHA support, call `esp_sha_set_mode()` before `esp_sha_block()` or `esp_sha_dma()` to select the hash algorithm.

```c
esp_sha_set_mode(SHA2_256);
```

### Hardware Key Manager removal (2026-10-espressif-esp-idf-release-notes; 2026-11-espressif-esp-idf-release-notes)

ESP-IDF v5.5.6 and v6.1.1 remove hardware Key Manager support on ESP32-C5, ESP32-P4, and ESP32-S31. [v5.5.6 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.5.6) · [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

## Secure Boot compatibility

### ECDSA Secure Boot V2 restrictions (5.5.0-2; releases; 2026-09-espressif-esp-idf-release-notes; 2026-11-espressif-esp-idf-release-notes)

ECDSA Secure Boot V2 is disabled on the following release/target combinations:

| Release | Targets | Source batch |
| --- | --- | --- |
| v5.5.5 | ESP32-H2, ESP32-C5, ESP32-P4 | 5.5.0-2 |
| v6.1 | ESP32-H2, ESP32-C5, ESP32-P4 | releases |
| v5.2.8 and v5.3.6 | ESP32-H2, ESP32-C5, ESP32-P4; preview targets ESP32-H4, ESP32-S31, ESP32-H21 | 2026-09-espressif-esp-idf-release-notes |
| v5.4.5 | ESP32-H2 | 2026-11-espressif-esp-idf-release-notes |

The v5.5.5 restriction is due to a vulnerability in the ECDSA secure boot flow.

[v6.1 change](https://github.com/espressif/esp-idf/commit/3664bd2d7e2242ba8c26e97a66a92954e76dc4c3) · [v5.2.8 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.2.8) · [v5.3.6 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.3.6) · [v5.4.5 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.4.5)

### 192-bit Secure Boot curve removed (6.1)

Secure Boot drops support for the 192-bit ECDSA curve with the upgrade to Mbed TLS 4.1.0.

## Provisioning security and BluFi

### Security2 provisioning compatibility (5.5.0)

The Security2 scheme changed how it uses the AES-GCM IV. Update provisioning clients to match the device firmware’s 5.5 Security2 protocol.

### Protocomm security defaults (6.0)

Protocomm security versions 0 and 1 are disabled by default. If an existing provisioning client requires one of them, enable the corresponding `CONFIG_ESP_PROTOCOMM_SUPPORT_SECURITY_VERSION_0` or `CONFIG_ESP_PROTOCOMM_SUPPORT_SECURITY_VERSION_1` option.

### BluFi protocol and client cryptography (6.0; 6.0.0)

**6.0:** Upgrade the firmware and its BluFi client together. The BluFi protocol sub-version changed from `0x03` to `0x04` with the new PSA-backed security negotiation, so older clients may fail during negotiation.

**6.0.0:** Custom BluFi clients need SHA-256, 3072-bit FFDHE keys, and AES-256 for the updated security negotiation.

## TEE attestation and secure storage

### Trusted Execution Environment on ESP32-C6 (5.5.0)

ESP32-C6 supports ESP-TEE for applications that need to run security-sensitive operations in an isolated environment.

### TEE attestation (6.0.0)

Replace `esp_tee_att_generate_token()` with `psa_initial_attest_get_token_size()` for sizing the token buffer and `psa_initial_attest_get_token()` for obtaining the token.

### TEE secure-storage AES-GCM (6.0.0)

Pass the IV and its length explicitly to `esp_tee_sec_storage_aead_encrypt()` and `esp_tee_sec_storage_aead_decrypt()`. Keep the IV returned by encryption with the ciphertext so decryption can use it.

### TEE secure-storage ECDSA keys (6.0.0)

Select a secure-storage private key by setting `tee_key_id`. The `use_tee_sec_stg_key` flag was removed, and secure-storage operations no longer support `secp192r1` keys.

## NVS encryption

### NVS encryption scheme (6.0)

HMAC-based NVS encryption is now the default when NVS encryption and flash encryption are enabled on a chip with HMAC support. For an existing installation that uses the flash-encryption-based scheme, keep it selected with `CONFIG_NVS_SEC_KEY_PROTECT_USING_FLASH_ENC=y`.
