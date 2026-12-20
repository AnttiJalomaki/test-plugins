# Node.js compatibility

## Node.js versions, addon APIs, and runtime types

### Node-API classification of buffer views
Version boundary: Changed in Bun 1.2.3

`napi_is_buffer()` returns true for views such as `Uint8Array`, `BigUint64Array`, and `DataView`, and for an empty `Buffer`. `napi_is_typedarray()` recognizes `Uint8Array` and `BigUint64Array` as typed arrays.

Source: <https://bun.sh/blog/bun-v1.2.3#node-api-improvements-for-arraybuffer-handling>

### Per-addon Node-API environments
Version boundary: Changed in Bun 1.2.5

Each Node-API addon gets its own `napi_env`, so two addons can store data in their respective environments without sharing the same slot.

Source: <https://bun.sh/blog/bun-v1.2.5#much-better-node-api-compatibility>

### libuv functions for native addons
Version boundary: Added in Bun 1.2.9

Node-API addons can use `uv_mutex_init`, `uv_mutex_init_recursive`, `uv_mutex_lock`, `uv_mutex_trylock`, `uv_mutex_unlock`, `uv_mutex_destroy`, `uv_hrtime`, and `uv_once`.

Source: <https://bun.sh/blog/bun-v1.2.9#more-supported-libuv-symbols>

### Node-API async work callbacks and cancellation
Version boundary: Changed in Bun 1.2.9

`napi_create_async_work()` returns `napi_invalid_arg` for a `NULL` `execute` callback, and queued work still runs with a `NULL` `complete` callback. `napi_cancel_async_work()` can cancel queued work before it starts, and any supplied `complete` callback receives `napi_cancelled`.

Source: <https://bun.sh/blog/bun-v1.2.9#napi-async-work-creation-and-cancelation-fixes>

### String finalizers in older Node-API addons
Version boundary: Changed in Bun 1.2.10

Bun runs string finalizers for older Node-API addons outside ongoing JavaScript execution.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-string-finalizers-in-n-api-native-modules>

### `util.inherits()` in browser builds
Version boundary: Added in Bun 1.2.14

`util.inherits()` is available in bundles built with `bun build --target=browser`.

Source: <https://bun.sh/blog/bun-v1.2.14>

### Reported Node.js version
Version boundary: Changed in Bun 1.2.18

Bun reports `"v24.3.0"` in `process.version` and `"24.3.0"` in `process.versions.node`. The update also changes the reported Node-API version, allowing many native addons built for Node.js 24 to run in Bun.

Source: <https://bun.sh/blog/bun-v1.2.18>

### V8 C++ APIs for native addons
Version boundary: Added in Bun 1.2.19

Bun supports additional V8 C++ APIs used by native Node.js addons, including `v8::Array::New`, `v8::Object::Get`, `v8::Object::Set`, and `v8::Value::StrictEquals`.

Source: <https://bun.sh/blog/bun-v1.2.19>

### V8 value predicates for native addons
Version boundary: Added in Bun 1.3.5

Native Node.js addons can use the V8 C++ methods `v8::Value::IsMap()`, `v8::Value::IsArray()`, `v8::Value::IsInt32()`, and `v8::Value::IsBigInt()` on Bun.

Source: <https://bun.sh/blog/bun-v1.3.5>

### Node-API type checks for async-context callbacks
Version boundary: Changed in Bun 1.3.8

`napi_typeof` returns `napi_function` for callbacks wrapped in `AsyncContextFrame`. This fixes type checks in native addons used with `AsyncLocalStorage.run()`.

Source: <https://bun.sh/blog/bun-v1.3.8>

### Node.js 26 compatibility boundary
Version boundary: Changed in Bun 1.4.0

Bun reports Node.js 26 and `process.versions.modules` is `147`, so packages selecting prebuilt native addons by `NODE_MODULE_VERSION` need a build for `147`. Use `res.writeHead()` in place of the removed `res.writeHeader()`, and drain paused streams by calling size-less `read()` until it returns `null` because it now yields one buffered chunk at a time unless `setEncoding()` is in use.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-API version 10
Version boundary: Changed in Bun 1.4.0

Bun reports Node-API version 10 and ships the Node 26 public headers and five new `NAPI_EXPERIMENTAL` `node_api_*` functions.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-API finalizer order at exit
Version boundary: Changed in Bun 1.3.13

`napi_wrap` finalizers run in last-in, first-out order at process exit. A finalizer can call `napi_delete_reference()`.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-API cleanup on explicit exit
Version boundary: Changed in Bun 1.4.1

Calling `process.exit()` on the main thread now skips native addon finalizers and cleanup hooks, matching Node.js.

Source: <https://bun.com/blog/bun-v1.4.1#node-js-compatibility-improvements>

## Cryptography and Web Crypto

### X25519 key generation
Version boundary: Added in Bun 1.2.1

Pass `"x25519"` to `generateKeyPair()` or `generateKeyPairSync()` from `node:crypto` to generate keys for Diffie-Hellman key exchange.

Source: <https://bun.sh/blog/bun-v1.2.1#x25519-support-in-crypto-generatekeypair>

### HKDF in `node:crypto`
Version boundary: Added in Bun 1.2.6

Bun supports both `hkdf()` and `hkdfSync()` from `node:crypto`. For example, `hkdfSync("sha256", inputKey, salt, "", 32)` derives 32 bytes with no context information.

Source: <https://bun.sh/blog/bun-v1.2.6#hkdf-support>

### Prime generation and checks in `node:crypto`
Version boundary: Added in Bun 1.2.6

Bun implements `generatePrime()`, `generatePrimeSync()`, `checkPrime()`, and `checkPrimeSync()` from `node:crypto`.

Source: <https://bun.sh/blog/bun-v1.2.6#prime-functions-support>

### Lowercase names from `node:crypto`
Version boundary: Changed in Bun 1.2.7

`crypto.getHashes()` and `crypto.getCiphers()` again return lowercase names, such as `sha256` in the hash list.

Source: <https://bun.sh/blog/bun-v1.2.7>

### Explicit `undefined` options in `cipher.setAAD()`
Version boundary: Changed in Bun 1.2.10

In `node:crypto`, `cipher.setAAD()` treats explicit `undefined` values for `options.encoding` and `options.plaintextLength` as omitted.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-node-crypto-setaad-undefined-checks>

### Structured cloning of crypto keys
Version boundary: Added in Bun 1.2.11

`structuredClone()` accepts both `CryptoKey` and `node:crypto` `KeyObject` instances. The `KeyObject` hierarchy includes `SecretKeyObject`, `PublicKeyObject`, and `PrivateKeyObject`.

Source: <https://bun.sh/blog/bun-v1.2.11>

### ArrayBuffer results from prime generation
Version boundary: Changed in Bun 1.2.11

With default options, `node:crypto` provides the prime from `generatePrime()` or `generatePrimeSync()` as an `ArrayBuffer`. Previous Bun releases used a `Buffer`.

Source: <https://bun.sh/blog/bun-v1.2.11>

### SHA-3 in Web Crypto and `node:crypto`
Version boundary: Added in Bun 1.3.13

SHA3-224, SHA3-256, SHA3-384, and SHA3-512 are available to `createHash()` and `createHmac()` and listed by `getHashes()` in `node:crypto`. Web Crypto supports them in `subtle.digest()` and for HMAC signing and verification.

```js
import { createHash } from "node:crypto";
console.log(createHash("sha3-256").update("hello").digest("hex"));
const digest = await crypto.subtle.digest("SHA3-256", new TextEncoder().encode("hello"));
```

Source: <https://bun.sh/blog/bun-v1.3.13>

### X25519 in `SubtleCrypto.deriveBits()`
Version boundary: Added in Bun 1.3.13

`crypto.subtle.deriveBits()` accepts X25519 keys and rejects small-order public keys. Passing `null` or `0` for the length returns the full 32-byte shared secret.

```js
const local = await crypto.subtle.generateKey("X25519", false, ["deriveBits"]);
const peer = await crypto.subtle.generateKey("X25519", false, ["deriveBits"]);
const algorithm = { name: "X25519", public: peer.publicKey };
const bits = await crypto.subtle.deriveBits(algorithm, local.privateKey, null);
```

Source: <https://bun.sh/blog/bun-v1.3.13>

### Post-quantum signatures and encapsulation in Web Crypto
Version boundary: Added in Bun 1.4.0

`crypto.subtle` supports `ML-DSA-44`, `ML-DSA-65`, and `ML-DSA-87` for signing and verification, and `ML-KEM-768` and `ML-KEM-1024` through `encapsulateBits()`, `encapsulateKey()`, `decapsulateBits()`, and `decapsulateKey()`. Keys support `spki`, `pkcs8`, `jwk`, `raw-public`, and `raw-seed` import and export formats.

```js
const { publicKey, privateKey } = await crypto.subtle.generateKey("ML-KEM-768", true, [
  "encapsulateBits", "decapsulateBits",
]);
const { ciphertext } = await crypto.subtle.encapsulateBits({ name: "ML-KEM-768" }, publicKey);
const secret = await crypto.subtle.decapsulateBits({ name: "ML-KEM-768" }, privateKey, ciphertext);
```

Source: <https://bun.sh/blog/bun-v1.4>

### Post-quantum key support in `node:crypto`
Version boundary: Added in Bun 1.4.0

Generate key pairs with `ml-dsa-44`, `ml-dsa-65`, `ml-dsa-87`, `ml-kem-768`, or `ml-kem-1024`. `sign()` and `verify()` support ML-DSA keys, and `createPublicKey()` and `createPrivateKey()` can import PEM, DER, encrypted PKCS#8, and JWK with `kty: "AKP"`. The `node:crypto` `encapsulate()` and `decapsulate()` methods are slated for a later release.

```js
import { generateKeyPairSync, sign, verify } from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("ml-dsa-65");
const data = Buffer.from("hello");
const signature = sign(undefined, data, privateKey);
console.log(verify(undefined, data, publicKey, signature));
```

Source: <https://bun.sh/blog/bun-v1.4>

### Argon2 memory cost validation
Version boundary: Changed in Bun 1.4.0

`Bun.password.hash()` requires a `memoryCost` of at least `8` for Argon2. Hashes produced by Bun 1.3 with a lower cost still verify.

Source: <https://bun.sh/blog/bun-v1.4>

### Argon2 in `node:crypto`
Version boundary: Added in Bun 1.4.1

`argon2()` and `argon2Sync()` now implement `argon2d`, `argon2i`, and `argon2id`. The async form runs on the thread pool and takes a callback.

```js
import { argon2Sync } from "node:crypto";

const tag = argon2Sync("argon2id", {
  message: "pw",
  nonce: "saltsalt",
  parallelism: 1,
  tagLength: 32,
  memory: 8,
  passes: 1,
});
```

Source: <https://bun.sh/blog/bun-v1.4.1#node-crypto-supports-crypto-argon2-and-crypto-argon2sync>

### Default digest for EC signatures
Version boundary: Changed in Bun 1.4.1

In `node:crypto`, `crypto.sign(null, data, ecKey)` now defaults to SHA-256 for an elliptic-curve key.

Source: <https://bun.com/blog/bun-v1.4.1#node-js-compatibility-improvements>

### RSA signature digests in `node:crypto`
Version boundary: Changed in Bun 1.4.5

RSA signatures using SHA-3, SHA-512/224, SHA-512/256, or RIPEMD-160 now work in `node:crypto`. These combinations previously threw `ERR_OSSL_RSA_UNKNOWN_ALGORITHM_TYPE`.

Source: <https://bun.sh/blog/bun-v1.4.5>

### Key types, ciphers, and engines in node:crypto
Version boundary: unversioned, documented as of 2026-12-20

`node:crypto` lacks the `ed448`, `x448`, `rsa-pss`, `dsa`, and `dh` key types and the CCM, OCB, XTS, and `chacha20-poly1305` ciphers. Its EC curves are limited to P-224, P-256, P-384, and P-521.

`setEngine()` throws, `setFips()` has no effect, and `secureHeapUsed()` returns `undefined`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Web Crypto algorithm support
Version boundary: unversioned, documented as of 2026-12-20

`SubtleCrypto` provides `supports()` and `getPublicKey()` and supports `ChaCha20-Poly1305`. It lacks Node’s experimental `Ed448`, `X448`, `AES-OCB`, `Argon2*`, `cSHAKE*`, `KMAC*`, `KT128`/`KT256`, `TurboSHAKE*`, and `ML-KEM-512` algorithms.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Key compatibility in `node:crypto`
Version boundary: unversioned, documented as of 2026-12-21

`dh` keys can be generated from a `group` or `prime` and passed to `diffieHellman()`. Importing, exporting, and cloning these keys are unavailable. `createDiffieHellman()` and `getDiffieHellman()` work. The `ml-kem-512` key type is unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## VM, modules, and runtime internals

### Function compilation in `node:vm`
Version boundary: Added in Bun 1.2.6

Bun supports `compileFunction()` from `node:vm`. For example, `compileFunction("return value + 1", ["value"])(2)` returns `3`.

Source: <https://bun.sh/blog/bun-v1.2.6#implemented-vm-compilefunction-from-node-vm>

### Explicit `undefined` options in `node:vm`
Version boundary: Changed in Bun 1.2.7

`vm.runInNewContext()` uses the defaults when `timeout`, `cachedData`, or `produceCachedData` is explicitly set to `undefined`.

Source: <https://bun.sh/blog/bun-v1.2.7>

### Compiled code caching in `vm.Script`
Version boundary: Added in Bun 1.2.12

Bun supports the `produceCachedData` and `cachedData` options in `node:vm`'s `Script` constructor. Use `script.createCachedData()` to retrieve compiled data and pass it to another `Script` created from the same source.

```js
import { Script } from "node:vm";

const code = "40 + 2";
const script = new Script(code, { produceCachedData: true });
const cachedData = script.createCachedData();
const reusedScript = new Script(code, { cachedData });
console.log(reusedScript.runInThisContext()); // 42
```

Source: <https://bun.sh/blog/bun-v1.2.12>

### ECMAScript modules in `node:vm`
Version boundary: Added in Bun 1.2.15

`vm.SourceTextModule` evaluates ECMAScript modules in a VM context. Return dependency modules from the linker using the same context, then evaluate the entry module and read its exports through `namespace`.

```js
import vm from "node:vm";

const context = vm.createContext({});
const entry = new vm.SourceTextModule(
  'import { n } from "./dep.js"; export const result = n + 1;',
  { context },
);
await entry.link(async () => new vm.SourceTextModule("export const n = 41;", { context }));
await entry.evaluate();
console.log(entry.namespace.result); // 42
```

Source: <https://bun.sh/blog/bun-v1.2.15>

### Synthetic modules in `node:vm`
Version boundary: Added in Bun 1.2.16

Declare the export names in `vm.SyntheticModule` and assign their values with `this.setExport()` in the evaluation callback. Link and evaluate the module before reading its exports.

```js
import vm from "node:vm";

const module = new vm.SyntheticModule(["answer"], function () {
  this.setExport("answer", 42);
});
await module.link(() => {});
await module.evaluate();
console.log(module.namespace.answer); // 42
```

Source: <https://bun.sh/blog/bun-v1.2.16>

### Node-compatible HTTP parser binding
Version boundary: Added in Bun 1.2.16

Code that uses Node.js's low-level `HTTPParser` can load it through `process.binding("http_parser")` or `node:_http_common`.

```js
const { HTTPParser } = process.binding("http_parser");
const parser = new HTTPParser();
parser.initialize(HTTPParser.REQUEST, {});
parser.execute(Buffer.from("GET / HTTP/1.1\r\nHost: example.com\r\n\r\n"));
```

Source: <https://bun.sh/blog/bun-v1.2.16>

### vm.constants.DONT_CONTEXTIFY
Version boundary: Added in Bun 1.2.19

Pass `vm.constants.DONT_CONTEXTIFY` in place of a context object to make the new context's `globalThis` behave more like a typical global object. With `vm.createContext()`, it is the same object returned to the caller.

```js
import vm from "node:vm";

const context = vm.createContext(vm.constants.DONT_CONTEXTIFY);
console.log(vm.runInContext("globalThis", context) === context); // true
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### Source map inspection in node:module
Version boundary: Added in Bun 1.2.19

`node:module` exports `findSourceMap()` and `SourceMap`. Construct a `SourceMap` from a source map payload and use `.findEntry(line, column)` to look up the original location for a generated position.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Exceptions from Node-style callbacks
Version boundary: Changed in Bun 1.4.0

Exceptions thrown in `node:fs`, `node:dns`, and `crypto.pbkdf2()` callbacks now reach `uncaughtException` in place of `unhandledRejection`. Exceptions in TLS `onread` callbacks and `secureConnection` listeners also become uncaught exceptions.

Source: <https://bun.sh/blog/bun-v1.4>

### `SourceTextModule` linking and VM microtasks
Version boundary: Added in Bun 1.4.0

`vm.SourceTextModule` supports `moduleRequests`, `linkRequests()`, `instantiate()`, and `hasTopLevelAwait()`, and evaluation can resume after top-level `await`. `vm.createContext()` supports `{ microtaskMode: "afterEvaluate" }`.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-compatible interactive REPL
Version boundary: Added in Bun 1.4.0

Run `bun --interactive` for the Node-compatible REPL, with top-level `await`, multiline continuation, completion, and persistent history. Tools can embed it through `node:repl`.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-compatible compile cache
Version boundary: Added in Bun 1.4.0

Set `NODE_COMPILE_CACHE` or call `enableCompileCache()` from `node:module` to persist bytecode between runs.

```sh
NODE_COMPILE_CACHE=~/.cache/bun bun app.js
```

Source: <https://bun.sh/blog/bun-v1.4>

### Disable code generation from strings
Version boundary: Changed in Bun 1.4.3

`--disallow-code-generation-from-strings` makes `eval()` and `new Function()` throw throughout the process, including workers. Bun's `=strict` mode also blocks every other string-to-code path, including `node:vm`, `data:` imports, eval workers, `module._compile()`, plugins that return source text, `napi_run_script()`, and the inspector.

```sh
bun --disallow-code-generation-from-strings=strict ./app.js
```

Source: <https://bun.com/blog/bun-v1.4.3>

### Error handling in node:domain
Version boundary: unversioned, documented as of 2026-12-20

A domain catches only synchronous errors thrown inside `run()` or `bind()` and errors emitted by emitters registered through `add()`. Timer, `process.nextTick`, promise, and other async callback errors bypass the domain, and `Domain.members` is unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Module hooks and source map lookup
Version boundary: unversioned, documented as of 2026-12-20

Bun supports overriding `require.cache` and `module._resolveFilename`, but `module.register()` and `syncBuiltinESMExports()` have no effect, and `registerHooks()` is unavailable. `findSourceMap()` always returns `undefined`, and Bun lacks `getSourceMapsSupport()`, `setSourceMapsSupport()`, `Module#load()`, `findPackageJSON()`, `stripTypeScriptTypes()`, and `module.isPreloading`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Serialization and profiling in node:v8
Version boundary: unversioned, documented as of 2026-12-20

`serialize()` and `deserialize()` use JavaScriptCore’s wire format, so those payloads are incompatible with V8’s format. `Serializer`, `Deserializer`, `queryObjects()`, `startCpuProfile()`, `startHeapProfile()`, `takeCoverage()`, `stopCoverage()`, and `promiseHooks` are unavailable, and `setFlagsFromString()` ignores its input.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### VM dynamic import and memory reporting
Version boundary: unversioned, documented as of 2026-12-20

The VM module classes are available without `--experimental-vm-modules`. If `importModuleDynamically` returns a promise for a `vm.Module`, `import()` resolves to the `vm.Module` object itself, and `vm.measureMemory()` reports whole-heap figures for every context.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### WASI command execution and exit behavior
Version boundary: unversioned, documented as of 2026-12-20

`bun ./program.wasm` runs a WASI command directly, or use `WASI.start()` with `wasiImport` when instantiating the module yourself. `getImportObject()`, `initialize()`, and `sock_accept` are unavailable, and Bun ignores `version`, `stdin`, `stdout`, `stderr`, and `returnOnExit`, so `proc_exit` exits the Bun process.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### CommonJS loader overrides
Version boundary: unversioned, documented as of 2026-12-21

`module._load` and `module._pathCache` have no effect on module loading. The compatibility docs recommend `Bun.plugin()` for loader hooks.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### VM interrupt and code generation options
Version boundary: unversioned, documented as of 2026-12-21

`node:vm` supports `breakOnSigint` and `codeGeneration` options.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Compatibility for HTTP, sockets, and DNS

### UDP multicast membership
Version boundary: unversioned, documented as of 2026-12-20

`addMembership()` leaves an unbound `node:dgram` socket unbound. Call `bind()` before joining a multicast group.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### DNS resolver limitations
Version boundary: unversioned, documented as of 2026-12-20

`node:dns` lacks `resolveTlsa()` and ignores the `Resolver` option `maxTimeout`. Only the promise-based `dns.promises.Resolver` can be subclassed.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### HTTP server listeners
Version boundary: unversioned, documented as of 2026-12-20

`http.Server` has a separate class hierarchy from `net.Server` and ignores the `listen(handle)` overload and the `fd`, `ipv6Only`, and `signal` listen options. The server’s `keepAlive` and `keepAliveInitialDelay` options have no effect.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### HTTPS server and socket APIs
Version boundary: unversioned, documented as of 2026-12-20

`https.Server` uses `http.Server` with TLS options and lacks `setSecureContext()`, `addContext()`, `SNICallback`, and `handshakeTimeout` support. HTTPS uses its own request socket type, with `encrypted`, `authorized`, and `servername` available and `getPeerCertificate()` and `getCipher()` absent.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Cluster load balancing for HTTP
Version boundary: unversioned, documented as of 2026-12-20

Each cluster worker’s HTTP or HTTPS server binds its own socket. HTTP request load balancing across workers is supported only on Linux via `SO_REUSEPORT`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Ignored HTTP/2 options
Version boundary: unversioned, documented as of 2026-12-20

`node:http2` accepts but ignores `maxDeflateDynamicTableSize`, `peerMaxConcurrentStreams`, `streamResetBurst`, `streamResetRate`, and `maxOriginSetSize`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### TCP file descriptor handling
Version boundary: unversioned, documented as of 2026-12-20

`net.Server.listen(handle)` only accepts a handle of the form `{ fd }`. `new net.Socket({ fd })` wraps an existing descriptor for writes only, and `BlockList` lacks `toJSON()` and `fromJSON()`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### TLS session resumption and socket methods
Version boundary: unversioned, documented as of 2026-12-20

`node:tls` lacks `pskCallback`, OCSP stapling through `requestOCSP`, and the server’s `'newSession'` and `'resumeSession'` events. Bun ignores `ticketKeys`, so resumption cannot span processes.

`tlsSocket.renegotiate()` always fails, while `getEphemeralKeyInfo()` and `getSharedSigalgs()` return no information.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Request options and response headers
Version boundary: unversioned, documented as of 2026-12-20

`fetch()` ignores `integrity`, and `Request` ignores `credentials`, `integrity`, `referrer`, and `referrerPolicy` and lacks `keepalive` and `duplex`. A string-backed `Response` omits the default `content-type` from its `headers`, although `Bun.serve()` still sends it.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Fetch and WebSocket diagnostic events
Version boundary: unversioned, documented as of 2026-12-21

`fetch()` and `WebSocket` publish `undici:*` channels except `undici:proxy:connected`. The `socket` field holds connection addresses and `connector` is `undefined`. A subscriber to `undici:request:create` can change only request headers, `request.host`, and `request.reset`.

Subscribe to an `undici:client:*` or `undici:request:*` channel before the request starts. Body-chunk channels must already have a subscriber when `fetch()` is called to receive chunks for that request or its redirects. Trailers are always empty. Bun omits informational responses and body chunks from followed redirects or files served with `sendfile`. `undici:websocket:socket_error` reports a failed write only when the connection to the server, or to the proxy if present, uses TLS.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### DNS caching and address-family order
Version boundary: unversioned, documented as of 2026-12-21

`dns.lookup()` accepts an empty hostname, and `dns.resolve*()` caches answers for their TTL up to one hour. Calling `dns.setDefaultResultOrder()` on the main thread also sets which address family `fetch()` and `Bun.connect()` try first throughout the process, including workers. Calling it from a worker changes only that worker's `dns.lookup()` default.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Listening on an HTTP file descriptor
Version boundary: unversioned, documented as of 2026-12-21

`http.Server.listen({ fd })` accepts a file descriptor on platforms other than Windows.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### HTTPS server TLS controls and sockets
Version boundary: unversioned, documented as of 2026-12-21

`https.Server` extends `tls.Server`. It supports `setSecureContext()`, `addContext()`, `getTicketKeys()`, `setTicketKeys()`, `SNICallback`, and ALPN through `ALPNProtocols` or `ALPNCallback`. It emits `'secureConnection'`, `'tlsClientError'`, and `'keylog'`. Both client sockets and server request sockets are `tls.TLSSocket` instances.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Shared cluster sockets for HTTP and HTTPS
Version boundary: unversioned, documented as of 2026-12-21

On platforms other than Windows, HTTP and HTTPS servers in cluster workers share a socket through the primary when listening on a Unix socket path, port `0`, or `listen({ fd })`. Each worker accepts connections on that socket as with `SCHED_NONE`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Pre-shared keys in `node:tls`
Version boundary: unversioned, documented as of 2026-12-21

Use `pskCallback` with `maxVersion: "TLSv1.2"` and select PSK cipher suites with `ciphers`, for example `ciphers: "PSK"`. TLS 1.3 never calls the callback. With TLS 1.3 enabled, a server with a certificate, including one selected by SNI, also accepts TLS 1.3 clients without the key.

A PSK handshake carries no certificate. Set the client's `checkServerIdentity` to `(host, cert) => (cert.raw ? tls.checkServerIdentity(host, cert) : undefined)`. A PSK does not satisfy `requestCert`.

Resumption skips the callback. With a PSK callback, a server resumes sessions only if its context has a `sessionIdContext` and the session was issued under that context for the same server name. A key can hold up to 512 bytes. An identity or `pskIdentityHint` can hold up to 256 bytes.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Global WebSocket binary message type
Version boundary: unversioned, documented as of 2026-12-21

The global `WebSocket` defaults to `binaryType: "nodebuffer"`, so binary messages arrive as `Buffer` objects. Node.js defaults to `"blob"`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Compatibility for workers, processes, and diagnostics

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

### Worker heap snapshots
Version boundary: Added in Bun 1.2.15

Call `await worker.getHeapSnapshot()` on a `node:worker_threads` worker to capture its heap in V8 heap snapshot format.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Recording histograms with `node:perf_hooks`
Version boundary: Added in Bun 1.2.15

`createHistogram()` now records samples and reports statistics. Set the range and precision with `const histogram = createHistogram({ lowest: 1, highest: 1_000_000, figures: 3 })`, then call `histogram.record(100)` and read quantiles with `histogram.percentile(50)`.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Runtime flags for `child_process.fork()`
Version boundary: Added in Bun 1.2.17

Pass runtime flags using `fork("./child.js", { execArgv: ["--smol"] })`. The forked Bun process receives them in `process.execArgv`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Inline script source in `process._eval`
Version boundary: Added in Bun 1.2.17

`process._eval` contains the code string passed to `bun -e` or `bun --eval`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Warning suppression through NODE_NO_WARNINGS
Version boundary: Changed in Bun 1.2.19

Bun honors the `NODE_NO_WARNINGS` environment variable to suppress warnings.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Event loop delay histograms
Version boundary: Added in Bun 1.2.22

`monitorEventLoopDelay()` from `node:perf_hooks` returns an `IntervalHistogram`. Call `enable()` and `disable()` to start and stop sampling, and read values such as `histogram.percentile(99)` in nanoseconds.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Node-compatible workers, cluster, and WebSockets
Version boundary: Added in Bun 1.4

`node:worker_threads` supports `resourceLimits`, `stdout`, `stderr`, and `eval`, and `node:cluster` can share a listening socket across workers. The `ws` client emits `"upgrade"` and `"unexpected-response"`, and Bun implements `node:repl`, `node:trace_events`, and `node:domain`.

Source: <https://bun.sh/blog/bun-v1.4>

### Worker messaging, shared environment, and introspection
Version boundary: Added in Bun 1.4.0

`node:worker_threads` supports `postMessageToThread()`, the `workerMessage` event, `markAsUntransferable()`, `markAsUncloneable()`, and the worker methods `getHeapStatistics()`, `cpuUsage()`, and `startCpuProfile()`. Pass `{ env: SHARE_ENV }` with `SHARE_ENV` imported from `node:worker_threads` to share a live, writable `process.env` with the worker.

Source: <https://bun.sh/blog/bun-v1.4>

### Worker exit behavior
Version boundary: Changed in Bun 1.4.0

`await worker.terminate()` resolves with the exit code after the worker and any workers it started have stopped, and messages it already posted arrive before `exit`. A worker that reaches an unsettled top-level `await` with no work left exits with code 13, and `process.abort()` in a worker ends only that worker.

Source: <https://bun.sh/blog/bun-v1.4>

### `node:cluster` scheduling and handle passing
Version boundary: Added in Bun 1.4.0

Bun supports round-robin scheduling, `cluster.SCHED_NONE` shared handles, UDP clustering, and passing a socket to a worker with `worker.send(message, socket)`.

Source: <https://bun.sh/blog/bun-v1.4>

### Process warning flags
Version boundary: Added in Bun 1.4.0

Bun honors `--no-warnings`, `--trace-warnings`, `--trace-deprecation`, `--redirect-warnings`, and `--disable-warning`. The default warning printer is registered as a `warning` listener, so `process.removeAllListeners("warning")` removes it.

Source: <https://bun.sh/blog/bun-v1.4>

### Scoped `AsyncLocalStorage` values
Version boundary: Added in Bun 1.4.0

`AsyncLocalStorage` accepts `name` and `defaultValue`. A `using` declaration with `withScope()` restores the previous store when the scope exits.

```js
import { AsyncLocalStorage } from "node:async_hooks";
const store = new AsyncLocalStorage({ name: "requestId", defaultValue: "-" });
{
  using scope = store.withScope("request-1");
  console.log(store.getStore()); // request-1
}
console.log(store.getStore()); // -
```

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

### Worker messages arrive after `online`
Version boundary: Changed in Bun 1.4.2

A `node:worker_threads` worker now emits `online` before delivering its first message, matching Node.js. A listener registered immediately after awaiting `online` can receive that message.

Source: <https://bun.sh/blog/bun-v1.4.2>

### Console output capture
Version boundary: unversioned, documented as of 2026-12-20

Console output goes directly to the stdout and stderr file descriptors, so replacing `process.stdout.write` cannot capture it. Object formatting uses Bun’s inspector, `console.trace()` writes to stdout, and `console.time*()` writes to stderr.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Diagnostic channels and subscription lifetime
Version boundary: unversioned, documented as of 2026-12-20

Keep a reference to a `Channel` because its subscribers do not keep it alive. Bun provides built-in HTTP client and UDP channels, but lacks `boundedChannel()` and built-in channels for `http.server.*`, `net`, `module`, `console`, `child_process`, and `worker_threads`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Operating system identity values
Version boundary: unversioned, documented as of 2026-12-20

`os.userInfo()` takes `username`, `shell`, and `homedir` from the environment variables `USER`, `SHELL`, and `HOME`. On Linux arm64, `os.machine()` returns `"arm64"` where Node returns `"aarch64"`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### TTY streams on redirected descriptors
Version boundary: unversioned, documented as of 2026-12-20

`tty.ReadStream` and `tty.WriteStream` extend the filesystem stream classes. Constructing either with a valid non-TTY file descriptor returns a stream with `isTTY` set to `false`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Async hooks and context across messaging events
Version boundary: unversioned, documented as of 2026-12-20

`createHook()`, `executionAsyncId()`, `triggerAsyncId()`, and `executionAsyncResource()` are stubs except for the `init` hook for `process.nextTick`, and async IDs, including `EventEmitterAsyncResource.asyncId`, are always `0`. `AsyncLocalStorage` context does not propagate into `MessagePort`, `BroadcastChannel`, or `Worker` events.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Child process IPC and stdio
Version boundary: unversioned, documented as of 2026-12-20

Use JSON serialization for IPC between Bun and Node.js since `serialization: "advanced"` only works between Bun processes. `net.Socket`, `net.Server`, and `dgram.Socket` handles can cross that boundary, while HTTP server sockets cannot.

`subprocess.channel` lacks `ref()` and `unref()`, child `stdout` or `stderr` cannot be passed as another child’s `stdio`, and `spawnSync()` omits extra `stdio` pipes from its `output`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Performance observers and placeholder metrics
Version boundary: unversioned, documented as of 2026-12-20

Import `node:perf_hooks` to get Node-specific additions on global `performance`, and use the module’s `PerformanceObserver` for Node-only entries such as `function`, `http`, `http2`, and `net`. Bun emits no `gc`, `dns`, or `resource` entries, and `performance.markResourceTiming()` has no effect.

`eventLoopUtilization()` always returns zeros and `performance.nodeTiming` holds placeholder values.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Process diagnostics and title
Version boundary: unversioned, documented as of 2026-12-20

`process.getActiveResourcesInfo()`, `_getActiveHandles()`, and `_getActiveRequests()` always return empty arrays. `process.report.writeReport()` writes nothing, `process.setSourceMapsEnabled()` has no effect, and assigning `process.title` has no effect on macOS and Linux.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Debug logging and transferable abort APIs
Version boundary: unversioned, documented as of 2026-12-20

`util.debuglog()` ignores its callback and returns a function without an `enabled` property. `node:util` lacks `diff`, `transferableAbortSignal`, and `transferableAbortController`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Worker options and MessagePort methods
Version boundary: unversioned, documented as of 2026-12-20

`Worker` ignores `trackUnmanagedFds`, and `execArgv` only sets `process.execArgv` inside the worker. `worker.performance.eventLoopUtilization()` is a stub, and `moveMessagePortToContext()` and `locks` are unavailable.

Loading `node:worker_threads` installs the EventEmitter-style `on()`, `once()`, and `off()` methods on `MessagePort`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Inspector session commands
Version boundary: unversioned, documented as of 2026-12-20

Inspector `Session` supports precise coverage in the `Profiler` domain, `Runtime.enable`, and `NodeTracing`. `Runtime.evaluate`, `HeapProfiler`, and `Network` are unavailable, and `inspector.open()` throws in workers.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Preload scripts in workers
Version boundary: Added in Bun 1.1.35

Set `preload` in the `Worker` constructor options to load scripts before the worker entrypoint runs.

```js
new Worker("./worker.js", { preload: ["./preload.js"] });
```

Source: <https://bun.sh/blog>

### Built-in diagnostic channels and promise identity
Version boundary: unversioned, documented as of 2026-12-21

`node:diagnostics_channel` publishes Node's built-in channels except `locks.*`, `node:permission-model:*`, `crypto.fips.indicator`, and `quic.session.application`. `tracePromise()` returns the traced function's original promise. In a file loaded by `import`, the `module.require` channel reports `id: "node:fs"` for `require("fs")`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Worker runtime flags and resource limits
Version boundary: unversioned, documented as of 2026-12-21

Pass `--no-addons`, `--stack-trace-limit`, or `--tls-min-v1.3` in a worker's `execArgv` to apply those flags inside the worker. Flags such as `--conditions` and `--no-deprecation` only appear in the worker's `process.execArgv`. The worker ignores `resourceLimits`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Debugger commands through inspector sessions
Version boundary: unversioned, documented as of 2026-12-21

After `inspector.open()`, `Session` forwards debugger configuration commands such as `Debugger.enable` and `Debugger.setBreakpointByUrl` to the inspector server. Their results, including `breakpointId`, are unavailable through the session.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Process compatibility properties
Version boundary: unversioned, documented as of 2026-12-21

`process.sourceMapsEnabled` and `process.addUncaughtExceptionCaptureCallback` are unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Compatibility for files, streams, and web globals

### Zero-filled buffer allocation
Version boundary: Added in Bun 1.2.1

Run `bun --zero-fill-buffers script.js` to zero-fill all newly allocated buffers, including those from `Buffer.allocUnsafe()`.

Source: <https://bun.sh/blog/bun-v1.2.1#zero-filled-buffers-with-zero-fill-buffers-flag>

### Default values in the fs.Stats constructor
Version boundary: Changed in Bun 1.2.1

Calling `new fs.Stats()` without arguments now yields `undefined` for numeric fields and invalid `Date` objects for timestamps, matching Node.js.

Source: <https://bun.sh/blog/bun-v1.2.1#fs-stats>

### Bigint results from fs.fstatSync()
Version boundary: Changed in Bun 1.2.1

`fs.fstatSync(fd, { bigint: true })` now honors the option and returns `BigIntStats` with bigint numeric fields, including nanosecond timestamps.

Source: <https://bun.sh/blog/bun-v1.2.1#fs-fstatsync-bigint-support>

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

### Recursive `mkdirSync()` return paths on Windows
Version boundary: Changed in Bun 1.2.13

When `fs.mkdirSync()` recursively creates an absolute Windows path, the returned path of the first directory created includes the `\\?\` prefix. For example, `mkdirSync("C:\\path\\to\\directory", { recursive: true })` returns `\\?\C:\path` if `C:\path` was the first directory created.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Abort controllers as promise timer options
Version boundary: Changed in Bun 1.2.16

A timer from `node:timers/promises` can take an `AbortController` directly as its options argument. The timer uses the controller's `signal` and rejects with `AbortError` on cancellation.

```js
import { setTimeout } from "node:timers/promises";

const controller = new AbortController();
const timer = setTimeout(100, undefined, controller);
controller.abort();
await timer.catch((error) => console.log(error.name)); // AbortError
```

Source: <https://bun.sh/blog/bun-v1.2.16>

### Zstandard in `node:zlib`
Version boundary: Added in Bun 1.2.17

`node:zlib` supports Zstandard compression and decompression through its synchronous, asynchronous, and streaming APIs.

Source: <https://bun.sh/blog/bun-v1.2.17>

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

### Pattern arrays in Node filesystem globs
Version boundary: Added in Bun 1.2.19

`fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` accept an array of input patterns. Their `exclude` option also accepts an array of glob patterns as an alternative to a callback.

```js
import { globSync } from "node:fs";

const files = globSync(["**/*.js", "**/*.ts"], { exclude: ["b/**"] });
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### Disposable promise-based readline interfaces
Version boundary: Added in Bun 1.2.21

Interfaces created by `node:readline/promises` implement `Symbol.dispose`, so they can be declared with `using`.

```ts
import { createInterface } from "node:readline/promises";

using readline = createInterface({ input: process.stdin, output: process.stdout });
console.log(await readline.question("Name? "));
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### FileHandle.readLines()
Version boundary: Added in Bun 1.3.1

On a file handle from `node:fs/promises`, iterate `file.readLines({ encoding: "utf8" })` with `for await...of`. It handles empty lines and CRLF and accepts the same options as `createReadStream()`.

Source: <https://bun.sh/blog/bun-v1.3.1>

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

### Bounded Buffer searches
Version boundary: Added in Bun 1.4.0

`Buffer#indexOf()`, `lastIndexOf()`, and `includes()` accept an `end` parameter to limit the search.

Source: <https://bun.sh/blog/bun-v1.4>

### WHATWG encodings in `TextDecoder`
Version boundary: Added in Bun 1.4.0

`TextDecoder` recognizes all Encoding Standard labels, including `iso-8859-5` and its alias `csisolatin5`. Streaming decoding handles multibyte boundaries and BOMs according to the standard.

Source: <https://bun.sh/blog/bun-v1.4>

### Compression dictionaries in `node:zlib`
Version boundary: Added in Bun 1.4.0

`node:zlib` supports Brotli and Zstandard dictionaries. `zstdCompress()` also accepts explicit `undefined` or `null` options.

Source: <https://bun.sh/blog/bun-v1.4>

### Recursive directory removal in `node:fs`
Version boundary: Removed in Bun 1.4.0

`fs.rmdir()` throws `ERR_INVALID_ARG_VALUE` for `{ recursive: true }`. Use `fs.rm()` for recursive removal.

```js
import { rm } from "node:fs/promises";
await rm("build", { recursive: true, force: true });
```

Source: <https://bun.sh/blog/bun-v1.4>

### Recursive `fs.rmdir()` restored
Version boundary: Changed in Bun 1.4.1

`fs.rmdir(path, { recursive: true })` removes the directory recursively again after throwing in Bun 1.4.0.

Source: <https://bun.sh/blog/bun-v1.4.1#node-js-compatibility-improvements>

### Temporal filesystem timestamps
Version boundary: unversioned, documented as of 2026-12-20

`fs.Stats` lacks the `Temporal.Instant` timestamp getters, such as `atimeInstant`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Glob matching in node:path
Version boundary: unversioned, documented as of 2026-12-20

`path.matchesGlob()` allows `*` to match dotfiles and lacks extglob support.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Stream state checks
Version boundary: unversioned, documented as of 2026-12-20

`stream.isReadable()`, `isWritable()`, `isErrored()`, and `Readable.isDisturbed()` only understand Node.js streams.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Blob construction and BYOB reads
Version boundary: unversioned, documented as of 2026-12-20

The `Blob` constructor ignores `endings`, and `blob.stream()` does not support BYOB readers.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Structured clone transfers and error causes
Version boundary: unversioned, documented as of 2026-12-20

`structuredClone()` can transfer only `ArrayBuffer` and `MessagePort`, and cloned `Error` objects lose their `cause`. `ReadableStream`, `WritableStream`, and `TransformStream` are also unavailable for transfer via `postMessage()`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### WebAssembly memory64 opt-in
Version boundary: unversioned, documented as of 2026-12-20

WebAssembly memory64 is disabled by default. Set `BUN_JSC_useWasmMemory64=1` to enable it.

```sh
BUN_JSC_useWasmMemory64=1 bun app.js
```

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### String arguments to `StringDecoder.end()`
Version boundary: unversioned, documented as of 2026-12-21

`StringDecoder.end()` does not accept a string argument.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Experimental ZIP support in `node:zlib`
Version boundary: unversioned, documented as of 2026-12-21

The experimental ZIP API includes `ZipFile`, `ZipBuffer`, `ZipEntry`, `createZipArchive()`, and `zipFiles()`. It reads Deflate64 and ignores data before `baseOffset`. ZIP64 fields are written only for large entries and archives. The archive bytes from `ZipEntry.createStream()` can vary with source timing.

Entries that exceed the size their headers can describe are unsupported. The API throws `ERR_ZIP_INVALID_ARCHIVE` for conflicting entry names in two headers unless they appear to be two encodings of the same name, for a second ASCII name in an extra field, or for multiple candidate central directories unless the last one was appended. The API also rejects archive comments that resemble the end of an archive.

An entry deleted or replaced through `ZipFile` remains in the archive until `compact()` rewrites it. Readers that scan from the front, such as 7-Zip, can still find the old entry, and LibreOffice cannot open such a document.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### File object identity
Version boundary: unversioned, documented as of 2026-12-21

A `File` object reports `Blob` as its constructor and `"Blob"` as its `Symbol.toStringTag`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Navigator globals
Version boundary: unversioned, documented as of 2026-12-21

`navigator.language`, `navigator.languages`, `navigator.locks`, and the global `Navigator` class are unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Web storage and quota globals
Version boundary: unversioned, documented as of 2026-12-21

The `Storage`, `localStorage`, `sessionStorage`, and `QuotaExceededError` globals are unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Compatibility for SQLite and test APIs

### Legacy assertion comparisons and messages
Version boundary: unversioned, documented as of 2026-12-20

`assert.deepEqual()` in legacy mode uses `Bun.deepEquals()` semantics even for comparisons that use loose `==` equality in Node.js. Function-valued and printf-style assertion messages receive no special formatting.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### SQLite backups, paths, and builds
Version boundary: unversioned, documented as of 2026-12-20

`node:sqlite` `backup()` blocks the event loop until the copy completes, and database paths passed as a `Buffer` or `Uint8Array` must be valid UTF-8 to avoid `ERR_INVALID_ARG_VALUE`. `loadExtension()` requires a full SQLite build, as do `createSession()` and `applyChangeset()` on older macOS releases.

Select a full build with `require("bun:sqlite").Database.setCustomSQLite(path)` before opening a database.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Node test filtering and concurrency
Version boundary: unversioned, documented as of 2026-12-20

Run in-process `node:test` files with `bun test`. In `node:test`, `test.only()` and `{ only: true }` are accepted without filtering, `--test-only` and `t.runOnly()` are unavailable, and subtests run serially even when `concurrency` is set.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Programmatic Node test runner options
Version boundary: unversioned, documented as of 2026-12-20

`node:test` `run()` requires an explicit `files` list. Options such as `globPatterns`, `watch`, `coverage`, `shard`, `only`, and `testNamePatterns` throw `ERR_NOT_IMPLEMENTED`, and test-level `signal` aborts are unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>
