# Security, Storage, and Firmware Update

## Contents

- [Bootloaders, TF-M, and firmware updates](#bootloaders-tf-m-and-firmware-updates)
- [Cryptography, entropy, and TLS configuration](#cryptography-entropy-and-tls-configuration)
- [Filesystems and disks](#filesystems-and-disks)
- [Flash, partitions, disks, and memory cells](#flash-partitions-disks-and-memory-cells)
- [MCUmgr management and transports](#mcumgr-management-and-transports)
- [OTA clients](#ota-clients)
- [Secure Storage](#secure-storage)
- [Settings and key-value storage](#settings-and-key-value-storage)

## Bootloaders, TF-M, and firmware updates

### IronSide SE firmware update (4.2.0-update-2)

Use `samples/boards/nordic/nrf_ironside/update` as the starting point for updating IronSide SE firmware from Zephyr.

### MCUboot direct-XIP slot 1 (4.4.0)

Use `SB_CONFIG_MCUBOOT_DIRECT_XIP_GENERATE_VARIANT=y` in an MCUboot direct-XIP sysbuild to generate the slot 1 image automatically. For a build that needs to select the slot 1 partition explicitly, pass `-S slot1-partition` to `west build`.

### MCUboot encryption API (4.0.0)

`boot_enc_encrypt()` and `boot_enc_decrypt()` replace `boot_encrypt()`, and the old key-decryption entry point is now `boot_decrypt_key()`. Pass a slot number to `boot_enc_valid()` and `boot_enc_load()`, and use `CONFIG_MCUBOOT_ENC_BUILTIN_KEY=y` when integrating a built-in key.

### MCUboot header validation (4.0.0-update-2)

Callers of `boot_is_header_valid()` now pass boot state into the validation function. MCUboot also removes the target config header feature.

### MCUboot image and configuration support (4.0.0)

Use `EXTRA_CONF_FILE` in place of `OVERLAY_CONFIG` for extra configuration. MCUboot and `imgtool` support SHA-512 and LZMA2 images with an ARM Thumb filter, and `imgtool` can generate images marked as non-bootable.

### MCUboot imgtool arguments (migration-4.0)

Move signing flags from the removed `CONFIG_MCUBOOT_CMAKE_WEST_SIGN_PARAMS` setting to `CONFIG_MCUBOOT_EXTRA_IMGTOOL_ARGS`. The imgtool integration in `west sign` is deprecated.

### MCUboot RAM-load revert (4.4.2)

MCUboot can boot revert-capable images in RAM-load mode with the version bundled in 4.4.2.

### MCUboot scratch and flash geometry (4.0.0-update-2)

MCUboot can keep the image encrypted in the swap scratch area. It can calculate the maximum sector count automatically and report maximum image sizes for additional images.

### MCUboot swap modes and slot sizing

**4.1.0 — MCUboot offset swap and HEX flags.**

Select experimental swap using offset in sysbuild with `SB_CONFIG_MCUBOOT_MODE_SWAP_USING_OFFSET=y`. When an encryption key is configured in Kconfig, signed HEX files now carry the encrypted flag in the image header.

**migration-4.1 — MCUboot swap using move.**

Replace `SB_CONFIG_MCUBOOT_MODE_SWAP_WITHOUT_SCRATCH` with `SB_CONFIG_MCUBOOT_MODE_SWAP_USING_MOVE` in sysbuild. In MCUmgr configurations, replace `CONFIG_MCUBOOT_BOOTLOADER_MODE_SWAP_WITHOUT_SCRATCH` with `CONFIG_MCUBOOT_BOOTLOADER_MODE_SWAP_USING_MOVE`.

**migration-4.3 — MCUboot swap mode and slot sizing.**

MCUboot now defaults to swap using offset. Rebalance layouts optimized for swap using move so the secondary slot has one more sector than the primary, or use equal-sized slots. Keep an existing move layout by setting `SB_CONFIG_MCUBOOT_MODE_SWAP_USING_MOVE=y` in sysbuild.

### nRF53 and nRF91 TF-M partitioning (migration-4.0)

Use the common overlays in `dts/common/nordic` to supply default TF-M flash and RAM partitions for nRF53 and nRF91 boards.

### STM32 TF-M BL2 crypto (migration-4.2)

With TF-M 2.2, BL2 on `b_u585i_iot02a//ns`, `nucleo_l552ze_q//ns`, and `stm32l562e_dk//ns` uses Mbed TLS software crypto. Hardware crypto acceleration is available in the runtime secure firmware.

### Sysbuild firmware loader (4.2.0)

Select `SB_CONFIG_MCUBOOT_MODE_FIRMWARE_UPDATER=y` with `SB_CONFIG_FIRMWARE_LOADER=y` to configure a firmware loader image alongside the application. Set `SB_CONFIG_FIRMWARE_LOADER_IMAGE_SMP_SVR=y` to select the `smp-svr` image.

### Sysbuild single-application RAM load (4.2.0)

Select `SB_CONFIG_MCUBOOT_MODE_SINGLE_APP_RAM_LOAD=y` for MCUboot's single-application RAM-load mode.

### TF-M attestation upgrades (migration-4.3)

Migrate systems running Zephyr 3.7 through 4.2 with TF-M 2.1.0–2.1.2 directly to Zephyr 4.3 or later to pick up the attestation compatibility fix.

### TF-M BL2 image signing (migration-4.3)

Boards that build TF-M non-secure targets with BL2 must include the flash controller in their flash layout. Signing now derives `--align` from `write_block_size` with a fallback of 1 for specific vendors, accounts for image count and the largest image when calculating `--max-sectors`, and applies `--confirm` to both secure and non-secure HEX images.

### TF-M firmware updates

**migration-4.3 — TF-M firmware updates.**

Use the signed secure and non-secure BIN artifacts for firmware updates. The updated images are unconfirmed by default, so call `psa_fwu_accept()` after successful boot to prevent rollback on the next reboot.

**4.4.0-update-2-2 — TF-M firmware update validation.**

Zephyr 4.4 updates TF-M from 2.2.0 to 2.2.2 and addresses missing TLV payload length validation in TF-M firmware updates (CVE-2025-53022). [TF-M 2.2.2 release notes](https://trustedfirmware-m.readthedocs.io/en/tf-mv2.2.2/releases/2.2.2.html) · [Advisory](https://trustedfirmware-m.readthedocs.io/en/latest/security/security_advisories/fwu_tlv_payload_out_of_bounds_vulnerability.html)

**2026-10-zephyrproject-rtos-zephyr-release-notes — TF-M firmware updates from 4.2.**

Zephyr 4.3.2 fixes the TF-M over-the-air firmware upgrade path from Zephyr 4.2.

### TF-M hardware rollback counter (migration-4.0)

Set `CONFIG_TFM_IMAGE_SECURITY_COUNTER` explicitly when using TF-M hardware rollback protection. The counter is now independent of the image version.

### TF-M module versions (migration-4.3)

TF-M builds now use the workspace versions of MCUboot and Ethos after removal of CMake's automatic downloads. Pin custom versions of either module in the west manifest.

### TF-M non-secure headers (4.4.0)

Non-secure applications receive the TF-M interface headers through the `zephyr_interface` CMake target. Remove explicit `tfm_api` linkage that was added to obtain those headers.

### TF-M secure UART (migration-4.4)

Use `CONFIG_TFM_SECURE_UART` to control TF-M's `SECURE_UART1` definition. The Zephyr setting overrides the TF-M platform value.

## Cryptography, entropy, and TLS configuration

### CSPRNG configuration (4.4.0)

Replace `CONFIG_CSPRNG_AVAILABLE` with `CONFIG_ENTROPY_NODE_ENABLED` and migrate from the deprecated `CONFIG_CTR_DRBG_CSPRNG_GENERATOR` to `CONFIG_PSA_CSPRNG_GENERATOR`. `CONFIG_ENTROPY_PSA_CRYPTO_RNG` is also deprecated.

### CTR-DRBG backend (migration-4.0)

Enable Mbed TLS when selecting `CONFIG_CTR_DRBG_CSPRNG_GENERATOR`. The generator's TinyCrypt backend has been removed.

### Hardware-accelerated PSA Crypto (2026-10-zephyrproject-rtos-zephyr-release-notes)

Applications can use hardware acceleration through the PSA Crypto API on supported targets, including selected STM32 devices. [PSA Crypto](https://docs.zephyrproject.org/latest/services/crypto/psa_crypto.html#psa-crypto) · [4.5.0 release notes](https://github.com/zephyrproject-rtos/zephyr/releases/tag/v4.5.0)

### JWT signing backend

**4.0.0 — JWT signing backend.**

JWT RSA signing now defaults to PSA Crypto through `CONFIG_JWT_SIGN_RSA_PSA`. Use `CONFIG_JWT_SIGN_RSA_LEGACY=y` for Mbed TLS RSA signing or `CONFIG_JWT_SIGN_ECDSA_PSA=y` for PSA ECDSA signing.

**migration-4.0 — Removed JWT signing options.**

Remove `CONFIG_JWT_SIGN_RSA` and `CONFIG_JWT_SIGN_ECDSA` from project configuration. JWT's TinyCrypt signing backend has also been removed.

**migration-4.4 — Legacy JWT signing option.**

Remove `CONFIG_JWT_SIGN_RSA_LEGACY` from project configuration.

### Mbed TLS and TF-PSA-Crypto

**4.4.0 — Mbed TLS and TF-PSA-Crypto.**

Mbed TLS 4.1.0 provides TLS and X.509, and cryptography now comes from the separate TF-PSA-Crypto 1.1.0 west module. Run `west update` to fetch the new module. Migrate removed Mbed TLS cipher, digest, and public-key selections to the required PSA capabilities, and drop `CONFIG_PSA_WANT_KEY_TYPE_DES`, `CONFIG_PSA_WANT_ECC_SECP_K1_192`, `CONFIG_PSA_WANT_ECC_SECP_R1_192`, and `CONFIG_PSA_WANT_ECC_SECP_R1_224` options.

**migration-4.4 — Mbed TLS and TF-M compatibility.**

TF-M still builds with Mbed TLS 3.6.5. Remove `CONFIG_CUSTOM_MBEDTLS_CFG_FILE`, `CONFIG_MBEDTLS_USE_PSA_CRYPTO`, and the old `CONFIG_MBEDTLS_KEY_EXCHANGE_{DHE_PSK,DHE_RSA,RSA,RSA_PSK}_ENABLED` selections.

**4.4.0-guide — Removed Mbed TLS crypto options.**

Remove `CONFIG_MBEDTLS_CMAC`, `CONFIG_MBEDTLS_ECJPAKE_C`, `CONFIG_MBEDTLS_GENPRIME_ENABLED`, `CONFIG_MBEDTLS_HKDF_C`, and `CONFIG_MBEDTLS_POLY1305` from project configuration when migrating to 4.4.

### Mbed TLS cipher suites and version queries (4.4.0)

Select individual TLS suites with the `CONFIG_MBEDTLS_CIPHERSUITE_*` options, such as `CONFIG_MBEDTLS_CIPHERSUITE_TLS1_3_AES_128_GCM_SHA256`, and enable `CONFIG_MBEDTLS_VERSION_C=y` to query the library version with `mbedtls_version_get_number()`.

### Mbed TLS configuration files (4.4.0)

Set `CONFIG_MBEDTLS_CONFIG_FILE` in place of the deprecated `CONFIG_MBEDTLS_USER_CONFIG_ENABLE` and `CONFIG_MBEDTLS_CFG_FILE`, and use `CONFIG_MBEDTLS_CUSTOM` in place of `CONFIG_MBEDTLS_LIBRARY`. Use `CONFIG_TF_PSA_CRYPTO_USER_CONFIG_FILE` to supply a separate crypto configuration.

### Mbed TLS entropy and legacy options (migration-4.0)

Replace `CONFIG_MBEDTLS_ENTROPY_ENABLED` with `CONFIG_MBEDTLS_ENTROPY_C` and `CONFIG_MBEDTLS_ZEPHYR_ENTROPY` with `CONFIG_MBEDTLS_ENTROPY_POLL_ZEPHYR`. Remove the obsolete `CONFIG_MBEDTLS_TLS_VERSION_1_0` and `CONFIG_MBEDTLS_TLS_VERSION_1_1` options along with `CONFIG_MBEDTLS_SSL_EXPORT_KEYS`, since key export is now enabled unconditionally.

### Mbed TLS feature options (4.4.0)

Replace `CONFIG_MBEDTLS_PEM_CERTIFICATE_FORMAT` with `CONFIG_MBEDTLS_PEM_PARSE_C`, `CONFIG_MBEDTLS_PEM_WRITE_C`, and `CONFIG_MBEDTLS_BASE64_C` as required. Rename `CONFIG_MBEDTLS_ENTROPY_POLL_ZEPHYR` to `CONFIG_MBEDTLS_PSA_DRIVER_GET_ENTROPY`, `CONFIG_MBEDTLS_SERVER_NAME_INDICATION` to `CONFIG_MBEDTLS_SSL_SERVER_NAME_INDICATION`, and `CONFIG_MBEDTLS_TEST` to `CONFIG_MBEDTLS_DEBUG_C`.

### Mbed TLS Kconfig names (migration-4.3)

Update configuration fragments to use the renamed Mbed TLS options.

- `CONFIG_MBEDTLS_MD` → `CONFIG_MBEDTLS_MD_C`
- `CONFIG_MBEDTLS_LMS` → `CONFIG_MBEDTLS_LMS_C`
- `CONFIG_MBEDTLS_TLS_VERSION_1_2` → `CONFIG_MBEDTLS_SSL_PROTO_TLS1_2`
- `CONFIG_MBEDTLS_DTLS` → `CONFIG_MBEDTLS_SSL_PROTO_DTLS`
- `CONFIG_MBEDTLS_TLS_VERSION_1_3` → `CONFIG_MBEDTLS_SSL_PROTO_TLS1_3`
- `CONFIG_MBEDTLS_TLS_SESSION_TICKETS` → `CONFIG_MBEDTLS_SSL_SESSION_TICKETS`
- `CONFIG_MBEDTLS_CTR_DRBG_ENABLED` → `CONFIG_MBEDTLS_CTR_DRBG_C`
- `CONFIG_MBEDTLS_HMAC_DRBG_ENABLED` → `CONFIG_MBEDTLS_HMAC_DRBG_C`

### Mbed TLS on Zephyr 4.3.2 (2026-10-zephyrproject-rtos-zephyr-release-notes)

The 4.3.2 maintenance release updates Mbed TLS to 3.6.7.

### PSA Crypto provider selection (4.3.0)

Set `CONFIG_PSA_CRYPTO=y` to select `CONFIG_PSA_CRYPTO_PROVIDER_TFM` when `CONFIG_BUILD_WITH_TFM=y`, or `CONFIG_PSA_CRYPTO_PROVIDER_MBEDTLS` otherwise. Select `CONFIG_PSA_CRYPTO_PROVIDER_CUSTOM` for an application-supplied provider or use `CONFIG_MBEDTLS_PSA_CRYPTO_BUILTIN_KEYS` for built-in keys with Mbed TLS.

### PSA external randomness for tests (4.0.0-update-2)

Test builds can allow `psa_get_random()` to use a non-cryptographic source when using the external RNG backend.

```kconfig
CONFIG_MBEDTLS_PSA_CRYPTO_EXTERNAL_RNG=y
CONFIG_MBEDTLS_PSA_CRYPTO_EXTERNAL_RNG_ALLOW_NON_CSPRNG=y
```

### PSA key slots and persistent key IDs

**4.1.0 — PSA key slots and persistent key IDs.**

Configure static PSA key slots and their count with `CONFIG_MBEDTLS_PSA_STATIC_KEY_SLOTS` and `CONFIG_MBEDTLS_PSA_KEY_SLOT_COUNT`. Include `<zephyr/psa/key_ids.h>` and construct persistent key IDs from the range assigned to your application or subsystem.

**migration-4.1 — Mbed TLS PSA defaults.**

When `CONFIG_CSPRNG_ENABLED=y`, PSA Crypto defaults to `CONFIG_MBEDTLS_PSA_CRYPTO_EXTERNAL_RNG` in place of `CONFIG_MBEDTLS_PSA_CRYPTO_LEGACY_RNG`. The default key-slot count has dropped from 32 to 16. Set `CONFIG_MBEDTLS_PSA_KEY_SLOT_COUNT=32` if an application needs the previous capacity.

### PSA SHAKE algorithms (4.4.0-update-2)

Select `CONFIG_PSA_WANT_ALG_SHAKE128` or `CONFIG_PSA_WANT_ALG_SHAKE256` to request the corresponding SHAKE algorithm from PSA Crypto.

### TinyCrypt migration

**4.1.0 — TinyCrypt deprecation.**

TinyCrypt is deprecated. Use PSA Crypto for new code and when migrating TinyCrypt users.

**4.2.0-update-2 — TinyCrypt Kconfig removal.**

Remove `CONFIG_CRYPTO_TINYCRYPT_SHIM` and `CONFIG_BT_MESH_USES_TINYCRYPT` from Kconfig fragments. Both symbols have been removed.

**4.3.0 — Crypto removals and deprecations.**

TinyCrypt has been removed, and `CONFIG_JWT_SIGN_RSA_LEGACY` is deprecated in favor of `CONFIG_JWT_SIGN_RSA_PSA`. Update `hash_pkt` implementations to accept a const input buffer.

### TLS certificate parsing and key export (4.4.0-update-2)

Use `CONFIG_MBEDTLS_SSL_KEYING_MATERIAL_EXPORT` to expose TLS keying material export. Certificate builds can select `CONFIG_MBEDTLS_PK_PARSE_C`, `CONFIG_MBEDTLS_X509_CRT_PARSE_C`, `CONFIG_MBEDTLS_X509_USE_C`, and `CONFIG_MBEDTLS_X509_RSASSA_PSS_SUPPORT` for the parsing and signature features they need.

### Zephyr 4.3.2 security update (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr 4.3.2 is the maintenance upgrade for 4.3.1. It includes security fixes in kernel userspace, networking and DTLS, Bluetooth, filesystems, and OTA clients. [4.3.2 release notes and CVE list](https://github.com/zephyrproject-rtos/zephyr/releases/tag/v4.3.2) · [Security advisories](https://docs.zephyrproject.org/latest/security/vulnerabilities.html)

## Filesystems and disks

### EXT2 configuration and I/O

**migration-4.1 — EXT2 file limit.**

Replace `CONFIG_MAX_FILES` with `CONFIG_EXT2_MAX_FILES` for EXT2.

**4.3.0-update-2 — EXT2 entries in Devicetree.**

Use `compatible = "zephyr,fstab,ext2";` to declare an EXT2 filesystem entry in Devicetree. The `ext2_fstab` sample demonstrates the binding. [Sample](https://docs.zephyrproject.org/latest/samples/subsys/fs/ext2_fstab/README.html#ext2-fstab)

**4.4.2 — ext2 mount validation.**

4.4.2 validates ext2 superblock geometry at mount, including block size, per-group counts, and whether the block bitmap fits in a filesystem block. Upgrade devices that mount externally supplied ext2 images (CVE-2026-7007 for the per-group count fix).

**2026-10-zephyrproject-rtos-zephyr-release-notes — ext2 partial I/O.**

The 4.3.2 ext2 implementation preserves the partial I/O result if a block error occurs after some of the operation has completed.

### FatFs entries and automount

**4.2.0-update-2 — FatFs entries in Devicetree.**

Describe FatFs filesystem entries with the `zephyr,fstab,fatfs` compatible. The overlay in `samples/subsys/fs/fatfs_fstab` demonstrates the binding.

**migration-4.4 — FatFs automount.**

An enabled `zephyr,fstab,fatfs` node with `automount` now enables `CONFIG_FS_FATFS_FSTAB_AUTOMOUNT` by default. Set it to `n` if the application mounts those volumes itself.

### Filesystem library and FAT configuration (4.0.0)

`CONFIG_FILE_SYSTEM_LIB_LINK=y` lets applications link filesystem libraries and call them directly with the filesystem subsystem disabled. For FAT, use `CONFIG_FS_FATFS_LBA64` for 64-bit LBA and GPT, `CONFIG_FS_FATFS_MULTI_PARTITION` for GPT or MBR partitioning, `CONFIG_FS_FATFS_HAS_RTC` for RTC timestamps, and `CONFIG_FS_FATFS_EXTRA_NATIVE_API` for additional native functions.

### Filesystem mount data reuse (2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, `fs_mount()` detects reuse of an already mounted `fs_data` pointer even when the mount-point paths have different lengths. Give simultaneous mounts separate filesystem data.

### Filesystem shell listing sizes (4.3.0-update-2)

Use `CONFIG_FILE_SYSTEM_SHELL_LS_SIZE` to control file-size output in the filesystem shell's `ls` command.

### LittleFS block cycles (4.0.0-update-2)

LittleFS instances now honor the block-cycle setting from Devicetree.

### Virtio filesystem (4.3.0-update-2)

Use the filesystem API to access a virtiofs share. The `virtiofs` sample demonstrates that setup. [Sample](https://docs.zephyrproject.org/latest/samples/subsys/fs/virtiofs/README.html#virtiofs)

## Flash, partitions, disks, and memory cells

### Copying across flash devices (4.0.0-update-2)

Use `flash_copy()` to copy data between devices that implement the Flash API. Flash simulator offsets are now relative to the simulated device's base address.

### Flash Map integrity backend migration

**migration-4.3 — Flash Map integrity checks.**

Replace the deprecated `CONFIG_FLASH_AREA_CHECK_INTEGRITY_MBEDTLS` setting with the default `CONFIG_FLASH_AREA_CHECK_INTEGRITY_PSA` choice.

**migration-4.4 — Flash integrity backend options.**

Remove `CONFIG_FLASH_AREA_CHECK_INTEGRITY_MBEDTLS` and `CONFIG_FLASH_AREA_CHECK_INTEGRITY_PSA` from project configuration. The backend choice has been removed.

### Flash map partition macros (migration-4.4)

For the deprecated flash map macros in `<zephyr/storage/flash_map.h>`, drop `FIXED_` from `FIXED_PARTITION_EXISTS`, `FIXED_PARTITION_ID`, and the other deprecated `FIXED_PARTITION_*` names to use the replacements that also support mapped partitions.

### Flash shell device argument (migration-4.4)

Pass the flash device explicitly to both `flash erase` and `flash write`.

### Mapped code partition configuration (migration-4.4)

With a mapped `zephyr,code-partition`, remove `CONFIG_FLASH_LOAD_OFFSET` and `CONFIG_FLASH_LOAD_SIZE` and use nested mapped partitions with Devicetree `ranges` for subpartitions. Board targets that still use a fixed code partition set `CONFIG_FLASH_CODE_PARTITION_USING_FIXED_PARTITIONS`.

### Memory-mapped partitions (4.4.0)

Use the new `zephyr,mapped-partition` binding and its partition APIs for memory-mapped flash partitions. This is the successor to `fixed-partitions` for that layout.

### MSPI NOR command configuration (4.4.0)

The `jedec,mspi-nor` binding allows separate MSPI settings for read, write, and control commands.

### NAND as a disk (4.4.0)

Use the `zephyr,ftl-dhara` disk driver to expose NAND as a standard disk with wear leveling and bad-block management. Flash drivers can expose bad-block marking and queries through `FLASH_EX_OP_MARK_BAD_BLOCK` and `FLASH_EX_OP_IS_BAD_BLOCK`.

### Nonvolatile memory cells (4.3.0)

Enable `CONFIG_NVMEM=y` and, for EEPROM cells, `CONFIG_NVMEM_EEPROM=y`. Resolve a Devicetree cell by name with `NVMEM_CELL_GET_BY_NAME` or by index with `NVMEM_CELL_GET_BY_IDX`, check it with `nvmem_cell_is_ready()`, and access it with `nvmem_cell_read()` and `nvmem_cell_write()`.

### NXP FlexSPI NOR topology (migration-4.4)

Use an `nxp,imx-flexspi-nor` controller node named `flash-controller@0` with `ranges` and a `soc-nv-flash` child that owns `erase-block-size`, `write-block-size`, and the partitions. Point `zephyr,flash` to the child and `zephyr,flash-controller` to the controller.

### OTP and flash-backed NVMEM (4.4.0)

Enable `CONFIG_OTP=y` to read one-time-programmable memory with `otp_read()`, and enable `CONFIG_OTP_PROGRAM=y` for provisioning with `otp_program()`. OTP devices are also accessible through NVMEM, which adds flash-backed cells with `CONFIG_NVMEM_FLASH` and optional flash writes with `CONFIG_NVMEM_FLASH_WRITE`.

### OTP emulation (4.4.0-update-2-2)

Use the `zephyr,otp-emul` Devicetree compatible to exercise OTP reads and provisioning in tests without programming physical fuses. [Binding](https://docs.zephyrproject.org/4.4.0/build/dts/api/bindings/otp/zephyr%2Cotp-emul.html#std-dtcompatible-zephyr-otp-emul)

### RA high-performance flash (migration-4.2)

Replace `CONFIG_RA_FLASH_HP` with `CONFIG_SOC_FLASH_RENESAS_RA_HP` and `CONFIG_FLASH_RA_WRITE_PROTECT` with `CONFIG_FLASH_RENESAS_RA_HP_WRITE_PROTECT`, and remove `CONFIG_DUAL_BANK_MODE`. Replace `renesas,ra-nv-flash` with `renesas,ra-nv-code-flash` or `renesas,ra-nv-data-flash` as appropriate for the flash region.

### SDMMC and MMC disk names

**4.0.0-update-2 — SD card power at disk deinitialization.**

Deinitializing an SDMMC-backed disk now powers down the SD card. This changes the card's power state even when deinitialization is issued through the disk API.

**migration-4.0 — SDMMC and MMC disk names.**

Set `disk-name` on each disk's Devicetree node to name it in the disk subsystem. Use `disk-name = "SD";` for SDMMC and `disk-name = "SD2";` for MMC to keep those conventional names, or assign distinct names for multiple disks.

**migration-4.0 — NXP USDHC card detection.**

Set `detect-cd;` on the USDHC node to use the controller's internal card-detect signal. The driver assumes a card is present when no detection method is configured.

### SPI NAND Devicetree binding (4.4.0-update-2-2)

Use `jedec,spi-nand` for the raw SPI NAND flash device in Devicetree. [Binding](https://docs.zephyrproject.org/4.4.0/build/dts/api/bindings/mtd/jedec%2Cspi-nand.html#std-dtcompatible-jedec-spi-nand)

### SPI NOR power-down timing

**4.0.0 — SPI NOR power-down timing.**

Replace `CONFIG_SPI_NOR_IDLE_IN_DPD` with `CONFIG_SPI_NOR_ACTIVE_DWELL_MS` to set the delay before deep power-down. Use `CONFIG_SPI_NOR_INIT_PRIORITY` to configure the driver's initialization order.

**migration-4.0 — SPI NOR runtime power management.**

Enable runtime device power management on the SPI NOR device to use the deep-power-down delay configured by `CONFIG_SPI_NOR_ACTIVE_DWELL_MS`.

### STM32 QSPI sample shifting (migration-4.4)

Add `ssht-enable;` to `st,stm32-qspi` nodes with `dual-flash` to preserve sample shifting, which now defaults to disabled.

### Stream Flash bounds and erasure

**4.0.0-update-2 — Stream Flash erase bounds.**

`stream_flash_erase_page()` now validates the requested erase range. Supply a size within the intended partition to `stream_flash_init()`, since the size argument can still extend beyond the partition layout.

**4.1.0 — Stream Flash erasure.**

Replace the deprecated `stream_flash_erase_page()` with `flash_area_erase()` or `flash_erase()`. Erase directly only when Stream Flash erasure is disabled or before or after its use of the area, since erasing during managed writes can lose data.

**migration-4.1 — Stream Flash region size.**

Pass a nonzero region size to `stream_flash_init()`. A zero size now returns an error.

## MCUmgr management and transports

### MCUmgr Bluetooth access permissions (migration-4.0)

Replace `CONFIG_MCUMGR_TRANSPORT_BT_AUTHEN` with `CONFIG_MCUMGR_TRANSPORT_BT_PERM_RW_AUTHEN` for authenticated access, which is the default. Set `CONFIG_MCUMGR_TRANSPORT_BT_PERM_RW=y` to allow access without Bluetooth authentication.

### MCUmgr callback macro removal (migration-4.1)

Remove uses of the deprecated `MGMT_CB_ERROR_RET` macro from management callbacks.

### MCUmgr confirmed-image event data (4.1.0)

Handlers for `MGMT_EVT_OP_IMG_MGMT_DFU_CONFIRMED` can now access image details through the `img_mgmt_image_confirmed` event data.

### MCUmgr date and time responses (4.0.0-update-2)

`OS_MGMT_ID_DATETIME_STR` responses now zero-pad the milliseconds field. Account for the padding in clients and tests that compare the returned string.

### MCUmgr discovery, bootloader information, and transport (4.0.0)

SMP group 10 reports supported management groups, and the image-management slot-info command enumerates images and slots. `CONFIG_MCUMGR_GRP_OS_BOOTLOADER_INFO_HOOK=y` enables custom bootloader information responses through `os_mgmt_bootloader_info_data`, and `CONFIG_MCUMGR_TRANSPORT_LORAWAN=y` enables the LoRaWAN transport.

### MCUmgr DTLS and image confirmation (4.3.0)

Enable DTLS for the UDP transport with `CONFIG_MCUMGR_TRANSPORT_UDP_DTLS=y`. Use `CONFIG_MCUMGR_GRP_IMG_ALLOW_CONFIRM_NON_ACTIVE_SLOT` to allow confirming an image in a non-active slot.

### MCUmgr file hashing (migration-4.3)

`CONFIG_MCUMGR_GRP_FS_HASH_SHA256` now uses PSA Crypto for SHA-256 and automatically enables the Mbed TLS PSA implementation in builds without TF-M.

### MCUmgr firmware loader and reset boot mode (4.2.0)

Enable `CONFIG_MCUBOOT_BOOTLOADER_MODE_FIRMWARE_UPDATER` for firmware loader support in image management. Enable `CONFIG_MCUMGR_GRP_OS_RESET_BOOT_MODE` to let the OS management reset command carry an optional boot mode through retention.

### MCUmgr hardware platform response

**migration-4.3 — MCUmgr hardware platform response.**

The OS application info response now identifies the hardware by board target, including the SoC and board variant. Enable `CONFIG_MCUMGR_GRP_OS_INFO_HARDWARE_INFO_SHORT_HARDWARE_PLATFORM=y` to keep the previous board-and-revision response for existing clients.

**4.3.0-guide — MCUmgr short hardware platform response.**

The short board-and-revision form of the OS/Application Info hardware platform response is deprecated in 4.3.

### MCUmgr UART dependency (migration-4.4)

Set `CONFIG_UART_MCUMGR=y` explicitly when enabling `CONFIG_MCUMGR_TRANSPORT_UART`. The transport now depends on the UART option.

### Raw UART MCUmgr SMP (4.4.0)

Select the raw UART protocol and transport for MCUmgr SMP. Optionally enable `CONFIG_MCUMGR_TRANSPORT_RAW_UART_INPUT_TIMEOUT` and set `CONFIG_MCUMGR_TRANSPORT_RAW_UART_INPUT_TIMEOUT_TIME_MS` to bound the time allowed for input.

```kconfig
CONFIG_UART_MCUMGR_RAW_PROTOCOL=y
CONFIG_MCUMGR_TRANSPORT_RAW_UART=y
```

## OTA clients

### hawkBit authentication

**4.2.0 — hawkBit authentication.**

`CONFIG_HAWKBIT_DDI_NO_SECURITY` is deprecated. Configure authentication when connecting to hawkBit servers from 0.8.0 onward.

**migration-4.4 — Legacy hawkBit configuration.**

Remove `CONFIG_HAWKBIT_DDI_NO_SECURITY` from project configuration because the deprecated option is gone.

### hawkBit custom device IDs (migration-4.2)

With `CONFIG_HAWKBIT_CUSTOM_DEVICE_ID=y`, the callback provides the complete device ID. Add the `CONFIG_BOARD` prefix in your callback if existing server-side registrations depend on it.

### hawkBit scheduler API

**4.0.0 — hawkBit scheduler API.**

Call `hawkbit_autohandler(true)` for recurring execution or `hawkbit_autohandler(false)` for one run, using `<zephyr/mgmt/hawkbit/autohandler.h>`. The schedules run independently on the system workqueue and can be managed with `hawkbit_autohandler_wait()`, `hawkbit_autohandler_cancel()`, and `hawkbit_autohandler_set_delay()`.

**4.0.0 — hawkBit headers.**

Include `<zephyr/mgmt/hawkbit/hawkbit.h>` for the main API and `<zephyr/mgmt/hawkbit/config.h>` for configuration.

### hawkBit state machine dependencies (migration-4.1)

Enable `CONFIG_SMF=y` and `CONFIG_SMF_ANCESTOR_SUPPORT=y` when building with hawkBit.

### hawkBit tenant, events, and progress (4.1.0)

Use `CONFIG_HAWKBIT_TENANT` to configure the tenant. Enable event callbacks with `CONFIG_HAWKBIT_EVENT_CALLBACKS` and enable saving update progress with `CONFIG_HAWKBIT_SAVE_PROGRESS`.

### hawkBit update policy (4.3.0)

Use `CONFIG_HAWKBIT_REBOOT_NONE` to suppress the update reboot and `CONFIG_HAWKBIT_CONFIRM_IMG_ON_INIT` to confirm the image during initialization. `CONFIG_HAWKBIT_ERASE_SECOND_SLOT_ON_CONFIRM` controls whether to erase the secondary slot on confirmation.

### UpdateHub crypto selection (migration-4.3)

UpdateHub now uses PSA Crypto exclusively. `CONFIG_UPDATEHUB` enables the Mbed TLS PSA implementation automatically in builds without TF-M.

## Secure Storage

### Secure Storage backend and UID compatibility

**4.0.0 — Secure storage on all board targets.**

The secure storage subsystem makes the PSA Secure Storage API and persistent PSA Crypto keys available on all board targets. Use it for device-specific protection of data at rest.

**migration-4.1 — Secure Storage backend dependencies.**

Enable the selected store backend's dependencies explicitly. For `CONFIG_SECURE_STORAGE_ITS_STORE_IMPLEMENTATION_SETTINGS`, enable `CONFIG_SETTINGS` and the storage dependencies of the chosen settings backend, such as `CONFIG_NVS` for the NVS settings backend.

**4.3.0 — Secure storage and TF-M settings.**

Secure Storage has graduated from experimental status. Select `CONFIG_SETTINGS_TFM_ITS=y` to use TF-M Internal Trusted Storage as the Settings backend.

**migration-4.3 — Secure Storage UID compatibility.**

The default `psa_storage_uid_t` width changed from 64 to 30 bits, causing authentication of previously stored entries to fail with the new default. Set `CONFIG_SECURE_STORAGE_64_BIT_UID=y` when upgrading an installation that needs to keep its existing entries.

## Settings and key-value storage

### NVS and ZMS includes (migration-4.4)

Move NVS and ZMS includes from `zephyr/fs/` to `zephyr/kvss/`. Their Kconfig symbols are now listed under Key-Value Storage Systems.

### Settings commit ordering (4.0.0)

Set commit priorities through `SETTINGS_STATIC_HANDLER_DEFINE_WITH_CPRIO()` for static handlers and `settings_register_with_cprio()` for dynamically registered handlers.

### Settings subtree persistence (4.4.0)

Enable `CONFIG_SETTINGS_SAVE_SINGLE_SUBTREE_WITHOUT_MODIFICATION` to save a single Settings subtree without modification. Configure the value size with `CONFIG_SETTINGS_SAVE_SINGLE_SUBTREE_WITHOUT_MODIFICATION_VALUE_SIZE`.

### Settings TF-M backend name (migration-4.4)

Rename `CONFIG_SETTINGS_TFM_ITS` to `CONFIG_SETTINGS_TFM_PSA`.

### ZMS key-value storage (4.0.0)

Zephyr Memory Storage supports both NOR flash and nonvolatile media such as MRAM and RRAM that can be written without a separate erase operation.
