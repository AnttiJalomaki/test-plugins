# Fullstack, Server Functions, Routing, and Navigation

## Server entry points and request registration

### Axum server functions

(0.7.0)

Use `dioxus::serve` as the server entry point for hot-patchable Axum 0.8 routers. Server functions accept Axum handler arguments, use JSON as the default body codec, and can declare a stable URL with named path and query arguments.

```rust
#[get("/api/{name}/?age")]
async fn greeting(name: String, age: i32) -> Result<String> {
    Ok(format!("Hello {name}, age {age}!"))
}
```

### Mounting server functions on a custom Axum router

Import the `DioxusRouterExt` trait and call `register_server_functions()` to mount the collected server-function handlers on an existing Axum router. Use `serve_dioxus_application(config, App)` when the router should also serve the rendered app.

```rust
let router = axum::Router::new().register_server_functions();
```

### Selective server-function registration

Use `ServerFunction::collect()` to mount a subset of server functions on a custom Axum router. If you also serve the app, its SSR handler is a fallback, so explicit Axum routes take precedence.

```rust
let mut router = axum::Router::new();
for function in ServerFunction::collect() {
    if function.path() == "/api/status" {
        router = function.register_server_fn_on_router(router);
    }
}
```

### Server-only extractors in anonymous server functions

(0.7.3)

Anonymous server functions can take server-only extractor arguments. The server obtains those values from the incoming request, so they can be used without adding parameters to the client call.

### Request-only server-function arguments

Declare extracted arguments in the route attribute so they are absent from the client's function signature. These arguments can use Axum's `FromRequestParts` or, when there is no client-supplied body, `FromRequest`.

```rust
#[get("/api/headers", headers: dioxus::fullstack::HeaderMap)]
async fn get_headers() -> Result<String> {
    Ok(format!("{headers:?}"))
}
```

### Request extraction in direct backend calls

(0.7.1)

Server functions called directly from backend code can use `extract()` outside the request runtime. Dioxus supplies a blank `GET` request to the extractor in that context.

### Custom HTTP bodies and responses

A single custom body argument can implement Axum's `FromRequest` and Dioxus's `IntoRequest` alongside path and query arguments. For custom results, pair Axum's `IntoResponse` with Dioxus's `FromResponse`, using the same state parameter as `IntoRequest` if it differs from the default `ClientResponse`.

A third-party Axum response with only an `IntoResponse` implementation can be converted with `.into_response()` and returned as `Result<axum::response::Response>`.

### Middleware on one server function

Use the `#[middleware]` attribute to attach an Axum layer to an individual server function. A layer attached to `dioxus::server::router(App)` can also cover the SSR fallback and static asset routes.

### Server-function tracing context

(0.7.1)

Server functions inherit the current `tracing` span, so diagnostics emitted inside the function retain the enclosing span context.

### Lazily initialized server resources

Dioxus's `Lazy<T>` accepts an async initializer for a shared server resource, such as a database pool. First access blocks the current thread until initialization completes, and subsequent accesses dereference to the stored value.

```rust
static DATABASE: Lazy<sqlx::SqlitePool> = Lazy::new(|| async move {
    dioxus::Ok(sqlx::SqlitePool::connect("sqlite::memory:").await?)
});
```

### Server-only SQLite connections

Make `rusqlite` optional and enable it through the app’s `server` feature so the browser build omits it. Gate the connection declaration with `#[cfg(feature = "server")]` and use `thread_local!` to give each server thread its own connection to the same database file.

```toml
[dependencies]
rusqlite = { version = "0.32.1", optional = true }

[features]
server = ["dioxus/server", "dep:rusqlite"]
```

```rust
use dioxus::prelude::*;

#[cfg(feature = "server")]
thread_local! {
    static DB: rusqlite::Connection = {
        let db = rusqlite::Connection::open("notes.db").expect("open notes database");
        db.execute_batch("CREATE TABLE IF NOT EXISTS notes (body TEXT NOT NULL)")
            .expect("create notes table");
        db
    };
}

#[server]
async fn save_note(body: String) -> Result<()> {
    DB.with(|db| db.execute("INSERT INTO notes (body) VALUES (?1)", [&body]))?;
    Ok(())
}
```

## Client transport and request formats

### Native server URLs and backend upgrades

(0.6)

Desktop and mobile clients can call server functions, with `dx serve` pointing them at localhost during development. In a production native client, call `server_fn::client::set_server_url("https://api.example.com")` before `dioxus::launch` to direct calls to the deployed server.

Set the backend origin with `dioxus::fullstack::set_server_url("https://api.example.com")` before the native client makes requests. Give distributed clients explicit method and path attributes such as `#[post("/api/v1/profile")]`, since the hash in an anonymous `#[server]` URL can change when the implementation changes.

Native components render locally, so `FullstackContext` and hydration data are unavailable during their renders.

### Changing the fullstack server URL

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Call `set_server_url` again to replace the fullstack client's server URL after initial setup. [Server URL update](https://github.com/DioxusLabs/dioxus/pull/5704)

### Native fullstack TLS provider

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

On native fullstack targets, alpha.3's `dioxus::launch` installs ring as the process-wide rustls provider if none is already installed. Install your chosen provider before calling `launch` to override that default. [Fullstack transport changes](https://github.com/DioxusLabs/dioxus/pull/5935)

### Fullstack HTTP dependency types

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

In alpha.3, `ClientRequest::new_gloo_request` returns a `RequestBuilder` from `gloo-net` 0.7. For integrations that use the fullstack HTTP dependencies directly, alpha.3 uses `axum-server` 0.8, `axum-extra` 0.12, `reqwest` 0.13, and `tungstenite` 0.29. [Web request builder](https://github.com/DioxusLabs/dioxus/pull/5957) · [Native HTTP dependencies](https://github.com/DioxusLabs/dioxus/pull/5935)

### Fullstack WebAssembly servers

(0.7.0)

A fullstack server can target `wasm32`, allowing deployment to hosts that execute server-side WebAssembly.

### Server-function query strings

(0.7.1)

Server-function query parameters use Dioxus's `serde_qs` decoder. Nested fields can use bracket notation, for example `?filter[limit]=10`.

### Preserving URL-encoded POST requests

(0.7)

For integrations that still send URL-encoded POST bodies, set the server-function protocol explicitly to preserve the request format and return JSON. [Migration guide](https://dioxuslabs.com/learn/0.7/migration/to_07/#change-default-server-function-codec-to-json)

```rust
#[server(protocol = Http<PostUrl, Json>)]
async fn echo(name: String) -> ServerFnResult<String> {
    Ok(name)
}
```

## Errors and HTTP status

### Server-function errors on the client

For an HTTP call to an endpoint returning the prelude's `Result<T>`, downcast the client-side error to `ServerFnError`. Use `ServerFnResult<T>` to match it directly, for example on `ServerFnError::ServerError { code, .. }` for an HTTP status or `ServerFnError::Request(_)` for a request failure.

### Custom server-function error types

A custom error type must implement `Serialize`, `Deserialize`, and `AsStatusCode`. Provide `From<ServerFnError>` so client request failures can be represented in the same type.

```rust
#[derive(Debug, thiserror::Error, serde::Serialize, serde::Deserialize)]
enum LookupError {
    #[error("Item not found")]
    NotFound,
    #[error(transparent)]
    Server(#[from] ServerFnError),
}

impl AsStatusCode for LookupError {
    fn as_status_code(&self) -> StatusCode {
        match self {
            Self::NotFound => StatusCode::NOT_FOUND,
            Self::Server(error) => error.as_status_code(),
        }
    }
}
```

### Converting failures to HTTP errors

Import `OrHttpError` to turn a failed `Result`, a missing `Option`, or a false `bool` into an `HttpError`. Dioxus extracts the status even if the endpoint wraps the error in `anyhow::Error`.

```rust
#[get("/api/featured")]
async fn featured() -> Result<String> {
    let title: Option<String> = None;
    Ok(title.or_http_error(StatusCode::NOT_FOUND, "No featured item")?)
}
```

### GET server-function errors

(0.7.5)

A `#[get]` server function now returns its HTTP error response directly, so callers can handle the error status from the original request. [Server response change](https://github.com/DioxusLabs/dioxus/pull/5429)

### HTTP errors when decoding response parts

(0.7.4-update-2)

Fullstack clients now surface HTTP errors when decoding a response through `FromResponseParts`. Handle the error from the server-function call before using the returned response parts. [Response handling change](https://github.com/DioxusLabs/dioxus/pull/5243)

### Response-body read errors

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

A failure while reading the response body now propagates to the caller. Handle body-read failures as well as failures that occur before the response arrives. [Response-body error propagation](https://github.com/DioxusLabs/dioxus/pull/5595)

### HTTP status from an SSR error boundary

An error that reaches the root during SSR sets the response status, with 500 as the fallback when Dioxus cannot extract a status. When an `ErrorBoundary` catches the error, commit the status explicitly before returning its fallback UI.

```rust
rsx! {
    ErrorBoundary {
        handle_error: move |errors: ErrorContext| {
            let error = FullstackContext::commit_error_status(errors.error().unwrap());
            rsx! { "Request failed ({error.status})" }
        },
        Outlet::<Route> {}
    }
}
```

## Forms, streams, and file transfer

### Typed form submission

Deserialize a `FormEvent` with `parsed_values()`, using input `name` attributes to match the fields of the payload struct. Wrap the result in `Form` for the server-function call.

```rust
#[derive(serde::Serialize, serde::Deserialize)]
struct ProfileFields {
    display_name: String,
}

#[post("/api/profile")]
async fn save_profile(form: Form<ProfileFields>) -> Result<String> {
    Ok(form.0.display_name)
}

fn ProfileForm() -> Element {
    rsx! {
        form {
            onsubmit: move |event: FormEvent| {
                event.prevent_default();
                async move {
                    save_profile(Form(event.parsed_values()?)).await?;
                    dioxus::Ok(())
                }
            },
            input { name: "display_name" }
            button { "Save" }
        }
    }
}
```

### Reading multipart form fields

Convert the submit event with `upload(event.into()).await`. On the server, read parts with `next_field().await` and inspect each part's `name()`, `file_name()`, or `content_type()` before consuming its contents.

```rust
#[post("/api/upload")]
async fn upload(mut form: MultipartFormData) -> Result<()> {
    while let Some(field) = form.next_field().await? {
        let bytes = field.bytes().await?;
        println!("Received {} bytes", bytes.len());
    }
    Ok(())
}
```

### Initial form state in SSR

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Server-rendered forms translate RSX `initial_value` into HTML `value` and emit the HTML boolean attributes for `checked` and `selected`. This preserves the initial control state in the served HTML. [SSR form attributes](https://github.com/DioxusLabs/dioxus/pull/5493)

### Streaming server functions

(0.5)

Server functions can stream data in either direction. For a text response, select `StreamingText` as the output codec and wrap the chunk stream in `TextStream`.

```rust
#[server(output = StreamingText)]
pub async fn messages() -> Result<TextStream, ServerFnError> {
    Ok(TextStream::new(futures_util::stream::empty()))
}
```

### Fullstack streams and forms

(0.7.0)

Use `ServerEvents<T>` for server-sent events, `Streaming<T>` for a typed stream, and `FileStream` for streaming file uploads or downloads. Server functions can also accept typed `Form<T>` fields or `MultipartFormData` for multipart requests.

### Text, byte, and structured HTTP streams

Use `TextStream` for UTF-8, `ByteStream` for raw bytes, or specify an encoding with `Streaming<T, E>`. Supply an existing stream to `new` or produce chunks from a sender with `spawn`.

```rust
#[get("/api/counts")]
async fn counts() -> Result<Streaming<u32, JsonEncoding>> {
    Ok(Streaming::spawn(|sender| async move {
        let _ = sender.unbounded_send(1);
    }))
}
```

### Reading typed streams

(0.7.2)

A fullstack client can deserialize successive values from `Streaming<T, E>`. Calling `Streaming::into_inner()` also preserves the underlying stream's values.

### Creating file streams

Open a server file with `FileStream::from_path("public/manual.pdf").await?` or convert a client-side `FileData` with `file.into()` for an upload. `FileStream` supplies file metadata in headers including `Content-Disposition` and `X-Content-Size`.

### HTTP errors when opening a file stream

(0.7.2)

`FileStream::from_response` checks the HTTP status when opening the stream and reports an error for an HTTP error response. Handle that result before consuming the file contents.

## WebSockets

### Typed fullstack WebSockets

(0.7.0)

Accept `WebSocketOptions` and return a typed `Websocket` from the upgrade callback. In a component, `use_websocket(|| echo(WebSocketOptions::new()))` provides async `send` and `recv` methods and a reactive `status()`, and `recv` waits for the connection.

```rust
#[get("/api/echo_ws")]
async fn echo(options: WebSocketOptions) -> Result<Websocket<String, String, CborEncoding>> {
    Ok(options.on_upgrade(|mut socket| async move {
        while let Ok(message) = socket.recv().await {
            if socket.send(message).await.is_err() {
                break;
            }
        }
    }))
}
```

### WebSockets as streams and sinks

(0.7.4)

Fullstack `Websocket` implements the futures `Stream` and `Sink` traits. Use stream combinators to process incoming messages and sink combinators to send outgoing messages.

### Fullstack WebSocket failures

(0.7.4-update-2)

Fullstack WebSockets return errors for some failures that previously panicked. The update also fixes an `AlreadyBorrowed` panic in `recv()`. [WebSocket error handling](https://github.com/DioxusLabs/dioxus/pull/5248) · [Receive panic fix](https://github.com/DioxusLabs/dioxus/pull/5300)

### WebSocket upgrades and reconnection

The `on_upgrade` future runs on a Tokio `LocalSet` and can capture values that are not `Send`. To restart a failed connection, replace the WebSocket held by the `use_websocket` handle with its `.set()` method.

## SSR, hydration, and HTML streaming

### Hydrating suspended server futures

For fullstack SSR, `use_server_future` suspends automatically and serializes its result for the client to deserialize during hydration. Read reactive inputs in the outer closure before constructing the future so changes to those inputs restart it.

```rust
let selected = use_signal(|| 21_u32);
let doubled = use_server_future(move || {
    let value = selected();
    async move { value * 2 }
})?;
```

### Hydrating synchronously computed server values

Use `use_server_cached` for a synchronous value computed during server rendering and serialized into the page for the client to reuse during hydration.

```rust
let region = use_server_cached(|| std::env::var("DEPLOY_REGION").unwrap_or_default());
```

### Loader reruns and hydration side effects

`use_loader` can load data for SSR and rerun after hydration without suspending the page again. Keep side effects out of `use_server_cached` and `use_server_future` closures, since hydration can reuse their serialized return values and skip running the closures on the client.

### Fullstack HTML streaming mode

Set `ServeConfig`'s streaming mode to `OutOfOrder` to send the initial HTML with suspense placeholders and stream resolved boundaries independently. The default `Disabled` mode waits for pending server-rendered data before sending HTML.

### Fullstack HTTP status and streaming

(0.7.0)

Server functions support redirects, middleware, custom `Transport` implementations, and HTTP status codes from custom errors. Fullstack routing returns 404 if route parsing fails, and streamed HTML waits for the router to render before sending the first chunk.

### Committing the first streamed HTML chunk

Enable HTML streaming with `ServeConfig::builder().enable_out_of_order_streaming()` and render critical head elements before the first chunk, since later head elements are inserted by the client after hydration. The first chunk locks the HTTP status and headers, so resolve status-setting work before it commits and call `commit_initial_chunk()` yourself when rendering without `Router`.

## Static generation and deployment

### Static generation and incremental page caching

(0.6)

In a fullstack app, expose the `static_routes` JSON server function and enable incremental rendering in the server configuration. Run `dx build --platform web --ssg` to prerender the listed paths as HTML, or use the incremental renderer to generate pages on demand and cache them on disk.

```rust
#[server(endpoint = "static_routes", output = server_fn::codec::Json)]
async fn static_routes() -> std::result::Result<Vec<String>, ServerFnError> {
    std::result::Result::Ok(vec![String::from("/")])
}

fn main() {
    dioxus::LaunchBuilder::new()
        .with_cfg(server_only! {
            ServeConfig::builder()
                .incremental(IncrementalRendererConfig::new())
                .build()
                .unwrap()
        })
        .launch(App);
}
```

### Publishing a static bundle

Keep the incremental renderer's output in the `public` directory beside the server binary so generated pages and static assets end up together. Run `dx bundle --web --ssg` and publish the resulting `public` directory to the static host.

### HTTPS for static site generation

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

The CLI uses HTTPS for static route requests during site generation when HTTPS is enabled. [Static route HTTPS fix](https://github.com/DioxusLabs/dioxus/pull/5553)

### Static generation rebuilds

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Rebuilding a statically generated site no longer produces duplicate SSG output. [SSG rebuild fix](https://github.com/DioxusLabs/dioxus/pull/5702)

### Fullstack web bundle deployment

For a single-package app, deploy the `target/dx/<package>/release/web/` directory from `dx bundle --web --release` and run `server` beside its `public/` directory. The default launcher reads `IP` and `PORT` and binds to `127.0.0.1` by default, so set `IP=0.0.0.0` to accept connections forwarded into a container.

```sh
IP=0.0.0.0 PORT=8080 ./server
```

## Routes, parameters, and redirects

### Explicit route components

Pass a component as the second argument to `#[route]` to override the component inferred from the variant name. For example, `#[route("/about", AboutPage)] About {}` renders `AboutPage` for `/about`.

### Path matching and catch-all segments

The router tries static segments before dynamic segments and dynamic segments before catch-alls, breaking ties by enum declaration order and trying the next route when path parsing fails. Use `#[route("/files/:..parts")] Files { parts: Vec<String> }` to collect the remaining path segments at the end of the path, or implement `FromRouteSegments` and `ToRouteSegments` to parse and format a custom catch-all type.

### Defaults for query fields and fragments

For a named query argument or fragment of a type implementing `FromStr + Default`, a parse failure yields the type's default and the route still matches. A missing named query argument also uses the default, so a `page: usize` field becomes `0` for both `/search` and `/search?page=bad`.

### Named query fields, whole queries, and fragments

Use `?:page&:sort` for named query fields parsed with `FromQueryArgument`, `?:..query` to pass the entire query string to `FromQuery`, and `/#:section` for a fragment parsed with `FromHashFragment`. Match the binding names in the route strings to the enum fields.

```rust
#[derive(Routable, Clone, PartialEq)]
enum Route {
    #[route("/search?:page&:sort")]
    Search { page: usize, sort: String },
    #[route("/filters?:..query")]
    Filters { query: String },
    #[route("/article/#:section")]
    Article { section: String },
}
```

### Dynamic parameters in nested layouts

A dynamic parameter in a `#[nest]` prefix is available to every route and layout under that prefix. Declare the parameter as a prop on the layout and a field on the route variant, and close the prefix with `#[end_nest]` or the end of the enum.

```rust
#[derive(Routable, Clone, PartialEq)]
enum Route {
    #[nest("/teams/:team")]
    #[layout(TeamLayout)]
    #[route("/settings")]
    Settings { team: String },
}

#[component]
fn TeamLayout(team: String) -> Element {
    rsx! { h1 { "{team}" } Outlet::<Route> {} }
}
```

### Parameterized redirects

A `#[redirect]` closure receives the parameters parsed from the old URL and returns a navigation target. Place `#[redirect("/old/:id", |id: u32| Route::Article { id })]` on a variant to redirect `/old/42` to the URL for `Route::Article { id: 42 }`.

### External navigation targets

`Navigator::push` and `replace` accept `NavigationTarget::External` and can fail for external destinations. Use `Link { to: "https://example.com", "Open site" }` to let the browser or webview follow the generated anchor.

### External URL navigation handler

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Applications can opt in to a navigation handler for external URLs. [External navigation change](https://github.com/DioxusLabs/dioxus/pull/5531)

### Query strings and fragments on child routes

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

The router preserves the query string and `#fragment` when routing through a child route. [Child-route URL handling](https://github.com/DioxusLabs/dioxus/pull/5613)

### Unmatched URLs

`Router::<Route>` renders nothing when the URL matches no route. Add a root catch-all such as `#[route("/:..segments")] PageNotFound { segments: Vec<String> }` and a matching `PageNotFound` component to render a page for those URLs.

### Static paths from the route tree

`Routable::SITE_MAP` exposes the enum's route tree. Use `Route::SITE_MAP.iter().flat_map(|root| root.flatten())` to enumerate paths and generate files for those made entirely of static segments.

## Navigation history and callbacks

### Hash-based web routing

(0.7.0)

Web apps can use hash history for routes such as `/#/settings`, so a static host can serve the same document for every client route.

### History providers and history buttons

Use `MemoryHistory` for in-memory navigation, `LiveviewHistory` for LiveView, or `WebHistory` for the browser's URL and session history. With `WebHistory`, `GoBackButton` and `GoForwardButton` can stay enabled at the ends of the history stack and can take users to entries outside the app.

### Route-update callbacks

`RouterConfig`'s `on_update` runs after the router changes its internal state and before it updates dependent hooks and components. Returning a `NavigationTarget` replaces the current location, and the router skips the callback for that replacement and for navigation failures.

### LiveView routing and browser history

(0.5)

The Dioxus router now works in LiveView apps using the regular router component.

LiveView tracks route changes independently of the browser's session history, so the browser's Back and Forward buttons follow page history.
