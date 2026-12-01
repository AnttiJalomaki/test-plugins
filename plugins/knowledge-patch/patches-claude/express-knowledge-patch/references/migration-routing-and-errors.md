# Migration, Routing, and Errors

## Apply migration transforms

The targeted migration tool accepts a transform name after
`@expressjs/codemod`. Available transforms include
`v4-deprecated-signatures`, `pluralized-methods`, `req-param`, and
`magic-redirect` (migration guidance: `5.0-migration`).

```sh
npx @expressjs/codemod v4-deprecated-signatures
```

To apply the Express 5 migration transforms together, run
`@expressjs/v5-migration-recipe` through the Codemod CLI. The registry also
exposes individual transforms such as `@expressjs/sendfile-options` and
`@expressjs/static-dotfiles`.

```sh
npx codemod@latest @expressjs/v5-migration-recipe
```

## Register parameter callbacks

Express 5 removes the function-only `router.param(fn)` overload that
customized registration. Register callbacks by name. Use bare names such as
`app.param('id', onId)` for route parameters written as `:id`
(`5.0-migration`).

`router.param()` throws `TypeError: argument name must be a string` when
passed an array of names. Register each name separately on a router, or pass
an array to `app.param()` for application-level registration.

```js
router.param('id', loadParam)
router.param('page', loadParam)
```

## Write string route paths

Escape literal `()[]?+!` in string paths. Use double quotes around parameter
names that are outside JavaScript identifier syntax (`5.0-migration`).

```js
app.get('/reports/summary\\(draft\\)', (req, res) => res.send('Draft'))
app.get('/reports/:"report-id"', (req, res) => res.send(req.params['report-id']))
```

String routes produce a null-prototype `req.params` object, while RegExp
routes retain a standard object. Express 5 omits keys for unmatched optional
parameters, including optional wildcards.

```js
app.get('/:file{.:ext}', (req, res) => {
  res.json({ hasExtension: Object.hasOwn(req.params, 'ext') })
  // GET /image returns {"hasExtension":false}
})
```

## Supply the route path

In Express 4.22.0, HTTP method calls that register routes now throw when the
path is omitted. Pass the path as the first argument when registering a route.

## Read named RegExp captures

Express 4.20.0 exposes named capture groups in RegExp routes by name on
`req.params`.

```js
app.get(/^\/users\/(?<id>\d+)$/, (req, res) => {
  res.send(req.params.id)
})
```

## Return native promises

In Express 5.1.0, the router deprecates non-native promises returned by route
handlers and middleware. Use an `async` function or return a native `Promise`.

## Default error logging (unreleased)

The default error handler logs the full error object, preserving details such
as `Error.cause` and custom error properties in the logs.
