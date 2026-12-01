# Validation and Testing

## Array key presence validation

Source: `2025-05`.

`['settings' => ['array', 'in_array_keys:email,sms']]` requires the array to contain at least one of the listed keys.

## Binary file response assertions

Source: `2026-03-laravel-12`.

HTTP test assertions support `BinaryFileResponse`, including responses produced by `response()->file($path)`.

## Capitalized validation placeholders

Source: `2025-10`.

Use `:Attribute` to capitalize the first letter of an attribute label in a validation message, as in `':Attribute is required.'`.

## Capturing frozen time in tests

Source: `2025-04`.

Assign `$time = $this->freezeTime()` in a test to capture the timestamp Laravel froze and reuse it in assertions.

## Compiled views in parallel tests

Source: `2026-01`.

Each parallel test process uses its own compiled views, which are cleaned up after the test run.

## Database assertions for multiple rows

Source: `2026-04`.

`assertDatabaseHas()`, `assertDatabaseMissing()`, `assertSoftDeleted()`, and `assertNotSoftDeleted()` accept array inputs for bulk checks.

## Date validation against the current time

Source: `2025-12`.

Use `Rule::date()->afterNow()` or `Rule::date()->beforeNow()` to compare a field with the current time during validation.

## Default enum values for request input

Source: `2025-05`.

Pass the fallback enum case as the third argument to `enum()`. For example, `$request->enum('status', OrderStatus::class, OrderStatus::Pending)` falls back to `Pending` when the input cannot resolve to a case.

## Defaults for fluent request input

Source: `2025-11`.

Pass a default as the second argument to `Request::fluent()`. For example, `$request->fluent('filters', ['sort' => 'created_at'])` wraps the default array in a `Fluent` object when `filters` is absent.

## Enums in JSON path assertions

Source: `2025-04`.

`$response->assertJsonPath('status', OrderStatus::Shipped)` compares the JSON value with the backed enum case’s value.

## Faked DNS validation

Source: `2026-07`.

Laravel 13.22 allows tests to fake DNS lookups made by validation rules, so assertions can use controlled DNS results.

## Fluent array size constraints

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, the fluent array rule supports size constraints. For example, use `Rule::array()->size(3)` to require an array with three elements.

## Fluent string validation

Source: `2026-03-laravel-12`.

Build a string validation rule with `Rule::string()->min(3)->max(100)` to apply length constraints in the same fluent chain.

## Form request error bags

Source: `13.0.0`.

Add `#[ErrorBag('profile')]` to a `FormRequest` class to send validation errors to the named bag.

## Inspecting reported exceptions in tests

Source: `2025-06`.

After calling `Exceptions::fake()` and exercising the code under test, use `Exceptions::reported()` to retrieve all exceptions captured by the fake.

## Literal asterisks in merged input

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.27, asterisks in keys are literal when merging request input or URI query parameters. Merging a key containing `*` updates that literal key.

## Literal values in database validation rules

Source: `2026-11-laravel-framework-release-notes`.

In 12.73 and 13.43, fluent `exists` and `unique` rules compare values in `where()` literally. For example, `Rule::exists('orders', 'id')->where('status', 'NULL')` matches the text `NULL`. Use `whereNull()` for an SQL null check.

## Multiple in-memory databases in tests

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

In 12.0, `RefreshDatabase` preserves in-memory SQLite databases separately for each test connection. List the connections in the test class's `$connectionsToTransact` property, for example `protected $connectionsToTransact = ['sqlite', 'audit'];`.

## Nested keys in request merging

Source: `12.0-upgrade`.

`mergeIfMissing()` now treats dotted keys as nested paths. The following fills `last_name` inside `user` only when that field is missing.

```php
$request->mergeIfMissing(['user.last_name' => 'Otwell']);
```

## Numeric keys in validation rules

Source: `12.0.0`.

The validator preserves integer keys at the top level of the rules array. For positional input, `[2 => 'required']` stays attached to input key `2`.

## Ordinal validation positions

Source: `2025-09`.

Use `:ordinal-position` in a validation message for an array item to render a position such as `1st` or `2nd`. For example, `'items.*.name.required' => 'Enter a name for the :ordinal-position item.'` uses ordinal formatting when the PHP `intl` extension is available.

## Parallel test cache prefixes

Source: `2026-02`.

Parallel test processes use separate cache prefixes, so the same key can be used independently by each worker. Tests can opt out of prefix isolation when workers need to share entries.

## Parallel test setup before migrations

Source: `2025-12`.

Register a callback with `ParallelTesting::setUpTestDatabaseBeforeMigrating()` in a service provider to prepare each parallel test database before migrations run. Use it for prerequisites such as enabling a database extension required by a migration.

## Password rules for HTML inputs

Source: `2026-05`.

Convert a `Password` validation rule to the string for an HTML password input's `passwordrules` attribute so compatible password generators can use its constraints.

## Password rules in validation arrays

Source: `2025-12`.

`['password' => [Password::required()]]` rejects a missing password. In a partial update, `['password' => [Password::sometimes()]]` skips password validation when the key is absent.

## Precognitive array wildcards

Source: `2026-01`.

A precognitive request can select array fields with a wildcard. Send `Precognition-Validate-Only: items.*.quantity` to request validation of the quantity fields across the array.

## Property matching in fake assertions

Source: `2026-10-laravel-framework-release-notes`.

In 13.35, fake assertions can match an object's properties using an array of expected values, such as `['orderId' => 42]`.

## Punycode subdomains in URL validation

Source: `2026-03-laravel-12`.

The `url` validation rule accepts Punycode-encoded subdomains such as `https://xn--bcher-kva.example.com`.

## Reading intervals from request data

Source: `2026-03-laravel-12`.

Use `$request->interval('duration')` to read duration input as a `CarbonInterval`.

## Repeated columns in database validation rules

Source: `2026-11-laravel-framework-release-notes`.

In 12.73 and 13.43, `exists` and `unique` rules retain multiple conditions on the same column. This applies to both fluent rule objects and string rules.

## Request::get() deprecation

Source: `2026-02`.

Use `$request->input('status')` for submitted input or `$request->query('status')` for query parameters. `Request::get()` is deprecated.

## Requiring multiple array values

Source: `2025-05`.

`['roles' => ['array', Rule::contains(['admin', 'editor'])]]` requires both values to appear in the array.

## Search prompt expectations in Artisan tests

Source: `2025-07`.

Use `$this->artisan('users:search')->expectsSearch('Find a user', 'Ada', ['Ada Lovelace'], 'Ada Lovelace')->assertExitCode(0)` to test a Laravel Prompts search by supplying the search text, available results, and selected answer.

## Strict boolean, numeric, and integer validation

Source: `2025-07`.

Use `boolean:strict` to accept only PHP booleans. Use `numeric:strict` to accept integers and floats while rejecting numeric strings.

Source: `2026-03-laravel-12`.

Use `Rule::numeric()->integer(strict: true)` to require a PHP integer and reject numeric strings and floats.

Source: `2026-10-laravel-framework-release-notes`.

In 13.37, `Rule::numeric(strict: true)` accepts PHP integers and floats and rejects numeric strings.

## Strict form requests and field names

Source: `2026-04`.

Call `FormRequest::failOnUnknownFields()` to reject input fields absent from the validation rules. `FormRequest::flushState()` clears the global setting between tests.

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.27 handles literal dots in input field names when checking for unknown fields. For example, `['settings\.mode' => ['string']]` declares a rule for a literal `settings.mode` field.

Source: `2026-10-laravel-framework-release-notes`.

In 13.35, strict form requests ignore `_token` and `_method` when checking for unknown fields. Forms can submit their CSRF token and method override without adding validation rules for those fields.

## Strict input access

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, `InteractsWithData` adds a `strict` flag for callers that need stricter type handling when retrieving input.

## String factories in tests

Source: `13.0-upgrade`.

Test teardown resets custom UUID, ULID, and random string factories on `Str`. Register the factories in each test or its setup hook.

## SVG opt-in for image validation

Source: `laravel-12-upgrade-guide`.

Laravel 12's `image` validation rule excludes SVG files by default. To accept SVG files alongside the other supported image formats, use `image:allow_svg` or pass `allowSvg: true` to the fluent rule.

```php
use Illuminate\Validation\Rules\File;

$rules = ['photo' => ['required', File::image(allowSvg: true)]];
```

## Testing trait lifecycle hooks

Source: `13.0.0`.

Mark methods in a testing trait with `#[Setup]` and `#[TearDown]` to run fixtures at the corresponding points in the test lifecycle.

## Testing with cached routes and config

Source: `2025-11`.

Apply `Illuminate\Foundation\Testing\WithCachedRoutes` or `Illuminate\Foundation\Testing\WithCachedConfig` to a test class to boot the test application with cached routes or configuration. `WithCachedConfig` also supports parallel test runs.

## Unit tests without application bootstrap

Source: `2026-04`.

Mark a test with `#[UnitTest]` to run it without booting the framework.

## Validating uploaded file encoding

Source: `2025-11`.

Add the `encoding` rule to validate the character encoding of an uploaded file. For example, `'import' => ['required', 'file', 'encoding:UTF-8']` requires a UTF-8 upload.

## Validation rules from JSON Schema

Source: `2026-11-laravel-framework-release-notes`.

In 12.73 and 13.43, pass a schema to `JsonSchema::rules($schema)` to derive rules for Laravel's validator. The 13.43 conversion supports the `exclusiveMinimum` and `exclusiveMaximum` keywords.

## Version-specific UUID validation

Source: `12.0.0`.

Pass a version to restrict the `uuid` rule, as in `['id' => 'uuid:7']`. Validation also recognizes UUIDv2 and the max UUID `ffffffff-ffff-ffff-ffff-ffffffffffff`.

## Wildcard exclusions from input trimming

Source: `2025-12`.

Pass wildcard field paths to the `TrimStrings` exclusions. In the middleware configuration callback in `bootstrap/app.php`, `$middleware->trimStrings(except: ['lines.*.text']);` preserves whitespace in every line's `text` field.
