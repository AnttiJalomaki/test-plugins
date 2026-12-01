# Operations and Release Behavior

## Installation and support policy

### Initial npm distribution tag

(Source batch: `5.0.0`.)

Express 5.0.0 was published under npm’s `next` dist-tag. To install this specific release, pin the version explicitly.

```sh
npm install express@5.0.0
```

### Default npm install and v4 maintenance

(Source batch: `5.1.0`.)

Express 5.1.0 moved to npm’s `latest` tag, so `npm install express` began installing v5 and `npm install express@4` selects the v4 line. The release plan moved v4 into `MAINTENANCE` on April 1, 2025, with end of life proposed for no earlier than October 1, 2026.

### Major-version support phases

(Source batch: `5.1.0`.)

Under the proposed support policy, a new major spends at least three months in `CURRENT` before it can move to `ACTIVE` and hold npm’s `latest` tag for at least 12 months. When a new major becomes `ACTIVE`, the previous major enters `MAINTENANCE` for 12 months of security patches and high-priority fixes.

## Startup and diagnostics

### Listen errors reach the callback

(Source batch: `5.0-migration`.)

Express 5 passes server startup errors such as `EADDRINUSE` to the supplied `app.listen()` callback. Check the error before reporting that the server is listening.

```js
app.listen(8080, (error) => {
  if (error) {
    console.error(error)
    process.exitCode = 1
    return
  }
  console.log('Listening on port 8080')
})
```

### Router debug namespaces

(Source batch: `5.0-migration`.)

The router logs leave the `express:*` namespace in Express 5. In 5.1 and later, enable `router` for the base logger and `router:*` for its layer and route loggers.

```sh
DEBUG=express:*,router,router:* node index.js
```

### Default error logging (unreleased)

The default error handler logs the full error object, preserving details such as `Error.cause` and custom error properties in the logs.

## Package contents

### Release history omitted from the npm package

(Source batch: `5.2.0`.)

The published npm package no longer includes `History.md`. Use the release notes if you previously read the history from the installed package.
