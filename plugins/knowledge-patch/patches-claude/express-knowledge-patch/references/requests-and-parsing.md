# Requests and Parsing

## Register body parsers separately

The `body-parser` dependency removes the `bodyParser()` middleware that
parsed both JSON and URL-encoded bodies (Express 5.0.0). Register the two
parsers separately if the application accepts both formats.

```js
app.use(express.json())
app.use(express.urlencoded({ extended: false }))
```

## Set the URL-encoded nesting limit

In Express 5.0.0, the URL-encoded body parser defaults to a maximum nesting
depth of 32. Set `depth` to change the limit for nested forms parsed with
`extended: true`.

```js
app.use(express.urlencoded({ extended: true, depth: 16 }))
```

Express 4.20.0 changes the default URL-encoded form nesting limit from
unlimited to 32. If an Express 4 application expects deeper nesting, set
`depth` on `express.urlencoded({ extended: true, depth: 64 })`.

## Restore extended query parsing behavior

Express 4.22.0 introduced a breaking change in the extended query parser
that 4.22.1 fully reverted. Use 4.22.1 or later to retain the previous parser
behavior when upgrading within Express 4.x. The associated CVE-2024-51999 was
rejected.

Express 5.2.0 introduced a breaking change for apps that set
`app.set('query parser', 'extended')`. Upgrade to 5.2.1 to restore the prior
parsing behavior.

## Parse query arrays

Express 4.22.2 restores parsing of more than 20 repeated values for a key as
an array in `req.query`. Indexed keys such as `a[0]` now support up to 1000
array items, up from 20 (covered by `4.22.0` guidance).

Express 5.3.0 upgrades to `qs` `^6.16.0`, which enforces `arrayLimit` on
comma-separated values when comma parsing is enabled
(`2026-10-express-release-notes`).

## Validate body parser limits (unreleased)

Starting with `body-parser` 2.3.0, an invalid `limit` value throws when the
middleware initializes. Supply a valid byte count or size string when
configuring request size limits.
