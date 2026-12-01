# Jobs and Scheduling

## Job validation and HCL

### Reschedule blocks on system and sysbatch jobs

Nomad 1.11.0 rejects submissions of `system` and `sysbatch` jobs that contain a `reschedule` block. Remove these blocks from affected job specifications before submitting them.

(Source batch: `1.11-upgrade`.)

### Reserved task name

Enterprise 1.10.6 and Community Edition 1.11.0 reject jobs that name a task `alloc`. Rename affected tasks in the job specification before submitting it.

(Source batch: `1.10.0-update-2`; `1.11.0-update-2`.)

### Minimum reschedule delay

Starting in 2.0.6, the minimum allowed `reschedule.delay` is one second.

```hcl
reschedule {
  delay = "1s"
}
```

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Main task required in lifecycle task groups

Starting in 2.0.6, job validation rejects a task group that contains only lifecycle tasks. Include at least one main task in the group.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Negative core requests

Job validation and registration now reject negative values for a task's `resources.cores`.

(Source batch: `2.0.5`.)

### HCLv1 job submission removed

Nomad 1.9.0 removes `-hcl1` from `nomad job run`, `nomad job plan`, and `nomad job validate`. In HCLv2, express Docker labels with dotted keys as a list of maps inside the task's `config` block.

```hcl
labels = [
  {
    "com.datadoghq.ad.check_names" = "[\"openmetrics\"]"
  }
]
```

(Source batch: `upgrade-guide`.)

### Localized variable validation messages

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

(Source batch: `2.0.5`.)

### Optional object attributes in job variables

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

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)

### Editing complex job variables in the web UI

The web UI can edit complex HCL job variables supplied through the CLI's `-var` flag.

(Source batch: `2.0.4`.)

### Standalone jobspec2 Go module

Starting in 2.0.6, Go applications that parse Nomad job specifications can depend on `github.com/hashicorp/nomad/jobspec2` as a standalone module.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

## Job updates, deployments, and scaling

### Preserve resources during job updates

In Enterprise 1.10.6 and Community Edition 1.11.0, `nomad job run -preserve-resources example.nomad.hcl` keeps the job's existing task resource settings when applying an update.

(Source batch: `1.10.0-update-2`; `1.11.0-update-2`.)

### In-place affinity and spread updates

Changes limited to `affinity` or `spread` can now be applied in place without replacing allocations.

If an affinity or spread update in 1.10 or later needs to redistribute running allocations, include a change that triggers replacement, such as a change to a `meta` block.

(Source batch: `1.10.0`; `upgrade-guide`.)

### System job deployments

Use the job specification's `update` block to control rollouts for `type = "system"` jobs. Inspect system deployments with `nomad deployment` commands or in the web UI.

In 2.0.7, updating a `system` job can create a deployment even if its previous deployment failed.

(Source batch: `1.11.0`; `2026-09-hashicorp-nomad-release-notes`.)

### Deployment deadlines while paused

Starting in Enterprise 1.10.11, Nomad resets the deployment progress deadline after pausing a deployment. The deadline cannot fail a deployment while it is paused.

(Source batch: `1.10.0-update-2`.)

### Concurrent job updates with EnforceIndex

The Create Job, Update Job, and Scale Job APIs honor `EnforceIndex` for concurrent requests in 2.0.1, Enterprise 1.11.5, and Enterprise 1.10.11.

(Source batch: `changelog`.)

### Job resubmission with a different ACL token

In 2.0.7, Nomad treats a resubmission that only changes the ACL token as a no-op for job versioning and deployments.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Tagging the latest job version

In 2.0.1, the job version tagging API accepts a `latest` flag so callers can tag the latest version without supplying its version number.

(Source batch: `2.0.0`.)

### Job status while allocations wait to reschedule

A job stays in a nonterminal status while its allocations wait to reschedule, starting in 2.0.1 and Enterprise 1.11.5.

(Source batch: `changelog`.)

### Failed allocations during downscaling

In 2.0.4, Nomad stops failed allocations first when reducing a task group's count.

(Source batch: `2.0.0`.)

### Zero-count task groups

For `service` and `batch` jobs, setting a group's `count = 0` has the same scheduling effect as removing the group. Nomad stops every non-terminal allocation in that group.

(Source batch: `1.11.0`.)

### Scaling policies for stopped jobs

Starting in 1.10.2, stopping a job disables its scaling policies.

(Source batch: `changelog`.)

### Draining batch allocations on re-enabled nodes

When a node is re-enabled, its draining batch allocations still count toward the task group's desired allocation count.

(Source batch: `2.0.4`.)

## Placement and resource requests

### Per-client allocation limit

Set `node_max_allocs` in the `client` block to cap how many allocations Nomad places on that client. This setting is available in 1.10.2.

```hcl
client {
  node_max_allocs = 50
}
```

(Source batch: `1.10.0-update-2`.)

### Per-job allocation limit

Starting in 1.11.0, `server.job_max_count` caps the sum of a job's task group `count` values and defaults to `50000`. Nomad checks the limit when a job is submitted or scaled. Changing the setting leaves existing jobs in place.

```hcl
server {
  job_max_count = 60000
}
```

(Source batch: `1.11-upgrade`.)

### Scheduler count validation

`server.num_schedulers` must be between zero and the number of CPUs available on the server, inclusive.

(Source batch: `1.10.0`.)

### Scheduler node limit for affinity and spread

In 2.0.1, set `NodeLimitForFeasibilityChecks` through the Operator Scheduler API to control how many nodes the scheduler considers when a job uses `affinity` or `spread`.

(Source batch: `2.0.0`.)

### Plan apply pipelining

The `plan_apply_pipeline` setting lets the Nomad leader keep more Raft writes outstanding while evaluating plans.

(Source batch: `2.0.5`.)

### Device counts across models

A node can satisfy a device count with devices from different vendors or models when they match the request. Specify a vendor or model in the request when the workload needs a particular device type.

(Source batch: `1.11.0`.)

### Reserve-only task memory

With cluster memory oversubscription enabled, 1.11.2 supports reserving memory without a hard limit on Docker, `exec`, `raw_exec`, and Podman tasks. Set `memory_max = -1` in the task's `resources` block.

```hcl
resources {
  memory     = 256
  memory_max = -1
}
```

(Source batch: `1.11.0`.)

### CPU capacity detection

From 1.7, Nomad uses CPU base frequency when available and accounts for heterogeneous cores, so schedulable CPU bandwidth can change on upgrade. On EC2, install `dmidecode` before starting the client because it supplies the CPU data formerly built into Nomad.

(Source batch: `upgrade-guide`.)

### CPU core isolation

Starting in 1.7.0, tasks requesting `resources.cores` run only on the cores assigned to them. Recheck core requests for workloads that previously used spare shared cores.

(Source batch: `upgrade-guide`.)

### Namespace scope of distinct_hosts

Beginning with 1.7.0, same-named jobs in different namespaces may share a client even when using `distinct_hosts`. Assign jobs to separate node pools if they require separation across namespaces.

(Source batch: `upgrade-guide`.)

### Host ID node attribute

In 2.0.6, clients report `unique.host_id` when the host ID is available. Reference the attribute in a job constraint to select a specific host.

```hcl
constraint {
  attribute = "${attr.unique.host_id}"
  value     = "12345678-1234-1234-1234-123456789abc"
}
```

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Initially ineligible clients

In 2.0.3, set `client.default_ineligible` to start a client as ineligible for new placements.

```hcl
client {
  default_ineligible = true
}
```

(Source batch: `2.0.0`.)

### Datacenter patterns

In 1.5.0, jobs can use patterns such as `datacenters = ["dc*"]` and default to `["*"]` if omitted. Rename datacenters with literal asterisks in affected jobs and agent configs before upgrading, because agent datacenter names reject `*`.

(Source batch: `upgrade-guide`.)

## Batch queues, dispatch, and runtime

### Experimental batch job queues

Nomad 2.1.0 adds configurable batch job queues on node pools. FIFO places jobs in submission order, while Dynamic Priority can prioritize jobs by age and fairness based on requested resources, placed resources, or both.

Nomad 2.1.1 fixes batch queue constraint timeouts that could expire immediately in 2.1.0.

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)

### Batch allocation runtime limits

In 2.0.3, set `max_run_duration` on a `batch` or `sysbatch` task group to cap each allocation's runtime. The `nomad.client.allocs.max_run_duration.configured_seconds` and `nomad.client.allocs.max_run_duration.remaining_seconds` metrics report the configured and remaining durations.

```hcl
group "worker" {
  max_run_duration = "30m"
}
```

(Source batch: `2.0.0`.)

### Priority override for job dispatch

Starting in 1.10.1, use `-priority` to set the dispatched job's priority.

```sh
nomad job dispatch -priority=75 parent-job
```

In 2.0.1, `nomad job dispatch` can monitor the dispatched job and supports verbose monitoring output.

(Source batch: `changelog`; `2.0.0`.)

### Retention of completed batch allocations

From 1.5.0, `server.batch_eval_gc_threshold` lets Nomad collect batch-job evaluations and allocations even while the job remains registered. Raise the default of `24h` before upgrading if you need to inspect completed allocations for longer.

(Source batch: `upgrade-guide`.)

## Disconnected clients

### Disconnected client handling

Move deprecated task-group disconnect settings to a group-level `disconnect` block. Nomad now ignores the legacy fields.

Audit task groups for `max_client_disconnect`, `stop_after_client_disconnect`, and `prevent_reschedule_on_lost` before moving to 1.10. The group-level `disconnect` block became available in 1.8.0, so you can migrate the jobs before upgrading the servers.

(Source batch: `1.10.0`; `upgrade-guide`.)

### Disconnected allocation replacement

Starting in 1.11.2, allocations with `disconnect.lost_after > 0` and `replace = true` follow the job's `reschedule` policy when the disconnect timeout expires.

(Source batch: `1.11.0`.)

## Templates

### Removed Sprig template functions

Nomad 1.10.2 removes `sprig_date`, `sprig_dateInZone`, `sprig_dateModify`, `sprig_htmlDate`, `sprig_htmlDateInZone`, `sprig_randAlphaNum`, `sprig_randAlpha`, `sprig_randAscii`, `sprig_randNumeric`, `sprig_randBytes`, `sprig_uuidv4`, `sprig_env`, `sprig_expandenv`, and `sprig_getHostByName` from job templates. Update templates that call these functions before upgrading.

(Source batch: `1.10.0-update-2`.)

### Default template and environment deny lists

In 1.9.4, the default template `function_denylist` adds `executeTemplate`, and the default client environment deny list covers more variables. Review the client settings if jobs rely on that template function or on inheriting a newly filtered variable.

(Source batch: `upgrade-guide`.)

### One-shot template rendering

Starting in 1.10.2, set `once = true` in a task's `template` block to render it once and stop watching for updates.

```hcl
template {
  data        = "MODE=production"
  destination = "local/settings.env"
  once        = true
}
```

(Source batch: `1.10.0-update-2`.)

### Scripts on the initial template render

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

(Source batch: `2.0.0`; `changelog`.)

### Template monitoring after render errors

A template with `change_mode = "noop"` continues to be monitored after a fatal error that occurs after its initial render. This behavior applies in 2.0.3, Enterprise 1.11.7, and Enterprise 1.10.13.

(Source batch: `changelog`.)

## Service registration and networking

### Service interpolation during job updates

In-place updates re-evaluate interpolation for Nomad-native services. Task-level services, checks, and identities interpolate job values in the declaring task's context.

(Source batch: `1.10.0`.)

### SHA-256 service check IDs and rendezvous hashes

Enterprise 1.10.15 derives Nomad-native and Consul service check IDs using SHA-256. It also switches service rendezvous hashing to SHA-256, so lookups using the same key can select different service instances after an upgrade.

(Source batch: `1.10.0-update-2`.)

### Allocation IPv6 service registration

In 1.10.4, the `AllocIPv6` service address mode lets Consul register a service using the allocation's IPv6 address.

(Source batch: `1.10.0-update-2`.)

### Consul service registration kind

In 1.10.3, set `kind` in the job's `service` block to specify the Consul service registration kind.

(Source batch: `changelog`.)

### Consul Connect with CNI networking

Consul Connect accepts `cni/<name>` as the group network mode. Use the name of a configured CNI network.

```hcl
network {
  mode = "cni/mynet"
}
```

(Source batch: `1.11.0`.)

### Bridge and CNI networking on IPv6-only interfaces

In 1.11.0, clients can detect IPv6-only interfaces for tasks using bridge or CNI network mode.

(Source batch: `1.11.0-update-2`.)

### Task networking after a client restart

In 1.11.0, clients restore task network status after restarting. Restarted tasks receive the correct networking environment variables, hosts file, and `resolv.conf`.

(Source batch: `1.11.0-update-2`.)

### CNI plugin discovery

Starting in 1.11.2, the default `client.cni_path` includes `/usr/libexec/cni`. Nomad searches the remaining paths after a lookup fails in one directory.

(Source batch: `1.11.0`.)

### CNI requirement for networking recovery

The 1.9.5 fix for restoring allocation networking after a client host reboot requires CNI reference plugins 1.2.0 or later. Older plugins fall back to the prior recovery behavior.

(Source batch: `upgrade-guide`.)

### Bridge networking placement checks

Servers starting in 1.8.0 add CNI availability constraints when submitting jobs that use `bridge` networking. If upgrading from before 1.5.0, upgrade the clients too before submitting these jobs so eligible clients advertise their CNI plugins.

(Source batch: `upgrade-guide`.)

## Task shutdown

### Shutdown delays and warnings

In 1.10.0, Nomad skips the task group's `shutdown_delay` when all of its tasks are already deregistered.

In Enterprise 1.11.5, submitting a job with services and no `shutdown_delay` emits a warning.

Starting in 2.0.7, task restarts honor `shutdown_delay`.

(Source batch: `1.10.0`; `1.11.0`; `2026-09-hashicorp-nomad-release-notes`.)

## Job planning

### Structured job plan output

Pass `-json-output` to `nomad job plan` for JSON output or `-t` for templated output.

```sh
nomad job plan -json-output example.nomad.hcl
```

(Source batch: `2.0.5`.)

### HCL parsing in the plan-to-run command

When you pass `-hcl2-strict=false` to `nomad job plan` in 2.0.1, the suggested `nomad job run -check-index` command carries the same flag.

(Source batch: `changelog`.)

### Indexed fields in job plan diffs

In 2.0.6, job plan diffs order indexed fields numerically, so `args[2]` comes before `args[10]`.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)
