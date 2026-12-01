# Identity, Policy, and Security

## Grants, policy editing, and SSH identity mapping

### Grants policy defaults and route selection (1.84.0)

Grants are generally available and are now the default syntax for new tailnets and tailnets whose policy file has never been edited, with the same effective permissions as the previous default. Use `via` in a grant to route traffic through specific exit nodes, subnet routers, or app connectors.


### GitOps policy reference (1.84.0)

Set the GitOps repository URL in the admin console under **Policy file management > External reference**. This setting takes precedence over the deprecated repository URL comment in the policy file.


### More policy sources for `autogroup:self` (1.88.1)

Use `autogroup:self` as a destination in grants, ACLs, and SSH rules whose `src` includes role autogroups, groups, or individual users.

```json
{
  "grants": [
    { "src": ["alice@example.com"], "dst": ["autogroup:self"], "ip": ["tcp:443"] }
  ]
}
```


### Domain-based SSH access (changelog, 2026-12-01)

Use `user:*@<domain>` in access policy to match direct tailnet members who sign in with that domain. Use `localpart:*@<domain>` for Tailscale SSH to map a user's login to the host account matching the part before `@`. [Policy autogroups](https://tailscale.com/kb/1337/acl-syntax/#autogroups)


### Visual policy editor availability

(1.86.0) The visual policy editor for the tailnet policy file was available in beta as of August 5.

(1.90.1) The visual policy editor became generally available on October 29.


## Tailnet Lock verification and diagnostics

### Tailnet Lock (1.84.0)

Tailnet Lock is generally available and requires verification of new node keys from the coordination server before the tailnet trusts them.


### Tailnet Lock JSON log format (1.92.1)

`tailscale lock log --json` emits Authority Update Messages (AUMs) in a more stable format for scripts that read the log.


### Stable Tailnet Lock status output (1.94.1)

Use the following command to read tailnet key authority data in a stable JSON format.

```console
tailscale lock status -json
```


### Tailnet Lock startup and signing checks (changelog, 2026-12-01)

The client fixes startup failures on large tailnets with Tailnet Lock enabled. Linux and container builds also enforce signing checks when no explicit `tailscaled --statedir` or `TS_STATE_DIR` is set. [TS-2025-008](https://tailscale.com/security-bulletins#ts-2025-008)


## Node state, TPMs, and key renewal

### Node key sealing and changes to encryption defaults

(1.90.1) In v1.90.1, node key sealing became generally available and enabled by default on Linux, Windows, and macOS. Existing Linux nodes migrate automatically on upgrade.

(changelog, 2026-12-01) Linux and Windows stop enabling state-file encryption and hardware attestation keys by default. A TPM reset or replacement can prevent attestation keys from loading, and the client can now start in that case. [Secure node state storage](https://tailscale.com/kb/1596/secure-node-state-storage)


### TPM-backed client state (1.86.0)

On Linux, start the daemon with `--encrypt-state` to encrypt its on-disk node state using a TPM. On Windows, use the `EncryptState` system policy to enforce TPM-backed encryption.

```console
tailscaled --encrypt-state
```


### macOS Keychain storage (1.86.0)

Use the `EncryptState` system policy to require Keychain storage for node state on macOS. The App Store client always uses the Keychain. Version 1.86.4 applies policy changes without a system extension restart and fixes a fresh-install crash in the Standalone client when the policy is enabled.


### TPM compatibility (1.90.1)

Version 1.90.2 fixes daemon failures on Linux devices with TPM 1.x. Version 1.90.4 fixes intermittent daemon panics on Linux and Windows when a TPM is present.


### Seamless node-key renewal

(1.82.0) Version 1.82.0 restores seamless key renewal so the macOS client can stay connected through renewal.

(1.90.1) Starting in v1.90.1, clients on all platforms keep existing connections during node-key renewal and reauthentication.


## Device posture

### Country device posture (1.80.0)

The `ip:country` geolocation attribute is generally available for device posture checks.


### Encrypted-state device posture (1.86.0)

Use the `tsStateEncrypted` device posture attribute to check whether a client encrypts its state at rest.


### Open-source macOS posture reporting (1.96.2)

The open-source macOS client now sets the `node:osVersion` posture attribute.


### Public IP address device posture (1.98.1)

Enable **Public IP addresses for device posture** in the admin console's **Settings** to try the beta. Use `ip:publicAddress` in device posture rules and inspect it on the **Machines** page.


### Device posture attributes (changelog, 2026-12-01)

Use the `IS SET` and `NOT SET` device posture operators to test whether an attribute is present. The API for setting a custom posture attribute also accepts optional `expiry` and `comment` parameters. [Device posture](https://tailscale.com/kb/1288/device-posture) · [Set a custom attribute](https://tailscale.com/api#tag/devices/POST/device/%7BdeviceId%7D/attributes/%7BattributeKey%7D)


## Workload identity and trust credentials

### Workload identity federation (1.90.1)

In beta, third-party OIDC workload identities can authenticate API requests, including through `tailscale-client-go-v2` and the Terraform provider. The GitHub Action and `tailscale up` can also use workload identity federation to generate auth keys.


### Node authentication with an OIDC token (1.92.1)

Pass the federated client ID and the identity provider's OIDC token to `tailscale up` to authenticate a node.

```sh
tailscale up --client-id="$TS_CLIENT_ID" --id-token="$OIDC_ID_TOKEN"
```


### Automatic workload identity tokens (1.94.1)

Use `tailscale up --audience` to specify the audience when obtaining a provider-native identity token automatically for a federated workload identity.

```sh
tailscale up --client-id="$TS_CLIENT_ID" --audience="$OIDC_AUDIENCE"
```


### Federated identity management (1.92.1)

The API supports creating, reading, updating, and deleting federated identities. You can also configure federated identities with `tailscale-client-go-v2` or the Terraform provider.


### Federated token exchange errors (1.94.1)

Open the federated identity on the admin console’s **Trust credentials** page to see token exchange error details.


### Trust credentials (1.90.1)

The admin console's **Trust credentials** page replaces **OAuth clients** and lets you edit existing OAuth client scopes and descriptions.


### Device Provisioning OAuth Apps (1.98.1)

The API can create and manage OAuth Apps for Device Provisioning in alpha.


## Organizations, directories, and API responses

### Multiple tailnets per organization (1.90.1)

In alpha, a single organization can administer multiple tailnets using a common identity provider and domain.


### Tailnet domain management (1.98.1)

Use the **Domains** page in the admin console to manage domain verification and domain aliases.


### Group membership on clients (1.98.1)

Devices can be configured to receive group membership information from the control plane in alpha.


### Identity-provider changes (1.98.1)

Tailnet Owners can switch between supported identity providers from the admin console in beta.


### Nested synced groups (1.98.1)

Group sync with Microsoft Entra ID and Google Workspace includes members of nested groups.


### Admin console address (1.98.1)

The admin console is available at `console.tailscale.com`, and `login.tailscale.com/admin/` redirects there. Authentication continues to use `login.tailscale.com`.


### Tailnet ID for API paths (changelog, 2026-12-01)

Use the **Tailnet ID** from **Settings > General** for API path parameters named `tailnetId`. The previous **Organization** field appears as **Legacy ID** on existing tailnets. [Tailnet names and types](https://tailscale.com/kb/1217/tailnet-name)


### Tailnet list pagination (1.102.2)

The list tailnets endpoint now defaults to 100 results per page and returns `totalCount` and `cursor`. Set the page size with the `limit` query parameter and pass the returned `cursor` on each subsequent request until it is empty.


### API-only tailnets (1.102.2)

The tailnet creation API can create, list, and delete API-only tailnets within an organization in alpha.


### Devices API connection status (1.88.1)

The Devices API's Read and List responses include `connectedToControl`, which indicates whether a device recently connected to the control server. The responses include `lastSeen` only when `connectedToControl` is `false`.


## Privileged Access Management

### Privileged Access Management (changelog, 2026-12-01)

PAM is in beta and supports application-aware access to SSH, databases, RDP, HTTPS, Kubernetes, and S3. Deploy PAM connectors for service connectivity, use grants for user access and in-service permissions, and use the browser client for access without a local Tailscale client. [PAM overview](https://tailscale.com/docs/privileged-access-management) · [Request beta access](https://tailscale.com/pam-selfserve-waitlist)


### PAM credentials and API access (changelog, 2026-12-01)

Link a secrets store to inject credentials into sessions and create PAM service accounts for machine access to the PAM API. [Secrets management](https://tailscale.com/docs/privileged-access-management/how-to/manage-secrets) · [Service accounts](https://tailscale.com/docs/privileged-access-management/service-accounts)


### PAM custom domains (changelog, 2026-12-01)

Assign a custom domain to a public HTTP PAM service. [Custom domains](https://tailscale.com/docs/privileged-access-management/how-to/custom-dns-domain)


### PAM session auditing (changelog, 2026-12-01)

PAM logs user access and can record SSH, database, HTTPS, and Kubernetes sessions for playback. Configure a custom S3 bucket to store the recordings. [Session logs](https://tailscale.com/docs/privileged-access-management/session-logs) · [Recording storage](https://tailscale.com/docs/privileged-access-management/how-to/session-recordings-s3)


## Aperture gateway policy and identity-aware access

### Aperture gateway controls (changelog, 2026-12-01)

Aperture is generally available with API proxying, request and response hooks, and quotas scoped to providers, models, users, agents, or individual runs. Before a model call, custom hooks can strip or block PII and restrict specific agent tools. [Aperture](https://tailscale.com/docs/aperture) · [Custom hooks](https://tailscale.com/docs/aperture/how-to/build-custom-webhook)


### Aperture chat tools and tailnet access (changelog, 2026-12-01)

Set default tool permissions across chats and use Chat Projects to share instructions, tool access, and tailnet nodes in group chats. The built-in Tailscale MCP endpoint can add nodes to a tailnet after user approval, and the SSH MCP endpoint requires approval to access a node through Tailscale SSH. [Tool permissions](https://tailscale.com/docs/aperture/use-your-tools) · [Built-in connectors](https://tailscale.com/docs/aperture/connectors/built-in-connectors)


### Aperture identity-aware connectors (changelog, 2026-12-01)

Identity-aware connectors are in alpha and apply tailnet access controls to each MCP or API request, from Aperture chat or another agent connected to the tailnet.
