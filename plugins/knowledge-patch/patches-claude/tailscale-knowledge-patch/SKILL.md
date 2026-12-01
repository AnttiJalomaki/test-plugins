---
name: tailscale-knowledge-patch
description: Tailscale
version: "1.104.6"
license: MIT
metadata:
  author: Nevaberry
---


# Tailscale Knowledge Patch

Load this skill when configuring or troubleshooting Tailscale clients, access policy,
Services, DNS, relays, Kubernetes proxies, containers, CI, Terraform, PAM, or Aperture.
Use the topic references for platform conditions, release-specific behavior, and full examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Release compatibility](references/release-compatibility.md) | Public and internal releases, withdrawals, platform requirements, packages, release channels |
| [Client platforms and managed policies](references/client-platforms-and-managed-policies.md) | System policies, installers, desktop and mobile controls, platform networking fixes |
| [Identity, policy, and security](references/identity-policy-and-security.md) | Grants, Tailnet Lock, state encryption, posture, federation, APIs, PAM, Aperture access controls |
| [Networking, Services, DNS, and relays](references/networking-services-dns-and-relays.md) | Serve, Funnel, Service identities, routing, DNS, DERP, Peer Relays, app connectors, firewall ranges |
| [Kubernetes Operator](references/kubernetes-operator.md) | ProxyClass, ProxyGroup, Ingress, egress, DNSConfig, authentication, recording, metrics, Peer Relays |
| [Containers, CI, Terraform, and logging](references/containers-ci-terraform-and-logging.md) | Container startup and state, GitHub Action, GitOps, provider resources, cloud log storage, Aperture retention |
| [CLI, SSH, Taildrive, and observability](references/cli-ssh-taildrive-and-observability.md) | Commands, Tailscale SSH, file sharing, client metrics, Recorder operation, Aperture CLI and sandboxes |

## Breaking changes and deprecations

- Starting in v1.84.0, the CLI rejects command lines that repeat a flag.
  Docker image v1.84.2 restores passing `--accept-dns` through `TS_EXTRA_ARGS`.
- The CLI asks for `y/n` confirmation before significant actions; account for this when scripting those actions.
- On macOS, share Taildrive directories through the GUI; the `tailscale drive` sharing command was removed.
- Client v1.102.1 removes deprecated 4via6 MagicDNS name formats. Update references to those names before upgrading.
- On Windows, macOS, and iOS, use `AlwaysOn.Enabled` for persistent connectivity and
  `AlwaysOn.OverrideWithReason` to allow disconnects with a reason; these replace deprecated `ForceEnabled` on macOS and iOS.
- On macOS, `OnboardingFlow` suppresses onboarding after installation and replaces deprecated `TailscaleOnboardingSeen`.
- Operator v1.96.5 removes `TS_EXPERIMENTAL_KUBE_API_EVENTS`; configure Kubernetes API event logging through the tailnet ACL policy.
- Set a GitOps repository URL under **Policy file management > External reference** in the admin console.
  It takes precedence over the deprecated repository URL comment in the policy file.
- Provider v0.29.1 preserves `tailscale_tailnet_key.key` on refresh. Recreate affected resources whose keys
  were cleared by a v0.29.0 refresh. Provider v0.29.2 restores `recreate_if_invalid` when a key is missing.
- The client requires macOS 12 or later.

## Security boundaries and state defaults

Linux and Windows stop enabling state-file encryption and hardware attestation keys by default.
A TPM reset or replacement can prevent attestation keys from loading; the client can now start in that case.
On Linux, `tailscaled --encrypt-state` encrypts on-disk node state using a TPM.
On Windows, `EncryptState` enforces TPM-backed encryption. On macOS, it requires Keychain storage;
the App Store client always uses the Keychain. Use `tsStateEncrypted` to check state encryption at rest.

The container image and Kubernetes Operator stop placing hardware attestation keys in state Secrets,
allowing Pods to move to another Kubernetes node.
Tailnet Lock requires verification of new node keys from the coordination server before the tailnet trusts them.
Linux and container builds enforce signing checks even without explicit `tailscaled --statedir` or `TS_STATE_DIR`.

Tailscale SSH v1.98.9 rejects UIDs, numeric-only usernames, and usernames beginning with a dash.
In v1.104.4, local and remote Unix socket forwards run with the authenticated user's permissions;
the user must have permission to access the target socket.
Tailscale SSH v1.102.1 passes environment variables to child processes through inherited file descriptors.
Starting in v1.104.5, established SSH sessions stay connected when a check mode approval expires.

Serve v1.98.9 restricts Unix socket proxy targets to `root`; Serve and Funnel stop walking non-absolute paths.
In v1.104.4, Serve restricts Unix socket backends reachable by TCP forwards and revalidates backend paths on each connection.
It computes `Tailscale-App-Capabilities` per request so HTTP/2 requests to one mount cannot receive another mount's capabilities.
Clients reject host-scoped IPv4 destinations when processing an unmapped 4via6 address.
The v1.104.5 Windows `.exe` installer fixes an install-time privilege escalation issue; existing installations need no reinstallation.

## CLI and diagnostics

`tailscale configure` and its subcommands graduate from alpha; `tailscale configure kubeconfig` remains the sole alpha subcommand.
Use `tailscale wait` before an application that needs to bind to a Tailscale resource; it waits for the resource to be bindable.
Use `tailscale ip --assert` to check that an address is among the node's Tailscale IPs.

```console
tailscale dns query --json example.com
tailscale dns status --json
tailscale ip --assert=100.64.0.10
```

In v1.102.1 and later, `tailscale get` reads current node preferences, `tailscale whoami` inspects the current user and device,
and `tailscale service list` shows Services visible to the node. `tailscale status --peers=false` includes the current device name.
Use `tailscale lock log --json` for a more stable AUM log format and `tailscale lock status -json` for stable key authority JSON.
Use `tailscale down --reason` to supply a disconnect reason.

Client metrics include `tailscaled_home_derp_region_id`; Peer Relay hosts expose
`tailscaled_peer_relay_forwarded_packets_total`, `tailscaled_peer_relay_forwarded_bytes_total`, and `tailscaled_peer_relay_endpoints`.
Serve metrics `tailscaled_serve_outbound_bytes_total` and `tailscaled_serve_inbound_bytes_total` count bytes
sent to and received from peers on Serve connections for Tailscale Services.

## Grants, identity, posture, and APIs

Grants are generally available and are the default syntax for new tailnets and tailnets whose policy file was never edited,
with the same effective permissions as the previous default. Use `via` to route through specific exit nodes, subnet routers, or app connectors.
`autogroup:self` can be a destination in grants, ACLs, and SSH rules whose `src` includes role autogroups, groups, or individual users.
Use `user:*@<domain>` to match direct tailnet members who sign in with that domain.
For Tailscale SSH, `localpart:*@<domain>` maps the login to the host account matching the part before `@`.

Workload identity federation is in beta. Third-party OIDC workload identities can authenticate API requests;
the GitHub Action and `tailscale up` can use federation to generate auth keys.
Pass the federated client ID and identity provider's OIDC token to authenticate a node:

```sh
tailscale up --client-id="$TS_CLIENT_ID" --id-token="$OIDC_ID_TOKEN"
```

Use `tailscale up --audience` to specify the audience when automatically obtaining a provider-native identity token for a federated workload identity.
The **Trust credentials** page replaces **OAuth clients**, allows editing existing OAuth scopes and descriptions,
and shows token exchange error details when opening a federated identity.

`ip:country` is generally available. Public IP posture is in beta: enable **Public IP addresses for device posture**
under **Settings**, use `ip:publicAddress` in rules, and inspect it on **Machines**.
`IS SET` and `NOT SET` test attribute presence; the custom posture attribute API accepts optional `expiry` and `comment`.
For API path parameters named `tailnetId`, use **Tailnet ID** from **Settings > General**.
The previous **Organization** field appears as **Legacy ID** on existing tailnets.
The list tailnets endpoint defaults to 100 results per page and returns `totalCount` and `cursor`.
Set page size with `limit` and pass the returned `cursor` on subsequent requests until it is empty.

## Routing, Services, DNS, and relays

On Linux, Windows, and macOS, `--exit-node=auto:any` with `tailscale set` or `tailscale up` tracks the recommended exit node
and switches automatically as availability or network conditions change.
On Windows, macOS, iOS, and tvOS, choose **Recommended** in the exit node picker for the same behavior.
`AllowedSuggestedExitNodes` limits recommendations and automatic selection on platforms supporting system policies.
On Windows and macOS, combine `ExitNodeID` set to `auto:any` with `ExitNode.AllowOverride`
to allow choosing another exit node while keeping exit-node use mandatory.

Stateful filtering is off by default on Linux subnet routers and exit nodes; enable it with `tailscale set --stateful-filtering=true`.
Site-to-site setups forwarding connections into the tailnet use `--stateful-filtering=false` with `--snat-subnet-routes=false`.
When MagicDNS is disabled, unqualified hostnames are forwarded to configured nameservers.
Use the admin console's DNS nameserver settings to use configured resolvers for all domains even while connected to an exit node.

Services give applications identities independent of hosting devices, can be hosted by embedded `tsnet` nodes,
and can forward to remote backends. All client platforms accept Service virtual IPs even with `--accept-routes` disabled.
Nodes advertising Services reject packets from Service IPs on ports the node has not advertised.
Serve and Funnel support sending a PROXY protocol header before traffic, allowing a compatible backend to read the original source IP and port.
Funnel rejects connections and displays a configuration error when incoming connections are disallowed on the device.
Funnel domains use TLS-ALPN-01 for HTTPS certificate renewal in v1.102.1 and later;
servers proactively renew TLS certificates even when idle and warn when no valid cached certificate is available.

Peer Relays are in beta and connect clients when a direct connection is unavailable.
Use `--relay-server-static-endpoints` for a fixed relay IP and port; relays can also discover endpoints through the Amazon EC2 Instance Metadata Service.

## Kubernetes operations

Use `ProxyGroup` for shared active Ingress or network-layer proxy Pods and type `kube-apiserver` for a highly available API server proxy.
Multi-cluster exposure needs cluster-wide watch access to `EndpointSlice` objects to fail over when a cluster lacks healthy backends.
The `Tailnet` custom resource enables access to multiple tailnets; `ProxyGroupPolicy` controls `ProxyGroup` creation by namespace.
A `Connector` can use multiple replicas for a highly available subnet router, app connector, or exit node.

Select a default `ProxyClass` with `proxyConfig.defaultProxyClass` in Helm or `PROXY_DEFAULT_CLASS` in the environment.
Annotations can select a `ProxyClass`; existing labels continue to work. Proxy configuration reloads dynamically,
and changes such as hostname updates can take up to a minute to propagate.
Starting in Operator v1.82.0, `/metrics` and deprecated `/debug/metrics` default to disabled independently.
In `ProxyClass`, use `spec.metrics.enable: true` for `/metrics` or
`spec.statefulSet.pod.tailscaleContainer.debug.enable: true` for `/debug/metrics`.

The API server proxy can record `kubectl exec`, `kubectl attach`, and `kubectl debug` sessions; session recording is in beta.
Kubernetes API audit logging is also in beta and can accompany or replace full session recordings.
A `Recorder` defaults to a StatefulSet with one replica and filesystem storage; multiple replicas require an S3 backend.
Configure the Recorder's `ServiceAccount` name and annotations for S3 authentication through AWS IRSA.

The Operator can deploy Peer Relays. On AWS, it makes a relay reachable regardless of its Pod's availability zone;
pinning Elastic IPs requires a `ProxyClass` pinning Pods to the same zone.
Network Load Balancers in front of Peer Relays use HTTP health checks because the relay listens only on UDP.

## Containers, CI, Terraform, and recording storage

`TS_BOOT_TIMEOUT` changes the wait for the initial coordination-server connection; its default is `60s`.
Containers automatically advertise Services; set `TS_EXPERIMENTAL_SERVICE_AUTO_ADVERTISEMENT` to `"false"` to disable this.
An empty `TS_KUBE_SECRET` skips creation of a Kubernetes state Secret.
`TS_KUBERNETES_READ_API_SERVER_ADDRESS_FROM_ENV=true` selects `KUBERNETES_SERVICE_HOST` and `KUBERNETES_SERVICE_PORT_HTTPS`
instead of the Kubernetes Service in the `default` namespace for containers storing state in a Secret.

GitHub Action v4.0.0 requires runners that can install Node.js 24, caches Tailscale binaries by default,
accepts `ping` to check tailnet reachability, and logs out its ephemeral node at run completion, removing it immediately.
GitHub Action v4.0.3 validates that OAuth clients specify tags and stops background client processes at job completion.
GitOps workflows in GitHub Actions and GitLab CI can authenticate using provider-native identity tokens.

Terraform can manage Services with `tailscale_service`; `tailscale_logstream_configuration` supports S3-compatible streaming,
`uploadPeriodMinutes`, and `compressionFormat`. With `tailscale_acl`, `reset_acl_on_destroy = true` restores the default policy on destruction.
Network flow logs and configuration audit logs can stream to Google Cloud Storage or Azure Blob Storage.
For `tsrecorder`, `TS_AUTHKEY_FILE` selects an auth-key file; `TS_STATE` or `--state` selects a Kubernetes state Secret.
`TSRECORDER_DST`, `TSRECORDER_BUCKET`, `TSRECORDER_HOSTNAME`, and `TSRECORDER_UI` select destination, S3 bucket, hostname, and web UI respectively.

## Privileged Access Management and Aperture

PAM is in beta for application-aware SSH, database, RDP, HTTPS, Kubernetes, and S3 access.
Deploy PAM connectors for connectivity, use grants for user access and in-service permissions,
and use the browser client for access without a local Tailscale client.
Link a secrets store to inject session credentials and create PAM service accounts for machine access to the PAM API.
Public HTTP PAM services can have custom domains. PAM logs user access and can record SSH, database, HTTPS,
and Kubernetes sessions for playback, with a custom S3 bucket for recordings.

Aperture is generally available with API proxying, request and response hooks, and quotas for providers, models, users, agents, or individual runs.
Before a model call, custom hooks can strip or block PII and restrict specific agent tools.
Request and response capture supports zero retention and S3-compatible export; audit logs cover configuration changes and admins viewing another user's logs.
Set default chat tool permissions; Chat Projects share instructions, tool access, and tailnet nodes in group chats.
The built-in Tailscale MCP endpoint can add nodes after user approval; the SSH MCP endpoint requires approval to access a node through Tailscale SSH.
Identity-aware connectors are in alpha and apply tailnet access controls to each MCP or API request from Aperture chat or another agent on the tailnet.
The alpha Aperture CLI applies gateway policy, guardrails, and observability when launching coding agents on devices inside or outside the tailnet.
Sandboxes are in private alpha, with ephemeral chat use or longer-lived environments and hosted or third-party options.
