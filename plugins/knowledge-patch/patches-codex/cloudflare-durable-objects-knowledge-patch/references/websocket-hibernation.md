# WebSocket hibernation

## Connections, tags, and attachments

### Hibernatable WebSocket connection and tag limits

A Durable Object can accept up to 32,768 hibernatable WebSockets, with up to 10 tags of 256 characters each per socket. Use `getWebSockets(tag)` to select matching sockets, and use `getTags(ws)` only on sockets attached to this object with `acceptWebSocket()`, since it throws for unattached sockets.

```js
ctx.acceptWebSocket(server, ["room:lobby"]);
const lobbySockets = ctx.getWebSockets("room:lobby");
const tags = ctx.getTags(server);
```

### Per-connection attachments

`ws.serializeAttachment(value)` saves a structured-clone snapshot of up to 16,384 serialized bytes for the lifetime of the connection, including across hibernation. Call it again to save changes, handle `ws.deserializeAttachment()` returning `null` when no value has been saved, and keep only a storage key in the attachment if the data is larger or must outlive the connection.

```js
webSocketMessage(ws) {
  const state = ws.deserializeAttachment() ?? { messages: 0 };
  state.messages += 1;
  ws.serializeAttachment(state);
  ws.send(String(state.messages));
}
```

## Automatic responses and event timeouts

### Protocol Ping frames preserve hibernation

The runtime replies to WebSocket protocol Ping frames with Pong while the Durable Object stays hibernated. Control frames bypass `webSocketMessage()`.

### WebSocket auto-response limits and clearing

Set a single `WebSocketRequestResponsePair` for all hibernatable sockets on the object to answer matching messages without waking it, with up to 2,048 characters per string. Calling `setWebSocketAutoResponse()` with no argument clears the pair, while `getWebSocketAutoResponseTimestamp(ws)` continues to return that socket's last auto-response `Date`, or `null` if it has never sent one.

```js
ctx.setWebSocketAutoResponse(new WebSocketRequestResponsePair("ping", "pong"));
```

### Hibernatable WebSocket event timeouts

`ctx.setHibernatableWebSocketEventTimeout(ms)` caps the runtime of a WebSocket event in milliseconds, up to 604,800,000 ms (7 days). Pass `0` or omit the argument to clear the limit, after which `ctx.getHibernatableWebSocketEventTimeout()` returns `null`.

```js
ctx.setHibernatableWebSocketEventTimeout(5_000);
```

## Close handshakes and broadcasts

### WebSocket close replies depend on the compatibility flag

The `web_socket_auto_reply_to_close` flag is enabled by default from compatibility date `2026-04-07`, so the runtime replies to Close frames on hibernatable WebSockets. With the flag disabled, call `ws.close(code, reason)` in `webSocketClose()` to avoid abnormal closure (`1006`).

### Closing WebSockets can still be listed

`ctx.getWebSockets()` can include sockets in `CLOSING` after `ws.close()` while the close handshake is pending. For a broadcast, select sockets whose `readyState` is `WebSocket.OPEN`.

## Python upgrades and local support

### WebSocket upgrades in Python

Create the endpoints with `WebSocketPair.new().object_values()` and return the client through the Python `Response` constructor's `web_socket` argument. Hibernatable sockets use `self.ctx.acceptWebSocket(server)` and camel-case class handlers such as `webSocketMessage`, while standard sockets use `server.accept()` and pass callbacks wrapped with `pyodide.ffi.create_proxy()` to `addEventListener()`.

```python
from js import WebSocketPair
from workers import DurableObject, Response

class Echo(DurableObject):
    def __init__(self, ctx, env):
        super().__init__(ctx, env)
        self.ctx = ctx

    async def fetch(self, request):
        client, server = WebSocketPair.new().object_values()
        self.ctx.acceptWebSocket(server)
        return Response(None, status=101, web_socket=client)

    async def webSocketMessage(self, ws, message):
        ws.send(message)
```

### Local hibernation support

Local WebSocket hibernation requires Wrangler 3.13.2 or later and Miniflare 3.20231016.0 or later. Earlier versions deliver `webSocketMessage()` events while keeping the Durable Object in memory.
