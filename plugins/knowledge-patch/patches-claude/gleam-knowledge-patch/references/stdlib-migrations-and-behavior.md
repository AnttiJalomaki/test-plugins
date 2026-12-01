# Standard-library migrations and behavior

## Dynamic values and decoder migrations

### Migrate legacy decoders

Use `gleam/dynamic/decode` when upgrading code that used `dynamic.decodeN` combinators. The new module arrived in v0.50.0, gained its own error type in v0.51.0, and the legacy decoder API was removed in v0.60.0.

### Construct Dynamic values by type

Replace `dynamic.from` calls with the constructor for the input type. v0.60.0 added `dynamic.array`, `bit_array`, `bool`, `float`, `int`, `list`, `nil`, `properties`, and `string`, and v0.61.0 removed `dynamic.from`.

### Dynamic classification of tuples and arrays

From v0.60.0, `dynamic.classify` reports `"Array"` for Erlang tuples and JavaScript arrays. Update checks that match the old category name `"Tuple"`.

## Removed helpers and replacement modules

### Integer ranges move to the int module

v0.69.0 introduced `int.range` and deprecated `list.range`. v0.71.0 removed `list.range`.

### Removed result helpers

Use `result.try` for code that called `result.then`, which was removed along with `result.unwrap_both` in v0.68.0. Use `result.replace_error(value, Nil)` to migrate `result.nil_error` calls from before v0.52.0.

### Removed integer digit conversions

v0.68.0 removed both `int.digits` and `int.undigits`.

### Removed function helpers

v0.52.0 removed `function.compose`, `function.constant`, and the `function.apply*` and `function.curry*` families. v0.68.0 removed `function.tap`.

### Removed list helpers

Use `list.flatten` to concatenate a list of lists after the removal of `list.concat` in v0.52.0. v0.58.0 removed `list.pop` and `list.pop_map`, and v0.38.0 removed `list.at`.

### Iterator, queue, and regex packages

v0.50.0 removed `gleam/iterator`, `gleam/queue`, and `gleam/regex` from the standard library. The replacements are the `gleam_yielder`, `gleam_deque`, and `gleam_regexp` packages, respectively.

### Builder modules move to tree modules

Use `gleam/string_tree` and `gleam/bytes_tree` in place of the old builder modules. v0.48.0 removed `gleam/string_builder` and `gleam/bytes_builder`.

### Dictionary upserts

Use `dict.upsert` when migrating calls to the original `dict.update`. The latter was deprecated in v0.39.0 and removed in v0.40.0.

## Decoder paths and failures

### Decoder indexing into lists

From v0.56.0, numeric paths in `gleam/dynamic/decode` can address the first eight list elements, at indices 0 through 7.

### Label the expected value in decoder failures

v0.67.0 added the `expected:` label to `decode.failure`. Supply a placeholder of the decoded type and a description of the expected input.

```gleam
import gleam/dynamic/decode

pub fn invalid_status() -> decode.Decoder(String) {
  decode.failure("unknown", expected: "a valid status")
}
```

### Dictionary keys in decoder error paths

Starting with v0.70.0, an error path from `decode.dict` uses the key itself when the key is a `String`, `Float`, or `Int`.

## List callback order, sorting, and sampling

### Indexed list mapping argument order

Since v0.34.0, the callback passed to `list.index_map` receives the element first and the index second.

```gleam
import gleam/list

pub fn numbered(values: List(String)) -> List(#(Int, String)) {
  list.index_map(values, fn(value, index) { #(index, value) })
}
```

### Stable list sorting

Since v0.25.0, `list.sort` preserves the input order of elements that compare equal. This lets a later sort retain the ordering from an earlier sort within tied groups.

### Sampling list entries without replacement

From v0.61.0, `list.sample` selects each input entry at most once.

## Bit arrays and padding

### Compiler requirement and JavaScript bit arrays

Gleam stdlib v0.57.0 requires Gleam 1.9.0 or later. Starting with that stdlib release, functions in `gleam/bit_array` accept unaligned bit arrays on JavaScript.

### Zero padding of partial bytes

Starting with v0.45.0, the Base64, URL-safe Base64, and Base16 encoders in `gleam/bit_array` zero-pad a partial byte before encoding. Adding an unaligned bit array to a `BytesTree` also pads it, and `bit_array.pad_to_bytes` applies the padding explicitly.

## URI and string behavior

### Plus signs in URI components and queries

`uri.percent_decode` preserves literal `+`, including on JavaScript since v0.40.0. For query parameters, `uri.query_to_string` escapes literal plus signs from v0.68.0, and `uri.parse_query` decodes every unescaped plus as a space on JavaScript from v1.0.1.

### Splitting into graphemes

Since v0.25.0, passing an empty separator to `string.split` splits into graphemes. For example, `string.split("a\u{0301}b", "")` returns `["a\u{0301}", "b"]`.

## Integer conversion failures

### Invalid integer bases use Nil

v0.40.0 replaced the `InvalidBase` error with `Nil` in the `int` module. When migrating `int.to_base_string` calls, match `Error(Nil)` for an invalid base.
