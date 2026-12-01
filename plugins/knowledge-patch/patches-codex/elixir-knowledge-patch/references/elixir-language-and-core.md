# Elixir Language and Core APIs

## Source syntax and parsing

### Uppercase sigil delimiters (1.17.0-changelog)

Escaping the closing delimiter of an uppercase sigil is deprecated. Choose a delimiter absent from the content, as in `~S|a/b|`.

### Explicit steps in range patterns and guards (1.17.0-changelog)

Implicit steps are deprecated in range patterns and when constructing ranges in guards. Write `left..right//step`, or use `left..right//_` in a pattern to match any step.

### Recursive variables in patterns (1.18.0)

The compiler rejects cycles between variables in the same pattern, including cycles that could match when all variables are equal. Rewrite `def same(x = y, y = z, z = x), do: x` as `def same(x = y, y = z, z), do: x` to retain the equality constraint.

### Mixed-script identifiers (1.18.0)

Separate text from different scripts with underscores, as in `http_сервер` or `T_シャツ`. The parser also warns about bidirectionally confusable identifiers.

### Unicode line breaks in source (1.19.0)

Literal U+2028 and U+2029 in comments now raise, and the parser warns about unusual literal line breaks in strings. Write `"\u2028"` or `"\u2029"` to include those characters in a string.

### Parser errors for invalid Unicode (1.19.0)

`Code.string_to_quoted/2` now returns an error tuple for invalid Unicode sequences, so handle them in the same branch as other parse errors.

### Raw carriage returns in source (1.20.0)

The parser rejects literal carriage returns inside strings, inside comments, and immediately after `?`. Use the escaped forms `"\r"` or `?\r` for carriage-return values.

### Pinning bitstring sizes (1.20.0)

Pin an already bound variable used as a segment size in a bitstring match.

```elixir
size = 8
<<byte::size(^size)>> = <<42>>
```

### Digits in uppercase sigil names (1.17.0-changelog)

Uppercase sigil names can contain digits.

```elixir
defmodule VersionSigil do
  def sigil_V2(text, []), do: {:v2, text}
  def sample, do: ~V2"payload"
end
```

## Macros, protocols, and evaluated code

### Require expansion and unused requires (1.20.0)

`require MyMacros` still returns the module at runtime, but it no longer expands to a module literal. Put `require MyMacros` on its own line before calling `MyMacros.expand()`, and remove unused requires to clear the new compiler warning.

### Root AST validation during unquoting (1.18.0)

`unquote` and `unquote_splicing` validate root AST nodes during expansion, so malformed quoted terms fail earlier. Use `Macro.escape/1` to embed a runtime value that lacks a literal AST representation.

### Source locations in quoted code (1.17.0-changelog)

`quote` respects the `:line` option when `:file` is also set, so generated code can carry both parts of a source location.

### Defaults for unwritten persisted attributes (1.17.0-changelog)

`Module.get_attribute/3` returns the supplied default when a persisted attribute has yet to be written.

### Struct introspection in macros (1.18.0)

Use `Macro.struct_info!(module, __CALLER__)` in a macro to obtain the field metadata returned by `module.__info__(:struct)`. `Macro.struct!/2` is soft-deprecated.

### Custom struct escaping (1.19)

Define `__escape__/1` in a struct's module to control how `Macro.escape/1` turns a struct value into quoted AST.

### Protocol-owned derivation (1.18.0)

Define the optional `__deriving__/1` macro in the protocol when customizing `@derive`. The former `__deriving__/3` hook on the `Any` implementation is soft-deprecated.

### Undefined protocol implementation messages (1.18.0)

Set `@undefined_impl_description` in a protocol to add context to the error raised when a value has no implementation.

### Defining structs alongside protocols (1.19.0)

`defprotocol` blocks no longer allow `defstruct/1` or `defexception/1`. Move the struct or exception to a separate module.

### Undefined variables in quoted code (1.19.0)

`on_undefined_variable: :warn` is deprecated. Use parentheses for intended zero-arity calls instead of relying on the undefined-variable fallback.

### Struct update checks (1.19.0)

Match the expected struct before using struct update syntax. The match also lets the compiler check the keys when you use map update syntax.

```elixir
def put_path(%URI{} = uri, path), do: %URI{uri | path: path}
```

### Debug callbacks for evaluated code (1.20.0)

Pass the `:dbg_callback` option to a `Code` evaluation function such as `Code.eval_string/3` to customize how `dbg` behaves within that evaluation.

## Template and collection callback migrations

### EEx comment syntax (1.18.0)

Replace `<%# ... %>` with `<%!-- ... --%>` for template comments. The old opener is hard-deprecated.

### EEx text callbacks (1.18.0)

Custom EEx engines should implement `handle_text(state, metadata, text)` as `handle_text/3`. The two-argument callback is hard-deprecated.

### Enumerable slicing callbacks (1.18.0)

When `Enumerable.slice/1` returns a slicing function, give it `start`, `length`, and `step` arguments so it can handle stepped slicing. Returning a two-argument slicing function is deprecated.

### Explicit descending Range.new steps (1.18.0)

`Range.new/2` is deprecated for descending bounds that rely on an inferred step. Use `Range.new(5, 1, -1)` to explicitly construct a descending range.

### Appending tuple elements (1.18.0)

Replace deprecated `Tuple.append(tuple, item)` with `Tuple.insert_at(tuple, tuple_size(tuple), item)`.

## Calendars, durations, and timeouts

### Calendar duration shifts (1.17.0)

`Date.shift/2` accepts calendar units such as `month: 2`, and `DateTime.shift/2` accounts for time-zone transitions. Each month shift can clamp the day to fit the target month, so two one-month shifts can yield a different date from a single two-month shift.

```elixir
Date.shift(~D[2016-01-31], month: 2)
# => ~D[2016-03-31]

~D[2016-01-31] |> Date.shift(month: 1) |> Date.shift(month: 1)
# => ~D[2016-03-29]
```

### Duration-based timeouts (1.17.0)

`Kernel.to_timeout/1` converts a duration such as `hour: 1` to a timeout usable with process and GenServer APIs.

```elixir
Process.send_after(self(), :wake_up, to_timeout(hour: 1))
```

### Wider date year range (1.17.0-changelog)

`Date` accepts years outside `-9999..9999`. For example, `Date.new(10_000, 1, 1)` constructs a date in year 10000.

### Calendar formatting callbacks (1.19.0)

Name callbacks in `Calendar.strftime/3` can accept a second argument containing the original calendar value. For example, `Calendar.strftime(~D[2025-10-16], "%B", month_names: fn month, date -> "#{month}/#{date.year}" end)` returns `"10/2025"`.

### Gregorian day conversion with custom calendars (2026-10-elixir-lang-elixir-release-notes)

In Elixir 1.20.5, `Date.from_gregorian_days/2` passes a valid day fraction to non-ISO calendars.

### ISO 8601 duration validation

(2026-10-elixir-lang-elixir-release-notes)

Elixir 1.20.5 rejects a fractional seconds component after a whole seconds component in `Duration.from_iso8601/1`. For example, `PT1S2.5S` is rejected.

(2026-10-elixir-lang-elixir-release-notes)

In Elixir 1.20.5, `Duration.from_iso8601/1` rejects inputs longer than 192 bytes.

## Strings, JSON, URIs, and regular expressions

### UTF-8 byte slicing (1.17.0-changelog)

`String.byte_slice/3` slices by byte offset and byte count and drops partial UTF-8 code points at the boundaries. For example, `String.byte_slice("aé", 0, 2)` returns `"a"`.

### JSON encoding of map keys and calendar values (1.18.0)

`JSON.encode!/1` converts integer and atom map keys to JSON strings, and Calendar types already implement `JSON.Encoder`. For example, `JSON.encode!(%{42 => true})` produces `~s({"42":true})`.

### URI port bounds (2026-10-elixir-lang-elixir-release-notes)

Elixir 1.18.6 and 1.20.5 enforce port bounds in `URI.parse/1` (CVE-2026-109821).

### JSON integer range (2026-10-elixir-lang-elixir-release-notes)

In Elixir 1.18.6 and 1.20.5, the JSON decoder raises when a JSON integer falls outside the float64 range (CVE-2026-115274).

### Regex match limits (2026-10-elixir-lang-elixir-release-notes)

In Elixir 1.20.5, reaching the regex engine's match limit raises `SystemLimitError`. Earlier versions reported no match in this case.

### Greek final sigma with the Armenian abbreviation mark (2026-10-elixir-lang-elixir-release-notes)

Elixir 1.20.5 treats U+055F as ignorable when `String.downcase/2` and `String.capitalize/2` determine whether a Greek sigma is word-final.

### Embedding regular expressions (1.19.0)

Use `Regex.to_embed/2` to get an embeddable representation of a regex for use inside another regex.

### Importing exported regexes (1.20.0)

Use `Regex.import/1` to bring a regex defined with the uppercase `/E` modifier into Elixir's `Regex` API.

## Inspect formatting

### Pretty-print limits (1.19.0)

The inspect `limit` is now a single budget across the entire value, including nested containers. The default rises from 50 to 100.

### Omitting default struct fields in Inspect (1.19.0)

Use `@derive {Inspect, optional: :all}` before `defstruct` to omit every field whose value equals its default.

### Inspect document grouping (1.19.0)

Custom inspect documents can use optimistic or pessimistic groups in `Inspect.Algebra`. The `next_break_fits` API is soft-deprecated.

## File and command APIs

### File stream argument order (1.20.0)

Pass the line mode or byte count before the file modes, as in `File.stream!("events.log", :line, [:utf8])`. The order with modes second is hard-deprecated.

### File copy conflict handlers (1.19.0)

Give `File.cp/3` and `File.cp_r/3` a keyword option, as in `File.cp(source, destination, on_conflict: callback)`. Passing the callback directly as the third argument is deprecated.

### Recursive copies skip special files (1.20.0)

`File.cp_r/3` skips devices and named pipes that previously caused an `:eio` error. It also preserves directory permissions.

### Raw file reads (1.20.0)

Pass `[:raw]` to `File.read/2` to read in raw mode, as in `File.read("data.bin", [:raw])`.

### Commands without standard I/O (1.17.0-changelog)

Pass `use_stdio: false` to `System.cmd/3` or `System.shell/2` to run a command without using the child process's standard input and output for port communication.

### Regex command-line options (1.19.0)

Declare `switches: [pattern: :regex]` in `OptionParser.parse/2` to have it parse an option value as a regular expression.

## Processes and supervision

### GenServer status callback (1.17.0-changelog)

Implement `format_status/1` in your GenServer to customize status reporting. The `format_status/2` callback is soft-deprecated.

### Node startup options (1.19.0)

Use the keyword-list form of `Node.start/2`. Passing the name domain and tick time as positional arguments is soft-deprecated.

### Runtime partition resizing (1.18.0)

Use `PartitionSupervisor.resize!(:workers, 4)` to change the number of running partitions in `:workers`. The supervisor's initial partition count is its upper limit.

### Via references for partition supervisors (1.20.0)

`PartitionSupervisor.count_children/1` and `PartitionSupervisor.stop/3` now accept `{:via, module, term}` names.

### Registry lock timeouts (2026-10-elixir-lang-elixir-release-notes)

In Elixir 1.20.5, `Registry.lock/3` handles timeouts without crashing.

### Task stream timeout messages (2026-10-elixir-lang-elixir-release-notes)

Elixir 1.20.5 prevents `Task.async_stream/3` from leaving stray timeout messages.

## Logger configuration and reports

### Logger handler and backend migration

(1.19.0)

The `:backends` configuration is deprecated. Set `config :logger, default_handler: false` to disable the default handler, or start custom backends from your application's start callback.

(1.20.0)

Migrate the hard-deprecated `Logger.*_backend` calls to Logger handlers. Applications that still use the backend API can use the `:logger_backends` package.

### Per-process log levels (1.20.0)

Replace `Logger.disable(self())` with `Logger.put_process_level(self(), :none)` and `Logger.enable(self())` with `Logger.delete_process_level(self())`.

### Logger reports (1.17.0)

Logger formats `gen_statem` reports and includes OTP 27 process labels in log events.

## Guard expressions

### Minimum and maximum in guards (1.19.0)

`min/2` and `max/2` are now allowed in guards, so a clause can use `when is_number(x) and is_number(y) and min(x, y) > 0`.
