# Conventions and patterns

## Naming modules, types, and operations

### Singular module paths

Use singular names in every segment of a module path, as in `import app/payment/invoice`.

### Acronyms in names

Spell an acronym as one word, as in the type `Json` and the function `parse_json`. The all-uppercase type name `JSON` becomes `j_s_o_n` in generated BEAM code.

### Names for fallible counterparts

Use a domain name such as `enqueue` for an operation that returns a `Result`. The `try_` prefix suits a fallible counterpart to an existing operation, such as `try_map`, which returns the first callback error.

## Source directory boundaries

### Source directory import boundaries

Production code in `src/` can import other `src/` modules and regular dependencies. Tests in `test/` can import from all three source directories and both dependency scopes, and code in `dev/` can import test helpers from `test/`.

## Library interfaces and failures

### Sans-I/O HTTP clients

For each endpoint, provide a builder that returns a `Request(String)` from `gleam/http/request` and a parser that converts a `Response(String)` from `gleam/http/response` into a domain `Result`. The caller sends the request using its own HTTP client and controls retries and rate limiting.

### Library failures under OTP supervision

Return a `Result` for fallible library operations. A library about OTP can deliberately panic when its supervision tree is designed to handle the failure.
