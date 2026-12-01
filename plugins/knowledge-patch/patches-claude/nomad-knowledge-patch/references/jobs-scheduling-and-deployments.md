# Jobs, Scheduling, and Deployments

## Job validation and specification syntax

### Reschedule blocks on system and sysbatch jobs (1.11-upgrade)

Nomad 1.11.0 rejects submissions of `system` and `sysbatch` jobs that contain a `reschedule` block. Remove these blocks from affected job specifications before submitting them.

### Reserved task name (1.10.0-update-2; 1.11.0-update-2)

Enterprise 1.10.6 and Community Edition 1.11.0 reject jobs that name a task `alloc`. Rename affected tasks in the job specification before submitting it.

### Minimum reschedule delay (2026-09-hashicorp-nomad-release-notes)

Starting in 2.0.6, the minimum allowed `reschedule.delay` is one second.

```hcl
reschedule {
  delay = "1s"
}
```

### Main task required in lifecycle task groups (2026-09-hashicorp-nomad-release-notes)

Starting in 2.0.6, job validation rejects a task group that contains only lifecycle tasks. Include at least one main task in the group.

### Negative core requests (2.0.5)

Job validation and registration now reject negative values for a task's `resources.cores`.

### HCLv1 job submission removed (upgrade-guide)

Nomad 1.9.0 removes `-hcl1` from `nomad job run`, `nomad job plan`, and `nomad job validate`. In HCLv2, express Docker labels with dotted keys as a list of maps inside the task's `config` block.

```hcl
labels = [
  {
    "com.datadoghq.ad.check_names" = "[\"openmetrics\"]"
  }
]
```

### Localized variable validation messages (2.0.5)

A job variable validation block's `error_message` can now use any language. The former full-English-sentence requirement has been removed.

```hcl
variable "deployment_region" {
  type = string

  validation {
    condition     = length(var.deployment_region) > 0
    error_message = "指定部署区域"
  }
}
```

### Optional object attributes in job variables (2026-10-hashicorp-nomad-release-notes)

In 2.1.0, jobspec2 accepts `optional()` for attributes in an input variable's object type. The variable value can omit those attributes.

```hcl
variable "settings" {
  type = object({
    name = string
    port = optional(number)
  })
  default = { name = "worker" }
}
```

### Datacenter patterns (upgrade-guide)

In 1.5.0, jobs can use patterns such as `datacenters = ["dc*"]` and default to `["*"]` if omitted. Rename datacenters with literal asterisks in affected jobs and agent configs before upgrading, because agent datacenter names reject `*`.

## Allocation limits, resources, and placement

### Per-client allocation limit (1.10.0-update-2)

Set `node_max_allocs` in the `client` block to cap how many allocations Nomad places on that client. This setting is available in 1.10.2.

```hcl
client {
  node_max_allocs = 50
}
```

### Per-job allocation limit (1.11-upgrade)

Starting in 1.11.0, `server.job_max_count` caps the sum of a job's task group `count` values and defaults to `50000`. Nomad checks the limit when a job is submitted or scaled. Changing the setting leaves existing jobs in place.

```hcl
server {
  job_max_count = 60000
}
```

### Initially ineligible clients (2.0.0)

In 2.0.3, set `client.default_ineligible` to start a client as ineligible for new placements.

```hcl
client {
  default_ineligible = true
}
```

### Host ID node attribute (2026-09-hashicorp-nomad-release-notes)

In 2.0.6, clients report `unique.host_id` when the host ID is available. Reference the attribute in a job constraint to select a specific host.

```hcl
constraint {
  attribute = "${attr.unique.host_id}"
  value     = "12345678-1234-1234-1234-123456789abc"
}
```

### Device counts across models (1.11.0)

A node can satisfy a device count with devices from different vendors or models when they match the request. Specify a vendor or model in the request when the workload needs a particular device type.

### Reserve-only task memory (1.11.0)

With cluster memory oversubscription enabled, 1.11.2 supports reserving memory without a hard limit on Docker, `exec`, `raw_exec`, and Podman tasks. Set `memory_max = -1` in the task's `resources` block.

```hcl
resources {
  memory     = 256
  memory_max = -1
}
```

### CPU core isolation (upgrade-guide)

Starting in 1.7.0, tasks requesting `resources.cores` run only on the cores assigned to them. Recheck core requests for workloads that previously used spare shared cores.

### Namespace scope of distinct_hosts (upgrade-guide)

Beginning with 1.7.0, same-named jobs in different namespaces may share a client even when using `distinct_hosts`. Assign jobs to separate node pools if they require separation across namespaces.

### Scheduler node limit for affinity and spread (2.0.0)

In 2.0.1, set `NodeLimitForFeasibilityChecks` through the Operator Scheduler API to control how many nodes the scheduler considers when a job uses `affinity` or `spread`.

### Plan apply pipelining (2.0.5)

The `plan_apply_pipeline` setting lets the Nomad leader keep more Raft writes outstanding while evaluating plans.

### Experimental batch job queues (2026-10-hashicorp-nomad-release-notes)

Nomad 2.1.0 adds configurable batch job queues on node pools. FIFO places jobs in submission order, while Dynamic Priority can prioritize jobs by age and fairness based on requested resources, placed resources, or both.

Nomad 2.1.1 fixes batch queue constraint timeouts that could expire immediately in 2.1.0.

## Deployments, updates, and allocation lifecycle

### In-place affinity and spread updates (1.10.0; upgrade-guide)

Changes limited to `affinity` or `spread` can now be applied in place without replacing allocations.

If an affinity or spread update in 1.10 or later needs to redistribute running allocations, include a change that triggers replacement, such as a change to a `meta` block.

### System job deployments (1.11.0)

Use the job specification's `update` block to control rollouts for `type = "system"` jobs. Inspect system deployments with `nomad deployment` commands or in the web UI.

### System job deployments after failure (2026-09-hashicorp-nomad-release-notes)

In 2.0.7, updating a `system` job can create a deployment even if its previous deployment failed.

### Deployment deadlines while paused (1.10.0-update-2)

Starting in Enterprise 1.10.11, Nomad resets the deployment progress deadline after pausing a deployment. The deadline cannot fail a deployment while it is paused.

### Zero-count task groups (1.11.0)

For `service` and `batch` jobs, setting a group's `count = 0` has the same scheduling effect as removing the group. Nomad stops every non-terminal allocation in that group.

### Failed allocations during downscaling (2.0.0)

In 2.0.4, Nomad stops failed allocations first when reducing a task group's count.

### Draining batch allocations on re-enabled nodes (2.0.4)

When a node is re-enabled, its draining batch allocations still count toward the task group's desired allocation count.

### Scaling policies for stopped jobs (changelog)

Starting in 1.10.2, stopping a job disables its scaling policies.

### Job status while allocations wait to reschedule (changelog)

A job stays in a nonterminal status while its allocations wait to reschedule, starting in 2.0.1 and Enterprise 1.11.5.

### Job resubmission with a different ACL token (2026-09-hashicorp-nomad-release-notes)

In 2.0.7, Nomad treats a resubmission that only changes the ACL token as a no-op for job versioning and deployments.

### Batch allocation runtime limits (2.0.0)

In 2.0.3, set `max_run_duration` on a `batch` or `sysbatch` task group to cap each allocation's runtime. The `nomad.client.allocs.max_run_duration.configured_seconds` and `nomad.client.allocs.max_run_duration.remaining_seconds` metrics report the configured and remaining durations.

```hcl
group "worker" {
  max_run_duration = "30m"
}
```

## Disconnected clients

### Disconnected client handling (1.10.0; upgrade-guide)

Audit task groups for `max_client_disconnect`, `stop_after_client_disconnect`, and `prevent_reschedule_on_lost` before moving to 1.10. Move these deprecated fields to a group-level `disconnect` block; Nomad 1.10 ignores the legacy fields. The `disconnect` block became available in 1.8.0, so you can migrate the jobs before upgrading the servers.

### Disconnected allocation replacement (1.11.0)

Starting in 1.11.2, allocations with `disconnect.lost_after > 0` and `replace = true` follow the job's `reschedule` policy when the disconnect timeout expires.

## Templates and task secrets

### Removed Sprig template functions (1.10.0-update-2)

Nomad 1.10.2 removes `sprig_date`, `sprig_dateInZone`, `sprig_dateModify`, `sprig_htmlDate`, `sprig_htmlDateInZone`, `sprig_randAlphaNum`, `sprig_randAlpha`, `sprig_randAscii`, `sprig_randNumeric`, `sprig_randBytes`, `sprig_uuidv4`, `sprig_env`, `sprig_expandenv`, and `sprig_getHostByName` from job templates. Update templates that call these functions before upgrading.

### Default template and environment deny lists (upgrade-guide)

In 1.9.4, the default template `function_denylist` adds `executeTemplate`, and the default client environment deny list covers more variables. Review the client settings if jobs rely on that template function or on inheriting a newly filtered variable.

### One-shot template rendering (1.10.0-update-2)

Starting in 1.10.2, set `once = true` in a task's `template` block to render it once and stop watching for updates.

```hcl
template {
  data        = "MODE=production"
  destination = "local/settings.env"
  once        = true
}
```

### Scripts on the initial template render (2.0.0; changelog)

In 2.0.4, set `run_on_first_render = true` inside a template's `change_script` block to run the script after the first render as well as on subsequent changes.

```hcl
template {
  data        = "MODE=production\n"
  destination = "local/settings.env"
  change_mode = "script"

  change_script {
    command             = "/usr/local/bin/apply-config"
    run_on_first_render = true
  }
}
```

In 2.0.5, the script enabled by `change_script.run_on_first_render` runs in the task's `poststart` lifecycle hook.

### Template monitoring after render errors (changelog)

A template with `change_mode = "noop"` continues to be monitored after a fatal error that occurs after its initial render. This behavior applies in 2.0.3, Enterprise 1.11.7, and Enterprise 1.10.13.

### Job specification secrets (1.11.0; 2.0.0-update-2)

A `secret` block fetches named values from Nomad, Vault, or a custom secret provider. Reference a fetched key as `${secret.<name>.<key>}` in the task specification, for example when a secret named `download` provides the artifact URL.

```hcl
artifact {
  source = "${secret.download.url}"
}
```

Starting in 1.11.1, the secret provider plugin receives the job ID and namespace in its environment. Enterprise 1.11.4 raises its execution timeout to 60 seconds.

Community Edition 2.0.0 also allows secrets plugins up to 60 seconds to execute.

### Secret refetch during prestart (2.0.5)

The client can now refetch task secrets during prestart.

### Task secret interpolation in services (2.0.5)

Task secret references such as `${secret.settings.value}` now resolve in service `tags` and in a service check's `header` and `args`.

### Vault template lease duration (2.0.0)

In 2.0.4, clients can override the default lease duration for Vault template reads from paths that return no lease.

## Services and shutdown behavior

### Service interpolation during job updates (1.10.0)

In-place updates re-evaluate interpolation for Nomad-native services. Task-level services, checks, and identities interpolate job values in the declaring task's context.

### Consul service registration kind (changelog)

In 1.10.3, set `kind` in the job's `service` block to specify the Consul service registration kind.

### Allocation IPv6 service registration (1.10.0-update-2)

In 1.10.4, the `AllocIPv6` service address mode lets Consul register a service using the allocation's IPv6 address.

### Consul Connect with CNI networking (1.11.0)

Consul Connect accepts `cni/<name>` as the group network mode. Use the name of a configured CNI network.

```hcl
network {
  mode = "cni/mynet"
}
```

### SHA-256 service check IDs and rendezvous hashes (1.10.0-update-2)

Enterprise 1.10.15 derives Nomad-native and Consul service check IDs using SHA-256. It also switches service rendezvous hashing to SHA-256, so lookups using the same key can select different service instances after an upgrade.

### Shutdown delay after deregistration (1.10.0)

Nomad skips the task group's `shutdown_delay` when all of its tasks are already deregistered.

### Service shutdown warning (1.11.0)

In Enterprise 1.11.5, submitting a job with services and no `shutdown_delay` emits a warning.

### Shutdown delay on task restart (2026-09-hashicorp-nomad-release-notes)

Starting in 2.0.7, task restarts honor `shutdown_delay`.

## Artifact downloads

### Artifact downloader environment (upgrade-guide)

In 1.5.0, the downloader starts with a fixed `PATH=/usr/local/bin:/usr/bin:/bin` and task-local `TMPDIR` on Linux and macOS. On Windows it inherits `PATH`, `HOMEPATH`, `HOMEDRIVE`, and `USERPROFILE` and sets task-local `TMP` and `TEMP`. Configure downloads via `artifact.options` and `artifact.headers`, or use the client artifact setting `set_environment_variables` to pass selected client environment variables through.

### Artifact filesystem isolation (upgrade-guide)

From 1.5.0, downloads run in a subprocess that uses Landlock on supported Linux systems, and 1.5.1 restores execution as root on Linux. For Git over SSH, put the required host keys in `/etc/ssh/ssh_known_hosts`. The client artifact setting `disable_filesystem_isolation` controls the filesystem sandbox.

### Artifact decompression limits (upgrade-guide)

From 1.5.0, each extracted artifact is limited to 100 GB and 4,096 files by default. Adjust `decompression_size_limit` and `decompression_file_count_limit` in the client artifact configuration when larger payloads are expected.

### Artifact checksums from remote files (2026-09-hashicorp-nomad-release-notes)

Starting in 2.0.6, job validation accepts `file:<url>` in an artifact's `checksum` option. Nomad fetches the expected checksum from that URL.

```hcl
artifact {
  source = "https://downloads.example.com/app.tar.gz"
  options {
    checksum = "file:https://downloads.example.com/app.tar.gz.sha256"
  }
}
```
