# Runtime APIs and JavaScript Behavior

## Assigns

### Functional and bulk assigns in 1.8.2

Source batch: `1.8.0`.

`Phoenix.Socket.assign/2` and `Phoenix.Controller.assign/2` accept a function that receives the existing assigns and returns updates to merge. The controller API also accepts a map or keyword list directly.

```elixir
Phoenix.Socket.assign(socket, fn assigns -> %{count: Map.get(assigns, :count, 0) + 1} end)
```

## Channels and channel tests

### Channel limit in 1.8.9

Source batch: `1.8.0`.

The `max_channels_per_transport` option caps concurrent channels per transport, with a default of 100 in 1.8.9.

### Channel limits in endpoint socket declarations

Source batch: `2026-10-phoenixframework-phoenix-release-notes`.

Starting in Phoenix 1.8.16, set `:max_channels_per_transport` in `Phoenix.Endpoint.socket/3` to configure the concurrent channel limit for that socket declaration. [Phoenix 1.8.16 release notes](https://github.com/phoenixframework/phoenix/releases/tag/v1.8.16)

```elixir
socket "/socket", MyAppWeb.UserSocket, max_channels_per_transport: 50
```

### Stale channel join references

Source batch: `1.8.x`.

Starting in 1.8.3, incoming channel messages with stale join references are dropped. Use the current join reference when sending messages after rejoining a channel.

### Channel messages without a join reference

Source batch: `changelog`.

Phoenix 1.8.12 accepts channel messages that omit `join_ref`. Versions 1.8.3 through 1.8.11 can drop these messages. [PR #6800](https://github.com/phoenixframework/phoenix/pull/6800)

### Non-ASCII metadata in binary channel messages

Source batch: `1.8.x`.

Upgrade to 1.8.7 or later for the JavaScript client to encode non-ASCII metadata correctly when sending binary channel messages.

### Guarded channel assertions in 1.8.4

Source batch: `1.8.0`.

`assert_push`, `assert_broadcast`, and `assert_reply` support guards, for example `assert_push "new_msg", %{body: body} when is_binary(body)`.

## LongPoll configuration and transport behavior

### LongPoll activation and browser support

Source batch: `1.8.0`.

LongPoll is active by default in 1.8.0 and 1.8.1 and returns to opt-in in 1.8.2, for example with `socket "/socket", MyAppWeb.UserSocket, longpoll: true`. The JavaScript transport can use `fetch()` when `XMLHttpRequest` is unavailable.

### LongPoll batch enforcement in 1.8.9

Source batch: `1.8.0`.

Phoenix 1.8.9 enforces a limit of 100 events per LongPoll request. If your application may send larger batches, upgrade to 1.8.7 before deploying 1.8.9.

### LongPoll transport token header in 1.8.10

Source batch: `1.8.0`.

LongPoll clients can send the transport token in a request header starting in 1.8.10.

### LongPoll batch POST timeout recovery

Source batch: `1.8.10`.

If a batch POST times out, the Phoenix JavaScript client closes the LongPoll transport and retries the connection.

### Health check before buffered joins on fallback

Source batch: `2026-11-phoenixframework-phoenix-release-notes`.

When the JavaScript socket falls back to LongPoll, Phoenix 1.8.17 sends the fallback health check before sending a buffered channel join. [Issue #6770](https://github.com/phoenixframework/phoenix/issues/6770)

### Binary channel messages over LongPoll

Source batch: `2026-11-phoenixframework-phoenix-release-notes`.

Phoenix 1.8.17 supports binary channel messages over LongPoll. [Phoenix 1.8.17 release notes](https://github.com/phoenixframework/phoenix/releases/tag/v1.8.17)

## Socket lifecycle and transport errors

### Hidden-page reconnection in 1.8.2

Source batch: `1.8.0`.

The JavaScript socket pauses reconnection attempts while the page is hidden.

### Socket reconnection in hidden tabs

Source batch: `2026-11-phoenixframework-phoenix-release-notes`.

In Phoenix 1.8.17, pass `reconnectWhenHidden: true` to the JavaScript `Socket` constructor to allow reconnection attempts while the tab is hidden. [PR #6883](https://github.com/phoenixframework/phoenix/pull/6883)

```javascript
import { Socket } from "phoenix"

const socket = new Socket("/socket", { reconnectWhenHidden: true })
socket.connect()
```

### Socket connection on tab visibility changes

Source batch: `changelog`.

Starting in 1.8.5, a page visibility change leaves a socket that has never connected in its disconnected state.

### Socket reconnection after tab resume

Source batch: `changelog`.

Phoenix 1.8.13 restores JavaScript socket reconnection after a tab resumes on Mobile Chrome 149 and later. [Issue #6804](https://github.com/phoenixframework/phoenix/issues/6804)

### Socket reconnection after a server close

Source batch: `changelog`.

Phoenix 1.8.4 fixes JavaScript socket reconnection after the server initiates a graceful close.

### WebSocket reconnection after close code 1000

Source batch: `2026-10-phoenixframework-phoenix-release-notes`.

Starting in Phoenix 1.8.16, WebSocket close code `1000` alone no longer suppresses automatic reconnection in the JavaScript client. Normal closures follow the client's usual reconnect rules. [PR #6880](https://github.com/phoenixframework/phoenix/pull/6880)

### JavaScript socket transport replacement

Source batch: `2026-09-phoenixframework-phoenix-release-notes`.

In Phoenix 1.8.15, an asynchronous close from a previous transport leaves its replacement in place. [Issue #6852](https://github.com/phoenixframework/phoenix/issues/6852)

### JavaScript transport errors

Source batch: `1.8.10`.

The Phoenix JavaScript client makes transport errors identifiable in application error handlers.

## Presence and endpoint broadcasts

### Presence dispatch in 1.8.2

Source batch: `1.8.0`.

Presence supports a custom dispatcher for `presence_diff` broadcasts.

### Presence keys in the JavaScript client

Source batch: `1.8.x`.

Starting in 1.8.9, the JavaScript Presence client accepts presence keys that match properties on `Object.prototype`.

### Endpoint broadcasts before startup

Source batch: `2026-11-phoenixframework-phoenix-release-notes`.

In Phoenix 1.8.17, `MyAppWeb.Endpoint.broadcast/3` works before the endpoint starts if its configured PubSub server is running. [Issue #6846](https://github.com/phoenixframework/phoenix/issues/6846)
