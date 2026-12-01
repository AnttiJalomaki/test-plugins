# Requests, Middleware, and Rendering

## Body parser configuration

### Combined body parser removed

(Source batch: `5.0.0`.)

The `body-parser` dependency removes the `bodyParser()` middleware that parsed both JSON and URL-encoded bodies. Register the two parsers separately if the application accepts both formats.

```js
app.use(express.json())
app.use(express.urlencoded({ extended: false }))
```

### URL-encoded form nesting limit

(Source batch: `5.0.0`.)

The URL-encoded body parser defaults to a maximum nesting depth of 32. Express 4.20.0 changed this default from unlimited to 32. Set `depth` to change the limit for nested forms parsed with `extended: true`.

```js
app.use(express.urlencoded({ extended: true, depth: 16 }))
```

Set `depth` on `express.urlencoded({ extended: true, depth: 64 })` if an Express 4 application expects deeper nesting.

### Body parser limit validation (unreleased)

Starting with `body-parser` 2.3.0, an invalid `limit` value throws when the middleware initializes. Supply a valid byte count or size string when configuring request size limits.

## Query parser behavior and array limits

### Extended query parser rollback in 4.22.1

(Source batch: `4.22.0`.)

Express 4.22.0 introduced a breaking change in the extended query parser that 4.22.1 fully reverted. Use 4.22.1 or later to retain the previous parser behavior when upgrading within Express 4.x. The associated CVE-2024-51999 was rejected.

### Extended query parser rollback in 5.2.1

(Source batch: `5.2.0`.)

Express 5.2.0 introduced a breaking change for apps that set `app.set('query parser', 'extended')`. Upgrade to 5.2.1 to restore the prior parsing behavior.

### Query arrays with more than 20 items in 4.22.2

(Source batch: `4.22.0`.)

Express 4.22.2 restores parsing of more than 20 repeated values for a key as an array in `req.query`. Indexed keys such as `a[0]` now support up to 1000 array items, up from 20.

### Array limits in comma-separated query values

(Source batch: `2026-10-express-release-notes`.)

Express 5.3.0 upgrades to `qs` `^6.16.0`, which enforces `arrayLimit` on comma-separated values when comma parsing is enabled.

## Rendering callbacks and locals

### Asynchronous view rendering

(Source batch: `5.0-migration`.)

Express 5 defers rendering callbacks even when the view engine completes synchronously. Code that needs the rendered output must wait for the callback.

### Null render options (unreleased)

`app.render('index', null, callback)` resolves locals the same way as a call with omitted options or an empty options object.
