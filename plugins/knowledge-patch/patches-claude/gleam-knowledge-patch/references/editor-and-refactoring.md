# Editor and refactoring

## Editor integration

### Language server project boundaries

For a manual editor integration, launch `gleam lsp` from the workspace root. It type-checks unsaved buffers across projects using each project's target, stops before code generation or Erlang and Elixir compilation, and offers only formatting for standalone files.

### Code folding

(1.15.0) The language server provides folding ranges for contiguous import blocks and multiline top-level functions, custom types, constants, and type aliases.

## Navigation and renaming

### Rename bindings, project definitions, and record fields

(1.8.0) Use your editor's Rename command on a local variable or function argument. The language server updates its binding and all its uses.

(1.10.0) Use your editor's Find References or Rename command on a Gleam type or value to find or update its uses across modules in the project.

(1.18.0-update-2) Go to Definition, Find References, and Rename work on record fields across modules. Invoke them on a field declaration, a labelled constructor argument or pattern, a record update label, or a field access such as `person.name`.

### Rename type variables

(1.18.0-update-2) Use Rename on a type variable in a function, type, or constant declaration to update its occurrences in that declaration.

### Update references when moving module files

(1.18.0-update-2) When the editor reports a Gleam file rename or move, the language server updates its imports and affected qualifiers. Moving `db_users.gleam` to `database/user.gleam` changes `import db_users` to `import database/user` and `db_users.new(...)` to `user.new(...)`.

### Rename import aliases from qualified usages

(1.15.0) Invoke Rename on the qualifier in a usage such as `element.Element` or `element.text`. Renaming it to `el` adds or updates `as el` on the import and rewrites the qualified usages in that module.

### Navigation in patterns and guards

(1.13.0) Go to Definition and Rename work from alternatives in `case` patterns, such as `Wobble` in `Wibble | Wobble`.

(1.15.0) Rename and Find References can start on the prefix alias or the remainder binding in a string-prefix pattern such as `"id:" as prefix <> rest`.

(1.15.0) Rename, Go to Definition, Find References, and hover now work from expressions inside `case` guards.

### Go to type definition

(1.9.0) Invoke your editor's Go to Type Definition command on a Gleam expression to see and jump to the type definitions for the values used in it.

### Highlight local references

(1.17.0) When the cursor is on a local variable, the language server can highlight its binding and uses in the current document through `textDocument/documentHighlight`.

## Hover and completion

### Inspect patterns, modules, and record fields

(1.7.0) The language server displays type and documentation information when you hover over a pattern or a function label.

(1.9.0) Hover over the qualifier of an imported type or value, such as `list` in `list.map`, to read the module's documentation.

(1.13.0) Hover over the field in a record access expression such as `user.name` to see its documentation when the field has any.

(1.17.0) Hover over `..person` in a record update such as `Person(..person, age: 61)` to see which fields the new record inherits from `person`.

### Completion contexts and ranking

(1.8.0) The language server can offer completions while you write an incomplete pipeline or a `case` expression with no body.

(1.14.0) Autocomplete ranks candidates that produce the expected type higher in the suggestion list.

(1.16.0) The language server suggests labelled fields in record updates and filters out value suggestions when completing a qualified type.

### Editor features inside constants

(1.11.0) Hover, autocomplete, and Go to Definition now work in module-level constant expressions.

## Generate and annotate definitions

### Generate functions and infer their parameters

(1.8.0) Invoke the Generate Function code action on an undefined function call. The language server inserts a definition with a `todo` body and infers parameter and return annotations from the call and its context.

(1.11.0) Generate Function preserves call-site labels and uses argument variable names for parameters. A call such as `remove(each: number, in: list)` can generate parameters `each number: Int` and `in list: List(Int)`.

(1.13.0) Invoke Generate Function on a missing qualified call such as `maths.subtract(2, 1)`. It adds a `pub fn` stub with inferred annotations and a `todo` body to the imported module.

(1.14.0) Invoke Generate Function on an unresolved name in a constant value when its inferred type identifies it as a function.

(1.14.0) Generate Function uses field labels when an argument is a record access. For example, `authenticate(user.id, user.name)` yields parameters named `id` and `name`.

(1.13.0) Add Type Annotations and Generate Function choose type-variable names in the context of the function they edit. For example, annotating `fn pair(a, b) { #(a, b) }` can produce `fn pair(a: a, b: b) -> #(a, b)` even if another function uses `a` and `b` as type variables.

### Generate types and variants

(1.18.0-update-2) Invoke Generate Missing Type on an unknown type reference to insert a declaration with the needed type parameters. For example, `Wibble(Int)` generates the stub `pub type Wibble(a)`.

(1.11.0) Invoke Generate Variant on an undefined constructor where the expected custom type can be inferred. The action adds the constructor to that type and infers its field types and any labels from the use.

(1.15.0) Use the quick fix on an undeclared type variable in a constructor field. For example, if `Store(value: a)` appears inside `pub type Store { ... }`, the fix changes the declaration header to `pub type Store(a)`.

### Annotate all top-level definitions

(1.14.0) Invoke Annotate All Top Level Definitions on a definition name to add missing type annotations to the current module's constants and function signatures in one edit.

### Replace a type hole with its inferred type

(1.16.0) Invoke the code action on `_` in a type annotation. For example, it changes `Result(_, LoadError)` to `Result(User, LoadError)` when the compiler infers `User`.

### Create a missing module from an import

(1.17.0) Invoke Create Module on an unresolved import to create the corresponding file in the current package. For example, `import wobble/woo` in a source module offers to create `src/wobble/woo.gleam`.

## Pattern matching and case refactorings

### Generate cases for bindings, discards, and calls

(1.8.0) Invoke the pattern-match code action on a variable binding or function argument. The language server inserts a `case` with the patterns needed for its type and a `todo` body for each branch. A `Result` gets `Ok(value)` and `Error(value)` branches.

(1.13.0) The pattern-match action generates `[]` and `[first, ..rest]` branches for lists and is available on variables introduced by destructuring. On a binding inside a `case` pattern, it specializes the existing clause into one clause per variant of the binding's type.

(1.17.0) Invoke the pattern-match code action on a discard in a `case` pattern to split the clause by the discarded value's type. For example, an `Ok(_)` clause that discards a list expands into `Ok([])` and `Ok([first, ..rest])` clauses.

(1.18.0-update-2) Invoke Pattern Match on Value on a call such as `load_user()` to wrap the call in a `case` based on its return type. A `Result` produces `Ok(value)` and `Error(value)` branches with `todo` bodies.

### Missing patterns, field labels, and internal types

(1.11.0) Nonexhaustive `case` diagnostics and the code action that adds missing clauses include record field labels in their patterns, such as `Student(name:, age:)`.

(1.14.0) Exhaustiveness errors and Add Missing Patterns list missing variants in the order they were declared in the custom type.

(1.15.0) Add Missing Patterns inserts a catch-all for internal types, and inexhaustiveness errors hide their structure. Field completion also omits fields of internal types.

### Convert a nonexhaustive `let` to `case`

(1.7.0) The language server can rewrite a plain `let` that uses a partial pattern into a `case`. For `let Ok(value) = result`, the rewrite returns `value` from the `Ok` branch and adds `Error(_) -> todo` for you to fill in.

### Remove unreachable case clauses

(1.13.0) The language server offers a quick fix on unreachable-clause diagnostics. If `Ok(_)` already handles every successful result, the action can remove the later `Ok(Admin)` and `Ok(Member)` clauses together.

### Collapse nested case expressions

(1.13.0) Invoke the action on an outer clause when its body matches a variable bound by that clause. An outer `User(name:)` clause that matches `name` against `"Joe"` and `_` becomes `User(name: "Joe")` and `User(name: _)` clauses in the outer `case`.

### Merge case branches

(1.14.0) Select case clauses with the same body and invoke Merge Case Branches to combine their patterns with `|` and keep one copy of the body.

### Remove redundant tuples in case expressions

Invoke Remove Redundant Tuples on `case #(a, b)` to turn it into `case a, b`. It also rewrites clause patterns, for example turning `#(1, 2)` into `1, 2` and `_` into `_, _`.

## Argument labels and record patterns

### Fill missing labels in calls, patterns, and constants

(1.8.0) The Fill Labels code action inserts missing labelled arguments with `todo` values even when the call already supplies some arguments. For example, `string.replace("wibble")` becomes `string.replace("wibble", each: todo, with: todo)`.

(1.11.0) Invoke Fill Labels on an incomplete record pattern. For a `Person` with `age`, `name`, and `job` fields, it expands `Person(age:)` to `Person(age:, name:, job:)`.

(1.15.0) Fill Labels uses an in-scope variable as the argument value when its name matches the label and its type matches the expected type. It inserts `todo` when it finds no match.

(1.17.0) In a constant constructor call, Fill Labels inserts missing labelled arguments with `todo` values. For a `User` with `id` and `name` fields, it expands `pub const user = User(id: 1)` to `pub const user = User(id: 1, name: todo)`.

### Label existing arguments

(1.13.0) Add Omitted Labels labels existing positional arguments. For a constructor with `first_name` and `last_name` fields, it can turn `User(first_name, "Smith")` into `User(first_name:, last_name: "Smith")`.

(1.14.0) Add Omitted Labels now works when a call already supplies some arguments by label.

### Bind fields omitted by a pattern

(1.10.0) Invoke Fill Unused Fields on the `..` in a constructor pattern to bind each omitted field. For a record with only `id` and `name` fields, it changes `let User(..) = user` to `let User(id:, name:) = user`.

## Extraction and expression transformations

### Extract variables and pipeline prefixes

(1.7.0) Place the cursor on an expression, such as a list literal passed to a function, and invoke the extract-variable code action. The language server inserts a `let` binding and replaces the expression with the variable.

(1.15.0) Select the start of a pipeline and invoke Extract Variable to bind it to a local name, then feed that name into the remaining stages.

### Extract an expression into a constant

(1.10.0) Use Extract Constant on an expression that can be evaluated as a constant, including a list that refers to existing constants. The action creates a module-level `const` and replaces the expression with its name.

### Inline a variable from its declaration

(1.14.0) Invoke Inline Variable with the cursor on the declaration's `let` keyword.

### Extract functions from expressions, callbacks, and pipelines

(1.13.0) Select an expression and invoke Extract Function to move it to a private module-level function. The action passes referenced local bindings as arguments and infers their types and the return type. Use Rename to replace the generated name `function`.

(1.15.0) Select an anonymous function and invoke Extract Function to move its body into a named function. If `fn(number) { number * multiplier }` closes over `multiplier`, the action adds it as a parameter to the new function and leaves a capture such as `function(_, multiplier)` at the call site.

(1.16.0) Select consecutive pipeline stages and invoke Extract Function to replace them with one stage that passes the incoming value to a new helper. On an assignment, the action moves the right-hand side into a helper and keeps the binding.

### Callbacks, captures, and use expressions

(1.7.0) The language server offers code actions to convert between `use` and explicit callbacks in both directions. Expanding a `use` puts the following expressions inside an anonymous function passed as the last argument to the call.

(1.7.0) The expand-function-capture code action can turn `int.add(_, 11)` into `fn(value) { int.add(value, 11) }` so you can edit the callback body directly.

(1.16.0) Use Remove Anonymous Function on a forwarding callback such as `fn(n) { int.absolute_value(n) }` to replace it with `int.absolute_value`. Use Add Anonymous Function on the function reference to wrap it in a callback you can edit.

### Convert calls to and from pipelines

(1.9.0) The language server offers code actions to convert between nested calls and pipelines. To pipe an argument other than the first, select that argument before converting the call.

### Add or remove expression blocks

(1.10.0) Invoke Wrap in Block inside the right-hand side of an assignment or the body of a `case` clause. The action puts the existing expression inside braces so you can add expressions before it.

(1.12.0) Invoke the Remove Block code action on a block containing one expression to remove the braces and keep the expression.

### Interpolate strings

(1.9.0) Invoke the action at a cursor position inside a string literal to split it and insert `<> todo <>`. Selecting a valid Gleam name interpolates it as a variable. For example, selecting `name` in `"Hi name!"` produces `"Hi " <> name <> "!"`.

(1.15.0) Interpolate String can cut out any selected substring for interpolation, including text that contains spaces or punctuation.

### Correct operators in expressions and guards

(1.10.0) When there is a suitable operator for the operand types, the diagnostic points at the operator and the language server offers a fix. For example, it can replace `+` with `<>` in `"Hi, " + "Sam"`.

(1.17.0) The operator quick fix is available inside `case` guards. For example, it can replace the `+` in `if name == "rai" + "chu"` with the string concatenation operator `<>`.

### Remove all debug echoes in a module

(1.10.0) The Remove Echo code action strips every `echo` in the current module and keeps the underlying expressions. For example, `echo 1 + 2` becomes `1 + 2`.

### Explicitly discard an unused Result

Invoke Discard Unused Result on a statement returning a `Result` to make intentional discarding explicit, for example changing `flush()` to `let _ = flush()`.

### Convert integer literal bases

(1.18.0-update-2) Invoke the conversion code action on an integer literal to rewrite it in another base. For example, `0b1011` can become `11`, `0o13`, or `0xB`.

### Convert comments to and from documentation

(1.18.0-update-2) The language server can convert a leading `//` comment block to module documentation (`////`) or a comment block above a definition to definition documentation (`///`). It can also convert documentation back to ordinary comments.

## Imports and qualification

### Qualify and unqualify references

Qualify updates the import and every use of the chosen name in the module, for example turning `Some(1)` into `option.Some(1)`. Qualify covers types and values, while Unqualify covers types and custom type constructors.

(1.14.0) The Qualify and Unqualify code actions are available inside module-level constant definitions.

### Remove unused unqualified imports

(1.11.0) Remove Unused Imports now removes unused names from mixed import lists. For example, `import a_module.{type Unused, unused, used}` becomes `import a_module.{used}` when only `used` is referenced.

## Generate decoders and encoders

### Generate dynamic decoders for records and variants

(1.7.0) Invoke the code action on the type declaration header. For a record with labelled fields, it generates a decoder using `gleam/dynamic/decode`, with `decode.field` calls for the field names and `decode.success` wrapping the constructed value.

(1.9.0) The decoder code action generates a `gleam/dynamic/decode` decoder that reads a `"type"` string field and selects a constructor using tags such as `"adult"` for `Adult`. Replace the `todo` in the generated `decode.failure` branch with a fallback value of the custom type so the decoder can return an error for unknown tags.

(1.15.0) Generate Dynamic Decoder now handles `Nil` and tries to supply a zero value for `decode.failure`.

### Generate JSON encoders with explicit fields

(1.9.0) Invoke the encoder code action on a custom type declaration to generate a function returning `json.Json` using `gleam_json`. For a record with labelled fields, the generated JSON object uses those labels as keys.

(1.10.0) Generate JSON Encoder now produces an explicit pattern such as `let Person(name:, age:) = person`. Adding a field to `Person` then causes a compile error in the generated encoder so you can update the JSON object.

## Formatting

### Redundant function captures

(1.9.0) `gleam format` simplifies a capture whose only argument is a hole, such as `io.print(_)`, to the function reference `io.print`.

### Control multiline list formatting

(1.12.0) Add a trailing comma to keep a list multiline even when it fits on one line. The formatter can group multiple elements on a line and preserves single blank lines inside lists. Removing the trailing comma lets it try the single-line layout again.

```gleam
pub fn priorities() -> List(Int) {
  [
    1,
    2,

    10,
  ]
}
```

### Formatter simplifies repeated negation

(1.13.0) The formatter removes pairs of negation operators. For example, `--11` becomes `11` and `!!!False` becomes `!False`.

### Formatter preserves blocks in case guards

(1.13.0) The formatter keeps braces around blocks in `case` guards, including when operator precedence makes the braces optional.

### Long nested tuple formatting

(1.16.0) When a nested tuple is too long for one line, `gleam format` prefers putting each element of the outer tuple on its own line. Inner tuples can stay on one line when they fit.

### Remove redundant import aliases

(1.18.0-update-2) `gleam format` drops an import alias when its name matches the imported name. For example, `import wibble.{Wibble as Wibble}` becomes `import wibble.{Wibble}`.
