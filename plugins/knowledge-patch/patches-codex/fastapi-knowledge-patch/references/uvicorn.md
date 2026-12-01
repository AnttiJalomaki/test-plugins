# Uvicorn

## Runtime and launch configuration

### Python version requirements

Source: `uvicorn-release-history`.

Uvicorn 0.34.0 drops Python 3.8, 0.38.0 adds support for Python 3.14, and 0.40.0 raises the minimum to Python 3.10. [Python 3.8](https://github.com/Kludex/uvicorn/pull/2543) · [Python 3.14](https://github.com/Kludex/uvicorn/pull/2723) · [Python 3.9](https://github.com/Kludex/uvicorn/pull/2772)

### Application target from the environment

Source: `uvicorn-release-history`.

Starting in 0.24.0, `UVICORN_APP=package.main:app uvicorn` supplies the app import string through the environment and lets you omit the positional app argument. [Release change](https://github.com/Kludex/uvicorn/pull/2106)

### Importable HTTP, WebSocket, and loop implementations

Source: `uvicorn-release-history`.

Starting in 0.36.0, `--http` and `--ws` accept import strings for protocol classes, and `--loop` accepts an import string for a custom event-loop implementation. [Custom loops](https://github.com/Kludex/uvicorn/pull/2435) · [Import strings](https://github.com/Kludex/uvicorn/pull/2658)

```sh
uvicorn app:app --http mypackage.http:Protocol --ws mypackage.ws:Protocol --loop mypackage.loops:loop_factory
```

### Removal of programmatic event-loop setup

Source: `uvicorn-release-history`.

Uvicorn 0.36.1 raises an exception on calls to the removed `Config.setup_event_loop()`. Drop that call from embedded launchers and use `await server.serve()` when running inside an existing event loop. [Release change](https://github.com/Kludex/uvicorn/pull/2709)

### WebSockets Sans-I/O protocol

Source: `uvicorn-release-history`.

Uvicorn 0.35.0 adds a WebSocket backend based on the WebSockets Sans-I/O API. Select it with `uvicorn app:app --ws websockets-sansio`. [Release change](https://github.com/Kludex/uvicorn/pull/2540)

## Workers, reloads, and shutdown

### Staggered worker recycling

Source: `uvicorn-release-history`.

Uvicorn 0.41.0 adds `--limit-max-requests-jitter` to vary the request count at which each worker recycles. [Release change](https://github.com/Kludex/uvicorn/pull/2707)

```sh
uvicorn app:app --workers 4 --limit-max-requests 10000 --limit-max-requests-jitter 1000
```

### Worker health-check timeout

Source: `uvicorn-release-history`.

Since 0.37.0, use `uvicorn app:app --workers 4 --timeout-worker-healthcheck 10` to give each worker 10 seconds to answer a supervisor health check. [Release change](https://github.com/Kludex/uvicorn/pull/2711)

### Reload backend and directory selection

Source: `uvicorn-release-history`.

Uvicorn 0.33.0 removes WatchGod support, so use Watchfiles for glob-based reloading. Starting in 0.34.3, explicit directories such as `--reload-dir src` are used without automatically adding the working directory. [WatchGod removal](https://github.com/Kludex/uvicorn/pull/2536) · [Reload directory handling](https://github.com/Kludex/uvicorn/pull/2598)

### Programmatic reload delay

Source: `uvicorn-release-history`.

Since 0.18.3, `uvicorn.run()` and `Config` default to `reload_delay=0.25` and require a numeric delay when explicitly set. [Release change](https://github.com/Kludex/uvicorn/pull/1545)

### Lifespan shutdown on early exit

Source: `uvicorn-release-history`.

Uvicorn 0.41.0 runs lifespan shutdown when `should_exit` is set during startup, so lifespan cleanup can run when an embedded server is stopped while starting. [Release change](https://github.com/Kludex/uvicorn/pull/2812)

### Keyboard interrupts in programmatic runs

Source: `uvicorn-release-history`.

Uvicorn 0.30.3 suppresses `KeyboardInterrupt` in the CLI and `uvicorn.run()`. Put cleanup that wraps `uvicorn.run()` in `finally` so it runs when the server exits after an interrupt. [Release change](https://github.com/Kludex/uvicorn/pull/2384)

## Request scopes, state, and proxy addresses

### Unix socket addresses in ASGI scopes

Source: `uvicorn-release-history`.

Since 0.41.0, `scope["server"]` includes the Unix socket path for connections accepted over `--uds`. Middleware that formats server addresses needs to handle socket paths alongside TCP addresses. [Release change](https://github.com/Kludex/uvicorn/pull/2561)

### Context variables in ASGI request tasks

Source: `uvicorn-release-history`.

Starting in 0.39.0, Uvicorn starts ASGI request handling with an empty `contextvars.Context`. Set request-local variables during request handling and use lifespan state for resources shared from startup. [Release change](https://github.com/Kludex/uvicorn/pull/2742)

### Lifespan state in request scopes

Source: `uvicorn-release-history`.

Uvicorn adds support for ASGI lifespan state in 0.21.0. Use 0.21.1 or later to get fresh request state initialized from the lifespan state on every request. [Lifespan state](https://github.com/Kludex/uvicorn/pull/1818) · [Per-request reset](https://github.com/Kludex/uvicorn/pull/1903)

### Trusted proxy networks

Source: `uvicorn-release-history`.

Since 0.31.0, `ProxyHeadersMiddleware` accepts IPv4 and IPv6 CIDR ranges in its trusted-host list, for example `--forwarded-allow-ips '10.0.0.0/8,2001:db8::/32'`. An empty `X-Forwarded-For` header preserves the client address already in the scope. [Release notes](https://uvicorn.dev/release-notes/#0310-september-27-2024)

### Root prefix in the ASGI path

Source: `uvicorn-release-history`.

Since 0.26.0, `--root-path /api` contributes `/api` to the full ASGI `scope["path"]`. Middleware that needs the full path can read that field directly. [Release change](https://github.com/Kludex/uvicorn/pull/2213)

## WebSocket and HTTP protocol behavior

### Closing a WebSocket when the app returns

Source: `uvicorn-release-history`.

Starting in 0.39.0, Uvicorn sends a close frame when the ASGI app returns from an accepted WebSocket connection. [Release change](https://github.com/Kludex/uvicorn/pull/2769)

### WebSocket disconnect reasons

Source: `uvicorn-release-history`.

Starting in 0.30.2, ASGI `websocket.disconnect` events can carry `reason`. Use `event.get("reason", "")` when the app also runs on older versions. [Release change](https://github.com/Kludex/uvicorn/pull/2324)

### Server support for WebSocket denials

Source: `uvicorn-release-history`.

Uvicorn supports the WebSocket Denial Response ASGI extension starting in 0.25.0. Apps that send an HTTP response before accepting the socket can check for `websocket.http.response` in `scope.get("extensions", {})`. [Release change](https://github.com/Kludex/uvicorn/pull/1916)

### ASGI HTTP spec version and disconnect handling

Source: `uvicorn-release-history`.

Uvicorn 0.32.1 advertises ASGI spec version `"2.3"` in HTTP scopes, while 0.27.0 moved WebSocket scopes to `"2.4"`. Uvicorn 0.28.1 reverted raising from HTTP `send()` after disconnection, so watch for `http.disconnect` on `receive()` when you need to detect it. [HTTP spec version](https://github.com/Kludex/uvicorn/pull/2513) · [WebSocket spec version](https://github.com/Kludex/uvicorn/pull/2221) · [HTTP disconnect](https://github.com/Kludex/uvicorn/pull/2276)

### h11 buffer size for incomplete events

Source: `uvicorn-release-history`.

Uvicorn 0.18.0 adds a byte limit for buffering an incomplete h11 event. For example, use `uvicorn app:app --http h11 --h11-max-incomplete-event-size 32768` to allow up to 32 KiB. [Release change](https://github.com/Kludex/uvicorn/pull/1514)

## Logging

### In-memory logging configuration

Source: `uvicorn-release-history`.

Starting in 0.30.0, `uvicorn.run("app:app", log_config=config)` accepts a `ConfigParser` or a file-like object for INI logging configuration. [Release change](https://github.com/Kludex/uvicorn/pull/1976)
