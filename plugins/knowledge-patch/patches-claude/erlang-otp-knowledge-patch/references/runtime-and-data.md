# Runtime and data

Attribution: **September notes** refers to `2026-09-erlang-otp-release-notes`.

Attribution: **October notes** refers to `2026-10-erlang-otp-release-notes`.

## Priority messages, signals, and process aliases

### Priority exit, link, and monitor signals (28)

Send an explicit priority exit signal with `erlang:exit(PrioAlias, Reason, [priority])`, where the receiver created `PrioAlias` with `erlang:alias([priority])`. Use `erlang:link(Pid, [priority])` for priority exit messages from a broken link and `erlang:monitor(process, Pid, [priority])` for priority `DOWN` messages.

### Priority sends and mailbox ordering (28.0)

Messages sent to a priority alias with `erlang:send/3` and `[priority]` go ahead of ordinary messages in the mailbox, in arrival order within the priority group. Sending to the alias with `!` queues an ordinary message, and the receiver can deactivate the alias with `erlang:unalias/1`.

```erlang
1> PrioAlias = erlang:alias([priority]),
1> spawn(fun() -> erlang:send(PrioAlias, urgent, [priority]) end),
1> receive urgent -> urgent end.
urgent
```

### Distributed priority messages larger than 32 KiB (29.0.6)

Upgrade receiving nodes to `erts-17.0.6` or later before sending priority messages larger than 32 KiB to process aliases on those nodes.

### Process aliases for time-offset monitors (29.0.6)

A time-offset monitor can now reliably create a process alias, for example with `erlang:monitor(time_offset, clock_service, [{alias, explicit_unalias}])`.

## Persistent terms and memory advice

### Idempotent persistent-term insertion (28.4)

Use `persistent_term:put_new/2` to initialize a key. It returns quickly if the key already holds the same value and raises `badarg` if it holds a different value.

```erlang
init_config(Config) ->
    persistent_term:put_new({?MODULE, config}, Config).
```

### Selecting `MADV_DONTNEED` (28.1)

Set `+Mumadtn` to `true` to switch the emulator from `MADV_FREE` to `MADV_DONTNEED`.

```sh
erl +Mumadtn true
```

## Arrays and collection operations

### Array serialization compatibility (29.0)

Arrays saved with `term_to_binary/1` on older releases are incompatible with the OTP 29 `array` API. Convert persisted arrays to a portable representation before upgrading and rebuild them under OTP 29.

### Array construction and traversal (29.0)

`array` adds `prepend/2`, `append/2`, `concat/1`, `concat/2`, `slice/3`, and `shift/2`, which drops leading elements when shifting left or adds space at the front when shifting right. Use `array:from/2` or `array:from/3` to build an array by calling a fun, `array:foldl(Low, High, Fun, Init, Array)` for a bounded fold, and functions such as `array:mapfoldl/3` and `array:sparse_mapfoldr/5` to combine mapping and folding.

### Array slice length validation (September notes)

In OTP 29.1, `array:slice/3` raises `badarg` for a negative length.

### Consistent map iteration (29.0)

For a given map, `maps:keys/1`, `maps:values/1`, `maps:to_list/1`, the default `maps:iterator/1`, and map generators now traverse entries in the same unspecified order.

### List shuffling (29.0)

Use `rand:shuffle/1` to randomly permute a list, or `rand:shuffle_s/2` to pass the random state explicitly.

### Ordered set and tree input validation (29.0)

`gb_sets:from_ordset/1` and `gb_trees:from_orddict/1` now validate their ordered input and raise `badarg` on invalid ordering. Use `gb_sets:from_list/1` or the new `gb_trees:from_list/1` for unsorted input.

### Functional directed graphs (29.0)

`graph` provides an immutable alternative to `digraph` and `digraph_utils`. Pass the graph returned by each update to the next operation.

```erlang
G0 = graph:new(),
G1 = graph:add_vertex(G0, a),
G2 = graph:add_vertex(G1, b),
G3 = graph:add_edge(G2, a, b).
```

## Regular expression compatibility and transfer

### PCRE2 pattern and split changes (28)

The `re` module now uses PCRE2, which rejects unknown escapes such as `\M` with `badarg` in `re:run/2`. Updated Unicode property tables can change `\p{...}` matches, and branch-reset groups can change the output of `re:split/3`.

```erlang
1> re:split("abcabc", ~S"(?|(abc)|(xyz))\1", [{return, list}]).
[[],"abc",[]]
```

### Compiled regular expressions across nodes (28)

OTP 28 changes the format returned by `re:compile/2`. Compile the original pattern on the destination when moving regexes between nodes or OTP versions.

### Export and import of compiled regular expressions (28.1)

Use `re`'s export and import support to transfer a compiled pattern between Erlang node instances.

## Archive extraction

### Tar extraction limits and symlinks (29.0)

`erl_tar:extract/2` takes `{max_size, Size}` to cap the total extracted data and `{chunks, ChunkSize}` to set the chunk size for disk extraction, which defaults to 64 KB. Safe relative symlinks such as `dir/link -> ../file` can now be extracted.

```erlang
erl_tar:extract("backup.tar", [{max_size, 10485760}, {chunks, 65536}]).
```

### ZIP extraction path confinement (29.0.4)

`zip:unzip/1,2` and `zip:extract/1,2` now prevent relative archive entry paths from writing outside the intended extraction directory.

### ZIP extraction result (September notes)

In OTP 29.1, `zip:zip_get/2` returns the filename in its success result when a file is extracted to disk. Adjust callers that expect the map returned by earlier OTP 29 builds.

### GNU sparse tar extraction (October notes)

In OTP 29.1.2, `erl_tar` can extract valid GNU sparse members that previously raised `badarg`.

## ASN.1 representations and JSON encoding

### ASN.1 BIT STRING encoding with legacy options (September notes)

In OTP 29.1, the ASN.1 encoder accepts the modern Erlang bitstring representation even when legacy options are enabled. This also applies to the JSON Encoding Rules (JER) backend.

### JSON encoding of ASN.1 ENUMERATED values (September notes)

In OTP 28.5.0.7 and 29.1.1, the JER backend encodes the ENUMERATED labels `true`, `false`, and `null` as JSON strings.

## Mnesia loading, selection, and restore

### Mnesia forced loads fall back to disk (September notes)

In OTP 29.1 and 28.5.0.7, a forced load started with `mnesia:force_load_table/1` retries from disk if the source node goes down during the network load.

### Mnesia reverse selection after writes (September notes)

In OTP 29.1, `mnesia:select_reverse/2,3` on an `ordered_set` reflects writes and deletions already made in the same transaction and preserves descending order.

### Mnesia restore operation spec (October notes)

The `mnesia:restore/2` spec now lists `recreate_tables` as a restore operation. Dialyzer accepts calls using it and flags the previously listed `restore_tables`.

## ODBC buffer limits

### ODBC long-column buffer limit (September notes)

The `max_long_column_size` option in `odbc-2.17.1` caps buffer allocation for long columns. [Option change](https://github.com/erlang/otp/pull/10297)
