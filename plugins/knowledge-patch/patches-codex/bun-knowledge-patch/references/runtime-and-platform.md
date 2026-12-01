# Runtime APIs and platforms

Read version-attributed behavior in its stated release context.

## Topics

- [CLI, environment, and module loading](#cli-environment-and-module-loading)
- [Files, globs, archives, and streams](#files-globs-archives-and-streams)
- [Subprocesses and terminals](#subprocesses-and-terminals)
- [C compilation and FFI](#c-compilation-and-ffi)
- [Data formats and Markdown](#data-formats-and-markdown)
- [Images and browser automation](#images-and-browser-automation)
- [Cron and resource cleanup](#cron-and-resource-cleanup)
- [JavaScript and WebAssembly](#javascript-and-webassembly)
- [Profiling and diagnostics](#profiling-and-diagnostics)
- [Platforms and TypeScript declarations](#platforms-and-typescript-declarations)
- [Hashing, credentials, and identifiers](#hashing-credentials-and-identifiers)
- [Text and console output](#text-and-console-output)

## CLI, environment, and module loading

### Bun Shell echo flags (1.3.10)

The built-in `echo` accepts `-e` to interpret escapes, `-E` to disable escape processing, and combined flags such as `-ne` to interpret escapes without adding a trailing newline.

### Catchable HTMLRewriter handler errors (1.2.22)

Exceptions thrown inside `HTMLRewriter` handlers now propagate as catchable JavaScript errors.

### Code generation policies

**2026-10-bun-release-notes-2 — Strict code generation policy.**

`--disallow-code-generation-from-strings=strict` now limits execution to Bun built-ins and the program's own files, which for a compiled executable blocks external code imports and `BUN_OPTIONS` preloads. It also blocks macros and plugin-returned `contents` for any loader, so plugins can return an `exports` object.

**2026-10-bun-release-notes-1 — Disable code generation from strings.**

`bun --disallow-code-generation-from-strings app.js` makes `eval()` and `new Function()` throw throughout the process, including in workers. Use `--disallow-code-generation-from-strings=strict` to also block string compilation through `node:vm`, `data:` imports, eval workers, `module._compile()`, plugin-returned source, `napi_run_script()`, and the inspector.

### Custom package export conditions (release-index)

Use `--conditions` to activate a custom package export condition in both the runtime and bundler.

```sh
bun --conditions=development ./app.ts
bun build ./app.ts --conditions=development --outdir=dist
```

### Dot imports (1.4-2)

`"."` and `".."` in `import` and `require()` resolve through the directory's `package.json` `main` or index file. Inside `lib/run.ts`, use `"../lib.ts"` explicitly if you mean the sibling file named `lib.ts`.

### Dynamic imports after failed loads

**1.4.1 — Retry failed dynamic imports.**

If a dynamic `import()` fails to load a module, a subsequent call retries the load.

**1.3.2 — Importing after a failed synchronous load.**

If `require()` or `import.meta.require()` throws while loading an ES module with top-level `await`, Bun evicts the failed load from the cache. A later `import()` can evaluate the module normally.

### Environment file loading

**1.4.1 — Read environment files from pipes.**

An explicit `--env-file` accepts stdin, process substitution, and FIFOs, which block until a writer opens them. Automatic `.env*` discovery still requires regular files.

```sh
echo A=1 | bun --env-file=/dev/stdin -e 'console.log(process.env.A)'
```

**1.4-4 — Nested environment defaults.**

A `.env` fallback can contain another variable expansion, as in `SERVICE_URL=${OVERRIDE_URL:-${DEFAULT_URL}}`.

**1.4-2 — Environment files in Node mode.**

When Bun runs as `node` through `bun --bun`, `bunx --bun`, or a `node` symlink, it skips automatic loading of `.env`, `.env.local`, and mode-specific env files. Pass `node --env-file=.env ./app.js` to load a file explicitly.

**1.3.3 — Disable automatic environment file loading.**

Use `bun run --no-env-file index.ts` or set the top-level `env = false` in `bunfig.toml` to skip automatic `.env` loading. Files passed explicitly with `--env-file` are still loaded.

**1.2.20 — Long values in environment files.**

Bun loads `.env` values longer than 4096 characters without truncating them.

### Experimental module graphs (2026-10-bun-release-notes-1)

`Bun.ModuleGraph` runs trusted app instances in one process with separate module state, `require.cache`, timers, and I/O. Use `graph.run(fn, ...args)` to run a callback in the graph's context and make its resources belong to the graph, then tear down the graph with `dispose()` or `using`.

```js
using graph = new Bun.ModuleGraph();
console.log(await graph.run(() => Bun.ModuleGraph.current === graph));
```

### Import attributes for Bun loaders (1.2-guide)

`import source from "./index.html" with { type: "text" }` loads the raw HTML as a string. Bun also accepts `type: "toml"` for parsed TOML and `type: "file"` for a file path. For dynamic imports, pass `{ with: { type: "text" } }` as the second argument to `import()`.

### Interactive REPL (1.3.10)

The built-in REPL runs without downloading a package and accepts both ESM imports and `require()`. Use `.help` for commands such as `.copy`, `.load`, `.save`, and `.editor`, and read the last value and error via `_` and `_error`, with history persisted in `~/.bun_repl_history`.

### JSON directory entrypoints (1.2.1)

When resolving `bun .`, Bun skips `index.json` as a runnable entrypoint.

### Late rejection handlers (1.2.17)

`process.on("rejectionHandled", handler)` now observes promises that acquire a rejection handler after being reported as unhandled.

### Module lookup through `NODE_PATH` (1.2.2)

Set `NODE_PATH` to make packages outside the normal `node_modules` lookup tree available to Bun's module resolver.

```sh
NODE_PATH=/path/to/global/modules bun run my-script.js
```

### Module resolution errors (1.2.20)

Resolution failures from `Bun.resolve()` and `Bun.resolveSync()` now surface as `Error` objects.

### Named exports from dynamic `bun` imports (1.2.2)

Dynamic imports of `bun` now expose named exports in Vite 6, including when Vite bypasses Bun's transpiler.

```js
const { SQL, serve } = await import("bun");
```

### Options for `DOMException` (1.2.13)

Set `name` and `cause` through an options object in the second constructor argument.

```js
const cause = new Error("Request timed out");
const error = new DOMException("Request failed", { name: "NetworkError", cause });
console.log(error.name, error.cause === cause); // NetworkError true
```

### Persistent compile cache (1.4-3)

Run `NODE_COMPILE_CACHE=~/.cache/bun bun app.js` or call `enableCompileCache()` from `node:module` to cache bytecode on disk across runs.

### Preloading from the environment (1.2.11)

Set `BUN_INSPECT_PRELOAD` to load a setup file before the entry point, just as with `--preload`.

```sh
BUN_INSPECT_PRELOAD=./setup.js bun run index.js
```

### Prepending CLI arguments with `BUN_OPTIONS` (1.2.15)

Bun parses `BUN_OPTIONS` with shell-like quoting and prepends those arguments to the ones supplied on the command line.

```sh
BUN_OPTIONS="--config='./my config.toml' --silent" bun run dev.ts
```

### Preserving symlinks during module resolution (1.2.9)

Run `bun --preserve-symlinks app.js` or set `NODE_PRESERVE_SYMLINKS=1` to resolve dependencies relative to symlinked module paths. A package linked into an application's `node_modules` can then resolve dependencies from that directory.

### Print, eval, and stdin execution

**release-index — Execute source from standard input.**

Use `bun run -` to read program source from stdin, as in `printf 'console.log(42)\n' | bun run -`.

**1.2.17 — Source passed to eval mode.**

`process._eval` contains the code string passed to `bun -e` or `bun --eval`.

**1.2.4 — Arguments in print and eval mode.**

With `bun --print` and `bun --eval` (short forms `-p` and `-e`), `process.argv[1]` is now the first argument after the expression. Use `process.argv.slice(1)` to collect those arguments.

```sh
bun --print 'process.argv.slice(1)' arg1 arg2
```

**1.2-guide — Short print flag.**

`bun -p '1 + 2'` evaluates the expression and prints its result. Use `--port` to set the server port from the CLI.

### Runtime plugin modules and resolution

**2026-10-bun-release-notes-1 — Runtime plugin resolution.**

Runtime `onResolve` runs once when the import or require executes. For dynamic `import()`, a relative `path` returned by that hook resolves against the importing module.

**1.2.22 — Runtime plugin resolution for dynamic imports.**

Runtime `Bun.plugin()` resolvers registered with `onResolve` can resolve dynamic `import()` calls.

### Temporary directory selection (1.3.6)

Bun checks `TMPDIR`, `TMP`, and `TEMP` in that order when selecting the temporary directory.

### Unhandled rejection modes (1.2.17)

Run `bun --unhandled-rejections=warn app.js` to print warnings and continue, or use `none` to ignore unhandled rejections. `throw` terminates the process with an uncaught exception, and `strict` exits nonzero even if the rejection is handled late.

### Unicode and nested shell brace expansions (1.2.20)

`$.braces()` accepts Unicode characters and supports more deeply nested brace patterns.

### Watch restart signals (1.4-3)

Run `bun --watch --watch-kill-signal=SIGTERM app.js` to deliver `SIGTERM` to JavaScript listeners before restarting.

### Wildcard package exports and imports (1.4-update-2)

When a wildcard `exports` or `imports` target misses, Bun tries known extensions and can substitute `.ts` for `.js`. A target such as `"./src/*.js"` can therefore resolve to a matching TypeScript source file.

## Files, globs, archives, and streams

### Blob writes and file permissions

**1.3.6 — File permissions on copies.**

`Bun.write(dest, Bun.file(src), { mode: 0o600 })` applies the explicit `mode` to the destination.

**1.2.20 — Read-only Blob methods.**

Calling `.write()`, `.writer()`, `.unlink()`, or `.delete()` on a bytes-backed `Blob` throws a read-only error.

**1.2.8 — Empty file writes and read-only blobs.**

`Bun.write()` creates missing parent directories even when the data is empty. It throws if the destination is a read-only `Blob` created from a `Buffer` or typed array.

```js
await Bun.write("./new/directory/empty.txt", "");
```

### Bun glob patterns and symlinks

**2026-10-bun-release-notes-2 — Glob alternatives and ranges.**

`Bun.Glob` now understands extglobs such as `@(a|b)` and `!(a|b)`, along with numeric or letter brace ranges such as `{01..10}` and stepped ranges such as `{1..9..2}`. For example, `new Bun.Glob("report-{01..12}.@(csv|tsv)").match("report-03.csv")` returns `true`.

**1.4-4 — Literal symlink segments in globs.**

`Bun.Glob` follows symlinked directories named by literal pattern segments even with `followSymlinks: false`. For example, `new Bun.Glob("linked/*.js").scan({ followSymlinks: false })` can yield files inside the `linked` directory symlink.

**1.3.4 — Hidden paths in glob scans.**

`new Bun.Glob(".*/*").scan({ cwd })` matches hidden entries within the specified directory. The same applies to recursive patterns such as `.*/**/*.ts`.

**1.2.4 — Nested braces in glob patterns.**

`Bun.Glob` now expands nested brace alternatives. For example, `new Bun.Glob("{a,{d,e}b}/c").match("a/c")` returns `true`.

### Compile cache file permissions (1.4-4)

Files written to `NODE_COMPILE_CACHE` have mode `0600`.

### Consume a ReadableStream directly (1.2.18)

Await `.text()`, `.json()`, `.bytes()`, or `.blob()` on a `ReadableStream` to consume it in one call.

```js
const { stdout } = Bun.spawn(["echo", '{"ready":true}'], { stdout: "pipe" });
console.log(await stdout.json()); // { ready: true }
```

### Direct stream backpressure and cancellation

**2026-10-bun-release-notes-1 — Direct stream readers.**

For direct streams consumed through `getReader()`, `for await`, or `pipeTo()`, `controller.write()` returns a promise once unread bytes reach `highWaterMark` (64 KiB by default). Await it to resume on the next read. Cancelling the reader or stream, or breaking out of iteration, invokes the underlying `cancel(reason)` hook.

**1.4-4 — Direct stream backpressure.**

A direct `ReadableStream` controller's `write()` returns a negative number under backpressure. Use `await controller.flush(true)` to wait for the sink to drain.

```js
Bun.serve({
  fetch: () => new Response(new ReadableStream({
    type: "direct",
    async pull(controller) {
      if (controller.write("hello\n") < 0) await controller.flush(true);
      controller.close();
    },
  })),
});
```

### File writers and descriptor ownership

**1.3.6 — Asynchronous `FileSink.write()` results.**

The TypeScript return type of `FileSink.write()` includes `Promise<number>` for pending asynchronous writes.

**1.2.3 — File writer descriptor ownership.**

`await Bun.file(handle.fd).writer().end()` leaves a caller-owned descriptor open. Close it through its original owner, such as `await handle.close()` for a `FileHandle` from `node:fs/promises`.

**1.2.2 — File writer flushing on exit.**

Bun flushes pending filesystem writes before normal process exit, including writes buffered by `Bun.file(path).writer()`.

### Memory-mapped file offsets (1.4-2)

With `Bun.mmap("data.bin", { offset: 100 })`, index zero now refers to file byte 100, including writes through a shared mapping. Remove manual page-offset adjustments.

### Slow filesystem notice (1.4-4)

Set `BUN_DISABLE_SLOW_FILESYSTEM_WARNING=1` to suppress the slow filesystem notice.

### Stream bodies to disk with `Bun.write()` (1.4.1)

Use `await Bun.write("./out.bin", response)` to stream a `Response`, `Request`, or `ReadableStream` to a file and get the byte count. Fetch and S3 downloads pause at 256 KiB of unread data, and discarding an unread response closes its connection.

### Streaming compression and decompression (1.3.3)

`CompressionStream` and `DecompressionStream` support `"gzip"`, `"deflate"`, `"deflate-raw"`, `"brotli"`, and `"zstd"`.

```js
const decoded = new Blob(["hello"]).stream()
  .pipeThrough(new CompressionStream("zstd"))
  .pipeThrough(new DecompressionStream("zstd"));
console.log(await new Response(decoded).text());
```

### Tar archives with `Bun.Archive` (1.3.6)

Pass a map of archive paths to file contents to create a tarball, or pass existing tar data as a `Blob`, `TypedArray`, or `ArrayBuffer` to open one. Use `files(glob?)` to read entries, `blob()` or `bytes()` to get the serialized archive, and `extract(directory)` to unpack it and get the file count.

```ts
const archive = new Bun.Archive({ "hello.txt": "Hello\n" }, { compress: "gzip", level: 6 });
await Bun.write("hello.tar.gz", archive);
const saved = new Bun.Archive(await Bun.file("hello.tar.gz").bytes());
await saved.extract("./output");
```

`Bun.write()` accepts archives for local and S3 destinations. Gzip compression levels range from 1 to 12.

### Zstandard compression APIs (1.2.14)

Use `Bun.zstdCompressSync()` with an optional `level` and pass the result to `Bun.zstdDecompressSync()`. The asynchronous equivalents are `Bun.zstdCompress()` and `Bun.zstdDecompress()`.

```js
const compressed = Bun.zstdCompressSync("hello world", { level: 5 });
const decompressed = Bun.zstdDecompressSync(compressed);
```

## Subprocesses and terminals

### Cancellation before spawn (1.4-2)

An already-aborted `signal` makes `Bun.spawn()` and `Bun.spawnSync()` throw `AbortError` with `cause` set to `signal.reason`. No child is started.

### Globs and redirects in Bun Shell (1.4-2)

Only unquoted `*`, `**`, and braces written directly in the template expand. Interpolated values, shell variables, command substitutions, quoted text, `?`, and bracket expressions are literal for globbing. A redirect target that expands to multiple words fails with `ambiguous redirect`.

### NUL bytes in subprocess inputs (1.3.6)

`Bun.spawn()`, `Bun.spawnSync()`, and Bun Shell reject NUL bytes in subprocess arguments, environment variables, and shell template literals.

### Output elision without a terminal (1.3.12)

`--elide-lines` is ignored when stdout is not a TTY, so commands using the flag can also run in CI and Git hooks.

### Parent-death cleanup

**1.4 — Windows orphan cleanup.**

`--no-orphans` now supports Windows, where Bun exits if its parent dies and terminates descendants on exit.

**1.3.14 — Exit when the parent process dies.**

On Linux and macOS, `bun --no-orphans run my-script` makes Bun exit when its original parent dies. Bun kills its descendants on clean exit, and nested Bun processes inherit the mode. To enable it through configuration, set `noOrphans = true` under `[run]` in `bunfig.toml` or set `BUN_FEATURE_FLAG_NO_ORPHANS=1`.

### Piped stdio for Python asyncio subprocesses (1.3.10)

`Bun.spawn()` keeps the child's piped stdout transport open during initialization, so Python `asyncio` MCP servers can start even when initialization takes several seconds.

### Process replacement

**1.4-2 — Process replacement failures.**

A failed `process.execve()` system call now throws a catchable error with `code`, `syscall`, `errno`, and `path`.

**1.3.14 — Replace the current process.**

Experimental `process.execve(path, argv, env)` replaces the current process on POSIX. It preserves standard I/O, closes other file descriptors on successful replacement, and resets the signal mask. The call throws in workers or on Windows and aborts the process if the underlying exec call fails.

```js
process.execve("/usr/bin/echo", ["echo", "hello"], { PATH: "/usr/bin:/bin" });
```

### Pseudo-terminals and buffered writes

**1.4-2 — Queued terminal writes.**

`Bun.Terminal#write()` returns the full buffered input length. Avoid resending bytes based on how much the terminal has flushed. On POSIX, use the `drain` event to observe draining.

**1.3.14 — Windows pseudo-terminals.**

`Bun.Terminal` and the `terminal` option in `Bun.spawn()` now work on Windows through ConPTY. Termios flags read as zero and ignore writes, input sent before a child attaches is buffered without echo, and ConPTY can re-encode ANSI output.

**1.3.5 — Pseudo-terminals for subprocesses.**

On Linux and macOS, pass `terminal: { cols, rows, data }` to `Bun.spawn()` to attach a PTY, or pass a `Bun.Terminal` instance to reuse a PTY across subprocesses. Use `write()` for input and `resize()` to change dimensions, then close the terminal when finished or let `await using` dispose of a standalone terminal.

```ts
await using terminal = new Bun.Terminal({
  cols: 80,
  rows: 24,
  data(_terminal, bytes) {
    process.stdout.write(bytes);
  },
});
const child = Bun.spawn(["sh", "-c", "test -t 1 && echo 'PTY attached'"], { terminal });
await child.exited;
```

### Raw terminal input on Windows (1.2.23)

On Windows, `process.stdin.setRawMode(true)` now handles virtual terminal control sequences, including bracketed paste.

### Relative `PATH` entries when spawning (1.4-4)

`Bun.spawn()` resolves relative `PATH` entries against the child working directory supplied in `cwd`.

### Runtime flags for forked processes (1.2.17)

Pass Bun runtime flags in the `execArgv` option to `fork()` from `node:child_process`. The child can read them through `process.execArgv`.

```js
import { fork } from "node:child_process";

fork("./child.js", { execArgv: ["--smol"] });
```

### Stream data into subprocess stdin (1.2.18)

Pass a `ReadableStream` as `Bun.spawn()`'s `stdin` to feed the child as data becomes available.

```js
const stdin = new Blob(["hello\n"]).stream();
const child = Bun.spawn(["cat"], { stdin, stdout: "inherit" });
await child.exited;
```

### Subprocess cgroups

**1.4-2 — Cgroup paths and descriptors.**

The Linux `cgroup` option accepts the path or an open descriptor of an existing cgroup directory. `Bun.spawnSync()` and `node:child_process` accept it too. Configure limits before spawning. A frozen cgroup fails with `EBUSY`, and other platforms ignore the option.

**1.4 — Cgroups for subprocesses.**

Pass the `cgroup` option to `Bun.spawn()` on Linux to place a child in a cgroup before it starts running.

### Subprocess descriptors and identity

**1.4-4 — Files on extra subprocess descriptors.**

`Bun.spawn()` accepts `Bun.file(path)` and `Bun.file(fd)` at `stdio` indices 3 and higher. For example, `Bun.spawn(["./worker"], { stdio: ["ignore", "inherit", "inherit", Bun.file("input.dat")] })` gives the child the file on descriptor 3.

**1.4-3 — Child process user and group IDs.**

Set numeric `uid` and `gid` in `Bun.spawn()`, `Bun.spawnSync()`, or `node:child_process` options to run a child under another identity. POSIX drops supplementary groups when switching identity, insufficient privileges surface `EPERM` synchronously, and Windows reports `ENOTSUP`.

**1.3.14 — Extra subprocess file descriptors.**

`Bun.spawn()` returns caller-supplied file descriptor numbers at their corresponding `proc.stdio` indices from index 3 onward. The caller retains responsibility for closing those descriptors.

### Subprocess limits and synchronous execution

**1.3.2 — Timers during synchronous subprocesses.**

JavaScript timers and microtasks now wait until `Bun.spawnSync()` or `node:child_process.spawnSync()` returns. Synchronous subprocess timeouts also work on Windows.

**1.2.9 — Subprocess output limits.**

Set `maxBuffer` in bytes to terminate a child that exceeds the output limit. Bun supports it in `Bun.spawn()`, `Bun.spawnSync()`, and both `spawn()` and `spawnSync()` from `node:child_process`.

```js
Bun.spawnSync({ cmd: ["yes"], maxBuffer: 100 });
```

**1.2.6 — Subprocess timeouts.**

Pass `timeout` in milliseconds to `Bun.spawn()` or `Bun.spawnSync()` to terminate a child process that exceeds the limit. The synchronous result reports this through `exitedDueToTimeout`.

```js
const result = Bun.spawnSync({ cmd: ["sleep", "10"], timeout: 1000 });
console.log(result.exitedDueToTimeout); // true
```

### Subprocess option types (1.3.2)

Use `Bun.Spawn.BaseOptions` or the specific `spawn` or `spawnSync` option type in place of the deprecated `Bun.Spawn.OptionsObject`. The definitions now include `detached`, `onDisconnect` for IPC channel closure, and `lazy` to defer reading stdout and stderr until access.

## C compilation and FFI

### C compilation and loading restrictions

**1.4.1 — Disable runtime C compilation.**

Run `bun --no-ffi-cc app.ts` to make `cc()` from `bun:ffi` throw `ERR_FFI_CC_DISABLED`. The broader `--no-addons` flag also disables `cc()`, and workers inherit both flags and cannot override them.

**1.3.7 — C compiler search paths.**

`cc()` from `bun:ffi` reads `C_INCLUDE_PATH` for headers and `LIBRARY_PATH` for libraries. Run `C_INCLUDE_PATH=/opt/deps/include LIBRARY_PATH=/opt/deps/lib bun run app.ts` to point it at dependencies outside the standard search paths.

**1.2-guide — Runtime C compilation.**

The experimental `cc()` API in `bun:ffi` compiles C on demand. With `int answer(void) { return 42; }` saved in `answer.c`, describe the C signature to expose the function to JavaScript.

```ts
import { cc } from "bun:ffi";

const { symbols } = cc({
  source: "./answer.c",
  symbols: { answer: { returns: "int", args: [] } },
});
console.log(symbols.answer());
```

### Embedded native libraries and platform support

**1.4-4 — FFI on Windows ARM64.**

`bun:ffi` works on Windows ARM64. On Windows, `dlopen()` also accepts DLL paths containing non-ASCII characters.

**1.4-3 — Embedded native libraries.**

`dlopen()` from `bun:ffi` can load a shared library embedded by `bun build --compile`.

### FFI string ownership and buffer lengths

**1.4-2 — CString ownership and FFI restrictions.**

`new CString(ptr)` returns a string without pointer or byte-buffer accessors. Retain the C pointer separately if the caller owns the allocation. A callback argument declared as `cstring` is a plain string or `null` for a C null pointer. `napi_env` and `napi_value` arguments are restricted to `cc()`, and disabling the JIT makes FFI entry points throw `TypeError`.

**1.4 — FFI buffer lengths and string returns.**

In a `bun:ffi` signature, use `buffer_length` to derive a length argument from the same typed array passed as `buffer`. A `cstring` return now gives a JavaScript string or `null` for a C `NULL` pointer.

```js
import { dlopen } from "bun:ffi";
const { symbols } = dlopen("libhash.so", {
  hash: { args: ["buffer", "buffer_length"], returns: "cstring" },
});
const bytes = new TextEncoder().encode("hello");
const digest = symbols.hash(bytes, bytes);
```

**1.2.16 — CString offsets without a length.**

`new CString(pointer, byteOffset)` from `bun:ffi` now applies the offset even when the byte length is omitted.

## Data formats and Markdown

### Custom Markdown callbacks

**1.3.11 — Markdown list callback metadata.**

`Bun.markdown.render()` always passes `listItem` a metadata object with zero-based `index` and `depth`, an `ordered` flag, the parent list's `start` for ordered lists, and `checked` for task items. Use `checked !== undefined` to detect task items, and read `depth` from `list` metadata to determine the list's nesting level.

```js
Bun.markdown.render("3. first\n4. second", {
  listItem: (children, { index, start }) => `${(start ?? 1) + index}. ${children}\n`,
  list: (children) => children,
});
```

**1.3.8 — Custom Markdown rendering callbacks.**

`Bun.markdown.render()` takes callbacks keyed by Markdown element. Use the rendered children and element metadata to build custom output, or return `null` to omit the element.

```js
const html = Bun.markdown.render("## Title\n\n![logo](img.png)", {
  heading: (children, { level }) =>
    `<h${level} class="title">${children}</h${level}>`,
  image: () => null,
});
```

### Incremental JSON Lines parsing (1.3.7)

`Bun.JSONL.parse(input)` returns an array from a complete string or UTF-8 `Uint8Array` and skips a UTF-8 BOM on byte input. For streamed text, `parseChunk()` returns `values`, a consumed offset `read`, a completion flag `done`, and a parse `error`, which is `null` for an incomplete record without a syntax error.

```js
const input = '{"id":1}\n{"id":';
const { values, read, done, error } = Bun.JSONL.parseChunk(input);
if (error) throw error;
const remainder = input.slice(read); // Prepend this to the next chunk.
```

### JSON body parse errors (2026-09-bun-release-notes)

In Bun 1.4.2, invalid JSON makes `.json()` on a `Response`, `Blob`, `Bun.file()`, or `proc.stdout` reject with a `SyntaxError` whose message matches `JSON.parse()` for the same input.

### JSONC parsing and errors

**1.4-2 — JSONC parse errors.**

Handle `SyntaxError` from `Bun.JSONC.parse()` for invalid input, including an empty string. Supply `"{}"` for an empty object.

**1.3.6 — Parse JSONC configuration.**

`Bun.JSONC.parse('{/* preview */ "enabled": true,}')` returns `{ enabled: true }`. It accepts line and block comments and trailing commas in objects and arrays.

### Markdown as React elements (1.3.8)

`Bun.markdown.react()` returns a React Fragment and accepts component overrides keyed by tag name. It defaults to React 19's element format. Set `reactVersion: 18` for React 18 or older.

```jsx
const fragment = Bun.markdown.react("# Hello", {
  h1: ({ children }) => <h1 className="title">{children}</h1>,
});
```

### Markdown HTML and sanitization

**1.4 — Markdown HTML sanitization.**

`Bun.markdown.html()` passes raw HTML, event-handler attributes, and `javascript:` links through verbatim. Rendering untrusted Markdown requires sanitizing the resulting HTML.

**1.3.8 — Markdown HTML and parser options.**

`Bun.markdown.html()` renders CommonMark with GitHub Flavored Markdown tables, strikethrough, task lists, and permissive autolinks enabled by default. Options include `wikiLinks`, `latexMath`, `headingIds`, and `autolinkHeadings`.

```js
Bun.markdown.html("## Hello", { headingIds: true });
// '<h2 id="hello">Hello</h2>\n'
```

### Markdown in the terminal (1.3.12)

Run `bun ./README.md` to print rendered Markdown to stdout. `Bun.markdown.ansi()` returns the rendered string and accepts `colors: false` for plain text, `columns` for wrapping, `hyperlinks: true` for clickable links, and `kittyGraphics: true` for inline images in compatible terminals.

```js
process.stdout.write(Bun.markdown.ansi("# Hello", { colors: false, columns: 60 }));
```

### Native JSON5 (1.3.7)

Use `Bun.JSON5.parse("{ port: 8080, }")` to read JSON5 text and `Bun.JSON5.stringify(value)` to serialize it. The module loader also accepts `import config from "./config.json5"`.

### TOML parsing and serialization

**1.4-2 — Strict TOML parsing.**

`Bun.TOML.parse()` throws `SyntaxError` for unquoted string values, missing newlines between key-value pairs, and integers outside JavaScript's safe integer range. The same rules apply to `bunfig.toml` at startup. For example, write `linker = "isolated"`.

**1.4 — TOML 1.1 and serialization.**

`Bun.TOML` supports TOML 1.1.0 and adds `Bun.TOML.stringify({ port: 3000 })` to serialize an object as TOML.

### XML imports and document shape

**1.4-2 — XML loader and document shape.**

Use `bun --loader .xml:file ./app.ts` to keep receiving file paths from XML imports. `Bun.XML.parse('<item id="1"/>')` puts attributes under `@`-prefixed keys by default. Pass `{ compact: false }` for nodes with `name`, `attributes`, and `children` fields.

**1.4 — XML imports.**

Bun can import `.xml` files directly, as in `import document from "./config.xml"`. `Bun.XML` provides XML parsing and serialization.

### YAML parsing and serialization

**1.3.5 — YAML 1.2 boolean parsing.**

`Bun.YAML.parse("enabled: on")` now returns `{ enabled: "on" }`. YAML 1.1 boolean spellings such as `yes`, `no`, `on`, `off`, and `y` are parsed as strings.

**1.3.3 — Preserve leading zeros in YAML strings.**

`Bun.YAML.stringify()` preserves values such as `"00123"` as strings so they round-trip without losing leading zeros.

**1.3-guide — YAML formatting and parser limits.**

Pass the indentation width as the third argument to `Bun.YAML.stringify()`. Use YAML without literal chomping indicators (`|+`, `|-`) or cyclic references with the 1.3 parser.

```js
const yaml = Bun.YAML.stringify({ server: { port: 3000 } }, 0, 2);
```

**1.2.23 — Invalid YAML errors.**

`Bun.YAML.parse()` now throws `SyntaxError` on invalid input.

**1.2.22 — YAML parsing from binary inputs.**

Pass a `Buffer`, `ArrayBuffer`, typed array, `DataView`, or `Blob` directly to `Bun.YAML.parse()`.

## Images and browser automation

### Browser automation

**1.4 — WebView browser support.**

`Bun.WebView` can drive an installed Edge browser as well as Chrome or Chromium. Use `view.cdp(method, params?)` for raw Chrome DevTools Protocol commands.

**1.3.12 — Headless browser automation.**

`Bun.WebView` defaults to the system WebKit on macOS and can use Chrome or Chromium across platforms with `backend: "chrome"` or a custom `backend: { type: "chrome", path, argv }`. Selector actions wait for an attached, visible, stable, and unobscured element, and Chrome DevTools events arrive as `MessageEvent`s with their parameters in `event.data`.

```js
await using view = new Bun.WebView({ backend: "chrome", width: 800, height: 600 });
await view.navigate("https://example.com");
console.log(await view.evaluate("document.title"));
await Bun.write("page.jpg", await view.screenshot({ format: "jpeg", quality: 90 }));
```

### Image pipelines and formats

**2026-09-bun-release-notes — CMYK and YCCK JPEGs.**

`Bun.Image` in Bun 1.4.2 decodes four-component CMYK and YCCK JPEGs and converts them to RGB on decode. All supported transforms and output formats work with these inputs.

**1.4-update-2 — Image format support.**

`Bun.Image` supports JPEG, PNG, WebP, GIF, and BMP across platforms. HEIC, AVIF, and TIFF support is limited to macOS and Windows.

In `1.3.14`, BMP support was described as simple BMP; HEIC, AVIF, and TIFF decoding require macOS or Windows, and AVIF encoding requires Windows or Apple Silicon.

**1.3.14 — Built-in image processing.**

Start a `Bun.Image` pipeline from a path, data URL, array buffer, typed array, or blob (including local and S3 files), or call `.image()` on a blob. Chain `.resize()`, `.rotate()`, `.flip()`, `.flop()`, or `.modulate({ brightness, saturation })`, then call `.write()` to save it or `.bytes()` to get encoded bytes. Use `.metadata()` to inspect the image and `.placeholder()` to generate a ThumbHash data URL. Passing the pipeline as a request or response body sets its content type automatically.

```js
const thumbnail = new Bun.Image("photo.jpg")
  .resize(200, 200, { fit: "inside", withoutEnlargement: true })
  .webp({ quality: 85 });
const response = new Response(thumbnail);
```

## Cron and resource cleanup

### Cron schedules, defaults, and time zones

**1.4 — Cron time zones.**

`Bun.cron` schedules use local time by default and accept `{ tz }` to select an explicit time zone. `Bun.cron.parse()` rejects `from` timestamps outside the ECMAScript `Date` range.

**1.3.12 — In-process cron jobs.**

`Bun.cron(expression, callback)` runs on a UTC schedule and waits for each callback to settle before scheduling the next run. Jobs keep the process alive by default, support `.unref()`, and are stopped on scope exit with `using` or cleared before a `--hot` reload.

```js
using job = Bun.cron("0 9 * * *", () => {
  console.log("Daily job");
});
```

**1.3.11 — Find the next cron occurrence.**

`Bun.cron.parse(expression, from?)` returns the next matching `Date` in UTC, or `null` if there is no match within about four years. Five-field expressions accept `*`, `,`, `-`, `/`, case-insensitive day and month names, and both `0` and `7` for Sunday, with OR matching when both day fields are restricted and nicknames such as `@yearly`, `@monthly`, `@weekly`, `@daily`, and `@hourly`.

```js
const next = Bun.cron.parse("0 9 * * MON-FRI", new Date());
```

### Referencing event-loop resources (1.2.11)

Use `process.unref(resource)` to let the process exit while the resource is still active and `process.ref(resource)` to make it keep the process alive again. The functions accept timers and custom objects with `ref()` and `unref()` methods or `Symbol.for("nodejs.ref")` and `Symbol.for("nodejs.unref")` hooks.

```js
const interval = setInterval(() => {}, 1000);
process.unref(interval);
```

### Register and remove OS cron jobs (1.3.11)

`await Bun.cron(script, expression, title)` registers a job with `crontab` on Linux, `launchd` on macOS, or Task Scheduler on Windows. The scheduler runs the script's default export's `scheduled(controller)` handler with `controller.cron` and `controller.scheduledTime` (epoch milliseconds), and registering the same title replaces the job until you remove it with `await Bun.cron.remove(title)`.

```js
await Bun.cron("./worker.ts", "30 2 * * MON", "weekly-report");
```

```ts
// worker.ts
export default {
  scheduled({ cron, scheduledTime }: { cron: string; scheduledTime: number }) {
    console.log(cron, new Date(scheduledTime).toISOString());
  },
};
```

### Resource disposal and stacks

**1.3.14 — Native resource-management syntax.**

Bun preserves `using` and `await using` declarations when running code, transpiling with target `bun`, or building for Bun, including compiled and bytecode output. The `browser` and `node` targets emit disposal helpers.

**1.3-guide — Disposable resource stacks.**

Bun provides `DisposableStack` for resources with `Symbol.dispose` and `AsyncDisposableStack` for asynchronous cleanup with `Symbol.asyncDispose`. Disposal attempts every registered cleanup before propagating an error.

```js
const stack = new DisposableStack();
stack.use({ [Symbol.dispose]() { console.log("Closed"); } });
stack.dispose();
```

**1.2-guide — Scope-based resource cleanup.**

Use `using` to dispose Bun servers, spawned processes, TCP sockets and listeners, and `bun:sqlite` databases and statements on scope exit. For example, inside a block, `using server = Bun.serve({ port: 0, fetch: () => new Response("OK") })` closes the server when the block ends.

## JavaScript and WebAssembly

### Cyclic array string conversion

**1.4.1 — Cyclic array string conversion.**

`Array.prototype.join()` and `Array.prototype.toString()` treat a self-reference as an empty element again. For example, `const a = [1]; a.push(a); a.join(",")` returns `"1,"`.

**1.4-4 — Cyclic array string conversion.**

`Array.prototype.join()` and `Array.prototype.toString()` now throw `RangeError` on cyclic arrays.

### Deep equality across object types (1.2.2)

`Bun.deepEquals()` and `expect(...).toEqual()` now distinguish a real `Date` from an object that merely inherits `Date.prototype`. Likewise, `Bun.deepEquals({ 0: 5 }, new Uint8Array([5]))` now returns `false`.

### Iterator membership (1.4-4)

`Iterator.prototype.includes()` is enabled by default. For example, `Iterator.from([1, 2]).includes(2)` returns `true`.

### Precise floating-point summation (1.2.18)

`Math.sumPrecise()` is available for summing an iterable of numbers with a single rounding of the exact sum. For example, `Math.sumPrecise([0.1, 0.2, 0.3, -0.5, 0.1])` returns `0.2`.

### Temporal and equality (1.4-2)

`Temporal` and `Date.prototype.toTemporalInstant()` are available by default. `BUN_JSC_useTemporal=0` disables them. `Bun.deepEquals()`, `toEqual()`, `toStrictEqual()`, and `util.isDeepStrictEqual()` compare Temporal instances by value.

### WebAssembly compilation and memory

**nodejs-compatibility — Enabling WebAssembly Memory64.**

Memory64 is disabled by default. Enable it with `BUN_JSC_useWasmMemory64=1 bun app.js`.

**1.4-3 — WebAssembly memory and compile options.**

Wasm modules can declare multiple memories and run SIMD instructions with the JIT disabled. `WebAssembly.compileStreaming()` and `instantiateStreaming()` accept `compileOptions`.

**1.3.14 — WebAssembly relaxed SIMD and Memory64.**

Bun runs WebAssembly modules using relaxed SIMD instructions such as `f32x4.relaxed_madd` and `i8x16.relaxed_swizzle`. Support for 64-bit Wasm memory now covers atomic and bulk-memory operations and memory growth and size instructions in the optimizing compiler.

**1.2.20 — Streaming WebAssembly.**

Bun supports `WebAssembly.compileStreaming()` and `WebAssembly.instantiateStreaming()` with a fetch response or its promise. For example, `await WebAssembly.instantiateStreaming(fetch("http://localhost:3000/add.wasm"))` returns the module and its instance.

### WebAssembly descriptor fields (1.4.1)

Descriptors returned by `WebAssembly.Module.imports()` and `WebAssembly.Module.exports()` now omit Bun's former `type` field.

### WebAssembly Promise integration (1.4-3)

`WebAssembly.Suspending` and `WebAssembly.promising` are enabled by default. Wrap an async JavaScript import with the former and the calling Wasm export with the latter.

```js
// app.wasm imports env.lookup as (i32) -> i32 and exports run.
const bytes = await Bun.file("app.wasm").arrayBuffer();
const { instance } = await WebAssembly.instantiate(bytes, {
  env: { lookup: new WebAssembly.Suspending(async (id) => id * 2) },
});
await WebAssembly.promising(instance.exports.run)();
```

### WebAssembly wide arithmetic (2026-10-bun-release-notes-1)

WebAssembly wide-arithmetic instructions such as `i64.add128` and `i64.mul_wide_u` are enabled by default.

## Profiling and diagnostics

### Asynchronous stack frames

**1.3.12 — Async stack frames in native errors.**

Errors from native APIs such as `Bun.write()`, `node:fs`, `node:http`, and `node:dns` can now include asynchronous caller frames. `Error.captureStackTrace()` also includes async frames.

**1.2.22 — Async stack traces.**

Error stacks now include asynchronous caller frames across `await` boundaries. For `Error` subclasses, the first frame points to where the error was thrown.

### CPU profiles and sampling

**1.4 — CPU profiling through the environment.**

Set `BUN_CPU_PROFILE=1` to enable profiling in processes whose command-line arguments you do not control, such as framework workers.

**1.3.9 — CPU profiler sampling interval.**

Use `--cpu-prof-interval` with `--cpu-prof` or `--cpu-prof-md` to set the sampling interval in microseconds. The default is 1,000 µs, and Bun warns if neither profiling flag is set.

```sh
bun --cpu-prof --cpu-prof-interval 500 index.js
```

**1.3.7 — Markdown CPU profiles.**

Run `bun --cpu-prof-md app.ts` for a Markdown profile, or `bun --cpu-prof --cpu-prof-md app.ts` to also emit the JSON profile. The Markdown output honors `--cpu-prof-name` and `--cpu-prof-dir`.

**1.3.2 — CPU profile output.**

Run a script with `bun --cpu-prof` to produce a `.cpuprofile` that Chrome DevTools or VS Code can open. Set the filename with `--cpu-prof-name` and the output directory with `--cpu-prof-dir`.

```sh
bun --cpu-prof --cpu-prof-name app.cpuprofile --cpu-prof-dir ./profiles app.js
```

### Heap snapshots and reports

**1.3.10 — ArrayBuffer heap snapshots.**

Pass `"arraybuffer"` as the second argument to `Bun.generateHeapSnapshot("v8", ...)` to get UTF-8 JSON bytes that can go straight to disk.

```js
await Bun.write("heap.heapsnapshot", Bun.generateHeapSnapshot("v8", "arraybuffer"));
```

**1.3.7 — Heap profiling.**

Run `bun --heap-prof app.ts` for a `.heapsnapshot` that opens in Chrome DevTools, or `bun --heap-prof-md app.ts` for a Markdown report with retained sizes and retainer chains. Set the destination with `--heap-prof-dir` and `--heap-prof-name`.

## Platforms and TypeScript declarations

### Alpine Docker base (1.3.2)

Official Alpine Docker images now use Alpine 3.22 on both x64 and arm64 musl builds.

### ARMv8.0 Linux support (1.3.9)

Linux aarch64 builds run on ARMv8.0 processors such as the Cortex-A53. Earlier builds could exit with `SIGILL` on these processors.

### Baseline x64 binaries (1.4-2)

Bun now ships one x64 build for each platform. Existing `-baseline` download URLs and npm packages serve the same binary as their regular counterparts.

### Bash profile selection during installation (1.2.23)

When updating `PATH`, the shell installer now looks for `~/.bash_profile` before `~/.bashrc`.

### Debian Bookworm Docker base (1.2.10)

The standard `oven/bun` Docker image uses Debian Bookworm starting with `oven/bun:1.2.10`.

### FreeBSD and Android builds (1.3.14)

Bun provides first-party native builds for FreeBSD and Android.

### FreeBSD profiling downloads (release-index)

Bun 1.4.1 publishes `bun-freebsd-aarch64-profile.zip` for ARM64 and `bun-freebsd-x64-baseline-profile.zip` for x64.

### Linux glibc requirement (1.4-2)

Bun's glibc builds now require glibc 2.17 or newer. This makes them usable on RHEL and CentOS 7 without a separate compatibility build.

### Linux signal handling (1.2.2)

Bun now uses `SIGPWR` to suspend threads during garbage collection on Linux. Applications can use `SIGUSR1` for their own signal handlers.

### Long paths on Windows (1.2.20)

Bun's executable opts into Win32 long-path support, allowing file operations on Windows paths longer than 260 characters.

### Shell completion command on Windows (1.3.3)

`bun getcompletes` now works on Windows.

### TypeScript and dependency compatibility

**1.3.5 — Node.js 25 types.**

`@types/bun` supports `@types/node@25`, including the `process.noDeprecation` declaration in `@types/node@25.0.2`.

**1.3.3 — React type dependency.**

`@types/bun` no longer depends on `@types/react`.

**1.2.20 — TypeScript 5.9 compatibility.**

`@types/bun` works with TypeScript 5.9 with `skipLibCheck` disabled. The `ArrayBuffer` declaration conflict has been resolved.

### TypeScript loader names (1.3.3)

The `Loader` type now includes `"css"`, `"jsonc"`, `"yaml"`, and `"html"`.

### TypeScript shared globals and environment types

**1.3-guide — TypeScript environment detection.**

`@types/bun` selects environment types based on the project. Enabling TypeScript's DOM library gives DOM declarations precedence, so Bun-specific `WebSocket` options can produce type errors.

**1.2.19 — Global types without the DOM library.**

When the TypeScript DOM library is omitted, Bun's declarations supply Node-compatible types for shared globals such as `EventSource` and `Performance`.

**1.2.8 — Types without the DOM library.**

Bun's declarations support `AbortSignal.abort()`, `AbortSignal.timeout()`, `AbortSignal.any()`, and `BroadcastChannel` when the TypeScript DOM library is omitted. `URLSearchParams` works with `@types/node` whether the DOM library is enabled or omitted.

**1.2.8 — Environment variable types.**

Declarations added to `Bun.Env` now apply to both `Bun.env` and `process.env`.

**1.2.7 — TypeScript declaration compatibility.**

Bun's rewritten declarations resolve conflicts with the Node.js and DOM types, including incompatible iterator types that could make `Buffer.from("a").equals(Buffer.from("b"))` fail to type-check.

### TypeScript type for shell instances (1.2.11)

Use `Bun.$` as a type when storing or passing a configured shell instance.

```ts
const shell: Bun.$ = Bun.$.nothrow();
```

### TypeScript types from import attributes (1.4.1)

With TypeScript 7.1 or later, `bun-types` uses the `with { type }` attribute for `text`, `file`, `md`, `markdown`, `toml`, `yaml`, `jsonc`, `json5`, `xml`, `sqlite`, and `html` imports. Older TypeScript releases continue using the file extension.

```ts
import html from "./index.html" with { type: "text" }; // string
```

### Windows AppContainer support (1.4-2)

Bun can run inside a Windows AppContainer under a lowbox token. `bun install`, `bun run`, `Bun.spawn()`, `child_process.fork()`, and `Bun.Terminal` work inside it.

### Windows console signals (1.3.14)

On Windows, `process.on("SIGHUP", handler)` handles console-window closure and `process.on("SIGBREAK", handler)` handles Ctrl+Break.

### Writable `require.main` type (1.2.20)

Bun's TypeScript declarations allow assignment to `require.main`.

## Hashing, credentials, and identifiers

### Argon2 memory cost (1.4-update-2)

`Bun.password.hash()` requires `memoryCost` of at least `8` for Argon2. `Bun.password.verify()` still accepts hashes generated by Bun 1.3 with a lower value.

### Full-width xxHash64 seeds (1.2.21)

`Bun.hash.xxHash64()` now uses the full seed when it is a `bigint` larger than 32 bits.

### OS credential storage (1.2.21)

`Bun.secrets` stores credentials in macOS Keychain, Linux's keyring via `libsecret`, or Windows Credential Manager. Its asynchronous `set`, `get`, and `delete` methods identify records by `service` and `name`.

```js
import { secrets } from "bun";

const entry = { service: "my-cli", name: "api-token" };
await secrets.set({ ...entry, value: "example-token" });
const token = await secrets.get(entry);
await secrets.delete(entry);
```

### Rapidhash (1.2.16)

`Bun.hash.rapidhash("hello world")` returns a `bigint` non-cryptographic hash.

### UUIDv7 timestamp validation (1.4-update-2)

`Bun.randomUUIDv7()` throws for timestamps at or above `2 ** 48`, `NaN`, invalid `Date` objects, and dates before 1970. Validate supplied timestamps before generating an ID.

## Text and console output

### Arabic numeral formatting (1.4-4)

The `ar` locale now defaults to Latin digits. Pass `{ numberingSystem: "arab" }` to `Intl.NumberFormat` to request Arabic-Indic digits explicitly.

### Color conversion (1.2-guide)

`Bun.color("#f00", "ansi-16m")` returns a true-color ANSI escape sequence. Use `"{rgba}"` as the output format for an object with `r`, `g`, `b`, and `a` fields.

### Console inspection depth (1.2.19)

`console.log()` inspects objects to depth 2 by default. Change it in `bunfig.toml` or override the setting for one run with `bun --console-depth=4 app.js`.

```toml
[run]
console.depth = 4
```

### JSON formatting in console output (1.3.4)

`console.log()` and related console methods support `%j` for JSON output. For example, `console.log("%j", { status: "ok" })` prints `{"status":"ok"}`.

### Terminal widths, wrapping, and slicing

**1.3.11 — Slice styled terminal text.**

`Bun.sliceAnsi()` slices by terminal columns at grapheme boundaries, preserves SGR styles and OSC 8 hyperlinks, and accepts negative offsets from the end. An optional fourth argument supplies an ellipsis that inherits active styles and stays outside hyperlinks, and the `ambiguousIsNarrow` option controls the width of East Asian ambiguous characters.

```js
Bun.sliceAnsi("\x1b[31mhello\x1b[39m", 1, 4); // "\x1b[31mell\x1b[39m"
Bun.sliceAnsi("unicorn", 0, 4, "…"); // "uni…"
Bun.sliceAnsi("unicorn", -4, undefined, "…"); // "…orn"
```

**1.3.9 — Thai and Lao terminal display widths.**

`Bun.stringWidth()` counts Thai SARA AA and SARA AM (U+0E32 and U+0E33) and their Lao equivalents (U+0EB2 and U+0EB3) as one column each. For example, `Bun.stringWidth("คำ")` returns `2`.

**1.3.7 — ANSI-aware text wrapping.**

`Bun.wrapAnsi(text, columns)` wraps by terminal display width and preserves styles and OSC 8 hyperlinks. It wraps at word boundaries and trims whitespace by default. Use `Bun.wrapAnsi(text, 80, { hard: true, ambiguousIsNarrow: false })` to break overlong words and treat ambiguous-width characters as wide.

**1.3.5 — Terminal display widths.**

`Bun.stringWidth()` measures emoji clusters such as flags, skin-tone sequences, and joined family emoji as two columns. It excludes zero-width characters such as U+2060, CSI control sequences, and OSC sequences such as hyperlink markers terminated by BEL or ST.
