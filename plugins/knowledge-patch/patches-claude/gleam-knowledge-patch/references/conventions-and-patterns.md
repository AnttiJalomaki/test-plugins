# Conventions and patterns

## Naming

### Singular module paths

Use singular names in every segment of a module path, as in `import app/payment/invoice`.

### Acronyms in names

Spell an acronym as one word, as in the type `Json` and the function `parse_json`. The all-uppercase type name `JSON` becomes `j_s_o_n` in generated BEAM code.

### Names for fallible counterparts

Use a domain name such as `enqueue` for an operation that returns a `Result`. The `try_` prefix suits a fallible counterpart to an existing operation, such as `try_map`, which returns the first callback error.

## Library interfaces and failures

### Sans-I/O HTTP clients

For each endpoint, provide a builder that returns a `Request(String)` from `gleam/http/request` and a parser that converts a `Response(String)` from `gleam/http/response` into a domain `Result`. The caller sends the request using its own HTTP client and controls retries and rate limiting.

### Library failures under OTP supervision

Return a `Result` for fallible library operations. A library about OTP can deliberately panic when its supervision tree is designed to handle the failure.

### Restricted types at the FFI boundary

Declare a dedicated external type such as `pub type Buffer` for a foreign value with a restricted set of valid representations. A signature such as `byte_size(data: Buffer)` requires a buffer, while a `Dynamic` parameter accepts wrapped data of any type.

## Source boundaries and development settings

### Source directory import boundaries

Production code in `src/` can import other `src/` modules and regular dependencies. Tests in `test/` can import from all three source directories and both dependency scopes, and code in `dev/` can import test helpers from `test/`.

### Development tool configuration

Put file-based development tool settings under `tools.<tool_name>` in `gleam.toml`. Settings that vary between runs can come from environment variables or command-line arguments.

```toml
[tools.lustre.build]
minify = true
```
