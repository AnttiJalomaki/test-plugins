# Dart language

## Declarations and constructors

### Wildcard declarations

(dart-3.7.0)

At language version 3.7, `_` in a local variable or parameter declaration introduces no binding, so it can appear more than once in the same scope. Rename declarations whose value you read. Top-level variables and members retain their existing behavior. Enable the `unnecessary_underscores` lint to flag placeholder names such as `__` that can now be `_`.

```dart
void logFailure(Future<void> future) {
  future.onError((_, _) {
    print('Error!');
  });
}
```

### Private named parameters

(dart-3.12.0)

A named initializing formal such as `this._name` sets the private field `_name` and exposes `name` as the public argument label. [Dart 3.12 announcement](https://dart.dev/blog/announcing-dart-3-12#private-named-parameters)

```dart
class Bird {
  Bird({required this._name});

  final String _name;
  String get name => _name;
}

void main() => print(Bird(name: 'Dash').name);
```

### Primary constructors: experimental and stable syntax

(dart-3.12.0)

Run `dart run --enable-experiment=primary-constructors bin/main.dart` to try the experiment. Class-header parameters can declare and initialize fields, an empty class body can be written as `;`, and constructors inside a class body can use the shorter `new` or `factory` syntax. [Dart 3.12 announcement](https://dart.dev/blog/announcing-dart-3-12#primary-constructors)

```dart
class Point(final int x, final int y);

class Pet {
  String name;

  new() : name = 'Fluffy';
  new withName(this.name);
}

class Dog extends Pet;

void main() {
  print(Point(1, 2).x);
  print(Pet.withName('Dash').name);
}
```

(dart-language-roadmap)

Primary constructors and concise `new` and `factory` declarations are stable in Dart 3.13. When moving a package off the 3.12 experiment, raise its language version via the SDK constraint and drop `--enable-experiment=primary-constructors` from its commands. [Dart 3.13 language changes](https://dart.dev/resources/language/evolution#dart-3-13)

```yaml
environment:
  sdk: ^3.13.0
```

### Repeated digit separators

(dart-language-roadmap)

Dart 3.6 allows multiple consecutive underscores between digits of a numeric literal, so you can distinguish larger groups within one number. [Digit separators](https://dart.dev/language/built-in-types#digit-separators)

```dart
const amount = 1__234_567;
```

### Use-specific deprecation annotations

(dart-3.10.0)

Choose `@Deprecated.extend`, `.implement`, `.subclass`, `.mixin`, or `.instantiate` to deprecate extension, implementation, extension and implementation together, mixin use, or instantiation, respectively. Use `@Deprecated.optional` on an optional parameter to signal that callers will need to pass it explicitly in a future release. [Dart 3.10 announcement](https://dart.dev/blog/announcing-dart-3-10)

```dart
@Deprecated.extend('Implement Transport instead.')
abstract class Transport {}

int retryCount({
  @Deprecated.optional('Pass attempts explicitly.') int attempts = 3,
}) => attempts;
```

## Dot shorthands

### Unnamed and generic constructor calls

(dart-3.10-dot-shorthands)

Use `.new()` to invoke an unnamed constructor. The expected type supplies the class and its generic type arguments for both unnamed and named calls. [Unnamed constructors](https://dart.dev/language/dot-shorthands#unnamed-constructors) · [Named constructors](https://dart.dev/language/dot-shorthands#named-constructors)

```dart
Map<String, int> scoresByName = .new();
List<int> scores = .filled(3, 0);
```

### Const constructor calls

(dart-3.10-dot-shorthands)

Write `const .origin()` to request a constant explicitly. Inside an existing constant context, the leading-dot call can omit `const` if the constructor and arguments permit constant evaluation. [Dot shorthands overview](https://dart.dev/language/dot-shorthands#overview) · [Constant expressions](https://dart.dev/language/dot-shorthands#constant-expressions)

```dart
class Point {
  const Point.origin() : x = 0;
  final int x;
}

Point origin = const .origin();
const List<Point> points = [.origin()];
```

### Context type in a chain

(dart-3.10-dot-shorthands)

Dart looks up the leading member on the expected type of the whole chain. The final value must be assignable to that type. [Chains](https://dart.dev/language/dot-shorthands#clear-context-type-required-in-chains)

```dart
String lowerH = .fromCharCode(72).toLowerCase();
```

### Equality and inequality

(dart-3.10-dot-shorthands)

With `==` and `!=`, the left operand’s static type supplies context for a shorthand used directly as the right operand. The rule applies only to that position, so a conditional expression on the right provides no context to its shorthand branches. [Equality checks](https://dart.dev/language/dot-shorthands#asymmetric-equality-checks)

```dart
enum Color { red, green, blue }

bool isGreen(Color color) => color == .green;
```

### Standalone expression statements

(dart-3.10-dot-shorthands)

Dart rejects a leading `.` at the start of an expression statement. Use the class qualifier for a standalone static call such as `Logger.log('Hello');`. [Expression statements](https://dart.dev/language/dot-shorthands#expression-statements-cant-start-with)

### Nullable and `FutureOr` context types

(dart-3.10-dot-shorthands)

Both `T?` and `FutureOr<T>` resolve leading-dot static members on `T` alone. [Nullable types and FutureOr](https://dart.dev/language/dot-shorthands#limited-handling-of-union-types)

```dart
import 'dart:async';

BigInt? zero = .zero;
FutureOr<int> parsePort() => .parse('80');
```

## Flow analysis and inference

### Null-safety-aware flow analysis

(dart-3.9.0)

Set the package's `environment.sdk` lower bound to 3.9 or later, for example `^3.9.0`, to opt into the updated flow analysis. It assumes null safety when computing type promotion, reachability, and definite assignment, so the analyzer can report `dead_code` in more places.

### Runtime checks for direct getter calls in DDC

(dart-3.9.0)

The Dart development compiler now checks direct calls to a function returned by a getter whose declared return type is a type parameter instantiated as `dynamic` or `Function`. Passing a `String` to such a function that requires an `int` now fails at runtime.

### Null-aware map elements

(dart-3.8.0)

In a Dart 3.8 map literal, prefix a nullable value expression with `?` to omit its entire entry when the value is `null`.

```dart
Map<String, String> labels(String? label) => {'label': ?label};
```

### Inference in a dynamic context

(dart-language-roadmap)

Starting with the Dart 3.5 SDK, when an `await` expression has a `dynamic` context, its operand is inferred in a `FutureOr<_>` context. When `e1 ?? e2` has a `dynamic` context, `e2` uses the static type of `e1` as its context. [Dart 3.5 inference changes](https://dart.dev/resources/language/evolution#dart-3-5)

### Null-aware spread inference for maps and sets

(dart-language-roadmap)

Dart 3.4 gives the operand of `...?` a nullable type context in map and set literals, matching list literals. [Dart 3.4 type analysis](https://dart.dev/resources/language/evolution#dart-3-4)

### Promotion of abstract getters

(dart-language-roadmap)

Dart 3.3 extends private final field promotion to private abstract getters when there are no conflicting declarations. A null check can therefore narrow the type of a later read of the getter. [Dart 3.3 language changes](https://dart.dev/resources/language/evolution#dart-3-3)

```dart
abstract class Reading {
  int? get _value;

  int valueOrZero() {
    if (_value != null) return _value;
    return 0;
  }
}
```

### Private names in `noSuchMethod`

(dart-language-roadmap)

From Dart 2.19, calls with inaccessible private names no longer delegate to `noSuchMethod`. Dispatch based on names from another library should use public member names. [Dart 2.19 language changes](https://dart.dev/resources/language/evolution#dart-2-19)

### Cyclic top-level type inference

(dart-language-roadmap)

Dart 2.19 reports an error for a cycle in top-level type inference. Add explicit types to break the inference cycle. [Dart 2.19 language changes](https://dart.dev/resources/language/evolution#dart-2-19)

### Inference of `Null` through `FutureOr`

(dart-language-roadmap)

Dart 2.6 changed how inference solves the constraint `Null <: FutureOr<T>`. Under Dart 2.6, the inferred `T` in this example is `Null`, where earlier versions inferred `dynamic`. [Dart 2.6 inference change](https://dart.dev/resources/language/evolution#dart-2-6)

```dart
import 'dart:async';

void showType<T>(FutureOr<T> Function() callback) => print(T);

void main() => showType(() {});
```

### Variance in superinterfaces

(dart-language-roadmap)

Dart 2.4 enforces covariant use of class type parameters in superinterfaces. For a class `A<T>`, `class B<T> extends A<void Function(T)>` is rejected because the function parameter position is contravariant. [Dart 2.4 variance change](https://dart.dev/resources/language/evolution#dart-2-4)

## Extension types

### `Object` as a superinterface

(flutter-dart-extension-types-current)

With a non-nullable representation, declare `implements Object` to use the extension type wherever an `Object` is required while keeping the rest of the representation's interface hidden. [Extension type superinterfaces](https://dart.dev/language/extension-types#implements)

```dart
extension type Id(int _value) implements Object {}

Object asObject(Id id) => id;
```

### Member redeclaration

(flutter-dart-extension-types-current)

An extension type can replace a superinterface member with a different signature, such as an index operator that returns `int` where `String` returns `String`. Use `@redeclare` to have the analyzer flag a declaration whose name matches no superinterface member, and enable `annotate_redeclares` to flag missing annotations. [Member redeclaration](https://dart.dev/language/extension-types#redeclare)

```dart
import 'package:meta/meta.dart';

extension type CodeUnits(String _value) implements String {
  @redeclare
  int operator [](int index) => _value.codeUnitAt(index);
}
```

### Redirecting factories to subtypes

(flutter-dart-extension-types-current)

An extension type's factory can redirect to a constructor of another extension type that implements it. The implementing type can have a narrower representation, such as `int` for `int?`. [Extension type factories](https://dart.dev/language/extension-types#implements)

```dart
extension type const MaybeInt._(int? _) {
  const factory MaybeInt(int value) = SomeInt;
}

extension type const SomeInt(int value) implements MaybeInt {}
```

### Constructor validation and runtime patterns

(flutter-dart-extension-types-current)

Casts and object patterns check the representation's runtime type and can give the value an extension type, bypassing its constructors. Invoke a constructor explicitly when validation must run. [Runtime type checks](https://dart.dev/language/extension-types#type-considerations)

```dart
extension type ParsedId._(int value) {
  ParsedId.fromString(String input) : value = int.parse(input);
}

void inspect(Object input) {
  if (input case ParsedId(:var value)) print(value);
}

void main() => inspect(7);
```

## Documentation and language roadmap

### Documentation-only imports and directive restrictions

(3.32-guide)

Use a doc import to make symbols from another library available to Dart documentation links.

```dart
/// @docImport 'dart:math';
library;

/// Seed for a [Random] generator.
const seed = 42;
```

(dart-3.8.0)

Use a bare URI in `@docImport`, including `package:` URIs and relative paths. Omit import aliases (`as`), combinators (`show` and `hide`), and deferred loading.

### Macro experiment ended

(dart-language-roadmap)

Dart ended development of the macro experiment, so existing generators can continue to use `build_runner`. The roadmap calls for shipping augmentations independently and pursuing dedicated language features for data serialization. [Macros and serialization roadmap](https://blog.dart.dev/an-update-on-dart-macros-data-serialization-06d3037d4f12#moving-forward)
