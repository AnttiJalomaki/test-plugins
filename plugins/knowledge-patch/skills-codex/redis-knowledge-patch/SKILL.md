---
name: redis-knowledge-patch
description: "Redis Open Source"
---

## References

- [Security, Upgrades, and Access Control](references/security-and-upgrades.md)
- [Operations, Cluster, and Modules](references/operations-cluster-and-modules.md)
- [Data Structures and Commands](references/data-structures-and-commands.md)
- [Search, JSON, and Time Series](references/search-json-and-timeseries.md)

## Breaking changes and defaults

- [ACL categories for integrated commands](references/security-and-upgrades.md#acl-categories-for-integrated-commands)
- [Key permissions for Search and time series](references/security-and-upgrades.md#key-permissions-for-search-and-time-series)
- [Search timeout default](references/search-json-and-timeseries.md#search-timeout-default)
- [Empty Search field names](references/search-json-and-timeseries.md#empty-search-field-names)

## Security updates

- [Error reply security updates](references/security-and-upgrades.md#error-reply-security-updates)
- [RESTORE security updates](references/security-and-upgrades.md#restore-security-updates)
- [`RESTORE` security update](references/security-and-upgrades.md#restore-security-update)
- [Redis 8.8 security update](references/security-and-upgrades.md#redis-88-security-update)
- [Redis 8.10 security update](references/security-and-upgrades.md#redis-810-security-update)

## Common workflows

- [Full-component startup and upgrade paths](references/security-and-upgrades.md#full-component-startup-and-upgrade-paths)
- [Atomic cluster slot migration](references/operations-cluster-and-modules.md#atomic-cluster-slot-migration)
- [Multi-part AOF backup and restore](references/operations-cluster-and-modules.md#multi-part-aof-backup-and-restore)
- [Stream deletion and trimming](references/data-structures-and-commands.md#stream-deletion-and-trimming)
- [Hybrid search and score fusion](references/search-json-and-timeseries.md#hybrid-search-and-score-fusion)
- [Multiple time-series aggregators](references/search-json-and-timeseries.md#multiple-time-series-aggregators)
