# Verso Runtime

## Experimental runtime setup

### Starting Tauri with Verso

*(verso-runtime)*

The experimental `tauri-runtime-verso` backend replaces `tauri-runtime-wry` and required building Verso to obtain `versoview` in the March 2025 integration. Set the application-wide executable path and optional Servo resource directory before creating any webview window, and register the invocation scripts that some Tauri commands require.

```rust
use tauri_runtime_verso::{
    set_verso_path, set_verso_resource_directory, VersoRuntime, INVOKE_SYSTEM_SCRIPTS,
};

fn main() {
    set_verso_path("../verso/target/debug/versoview");
    // Optional. Supplies assets such as the user-agent stylesheet.
    set_verso_resource_directory("../verso/resources");

    tauri::Builder::<VersoRuntime>::new()
        .invoke_system(INVOKE_SYSTEM_SCRIPTS.to_owned())
        .run(tauri::generate_context!())
        .unwrap();
}
```

## Integration capabilities and limits

### CLI, plugins, and window support

*(verso-runtime)*

The integration supports the Tauri CLI, the official log and opener plugins, Vite CSS hot reload, `data-tauri-drag-region`, and window sizing, positioning, maximizing, minimizing, and closing. Window decorations, titles, transparency, and Verso-specific per-window options such as rounded corners were planned for later support.

### Document-start scripts

*(verso-runtime)*

In this integration, Servo loads document-start scripts from a userscript directory on disk.
