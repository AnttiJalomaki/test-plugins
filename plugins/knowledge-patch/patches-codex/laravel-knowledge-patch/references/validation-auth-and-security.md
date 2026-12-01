# Validation, Authentication, and Security

## Authentication, password resets, and policies

### Database password reset token expiry

(`12.0-upgrade`)

The `Illuminate\Auth\Passwords\DatabaseTokenRepository` constructor now takes `$expires` in seconds. If you instantiate it directly, pass `3600` for a one-hour lifetime.

### Nested policy discovery

(`12.0.0`)

Automatic policy discovery recognizes parallel namespaces under `Models` and `Policies`. A policy at `App\Policies\Admin\PostPolicy` can be discovered for `App\Models\Admin\Post`.

### Bcrypt input length

(`12.0.0`)

Set `hashing.bcrypt.limit` to `72` to make the bcrypt hasher reject inputs over 72 bytes when creating a hash.

### Passport installer version

(`2025-05`)

`php artisan install:api --passport` installs Passport 13.x.

### Cache password reset prefix removal

(`2025-07`)

Cache-backed password brokers no longer use the broker's `prefix` option. Set the broker's `store` option to a dedicated cache store to isolate reset tokens from other cache entries.

### Session regeneration on login

(`2025-10`)

`Auth::login($user)` regenerates the session ID and CSRF token when using the session guard. A client that submits the previous CSRF token after login must refresh it.

### Remember-me payloads and password changes

(`2026-01`)

The remember-me cookie stores a message authentication code derived from the user's password hash. Custom guards that read the cookie payload need to account for the new field format.

(`laravel-12.0.0-framework-changelog-12-part-001`)

Starting in 12.69, the session guard verifies the remember-me cookie against the current password hash before authenticating the user. A password change invalidates previously issued remember-me cookies.

### Email verification contract

(`13.0-upgrade`)

Custom implementations of `Illuminate\Contracts\Auth\MustVerifyEmail` must add `markEmailAsUnverified()`.

### Password reset email subject

(`13.0-upgrade`)

The default subject is now `Reset your password`. Update assertions and translation overrides that refer to `Reset Password Notification`.

## Request forgery and signed URLs

### Callback exclusions for signed URLs

(`12.0.0`)

`hasValidSignatureWhileIgnoring()` accepts a closure that receives each query parameter name. Return `true` for parameters that should be excluded from signature validation.

```php
$request->hasValidSignatureWhileIgnoring(fn (string $key) => str_starts_with($key, 'utm_'));
```

### Request forgery middleware and token verification

(`13.0-upgrade`)

`Illuminate\Foundation\Http\Middleware\PreventRequestForgery` uses `Sec-Fetch-Site` to verify the request origin. Update exclusions for the deprecated `VerifyCsrfToken` and `ValidateCsrfToken` aliases to `->withoutMiddleware([PreventRequestForgery::class])` and use `preventRequestForgery()` for middleware configuration.

(`laravel-13-release-notes`)

With `PreventRequestForgery`, clients that rely on token-based CSRF verification can continue sending their CSRF tokens.

## Rate limiting

### Response-based rate limits and Redis throttling

(`2025-09`)

Attach `after()` to a rate limit to count a request only when its response matches a predicate. Apply the limiter below with `throttle:missing-orders` to count only 404 responses.

```php
RateLimiter::for('missing-orders', function ($request) {
    return Limit::perMinute(10)
        ->by($request->ip())
        ->after(fn ($response) => $response->getStatusCode() === 404);
});
```

(`2026-03-laravel-12`)

The Redis throttle middleware honors a rate limit's `after()` predicate. A response that fails the predicate leaves the limit's request count unchanged.

### Distinct rate limit keys

(`laravel-13-framework-changelog-part-002`)

When a rate limiter returns several limits with distinct `by()` keys, `ThrottleRequests` applies each limit independently.

### Rate limiter expiry with custom increments

(`2026-04`)

Incrementing a rate limit counter by a custom amount preserves its expiry. The fix is also in Laravel 12.57.

## Strict form requests and precognition

### Precognitive array wildcards

(`2026-01`)

A precognitive request can select array fields with a wildcard. Send `Precognition-Validate-Only: items.*.quantity` to request validation of the quantity fields across the array.

### Form request error bags

(`13.0.0`)

Add `#[ErrorBag('profile')]` to a `FormRequest` class to send validation errors to the named bag.

### Strict form requests, literal dots, and framework fields

(`2026-04`)

Call `FormRequest::failOnUnknownFields()` to reject input fields absent from the validation rules. `FormRequest::flushState()` clears the global setting between tests.

(`laravel-13-framework-changelog-part-001`)

Laravel 13.27 handles literal dots in input field names when checking for unknown fields. For example, `['settings\.mode' => ['string']]` declares a rule for a literal `settings.mode` field.

(`2026-10-laravel-framework-release-notes`)

In 13.35, strict form requests ignore `_token` and `_method` when checking for unknown fields. Forms can submit their CSRF token and method override without adding validation rules for those fields.

## Scalar, array, and date validation

### Numeric keys in validation rules

(`12.0.0`)

The validator preserves integer keys at the top level of the rules array. For positional input, `[2 => 'required']` stays attached to input key `2`.

### Version-specific UUID validation

(`12.0.0`)

Pass a version to restrict the `uuid` rule, as in `['id' => 'uuid:7']`. Validation also recognizes UUIDv2 and the max UUID `ffffffff-ffff-ffff-ffff-ffffffffffff`.

### Array key presence validation

(`2025-05`)

`['settings' => ['array', 'in_array_keys:email,sms']]` requires the array to contain at least one of the listed keys.

### Requiring multiple array values

(`2025-05`)

`['roles' => ['array', Rule::contains(['admin', 'editor'])]]` requires both values to appear in the array.

### Strict boolean, numeric, and integer validation

(`2025-07`)

Use `boolean:strict` to accept only PHP booleans. Use `numeric:strict` to accept integers and floats while rejecting numeric strings.

(`2026-03-laravel-12`)

Use `Rule::numeric()->integer(strict: true)` to require a PHP integer and reject numeric strings and floats.

(`2026-10-laravel-framework-release-notes`)

In 13.37, `Rule::numeric(strict: true)` accepts PHP integers and floats and rejects numeric strings.

### Ordinal validation positions

(`2025-09`)

Use `:ordinal-position` in a validation message for an array item to render a position such as `1st` or `2nd`. For example, `'items.*.name.required' => 'Enter a name for the :ordinal-position item.'` uses ordinal formatting when the PHP `intl` extension is available.

### Capitalized validation placeholders

(`2025-10`)

Use `:Attribute` to capitalize the first letter of an attribute label in a validation message, as in `':Attribute is required.'`.

### Password rules in validation arrays

(`2025-12`)

`['password' => [Password::required()]]` rejects a missing password. In a partial update, `['password' => [Password::sometimes()]]` skips password validation when the key is absent.

### Date validation against the current time

(`2025-12`)

Use `Rule::date()->afterNow()` or `Rule::date()->beforeNow()` to compare a field with the current time during validation.

### Punycode subdomains in URL validation

(`2026-03-laravel-12`)

The `url` validation rule accepts Punycode-encoded subdomains such as `https://xn--bcher-kva.example.com`.

### Fluent string validation

(`2026-03-laravel-12`)

Build a string validation rule with `Rule::string()->min(3)->max(100)` to apply length constraints in the same fluent chain.

### Password rules for HTML inputs

(`2026-05`)

Convert a `Password` validation rule to the string for an HTML password input's `passwordrules` attribute so compatible password generators can use its constraints.

### Fluent array size constraints

(`2026-10-laravel-framework-release-notes`)

In 13.39, the fluent array rule supports size constraints. For example, use `Rule::array()->size(3)` to require an array with three elements.

## Uploaded file validation

### Validating uploaded file encoding

(`2025-11`)

Add the `encoding` rule to validate the character encoding of an uploaded file. For example, `'import' => ['required', 'file', 'encoding:UTF-8']` requires a UTF-8 upload.

### SVG opt-in for image validation

(`laravel-12-upgrade-guide`)

Laravel 12's `image` validation rule excludes SVG files by default. To accept SVG files alongside the other supported image formats, use `image:allow_svg` or pass `allowSvg: true` to the fluent rule.

```php
use Illuminate\Validation\Rules\File;

$rules = ['photo' => ['required', File::image(allowSvg: true)]];
```

## Database validation rules

### Literal values in database validation rules

(`2026-11-laravel-framework-release-notes`)

In 12.73 and 13.43, fluent `exists` and `unique` rules compare values in `where()` literally. For example, `Rule::exists('orders', 'id')->where('status', 'NULL')` matches the text `NULL`. Use `whereNull()` for an SQL null check.

### Repeated columns in database validation rules

(`2026-11-laravel-framework-release-notes`)

In 12.73 and 13.43, `exists` and `unique` rules retain multiple conditions on the same column. This applies to both fluent rule objects and string rules.

## JSON Schema

### JSON Schema contract

(`2025-11`)

Type-hint `Illuminate\Contracts\JsonSchema\JsonSchema` when defining a schema against Laravel's schema builder. For example, a `schema(JsonSchema $schema): array` method can return `['name' => $schema->string()->required()]`.

### JSON Schema property dependencies

(`2025-12`)

Laravel's JSON Schema builder supports property dependencies. Use a dependency when one field's presence makes another field required, such as a billing address when a payment method is supplied.

### Numeric multiples in JSON Schema

(`2026-02`)

Use `$schema->number()->multipleOf(0.25)` to constrain a number to increments of 0.25.

### JSON Schema unique items and strict scalar comparison

(`2026-02`)

Use `$schema->array()->uniqueItems()` to require distinct items in an array.

(`2026-11-laravel-framework-release-notes`)

In 12.74 and 13.43, `uniqueItems` compares scalar values strictly. A numeric `1` and a string `"1"` count as distinct array items.

### JSON Schema import and alternatives

(`2026-06`)

Illuminate JsonSchema can deserialize schemas from arrays in 12.62 and 13.14, and accepts a type union such as `{"type":["string","null"]}` in 12.62 and 13.15. Use `anyOf` for alternatives with different constraints starting in 13.16.

### Validation rules from JSON Schema

(`2026-11-laravel-framework-release-notes`)

In 12.73 and 13.43, pass a schema to `JsonSchema::rules($schema)` to derive rules for Laravel's validator. The 13.43 conversion supports the `exclusiveMinimum` and `exclusiveMaximum` keywords.

## Environment file encryption

### Readable encrypted environment files and ciphertext stability

(`2026-01`)

`php artisan env:encrypt --readable` leaves environment variable names visible in the encrypted file while encrypting their values.

(`2026-09-laravel-framework-release-notes`)

In 13.32, re-encrypting a readable environment file with the same key preserves the ciphertext for unchanged values.
