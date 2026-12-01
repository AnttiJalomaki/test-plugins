# Runtime and Web APIs

Use the batch attributions beside each topic for version-specific behavior.

## Modules, imports, and JavaScript execution

### CSS stylesheet imports

(2.9-guide) Run with `--unstable-raw-imports` to import a CSS file as a constructable `CSSStyleSheet`.

```ts
import sheet from "./styles.css" with { type: "css" };
```

### Default V8 heap limit

(2.1.0-update-2) Deno bases V8's default heap limit on available system memory, so the default can vary across hosts. [Release change](https://github.com/denoland/deno/pull/26868)

### Experimental QuickJS backend

(2.9.5) Deno can use QuickJS as an experimental JavaScript engine backend. [Release change](https://github.com/denoland/deno/pull/36194)

### Katakana middle dot in identifiers

(2.9.0-update-2) U+30FB (`・`) is accepted within identifiers, as in `const 東京・大阪 = 2`. [Release change](https://github.com/denoland/deno/pull/35147)

### Lazy dynamic imports

(2.3.0) An unstable runtime option can defer loading statically analyzable dynamic imports, such as `import("./feature.ts")`, until execution reaches the import.

### Live timezone changes

(2.2-guide) Changes to the `TZ` environment variable update the timezone used by JavaScript APIs in the running process.

### Raw text and byte imports

(2.4-guide) Enable `--unstable-raw-imports` to import text as a `string` or binary data as a `Uint8Array`. Pass the same flag to `deno bundle` or `deno compile` to embed the imported data in the output.

```ts
import message from "./message.txt" with { type: "text" };
import icon from "./icon.png" with { type: "bytes" };
console.log(message, icon.byteLength);
```

(2.8-guide) `import stylesheet from "./style.css" with { type: "text" };` works on stable without a flag. Byte imports using `with { type: "bytes" }` still require `--unstable-raw-imports`.

### Single-threaded V8

(2.3.0) Use `deno run --v8-flags=--single-threaded main.ts` to pass V8's single-threaded flag.

### Stable prototype accessor flag

(2.9-guide) Use the stable `--unsafe-proto` flag to enable the `Object.prototype.__proto__` accessor.

### Temporal and timezone transitions

(2.2.0) With `--unstable-temporal`, call `getTimeZoneTransition("next")` or `getTimeZoneTransition("previous")` on a `Temporal.ZonedDateTime` to find the adjacent timezone offset change. The method returns a zoned date-time or `null` if there is no transition in that direction.

(2.7-guide) The global `Temporal` API is stable. Remove `--unstable-temporal` from commands that use it.

### WebAssembly module imports

(2.1-guide) Deno loads `.wasm` files as modules and uses their exported signatures to type-check TypeScript calls. Wasm modules can also import from TypeScript modules such as `./time.ts`.

```ts
import { add } from "./add.wasm";
console.log(add(1, 2));
```

(2.6-guide) Use `import source` to get a compiled `WebAssembly.Module` and instantiate it with your own imports when needed. For a Wasm file exporting `add`, use:

```js
import source addModule from "./add.wasm";
const { exports } = await WebAssembly.instantiate(addModule);
console.log(exports.add(1, 2));
```

(2.9-guide) An ES module import of a `.wasm` global export now yields its underlying value, such as a number, directly.

## Web Crypto

### AES-OCB key derivation

(2.9.0-update-2) `crypto.subtle.deriveKey()` accepts `{ name: "AES-OCB", length: 256 }` as the derived key algorithm. [Release change](https://github.com/denoland/deno/pull/35426)

### Broadcast channels and shared memory

(2.6-guide) `BroadcastChannel` can be used without an unstable flag to send messages across workers and contexts that open the same named channel.

(2.8.3) Send a `SharedArrayBuffer` with `BroadcastChannel.postMessage(buffer)` to let receivers access the same shared memory.

### ChaCha20-Poly1305 and raw secret key types

(2.8.3) Use the `"raw-secret"` format for raw ChaCha20-Poly1305 keys and pass the nonce as `iv` in the encryption or decryption parameters.

(2.9.5) The Web Crypto `KeyFormat` type now accepts `"raw-secret"`, so `const format: KeyFormat = "raw-secret"` type-checks. [Release change](https://github.com/denoland/deno/pull/35708)

### Post-quantum Web Crypto and key encapsulation

(2.8.2) Web Crypto supports ML-DSA (FIPS 204) for digital signatures and ML-KEM (FIPS 203) for key encapsulation.

(2.8.3) ML-DSA supports `"jwk"` import and export. ML-KEM key handling supports `"raw-seed"`, seed-form PKCS#8, and `"jwk"`.

(2.9-guide) With ML-KEM, use `crypto.subtle.encapsulateBits()` and `decapsulateBits()` for a shared secret, or `encapsulateKey()` and `decapsulateKey()` for a `CryptoKey`.

```ts
const kem = { name: "ML-KEM-768" };
const { publicKey, privateKey } = await crypto.subtle.generateKey(kem, true, [
  "encapsulateBits",
  "decapsulateBits",
]);
const { ciphertext, sharedKey } = await crypto.subtle.encapsulateBits(kem, publicKey);
const recovered = await crypto.subtle.decapsulateBits(kem, privateKey, ciphertext);
```

### Web Crypto algorithms

(2.7-guide) Web Crypto supports `SHA3-256`, `SHA3-384`, and `SHA3-512` for RSA-OAEP key generation, encryption, and decryption. Set the hash when generating the key pair.

```ts
const keyPair = await crypto.subtle.generateKey(
  {
    name: "RSA-OAEP",
    modulusLength: 2048,
    publicExponent: new Uint8Array([1, 0, 1]),
    hash: "SHA3-256",
  },
  false,
  ["encrypt", "decrypt"],
);
```

(2.8-guide) `crypto.subtle.digest()` accepts `"SHA3-256"`, `"SHA3-384"`, and `"SHA3-512"`. Web Crypto supports `"P-521"` for signing, verification, and ECDH derivation.

(2.8.2) Web Crypto adds ChaCha20-Poly1305 for authenticated encryption, SHAKE, cSHAKE, and TurboSHAKE for extendable-output hashing, and SHA-3 for HMAC.

(2.9-guide) Web Crypto adds SLH-DSA signatures for all twelve parameter sets, KangarooTwelve digests, KMAC, and Argon2 key derivation.

### Web Crypto capability checks

(2.8.3) Use the static `SubtleCrypto.supports("digest", "SHA3-256")` to check support for an operation and algorithm before calling it.

### Web Crypto public keys

(2.8.3) Call `crypto.subtle.getPublicKey()` to obtain the public key from a private key, with usages valid for the public key. The `"raw-public"` format is also available for existing asymmetric algorithms.

### Wrapping JWKs with AES-KW

(2.9.0-update-2) When `crypto.subtle.wrapKey()` wraps a key in `jwk` format with AES-KW, Deno pads the serialized JWK to a multiple of eight bytes. [Release change](https://github.com/denoland/deno/pull/35475)

### Zero-length Web Crypto derivation

(2.9.5) `crypto.subtle.deriveBits()` accepts `0` as its length argument. [Release change](https://github.com/denoland/deno/pull/36283)

## Workers, streams, and web platform objects

### `navigator.platform`

(2.7-guide) Deno exposes `navigator.platform` using browser-style values such as `MacIntel`, `Win32`, and `Linux x86_64`.

### Blob URLs for workers

(2.9.0-update-2) After constructing a `Worker` from a blob URL, you can revoke that URL immediately. Deno retains the worker’s entry point for startup. [Release change](https://github.com/denoland/deno/pull/35128)

### Brotli compression streams

(2.7-guide) Use `new CompressionStream("brotli")` to compress data and `new DecompressionStream("brotli")` to decompress it.

### Node error codes on Web API validation

(2.9.5) WHATWG API validation errors carry Node-compatible `code` properties, which callers can use to distinguish validation failures. [Release change](https://github.com/denoland/deno/pull/36288)

### Read-only tags on Event subclasses

(2.9.3) `Event` subclasses can define a read-only `Symbol.toStringTag`, including a getter without a setter. [Release change](https://github.com/denoland/deno/pull/35920)

### Resource timing buffer controls

(2.7.0-update-2) Use `performance.clearResourceTimings()` to clear resource timing entries and `performance.setResourceTimingBufferSize(n)` to set the buffer’s entry limit. [Release change](https://github.com/denoland/deno/pull/31603)

### Streaming text from blobs and HTTP bodies

(2.9.5) Call `textStream()` on a `Blob`, `Request`, or `Response` to read decoded text incrementally as string chunks. [Release change](https://github.com/denoland/deno/pull/35616)

```ts
for await (const chunk of new Response("hello").textStream()) {
  console.log(chunk);
}
```

### Structured cloning and transferable objects

(2.6-guide) `ReadableStream`, `WritableStream`, and `TransformStream` can be transferred to a worker, for example with `worker.postMessage(stream, { transfer: [stream] })`.

(2.8-guide) `Headers`, `Request`, and `Response` can be sent with `postMessage()` when listed for transfer, and those types and all three Web Streams work in a `structuredClone()` transfer list, as in `structuredClone({ response }, { transfer: [response] })`. `Blob`, `File`, `CryptoKey`, `DOMException`, Node's `X509Certificate`, `EventLoopDelayHistogram`, and `RecordableHistogram` can be deep-copied.

(2.8.0) `structuredClone()` rejects file-backed `Blob` objects such as those returned by `openAsBlob()` from `node:fs`.

(2.9.1-update-2) `structuredClone()` rejects `URL` and `URLSearchParams` instances. Pass their string representations when sending these values through APIs that use structured cloning. [Release change](https://github.com/denoland/deno/pull/35423)

### User-Agent Client Hints

(2.9-guide) `navigator.userAgentData` is available in window and worker scopes. For higher-entropy fields, use `await navigator.userAgentData.getHighEntropyValues(["architecture"])`.

### Web Locks

(2.9-guide) Use `navigator.locks.request("config", async () => { /* update config */ })` for exclusive access to a named resource across tasks and workers. The lock is held until the callback settles, and the API also supports shared mode and `navigator.locks.query()`.

## Graphics and images

### Geometry interfaces

(2.8-guide) Run `deno run --unstable-webgpu geometry.ts` to use `DOMPoint`, `DOMRect`, `DOMQuad`, `DOMMatrix`, and the read-only geometry classes.

### GIF and WebP decoding

(2.7-guide) `createImageBitmap()` now accepts GIF and WebP images, for example `await createImageBitmap(await response.blob())` for a WebP response.

### Image data and numeric signals

(2.6-guide) `ImageData` accepts `Float16Array` pixel buffers. `Deno.kill()` and child-process kill methods accept integer signals.

### Offscreen canvas

(2.8-guide) `OffscreenCanvas` is a stable global with `"bitmaprenderer"` and `"webgpu"` rendering contexts, while requests for 2D or WebGL contexts return `null`. Use `new OffscreenCanvas(width, height).getContext("bitmaprenderer")` for an `ImageBitmap` rendering context.

### WebGPU capture

(2.3-guide) Deno adds the WebGPU capture methods `deviceStartCapture` and `deviceStopCapture`.

### WebGPU fallback adapters

(2.3.0) Read `adapter.info.isFallbackAdapter` to detect a fallback adapter. The property moved to `GPUAdapterInfo`.

### Window surface dimensions

(2.0.0) Set `width` and `height` in the `Deno.UnsafeWindowSurface` constructor options.

### Windows SIGHUP handling

(2.4-guide) `Deno.addSignalListener("SIGHUP", handler)` now runs the handler when the console is closed on Windows.

## Files, subprocesses, signals, and storage

### Abortable command output

(2.8.0) `Deno.Command.output()` honors the `signal` given to the command constructor. For example, `await new Deno.Command(Deno.execPath(), { args: ["--version"], signal: AbortSignal.timeout(1000) }).output()` puts a time limit on the subprocess.

### Deferred module evaluation

(2.8-guide) `import defer` loads and parses a module, then evaluates its top-level code on the first access to an export. Use `import defer * as feature from "./feature.ts";` in JavaScript or TypeScript, or `const feature = await import.defer("./feature.ts");` for a dynamic import, then read an export such as `feature.value` when needed.

### Detached subprocesses

(2.4.0) Set `detached: true` on `Deno.Command` to spawn a subprocess that can outlive its parent. Unreference the child and disconnect its standard streams when the parent should exit independently.

```ts
new Deno.Command(Deno.execPath(), {
  args: ["run", "./worker.ts"],
  detached: true,
  stdin: "null",
  stdout: "null",
  stderr: "null",
}).spawn().unref();
```

### Extendable-output digest length

(2.8.3) Pass `outputLength` in the algorithm object for SHAKE, cSHAKE, and TurboSHAKE, as in `await crypto.subtle.digest({ name: "SHAKE128", outputLength: 32 }, new Uint8Array([1]))`.

### File status change time

(2.1.0) The file information returned by `Deno.stat()` now includes `ctime`, the file status change time. The Node filesystem compatibility layer uses this timestamp for its stat results.

### File watcher cleanup and exclusions

(2.0.0) `Deno.FsWatcher.prototype.return()` is no longer deprecated. It can be used to finish iteration when consuming a watcher manually.

(2.9-guide) Pass ignored paths to the filesystem watcher as in `Deno.watchFs(".", { ignore: [".git", "build"] })`.

### Native resource management in JavaScript

(2.3-guide) Deno supports `using` natively in JavaScript with V8 13.5. A `Deno.FsFile` declared with `using` closes when its block exits.

```js
{
  using file = Deno.createSync("data.txt");
  file.writeSync(new TextEncoder().encode("hello"));
}
```

### Non-blocking file locks

(2.7-guide) `FsFile.tryLock(true)` attempts to take an exclusive lock and resolves to `false` if the lock is unavailable.

```ts
using file = await Deno.open("app.lock", { read: true, write: true, create: true });
if (await file.tryLock(true)) {
  console.log("Lock acquired");
  await file.unlock();
}
```

### Piped child-process output

(2.5-guide) The piped `stdout` and `stderr` of a spawned `Deno.ChildProcess` expose async `text()`, `json()`, `bytes()`, and `arrayBuffer()` methods. For example, set `stdout: "piped"` on a `Deno.Command` and read it with `await child.stdout.text()` after spawning.

### Remote KV URL validation

(2.9.0) `Deno.openKv()` validates a remote KV URL when opening the connection. Handle an invalid URL at the open call. [Release change](https://github.com/denoland/deno/pull/35106)

### Self-hosted Deno KV and continuous backups

(release-and-news-index) Deno KV can be self-hosted and supports replicas. Continuous backups can use S3 or GCS. [Deno KV hosting and backups](https://deno.com/blog/kv-is-open-source-with-continuous-backup)

### Truncating paths with symlinks

(2.9.0) Path-based truncation stops at a symbolic link in the final component of the path, leaving its target untouched. [Release change](https://github.com/denoland/deno/pull/35239)

### Unstable subprocess APIs

(2.7.0) The unstable subprocess API adds `Deno.spawn()`, `Deno.spawnAndWait()`, and `Deno.spawnAndWaitSync()`.

(2.7.0-update-2) Pass the command, argument array, and options as separate parameters to `Deno.spawn()`, `Deno.spawnAndWait()`, or `Deno.spawnAndWaitSync()`. [Release notes](https://deno.com/blog/v2.7#new-apis-for-subprocesses)

```ts
await Deno.spawnAndWait("deno", ["--version"], { stdout: "inherit" });
```

### Web Cache requests and storage

(2.9.2) `Cache.keys()` returns the cached requests. For example, `await (await caches.open("assets")).keys()` lists the requests stored in the `assets` cache. [Release change](https://github.com/denoland/deno/pull/35455)

(2.9.4) Deno stores Web Cache data under its origin data directory. [Release change](https://github.com/denoland/deno/pull/36145)
