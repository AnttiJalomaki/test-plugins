# Networking and Accounts

## JetStream reply subjects and account traffic

### Replication traffic in the asset account

(2.11.0)

Use `cluster_traffic` in an account's JetStream settings to carry Raft replication traffic for its assets in that account. The default uses the system account.

### Domain-aware ACK and flow-control subjects

(2.14.0)

Servers accept both subject formats and emit v1 by default in 2.14. Before the default changes to v2 in 2.15, add v2 patterns to account imports, exports, or permissions scoped by stream, such as `$JS.ACK.<stream>.>` and `$JS.FC.<stream>.>`. The catch-all patterns `$JS.ACK.>` and `$JS.FC.>` already match both.

```text
$JS.ACK.<domain>.<account hash>.<stream>.<consumer>.<num delivered>.<stream sequence>.<consumer sequence>.<timestamp>.<num pending>
```

When parsing ACK metadata, accept the 9-token v1 layout and the v2 layout with 11 or more tokens. In v2, `_` in the domain position means no domain. Publish acknowledgments to the supplied reply subject as-is. [ACK reply subjects](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-15.md#jsack)

(2.14.0-update-2)

A v2 flow-control subject places the domain and account hash before the stream and consumer. This permission pattern matches flow-control replies for consumer `REPLAY` on stream `ORDERS` in domain `EU`, with `*` matching the account hash. [Change #7860](https://github.com/nats-io/nats-server/pull/7860)

```text
$JS.FC.EU.*.ORDERS.REPLAY.>
```

(2026-09-nats-io-nats-server-release-notes)

JetStream sources and mirrors can now opt in to domain- and account-aware reply subjects. [2.15.0 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.0)

### Leafnode permissions for inbound acknowledgments

(2026-11-nats-io-nats-server-release-notes)

Leafnode permissions apply to inbound JetStream acknowledgment traffic. Include the required ACK subjects when using a leafnode allowlist. [2.14.10 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.10)

### Reserved JetStream domain names

(2026-11-nats-io-nats-server-release-notes)

JetStream rejects `ACK`, `FC`, `SNAPSHOT`, and `EVENT` as domain names because they overlap with reserved JetStream subjects. [2.14.10 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.10)

### Domain-prefixed JetStream API on a leaf node (2.15.0-preview.1)

(releases)

When a hub and leaf node share a bridged system account, connect to the hub in that account and use the leaf node's domain-prefixed JetStream API to manage it. [Change #8429](https://github.com/nats-io/nats-server/pull/8429)

### Service import replies across cluster routes

(2.14.3)

Replies to requests sent through a service import can now cross cluster routes. [Change #8317](https://github.com/nats-io/nats-server/pull/8317)

### Original subject on no-responders replies

(2.12.0-update-2)

Read `Nats-Subject` on a server-generated no-responders reply to identify the original request subject. [Change #5250](https://github.com/nats-io/nats-server/pull/5250)

## Subject mappings and permissions

### Scoped-user permission templates

(2.11.0-update-2)

Scoped-user permission templates now support substitutions beyond a single subject token. [Change #5981](https://github.com/nats-io/nats-server/pull/5981)

### Whole-subject transforms

(2.12.0)

Use `partition(8)` to assign a whole subject deterministically to one of eight partitions without listing token positions. Use `random(8)` for a random choice among eight values.

### Left and right subject mappings

(2026-09-nats-io-nats-server-release-notes)

The `{{left}}` and `{{right}}` mapping functions now work in account mappings and in JetStream source and mirror transforms. [2.14.7 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.7)

### Account hashes in subject mappings

(2026-11-nats-io-nats-server-release-notes)

Account subject mappings, imports, exports, and leafnode remote permissions support `{{account-hash()}}`, `{{account-hash-import()}}`, and `{{account-hash-leaf-remote()}}`. For example, an account mapping can add the account hash to its destination subject. [Change #8670](https://github.com/nats-io/nats-server/pull/8670)

```conf
mappings {
  events: "events.{{account-hash()}}"
}
```

### Invalid subject mappings in account JWT updates

(2026-10-nats-io-nats-server-release-notes)

Account JWT updates that contain invalid subject mappings now return an error. Rejected mapping replacements preserve the existing mappings. [Change #8627](https://github.com/nats-io/nats-server/pull/8627)

### Queue subscription permissions

(2.12.14)

When evaluating a queue subscription against a queue-scoped permission, the server now checks the subject and queue group. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.12.14)

### Queue subscription denials after subject mapping

(2026-10-nats-io-nats-server-release-notes)

Queue subscription deny rules now match against the mapped delivery subject. Use the mapped subject when setting deny permissions for these deliveries. [Change #8616](https://github.com/nats-io/nats-server/pull/8616)

### Publish permissions for transformed leafnode subjects

(2026-10-nats-io-nats-server-release-notes)

For stream imports crossing a leafnode link, publish permissions now apply to the transformed subject sent over the link. Allow that subject on the link. [Change #8530](https://github.com/nats-io/nats-server/pull/8530)

## Account claims and authentication

### Connection restrictions for `NoAuthUser`

(2.12.12)

Clients that connect using the `NoAuthUser` fallback must now satisfy that user's connection restrictions. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.12.12)

### Inherited permissions after account JWT updates

(2.12.12)

Updating an account JWT now refreshes the default permissions inherited by its users. [Change #8276](https://github.com/nats-io/nats-server/pull/8276)

### Outstanding reply grants after a permission refresh

(2026-10-nats-io-nats-server-release-notes)

When the server refreshes inherited account permissions, existing reply grants survive if the refresh retains the response policy. [Change #8620](https://github.com/nats-io/nats-server/pull/8620)

### Clearing external authentication through account claims

(2.12.12)

When an account claim update removes the external authentication configuration, the server now clears that configuration for the account. [Change #8275](https://github.com/nats-io/nats-server/pull/8275)

### Auth callouts with `no_auth_user`

(2.12.14)

When `no_auth_user` and an auth callout are configured together, authentication checks now also cover the fallback connection path. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.12.14)

### Auth callout rejection errors

(2026-10-nats-io-nats-server-release-notes)

A rejected auth callout now returns an authentication error. [Change #8688](https://github.com/nats-io/nats-server/pull/8688)

### Allowed connection types with auth callouts

(2026-10-nats-io-nats-server-release-notes)

Versions 2.14.9 and 2.15.2 enforce allowed connection-type restrictions when using auth callouts. [2.14.9 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.9), [2.15.2 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.2)

### Auth callout subject permissions

(2026-11-nats-io-nats-server-release-notes)

The server denies publish and subscribe access to the auth callout request subject and the server's callout reply inboxes for clients authorized through the callout. These denials survive updates to default permissions. [2.14.10 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.10)

### JWT restrictions for auth callout and MQTT

(2026-11-nats-io-nats-server-release-notes)

Auth callout enforces the returned user JWT's `src` restriction. User JWT payload-size and subscription-count limits apply to auth callout and MQTT clients. [2.14.10 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.10)

### Auth callout account default

(2026-11-nats-io-nats-server-release-notes)

When setting up auth callout through programmatic server options, omitting the callout account selects `$G`, the same default as the configuration file. [2.14.10 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.10)

### Encrypted auth callout

(2026-11-nats-io-nats-server-release-notes)

In 2.15.3, encrypted auth callouts require an XKey on the server. [Change #8878](https://github.com/nats-io/nats-server/pull/8878)

### Account selection for unauthenticated leafnodes

(2.12.0-update-2)

The server now prevents unintended assignment of unauthenticated leafnode connections to the global account (`$G`). [Change #7116](https://github.com/nats-io/nats-server/pull/7116)

## TLS and trusted proxies

### TLS-first leafnode connections

(2.11.0)

Set `handshake_first: true` in the leafnode `tls` block to negotiate TLS before the NATS protocol handshake.

### TLS cipher-suite defaults

(2.12.0)

Insecure TLS cipher suites are disabled by default. Set `allow_insecure_cipher_suites: true` in the TLS configuration if a deployment requires one.

### Additional TLS curve preference

(2.12.0-update-2)

Use `X25519MLKEM768` in the TLS curve preference list to allow the hybrid key exchange. [Change #7280](https://github.com/nats-io/nats-server/pull/7280)

### Optional TLS client certificates

(2026-11-nats-io-nats-server-release-notes)

Set `verify: optional` in the `tls` block or pass `--tlsverify=optional`. The server verifies any client certificate presented and accepts TLS connections from clients that omit one. [Change #8812](https://github.com/nats-io/nats-server/pull/8812)

### TLS mapping and blank passwords

(2.12.14)

TLS `verify_and_map` now enforces authentication for users configured with blank passwords. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.12.14)

### eMudhra intermediate certificate trust

(2026-10-nats-io-nats-server-release-notes)

The Go versions used by 2.14.9 (Go 1.26.10) and 2.15.2 (Go 1.27.3) distrust eMudhra intermediate certificates as part of the mitigation for CVE-2026-111943. TLS chains using affected intermediates can fail verification after upgrading. [2.14.9 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.9), [2.15.2 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.2)

### Trusted proxies

(2.12.0-update-2)

The server can require client connections to arrive through a trusted, NATS protocol-aware proxy. [ADR-55](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-55.md)

### Scoped proxy requirements

(2026-10-nats-io-nats-server-release-notes)

The server now honors scoped `ProxyRequired` settings in JWTs and auth callouts. [Change #8694](https://github.com/nats-io/nats-server/pull/8694)

### TLS for leafnode remote proxies

(2026-10-nats-io-nats-server-release-notes)

Use an `https://` proxy URL, such as `https://proxy.example.net:8443`, for a TLS connection to a leafnode remote's proxy. The proxy accepts an optional `tls` block and requires a proxy URL whenever proxy options are set. [Change #8701](https://github.com/nats-io/nats-server/pull/8701)

### TLS state for WebSocket leafnode auth callouts

(2026-10-nats-io-nats-server-release-notes)

Auth callouts can now access TLS state for leafnodes that connect over WebSockets. [Change #8686](https://github.com/nats-io/nats-server/pull/8686)

## Leafnode and gateway connections

### Legacy gateway reply prefix removed

(2026-10-nats-io-nats-server-release-notes)

Versions 2.14.8 and 2.15.1 remove gateway support for sending and receiving the `$GR.` reply prefix used by servers older than 2.1.2. Client ingress now reserves the prefix, so clients cannot publish to subjects that start with it. [Change #8615](https://github.com/nats-io/nats-server/pull/8615)

### Route and gateway reconnection backoff

(2.12.0)

Set `connect_backoff: true` for cluster routes or gateways to back off exponentially on reconnect, starting at one second and capping the delay at 30 seconds.

### Leafnode dial timeout

(2.14.5-update-2)

Outgoing leafnode connections have a `1s` dial timeout by default. Set `dial_timeout` in the `leafnode` block as a default for remotes, or set it on an individual remote for a high-latency link. [Change #8427](https://github.com/nats-io/nats-server/pull/8427)

```conf
leafnode {
  dial_timeout: 5s
  remotes: [
    { urls: ["nats://hub.example.com:7422"], dial_timeout: 10s }
  ]
}
```

### Leafnode and gateway ping intervals

(2026-11-nats-io-nats-server-release-notes)

Configure `ping_interval` for leafnode and gateway connections in their respective configuration blocks. [Leafnode change](https://github.com/nats-io/nats-server/pull/8718), [gateway change](https://github.com/nats-io/nats-server/pull/8717)

```conf
leafnode {
  listen: "127.0.0.1:7422"
  ping_interval: 30s
}
gateway {
  name: "A"
  listen: "127.0.0.1:7222"
  ping_interval: 45s
}
```

### Reloadable leafnode disabling

(2.12.0)

Set `disabled: true` on a solicited leafnode remote and reload the configuration to disconnect it and suppress reconnects. Reload with `disabled: false` to solicit it again.

(2.14.0)

Add or remove the leafnode remotes section with a configuration reload.

### Ignore hub-discovered leafnode URLs

(2.14.0-update-2)

Set `ignore_discovered_servers: true` on a leafnode remote to use its configured URLs and ignore URLs advertised by the hub. [Change #8067](https://github.com/nats-io/nats-server/pull/8067)

```conf
leafnodes {
  remotes: [
    {
      urls: ["nats://hub.example.com:7422"]
      ignore_discovered_servers: true
    }
  ]
}
```

### Leafnode hub listener advertisement

(2026-09-nats-io-nats-server-release-notes)

With `no_advertise` enabled, a leafnode hub now omits its own listener address from advertised URLs. [2.15.0 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.0)

### Leafnode interest isolation

(2.12.0)

Set `isolate_leafnode_interest: true` to suppress interest propagation between leaf nodes that only need to exchange traffic with the hub.

### Leafnode isolation across clustered hubs

(2026-09-nats-io-nats-server-release-notes)

Leafnode isolation now applies across cluster nodes when the leaf sets `request_isolation` or the hub enforces `isolate`. [2.15.0 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.0)

### Isolation of downstream leafnode interest

(2026-11-nats-io-nats-server-release-notes)

In 2.15.3, an isolated leafnode spoke keeps its downstream leafnodes' subscription interest off the upstream hub connection. [Change #8749](https://github.com/nats-io/nats-server/pull/8749)

### Replies to hub requests

(2026-11-nats-io-nats-server-release-notes)

Leafnode `deny_imports` now preserves replies to requests from the hub. [Change #8800](https://github.com/nats-io/nats-server/pull/8800)

## WebSocket and MQTT transport

### WebSocket handshake response headers

(2.11.0-update-2)

The server can add custom headers to the WebSocket handshake response. [Change #5230](https://github.com/nats-io/nats-server/pull/5230)

### WebSocket and MQTT TCP keepalives

(2.12.0-update-2)

The server now leaves TCP keepalives disabled for WebSocket and MQTT client connections. [Change #7329](https://github.com/nats-io/nats-server/pull/7329)

### MQTT Sparkplug B

(2.11.0)

The built-in MQTT server supports the Sparkplug B Aware role, including `NBIRTH` and `NDEATH` messages.

### Retained MQTT topic validation

(2.14.0-update-2)

The MQTT listener rejects retained publishes whose topic contains ASCII DEL (`0x7F`). [Change #8071](https://github.com/nats-io/nats-server/pull/8071)

### Internal MQTT subscriptions

(2.12.12)

The MQTT listener now rejects subscriptions to the internal `$MQTT.deliver.pubrel` subjects. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.12.12)

(2.14.4)

The MQTT listener now rejects client subscriptions to the entire internal `$MQTT.>` namespace. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.4)

### MQTT subscription denials during replay

(2.12.12)

MQTT subscribe deny rules now apply when the server delivers retained messages or replays QoS messages. [Release notes](https://github.com/nats-io/nats-server/releases/tag/v2.12.12)

### MQTT QoS delivery with omitted acknowledgment limit

(2026-10-nats-io-nats-server-release-notes)

The MQTT configuration can omit `max_ack_pending` and still deliver QoS 1 and QoS 2 messages after the configuration loads. [Change #8671](https://github.com/nats-io/nats-server/pull/8671)

### MQTT subject permissions on leafnode links

(2026-10-nats-io-nats-server-release-notes)

Versions 2.14.9 and 2.15.2 apply leafnode allow and deny lists to `$MQTT.>` traffic. If the link uses an allowlist, include the MQTT subjects it needs. [2.14.9 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.9), [2.15.2 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.2)

### MQTT peer OCSP configuration

(2026-10-nats-io-nats-server-release-notes)

In 2.14.9 and 2.15.2, MQTT connections honor `ocsp_peer` in the `mqtt` block when performing OCSP verification. [2.14.9 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.14.9), [2.15.2 release notes](https://github.com/nats-io/nats-server/releases/tag/v2.15.2)
