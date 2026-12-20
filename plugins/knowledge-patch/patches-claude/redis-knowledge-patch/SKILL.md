---
name: redis-knowledge-patch
description: Use when working with Redis Open Source 8.x release changes, including upgrades, security, access control, data structures, clustering, Search, JSON, and time series.
---

# Redis Open Source

## References

- [Security, Upgrades, and Access Control](references/security-and-upgrades.md)
- [Data Structures and Commands](references/data-structures-and-commands.md)
- [Operations, Cluster, and Modules](references/operations-cluster-and-modules.md)
- [Search, JSON, and Time Series](references/search-json-and-timeseries.md)

## Breaking changes and security updates

- [ACL categories for integrated commands](references/security-and-upgrades.md#acl-categories-for-integrated-commands)
- [Key permissions for Search and time series](references/security-and-upgrades.md#key-permissions-for-search-and-time-series)
- [Empty Search field names](references/search-json-and-timeseries.md#empty-search-field-names)
- [Security updates](references/security-and-upgrades.md#security-updates)

## Common workflows

- [Start Redis with all components and check upgrade paths](references/security-and-upgrades.md#full-component-startup-and-upgrade-paths)
- [Produce stream entries and trim streams](references/data-structures-and-commands.md#stream-production-and-retention)
- [Read, claim, and release stream entries](references/data-structures-and-commands.md#stream-consumption)
- [Run and profile hybrid queries](references/search-json-and-timeseries.md#hybrid-search)
- [Query time-series data](references/search-json-and-timeseries.md#time-series)
- [Migrate cluster slots and view slot metrics](references/operations-cluster-and-modules.md#slot-migration-and-metrics)
- [Back up and restore using multi-part AOF](references/operations-cluster-and-modules.md#multi-part-aof-backup-and-restore)
