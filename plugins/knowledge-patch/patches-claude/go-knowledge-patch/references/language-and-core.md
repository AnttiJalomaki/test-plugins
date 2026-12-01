# Language and Core Library

## Generic methods, literals, and inference

### Generic methods and interface implementation

(1.27) Methods can declare type parameters after the method name. For example, `(*rand.Rand).N` in `math/rand/v2` accepts any integer type and returns that same type, so `r.N(int32(10))` returns an `int32`.

```go
type Box struct{}

func (Box) Wrap[T any](value T) []T {
    return []T{value}
}

var values = Box{}.Wrap(42)
```

(1.27.0) Interface methods cannot declare type parameters. To implement an interface method, declare a non-generic method with the required signature.

### Field selectors in struct literals

(1.27) A keyed struct literal accepts any valid field selector for the struct type. Use a promoted field name directly or a selector path to initialize a field in a named nested struct.

```go
type Habitat struct{ Burrow string }
type Gopher struct{ Habitat }
type Enclosure struct{ Home Habitat }

var gopher = Gopher{Burrow: "Burrow #42"}
var enclosure = Enclosure{Home.Burrow: "Burrow #42"}
```

### Function type inference in assignment contexts

(1.27) A destination function type can now infer generic function type arguments in all assignment contexts, including composite literals, conversions, and channel sends.

```go
func identity[T any](value T) T { return value }

type IntFunc func(int) int

var funcs = []IntFunc{identity}
var fn = IntFunc(identity)

func send(ch chan<- IntFunc) {
    ch <- identity
}
```

## AST, tokens, types, and compiler-visible identities

### AST traversal and deprecated package APIs

(1.25.0) Use `ast.PreorderStack` when a traversal visitor needs the enclosing-node stack and control over descent. `parser.ParseDir` and the old package-level AST helpers `ast.FilterPackage`, `ast.PackageExports`, `ast.MergePackageFiles`, and `ast.MergeMode` are deprecated.

### End positions for AST literals

(1.26.0) `ast.BasicLit.ValueEnd` records the parsed literal’s precise end. When relocating a parsed literal by changing `ValuePos`, update or clear `ValueEnd` so formatting uses consistent positions.

### Reusing token files

(1.25.0) Use `(*token.FileSet).AddExistingFiles` to assemble a new file set from existing `*token.File` values.

### Type inspection

(1.25.0) Use `(*types.Var).Kind` to distinguish package variables, receivers, parameters, results, local variables, and struct fields. Use `types.LookupSelection` to look up a field or method as a `*types.Selection`.

### Type aliases in go/types

(1.27.0) The `gotypesalias` GODEBUG setting was removed. `go/types` always represents aliases with `*types.Alias` nodes.

### Relative line directive filenames

(1.27.0) The compiler resolves a relative filename in a `//line` or `/*line*/` directive against the directory containing the source file with that directive.

### Function literal names and code pointers

(1.27.0) Function literals now keep the same generated name when their enclosing function is inlined, so tests that assert symbol names may need updates. Closures with different captured values can share a code pointer in more cases.

## Reflection and core-library values

### Reflection pointers for strings

(1.23.0) `reflect.Value.Pointer` and `reflect.Value.UnsafePointer` now accept values of kind `reflect.String`.

### Reflection iterators

(1.26.0) Use `reflect.Type.Fields`, `Methods`, `Ins`, and `Outs` to iterate over type information. The value iterators yield both reflection metadata and a value, as in `for field, value := range v.Fields() { fmt.Println(field.Name, value) }` for a struct value `v`.

### Standard-library UUIDs

(1.27) Use the new `uuid` package to generate and parse UUIDs.

### Time-zone offset validation

(1.23.0) `time.Parse` and `time.ParseInLocation` now reject out-of-range time-zone offsets.

## Templates and Unicode

### Integer and iterator ranges in templates

(1.24.0) `text/template` can range over integers and iterator functions. For example, `{{range 3}}{{.}}{{end}}` renders `012`.

### Unicode property matching

(1.25.0) In regex property classes `\p{...}` and `\P{...}`, names are case-insensitive and ignore spaces, underscores, and hyphens, so `\p{lowercase-letter}` matches `\p{Ll}`. Accepted names include `Any`, `ASCII`, `Assigned`, `Cn`, and `LC`.

### Unicode categories

(1.25.0) `unicode.CategoryAliases` provides long names such as `Letter`. The new `unicode.Cn` and `unicode.LC` tables match unassigned code points and cased letters respectively, and `unicode.C` now includes `Cn`.

### Unicode 17 tables

(1.27.0) Unicode tables and Unicode-aware operations across the standard library now use Unicode 17 data, up from Unicode 15.

## Arithmetic and experimental SIMD

### Fused arithmetic on AMD64

(1.25.0) With `GOAMD64=v3` or higher, fused multiply-add can change exact floating-point results. Use `float64(a*b) + c` to force the intermediate rounding for `float64` operands.

### Portable and architecture-specific SIMD

(1.27) The new experimental `simd` package provides architecture-independent SIMD operations.

(1.27.0) Build with `GOEXPERIMENT=simd` for both portable `simd` and architecture-specific `simd/archsimd`. The latter revises its amd64 API and adds 128-bit vectors for ARM64 Neon and WebAssembly. Some amd64 processors also support 256- and 512-bit vectors.

(1.26.0) Build with `GOEXPERIMENT=simd` to use `simd/archsimd` on amd64. The experimental package exposes architecture-specific 128-, 256-, and 512-bit vectors such as `archsimd.Int8x16` and `archsimd.Float64x8`.
