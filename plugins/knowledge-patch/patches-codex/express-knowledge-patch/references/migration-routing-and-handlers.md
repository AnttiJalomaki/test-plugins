# Migration, Routing, and Handlers

## Migration tools

### Targeted migration codemods

(Source batch: `5.0-migration`.)

Pass a transform name to `@expressjs/codemod` to apply a specific migration. The available transforms include `v4-deprecated-signatures`, `pluralized-methods`, `req-param`, and `magic-redirect`.

```sh
npx @expressjs/codemod v4-deprecated-signatures
```

### Registry-based migration recipe

Run `@expressjs/v5-migration-recipe` through the Codemod CLI to apply the Express 5 migration transforms together. The registry also exposes individual transforms such as `@expressjs/sendfile-options` and `@expressjs/static-dotfiles`.

```sh
npx codemod@latest @expressjs/v5-migration-recipe
```

## Route registration and path syntax

### Route registration requires a path

(Source batch: `4.22.0`.)

HTTP method calls that register routes now throw when the path is omitted. Pass the path as the first argument when registering a route.

### Literal characters and quoted route parameters

(Source batch: `5.0-migration`.)

Escape literal `()[]?+!` in string paths. Use double quotes around parameter names that are outside JavaScript identifier syntax.

```js
app.get('/reports/summary\\(draft\\)', (req, res) => res.send('Draft'))
app.get('/reports/:"report-id"', (req, res) => res.send(req.params['report-id']))
```

### Named RegExp route captures in Express 4.20.0

Express 4.20.0 exposes named capture groups in RegExp routes by name on `req.params`.

```js
app.get(/^\/users\/(?<id>\d+)$/, (req, res) => {
  res.send(req.params.id)
})
```

## Parameter callbacks and objects

### Parameter callback registration

(Source batch: `5.0-migration`.)

Express 5 removes the function-only `router.param(fn)` overload that customized registration. Register callbacks by name, and use bare names such as `app.param('id', onId)` for route parameters written as `:id`.

### Parameter name arrays on routers

`router.param()` throws `TypeError: argument name must be a string` when passed an array of names. Register each name separately on a router, or pass an array to `app.param()` for application-level registration.

```js
router.param('id', loadParam)
router.param('page', loadParam)
```

### Parameter objects for string paths

String routes produce a null-prototype `req.params` object, while RegExp routes retain a standard object. Express 5 omits keys for unmatched optional parameters, including optional wildcards.

```js
app.get('/:file{.:ext}', (req, res) => {
  res.json({ hasExtension: Object.hasOwn(req.params, 'ext') })
  // GET /image returns {"hasExtension":false}
})
```

## Handler return values

### Native promises in handlers

(Source batch: `5.1.0`.)

The router deprecates non-native promises returned by route handlers and middleware. Use an `async` function or return a native `Promise`.
