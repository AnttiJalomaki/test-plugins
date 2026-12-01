# Hono CLI

## Installation and documentation

### CLI installation

(hono-cli)

The `@hono/cli` package provides the `hono` executable.

```sh
npm i @hono/cli
```

### Documentation search

(hono-cli)

`hono search <query>` writes matching documentation URLs and site paths to stdout as JSON.

```sh
hono search "basic auth"
```

### Documentation as Markdown

(hono-cli)

Pass a Hono website path, including a path returned by `hono search`, to `hono docs` to write the page's Markdown to stdout.

```sh
hono docs /docs/middleware/builtin/basic-auth
```

## Requests and development servers

### In-process app requests

(hono-cli)

`hono request [file]` sends a request to a default-exported Hono app and writes the response status and body as JSON to stdout. The defaults are `src/index.ts` and `GET /`. Set the path with `-P`, the method with `-X`, and the body with `-d`.

```sh
hono request -P /api/users -X POST -d '{"name":"Alice"}' src/index.ts
```

### Serving with injected middleware

(hono-cli)

`hono serve [entry]` serves the app at `http://localhost:7070` by default. Repeat `--use` to apply multiple quoted middleware expressions at startup.

```sh
hono serve --use 'logger()' --use "serveStatic({ root: './public' })" src/index.ts
```

### Middleware-only servers

(hono-cli)

Omit the entry to serve an empty app that returns 404 unless middleware handles the request. `--use` also accepts functions that call helpers such as `proxy()`.

```sh
hono serve --use "serveStatic({ root: './public' })"
hono serve --use '(c) => proxy(`https://api.example.com${new URL(c.req.url).pathname}`)'
```

## Route builds

### App-specific route builds

(hono-cli)

`hono optimize src/index.ts` writes a deployable bundle to `dist/index.js` with a `PreparedRegExpRouter` precomputed for the app's routes.

```sh
hono optimize src/index.ts
wrangler deploy dist/index.js
```
