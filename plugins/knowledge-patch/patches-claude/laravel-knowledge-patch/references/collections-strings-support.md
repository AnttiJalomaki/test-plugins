# Collections, Strings, Support APIs, and JSON Schema

## AI SDK agents, images, and audio

Source: `13.0.0`.

Call `make()->prompt()` on an application agent and cast the response to a string to get its generated text. Use `\Laravel\Ai\Image::of($prompt)->generate()` for images and `\Laravel\Ai\Audio::of($text)->generate()` for spoken audio.

```php
use App\Ai\Agents\SalesCoach;

return (string) SalesCoach::make()->prompt('Analyze this sales transcript.');
```

Source: `laravel-13-release-notes`.

To read the raw image or audio content returned by the AI SDK's `generate()` call, use `$rawContent = (string) $response;`.

## Capitalization of initials

Source: `2026-07`.

In 12.64 and 13.20, use `str('ada lovelace')->initials(capitalize: false)` to preserve the input's capitalization.

## Carbon intervals for retry delays

Source: `2026-03-laravel-12`.

The `retry()` helper accepts a `CarbonInterval` for the delay between attempts. For example, `retry(3, $send, \Carbon\CarbonInterval::milliseconds(250))` sets a quarter-second delay.

## Case normalization

Source: `2026-05`.

Pass `normalize: true` to request normalization with `Str::studly()` or `Str::pascal()`, for example `Str::pascal('API_response', normalize: true)`.

## Chunking collections by consecutive values

Source: `2026-09-laravel-framework-release-notes`.

In 13.30, `chunkBy()` starts a new chunk each time the grouping value changes. For example, `collect(['open', 'open', 'closed', 'open'])->chunkBy(fn ($status) => $status)` produces three chunks.

## Closure conditions in `when()`

Source: `12.0.0`.

The `when()` helper evaluates a closure passed as its condition. `when(fn () => $count > 0, 'ready', 'empty')` selects the value based on the closure’s return value.

## Closure selectors in collection plucks

Source: `2025-07`.

`Collection::pluck()` accepts a closure as either selector. For example, `collect([['id' => 7, 'name' => 'Ada']])->pluck(fn ($row) => strtoupper($row['name']), 'id')` returns the collection `[7 => 'ADA']`.

## Depth-limited dot notation

Source: `2026-03-laravel-12`.

Pass `depth` to `Arr::dot()` to limit how far it descends when converting nested keys to dot notation. For example, use `Arr::dot($payload, depth: 1)` when deeper values should stay nested.

## Empty needles in `Str::containsAll()`

Source: `2026-07`.

`Str::containsAll($text, [])` returns `false` in 13.20. If an empty list means no filter in your application, handle it before calling the method.

## Enum collection keys

Source: `2025-08`.

`Collection::keyBy()` uses the value of a backed enum or the name of a pure enum when the key selector returns a case. For example, `$orders->keyBy('status')` works when `status` is an Eloquent enum cast.

## Enum translation replacements

Source: `2025-12`.

Pass enum cases directly as translation replacements. For a string-backed enum, `__('orders.status', ['status' => OrderStatus::Pending])` substitutes the case's backing value for `:status`.

## Global array helper conflicts

Source: `13.0-upgrade`.

On PHP versions below 8.5, `symfony/polyfill-php85` can define `array_first()` and `array_last()` before legacy helpers load. Use `\Illuminate\Support\Arr::first($items, fn ($item) => $item->active)` for the legacy callback-based lookup.

## Higher-order static collection calls

Source: `2025-06`.

Higher-order collection operations can call static methods on items that are class names. For example, `collect([OrderStatus::class, PaymentStatus::class])->map->cases()` returns the cases of each enum.

## Iterable Fluent objects

Source: `2025-07`.

`Illuminate\Support\Fluent` objects can be passed to parameters typed as `iterable`. A `foreach` loop yields the stored attribute keys and values.

## JSON Schema contract

Source: `2025-11`.

Type-hint `Illuminate\Contracts\JsonSchema\JsonSchema` when defining a schema against Laravel's schema builder. For example, a `schema(JsonSchema $schema): array` method can return `['name' => $schema->string()->required()]`.

## JSON Schema import and alternatives

Source: `2026-06`.

Illuminate JsonSchema can deserialize schemas from arrays in 12.62 and 13.14, and accepts a type union such as `{"type":["string","null"]}` in 12.62 and 13.15. Use `anyOf` for alternatives with different constraints starting in 13.16.

## JSON Schema property dependencies

Source: `2025-12`.

Laravel's JSON Schema builder supports property dependencies. Use a dependency when one field's presence makes another field required, such as a billing address when a payment method is supplied.

## JSON Schema unique array items

Source: `2026-02`.

Use `$schema->array()->uniqueItems()` to require distinct items in an array.

Source: `2026-11-laravel-framework-release-notes`.

In 12.74 and 13.43, `uniqueItems` compares scalar values strictly. A numeric `1` and a string `"1"` count as distinct array items.

## JSON serialization of URIs

Source: `2025-07`.

`Illuminate\Support\Uri` implements `JsonSerializable`. Including a URI in a JSON response now encodes it as the URI string.

## Lazy collection heartbeats

Source: `2025-08`.

Use `withHeartbeat()` to run a callback periodically while consuming a lazy collection. For example, `$orders->withHeartbeat(30, fn () => Log::info('Import running'))->each($importOrder);` checks for the next 30-second heartbeat as iteration advances.

## Lazy collection timeout callbacks

Source: `2025-09`.

Pass a callback as the second argument to `takeUntilTimeout()` to handle the deadline being reached during iteration. For example, `$rows->takeUntilTimeout(now()->addSeconds(30), fn () => Log::warning('Import timed out'))->each($importRow)` logs when consumption is cut short.

## Lazy exceptions in `throw_if()`

Source: `2025-10`.

Pass a closure as the exception argument to build the exception only when the condition is true.

```php
throw_if($order->isLocked(), fn () => new \RuntimeException("Order {$order->id} is locked."));
```

## Literal delimiters in translations

Source: `2026-01`.

Pluralized translation messages can contain literal square brackets and curly braces in their message text.

## Locale-aware number parsing and failures

Source: `2025-05`.

Use `Number::parseInt()` or `Number::parseFloat()` with the locale of the input. For example, `\Illuminate\Support\Number::parseFloat('1.234,5', locale: 'de')` returns `1234.5`.

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

Starting in 12.31, `Number::parseInt()` and `Number::parseFloat()` can return `false` on parsing failure. Check `=== false` so a valid zero still counts as a successful parse.

## Lottery denominators

Source: `2025-06`.

The `outOf` argument to `Lottery::odds()` must be greater than zero. A zero denominator now fails validation when constructing the lottery.

## Mismatched lengths in lazy collection combinations

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, iterating the result of `LazyCollection::combine()` throws `ValueError` if the keys and values have different lengths.

## Multiline string patterns

Source: `12.0.0`.

The `*` wildcard in `Str::is()` now spans line breaks. `Str::is('build-*', "build-first\nsecond")` returns `true`.

## Numeric multiples in JSON Schema

Source: `2026-02`.

Use `$schema->number()->multipleOf(0.25)` to constrain a number to increments of 0.25.

## Pluralization conditions after spaced separators

Source: `2026-11-laravel-framework-release-notes`.

In 12.74 and 13.43, `trans_choice()` recognizes conditions after a separator surrounded by spaces. For example, `{0} No reports | {1} One report | [2,*] :count reports` applies the explicit selectors for all three variants.

## Reindexing collection chunks

Source: `2025-03`.

Pass `false` as the second argument to `Collection::chunk()` to give each chunk consecutive numeric keys starting at zero. For example, `collect([10 => 'a', 20 => 'b'])->chunk(1, false)` yields two chunks, each keyed from zero.

## Sort direction enums

Source: `2026-04`.

Collections and `Arr` accept `SortDirection` enum cases for sort direction.

## Stepped lazy ranges

Source: `12.0.0`.

`LazyCollection::range(2, 8, 2)` yields `2`, `4`, `6`, and `8` using the third argument as the step.

## Typed array getters

Source: `2025-04`.

`Arr::array()`, `boolean()`, `float()`, `integer()`, and `string()` retrieve values with type checks. For example, `Arr::integer($options, 'retries', 3)` uses `3` when the key is missing and throws if the resolved value has the wrong type.

## Typed translation reads

Source: `2026-06`.

The translator provides typed accessors for callers that expect a particular result type, such as a string or an array.
