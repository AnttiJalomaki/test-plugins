# Runtime, GC, and JITs

## Isolation and diagnostics

### Ruby Box

Since 4.0.0.

Set `RUBY_BOX=1` when launching Ruby to enable the experimental `Ruby::Box` API. A box isolates definitions loaded into it, including monkey patches, class and global variable changes, and Ruby and native libraries.

### Backtrace format

Since 3.4.0.

Backtrace labels use single quotes at both ends and qualify method names with the class when it has a permanent name, as in `in 'Object#foo'`. Separate `rescue` and `ensure` frames disappear, and these changes also affect `Kernel#caller` and `Thread::Backtrace::Location`.

### Diagnostic output

Since 4.0.0.

Backtraces omit `<internal:...>` frames, and wrong-arity errors show qualified method labels such as `Foo#bar`. ErrorHighlight can show both the call and the definition for an argument error.

### Backtraces from location objects

Since 3.4.0.

`Exception#set_backtrace` accepts an array of `Thread::Backtrace::Location` objects, so a handler can pass `caller_locations` directly. `Kernel#raise`, `Thread#raise`, and `Fiber#raise` accept the same format as their backtrace argument.

### Unused block and performance warnings

Since 3.4.0.

Verbose mode (`-w`) can warn when a method ignores a passed block, and `-W:strict_unused_block` enables the category explicitly. Redefining optimized methods such as `String#freeze` or `Integer#+` can warn with `-W:performance`.

## Garbage collection

### Runtime garbage collector configuration

Since 3.4.0.

`GC.config` can change settings on the running collector. `GC.config(rgengc_allow_full_mark: false)` restricts marking to young objects, and the setting defaults to `true`.

### Modular garbage collectors

Since 3.4.0.

Configure Ruby with `--with-modular-gc` to select a collector at runtime through `RUBY_GC_LIBRARY`. Build the experimental MMTk collector with `make modular-gc MODULAR_GC=mmtk` on a machine with Rust, then run with `RUBY_GC_LIBRARY=mmtk`.

## JIT selection, configuration, and profiling

### JIT selection and configuration

Since 4.0.0.

Build Ruby with Rust 1.85.0 or later for experimental ZJIT support, then enable it with `ruby --zjit` or `RubyVM::ZJIT.enable`. The `--rjit` flag is removed. `RubyVM::YJIT.enable` adds `mem_size:` and `call_threshold:`, and collecting `ratio_in_yjit` requires building with `--enable-yjit=stats` and running with `--yjit-stats`.

### YJIT memory and diagnostics

Since 3.4.0.

`--yjit-mem-size` sets the unified YJIT memory limit, which defaults to 128 MiB. Use `--yjit-log` or `RubyVM::YJIT.enable(log: true)` to enable the compilation log and `RubyVM::YJIT.log` to read its tail, `--yjit-trace-exits=COUNTER` to trace specific counted exits, or `--yjit-perf=codegen` to attribute JIT code profiles to codegen functions.

### ZJIT build flag

From `2026-11-ruby-release-notes`.

Ruby 4.0.10 enables ZJIT when the build is configured with `--enable=zjit`.

### JIT executable memory limits

From `2026-11-ruby-release-notes`.

`--yjit-exec-mem-size` and `--zjit-exec-mem-size` reject values whose reservation size exceeds the unsigned 32-bit limit.
