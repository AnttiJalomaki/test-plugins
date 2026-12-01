# Language Features and Standard APIs

## Module imports and type resolution

In the JDK 24 preview (batch `24-migration`), a type-import-on-demand declaration
takes precedence over a module import, so `List` below resolves to
`java.util.List`.

```java
import module java.desktop;
import java.util.*;

class Example {
    List<String> values = new ArrayList<>();
}
```

The declaration `import module java.se;` also imports public types in exported
`java.base` packages because `java.se` requires `java.base` transitively.

## Compact source files and standard streams

JDK 25 places `IO` in `java.lang` (batch `25`). Call `IO.println(...)` in a
compact source file, or use a static import to call `println(...)` directly.

```java
void main() {
    IO.println("Hello, world!");
}
```

`IO` reads from `System.in` and writes to `System.out`. It works with redirected
standard streams and in processes without an attached console
(batch `25-migration`).

## Lazy constants in preview code

The second preview of stable values revises the API around `LazyConstant`
(JDK 26, batch `26`). Update code using the JDK 25 preview and compile and run
it with `--enable-preview` on JDK 26.
