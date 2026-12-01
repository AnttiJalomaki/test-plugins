# Integrations and Observability

## Terraform resources and credentials

### Terraform log streaming destinations and options

(1.80.0) In provider v0.18.0, `tailscale_logstream_configuration` can manage log streaming to S3 and S3-compatible services.

(1.82.0) In provider v0.19.0, `tailscale_logstream_configuration` can set the upload interval in minutes (`uploadPeriodMinutes`) and the compression format (`compressionFormat`).

### Terraform tailnet key import (1.80.0)

In provider v0.18.0, existing tailnet keys can be imported into Terraform state as `tailscale_tailnet_key` resources.

### Terraform policy reset on destroy (1.80.0)

In provider v0.18.0, set `reset_acl_on_destroy = true` on a `tailscale_acl` resource to restore the default tailnet policy when Terraform destroys the resource.

### Terraform management of Services (1.98.1)

Terraform provider v0.29.0 adds the `tailscale_service` resource and data source.

### Terraform provider credentials (1.98.1)

In provider v0.29.0, use `identity_token_environment_variable_name` to read an OIDC token from a named environment variable, or set `audience` to obtain a token from a supported runtime. Credential arguments can read values from disk using a path such as `file:/run/secrets/tailscale-credential`.

```hcl
provider "tailscale" {
  identity_token_environment_variable_name = "OIDC_TOKEN"
}
```

### Terraform federated identity audience (1.98.1)

Starting in provider v0.29.0, omit `audience` or set it to `null` on `tailscale_federated_identity` to have an audience generated. Supply a non-empty string to choose it explicitly.

### Terraform tailnet key refresh and recreation (1.98.1)

Provider v0.29.1 preserves the `tailscale_tailnet_key.key` value on refresh. Recreate any affected resource whose key was cleared by a v0.29.0 refresh. Version 0.29.2 restores the `recreate_if_invalid` check when a key is missing.

## API responses and pagination

### Devices API connection status (1.88.1)

The Devices API's Read and List responses include `connectedToControl`, which indicates whether a device recently connected to the control server. The responses include `lastSeen` only when `connectedToControl` is `false`.

### Tailnet list pagination (1.102.2)

The list tailnets endpoint now defaults to 100 results per page and returns `totalCount` and `cursor`. Set the page size with the `limit` query parameter and pass the returned `cursor` on each subsequent request until it is empty.

## Log streaming and client metrics

### Node metadata in network flow logs (1.92.1)

Network flow logs automatically include information about the reporting node and the peers it communicates with.

### Log streaming to Google Cloud Storage (1.94.1)

Network flow logs and configuration audit logs can be streamed to a Google Cloud Storage bucket.

### Azure Blob Storage log streaming (1.98.1)

Network flow logs and configuration audit logs can be streamed to Azure Blob Storage.

### DERP and Peer Relay metrics (1.94.1)

Use `tailscaled_home_derp_region_id` to monitor the client’s home DERP region. Peer Relay hosts expose `tailscaled_peer_relay_forwarded_packets_total` and `tailscaled_peer_relay_forwarded_bytes_total` for forwarded traffic.

### Peer Relay endpoint metric (1.96.2)

Peer Relay hosts expose the `tailscaled_peer_relay_endpoints` gauge.

### Serve traffic metrics for Services (1.102.2)

Client v1.102.1 exposes `tailscaled_serve_outbound_bytes_total` and `tailscaled_serve_inbound_bytes_total` to count bytes sent to and received from peers on Serve connections for Tailscale Services.

### SSH login auditing on Linux (1.94.1)

Successful Tailscale SSH authentication emits a `LOGIN` message to the Linux kernel audit subsystem.

## Aperture gateway and agent tools

### Aperture gateway controls (changelog, 2026-12-01)

Aperture is generally available with API proxying, request and response hooks, and quotas scoped to providers, models, users, agents, or individual runs. Before a model call, custom hooks can strip or block PII and restrict specific agent tools. [Aperture](https://tailscale.com/docs/aperture) · [Custom hooks](https://tailscale.com/docs/aperture/how-to/build-custom-webhook)

### Aperture log retention and audit logs (changelog, 2026-12-01)

Request and response capture supports zero retention and S3-compatible export. The API and dashboard expose audit logs for configuration changes and for admins viewing another user's logs. [Log export](https://tailscale.com/docs/aperture/how-to/export-usage-data-to-s3) · [Audit logs](https://tailscale.com/docs/aperture/observe-and-export)

### Aperture chat tools and tailnet access (changelog, 2026-12-01)

Set default tool permissions across chats and use Chat Projects to share instructions, tool access, and tailnet nodes in group chats. The built-in Tailscale MCP endpoint can add nodes to a tailnet after user approval, and the SSH MCP endpoint requires approval to access a node through Tailscale SSH. [Tool permissions](https://tailscale.com/docs/aperture/use-your-tools) · [Built-in connectors](https://tailscale.com/docs/aperture/connectors/built-in-connectors)

### Aperture identity-aware connectors (changelog, 2026-12-01)

Identity-aware connectors are in alpha and apply tailnet access controls to each MCP or API request, from Aperture chat or another agent connected to the tailnet.

### Aperture CLI and sandboxes (changelog, 2026-12-01)

The alpha Aperture CLI applies gateway policy, guardrails, and observability when launching coding agents on devices inside or outside the tailnet. Sandboxes are in private alpha and can run ephemerally from chat or as longer-lived environments, with hosted and third-party options. [Aperture CLI](https://tailscale.com/docs/aperture/cli)
