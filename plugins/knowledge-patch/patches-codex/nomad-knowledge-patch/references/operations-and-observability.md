# Operations and Observability

## Agent configuration and platforms

### Server startup timeout

Starting in 1.10.1, `server.start_timeout` gives server startup checks such as keyring decryption 30 seconds by default. If startup exceeds that duration, the server exits and logs errors to the console.

```hcl
server {
  start_timeout = "30s"
}
```

(Source batch: `1.10-upgrade`.)

### Agent configuration reload failures

Starting in 1.10.1, an agent exits if it encounters an error while reloading its configuration. Monitor the agent process when rolling out configuration changes through reloads.

In 2.0.3, send `PUT /v1/agent/reload` to trigger an agent configuration reload.

(Source batch: `1.10.0-update-2`; `2.0.0`.)

### RPC session settings

Nomad exposes configuration for the Yamux sessions used by RPC connections.

(Source batch: `1.10.0`.)

### Server RPC dial timeout

Enterprise 1.10.11 makes the server's outbound RPC connection dial timeout configurable.

In 2.0.1, set `rpc.dial_timeout` in the agent configuration to limit how long the agent waits to establish a new outbound RPC connection to a peer.

```hcl
rpc {
  dial_timeout = "10s"
}
```

(Source batch: `1.10.0-update-2`; `2.0.0`.)

### Reloadable client fingerprints

In 1.11.2, CPU, memory, network, CNI plugin, and cloud fingerprints can be reloaded without restarting the client. Configure cloud fingerprint retries in `client.fingerprint` for `env_aws`, `env_azure`, `env_digitalocean`, and `env_gcp`.

(Source batch: `1.11.0`.)

### Windows agent service and event logging

Nomad 1.10.5 adds CLI support for installing and uninstalling the agent as a Windows service. The agent can also log to the Windows Event Log.

(Source batch: `1.10.0-update-2`.)

### Timezone data in the Nomad image

The Nomad Docker image includes `tzdata` for code that uses named time zones inside the agent container.

(Source batch: `1.11.0`.)

### Linux ppc64le support

Nomad Enterprise 2.0.0 supports Linux on `ppc64le`.

(Source batch: `2.0.0`.)

### Static build targets

The `dev-static` and `static-release` build targets disable CGO and produce statically linked binaries in 1.11.2 and Enterprise 1.10.8.

(Source batch: `changelog`.)

## CLI navigation and output

### CLI links to the web UI

Common CLI commands show a web UI URL by default. Pass `-ui` to open it in your browser, set `ui.show_cli_hints = false` in the server configuration to hide the hints, or set `NOMAD_CLI_SHOW_HINTS=0` or `false` on the CLI side.

(Source batch: `1.10.0`.)

### Task-group selection for allocation commands

When selecting an allocation by job with `nomad alloc exec`, `nomad alloc logs`, or `nomad alloc fs`, use `-group` to target a specific task group.

```sh
nomad alloc logs -job -group=web example
```

(Source batch: `1.10.0`.)

### Interactive exec flag shorthand

Starting in 2.0.1, `nomad exec` expands `-it` to `-i -t`.

```sh
nomad exec -it "$alloc_id" /bin/sh
```

(Source batch: `changelog`.)

### Job ID prefix matches

In 1.11.3, job commands can truncate the displayed matches when a job ID prefix matches many jobs.

(Source batch: `changelog`.)

### Autopilot configuration output

In 2.0.4, `nomad operator autopilot get-config` accepts `-json` for JSON output and `-t` for templated output.

(Source batch: `2.0.0`.)

## Allocation and agent diagnostics

### Evaluation and allocation diagnostics

`nomad eval status` shows related evaluations, successful placements, failed placements, preemptions, and plan annotations. The annotations describe the intended plan before node feasibility checks, and Go callers can read `RelatedEvals` from `Evaluations.Info`. Use `nomad alloc status -verbose <alloc-id>` for the placement's node scores and counts of evaluated and rejected nodes.

(Source batch: `1.11.0`.)

### Historical agent logs

In 1.10.4, `nomad monitor export` retrieves journald or log-file contents for a particular agent. `nomad operator debug` can capture historical logs with `-log-lookback` and `-log-file-export`.

(Source batch: `1.10.0-update-2`.)

### Debug bundle redaction

Starting in Enterprise 1.11.7, debug bundles redact token and certificate key CLI flags and environment variables.

(Source batch: `1.11.0`.)

## Telemetry and metrics

### Client allocation metrics require opt-in

Starting in 1.10.2, clients collect and publish allocation metrics only when `telemetry.publish_allocation_metrics` is explicitly enabled. Set it on each client whose allocation metrics you monitor.

```hcl
telemetry {
  publish_allocation_metrics = true
}
```

(Source batch: `1.10-upgrade`.)

### Eval broker metric labels

Starting in 1.11.0, `nomad.nomad.broker.wait_time`, `nomad.nomad.broker.process_time`, `nomad.nomad.broker.response_time`, and `nomad.nomad.broker.eval_waiting` use the parent job ID in the `job` label for dispatch and periodic jobs. `nomad.nomad.broker.eval_waiting` drops the `eval_id` label.

(Source batch: `1.11-upgrade`.)

### Blocked evaluation metrics by node pool

Starting in 1.10.4, blocked evaluation metrics carry the `node_pool` label.

(Source batch: `changelog`.)

### Eval broker pending metric

In 1.5.0, switch dashboards from `nomad.nomad.broker.total_blocked` to `nomad.nomad.broker.total_pending` for the leader's pending broker evaluations.

(Source batch: `upgrade-guide`.)

### Agent telemetry

Use `nomad.agent.tls.cert.expiration_seconds` and `nomad.agent.tls.ca.expiration_seconds` to monitor certificate and CA expiry starting in 1.11.3. Enterprise 1.11.4 and Community Edition 2.0.0 publish `nomad.agent.http.connections` for agent HTTP connections. In 2.0.0, the agent can report `nomad.agent.tls.cert.expiration_seconds` when the configured PEM file contains both the certificate and its private key.

(Source batch: `1.11.0`; `2.0.0-update-2`.)

### Prometheus metric expiration during idle periods

The Prometheus sink periodically clears expired metrics even when no collection occurs.

(Source batch: `2.0.4`.)

### CPU graphs for reserved cores

In 2.1.0, the web UI's CPU utilization graphs report usage for allocations and tasks that reserve CPU with `resources.cores`.

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)

## Events and logging

### Go event stream errors

Starting in 1.11.2, `EventStream.Stream` exits on the first error. Open a new stream if the caller needs to resume watching events after an error.

(Source batch: `1.11.0`.)

### Job and variable events

In 1.11.3, `JobDeregistered` events carry a `Deleted` flag to distinguish stopped jobs from deleted jobs. Enterprise 1.11.4 and Community Edition 2.0.0 provide the `Variable` event stream topic for variable changes.

(Source batch: `1.11.0`; `2.0.0-update-2`.)

### Read-only allocation logs directory

From Enterprise 1.10.11, Enterprise 1.11.5, and Community Edition 2.0.1, Nomad mounts the allocation logs directory read-only inside tasks whose drivers support filesystem isolation. Applications can write to stdout and stderr for Nomad to capture.

(Source batch: `1.10.0-update-2`; `changelog`.)

### Allocation log configuration

From 1.5.5, use `logs.disabled = true` to opt out of allocation logging. The short-lived `logs.enabled` field is ignored from 1.5.5 and removed in 1.6.0.

(Source batch: `upgrade-guide`.)

### Scheduler debug logs

Scheduler debug logs use single-line structured records. Update log collectors that expect multiline scheduler entries.

(Source batch: `1.11.0`.)

## HTTP and Go API compatibility

### Missing-node allocation responses

From Enterprise 1.10.15 and Community Edition 2.0.5, client allocation endpoints return HTTP 404 when the allocation's node cannot be found. Treat this response as a missing node when handling allocation requests.

(Source batch: `1.10.0-update-2`; `changelog`.)

### Jobs with a shared modification index

The web UI's jobs page and `/v1/jobs/statuses` now include jobs that share a `ModifyIndex`, such as jobs rescheduled in the same Raft transaction after a node failure.

(Source batch: `2.0.4`.)

### HTTP/2 for the web UI

Nomad 2.0.6 enables HTTP/2 for the web UI and fixes requests that could stall when the connection limit was reached.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Empty job statuses requests over HTTP/2

In 2.0.7, the job statuses API at `/v1/jobs/statuses` accepts an empty request body over HTTP/2.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Node API resource fields

In 1.11.0, the Go API's `Node` struct and the Read Node HTTP response deprecate `Resources` and `Reserved`, which are always empty. Read `NodeResources` and `ReservedResources`, respectively.

(Source batch: `1.11-upgrade`.)

### Allocation resource fields in the Go API

Nomad 2.1.0 deprecates `Allocation.Resources` and `Allocation.TaskResources`. Read allocation resource data from `Allocation.AllocatedResources`.

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)

### Go API module minimum version

The Nomad API Go module shipped with 2.0.6 requires Go 1.26.0 or later.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

## Licensing and reporting

### Enterprise license utilization reporting

In Enterprise 1.10.6, automated license utilization reports include detailed product usage information.

In Enterprise 1.11.0, set `disable_product_usage_reporting = true` in the agent's `reporting` configuration to omit detailed product usage metrics. If automated reporting is disabled, use `nomad operator utilization` to generate the report manually.

(Source batch: `1.10-upgrade`; `1.11.0`.)

### Nonproduction and license configuration

Enterprise 1.11.4 adds `nonproduction` to server, license, and reporting configuration. It also recognizes PAO licenses and includes them in license reporting. Community Edition 2.0.0 also supports the `nonproduction` agent configuration option.

(Source batch: `1.11.0`; `2.0.0-update-2`.)

### Enterprise 2.0 licensing messages

Update scripts that match license output. Invalid license data now emits `invalid license data:`, license setup failures emit `failed to set nomad license:`, and missing reporting snapshots emit `no snapshots`. The inactive-license error is now `license is inactive, please update license`, while the expiry message `license expired, please update license` is emitted through the warning channel.

(Source batch: `upgrade-guide`.)
