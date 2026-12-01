# Interoperability and Portability

## Browser execution

### Popcorn browser bridge

Attribution: `interop-and-portability`.

Popcorn runs a subset of Elixir in the browser on AtomVM compiled to WebAssembly. Register a named process with `Popcorn.Wasm.register/1` and pass JavaScript function source to `Popcorn.Wasm.run_js/1` to execute it in the browser.

```elixir
defmodule HelloPopcorn do
  use GenServer

  def start_link(args), do: GenServer.start_link(__MODULE__, args, name: :main)

  @impl true
  def init(_args) do
    Popcorn.Wasm.register(:main)
    Popcorn.Wasm.run_js("() => { document.body.textContent = 'Hello from WASM'; }")
    :ignore
  end
end
```

### Hologram client actions

Attribution: `interop-and-portability`.

Hologram transpiles Elixir to JavaScript on top of Phoenix. Bind a browser event in a `~HOLO` template to an `action/3` clause and call `put_state/3` to update component state in the browser.

```elixir
defmodule PointerPosition do
  use Hologram.Component

  def init(_props, component, _server), do: put_state(component, label: "Press here")

  def template do
    ~HOLO"""
    <button $pointer_down="mark">{@label}</button>
    """
  end

  def action(:mark, params, component) do
    put_state(component, :label, "x = #{params.event.offset_x}")
  end
end
```

## Native function bindings

### Fine C++ NIF bindings

Attribution: `interop-and-portability`.

Fine uses the C++ function signature to decode Elixir arguments and encode return values. It supports Elixir structs and translates C++ exceptions into Elixir exceptions.

```cpp
#include <fine.hpp>

int64_t add(ErlNifEnv *env, int64_t a, int64_t b) {
  return a + b;
}

FINE_NIF(add, 0);
FINE_INIT("Elixir.Example");
```

### Rustler function registration

Attribution: `interop-and-portability`.

Annotate functions with `#[rustler::nif]` and register them with `rustler::init!("Elixir.Example");`, supplying just the Elixir module name.

### Inline Zig NIFs

Attribution: `interop-and-portability`.

Zigler compiles public Zig functions in `~Z` at build time and exposes them directly as Elixir functions, including in IEx and scripts. Zigler integrates with `mix format` for Zig source and with IEx's `h` for Zig documentation.

```elixir
Mix.install([:zigler])

defmodule Example do
  use Zig, otp_app: :zigler

  ~Z"""
  pub fn add(a: i64, b: i64) i64 {
    return a + b;
  }
  """
end

Example.add(1, 2)
```

## Embedded Python

### Pythonx sigil bindings

Attribution: `interop-and-portability`.

Import the `~PY` sigil to use Elixir bindings directly in embedded Python code. Pass project TOML to `Pythonx.uv_init/1` to provision Python and its dependencies with uv.

```elixir
Mix.install([{:pythonx, "~> 0.4.0"}])
Pythonx.uv_init("""
[project]
name = "myapp"
version = "0.0.0"
requires-python = "==3.13.*"
dependencies = ["numpy==2.2.2"]
""")

import Pythonx, only: :sigils
x = 1

~PY"""
import numpy as np
np.int64(x) + np.int64(2)
"""
# => #Pythonx.Object<np.int64(3)>
```

## Distributed Swift actors

### Swift actors over Erlang distribution

Attribution: `interop-and-portability`.

Swift programs can communicate with Erlang and Elixir nodes through Erlang distribution. [Swift Erlang Actor System](https://github.com/otp-interop/swift-erlang-actor-system)
