# WIT Language and Composition

## Spell identifiers and escape keywords

WIT identifiers use ASCII letters and digits in words separated by single
hyphens. The first word must start with a letter; later words may start
with a digit. The letters within each word must all have the same case.
Prefix a keyword with `%` to use it as a name.
(Source batch: `wasi-0.2-guide`.)

```wit
interface WIT-demo {
    %interface: func();
    mode-2d: func();
}
```

## Attach documentation and nest block comments

Ordinary `/* ... */` comments can nest. Both `///` and `/** ... */` attach
documentation to the following item. (Source batch: `wasi-0.2-guide`.)

```wit
/// Operations for greeting callers.
interface greetings {
    /* Internal note /* nested note */ continued. */
    /** Greets the caller. */
    greet: func();
}
```

## Preserve exact NaN bits across component boundaries

WIT exposes a single logical NaN for `f32` and `f64`. Use an integer
representation when the exact IEEE 754 NaN bits need to survive a component
boundary. (Source batch: `wasi-0.2-guide`.)

## Include worlds from other packages

A world can use `include` with a qualified world path to inherit both imports
and exports from another package. Given a `base` world in `example:hardware`,
this world also exports `glow`. (Source batch: `wasi-0.2-guide`.)

```wit
world device {
    include example:hardware/base;
    export glow: func(brightness: u8);
}
```

## Share package declarations and types across files

A package can span `.wit` files in one directory. One file can declare the
package ID for the entire directory. If several files declare it, their
namespace, name, and version must agree. Interfaces can refer to types
declared in peer files. (Source batch: `wasi-0.2-guide`.)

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

A component can use `implements` to import or export multiple instances of
the same interface under distinct names. For example, it can import one
instance of a key-value interface for remote storage and another for an
in-memory cache. (Source batch: `wasi-0.3.1`.)

## Express dictionaries with maps

Use `map<K, V>` for an associative collection of keys and values. It
replaces the `list<tuple<K, V>>` pattern for expressing a dictionary in WIT.
(Source batch: `wasi-0.3.1`.)

```wit
package example:config;

interface settings {
    get-all: func() -> map<string, string>;
}
```

WASI WIT interfaces can use `implements` and `map<K, V>` starting with
0.3.1. Both runtimes and toolchains must support both features to be
compatible with WASI 0.3.1 or later.
