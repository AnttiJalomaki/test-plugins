# WIT Language and Composition

## Spell identifiers and escape keywords

From `wasi-0.2-guide`: WIT identifiers use ASCII letters and digits in words
separated by single hyphens. The first word must start with a letter; later
words may start with a digit. Letters within each word must all have the same
case. Prefix a keyword with `%` to use it as a name.

```wit
interface WIT-demo {
    %interface: func();
    mode-2d: func();
}
```

## Nest comments and attach documentation

From `wasi-0.2-guide`: ordinary `/* ... */` comments can nest. Both `///` and
`/** ... */` attach documentation to the following item.

```wit
/// Operations for greeting callers.
interface greetings {
    /* Internal note /* nested note */ continued. */
    /** Greets the caller. */
    greet: func();
}
```

## Preserve exact NaN bits at boundaries

From `wasi-0.2-guide`: WIT exposes a single logical NaN for `f32` and `f64`.
Use an integer representation when the exact IEEE 754 NaN bits need to
survive a component boundary.

## Include worlds from other packages

From `wasi-0.2-guide`: a world can use `include` with a qualified world path to
inherit both imports and exports from another package. Given a `base` world
in `example:hardware`, this world also exports `glow`:

```wit
world device {
    include example:hardware/base;
    export glow: func(brightness: u8);
}
```

## Share a package across files

From `wasi-0.2-guide`: a package can span `.wit` files in one directory. One
file can declare the package ID for the entire directory. If several files
declare it, their namespace, name, and version must agree. Interfaces can
refer to types declared in peer files.

```wit
// types.wit
package example:geometry@1.0.0;

interface types {
    type distance = u32;
}

// measurement.wit
interface measurement {
    use types.{distance};
    measure: func() -> distance;
}
```

## Name multiple instances of an interface

From `wasi-0.3.1`: a component can use `implements` to import or export
multiple instances of the same interface under distinct names. For example,
it can import one instance of a key-value interface for remote storage and
another for an in-memory cache.

## Express dictionaries with maps

From `wasi-0.3.1`: use `map<K, V>` for an associative collection of keys and
values. It replaces the `list<tuple<K, V>>` pattern for expressing a dictionary
in WIT.

```wit
package example:config;

interface settings {
    get-all: func() -> map<string, string>;
}
```

## Check interface feature compatibility

From `wasi-0.3.1`: WASI WIT interfaces can use `implements` and `map<K, V>`
starting with 0.3.1. Both runtimes and toolchains must support both features
to be compatible with WASI 0.3.1 or later.

From `wasi-releases`: runtimes and toolchains that implement a WASI version
must support the ungated Component Model features and every feature adopted
through that version, including features still unused by the WASI APIs.
WASI 0.3.1 adds a requirement to support `external-id` on plain-named interface
imports and exports.

See the [adoption record](https://github.com/WebAssembly/WASI/blob/main/docs/ComponentModelFeatures.md).

## Use gated features in stable WASI interfaces

From `wasi-releases`: a stable WASI API marked `@since` can depend on a gated
Component Model feature only after the WASI Subgroup adopts it. Use unadopted
features in prerelease versions or in proposals that have yet to ship in a
stable WASI release.

See the [adoption process](https://github.com/WebAssembly/WASI/blob/main/CONTRIBUTING.md#adopting-component-model-features).
