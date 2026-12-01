# Realtime

## Channel setup and authorization

### Register Postgres Changes listeners before subscribing

Source attribution: `supabase-js-2.101.0`.

Realtime rejects new `postgres_changes` listeners on a joined channel. Register handlers before calling `.subscribe()`.

```ts
supabase
  .channel('order-inserts')
  .on(
    'postgres_changes',
    { event: 'INSERT', schema: 'public', table: 'orders' },
    (change) => console.log(change.new),
  )
  .subscribe()
```

### Copy Realtime listener bindings

Source attribution: `supabase-js-2.101.0`.

Realtime adds `copyBindings` for reusing existing channel listener registrations.

### Wait for Postgres Changes readiness

Source attribution: `2026-09-supabase-supabase-js-release-notes`.

**JavaScript client.**

Starting in v2.113.0, the Realtime client can wait for a Postgres Changes subscription to be ready.

### Channel join parameter defaults

Source attribution: `2026-09-supabase-realtime-release-notes`.

Realtime v2.134.10 casts parameters in the channel join payload and applies defaults for omitted fields.

### Private Broadcast and Presence policies

For channels opened with `config: { private: true }`, use `SELECT` policies on `realtime.messages` to authorize receiving and `INSERT` policies to authorize sending or tracking. Match `realtime.topic()` to the intended topic and filter `extension` to `broadcast` or `presence`.

```sql
create policy "Read room-1 broadcasts"
on realtime.messages for select to authenticated
using (extension = 'broadcast' and (select realtime.topic()) = 'room-1');
```

### Channel authorization refresh

Realtime caches channel permissions after checking read access at join and write access on the first private Broadcast send. Reconnect or send an `access_token` message with a fresh JWT to pick up permission changes, and refresh before JWT expiry to keep the channel connected.

### Realtime token overrides

An explicit JWT passed to `realtime.setAuth(jwt)` remains in effect across channel removal and resubscription. Call `setAuth()` with no argument to resume using the client's `accessToken` callback or session token.

### Malformed Authorization headers

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.137.5, Realtime returns HTTP `401` for a malformed `Authorization` header.

### WebSocket authentication errors

Source attribution: `2026-11-supabase-realtime-release-notes`.

Realtime v2.152.1 returns HTTP `401` when a WebSocket connection attempt presents a token with an invalid JWT claim. From v2.180.4, the channel returns a readable error message when it rejects a refreshed `access_token`.

### Write-only authorization

Source attribution: `2026-11-supabase-realtime-release-notes`.

From v2.158.0, Realtime skips planning the `SELECT` probe for calls that require only write authorization. This matters for roles with write access and no read access.

### Policy evaluator support

Source attribution: `2026-11-supabase-realtime-release-notes`.

Realtime's `policy_eval` gains basic `LIKE` in v2.157.0, JSONB `->` and array indexes for `->` and `->>` in v2.162.0, and the JSONB key-existence operator `?` in v2.165.0. It adds `starts_with()` in v2.166.0, `text::json` and JSON `->>` with a text key in v2.167.0, recognition of roles with `BYPASSRLS` such as `service_role` in v2.169.0, and `auth.email()` in v2.170.0.

### Tenant authentication with JWKS only

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.140.4, Realtime supports tenant authentication with `jwt_jwks` as the sole JWT verification configuration.

### OIDC tenant binding

Source attribution: `2026-11-supabase-realtime-release-notes`.

Starting in v2.174.2, Realtime binds the deployment integration's OIDC subject (`sub`) to the tenant during authentication. [v2.174.2 release note](https://github.com/supabase/realtime/releases/tag/v2.174.2)

## Database and HTTP Broadcast, persistence, and replay

### Database Broadcast delivery

`realtime.send(payload, event, topic, private)` publishes to subscribers whose topic and `config.private` match, while trigger events from `realtime.broadcast_changes()` go to private channels. Database broadcasts are cleaned up from `realtime.messages` after three days.

```sql
select realtime.send('{"status":"ready"}'::jsonb, 'ready', 'room-1', true);
```

### Non-object Database Broadcast payloads

Source attribution: `2026-11-supabase-realtime-release-notes`.

From v2.174.4, `realtime.send()` accepts JSON payloads such as arrays and scalars.

```sql
select realtime.send('[1, 2]'::jsonb, 'updated', 'room-1', true);
```

### Broadcast persistence in Realtime and the JavaScript client

Source attribution: `2.132.0`; `2026-11-supabase-supabase-js-release-notes`.

Realtime can now persist Broadcast messages.

**JavaScript client.**

The Realtime JavaScript client supports persisting Broadcast messages starting in v2.119.0.

### Broadcast persistence TTL error

Source attribution: `2026-11-supabase-realtime-release-notes`.

Starting in v2.151.4, an invalid persistence TTL returns `persistence_invalid_ttl`. Update clients that check for `invalid_persist_ttl`.

### HTTP Broadcast

Use the Realtime HTTP endpoint to publish without joining a channel over WebSocket. In `supabase-js` 2.37.0 and later, `channel.send({ type: 'broadcast', event, payload })` uses HTTP when called before subscribing.

```http
POST /realtime/v1/api/broadcast HTTP/1.1
Host: <PROJECT_REF>.supabase.co
apikey: <API_KEY>
Content-Type: application/json

{"messages":[{"topic":"lobby","event":"ready","payload":{"status":"ready"}}]}
```

### Content type for single-message HTTP Broadcast

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.145.2, Realtime uses the request's `Content-Type` header to choose the payload type for a single-message HTTP Broadcast. Set the header to match the body.

### Broadcast acknowledgement errors

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.140.9, a failed private WebSocket Broadcast returns an error reply when acknowledgements are enabled. From v2.150.2, a Broadcast that requires persistence also returns an error reply if persistence fails and the sender requested an acknowledgement.

### Broadcast Replay and its increased limit

Source attribution: `2026-11-supabase-realtime-release-notes`.

Broadcast Replay is in public alpha and serves database broadcasts on private channels, with `since` in Unix milliseconds and an optional positive `limit`. The guide describes a cap of 25; Realtime v2.176.0 raises the maximum to 200 messages per replay. Set `config.broadcast.replay.limit` to request up to that many messages. In `supabase-js` 2.74.0 and later, configure replay when creating the channel and check `meta.replayed` in the callback.

```ts
supabase
  .channel('room-1', {
    config: {
      private: true,
      broadcast: { replay: { since: Date.now() - 60_000, limit: 10 } },
    },
  })
  .on('broadcast', { event: 'ready' }, ({ payload, meta }) => {
    console.log(payload, meta?.replayed === true)
  })
  .subscribe()
```

### Replay order within a transaction

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.143.3, Broadcast Replay delivers messages sent in the same database transaction in the order they were sent.

### Broadcast Replay metrics

Source attribution: `2026-11-supabase-realtime-release-notes`.

Realtime counts replayed Broadcast messages in its metrics from v2.175.0 and adds per-tenant replay counts in v2.177.0.

## Postgres Changes and Presence

### Postgres Changes in private schemas

Grant table `SELECT` to the database role in the subscriber's JWT to stream Postgres Changes from a private schema. Postgres Changes uses the source table's RLS, while the channel's `private` option governs Broadcast and Presence.

### Empty Postgres Changes selection

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.134.11, an empty Postgres Changes selection returns only the primary-key columns.

### Exact schema and table names in Postgres Changes

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.147.3, Postgres Changes matches supplied schema and table names exactly.

### Large Postgres Changes filter lists

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.148.5, Postgres Changes accepts `in` filters whose value lists previously exceeded the subscription index's size limit.

### Postgres Changes filter evaluation

Source attribution: `2026-11-supabase-realtime-release-notes`.

From v2.153.5, Postgres Changes evaluates subscription filters against the raw `wal2json` values.

### Postgres Changes subscription lifecycle

Source attribution: `2026-11-supabase-realtime-release-notes`.

Starting in v2.153.1, Realtime waits for tenant migrations before creating Postgres Changes subscriptions. From v2.153.2, an existing subscription is retained when a subscriber node disconnects.

### Postgres Changes with a synchronous standby

Source attribution: `2026-09-supabase-realtime-release-notes`.

Realtime v2.140.1 fixes Postgres Changes delivery for transactions committed behind a synchronous standby.

### Presence enabled by tracking

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.137.13, when a `track` operation enables Presence on a channel, Realtime also synchronizes the Presence state.

### Presence key validation

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.140.10, Realtime rejects non-string Presence keys. Send a string when supplying a custom Presence key.

## WebSocket wire formats

### Realtime WebSocket protocol

Connect to `/realtime/v1/websocket?apikey=<API_KEY>` on hosted projects or `/socket/websocket?apikey=<API_KEY>` on a direct self-hosted server. The default `vsn=1.0.0` uses JSON objects, while `vsn=2.0.0` uses `[join_ref, ref, topic, event, payload]` for text frames and expects a heartbeat at least every 25 seconds.

```json
[null, "26", "phoenix", "heartbeat", {}]
```

### Binary Broadcast frames

In protocol 2.0.0, a client Broadcast frame starts with `0x03` and gives the byte lengths of join ref, ref, topic, user event, and metadata in that order. A server Broadcast frame starts with `0x04` and gives only the topic, user event, and metadata lengths. Each length is one byte, followed in the header by the payload encoding byte (`0` for binary or `1` for JSON), then the fields in header order and the payload.

### Protocol conversion to v1

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.137.16, Realtime produces valid JSON when converting messages from protocol v2 to v1.

### Postgres Changes with mixed protocol versions

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.150.1, Realtime keeps encoded Postgres Changes frames separate by wire format so subscribers using different WebSocket protocol versions receive frames they can decode.

## Quotas, rate limits, and connection lifecycle

### Hosted Realtime quotas

Free defaults to 200 concurrent connections, 100 messages and joins per second, and 256 KB per Broadcast payload. Pro defaults to 500 connections and 500 messages and joins per second, while uncapped Pro and Team default to 10,000 connections and 2,500 messages and joins per second, with a 3,000 KB Broadcast payload limit across those paid plans.

### Socket and node join limits

Source attribution: `2026-11-supabase-realtime-release-notes`.

From v2.153.0, Realtime rejects excessive joins on a single socket. From v2.156.0, exhausting a node's join budget can cause it to refuse both channel joins and new connections. The legacy joins-per-second limit was removed in v2.177.1.

### Socket Broadcast rate limits

Source attribution: `2026-11-supabase-realtime-release-notes`.

From v2.168.0, Realtime delays broadcasts that exceed the socket's Broadcast rate limit. From v2.177.6, it stops the channel when the queued Broadcast backlog exceeds twice the burst allowance.

### Client Presence rate limits

Source attribution: `2026-11-supabase-realtime-release-notes`.

Realtime v2.174.3 uses a token bucket for client Presence limits. Realtime v2.177.7 removes the legacy Presence rate limiter.

### Legacy replication rate limits

Source attribution: `2026-11-supabase-realtime-release-notes`.

Realtime removes the legacy messages-per-second limit from `ReplicationConnection` in v2.180.2 and from `ReplicationPoller` in v2.180.3.

### Tenant event limits after counter restarts

Source attribution: `2026-10-supabase-realtime-release-notes`.

After a rate counter restarts, Realtime uses the tenant's current limit for channel events from v2.140.7 and for Postgres Changes from v2.144.1.

### Quota errors and partial change records

`too_many_channels`, `too_many_connections`, and `too_many_joins` indicate refused channel joins, while `tenant_events` disconnects clients until message throughput falls below the limit and the JavaScript client reconnects. Over the Postgres Changes payload limit of 1,024 KB by default, `new` and `old` contain only fields whose values are at most 64 bytes.

### Idle tenants and user counts across channel lifecycle

Source attribution: `2.134.0`; `2026-09-supabase-realtime-release-notes`; `2026-10-supabase-realtime-release-notes`.

Starting in Realtime 2.134.5, tenants with no active connections report a connection count of `0`.

Starting in v2.137.12, Realtime counts a tenant user only after their channel join succeeds.

From v2.149.2, Realtime stops counting a WebSocket connection as a tenant user once its last channel closes, even if the socket stays open.

### Tenant suspension

Source attribution: `2026-11-supabase-realtime-release-notes`.

Starting in v2.158.1, suspending a tenant closes its existing sockets after a delay.

### Realtime database connections and settings

Realtime always starts the authorization pool and a database Broadcast connection, then starts three additional pools when Postgres Changes is used. **Database connection pool size** controls the authorization pool, and any change in Realtime Settings disconnects connected clients.

## Schema privileges and migrations

### Protected Realtime schema

Source attribution: `1.26.08`.

Creating, altering, or dropping objects in the `realtime` schema now fails with a permission error. Existing RLS policies on `realtime.messages` still apply.

### User-defined policies and comments in schema diffs

Source attribution: `2.131.0`.

Realtime schema diffs generated by `pgdelta` now account for user-defined row-level security policies and database comments.

### Grants on custom roles

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.135.3, Realtime's pgdelta schema changes preserve grants on customer-created roles.

### Grants on realtime.messages

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.137.1, the `postgres` role can grant privileges on `realtime.messages`. Realtime v2.138.6 ensures the table's base grants during migrations.

### Tenant schema grant option

Source attribution: `2026-09-supabase-realtime-release-notes`.

Realtime v2.137.2 removes the grant option on the tenant schema, with a follow-up revocation for `realtime_admin` in v2.137.19.

### Partition ownership changes

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.145.1, Realtime applies partition ownership changes only to newly created partitions.

### Tenant privileges and policies

Source attribution: `2026-11-supabase-realtime-release-notes`.

The Realtime dashboard's tenant info shows Realtime privileges from v2.155.0 and adds an admin policy view in v2.158.0.

## Operations, deployment, and observability

### Concurrent Realtime development and test nodes

Source attribution: `2.134.0`.

Realtime 2.134.0 supports running multiple node instances concurrently in development and test environments.

### Bulk Realtime health checks and tenant limit

Source attribution: `2.134.0`; `2026-11-supabase-realtime-release-notes`.

Realtime 2.134.6 adds an endpoint for running multiple health checks in a single request.

Realtime v2.151.1 accepts up to 500 tenant refs in one bulk health request.

### Non-root container user

Source attribution: `2026-09-supabase-realtime-release-notes`.

The Realtime Docker container runs as a non-root user starting in v2.135.5. Ensure the container user can write to any mounted directories that Realtime needs to modify.

### SSL for seeded tenants

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.137.0, set the `DB_SSL` environment variable when seeding a tenant to override its `ssl_enforced` setting.

### Replication slot cleanup

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.137.8, Realtime teardown removes all of its replication slots.

### TLS versions for inter-node RPC

Source attribution: `2026-11-supabase-realtime-release-notes`.

Set `GEN_RPC_SSL_VERSIONS` in the Realtime service environment to restrict the TLS versions used by `gen_rpc`. This setting is available from v2.161.0.

### Deployment and crash-dump tooling

Source attribution: `2026-10-supabase-realtime-release-notes`.

Realtime v2.146.0 removes its built-in crash-dump handling and its `fly` deployment logic.

### Request paths in HTTP logs

Source attribution: `2026-09-supabase-realtime-release-notes`.

Starting in v2.135.0, Realtime HTTP response logs include the request path, so requests to different endpoints can be distinguished in the logs.

### Warning-level Realtime logs

Source attribution: `2026-10-supabase-realtime-release-notes`.

From v2.148.6, the server accepts `log_level=warn` on WebSocket connections from the JavaScript Realtime client.

### Tenant and cluster metrics push

Source attribution: `2026-09-supabase-realtime-release-notes`.

Realtime v2.140.0 uses separate push endpoints for tenant metrics and cluster metrics.

### Realtime reports

On Pro, Team, and Enterprise, use **Product Reports → Realtime** to measure median time from database commit to Broadcast delivery and inspect separate median RLS execution times for private-channel reads and writes.
