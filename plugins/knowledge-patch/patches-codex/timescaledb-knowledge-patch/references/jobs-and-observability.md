# Jobs and observability

## Job names, configuration, and worker memory

### Background job names

*(2.20.0)*

Background jobs accept custom names. Continuous aggregate jobs have more descriptive default names, and the jobs informational view includes the continuous aggregate name. [Custom job names](https://github.com/timescale/timescaledb/pull/7958)

### Job configuration JSON errors

*(2.21.0)*

Background-job configuration parsing now reports a JSON error code for invalid JSON. [Job configuration parsing](https://github.com/timescale/timescaledb/pull/8081)

### Background worker memory

*(2.25.0)*

Background worker jobs support a configurable `work_mem`. [Worker memory configuration](https://github.com/timescale/timescaledb/pull/9059)

### Merging background-job configuration

*(2.29.0)*

Pass a JSONB object as `config_merge` to `alter_job()` to update selected settings while preserving the other keys in the existing configuration. This example changes the retention window for an existing retention job. [Configuration merge](https://github.com/timescale/timescaledb/pull/10225)

```sql
SELECT alter_job(1000, config_merge => '{"drop_after": "90 days"}'::jsonb);
```

## Job history, status, and visibility

### Job history retention limits

*(2.23.0)*

Job history configuration accepts separate caps on the number of successful and failed runs retained for each job. [Job history limits](https://github.com/timescale/timescaledb/pull/8606)

### Job status before the first run

*(2.23.0)*

`timescaledb_information.job_stats` now shows status for jobs that have yet to run. [Job status](https://github.com/timescale/timescaledb/pull/8567)

### Failed-job visibility

*(2.27.1)*

The `job_errors` view now applies job ownership checks when showing failed jobs. [Job error visibility](https://github.com/timescale/timescaledb/pull/9799)

### Job history after an upgrade

*(2.28.1)*

2.28.1 corrects the `bgw_job_stat_history` definition to address a `job_history` view issue reported after upgrades to 2.28.0. [Job history fix](https://github.com/timescale/timescaledb/pull/10069)

## Background job catalog

### Background job catalog

*(2.25.0)*

Direct queries to the background job table can use its new location, `_timescaledb_catalog.bgw_job`. A compatibility alias is available. [Catalog move](https://github.com/timescale/timescaledb/pull/9017) · [Alias](https://github.com/timescale/timescaledb/pull/9177)

## Job cancellation, crash restart, and manual execution

### Graceful background-job cancellation

*(2.26.0)*

Deleting a running background job now uses graceful cancellation. The release removes the advisory locks previously used by background jobs. [Job cancellation](https://github.com/timescale/timescaledb/pull/9312)

### Job restart delay after a crash

*(2026-11-timescale-timescaledb-release-notes)*

In 2.32.1, reloading the scheduler's job list preserves the wait before a crashed job is restarted. [Restart delay fix](https://github.com/timescale/timescaledb/pull/10971) · [Follow-up fix](https://github.com/timescale/timescaledb/pull/11086)

### Commits inside manually run jobs

*(2026-11-timescale-timescaledb-release-notes)*

In 2.32.1, a job invoked with `CALL run_job(...)` can commit when PostgreSQL permits transaction control, such as in a top-level call. [Manual job commit fix](https://github.com/timescale/timescaledb/pull/11019)

## Job ownership and policy permissions

### Reorder policy removal

*(2.27.1)*

Reorder policy removal now protects policy information from unauthorized callers. [Policy removal](https://github.com/timescale/timescaledb/pull/9801)

### Ownership of user-defined jobs

*(2026-10-timescale-timescaledb-release-notes)*

Changing a hypertable's owner now preserves the owners of its user-defined jobs. [Job ownership](https://github.com/timescale/timescaledb/pull/10844)

### Job configuration check permissions

*(2026-11-timescale-timescaledb-release-notes)*

Starting in 2.32.0, changing a job's configuration check function requires job ownership. [Job ownership check](https://github.com/timescale/timescaledb/pull/10988)

## Scheduler and background-worker ownership

### Background worker ownership

*(2026-11-timescale-timescaledb-release-notes)*

Starting in 2.32.0, the scheduler runs as the database owner, who can start, stop, and restart background workers without superuser privileges. Database commands that stop or restart those workers check database ownership, and a PostgreSQL restart applies the loader changes. [Scheduler role](https://github.com/timescale/timescaledb/pull/10983) · [Worker control](https://github.com/timescale/timescaledb/pull/10953) · [Ownership checks](https://github.com/timescale/timescaledb/pull/10966)

## Telemetry role and SSL connections

### Telemetry execution and connections

*(2026-11-timescale-timescaledb-release-notes)*

Starting in 2.32.0, the telemetry job runs as the database owner. Telemetry SSL connections verify the server certificate. [Job role](https://github.com/timescale/timescaledb/pull/10960) · [Certificate verification](https://github.com/timescale/timescaledb/pull/10965)
