# Compatibility and security fixes

## Release selection

### Revoked 8.0.8 release

Source: `8.0.3`.

The 8.0.8 tag was revoked because it pointed to a commit outside the 8.0 release branch. Upgrade from 8.0.7 directly to 8.0.9 or later for the intended security fixes.

### Restored command recommendations

Source: `9.0.0`.

Version 9.0 restores the usage recommendation for 25 previously deprecated commands as part of its API compatibility policy.

## RESP compatibility

Sources: `8.1.0`, `9.0.0`.

Version 8.1.8 strictly validates CRLF delimiters in RESP requests; clients generating
RESP frames must terminate fields with `\r\n`. Version 9.0.5 rejects malformed RESP
requests with invalid CRLF terminators.

For commands without subcommands, the RESP3 `COMMAND INFO` subcommands field is an
empty Array starting with 8.1.9 and in 9.0.5. Older 8.1 releases returned an empty Set.

## Security fix versions by release line

Sources: `7.2.9`, `8.0.3`, `8.1.0`, `9.0.0`, `9.1.0`.

For all fixes specified for a line in the following table, use 7.2.14 or later,
8.0.10 or later, 8.1.9 or later, 9.0.5 or later, or 9.1.1 or later on that line.
The table gives the first fix versions listed in these sources. A dash means no
fix version is specified here.

| Security issue | 7.2 line | 8.0 line | 8.1 line | 9.0 line | 9.1 line |
| --- | --- | --- | --- | --- | --- |
| CVE-2025-21605 | 7.2.9 | 8.0.3 | 8.1.1 | — | — |
| CVE-2025-27151 in `valkey-check-aof` | 7.2.10 | 8.0.5 | 8.1.2 | — | — |
| CVE-2025-32023, CVE-2025-48367 | 7.2.10 | 8.0.4 | 8.1.3 | — | — |
| CVE-2025-49844, CVE-2025-46817, CVE-2025-46818, CVE-2025-46819 | 7.2.11 | 8.0.6 | 8.1.4 | — | — |
| CVE-2026-21863, CVE-2025-67733 | 7.2.12 | 8.0.7 | 8.1.6 | 9.0.3 | — |
| CVE-2026-27623 | — | — | — | 9.0.3 | — |
| CVE-2026-23479, CVE-2026-25243, CVE-2026-23631 | 7.2.13 | 8.0.9 | 8.1.7 | 9.0.4 | 9.1.0 |
| CVE-2026-56684, CVE-2026-63639 | 7.2.14 | 8.0.10 | 8.1.9 | 9.0.5 | 9.1.1 |

Versions 7.2.9 and 8.1.1 limit unauthenticated clients' output buffers for
CVE-2025-21605.

## Security fixes with deployment conditions

### Security updates for 9.0 and 9.1

Source: `2026-09-valkey-io-valkey-release-notes`.

Upgrade to 9.0.6 or 9.1.2 on the corresponding release line for GHSA-jcj7-v34w-v9vv, which affects servers built with `USE_RDMA` and configured with an RDMA listener. Version 9.1.2 also fixes GHSA-fq2f-crmw-q97r in Lua scripting.

### Security updates for all five release lines

Source: `2026-10-valkey-io-valkey-release-notes`.

Upgrade to 7.2.15, 8.0.12, 8.1.11, 9.0.7, or 9.1.3 on the corresponding release line for the cluster Pub/Sub fix in GHSA-f4q9-j22m-xqq9.

### Client eviction security update

Source: `2026-11-valkey-io-valkey-release-notes`.

CVE-2026-130822 affects client eviction with `maxmemory-clients` enabled. The fix is in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0.

