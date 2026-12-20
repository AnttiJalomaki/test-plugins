# Runtime APIs and platforms

- [Module loading and runtime resolution](#module-loading-and-runtime-resolution)
- [Files, paths, globs, and watchers](#files-paths-globs-and-watchers)
- [Streams, buffers, and compression](#streams-buffers-and-compression)
- [Data formats, text, and images](#data-formats-text-and-images)
- [CLI, environment, terminals, and shell](#cli-environment-terminals-and-shell)
- [Processes, workers, and scheduling](#processes-workers-and-scheduling)
- [Diagnostics and profiling](#diagnostics-and-profiling)
- [Operating systems and deployment](#operating-systems-and-deployment)
- [FFI and C compilation](#ffi-and-c-compilation)
- [JavaScript, web APIs, and WebAssembly](#javascript-web-apis-and-webassembly)

## Module loading and runtime resolution

### CommonJS detection for ambiguous modules
Version boundary: Changed in Bun 1.2

Bun treats a top-level `"use strict"` directive as a CommonJS signal when the file extension, package type, and module syntax leave the format ambiguous.

Source: <https://bun.sh/blog/bun-v1.2#better-commonjs-detection>

### CommonJS entry-point checks with imports
Version boundary: Changed in Bun 1.2

Bun rewrites `require.main === module` to `import.meta.main`, so the check can appear alongside ESM imports.

Source: <https://bun.sh/blog/bun-v1.2#other-changes>

### JSON directory entry points
Version boundary: Changed in Bun 1.2.1

`bun .` no longer tries to execute `index.json` in the current directory.

Source: <https://bun.sh/blog/bun-v1.2.1#bun-run-no-longer-tries-to-execute-json-files>

### Module resolution through NODE_PATH
Version boundary: Added in Bun 1.2.2

Set `NODE_PATH` to let Bun resolve packages outside the parent `node_modules` directories.

```sh
NODE_PATH=/path/to/global/modules bun run my-script.js
```

Source: <https://bun.sh/blog/bun-v1.2.2#node-path-support>

### Built-in module resolution with `node:`
Version boundary: Changed in Bun 1.2.6

Bun preserves the `node:` prefix when resolving modules. Importing an unknown built-in such as `node:nonexistent` throws `ERR_UNKNOWN_BUILTIN_MODULE` and includes the prefixed name in the message.

Source: <https://bun.sh/blog/bun-v1.2.6#fixed-node-prefix-consistency>

### Preserve symlinks during module resolution
Version boundary: Added in Bun 1.2.9

Run `bun --preserve-symlinks app/index.js` or set `NODE_PRESERVE_SYMLINKS=1`. A package symlinked into the application's `node_modules` can then resolve dependencies installed alongside the symlink.

Source: <https://bun.sh/blog/bun-v1.2.9#added-support-for-preserving-symlinks-during-module-resolution>

### Errors from Bun module resolution
Version boundary: Changed in Bun 1.2.20

Failures from `Bun.resolve()` and `Bun.resolveSync()` consistently throw `Error` objects.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Dynamic imports after a failed require
Version boundary: Changed in Bun 1.3.2

If `require()` or `import.meta.require` fails because an ES module uses top-level `await`, Bun evicts the failed load from the cache so a later dynamic `import()` can load and evaluate the module.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Directory resolution of dot specifiers
Version boundary: Changed in Bun 1.4.0

In `import` or `require()`, `"."` and `".."` resolve through the directory's index or `package.json` `main`. Name the sibling file explicitly if that is what you want to load.

Source: <https://bun.sh/blog/bun-v1.4>

### CSS imports at runtime
Version boundary: Changed in Bun 1.4.0

Runtime `.css` imports export `{}` in place of the absolute file path, including in workers and with `require()`. Bundle `.module.css` imports to obtain a class-name map.

Source: <https://bun.sh/blog/bun-v1.4>

### Extension fallback for wildcard package targets
Version boundary: Changed in Bun 1.4.0

When a wildcard target in `package.json` `exports` or `imports` points to a missing file, Bun retries with known extensions or substitutes `.ts` for `.js`.

Source: <https://bun.sh/blog/bun-v1.4>

### Experimental module graphs
Version boundary: Added in Bun 1.4.3

Experimental `Bun.ModuleGraph` runs app instances in one process with separate module state, `require.cache`, timers, and I/O, without a security sandbox. Use `graph.run(fn, ...args)` to run a function in the graph's context, exposed as `Bun.ModuleGraph.current`, and `graph.dispose()` or `using` to tear it down like `worker.terminate()`.

Source: <https://bun.com/blog/bun-v1.4.3>

## Files, paths, globs, and watchers

### Default values in the fs.Stats constructor
Version boundary: Changed in Bun 1.2.1

Calling `new fs.Stats()` without arguments now yields `undefined` for numeric fields and invalid `Date` objects for timestamps, matching Node.js.

Source: <https://bun.sh/blog/bun-v1.2.1#fs-stats>

### Bigint results from fs.fstatSync()
Version boundary: Changed in Bun 1.2.1

`fs.fstatSync(fd, { bigint: true })` now honors the option and returns `BigIntStats` with bigint numeric fields, including nanosecond timestamps.

Source: <https://bun.sh/blog/bun-v1.2.1#fs-fstatsync-bigint-support>

### Automatic file-writer flushing at exit
Version boundary: Added in Bun 1.2.2

Bun flushes pending writes from `Bun.file(path).writer()` before the process exits. You can omit an explicit `flush()` call if the writes only need to reach the filesystem by exit.

Source: <https://bun.sh/blog/bun-v1.2.2#fixed-vite-build-regression-in-bun-v1-2-1>

### Node filesystem glob APIs
Version boundary: Added in Bun 1.2.2

Bun implements `fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` with single-pattern support only. Array patterns and `withFileTypes` are reserved for later versions.

```js
import { glob } from "node:fs/promises"

for await (const file of glob("**/*.js", {
  cwd: "./src",
  exclude: (path) => path.includes("node_modules"),
})) {
  console.log(file)
}
```

Source: <https://bun.sh/blog/bun-v1.2.2#fs-glob-fs-globsync-and-fs-promises-glob>

### Node filesystem APIs for embedded files
Version boundary: Added in Bun 1.2.3

In a compiled single-file executable, a path imported with `with { type: "file" }` now works with `fs.promises.readFile()`, `fs.promises.stat()`, `fs.statSync()`, and `fs.existsSync()`.

```ts
import { readFile } from "node:fs/promises"
import asset from "./asset.txt" with { type: "file" }

console.log(await readFile(asset, "utf8"))
```

Source: <https://bun.sh/blog/bun-v1.2.3#node-fs-support-for-embedded-files-in-single-file-executables>

### File writer ownership of supplied descriptors
Version boundary: Changed in Bun 1.2.3

Calling `Bun.file(fd).writer().end()` leaves the supplied file descriptor open. Its owner can keep using it and close it separately.

Source: <https://bun.sh/blog/bun-v1.2.3#fixed-file-writer-could-prematurely-close-file-descriptors>

### Nested brace patterns in `Bun.Glob`
Version boundary: Changed in Bun 1.2.4

`Bun.Glob` handles nested brace alternatives. For example, `new Bun.Glob("{a,{d,e}b}/c").match("a/c")` returns `true`.

Source: <https://bun.sh/blog/bun-v1.2.4#fixed-glob-pattern-parsing-for-nested-braces>

### Read-only byte-backed Blob destinations
Version boundary: Changed in Bun 1.2.8

`Bun.write()` throws an error when the destination is a `Blob` created from a `Buffer` or typed array. Blobs created from bytes are always read-only.

Source: <https://bun.sh/blog/bun-v1.2.8>

### Parent directories for empty file writes
Version boundary: Changed in Bun 1.2.8

`Bun.write()` creates missing parent directories even when writing an empty string.

```js
await Bun.write("./new/directory/empty.txt", "");
```

Source: <https://bun.sh/blog/bun-v1.2.8>

### Recursive `mkdirSync()` return paths on Windows
Version boundary: Changed in Bun 1.2.13

When `fs.mkdirSync()` recursively creates an absolute Windows path, the returned path of the first directory created includes the `\\?\` prefix. For example, `mkdirSync("C:\\path\\to\\directory", { recursive: true })` returns `\\?\C:\path` if `C:\path` was the first directory created.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Optional filesystem glob options
Version boundary: Changed in Bun 1.2.17

`fs.glob()`, `fs.promises.glob()`, and `fs.globSync()` accept calls without an options argument, such as `globSync("*.js")` from `node:fs`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Directories in filesystem glob results
Version boundary: Changed in Bun 1.2.18

The `node:fs` APIs `fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` match both directories and files by default.

Source: <https://bun.sh/blog/bun-v1.2.18>

### StatWatcher stop event
Version boundary: Changed in Bun 1.2.18

Calling `.stop()` on the `StatWatcher` returned by `fs.watchFile()` emits its `stop` event asynchronously on the next tick.

Source: <https://bun.sh/blog/bun-v1.2.18>

### File watching ignores access-time changes
Version boundary: Changed in Bun 1.2.18

A change to access time (`atime`) alone does not trigger a `change` event from `fs.watchFile()`.

Source: <https://bun.sh/blog/bun-v1.2.18>

### Pattern arrays in Node filesystem globs
Version boundary: Added in Bun 1.2.19

`fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` accept an array of input patterns. Their `exclude` option also accepts an array of glob patterns as an alternative to a callback.

```js
import { globSync } from "node:fs";

const files = globSync(["**/*.js", "**/*.ts"], { exclude: ["b/**"] });
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### FileHandle.readLines()
Version boundary: Added in Bun 1.3.1

On a file handle from `node:fs/promises`, iterate `file.readLines({ encoding: "utf8" })` with `for await...of`. It handles empty lines and CRLF and accepts the same options as `createReadStream()`.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Async `FileSink.write()` return type
Version boundary: Changed in Bun 1.3.6

The TypeScript return type of `FileSink.write()` now includes `Promise<number>` for pending asynchronous writes.

Source: <https://bun.sh/blog/bun-v1.3.6>

### Recursive and recreated-file watches on Linux
Version boundary: Changed in Bun 1.3.14

On Linux, `fs.watch(dir, { recursive: true })` reports changes inside subdirectories created after the watch starts. A watch on a file also resumes emitting `change` events when the file is deleted, recreated, and then modified.

Source: <https://bun.sh/blog/bun-v1.3.14>

### File mapping offsets
Version boundary: Changed in Bun 1.4.0

`Bun.mmap("data.bin", { offset: 100 })[0]` addresses byte 100 for reads and shared writes. Remove any adjustment for the former page-aligned view.

Source: <https://bun.sh/blog/bun-v1.4>

### File watcher filtering and cancellation
Version boundary: Added in Bun 1.4.0

File watchers accept an `ignore` predicate. `fs.promises.watch()` also accepts an abort signal.

```js
import { watch } from "node:fs/promises";
const controller = new AbortController();
const watcher = watch(".", {
  recursive: true,
  ignore: (path) => path.includes("node_modules"),
  signal: controller.signal,
});
for await (const event of watcher) console.log(event);
```

Source: <https://bun.sh/blog/bun-v1.4>

### Disposable temporary directories and file-handle I/O
Version boundary: Added in Bun 1.4.0

Bun implements `mkdtempDisposable()` and the `FileHandle` methods `pull()` and `writer()` in its Node filesystem APIs.

Source: <https://bun.sh/blog/bun-v1.4>

### Reading Bun files larger than 4 GiB
Version boundary: Changed in Bun 1.4.0

`Bun.file(path).arrayBuffer()` throws `RangeError` for a file larger than 4 GiB.

Source: <https://bun.sh/blog/bun-v1.4>

### Suppressing the slow filesystem warning
Version boundary: Added in Bun 1.4

`BUN_DISABLE_SLOW_FILESYSTEM_WARNING=1 bun install` suppresses the slow filesystem notice.

Source: <https://bun.sh/blog/bun-v1.4>

### File watcher overflow notification
Version boundary: Changed in Bun 1.4

On Linux and Windows, when the kernel's event queue overflows, `fs.watch()` emits a `change` event with a `null` filename to every live watcher.

Source: <https://bun.sh/blog/bun-v1.4>

### Literal path segments in `Bun.Glob`
Version boundary: Changed in Bun 1.4

An explicitly named dotfile segment matches even with `dot: false`. Literal path segments can also traverse symlinked directories with `followSymlinks: false`.

Source: <https://bun.sh/blog/bun-v1.4>

### Recursive directory removal in `node:fs`
Version boundary: Removed in Bun 1.4.0

`fs.rmdir()` throws `ERR_INVALID_ARG_VALUE` for `{ recursive: true }`. Use `fs.rm()` for recursive removal.

```js
import { rm } from "node:fs/promises";
await rm("build", { recursive: true, force: true });
```

Source: <https://bun.sh/blog/bun-v1.4>

### Stream bodies to disk with `Bun.write()`
Version boundary: Changed in Bun 1.4.1

`Bun.write()` streams a `Response`, `Request`, or `ReadableStream` body straight to disk. For example, `await Bun.write("./out.txt", new Response("hello").body)` writes the stream's contents.

Source: <https://bun.sh/blog/bun-v1.4.1#bun-write-path-response-streams-to-disk>

### Recursive `fs.rmdir()` restored
Version boundary: Changed in Bun 1.4.1

`fs.rmdir(path, { recursive: true })` removes the directory recursively again after throwing in Bun 1.4.0.

Source: <https://bun.sh/blog/bun-v1.4.1#node-js-compatibility-improvements>

### Extglobs and brace ranges in `Bun.Glob`
Version boundary: Added in Bun 1.4.4

`Bun.Glob` supports `?(a|b)`, `*(a|b)`, `+(a|b)`, `@(a|b)` and `!(a|b)` within a path segment. Brace ranges support letters, zero-padded numbers and a third value for the step.

```js
const files = new Bun.Glob("src/**/page{01..09..2}.@(js|ts)");
```

Source: <https://bun.com/blog/bun-v1.4.4>

## Streams, buffers, and compression

### Zero-filled buffer allocation
Version boundary: Added in Bun 1.2.1

Run `bun --zero-fill-buffers script.js` to zero-fill all newly allocated buffers, including those from `Buffer.allocUnsafe()`.

Source: <https://bun.sh/blog/bun-v1.2.1#zero-filled-buffers-with-zero-fill-buffers-flag>

### Zstandard compression APIs
Version boundary: Added in Bun 1.2.14

Call `Bun.zstdCompressSync()` and `Bun.zstdDecompressSync()` for synchronous use, or await `Bun.zstdCompress()` and `Bun.zstdDecompress()`. Compression accepts a `level` option.

```js
const compressed = Bun.zstdCompressSync("hello world", { level: 5 });
const decompressed = Bun.zstdDecompressSync(compressed);
```

Source: <https://bun.sh/blog/bun-v1.2.14>

### Zstandard in `node:zlib`
Version boundary: Added in Bun 1.2.17

`node:zlib` supports Zstandard compression and decompression through its synchronous, asynchronous, and streaming APIs.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Consume a ReadableStream directly
Version boundary: Added in Bun 1.2.18

Await `stream.text()`, `stream.json()`, `stream.bytes()`, or `stream.blob()` to consume the stream in one call.

```js
const { stdout } = Bun.spawn({ cmd: ["echo", '{"ready":true}'], stdout: "pipe" });
const data = await stdout.json();
```

Source: <https://bun.sh/blog/bun-v1.2.18>

### Async iterator on terminal and pipe output streams
Version boundary: Changed in Bun 1.2.20

`process.stdout` and `process.stderr` expose `Symbol.asyncIterator` when connected to a TTY or pipe.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Streaming compression and decompression
Version boundary: Added in Bun 1.3.3

`CompressionStream` and `DecompressionStream` accept `"brotli"` and `"zstd"` alongside `"gzip"`, `"deflate"`, and `"deflate-raw"`. Pass either stream to `pipeThrough()` to process data without buffering the whole payload.

```js
const restored = new Blob(["hello"]).stream()
  .pipeThrough(new CompressionStream("zstd"))
  .pipeThrough(new DecompressionStream("zstd"));
```

Source: <https://bun.sh/blog/bun-v1.3.3>

### Streaming UTF-8 text from requests and responses
Version boundary: Added in Bun 1.4.0

`Request.textStream()` and `Response.textStream()` return a `ReadableStream<string>` with UTF-8 decoding across chunk boundaries, a stripped leading BOM, and U+FFFD for invalid sequences.

```js
const response = await fetch("https://example.com");
for await (const chunk of response.textStream()) process.stdout.write(chunk);
```

Source: <https://bun.sh/blog/bun-v1.4>

### Experimental iterator-based streams
Version boundary: Added in Bun 1.4.0

Run `bun --experimental-stream-iter app.js` to enable the experimental `node:stream/iter` and `node:zlib/iter` APIs.

Source: <https://bun.sh/blog/bun-v1.4>

### Bounded Buffer searches
Version boundary: Added in Bun 1.4.0

`Buffer#indexOf()`, `lastIndexOf()`, and `includes()` accept an `end` parameter to limit the search.

Source: <https://bun.sh/blog/bun-v1.4>

### Compression dictionaries in `node:zlib`
Version boundary: Added in Bun 1.4.0

`node:zlib` supports Brotli and Zstandard dictionaries. `zstdCompress()` also accepts explicit `undefined` or `null` options.

Source: <https://bun.sh/blog/bun-v1.4>

### Backpressure in direct readable streams
Version boundary: Changed in Bun 1.4

On a `type: "direct"` `ReadableStream`, the controller's `write()` returns a negative number under backpressure. In `pull(controller)`, use `if (controller.write(chunk) < 0) await controller.flush(true);` to wait for the sink to drain. `@types/bun` exposes the optional `wait` parameter on `flush()`.

Source: <https://bun.sh/blog/bun-v1.4>

### Backpressure for direct stream readers
Version boundary: Changed in Bun 1.4.3

For a `type: "direct"` stream read with `getReader()`, `for await`, or `pipeTo()`, `controller.write()` returns a promise when unread bytes reach `highWaterMark` (64 KiB by default). The promise resolves on the next read, so the producer can pause with `await controller.write(chunk)`.

Source: <https://bun.com/blog/bun-v1.4.3>

## Data formats, text, and images

### `TextDecoder` encoding labels
Version boundary: Changed in Bun 1.2.12

Invalid labels containing a NUL byte, such as `"utf-8\0"`, now throw a `RangeError`. The `encoding` property returns the normalized name for every supported encoding, including `"utf-16be"`.

Source: <https://bun.sh/blog/bun-v1.2.12>

### Boolean coercion for `TextDecoder`'s `fatal` option
Version boundary: Changed in Bun 1.2.12

`TextDecoder` now coerces `fatal` to a boolean. For example, `new TextDecoder("utf-8", { fatal: 1 }).fatal` returns `true`, while `0` and `null` coerce to `false`.

Source: <https://bun.sh/blog/bun-v1.2.12>

### YAML imports and parsing
Version boundary: Added in Bun 1.2.21

Bun can import, require, and bundle `.yaml` and `.yml` files. An import such as `import config from "./config.yaml"` gets the parsed value as the default export. To parse a string at runtime, call `Bun.YAML.parse("enabled: true")`.

Source: <https://bun.sh/blog/bun-v1.2.21>

### Binary input to the YAML parser
Version boundary: Added in Bun 1.2.22

`Bun.YAML.parse()` accepts `Buffer`, `ArrayBuffer`, typed arrays, `DataView`, and `Blob` as well as strings.

Source: <https://bun.sh/blog/bun-v1.2.22>

### YAML parse errors
Version boundary: Changed in Bun 1.2.23

`Bun.YAML.parse()` throws a `SyntaxError` on invalid input.

Source: <https://bun.sh/blog/bun-v1.2.23>

### YAML strings with leading zeros
Version boundary: Changed in Bun 1.3.3

`Bun.YAML.stringify()` now serializes strings such as `"00123"` as YAML strings, preserving their leading zeros when parsed.

Source: <https://bun.sh/blog/bun-v1.3.3>

### YAML 1.2 boolean parsing
Version boundary: Changed in Bun 1.3.5

`Bun.YAML.parse()` now reads unquoted `yes`, `no`, `on`, and `off` in lowercase, with an initial capital, or in uppercase, as well as `y` and `Y`, as strings. For example, `Bun.YAML.parse("enabled: on")` returns `{ enabled: "on" }`.

Source: <https://bun.sh/blog/bun-v1.3.5>

### Tar archives with `Bun.Archive`
Version boundary: Added in Bun 1.3.6

Create a tarball from an object keyed by archive path, or open existing tar data from a `Blob`, typed array, or `ArrayBuffer`. Use `blob()` or `bytes()` to serialize it, `files()` or `files(glob)` to read entries, and `extract(directory)` to unpack it and get the file count.

```js
const archive = new Bun.Archive({ "hello.txt": "Hello!" }, {
  compress: "gzip",
  level: 12, // Optional, from 1 to 12.
});
await Bun.write("hello.tar.gz", archive);
```

Source: <https://bun.sh/blog/bun-v1.3.6>

### Parsing JSONC
Version boundary: Added in Bun 1.3.6

`Bun.JSONC.parse('{ /* app settings */ "ports": [3000,], }')` accepts line and block comments and trailing commas in objects and arrays.

Source: <https://bun.sh/blog/bun-v1.3.6>

### ANSI-aware text wrapping
Version boundary: Added in Bun 1.3.7

Use `Bun.wrapAnsi(text, 20, { hard: true })` to break text at 20 display columns, including long words, while preserving ANSI styles and OSC 8 hyperlinks. The options default to `hard: false`, `wordWrap: true`, `trim: true`, and `ambiguousIsNarrow: true`.

Source: <https://bun.sh/blog/bun-v1.3.7>

### JSON5 APIs and file imports
Version boundary: Added in Bun 1.3.7

Use `Bun.JSON5.parse()` and `Bun.JSON5.stringify()` for JSON5 data. Bun also loads JSON5 files directly with `import settings from "./config.json5"`.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Complete and incremental JSON Lines parsing
Version boundary: Added in Bun 1.3.7

`Bun.JSONL.parse()` returns an array from a complete string or UTF-8 `Uint8Array`, skipping the byte-order mark in byte input. For incremental input, `Bun.JSONL.parseChunk()` returns `values`, `read`, `done`, and `error` so you can advance the buffer by `read` and keep any unconsumed input for the next chunk.

```js
const buffer = '{"id":1}\n{"id":2';
const { values, read, done, error } = Bun.JSONL.parseChunk(buffer);
// values is [{ id: 1 }], done is false, and error is null.
const remainder = buffer.slice(read);
```

Source: <https://bun.sh/blog/bun-v1.3.7>

### Indic conjuncts in `Bun.stringWidth()`
Version boundary: Changed in Bun 1.3.7

Bun applies Unicode's GB9c grapheme rule to Indic conjuncts. For example, `Bun.stringWidth("क्ष")` treats the conjunct as one grapheme cluster and returns a display width of `2`.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Markdown rendering defaults and options
Version boundary: Added in Bun 1.3.8

`Bun.markdown` parses CommonMark with GitHub Flavored Markdown tables, strikethrough, task lists, and permissive autolinks enabled by default. Options include `wikiLinks`, `latexMath`, `headingIds`, and `autolinkHeadings`.

```js
Bun.markdown.html("## Hello", { headingIds: true });
// '<h2 id="hello">Hello</h2>\n'
```

Source: <https://bun.sh/blog/bun-v1.3.8>

### Markdown rendering callbacks
Version boundary: Added in Bun 1.3.8

`Bun.markdown.render()` uses per-element callbacks to produce custom output. A heading callback receives the rendered children and the heading level, and a callback can return `null` to omit the element.

```js
const html = Bun.markdown.render("# Title\n\n![Logo](logo.png)", {
  heading: (children, { level }) => `<h${level} class="title">${children}</h${level}>`,
  paragraph: (children) => `<p>${children}</p>`,
  image: () => null,
});
```

Source: <https://bun.sh/blog/bun-v1.3.8>

### Markdown as React elements
Version boundary: Added in Bun 1.3.8

`Bun.markdown.react()` returns a React Fragment and accepts component overrides keyed by tag name. It defaults to React 19's element format, so pass `reactVersion: 18` for React 18 and older.

```tsx
const element = Bun.markdown.react("# Hello", {
  h1: ({ children }) => <h1 className="title">{children}</h1>,
});
```

Source: <https://bun.sh/blog/bun-v1.3.8>

### Display width of Thai and Lao spacing vowels
Version boundary: Changed in Bun 1.3.9

`Bun.stringWidth()` counts Thai SARA AA and SARA AM (U+0E32 and U+0E33) and their Lao equivalents (U+0EB2 and U+0EB3) as one column each. For example, `Bun.stringWidth("คำ")` returns `2`.

Source: <https://bun.sh/blog/bun-v1.3.9>

### ANSI-aware slicing and truncation
Version boundary: Added in Bun 1.3.11

`Bun.sliceAnsi()` slices by terminal columns at grapheme boundaries, preserves SGR styles and OSC 8 hyperlinks, and accepts negative indices. A truncation marker inherits active SGR styling and stays outside hyperlinks, and the optional `ambiguousIsNarrow` setting controls the width of East Asian ambiguous characters.

```js
Bun.sliceAnsi("\x1b[31mhello\x1b[39m", 1, 4); // "\x1b[31mell\x1b[39m"
Bun.sliceAnsi("unicorn", 0, 4, "…"); // "uni…"
Bun.sliceAnsi("unicorn", -4, undefined, "…"); // "…orn"
```

Source: <https://bun.sh/blog/bun-v1.3.11>

### Markdown list callback metadata
Version boundary: Changed in Bun 1.3.11

`Bun.markdown.render()` now always passes a metadata object as the second argument to `listItem`, with a zero-based `index`, a zero-based list `depth`, and an `ordered` flag. `start` is set only for ordered lists, `checked` only for task items, and the `list` callback now also receives `depth` in its metadata.

```js
Bun.markdown.render("3. First", {
  listItem: (children, { index, start }) =>
    `<li data-number="${(start ?? 1) + index}">${children}</li>`,
});
```

Source: <https://bun.sh/blog/bun-v1.3.11>

### JSON Lines chunk offsets for strings
Version boundary: Changed in Bun 1.3.11

`Bun.JSONL.parseChunk(input, start, end)` now honors the `start` and `end` offsets when `input` is a string.

Source: <https://bun.sh/blog/bun-v1.3.11>

### Markdown in the terminal
Version boundary: Added in Bun 1.3.12

Run `bun ./file.md` to render Markdown as ANSI text on stdout. In code, `Bun.markdown.ansi()` returns the rendered string. Set `colors: false` for plain text, `hyperlinks: true` for clickable links, `columns` for the wrap width, or `kittyGraphics: true` for inline images in compatible terminals.

```js
process.stdout.write(Bun.markdown.ansi("# Hello", { colors: false, columns: 60 }));
```

Source: <https://bun.sh/blog/bun-v1.3.12>

### Built-in image processing with `Bun.Image`
Version boundary: Added in Bun 1.3.14

Start with `new Bun.Image(input)` for a file path, `data:` URL, `ArrayBuffer`, typed array, `Blob`, `BunFile`, or `S3File`, or call `.image()` on a file or blob. Chain `resize(w, h?, { filter, fit, withoutEnlargement })`, `rotate(90|180|270)`, `flip()`, `flop()`, or `modulate({ brightness, saturation })`, then choose `jpeg()`, `png()`, `webp()`, `heic()`, or `avif()` for output. Resize filters include `nearest`, `box`, `bilinear`, `cubic`, `mitchell`, `lanczos2`, `lanczos3`, `mks2013`, and `mks2021`.

```js
await Bun.file("photo.jpg").image().resize(200, 200, { fit: "inside" }).webp({ quality: 85 }).write("thumb.webp");
```

Read output with `bytes()`, `buffer()`, `blob()`, `toBase64()`, or `dataurl()`. Use `metadata()` for image dimensions and format or `placeholder()` for a ThumbHash data URL. A `Bun.Image` also works directly as a request or response body with automatic `Content-Type`.

JPEG, PNG, WebP, GIF, and simple BMP are supported on Linux, macOS, and Windows. TIFF decoding and HEIC decoding and encoding are available on macOS and Windows. AVIF decoding is available on both, while encoding requires Windows or an Apple Silicon Mac.

Source: <https://bun.sh/blog/bun-v1.3.14>

### TOML parsing errors
Version boundary: Changed in Bun 1.4.0

`Bun.TOML.parse()` throws `SyntaxError` in place of `BuildMessage`. Both it and `bunfig.toml` reject unquoted string values, missing newlines between key/value pairs, and integers outside the safe JavaScript integer range.

Source: <https://bun.sh/blog/bun-v1.4>

### XML import values and parser output
Version boundary: Changed in Bun 1.4.0

At runtime and in `bun build`, `import` and `require()` of an XML file return its parsed object and fail on invalid XML. Pass `--loader .xml:file` for the file path, or use `Bun.XML.parse('<p id="a">Hi</p>', { compact: false })` when you need explicit `name`, `attributes`, and `children` fields.

Source: <https://bun.sh/blog/bun-v1.4>

### JSONC parse errors
Version boundary: Changed in Bun 1.4.0

`Bun.JSONC.parse()` throws `SyntaxError` on invalid input, including an empty string.

Source: <https://bun.sh/blog/bun-v1.4>

### YAML cyclic references and NUL bytes
Version boundary: Changed in Bun 1.4.0

`Bun.YAML.parse()` supports cyclic anchors and aliases. It throws `SyntaxError` if the input contains a NUL byte.

Source: <https://bun.sh/blog/bun-v1.4>

### WHATWG encodings in `TextDecoder`
Version boundary: Added in Bun 1.4.0

`TextDecoder` recognizes all Encoding Standard labels, including `iso-8859-5` and its alias `csisolatin5`. Streaming decoding handles multibyte boundaries and BOMs according to the standard.

Source: <https://bun.sh/blog/bun-v1.4>

### CMYK and YCCK JPEG decoding
Version boundary: Added in Bun 1.4.2

`Bun.Image` can decode four-component CMYK and YCCK JPEGs. It converts them to RGB on decode, so all transforms and output formats work with these inputs.

Source: <https://bun.sh/blog/bun-v1.4.2>

### Invalid JSON diagnostics from `.json()`
Version boundary: Changed in Bun 1.4.2

On `Response`, `Blob`, `Bun.file()`, and `proc.stdout`, `.json()` now rejects invalid JSON with the same `SyntaxError` message as `JSON.parse()`.

Source: <https://bun.sh/blog/bun-v1.4.2>

### XML parsing, serialization, and imports
Version boundary: unversioned, documented as of 2026-08-20

`Bun.XML` parses and serializes XML, and Bun can import `.xml` files directly.

Source: <https://bun.sh/blog/bun-v1.4>

### TOML 1.1 support and serialization
Version boundary: unversioned, documented as of 2026-08-20

`Bun.TOML` supports TOML 1.1 and can serialize values with `Bun.TOML.stringify()`.

Source: <https://bun.sh/blog/bun-v1.4>

## CLI, environment, terminals, and shell

### Argument positions in eval and print modes
Version boundary: Changed in Bun 1.2.4

`bun --eval` (`-e`) and `bun --print` (`-p`) omit the `[eval]` placeholder from `process.argv`. User arguments start at index 1, immediately after the Bun executable path.

Source: <https://bun.sh/blog/bun-v1.2.4#fixed-process-argv-in-print-and-eval-modes>

### Preload a script through the environment
Version boundary: Added in Bun 1.2.11

Set `BUN_INSPECT_PRELOAD=./setup.js bun run index.js` to load `setup.js` before the entry point, equivalent to `bun --preload ./setup.js run index.js`.

Source: <https://bun.sh/blog/bun-v1.2.11>

### Command-line arguments from `BUN_OPTIONS`
Version boundary: Added in Bun 1.2.15

Bun parses `BUN_OPTIONS` with shell-like quoting and prepends the resulting arguments to those supplied directly on the command line. It applies to any Bun command.

```sh
BUN_OPTIONS="--config='./my config.toml' --silent" bun run dev.ts
```

Source: <https://bun.sh/blog/bun-v1.2.15>

### Warning suppression through NODE_NO_WARNINGS
Version boundary: Changed in Bun 1.2.19

Bun honors the `NODE_NO_WARNINGS` environment variable to suppress warnings.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Unicode and nested shell brace expansions
Version boundary: Changed in Bun 1.2.20

`$.braces()` accepts patterns containing Unicode characters and supports more deeply nested expansions.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Long values in .env files
Version boundary: Changed in Bun 1.2.20

Environment variable values loaded from `.env` files can exceed 4,096 characters without truncation.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Interactive terminal input after piped stdin
Version boundary: Changed in Bun 1.2.22

After consuming piped stdin, a CLI can read interactive input with `createReadStream("/dev/tty")`. A `tty.ReadStream` also supports `ref()` and `unref()` to control whether it keeps the event loop alive.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Disable automatic .env loading
Version boundary: Added in Bun 1.3.3

Run `bun run --no-env-file index.ts` or set `env = false` at the top level of `bunfig.toml` to disable automatic `.env` loading. Bun loads files supplied explicitly with `--env-file` even when automatic loading is disabled.

Source: <https://bun.sh/blog/bun-v1.3.3>

### Terminal resize notifications on Windows
Version boundary: Changed in Bun 1.3.3

On Windows, Bun now emits the `resize` event on `process.stdout` and sends `SIGWINCH` when the terminal is resized.

Source: <https://bun.sh/blog/bun-v1.3.3>

### Terminal display widths
Version boundary: Changed in Bun 1.3.5

`Bun.stringWidth()` now treats word joiners and more combining and formatting characters as zero-width. It skips CSI sequences with any valid final byte and OSC sequences such as hyperlinks terminated by BEL or ST, and measures flags, skin-tone emoji, and ZWJ emoji as single graphemes (`Bun.stringWidth("👋🏽")` returns `2`).

Source: <https://bun.sh/blog/bun-v1.3.5>

### Built-in REPL
Version boundary: Changed in Bun 1.3.10

`bun repl` runs without downloading a package and supports top-level `await`, ESM imports, and `require()`, with top-level `let` and `const` treated as `var` so bindings persist across inputs. History is saved to `~/.bun_repl_history`, `_` and `_error` hold the last result and error, and `.copy` copies an expression to the clipboard.

Source: <https://bun.sh/blog/bun-v1.3.10>

### Escape flags for Bun Shell echo
Version boundary: Changed in Bun 1.3.10

The built-in `echo` accepts `-e` to enable backslash escapes and `-E` to disable them, including combined flags such as `-ne` and `-en`.

Source: <https://bun.sh/blog/bun-v1.3.10>

### Fallback for an invalid NODE executable
Version boundary: Changed in Bun 1.3.11

`bun run --filter` and `bun run --workspaces` use `NODE` only if it points to an executable. Otherwise Bun searches `PATH` or creates its own `node` symlink.

Source: <https://bun.sh/blog/bun-v1.3.11>

### Environment files when Bun runs as Node.js
Version boundary: Changed in Bun 1.4.0

When Bun runs as `node` through `bun --bun`, `bunx --bun`, or a `node` symlink, it skips automatic loading of `.env`, `.env.local`, and environment-specific `.env` files. Use `node --env-file=.env ./check.js` to load an explicit file in a script.

Source: <https://bun.sh/blog/bun-v1.4>

### Bun Shell globbing and redirects
Version boundary: Changed in Bun 1.4.0

Only unquoted `*`, `**`, and braces written directly in the template expand. Characters from interpolation, shell variables, command substitution, and quotes stay literal, as do `?`, `[...]`, and leading `!`, and a redirect target that expands to multiple words fails with `ambiguous redirect`.

```js
import { $ } from "bun";

await $`echo **/*`;
```

Source: <https://bun.sh/blog/bun-v1.4>

### Runtime environment updates
Version boundary: Changed in Bun 1.4.0

Assigning `process.env.TZ` changes how existing `Date` instances render in local time. Assignments to `process.env` are coerced to strings, and `structuredClone(process.env)` works.

Source: <https://bun.sh/blog/bun-v1.4>

### Process warning flags
Version boundary: Added in Bun 1.4.0

Bun honors `--no-warnings`, `--trace-warnings`, `--trace-deprecation`, `--redirect-warnings`, and `--disable-warning`. The default warning printer is registered as a `warning` listener, so `process.removeAllListeners("warning")` removes it.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-compatible interactive REPL
Version boundary: Added in Bun 1.4.0

Run `bun --interactive` for the Node-compatible REPL, with top-level `await`, multiline continuation, completion, and persistent history. Tools can embed it through `node:repl`.

Source: <https://bun.sh/blog/bun-v1.4>

### Watch-mode restart signal
Version boundary: Added in Bun 1.4.0

`--watch-kill-signal` delivers the configured signal to JavaScript listeners before Bun restarts the script.

Source: <https://bun.sh/blog/bun-v1.4>

### Defaults inherited by new Bun Shell instances
Version boundary: Changed in Bun 1.4

`new $.Shell()` inherits the configured environment, working directory, and throw-on-error defaults.

Source: <https://bun.sh/blog/bun-v1.4>

### Shell completion on Windows
Version boundary: Added in Bun 1.4

`bun getcompletes` works on Windows, so tab completion can be installed there.

Source: <https://bun.sh/blog/bun-v1.4>

### Nested fallback expansion in `.env` files
Version boundary: Changed in Bun 1.4

A `${VAR:-default}` fallback can contain another variable expansion, as in `APP_NAME=${NAME:-${DEFAULT_NAME}}`.

Source: <https://bun.sh/blog/bun-v1.4>

### Removed `bun feedback` command
Version boundary: Removed in Bun 1.4.0

The Bun CLI no longer includes `bun feedback`.

Source: <https://bun.sh/blog/bun-v1.4>

### Buffered writes to `Bun.Terminal`
Version boundary: Changed in Bun 1.4.0

`Bun.Terminal#write()` buffers the full input and returns its length, so resending the portion that has yet to flush duplicates input. `drain` now fires on POSIX.

Source: <https://bun.sh/blog/bun-v1.4>

### Pipes and stdin as explicit environment files
Version boundary: Added in Bun 1.4.1

An explicit `--env-file` accepts process substitution, named pipes, and stdin, as in `echo A=1 | bun --env-file=/dev/stdin app.ts`. Reading from a FIFO blocks until a writer opens it, and automatic `.env*` lookup still skips non-regular files.

Source: <https://bun.sh/blog/bun-v1.4.1#env-file-reads-pipes-fifos-and-dev-stdin>

### Environment files for package commands
Version boundary: Added in Bun 1.4.4

Every package manager command honors `--env-file <file>`, `--no-env-file` and `env = false` in `bunfig.toml`.

Source: <https://bun.com/blog/bun-v1.4.4>

## Processes, workers, and scheduling

### Preload scripts in workers
Version boundary: Added in Bun 1.1.35

Set `preload` in the `Worker` constructor options to load scripts before the worker entrypoint runs.

```js
new Worker("./worker.js", { preload: ["./preload.js"] });
```

Source: <https://bun.sh/blog>

### Process exit after pausing stdin
Version boundary: Changed in Bun 1.2.4

Calling `process.stdin.pause()` immediately after attaching a `data` listener lets the process exit when only that stream would have kept it alive. This also affects consumers such as `readline`.

Source: <https://bun.sh/blog/bun-v1.2.4#fixed-hang-when-calling-pause-on-process-stdin>

### Subprocess timeouts
Version boundary: Added in Bun 1.2.6

Pass `timeout` in milliseconds to `Bun.spawn()` or `Bun.spawnSync()`. For example, `Bun.spawnSync({ cmd: ["sleep", "2"], timeout: 100 }).exitedDueToTimeout` returns `true`.

Source: <https://bun.sh/blog/bun-v1.2.6#timeout-in-bun-spawn>

### Subprocess output limits
Version boundary: Added in Bun 1.2.9

Set `maxBuffer` on `Bun.spawn()`, `Bun.spawnSync()`, or `spawn()` and `spawnSync()` from `node:child_process` to kill a subprocess when its output exceeds the limit in bytes. For example, `Bun.spawnSync({ cmd: ["yes"], maxBuffer: 100 })` kills `yes` after it exceeds 100 bytes of output.

Source: <https://bun.sh/blog/bun-v1.2.9#added-maxbuffer-option-in-bun-spawn-and-node-child-process-spawn>

### Process-level reference controls
Version boundary: Added in Bun 1.2.11

Call `process.ref(value)` to let a resource keep the event loop alive and `process.unref(value)` to let the process exit without waiting for it. Both work with native timers and with objects that expose `ref()` and `unref()` methods or the corresponding symbols.

```js
const timer = setTimeout(() => {}, 1_000);
const resource = {
  [Symbol.for("nodejs.ref")]() { timer.ref(); },
  [Symbol.for("nodejs.unref")]() { timer.unref(); },
};
process.unref(resource);
```

Source: <https://bun.sh/blog/bun-v1.2.11>

### Worker environment data
Version boundary: Added in Bun 1.2.13

Call `setEnvironmentData()` in the parent before creating a worker, then read the value with `getEnvironmentData()` inside the worker. Both functions come from `node:worker_threads`.

```js
// main.js
import { Worker, setEnvironmentData } from "node:worker_threads";
setEnvironmentData("timeout", 1000);
new Worker("./worker.js");

// worker.js
import { getEnvironmentData } from "node:worker_threads";
console.log(getEnvironmentData("timeout")); // 1000
```

Source: <https://bun.sh/blog/bun-v1.2.13>

### Worker creation events
Version boundary: Added in Bun 1.2.13

Creating a `node:worker_threads` worker emits a `"worker"` event on `process`. Register `process.on("worker", (worker) => console.log(worker.threadId))` to observe new workers and their thread IDs.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Unhandled exceptions in Node.js workers
Version boundary: Changed in Bun 1.2.14

When a `node:worker_threads` worker has an unhandled exception, its `"error"` listener receives an `Error` object. The message is available as `error.message`.

Source: <https://bun.sh/blog/bun-v1.2.14>

### Runtime flags for `child_process.fork()`
Version boundary: Added in Bun 1.2.17

Pass runtime flags using `fork("./child.js", { execArgv: ["--smol"] })`. The forked Bun process receives them in `process.execArgv`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Inline script source in `process._eval`
Version boundary: Added in Bun 1.2.17

`process._eval` contains the code string passed to `bun -e` or `bun --eval`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Unhandled promise rejection modes
Version boundary: Added in Bun 1.2.17

Use `bun --unhandled-rejections=warn app.js` to warn on stderr and continue, or use `none` to ignore unhandled rejections. Both `throw` and `strict` raise an uncaught exception, with `throw` terminating immediately and `strict` exiting with a nonzero status even if a later handler triggers the newly supported `rejectionHandled` event on `process`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### ReadableStream input for subprocesses
Version boundary: Added in Bun 1.2.18

Pass a `ReadableStream` as `stdin` to `Bun.spawn()` to stream it directly into the child process.

```js
const stdin = new Response("hello").body;
const child = Bun.spawn({ cmd: ["cat"], stdin, stdout: "pipe" });
console.log(await child.stdout.text());
```

Source: <https://bun.sh/blog/bun-v1.2.18>

### Synchronous subprocess behavior
Version boundary: Changed in Bun 1.3.2

JavaScript timers and microtasks stay paused while `Bun.spawnSync()` or `node:child_process.spawnSync()` waits for the child. Subprocess timeouts work across platforms, including Windows.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Pseudo-terminals for subprocesses
Version boundary: Added in Bun 1.3.5

On POSIX systems (Linux and macOS), pass `terminal` to `Bun.spawn()` so the child sees a TTY. The terminal exposes `write()`, `resize()`, `setRawMode()`, `ref()`, `unref()`, and `close()`. Pass a standalone `new Bun.Terminal(options)` to reuse it across subprocesses, and declare it with `await using` to close it automatically.

```js
const proc = Bun.spawn(["echo", "hello"], {
  terminal: {
    cols: 80,
    rows: 24,
    data(_terminal, chunk) {
      process.stdout.write(chunk);
    },
  },
});
await proc.exited;
proc.terminal.close();
```

Source: <https://bun.sh/blog/bun-v1.3.5>

### Null bytes in subprocess and shell inputs
Version boundary: Changed in Bun 1.3.6

Bun rejects null bytes in `Bun.spawn()` and `Bun.spawnSync()` arguments, environment variables, and Bun Shell template literals.

Source: <https://bun.sh/blog/bun-v1.3.6>

### Piped stdio for Python asyncio subprocesses
Version boundary: Changed in Bun 1.3.10

Pipes from `Bun.spawn()` stay open when a child uses Python's `asyncio.connect_write_pipe()` to attach its output transport, including Python MCP servers that take several seconds to initialize.

Source: <https://bun.sh/blog/bun-v1.3.10>

### OS cron jobs and cron expression parsing
Version boundary: Added in Bun 1.3.11

`Bun.cron(script, expression, title)` registers a job with `crontab` on Linux, `launchd` on macOS, or Task Scheduler on Windows. When the scheduler fires, Bun loads the script and calls its `default.scheduled(controller)` handler with the normalized expression in `controller.cron` and the scheduled timestamp in `controller.scheduledTime`.

```js
// worker.ts
export default {
  scheduled({ scheduledTime }) {
    console.log(new Date(scheduledTime));
  },
};
```

```js
await Bun.cron("./worker.ts", "30 2 * * MON", "weekly-report");
const next = Bun.cron.parse("0 9 * * MON-FRI", new Date());
```

Registering the same title replaces the job. Call `await Bun.cron.remove("weekly-report")` to remove it. `Bun.cron.parse(expression, from?)` finds the next match in UTC and returns a `Date`, or `null` if no match exists within roughly four years. Expressions use five fields with `*`, `,`, `-`, and `/`, and support case-insensitive month and weekday names and nicknames such as `@daily`. If both day-of-month and day-of-week are restricted, either can match, and Sunday can be written as `0` or `7`.

Source: <https://bun.sh/blog/bun-v1.3.11>

### In-process cron callbacks
Version boundary: Added in Bun 1.3.12

`Bun.cron(expression, callback)` runs in the current process on a UTC schedule. Bun schedules the next run after the callback or its returned promise settles. The job keeps the process alive by default. Call `.unref()` to allow it to exit or use `using` to stop the job at scope exit. Under `--hot`, Bun clears jobs before reevaluating modules.

```js
Bun.cron("0 9 * * *", () => console.log("09:00 UTC"));
```

A synchronous throw emits `uncaughtException`, and a rejected promise emits `unhandledRejection`. The process exits with code 1 without a listener for the event. With a listener, the job reschedules.

Source: <https://bun.sh/blog/bun-v1.3.12>

### Exit when the parent process dies
Version boundary: Changed in Bun 1.3.14

The new CLI flag enables this mode with `bun --no-orphans run my-script`. You can also set `BUN_FEATURE_FLAG_NO_ORPHANS=1` or `noOrphans = true` under `[run]` in `bunfig.toml`. On Linux and macOS, Bun exits when its parent dies, even after `SIGKILL`, and recursively kills descendants it spawned on exit. Nested Bun processes inherit the setting. The macOS coverage now includes scripts started through `bun run`, `bunx`, `--filter`, and `--parallel`. The setting is a no-op on Windows.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Replace the current process with `process.execve()`
Version boundary: Added in Bun 1.3.14

`process.execve(execPath, args, env)` replaces the current process on POSIX and never returns on success. It preserves standard I/O, marks other descriptors close-on-exec, and resets the signal mask.

```js
process.execve("/usr/bin/echo", ["echo", "hello"], { PATH: "/usr/bin" });
```

It emits an `ExperimentalWarning` once per process. A worker call throws `ERR_WORKER_UNSUPPORTED_OPERATION` and a Windows call throws `ERR_FEATURE_UNAVAILABLE_ON_PLATFORM`. If the system call fails, Bun prints the error to stderr and aborts.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Windows pseudo-terminals
Version boundary: Added in Bun 1.3.14

`Bun.Terminal` and the `terminal` option in `Bun.spawn()` work on Windows via ConPTY. Termios flags always read as zero and setting them has no effect. If no child is attached, writes are buffered for the next reader without echoing. ConPTY can reorder or coalesce escape sequences in the data callback while preserving their meaning.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Caller-owned extra subprocess file descriptors
Version boundary: Changed in Bun 1.3.14

When an existing file descriptor is passed to `Bun.spawn()` in `stdio[N]` for `N >= 3`, `proc.stdio[N]` returns that descriptor number and the subprocess object leaves it open for the caller.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Cron schedule time zones
Version boundary: Changed in Bun 1.4.0

`Bun.cron()` schedules use local time by default. Pass the `tz` option to choose an explicit time zone.

Source: <https://bun.sh/blog/bun-v1.4>

### Parent-exit cleanup on Windows
Version boundary: Changed in Bun 1.4.0

`--no-orphans` now works on Windows. Bun exits when its parent dies and kills descendants on exit.

Source: <https://bun.sh/blog/bun-v1.4>

### Time zone arguments for `Bun.cron.parse()`
Version boundary: Changed in Bun 1.4.0

`Bun.cron.parse()` interprets schedules in the process's local time zone by default. Use `Bun.cron.parse("0 9 * * *", new Date(), { tz: "UTC" })` to keep interpreting the schedule in UTC.

Source: <https://bun.sh/blog/bun-v1.4>

### Cgroup option inputs and subprocess API support
Version boundary: Added in Bun 1.4.0

On Linux, the `cgroup` option accepts an existing cgroup directory path or an open file descriptor for that directory, including in `Bun.spawnSync()` and through `node:child_process`. The caller must create and configure the cgroup first, a frozen cgroup fails with `EBUSY`, and other platforms ignore the option.

Source: <https://bun.sh/blog/bun-v1.4>

### Worker messaging, shared environment, and introspection
Version boundary: Added in Bun 1.4.0

`node:worker_threads` supports `postMessageToThread()`, the `workerMessage` event, `markAsUntransferable()`, `markAsUncloneable()`, and the worker methods `getHeapStatistics()`, `cpuUsage()`, and `startCpuProfile()`. Pass `{ env: SHARE_ENV }` with `SHARE_ENV` imported from `node:worker_threads` to share a live, writable `process.env` with the worker.

Source: <https://bun.sh/blog/bun-v1.4>

### Worker exit behavior
Version boundary: Changed in Bun 1.4.0

`await worker.terminate()` resolves with the exit code after the worker and any workers it started have stopped, and messages it already posted arrive before `exit`. A worker that reaches an unsettled top-level `await` with no work left exits with code 13, and `process.abort()` in a worker ends only that worker.

Source: <https://bun.sh/blog/bun-v1.4>

### Child process user and group IDs
Version boundary: Added in Bun 1.4.0

`Bun.spawn()`, `Bun.spawnSync()`, and `node:child_process` honor `uid` and `gid` before exec on POSIX, dropping supplementary groups before setting the IDs. Insufficient privileges surface as a synchronous `EPERM`, and Windows reports `ENOTSUP`.

```js
// Run with permission to set the child's UID and GID.
const child = Bun.spawnSync(["id"], { uid: 65534, gid: 65534 });
console.log(child.stdout.toString());
```

Source: <https://bun.sh/blog/bun-v1.4>

### Bun files as extra subprocess descriptors
Version boundary: Changed in Bun 1.4

`Bun.spawn()` accepts `Bun.file(path)` and `Bun.file(fd)` in `stdio[3]` and higher. For example, `Bun.spawn(["sh", "-c", "cat <&3"], { stdio: ["ignore", "inherit", "inherit", Bun.file("input.txt")] })` gives the child the file on descriptor 3.

Source: <https://bun.sh/blog/bun-v1.4>

### Starting a subprocess with an aborted signal
Version boundary: Changed in Bun 1.4.0

If `signal` is already aborted, `Bun.spawn()` and `Bun.spawnSync()` throw `AbortError` before creating a subprocess. The error's `cause` is `signal.reason`.

Source: <https://bun.sh/blog/bun-v1.4>

### Worker messages arrive after `online`
Version boundary: Changed in Bun 1.4.2

A `node:worker_threads` worker now emits `online` before delivering its first message, matching Node.js. A listener registered immediately after awaiting `online` can receive that message.

Source: <https://bun.sh/blog/bun-v1.4.2>

### Assign a subprocess to a Linux cgroup
Version boundary: unversioned, documented as of 2026-08-20

On Linux, use the `cgroup` option in `Bun.spawn()` to place the child in a cgroup before it starts running.

Source: <https://bun.sh/blog/bun-v1.4>

## Diagnostics and profiling

### Worker heap snapshots
Version boundary: Added in Bun 1.2.15

Call `await worker.getHeapSnapshot()` on a `node:worker_threads` worker to capture its heap in V8 heap snapshot format.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Object inspection depth for console.log
Version boundary: Added in Bun 1.2.19

The default depth is `2`. Set `console.depth` under `[run]` in `bunfig.toml`, or override it per run with `bun --console-depth=4 index.js`.

```toml
[run]
console.depth = 4
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### Async caller frames in stack traces
Version boundary: Changed in Bun 1.2.22

Stack traces include caller frames across `await` boundaries. For an `Error` subclass, the first frame now shows where the error was thrown.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Process diagnostic reports on Windows
Version boundary: Added in Bun 1.2.23

On Windows, `process.report.getReport()` returns a diagnostic report object with system information, JavaScript heap statistics, stack traces, and loaded shared libraries.

Source: <https://bun.sh/blog/bun-v1.2.23>

### CPU profiling from the CLI
Version boundary: Added in Bun 1.3.2

Run a script with `--cpu-prof` to record a `.cpuprofile` file that opens in Chrome DevTools or VS Code. Use `--cpu-prof-name` and `--cpu-prof-dir` to set the filename and output directory.

```sh
bun --cpu-prof --cpu-prof-name app.cpuprofile --cpu-prof-dir ./profiles app.ts
```

Source: <https://bun.sh/blog/bun-v1.3.2>

### JSON formatting in console output
Version boundary: Added in Bun 1.3.4

Use `console.log("%j", { status: "ok" })` to print `{"status":"ok"}`. Related console methods also recognize `%j`.

Source: <https://bun.sh/blog/bun-v1.3.4>

### Markdown CPU profiles
Version boundary: Added in Bun 1.3.7

Run `bun --cpu-prof-md app.js` for a Markdown CPU profile, or combine `--cpu-prof` and `--cpu-prof-md` to emit both formats. The Markdown output honors `--cpu-prof-name` and `--cpu-prof-dir`.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Heap profiling from the CLI
Version boundary: Added in Bun 1.3.7

Run `bun --heap-prof app.js` to write a V8-compatible `.heapsnapshot` that Chrome DevTools can open, or `bun --heap-prof-md app.js` for a Markdown report with object listings and retainer chains. Set the snapshot filename and output directory with `--heap-prof-name` and `--heap-prof-dir`.

Source: <https://bun.sh/blog/bun-v1.3.7>

### CPU profiling with `node:inspector`
Version boundary: Added in Bun 1.3.7

Bun supports `Profiler.enable`, `Profiler.disable`, `Profiler.start`, `Profiler.stop`, and `Profiler.setSamplingInterval` on inspector sessions. Both `node:inspector` and `node:inspector/promises` work, and `Profiler.stop` returns the profile in Chrome DevTools Protocol format.

Source: <https://bun.sh/blog/bun-v1.3.7>

### CPU profiler sampling interval
Version boundary: Added in Bun 1.3.9

`--cpu-prof-interval` sets the sampling interval in microseconds and defaults to 1,000 µs (1 ms). Bun warns if the flag is passed without either `--cpu-prof` or `--cpu-prof-md`.

```sh
bun --cpu-prof --cpu-prof-interval 500 index.js
```

Source: <https://bun.sh/blog/bun-v1.3.9>

### V8 heap snapshots as bytes
Version boundary: Added in Bun 1.3.10

Pass `"arraybuffer"` as the second argument to `Bun.generateHeapSnapshot("v8")` to get an `ArrayBuffer` of UTF-8 JSON that can be written directly to disk.

```js
await Bun.write("heap.heapsnapshot", Bun.generateHeapSnapshot("v8", "arraybuffer"));
```

Source: <https://bun.sh/blog/bun-v1.3.10>

### Async stack frames for native errors
Version boundary: Changed in Bun 1.3.12

Async stack traces include callers for errors from native APIs such as `node:fs`, `Bun.write()`, `node:http`, and `node:dns`. `Error.captureStackTrace()` also includes async frames.

Source: <https://bun.sh/blog/bun-v1.3.12>

### CPU profile source positions and line samples
Version boundary: Changed in Bun 1.3.13

In `--cpu-prof` output, `lineNumber` and `columnNumber` now identify the function definition, while `positionTicks` reports per-line samples.

Source: <https://bun.sh/blog/bun-v1.3.13>

### Low-memory events
Version boundary: Added in Bun 1.4

`process.on("memoryPressure", listener)` lets a process release memory in response to an OS notification. The listener receives `"warning"` or `"critical"` on macOS and `"critical"` on Linux and Windows.

```js
const cache = new Map();
process.on("memoryPressure", () => cache.clear());
```

Source: <https://bun.sh/blog/bun-v1.4>

### Tracing and continuous profiling compatibility
Version boundary: Added in Bun 1.4.0

The OpenTelemetry HTTP and filesystem instrumentation packages export spans under Bun, and `shimmer` and `require-in-the-middle` can patch bundled code. `dd-trace` traces requests and `@datadog/pprof` provides continuous profiling.

Source: <https://bun.sh/blog/bun-v1.4>

### Chrome DevTools discovery for Bun processes
Version boundary: Added in Bun 1.4.0

`node:inspector` implements `open()`, `url()`, `close()`, and `waitForDebugger()`. Its Chrome DevTools Protocol discovery endpoints let `chrome://inspect` and VS Code attach to a running Bun process.

```js
import inspector from "node:inspector";
inspector.open(9229, "127.0.0.1");
console.log(inspector.url());
inspector.waitForDebugger();
```

Source: <https://bun.sh/blog/bun-v1.4>

### Trace event files
Version boundary: Added in Bun 1.4.0

Enable Chrome trace-format output with `--trace-events-enabled` and select timer, filesystem, or HTTP events with `--trace-event-categories`. Files default to `node_trace.${rotation}.log`, and `--trace-event-file-pattern` sets a custom pattern.

```sh
bun --trace-events-enabled --trace-event-categories=node.fs.async,node.http app.js
```

Source: <https://bun.sh/blog/bun-v1.4>

### Memory footprint reporting on macOS
Version boundary: Changed in Bun 1.4.3

On macOS, `process.memoryUsage().rss` reports the physical memory footprint shown in Activity Monitor, and `process.resourceUsage().maxRSS` reports its peak.

Source: <https://bun.com/blog/bun-v1.4.3>

### CPU profiling through the environment
Version boundary: unversioned, documented as of 2026-08-20

Set `BUN_CPU_PROFILE=1` to turn on CPU profiling for a Bun process whose flags you cannot set, such as a framework worker.

Source: <https://bun.sh/blog/bun-v1.4>

## Operating systems and deployment

### Linux garbage collection signal
Version boundary: Changed in Bun 1.2.2

On Linux, Bun now uses `SIGPWR` to suspend threads during garbage collection, freeing `SIGUSR1` for application handlers.

Source: <https://bun.sh/blog/bun-v1.2.2#sigpwr-gc-signaling>

### Debian Bookworm Docker base
Version boundary: Changed in Bun 1.2.10

The default `oven/bun` Docker image uses Debian Bookworm starting with the `oven/bun:1.2.10` tag. The previous base was Debian Bullseye.

Source: <https://bun.sh/blog/bun-v1.2.10#docker-image-update-to-debian-bookworm>

### Long paths on Windows
Version boundary: Changed in Bun 1.2.20

Bun supports Windows file paths longer than 260 characters.

Source: <https://bun.sh/blog/bun-v1.2.20>

### OS credential storage
Version boundary: Added in Bun 1.2.21

`Bun.secrets` uses Keychain Services on macOS, `libsecret` on Linux, and Windows Credential Manager. Its `set`, `get`, and `delete` methods are asynchronous and identify each credential by `service` and `name`.

```js
const key = { service: "my-cli", name: "api-token" };
await Bun.secrets.set({ ...key, value: "example-token" });
const token = await Bun.secrets.get(key);
await Bun.secrets.delete(key);
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### Bash PATH updates by the installer
Version boundary: Changed in Bun 1.2.23

The `install.sh` script now prioritizes `~/.bash_profile` over `~/.bashrc` when updating `PATH`.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Alpine Docker base
Version boundary: Changed in Bun 1.3.2

The official Alpine Docker images now use Alpine 3.22 for the x64 and arm64 musl builds.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Windows named-pipe access checks
Version boundary: Changed in Bun 1.3.4

On Windows, `fs.access()` and `fs.accessSync()` can check named-pipe paths such as `\\.\pipe\my-pipe`.

Source: <https://bun.sh/blog/bun-v1.3.4>

### Linux ARMv8.0 compatibility
Version boundary: Changed in Bun 1.3.9

The Linux aarch64 build targets ARMv8.0, so it can run on older ARM64 systems such as Cortex-A53 machines, Raspberry Pi 4, and AWS A1 instances.

Source: <https://bun.sh/blog/bun-v1.3.9>

### Windows ARM64
Version boundary: Added in Bun 1.3.10

Bun runs natively on Windows ARM64. To cross-compile a standalone executable, use `bun build --compile --target=bun-windows-arm64 ./app.ts --outfile myapp`, which adds the `.exe` extension automatically.

Source: <https://bun.sh/blog/bun-v1.3.10>

### CPU counts in Linux containers
Version boundary: Changed in Bun 1.3.12

On Linux, `os.availableParallelism()` and `navigator.hardwareConcurrency` account for cgroup CPU limits. Bun’s thread pool and JIT threads also respect those limits.

Source: <https://bun.sh/blog/bun-v1.3.12>

### Available memory on Linux
Version boundary: Changed in Bun 1.3.13

On Linux, `os.freemem()` reports `MemAvailable` from `/proc/meminfo`, which accounts for reclaimable page cache.

Source: <https://bun.sh/blog/bun-v1.3.13>

### Linux runtime requirements
Version boundary: Changed in Bun 1.3.13

The Linux glibc minimum is 2.17 and the documented minimum kernel is 3.10. On kernels without `memfd_create`, Bun falls back automatically, and `BUN_FEATURE_FLAG_DISABLE_MEMFD=1` forces that fallback.

Source: <https://bun.sh/blog/bun-v1.4>

### Windows console signals
Version boundary: Changed in Bun 1.3.14

On Windows, `process.on("SIGHUP", handler)` receives console-window close events and `process.on("SIGBREAK", handler)` receives Ctrl+Break.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Native builds for FreeBSD and Android
Version boundary: Added in Bun 1.3.14

Bun provides first-party native builds for FreeBSD and Android.

Source: <https://bun.sh/blog/bun-v1.3.14>

### FreeBSD system requirements
Version boundary: Added in Bun 1.3.14

The native runtime works on stock FreeBSD 14.3 or later without extra system packages, with builds for x86-64 and AArch64.

Source: <https://bun.sh/blog/bun-v1.4>

### Experimental Android release builds
Version boundary: Changed in Bun 1.4.0

Bun ships experimental Android binaries for AArch64 and x64 with every release.

Source: <https://bun.sh/blog/bun-v1.4>

### Windows AppContainer support
Version boundary: Added in Bun 1.4.0

Embedders can run Bun inside a Windows AppContainer using a lowbox token. `bun install`, `bun run`, `Bun.spawn`, `child_process.fork`, and `Bun.Terminal` work inside it.

Source: <https://bun.sh/blog/bun-v1.4>

### Baseline-only x64 releases
Version boundary: Changed in Bun 1.4.0

x64 releases ship one baseline binary. Existing `-baseline` download URLs and npm packages serve the same binary as the regular builds, and existing install scripts and `bun upgrade` continue to work.

Source: <https://bun.sh/blog/bun-v1.4>

### CA certificates in Debian images
Version boundary: Changed in Bun 1.4

The final stage of the `oven/bun` Debian and Debian-slim images includes `ca-certificates`, allowing `apt-get` to verify HTTPS repositories.

Source: <https://bun.sh/blog/bun-v1.4>

## FFI and C compilation

### Node-API from Bun's C compiler
Version boundary: Added in Bun 1.2

The experimental `cc()` API from `bun:ffi` can compile C at runtime and call functions that use Node-API. Include `<node/node_api.h>` in the C source and declare the function's signature in `cc({ source, symbols: { hello_napi: { args: ["napi_env"], returns: "napi_value" } } })`. Bun supplies the environment when JavaScript calls the symbol.

Source: <https://bun.sh/blog/bun-v1.2#how-does-it-work>

### Offsets in `bun:ffi` C strings
Version boundary: Changed in Bun 1.2.16

`new CString(pointer, byteOffset)` honors the byte offset when `byteLength` is omitted.

Source: <https://bun.sh/blog/bun-v1.2.16>

### Header and library search paths for `bun:ffi`
Version boundary: Changed in Bun 1.3.7

The built-in C compiler used by `cc()` honors `C_INCLUDE_PATH` for headers and `LIBRARY_PATH` for libraries, including paths outside the standard directories on NixOS.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Typed-array lengths and string returns in `bun:ffi`
Version boundary: Changed in Bun 1.4.0

Use `"buffer_length"` for a typed array's length and pass the same typed array to the pointer and length positions. A signature with `returns: "cstring"` now returns a JavaScript string or `null` for a NULL pointer.

```js
import { dlopen } from "bun:ffi";

const { symbols } = dlopen("libexample.so", {
  get_label: { args: ["buffer", "buffer_length"], returns: "cstring" },
});
const data = new Uint8Array([1, 2, 3]);
const label = symbols.get_label(data, data);
```

Source: <https://bun.sh/blog/bun-v1.4>

### FFI string pointers, N-API types, and JIT requirements
Version boundary: Changed in Bun 1.4.0

A `cstring` callback argument is a string or `null` for a NULL pointer, and `new CString(ptr)` returns a string without `.ptr`, `.byteLength`, or `.arrayBuffer`, so keep the original pointer if you need to free it. `napi_env` and `napi_value` argument types throw `TypeError` outside `cc()`, and FFI entry points throw `TypeError` when the JIT is disabled.

Source: <https://bun.sh/blog/bun-v1.4>

### Built-in C compiler search paths
Version boundary: Changed in Bun 1.4.0

Bun's built-in C compiler honors `C_INCLUDE_PATH` for headers and `LIBRARY_PATH` for libraries.

Source: <https://bun.sh/blog/bun-v1.4>

### FFI on Windows ARM64
Version boundary: Added in Bun 1.4

`bun:ffi` works on Windows ARM64.

Source: <https://bun.sh/blog/bun-v1.4>

### Disable runtime C compilation
Version boundary: Added in Bun 1.4.1

Run `bun --no-ffi-cc ./script.ts` to make `cc()` from `bun:ffi` throw `ERR_FFI_CC_DISABLED`. `--no-addons` also disables `cc()`, and workers inherit both flags without being able to re-enable it.

Source: <https://bun.sh/blog/bun-v1.4.1#no-ffi-cc-disables-cc-from-bun-ffi>

## JavaScript, web APIs, and WebAssembly

### `DOMException` name and cause options
Version boundary: Added in Bun 1.2.13

Pass an options object as the second argument to set both properties, as in `new DOMException("Request failed", { name: "CustomError", cause: new Error("Connection closed") })`.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Math.sumPrecise()
Version boundary: Added in Bun 1.2.18

Bun implements the TC39 Stage 3 `Math.sumPrecise()` proposal for high-precision summation. For example, `Math.sumPrecise([0.1, 0.2, 0.3, -0.5, 0.1])` returns `0.2`.

Source: <https://bun.sh/blog/bun-v1.2.18>

### Runtime feature detection
Version boundary: Added in Bun 1.2.19

`process.features.typescript` reports `"transform"` for Bun's default TypeScript transpilation. Both `process.features.require_module` and `process.features.openssl_is_boringssl` report `true`.

Source: <https://bun.sh/blog/bun-v1.2.19>

### WebAssembly streaming APIs
Version boundary: Added in Bun 1.2.20

`WebAssembly.compileStreaming()` and `WebAssembly.instantiateStreaming()` accept a streaming response, as in `await WebAssembly.instantiateStreaming(fetch(url))`.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Disposable stacks
Version boundary: Added in Bun 1.3

Bun supports `DisposableStack` for resources with `Symbol.dispose` and `AsyncDisposableStack` for asynchronous cleanup with `Symbol.asyncDispose`. If cleanup throws, disposal of the remaining resources continues before the error is rethrown.

Source: <https://bun.sh/blog/bun-v1.3>

### URLPattern
Version boundary: Added in Bun 1.3.4

Bun exposes the global `URLPattern` Web API, which accepts a pattern string or an options object. Use `test()` for a boolean match or `exec()` to get the match and its groups, with `null` for a URL that fails to match.

```js
const pattern = new URLPattern({ pathname: "/users/:id" });
const match = pattern.exec("https://example.com/users/123");
console.log(match?.pathname.groups.id); // "123"
```

Source: <https://bun.sh/blog/bun-v1.3.4>

### Timer timestamps for Next.js 16 Cache Components
Version boundary: Added in Bun 1.3.7

The objects returned by `setTimeout()` and `setInterval()` expose the internal `_idleStart` property used by Next.js 16 Cache Components. It gives the monotonic timestamp in milliseconds when the timer was created or last rescheduled.

Source: <https://bun.sh/blog/bun-v1.3.7>

### WebAssembly relaxed SIMD
Version boundary: Added in Bun 1.3.14

Bun can run WebAssembly modules using relaxed SIMD instructions such as `f32x4.relaxed_madd` and `i8x16.relaxed_swizzle`.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Temporal availability and equality
Version boundary: Changed in Bun 1.4.0

`Temporal` and `Date.prototype.toTemporalInstant` are available by default, with `BUN_JSC_useTemporal=0` opting out. `Bun.deepEquals()`, `toEqual()`, `toStrictEqual()`, and `util.isDeepStrictEqual()` compare Temporal objects by value.

Source: <https://bun.sh/blog/bun-v1.4>

### WebAssembly promise integration and memory support
Version boundary: Added in Bun 1.4.0

JavaScript Promise Integration is enabled by default, with `WebAssembly.Suspending` for async JavaScript imports and `WebAssembly.promising()` for exports that call them. Bun supports memory64, multiple memories, relaxed SIMD, SIMD without a JIT, and `compileOptions` on `WebAssembly.compileStreaming()` and `instantiateStreaming()`.

Source: <https://bun.sh/blog/bun-v1.4>

### UUIDv7 timestamp bounds
Version boundary: Changed in Bun 1.4.0

`Bun.randomUUIDv7()` uses an explicit timestamp as supplied. It rejects `NaN` and timestamps at or above `2 ** 48`.

Source: <https://bun.sh/blog/bun-v1.4>

### Iterator membership checks
Version boundary: Added in Bun 1.4

`Iterator.prototype.includes()` is enabled by default. For example, `Iterator.from(["red", "blue"]).includes("blue")` returns `true`.

Source: <https://bun.sh/blog/bun-v1.4>

### String conversion of cyclic arrays
Version boundary: Changed in Bun 1.4

`Array.prototype.join()` and `Array.prototype.toString()` throw `RangeError` when stringifying a cyclic array.

Source: <https://bun.sh/blog/bun-v1.4>

### WebAssembly module descriptors
Version boundary: Removed in Bun 1.4.1

`WebAssembly.Module.imports()` and `WebAssembly.Module.exports()` now omit the nonstandard `type` field from their descriptors.

Source: <https://bun.sh/blog/bun-v1.4.1#upgraded-javascriptcore>

### Cyclic array string conversion restored
Version boundary: Changed in Bun 1.4.1

`join()`, `toString()`, and `String(arr)` treat a self-reference as empty again. For example, `const arr = [1]; arr.push(arr); arr.join(",")` yields `"1,"`.

Source: <https://bun.sh/blog/bun-v1.4.1#runtime>

### Disable code generation from strings
Version boundary: Changed in Bun 1.4.3

`--disallow-code-generation-from-strings` makes `eval()` and `new Function()` throw throughout the process, including workers. Bun's `=strict` mode also blocks every other string-to-code path, including `node:vm`, `data:` imports, eval workers, `module._compile()`, plugins that return source text, `napi_run_script()`, and the inspector.

```sh
bun --disallow-code-generation-from-strings=strict ./app.js
```

Source: <https://bun.com/blog/bun-v1.4.3>

### WebAssembly wide arithmetic
Version boundary: Changed in Bun 1.4.3

WebAssembly wide arithmetic instructions such as `i64.add128` and `i64.mul_wide_u` are enabled by default.

Source: <https://bun.com/blog/bun-v1.4.3>

### Program code allowed in strict mode
Version boundary: Changed in Bun 1.4.4

`--disallow-code-generation-from-strings=strict` limits execution to Bun built-ins and the program's own files. For a compiled executable, only the code embedded in it counts, so it cannot load JavaScript or TypeScript from disk. Strict mode blocks macros and plugin `contents` for every loader, so plugins must return an `exports` object. In a compiled executable it also blocks `--preload` in `BUN_OPTIONS` and `.txt` or `.md` imports from disk.

Source: <https://bun.com/blog/bun-v1.4.4>
