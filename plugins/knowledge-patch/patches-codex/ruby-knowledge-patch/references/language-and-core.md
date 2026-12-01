# Language and Core Behavior

## Mutation, syntax, and reflection

### Mutable string literals

Since 3.4.0.

Mutating a literal in a file without a `frozen_string_literal` directive can warn with `-W:deprecated` or `Warning[:deprecated] = true`. Use unary `+`, as in `buffer = +"data"`, to obtain a mutable string without the warning, or run with `--disable-frozen-string-literal` to restore the previous default.

### Mutating strings from symbols

Since 3.4.0.

Changing a string returned by `Symbol#to_s` can warn with `-W:deprecated` or `Warning[:deprecated] = true`. Use `symbol.to_s.dup` for a mutable copy, since a future Ruby version will freeze the returned string.

### Index assignment restrictions

Since 3.4.0.

Bracket assignment rejects keyword arguments and block arguments such as `obj[0, mode: :fast] = 2` and `obj[0, &callback] = 2`. If a custom setter accepts either, call it explicitly with `obj.[]=(0, 2, mode: :fast, &callback)` as appropriate.

### Reserved `::Ruby` namespace

Since 3.4.0.

Defining the top-level constant `Ruby` emits a warning when `Warning[:deprecated]` is enabled.

### Nil splat

Since 4.0.0.

`*nil` expands to zero elements without dispatching `nil.to_a`. A custom implementation of `nil.to_a` therefore has no effect on a splat of `nil`.

### Implicit block parameter reflection

Since 4.0.0.

`Binding#local_variables` omits numbered block parameters, and the ordinary local-variable get, set, and defined checks reject them. Use `implicit_parameters`, `implicit_parameter_get`, and `implicit_parameter_defined?` on the binding to inspect numbered parameters and `it`.

### Anonymous optional proc parameters

Since 4.0.0.

`Proc#parameters` reports an anonymous optional parameter as `[:opt]`. Reflection code that expects `[:opt, nil]` needs to accept the shorter entry.

### Object IDs and process status

Since 4.0.0.

`ObjectSpace._id2ref` is deprecated. `Process::Status#&` and `Process::Status#>>` are removed.

### Leading logical operators

Since 4.0.0.

A line beginning with `&&`, `||`, `and`, or `or` continues the preceding expression.

```ruby
if File.file?("config.rb")
  && File.readable?("config.rb")
  puts "Configuration is readable"
end
```

### Singleton method lookup

Since 3.4.0.

`object.singleton_method(:name)` now finds methods from modules included in or prepended to the object's singleton class, including methods added through `object.extend(mod)`.

### Selective object inspection

Since 4.0.0.

The default `Kernel#inspect` uses `instance_variables_to_inspect` when the object defines it. A class can show just `@host` with `private def instance_variables_to_inspect = [:@host]`.

### Proc equality

From `2026-11-ruby-release-notes`.

Ruby 4.0.10 fixes false negatives in `Proc#==` for procs created from the same lexical block.

### Refined initializers

From `2026-11-ruby-release-notes`.

`Class#new` uses the class's ordinary initializer when a refinement defines `initialize`.

### Retrying after a class definition

From `2026-11-ruby-release-notes`.

The `parse.y` parser accepts `retry` inside a `rescue` clause after a nested class or singleton-class definition.

## Strings, encodings, and regular expressions

### Regexp and String security fixes

From `2026-11-ruby-release-notes`.

Upgrade Ruby 4.0 installations to 4.0.10 or later for seven security fixes covering string case conversion and regexp compilation, matching, and `Regexp#to_s`. [Ruby security advisory](https://www.ruby-lang.org/en/news/2026/11/18/multiple-vulnerabilities-in-regexp-and-string/)

### Byte-wise string append

Since 3.4.0.

`String#append_as_bytes` concatenates its arguments without encoding validation or conversion. For example, `buffer.append_as_bytes(header, payload)` appends both strings as raw bytes.

### String trim selectors

Since 4.0.0.

`strip`, `lstrip`, `rstrip`, and their bang variants accept selectors for which characters to trim, as in `"__name__".strip("_")`.

### Unicode version

Since 4.0.0.

String and Regexp use Unicode 17.0.0 and Emoji 17.0 data, which can change character and property matches.

### UTF-32 validation

From `2026-11-ruby-release-notes`.

Ruby 4.0.10 rejects UTF-32 code units whose most significant byte is `0x80` or greater. `String#valid_encoding?` can now return `false` for these inputs.

### Transcoding buffers

From `2026-11-ruby-release-notes`.

`Encoding::Converter#primitive_convert` now requires distinct source and destination buffers if both are strings.

### Regexp capture counts

From `2026-11-ruby-release-notes`.

Ruby 4.0.10 fixes a bug where matching the same regexp against strings in different encodings could change the number of capture groups.

### Regexp searches with `.*`

From `2026-11-ruby-release-notes`.

`String#rindex` now finds matches for patterns that begin with `.*` in multiline mode. Regexp searches also recover matches when an assertion precedes the leading `.*`.

## Numbers, ranges, arrays, and iteration

### Exact large powers

Since 3.4.0.

`Integer#**` preserves large integer results, and `Rational#**` preserves rational results when the numerator is large. Extremely large results can raise an exception.

### Decimal strings with a trailing point

Since 3.4.0.

`Float("1.")` now returns `1.0`. `Float("1.E-1")` and `"1.E-1".to_f` both return `0.1`, preserving the exponent when the fractional digits are omitted.

### Range stepping and size

Since 3.4.0.

`Range#step` advances with `+` for nonnumeric values as well, so a time range can step by seconds. `Range#size` raises `TypeError` for a non-iterable range.

```ruby
(Time.utc(2024, 12, 25)..).step(86_400).take(2)
```

### Unbounded range operations

Since 4.0.0.

`Range#to_set` checks the range's size before materializing it, guarding against endless ranges. `Range#overlap?` now handles unbounded ranges.

### Sized enumerators from `produce`

Since 4.0.0.

`Enumerator.produce` accepts `size:` as an integer, `Float::INFINITY`, a callable, or `nil` for unknown size. The default is `Float::INFINITY`, and the block still controls when iteration stops, as in `Enumerator.produce(1, size: 1) { raise StopIteration }`.

### Lazy indexing after `take(0)`

From `2026-11-ruby-release-notes`.

In Ruby 4.0.10, `[1, 2].lazy.take(0).each_with_index.force` returns `[]`. The indexing step now honors the zero-element limit.

### Array search arity

From `2026-11-ruby-release-notes`.

Ruby 4.0.10 fixes the arity regression affecting `Array#find` and `Array#rfind` across Ruby 3 and 4. Check version-specific assumptions in code that branches on either method's reported arity. [Bug #22470](https://bugs.ruby-lang.org/issues/22470)

### Freezing an array during `fill`

From `2026-11-ruby-release-notes`.

`Array#fill` now raises `FrozenError` if its block freezes the receiver before `fill` writes the block's return value.

### Packing into a buffer

From `2026-11-ruby-release-notes`.

Use a separate `buffer:` for `Array#pack` when a string in the input would otherwise be packed into itself.
