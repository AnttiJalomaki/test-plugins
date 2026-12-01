# WASI Native Async

## Choose between a returned future and a suspending call

A plain `func` returning `future<T>` must return without blocking, leaving
the caller free to await the future later. Use `async func` when the call
itself may need to suspend before returning.
(Source batch: `wasi-0.3-guide`.)

Streams and futures can cross component boundaries as values. An
intermediary can forward a stream without relaying wake-ups.

## Transfer ownership of async handles

WIT exposes `stream<T>` and `future<T>` only as owned handles. Passing
either handle across a component boundary transfers ownership.
(Source batch: `wasi-0.3.0`.)

## Read data and completion separately

Filesystem reads return a data stream and a terminal result future. You
can read part of the stream, drop it, and still await the terminal status.
Stdin, TCP receive, and directory listing operations also return separate
streams and futures. (Source batch: `wasi-0.3-guide`.)

```wit
read-via-stream: func(offset: filesize) -> tuple<stream<u8>, future<result<_, error-code>>>;
```

## Pass a stream to write

Pass the data stream into the write operation and await the returned
future for the outcome after the host consumes the stream. Stdout, stderr,
filesystem writes, and TCP sends use this pattern.
(Source batch: `wasi-0.3-guide`.)

```wit
write-via-stream: func(data: stream<u8>) -> future<result<_, error-code>>;
```

## Write streaming HTTP bodies in Go

With `componentize-go`, export
`func Handle(request *Request) Result[*Response, ErrorCode]` and write the
response body from a goroutine. The runtime parks the goroutine when a
stream write needs to wait and resumes it when the stream can accept data.
(Source batch: `wasi-0.3.0`.)

Given the response's `headers` and `trailers` values, pass the stream's read
end to the response constructor.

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

[Complete handler](https://github.com/bytecodealliance/componentize-go/blob/2aa4ad80088ec18cd455cf9b5fecc0c9005fdffe/examples/wasip3/export_wasi_http_handler/handler.go)
