# CLI, API, and Observability

## API compatibility and authorization responses

### Node API resource fields (1.11-upgrade)

In 1.11.0, the Go API's `Node` struct and the Read Node HTTP response deprecate `Resources` and `Reserved`, which are always empty. Read `NodeResources` and `ReservedResources`, respectively.

### Allocation resource fields in the Go API (2026-10-hashicorp-nomad-release-notes)

Nomad 2.1.0 deprecates `Allocation.Resources` and `Allocation.TaskResources`. Read allocation resource data from `Allocation.AllocatedResources`.

### Go API module minimum version (2026-09-hashicorp-nomad-release-notes)

The Nomad API Go module shipped with 2.0.6 requires Go 1.26.0 or later.

### Standalone jobspec2 Go module (2026-09-hashicorp-nomad-release-notes)

Starting in 2.0.6, Go applications that parse Nomad job specifications can depend on `github.com/hashicorp/nomad/jobspec2` as a standalone module.

### ACL self-token status codes (1.10-upgrade)

In 1.10.1, `/v1/acl/token/self` returns HTTP 200 with a body indicating that ACLs are disabled when ACLs are off, and HTTP 403 when ACLs are on and the request lacks a valid token. Both cases previously returned HTTP 404.

### Missing-node allocation responses (1.10.0-update-2; changelog)

From Enterprise 1.10.15 and Community Edition 2.0.5, client allocation endpoints return HTTP 404 when the allocation's node cannot be found. Treat this response as a missing node when handling allocation requests.

### Concurrent job updates with EnforceIndex (changelog)

The Create Job, Update Job, and Scale Job APIs honor `EnforceIndex` for concurrent requests in 2.0.1, Enterprise 1.11.5, and Enterprise 1.10.11.

### Jobs with a shared modification index (2.0.4)

The web UI's jobs page and `/v1/jobs/statuses` now include jobs that share a `ModifyIndex`, such as jobs rescheduled in the same Raft transaction after a node failure.

### Empty job statuses requests over HTTP/2 (2026-09-hashicorp-nomad-release-notes)

In 2.0.7, the job statuses API at `/v1/jobs/statuses` accepts an empty request body over HTTP/2.

### Blocking queries for automatically created node pools (2026-09-hashicorp-nomad-release-notes)

In 2.0.7, blocking node pool queries wake up when a node registers and automatically creates a pool.

## Job and allocation commands

### Structured job plan output (2.0.5)

Pass `-json-output` to `nomad job plan` for JSON output or `-t` for templated output.

```sh
nomad job plan -json-output example.nomad.hcl
```

### Indexed fields in job plan diffs (2026-09-hashicorp-nomad-release-notes)

In 2.0.6, job plan diffs order indexed fields numerically, so `args[2]` comes before `args[10]`.

### HCL parsing in the plan-to-run command (changelog)

When you pass `-hcl2-strict=false` to `nomad job plan` in 2.0.1, the suggested `nomad job run -check-index` command carries the same flag.

### Task-group selection for allocation commands (1.10.0)

When selecting an allocation by job with `nomad alloc exec`, `nomad alloc logs`, or `nomad alloc fs`, use `-group` to target a specific task group.

```sh
nomad alloc logs -job -group=web example
```

### Interactive exec flag shorthand (changelog)

Starting in 2.0.1, `nomad exec` expands `-it` to `-i -t`.

```sh
nomad exec -it "$alloc_id" /bin/sh
```

### Preserve resources during job updates (1.10.0-update-2; 1.11.0-update-2)

In Enterprise 1.10.6 and Community Edition 1.11.0, `nomad job run -preserve-resources example.nomad.hcl` keeps the job's existing task resource settings when applying an update.

### Tagging the latest job version (2.0.0)

In 2.0.1, the job version tagging API accepts a `latest` flag so callers can tag the latest version without supplying its version number.

### Job dispatch monitoring (2.0.0)

In 2.0.1, `nomad job dispatch` can monitor the dispatched job and supports verbose monitoring output.

### Priority override for job dispatch (changelog)

Starting in 1.10.1, use `-priority` to set the dispatched job's priority.

```sh
nomad job dispatch -priority=75 parent-job
```

### Job ID prefix matches (changelog)

In 1.11.3, job commands can truncate the displayed matches when a job ID prefix matches many jobs.

## Web UI and CLI navigation

### CLI links to the web UI (1.10.0)

Common CLI commands show a web UI URL by default. Pass `-ui` to open it in your browser, set `ui.show_cli_hints = false` in the server configuration to hide the hints, or set `NOMAD_CLI_SHOW_HINTS=0` or `false` on the CLI side.

### Editing complex job variables in the web UI (2.0.4)

The web UI can edit complex HCL job variables supplied through the CLI's `-var` flag.

### HTTP/2 for the web UI (2026-09-hashicorp-nomad-release-notes)

Nomad 2.0.6 enables HTTP/2 for the web UI and fixes requests that could stall when the connection limit was reached.

### CPU graphs for reserved cores (2026-10-hashicorp-nomad-release-notes)

In 2.1.0, the web UI's CPU utilization graphs report usage for allocations and tasks that reserve CPU with `resources.cores`.

## Placement diagnostics, logs, and debug bundles

### Evaluation and allocation diagnostics (1.11.0)

`nomad eval status` shows related evaluations, successful placements, failed placements, preemptions, and plan annotations. The annotations describe the intended plan before node feasibility checks, and Go callers can read `RelatedEvals` from `Evaluations.Info`. Use `nomad alloc status -verbose <alloc-id>` for the placement's node scores and counts of evaluated and rejected nodes.

### Scheduler debug logs (1.11.0)

Scheduler debug logs use single-line structured records. Update log collectors that expect multiline scheduler entries.

### Historical agent logs (1.10.0-update-2)

In 1.10.4, `nomad monitor export` retrieves journald or log-file contents for a particular agent. `nomad operator debug` can capture historical logs with `-log-lookback` and `-log-file-export`.

### Debug bundle redaction (1.11.0)

Starting in Enterprise 1.11.7, debug bundles redact token and certificate key CLI flags and environment variables.

## Metrics and event streams

### Client allocation metrics require opt-in (1.10-upgrade)

Starting in 1.10.2, clients collect and publish allocation metrics only when `telemetry.publish_allocation_metrics` is explicitly enabled. Set it on each client whose allocation metrics you monitor.

```hcl
telemetry {
  publish_allocation_metrics = true
}
```

### Eval broker metric labels (1.11-upgrade)

Starting in 1.11.0, `nomad.nomad.broker.wait_time`, `nomad.nomad.broker.process_time`, `nomad.nomad.broker.response_time`, and `nomad.nomad.broker.eval_waiting` use the parent job ID in the `job` label for dispatch and periodic jobs. `nomad.nomad.broker.eval_waiting` drops the `eval_id` label.

### Blocked evaluation metrics by node pool (changelog)

Starting in 1.10.4, blocked evaluation metrics carry the `node_pool` label.

### Eval broker pending metric (upgrade-guide)

In 1.5.0, switch dashboards from `nomad.nomad.broker.total_blocked` to `nomad.nomad.broker.total_pending` for the leader's pending broker evaluations.

### Prometheus metric expiration during idle periods (2.0.4)

The Prometheus sink periodically clears expired metrics even when no collection occurs.

### Agent telemetry (1.11.0; 2.0.0-update-2)

Use `nomad.agent.tls.cert.expiration_seconds` and `nomad.agent.tls.ca.expiration_seconds` to monitor certificate and CA expiry starting in 1.11.3. Enterprise 1.11.4 and Community Edition 2.0.0 publish `nomad.agent.http.connections` for agent HTTP connections.

The agent can now report `nomad.agent.tls.cert.expiration_seconds` when the configured PEM file contains both the certificate and its private key.

### Go event stream authorization (1.10.0-update-2)

Starting in Enterprise 1.10.7, authorized Go API clients can request the event stream without specifying a topic filter using a token with ordinary event-stream permissions.

### Go event stream errors (1.11.0)

Starting in 1.11.2, `EventStream.Stream` exits on the first error. Open a new stream if the caller needs to resume watching events after an error.

### Job and variable events (1.11.0; 2.0.0-update-2)

In 1.11.3, `JobDeregistered` events carry a `Deleted` flag to distinguish stopped jobs from deleted jobs. The `Variable` event stream topic for variable changes is available in Enterprise 1.11.4 and Community Edition 2.0.0.

## Operator command output

### Autopilot configuration output (2.0.0)

In 2.0.4, `nomad operator autopilot get-config` accepts `-json` for JSON output and `-t` for templated output.
