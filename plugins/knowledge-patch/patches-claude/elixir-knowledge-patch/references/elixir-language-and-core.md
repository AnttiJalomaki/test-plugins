# Elixir Language and Core APIs

## Syntax and parser compatibility

### Uppercase sigil delimiters

Attribution: `1.17.0-changelog`.

Escaping the closing delimiter of an uppercase sigil is deprecated. Choose a delimiter absent from the content, as in `~S|a/b|`.

### Explicit steps in range patterns and guards

Attribution: `1.17.0-changelog`.

Implicit steps are deprecated in range patterns and when constructing ranges in guards. Write `left..right//step`, or use `left..right//_` in a pattern to match any step.

### Explicit descending Range.new steps

Attribution: `1.18.0`.

`Range.new/2` is deprecated for descending bounds that rely on an inferred step. Use `Range.new(5, 1, -1)` to explicitly construct a descending range.

### Recursive variables in patterns

Attribution: `1.18.0`.

The compiler rejects cycles between variables in the same pattern, including cycles that could match when all variables are equal. Rewrite `def same(x = y, y = z, z = x), do: x` as `def same(x = y, y = z, z), do: x` to retain the equality constraint.

### Mixed-script identifiers

Attribution: `1.18.0`.

Separate text from different scripts with underscores, as in `http_сервер` or `T_シャツ`. The parser also warns about bidirectionally confusable identifiers.

### Digits in uppercase sigil names

Attribution: `1.17.0-changelog`.

Uppercase sigil names can contain digits.

```elixir
defmodule VersionSigil do
  def sigil_V2(text, []), do: {:v2, text}
  def sample, do: ~V2"payload"
end
```

### Minimum and maximum in guards

Attribution: `1.19.0`.

`min/2` and `max/2` are now allowed in guards, so a clause can use `when is_number(x) and is_number(y) and min(x, y) > 0`.

### Unicode line breaks in source

Attribution: `1.19.0`.

Literal U+2028 and U+2029 in comments now raise, and the parser warns about unusual literal line breaks in strings. Write `"\u2028"` or `"\u2029"` to include those characters in a string.

### Raw carriage returns in source

Attribution: `1.20.0`.

The parser rejects literal carriage returns inside strings, inside comments, and immediately after `?`. Use the escaped forms `"\r"` or `?\r` for carriage-return values.

### Pinning bitstring sizes

Attribution: `1.20.0`.

Pin an already bound variable used as a segment size in a bitstring match.

```elixir
size = 8
<<byte::size(^size)>> = <<42>>
```

### Undefined variables in quoted code

Attribution: `1.19.0`.

`on_undefined_variable: :warn` is deprecated. Use parentheses for intended zero-arity calls instead of relying on the undefined-variable fallback.

### Parser errors for invalid Unicode

Attribution: `1.19.0`.

`Code.string_to_quoted/2` now returns an error tuple for invalid Unicode sequences, so handle them in the same branch as other parse errors.

## Macros, quoted code, and evaluation

### Require expansion and unused requires

Attribution: `1.20.0`.

`require MyMacros` still returns the module at runtime, but it no longer expands to a module literal. Put `require MyMacros` on its own line before calling `MyMacros.expand()`, and remove unused requires to clear the new compiler warning.

### Cursor parsing inside clauses

Attribution: `1.17.0-changelog`.

`Code.Fragment.container_cursor_to_quoted/2` can parse incomplete code with the cursor inside an anonymous function or a `rescue`, `catch`, `else`, or `after` clause.

### Macro environment tooling

Attribution: `1.17.0-changelog`.

`Macro.Env` adds `define_alias/4`, `define_import/4`, and `define_require/4` for tracking declarations, and `expand_alias/4`, `expand_import/5`, and `expand_require/6` for resolving them in language tooling.

### Source locations in quoted code

Attribution: `1.17.0-changelog`.

`quote` respects the `:line` option when `:file` is also set, so generated code can carry both parts of a source location.

### Defaults for unwritten persisted attributes

Attribution: `1.17.0-changelog`.

`Module.get_attribute/3` returns the supplied default when a persisted attribute has yet to be written.

### Root AST validation during unquoting

Attribution: `1.18.0`.

`unquote` and `unquote_splicing` validate root AST nodes during expansion, so malformed quoted terms fail earlier. Use `Macro.escape/1` to embed a runtime value that lacks a literal AST representation.

### Editor cursor context

Attribution: `1.18.0`.

`Code.Fragment.surround_context/2` reports capture arguments such as `&1` with a distinct `:capture_arg` entry. It also distinguishes keyword keys.

### Struct introspection in macros

Attribution: `1.18.0`.

Use `Macro.struct_info!(module, __CALLER__)` in a macro to obtain the field metadata returned by `module.__info__(:struct)`. `Macro.struct!/2` is soft-deprecated.

### Custom struct escaping

Attribution: `1.19`.

Define `__escape__/1` in a struct's module to control how `Macro.escape/1` turns a struct value into quoted AST.

### Debug callbacks for evaluated code

Attribution: `1.20.0`.

Pass the `:dbg_callback` option to a `Code` evaluation function such as `Code.eval_string/3` to customize how `dbg` behaves within that evaluation.

## Protocol definition and derivation

### Protocol-owned derivation

Attribution: `1.18.0`.

Define the optional `__deriving__/1` macro in the protocol when customizing `@derive`. The former `__deriving__/3` hook on the `Any` implementation is soft-deprecated.

### Undefined protocol implementation messages

Attribution: `1.18.0`.

Set `@undefined_impl_description` in a protocol to add context to the error raised when a value has no implementation.

### Defining structs alongside protocols

Attribution: `1.19.0`.

`defprotocol` blocks no longer allow `defstruct/1` or `defexception/1`. Move the struct or exception to a separate module.

## Calendars, durations, and timeouts

### Calendar duration shifts

Attribution: `1.17.0`.

`Date.shift/2` accepts calendar units such as `month: 2`, and `DateTime.shift/2` accounts for time-zone transitions. Each month shift can clamp the day to fit the target month, so two one-month shifts can yield a different date from a single two-month shift.

```elixir
Date.shift(~D[2016-01-31], month: 2)
# => ~D[2016-03-31]

~D[2016-01-31] |> Date.shift(month: 1) |> Date.shift(month: 1)
# => ~D[2016-03-29]
```

### Duration-based timeouts

Attribution: `1.17.0`.

`Kernel.to_timeout/1` converts a duration such as `hour: 1` to a timeout usable with process and GenServer APIs.

```elixir
Process.send_after(self(), :wake_up, to_timeout(hour: 1))
```

### Wider date year range

Attribution: `1.17.0-changelog`.

`Date` accepts years outside `-9999..9999`. For example, `Date.new(10_000, 1, 1)` constructs a date in year 10000.

### Calendar formatting callbacks

Attribution: `1.19.0`.

Name callbacks in `Calendar.strftime/3` can accept a second argument containing the original calendar value. For example, `Calendar.strftime(~D[2025-10-16], "%B", month_names: fn month, date -> "#{month}/#{date.year}" end)` returns `"10/2025"`.

### Gregorian day conversion with custom calendars

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

In Elixir 1.20.5, `Date.from_gregorian_days/2` passes a valid day fraction to non-ISO calendars.

### Repeated seconds in ISO 8601 durations

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

Elixir 1.20.5 rejects a fractional seconds component after a whole seconds component in `Duration.from_iso8601/1`. For example, `PT1S2.5S` is rejected.

### ISO 8601 duration input length

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

In Elixir 1.20.5, `Duration.from_iso8601/1` rejects inputs longer than 192 bytes.

## Strings, JSON, URIs, and regular expressions

### JSON encoding of map keys and calendar values

Attribution: `1.18.0`.

`JSON.encode!/1` converts integer and atom map keys to JSON strings, and Calendar types already implement `JSON.Encoder`. For example, `JSON.encode!(%{42 => true})` produces `~s({"42":true})`.

### UTF-8 byte slicing

Attribution: `1.17.0-changelog`.

`String.byte_slice/3` slices by byte offset and byte count and drops partial UTF-8 code points at the boundaries. For example, `String.byte_slice("aé", 0, 2)` returns `"a"`.

### Regex command-line options

Attribution: `1.19.0`.

Declare `switches: [pattern: :regex]` in `OptionParser.parse/2` to have it parse an option value as a regular expression.

### Embedding regular expressions

Attribution: `1.19.0`.

Use `Regex.to_embed/2` to get an embeddable representation of a regex for use inside another regex.

### Importing exported regexes

Attribution: `1.20.0`.

Use `Regex.import/1` to bring a regex defined with the uppercase `/E` modifier into Elixir's `Regex` API.

### URI port bounds

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

Elixir 1.18.6 and 1.20.5 enforce port bounds in `URI.parse/1` (CVE-2026-109821).

### JSON integer range

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

In Elixir 1.18.6 and 1.20.5, the JSON decoder raises when a JSON integer falls outside the float64 range (CVE-2026-115274).

### Regex match limits

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

In Elixir 1.20.5, reaching the regex engine's match limit raises `SystemLimitError`. Earlier versions reported no match in this case.

### Greek final sigma with the Armenian abbreviation mark

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

Elixir 1.20.5 treats U+055F as ignorable when `String.downcase/2` and `String.capitalize/2` determine whether a Greek sigma is word-final.

## Files and external commands

### Commands without standard I/O

Attribution: `1.17.0-changelog`.

Pass `use_stdio: false` to `System.cmd/3` or `System.shell/2` to run a command without using the child process's standard input and output for port communication.

### File copy conflict handlers

Attribution: `1.19.0`.

Give `File.cp/3` and `File.cp_r/3` a keyword option, as in `File.cp(source, destination, on_conflict: callback)`. Passing the callback directly as the third argument is deprecated.

### Raw file reads

Attribution: `1.20.0`.

Pass `[:raw]` to `File.read/2` to read in raw mode, as in `File.read("data.bin", [:raw])`.

### Recursive copies skip special files

Attribution: `1.20.0`.

`File.cp_r/3` skips devices and named pipes that previously caused an `:eio` error. It also preserves directory permissions.

### File stream argument order

Attribution: `1.20.0`.

Pass the line mode or byte count before the file modes, as in `File.stream!("events.log", :line, [:utf8])`. The order with modes second is hard-deprecated.

## Processes and supervisors

### GenServer status callback

Attribution: `1.17.0-changelog`.

Implement `format_status/1` in your GenServer to customize status reporting. The `format_status/2` callback is soft-deprecated.

### Runtime partition resizing

Attribution: `1.18.0`.

Use `PartitionSupervisor.resize!(:workers, 4)` to change the number of running partitions in `:workers`. The supervisor's initial partition count is its upper limit.

### Node startup options

Attribution: `1.19.0`.

Use the keyword-list form of `Node.start/2`. Passing the name domain and tick time as positional arguments is soft-deprecated.

### Via references for partition supervisors

Attribution: `1.20.0`.

`PartitionSupervisor.count_children/1` and `PartitionSupervisor.stop/3` now accept `{:via, module, term}` names.

### Registry lock timeouts

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

In Elixir 1.20.5, `Registry.lock/3` handles timeouts without crashing.

### Task stream timeout messages

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

Elixir 1.20.5 prevents `Task.async_stream/3` from leaving stray timeout messages.

## Inspection and collection callbacks

### Pretty-print limits

Attribution: `1.19.0`.

The inspect `limit` is now a single budget across the entire value, including nested containers. The default rises from 50 to 100.

### Omitting default struct fields in Inspect

Attribution: `1.19.0`.

Use `@derive {Inspect, optional: :all}` before `defstruct` to omit every field whose value equals its default.

### Inspect document grouping

Attribution: `1.19.0`.

Custom inspect documents can use optimistic or pessimistic groups in `Inspect.Algebra`. The `next_break_fits` API is soft-deprecated.

### Appending tuple elements

Attribution: `1.18.0`.

Replace deprecated `Tuple.append(tuple, item)` with `Tuple.insert_at(tuple, tuple_size(tuple), item)`.

### Enumerable slicing callbacks

Attribution: `1.18.0`.

When `Enumerable.slice/1` returns a slicing function, give it `start`, `length`, and `step` arguments so it can handle stepped slicing. Returning a two-argument slicing function is deprecated.

## EEx engines and comments

### EEx comment syntax

Attribution: `1.18.0`.

Replace `<%# ... %>` with `<%!-- ... --%>` for template comments. The old opener is hard-deprecated.

### EEx text callbacks

Attribution: `1.18.0`.

Custom EEx engines should implement `handle_text(state, metadata, text)` as `handle_text/3`. The two-argument callback is hard-deprecated.
