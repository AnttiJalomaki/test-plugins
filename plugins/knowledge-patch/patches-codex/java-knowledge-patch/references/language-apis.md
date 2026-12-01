# Language, APIs, and Concurrency

## Compact source files and standard streams

JDK 25 places `IO` in `java.lang`. Call `IO.println(...)` in a compact source
file, or use a static import to call `println(...)` directly. (Batch `25`.)

```java
void main() {
    IO.println("Hello, world!");
}
```

`IO` reads from `System.in` and writes to `System.out`. It works with redirected
standard streams and in processes without an attached console.
(Batch `25-migration`.)

## Preview module imports

In the JDK 24 preview, a type-import-on-demand declaration takes precedence
over a module import. In this example, `List` resolves to `java.util.List`.
(Batch `24-migration`.)

```java
import module java.desktop;
import java.util.*;

class Example {
    List<String> values = new ArrayList<>();
}
```

The declaration `import module java.se;` also imports public types in exported
`java.base` packages because `java.se` requires `java.base` transitively.

## Preview lazy constants

In JDK 26, the second preview of stable values revises the API around
`LazyConstant`. Update code using the JDK 25 preview and compile and run it
with `--enable-preview` on JDK 26. (Batch `26`.)

## HTTP/3 in the standard HTTP client

`java.net.http.HttpClient` supports HTTP/3 as a permanent API feature in JDK 26.
Keep fallback available where appropriate because HTTP/3 selection depends on
server support, network reachability, TLS and QUIC configuration, and client
policy. (Batch `26`.)

## Datagram socket construction

JDK 25 removes the ability to create datagram sockets through `java.net.Socket`
constructors. Use `DatagramSocket` or `DatagramChannel`. (Batch `25-migration`.)

## Cooperative thread cancellation

JDK 26 removes `Thread.stop()`. Calls fail to compile against JDK 26, and older
bytecode can throw `NoSuchMethodError`. Use interruption or another cooperative
cancellation mechanism. (Batch `26-migration`.)
