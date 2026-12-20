# Compatibility and security fixes

## Release and command status

### Revoked 8.0.8 release
Version boundary: Changed in 8.0.9

8.0.8 was revoked because its tag points outside the 8.0 release branch. Users should upgrade directly from 8.0.7 to 8.0.9.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Restored command recommendations
Version boundary: Changed in 9.0.0

Valkey reversed the deprecation of 25 commands and restored their recommended status.

Source: <https://valkey.io/blog/introducing-valkey-9>

## RESP compatibility

### RESP request terminators
Version boundary: Changed in 8.1.8

The RESP request parser checks for exact CRLF terminators.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### COMMAND INFO in RESP3
Version boundary: Changed in 8.1.9

In RESP3, `COMMAND INFO` returns an empty array in the subcommands field for commands with no subcommands. Earlier versions returned an empty set there.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

## Build and startup compatibility

### 32-bit ARM builds
Version boundary: Changed in 9.0.1

Valkey limits NEON use to AArch64, restoring builds on affected 32-bit ARM systems.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Startup on 32-bit systems with 64-bit time_t
Version boundary: Changed in 9.0.5

This release fixes startup on affected 32-bit systems with a 64-bit `time_t`, including Alpine 3.23.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### CMake minimum version
Version boundary: Changed in 9.2.0

Building with CMake requires CMake 3.24 or newer.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## 7.2 maintenance releases

### Security fix in 7.2.9
Version boundary: Changed in 7.2.9

This release fixes CVE-2025-21605 in the 7.2 line. The release notes recommend applying the update as soon as possible.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Security fixes in 7.2.10
Version boundary: Changed in 7.2.10

This release fixes CVE-2025-27151, CVE-2025-32023, and CVE-2025-48367 in the 7.2 line. The release notes recommend applying the update as soon as possible if you use `valkey-check-aof`.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Security fixes in 7.2.11
Version boundary: Changed in 7.2.11

This release fixes CVE-2025-49844, CVE-2025-46817, CVE-2025-46818, and CVE-2025-46819 in the 7.2 line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Security fixes in 7.2.12
Version boundary: Changed in 7.2.12

This release fixes CVE-2026-21863 and CVE-2025-67733 in the 7.2 line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Security fixes in 7.2.13
Version boundary: Changed in 7.2.13

This release fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631 in the 7.2 line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Security fixes in 7.2.14
Version boundary: Changed in 7.2.14

This release fixes CVE-2026-56684 and CVE-2026-63639 in the 7.2 line. The release notes also list a `RESTORE` fix under CVE-2026-25243.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### September fixes available on the 7.2 line
Version boundary: Changed in 7.2.15

The 7.2 line gains the earlier fixes for incomplete AOF transactions, AOF replay with a disabled default user, listpack and stream payload validation, module timers that stop themselves, cluster module message type `255`, and `GEORADIUS` destination ACL checks. In 7.2, `sanitize-dump-payload` and its ACL flags become no-ops with this release.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.15>

## 8.0 maintenance releases

### Security fix in 8.0.3
Version boundary: Changed in 8.0.3

This release fixes CVE-2025-21605 in the 8.0 line. The release notes recommend applying the update as soon as possible.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Security fixes in 8.0.4
Version boundary: Changed in 8.0.4

This release fixes CVE-2025-32023 and CVE-2025-48367 in the 8.0 line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Security fix in 8.0.5
Version boundary: Changed in 8.0.5

This release fixes CVE-2025-27151 in `valkey-check-aof`.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Security fixes in 8.0.6
Version boundary: Changed in 8.0.6

This release fixes CVE-2025-49844, CVE-2025-46817, CVE-2025-46818, and CVE-2025-46819 in the 8.0 line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Security fixes in 8.0.7
Version boundary: Changed in 8.0.7

This release fixes CVE-2026-21863 and CVE-2025-67733 in the 8.0 line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Security fixes in 8.0.9
Version boundary: Changed in 8.0.9

This release fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631 in the 8.0 line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Security fixes in 8.0.10
Version boundary: Changed in 8.0.10

This release fixes CVE-2026-56684 and CVE-2026-63639 in the 8.0 line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

## 8.1 maintenance releases

### Security fixes in 8.1.1
Version boundary: Changed in 8.1.1

This update fixes CVE-2025-21605. The release limits output buffers for unauthenticated clients.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Security fixes in 8.1.2
Version boundary: Changed in 8.1.2

This update fixes CVE-2025-27151. The release notes recommend applying this fix as soon as possible if you use `valkey-check-aof`.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Security fixes in 8.1.3
Version boundary: Changed in 8.1.3

This update fixes CVE-2025-32023 and CVE-2025-48367.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Security fixes in 8.1.4
Version boundary: Changed in 8.1.4

This update fixes CVE-2025-49844, CVE-2025-46817, CVE-2025-46818, and CVE-2025-46819.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Security fixes in 8.1.6
Version boundary: Changed in 8.1.6

This update fixes CVE-2026-21863 and CVE-2025-67733.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Security fixes in 8.1.7
Version boundary: Changed in 8.1.7

This update fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Security fixes in 8.1.9
Version boundary: Changed in 8.1.9

This update fixes CVE-2026-56684 and CVE-2026-63639.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

## 9.0 maintenance releases

### Security fixes in 9.0.3
Version boundary: Changed in 9.0.3

This release fixes CVE-2025-67733, CVE-2026-21863, and CVE-2026-27623 in the 9.0 line. The release notes recommend applying the update as soon as possible.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Security fixes in 9.0.4
Version boundary: Changed in 9.0.4

This release fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631 in the 9.0 line. The release notes recommend applying the update as soon as possible.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Security fixes in 9.0.5
Version boundary: Changed in 9.0.5

This release fixes CVE-2026-56684 and CVE-2026-63639 in the 9.0 line. The release notes recommend applying the update as soon as possible.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

## 9.1 releases

### Security fixes in 9.1.0
Version boundary: Changed in 9.1.0

The first stable 9.1 release includes fixes for CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.1.1/00-RELEASENOTES>

### Security fixes in 9.1.1
Version boundary: Changed in 9.1.1

This release fixes CVE-2026-56684 and CVE-2026-63639 in the 9.1 line. The release notes recommend applying the update as soon as possible.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.1.1/00-RELEASENOTES>

## Security updates across release lines

### Security updates for 9.0 and 9.1
Version boundary: Changed in 9.0.6 and 9.1.2

The release notes recommend applying these updates as soon as possible. Both fix GHSA-jcj7-v34w-v9vv, which only affects servers built with `USE_RDMA` and configured with an RDMA listener, and 9.1.2 also fixes GHSA-fq2f-crmw-q97r in Lua debugging.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Security updates for all five release lines
Version boundary: Changed in 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3

These releases fix GHSA-f4q9-j22m-xqq9 in cluster Pub/Sub. The release notes recommend applying the updates as soon as possible.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.15>, <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Client eviction security update
Version boundary: Changed in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0

The maintenance releases fix CVE-2026-130822 in client eviction with `maxmemory-clients` enabled and recommend applying the updates as soon as possible. The first stable 9.2 release also includes the fix.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.16>, <https://github.com/valkey-io/valkey/releases/tag/8.0.13>, <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
