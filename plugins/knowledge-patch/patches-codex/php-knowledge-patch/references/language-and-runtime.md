# Language and Runtime

## Language compatibility and validation

### Recursive comparisons (8.4-migration)

A comparison that encounters recursion now throws a catchable `Error`.

### Readonly properties during cloning (8.4-migration)

`__clone()` can still reinitialize a `readonly` property by direct assignment. Indirect modification, including binding a reference to the property, is now forbidden during cloning.

### Boolean build constants (8.4-migration)

`PHP_DEBUG` and `PHP_ZTS` are now booleans. Update strict comparisons that expect integer flags.

### Typed extension constants (8.4-migration)

Date, Intl, PDO, Reflection, SPL, SQLite, and XMLReader now declare types on class constants. Check that overrides in subclasses have compatible types.

### Loose comparison of objects to booleans (8.5-migration)

Enums and other objects that do not support comparison, such as `CurlHandle`, now use their boolean cast for loose comparisons to booleans. This applies both to literals such as `$handle == true` and to boolean variables such as `$handle == $flag`.

### Static return types in final subclasses (8.5-migration)

An override in a final subclass can replace an inherited `static` return type with `self` or the final class name.

```php
abstract class Factory {
    abstract public static function create(): static;
}

final class Widget extends Factory {
    public static function create(): self {
        return new self();
    }
}
```

### Attribute target validation (8.5-migration)

Applying `#[\Attribute]` to an abstract class, enum, interface, or trait now fails at compile time. Add `#[\DelayedTargetValidation]` to defer validation to `ReflectionAttribute::newInstance()`.

```php
#[\DelayedTargetValidation]
#[\Attribute]
abstract class LegacyAttribute {}
```

### Destructuring non-arrays (8.5-migration)

Destructuring a non-array with `[]` or `list()` now emits a warning. A `null` right-hand side is exempt.

### Cast warnings (8.5-migration)

Explicit and implicit casts to `int` now warn when a float or float-like string falls outside the integer range. Casting `NAN` to another type also warns.

### Byte conversions (8.5-migration)

`chr()` deprecates integers outside 0–255, and `ord()` deprecates strings whose length differs from one byte.

### Deprecated identifiers (2026-11-php-release-notes)

Rename classes, functions, constants, and aliases named `let` or `is`, including aliases created with `class_alias()`. The name `_` is deprecated for constants and for class or constant aliases in `use` declarations, `namespace` is deprecated as a class constant name, and `readonly` is deprecated as a function name.

### Class-name strings in type checks (2026-11-php-release-notes)

Passing a class-name string to `is_a()` or `is_subclass_of()` with `$allow_string` set to `false` is deprecated. Pass an object or explicitly allow class-name strings when the check is intended to accept them.

### Returns from finally blocks (2026-11-php-release-notes)

A `return` inside `finally` is deprecated. Keep cleanup in `finally` and return from the enclosing function after the block.

### Magic method returns (2026-11-php-release-notes)

Returning a value from `__construct()` or `__destruct()` is deprecated. Declaring a nullable return type on `__debugInfo()` is also deprecated.

### Third argument to define (2026-11-php-release-notes)

Passing a third argument to `define()` is deprecated. Use the two-argument form to declare a constant.

### Imprecise base conversion (2026-11-php-release-notes)

`base_convert()`, `bindec()`, `hexdec()`, and `octdec()` now emit a notice when the conversion cannot represent the number precisely.

### Invalid flags and modes (2026-11-php-release-notes)

Invalid flags or modes now throw in `array_filter()`, `array_change_key_case()`, `pathinfo()`, and `scandir()`. Pass the named constants for the intended operation.

### Deprecated scalar aliases (2026-11-php-release-notes)

Use `is_float()` in place of `is_double()`, `is_int()` for `is_long()` and `is_integer()`, and `floatval()` for `doubleval()`.

## Constants, callables, namespaces, and cloning

### Symbol reuse across namespace blocks (8.4.0)

Leaving a namespace block clears the symbols tracked for that block. A later block can import a symbol under a name declared in the earlier block.

```php
namespace App {
    class Formatter {}
}

namespace App {
    use DateTimeImmutable as Formatter;

    $date = new Formatter('2024-11-21');
}
```

### Closures in constant expressions (8.5.0)

Constants, attribute arguments, and property or parameter defaults can hold closures and first-class callables.

```php
const DOUBLE = static function (int $n): int { return $n * 2; };
const LENGTH = strlen(...);
```

### Attributes on global constants (8.5.0)

A compile-time constant declaration accepts attributes, including `#[\Deprecated]`. Declare one with `#[\Deprecated] const OLD_LIMIT = 10;`.

### Casts in constant expressions (8.5.0)

A constant expression can use a cast such as `const LIMIT = (int) '42';`.

### Clone-time property replacement (8.5.0)

Pass a property map as the second argument to `clone()` to set values on the clone, including readonly properties during cloning.

```php
class Ticket {
    public function __construct(public readonly string $state) {}

    public function close(): self {
        return clone($this, ['state' => 'closed']);
    }
}
```

### Readonly property defaults (2026-11-php-release-notes)

A readonly property can have a default in its declaration, such as `public readonly int $version = 1;` inside a class.

### Objects stored in constants (2026-11-php-release-notes)

An object stored in a global or class constant can be mutated directly through the constant expression, as in `SETTINGS->enabled = true` for an object with a writable `enabled` property.

### Partial function application (2026-11-php-release-notes)

Partial application binds selected arguments when creating a callable. Invoke the resulting callable later with the remaining arguments.

## Reflection and lazy initialization

### Reflection method names (8.4-migration)

The single-argument `ReflectionMethod` constructor is deprecated. Use the named factory for a combined class and method name, as in `ReflectionMethod::createFromMethodName('DateTime::format')`.

### Reflection on missing values (8.5-migration)

Calling `ReflectionClass::getConstant()` for an absent constant or `ReflectionProperty::getDefaultValue()` for a property without a default is deprecated. Guard the calls with `hasConstant()` and `hasDefaultValue()`, respectively.

### Lazy-object reflection controls (8.4.0)

Use `ReflectionProperty::skipLazyInitialization()` or `setRawValueWithoutLazyInitialization()` to exempt a property from triggering initialization. `ReflectionClass::SKIP_INITIALIZATION_ON_SERIALIZE` keeps serialization from triggering initialization, and `ReflectionClass::SKIP_DESTRUCTOR` skips the destructor when resetting an object as a lazy ghost or proxy.

### Reflection string output (8.4.0)

The string forms of `ReflectionClassConstant` and `ReflectionProperty` now include attached doc comments.

## Containers, iteration, and argument handling

### Unregistering all autoloaders (8.5-migration)

Passing `'spl_autoload_call'` to `spl_autoload_unregister()` to clear the entire stack is deprecated. Iterate over `spl_autoload_functions()` and unregister each returned callable.

### Object-backed SPL containers (8.5-migration)

Using an object as the backing storage for `ArrayObject` or `ArrayIterator` is deprecated. `ArrayObject` now rejects enum cases.

### SplObjectStorage method deprecations

PHP 8.5 deprecates `SplObjectStorage::contains()`, `attach()`, and `detach()`. Use `offsetExists()`, `offsetSet()`, and `offsetUnset()` respectively.

### ArrayIterator method deprecations (2026-11-php-release-notes)

`ArrayIterator` deprecates `getFlags()`, `setFlags()`, `asort()`, `ksort()`, `uasort()`, `uksort()`, `natsort()`, `natcasesort()`, `serialize()`, and `unserialize()`.

### SPL inspection functions (2026-11-php-release-notes)

`spl_classes()` and `spl_object_hash()` are deprecated. Migrate to `(new ReflectionExtension('SPL'))->getClassNames()` for class names and `spl_object_id($object)` for object identity.

### Object traversal with array_walk (2026-11-php-release-notes)

Passing an object to `array_walk()` or `array_walk_recursive()` is deprecated. Extract its visible properties into an array before walking them.

### Arrays as iterator inputs

In PHP 8.2, `iterator_to_array()` and `iterator_count()` accept any `iterable`, so callers can pass an array directly.

### WeakMap entries that reference their own keys

In PHP 8.3, the garbage collector can remove a `WeakMap` entry when its key is reachable only through that entry's value. A cached value can refer to its key without keeping the entry alive by itself.

### WeakMap references for new keys (2026-11-php-release-notes)

Reference assignment can create a WeakMap entry. With an existing `WeakMap` and an object key, `$map[$key] =& $value` also works when the key is absent.

### Numeric iterator keys in argument unpacking

PHP 8.3.25 coerces numeric string keys such as `'0'` from iterators during argument unpacking. Such entries supply positional arguments.

### Redacting named variadic arguments

In PHP 8.3.29, `#[\SensitiveParameter]` on a variadic parameter also redacts values passed to it as named arguments in stack traces.

## Diagnostics, filtering, and serialization

### Output from buffer handlers (8.5-migration)

Emitting output inside a user output handler is deprecated. Return the transformed text from the callback. The deprecation diagnostic bypasses that handler and can still pass through the next outer handler.

### Compilation and class-linking diagnostics (8.5-migration)

Diagnostics are dispatched after compilation or class linking. A fatal error flushes pending diagnostics without invoking user-defined error handlers. Exceptions from an error handler processing a class-linking diagnostic remain exceptions and do not prevent linking.

### Fatal error backtraces (8.5.0)

Fatal error diagnostics now include a backtrace, including when a script exceeds its maximum execution time.

### Arguments in error output (2026-11-php-release-notes)

Use the `error_include_args` INI setting to control the inclusion of function arguments in error output.

### Exception-based filtering (8.5.0)

Use `FILTER_THROW_ON_FAILURE` to make validation failures throw an exception, as in `filter_var($input, FILTER_VALIDATE_INT, FILTER_THROW_ON_FAILURE)`. Combining it with `FILTER_NULL_ON_FAILURE` throws `ValueError`.

### Unserialize input changes (8.4-migration)

The `allowed_classes` array must contain class names, and invalid values now throw `TypeError` or `ValueError`. Legacy serialized strings that use the uppercase `S` tag are deprecated.

### JSON error locations (2026-11-php-release-notes)

Decoder error messages from `json_last_error_msg()` and thrown `JsonException` instances now include the error location. An unterminated JSON string is reported as a syntax error.
