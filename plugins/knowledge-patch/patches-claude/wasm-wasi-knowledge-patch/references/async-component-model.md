# Async Component Model

## Choose between a future return and a suspending call

From `wasi-0.3-guide`: a plain `func` that returns a `future<T>` must return
without blocking, leaving the caller free to await the future later. Use
`async func` when the call itself may need to suspend before returning.

Streams and futures can cross component boundaries as values. An intermediary
can forward a stream without relaying wake-ups.

## Transfer ownership of stream and future handles

From `wasi-0.3.0`: WIT exposes `stream<T>` and `future<T>` only as owned handles.
Passing either handle across a component boundary transfers ownership.

## Read data separately from terminal status

From `wasi-0.3-guide`: filesystem reads return a data stream and a terminal
result future. You can read part of the stream, drop it, and still await the
terminal status. Stdin, TCP receive, and directory listing operations also
return separate streams and futures.

```wit
read-via-stream: func(offset: filesize) -> tuple<stream<u8>, future<result<_, error-code>>>;
```

## Supply a stream to a write operation

From `wasi-0.3-guide`: pass the data stream into the write operation and await
the returned future for the outcome after the host consumes the stream.
Stdout, stderr, filesystem writes, and TCP sends use this pattern.

```wit
write-via-stream: func(data: stream<u8>) -> future<result<_, error-code>>;
```

## Generate and host async bindings

From `wasi-0.3-guide`:

- Use Wasmtime 46 or later, which enables WASI 0.3 and
  `component-model-async` by default.
- Use `wkg` 0.15 or later to fetch the 0.3 packages.
- Generate bindings with `wit-bindgen` 0.46 or later and its `async` feature.
- Use jco's `preview3-shim` for JavaScript hosts.
- Rust builds with `wit-bindgen` 0.58 require nightly because stable Rust
  bundles an older `wasm-component-ld` that cannot link that 0.3 output.

From `wasi-releases`: Rust provides WASI 0.3 bindings in the `wasip3` crate.
jco's WASI 0.3 shim for Node.js is experimental. Most other toolchains still
target WASI 0.2. See [language support](https://wasi.dev/languages).

## Stream a Go HTTP response body

From `wasi-0.3.0`: with `componentize-go`, export
`func Handle(request *Request) Result[*Response, ErrorCode]` and write the
response body from a goroutine. The runtime parks the goroutine when a stream
write needs to wait and resumes it when the stream can accept data.

Given the response's `headers` and `trailers` values, pass the stream's read
end to the response constructor:

```go
tx, rx := MakeStreamU8()
go func() {
    defer tx.Drop()
    tx.WriteAll([]uint8("Hello, world!"))
}()

response, send := ResponseNew(headers, Some(rx), trailers)
send.Drop()
return Ok[*Response, ErrorCode](response)
```

See the [complete handler](https://github.com/bytecodealliance/componentize-go/blob/2aa4ad80088ec18cd455cf9b5fecc0c9005fdffe/examples/wasip3/export_wasi_http_handler/handler.go).
