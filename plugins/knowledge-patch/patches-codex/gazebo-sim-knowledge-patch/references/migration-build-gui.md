# Migration, Build, and GUI

## API migration and deprecation

### Runtime path accessors (jetty-migration)

Replace the removed `config.hh` path macros with their runtime accessors.

- `GZ_SIM_GUI_CONFIG_PATH` → `gz::sim::getGUIConfigPath()`
- `GZ_SIM_SYSTEM_CONFIG_PATH` → `gz::sim::getSystemConfigPath()`
- `GZ_SIM_SERVER_CONFIG_PATH` → `gz::sim::getServerConfigPath()`
- `GZ_SIM_PLUGIN_INSTALL_DIR` → `gz::sim::getPluginInstallDir()`
- `GZ_SIM_GUI_PLUGIN_INSTALL_DIR` → `gz::sim::getGUIPluginInstallDir()`
- `GZ_SIM_WORLD_INSTALL_DIR` → `gz::sim::getWorldInstallDir()`

### Component factory registration (jetty-migration)

In `gz::sim::components::Factory`, replace the removed `std::string` overloads of `Register` with `Register(const char *, ComponentDescriptorBase *, RegistrationObjectId)`. Replace the no-argument `Unregister()` with `Unregister(registrationId)`, using the ID supplied to `Register`.

### Component type name storage (gz-sim10-migration)

Since Gazebo Sim 8, `gz::sim::components::Component::typeName` has type `const char *`. Construct a `std::string` at call sites that need string member functions. [Gazebo Sim 7 to 8 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-7x-to-80)

### System time function rename (10.0.0)

Update calls from `systemTimeISO` to `systemTimeIso`. [Pull request #2691](https://github.com/gazebosim/gz-sim/pull/2691)

### Tick-tock deprecation (gazebo-releases)

Where possible, Gazebo deprecates an API in one major release and removes it in the following major release. Use compile-time or runtime deprecation warnings to identify calls to migrate before upgrading again. [Gazebo deprecation strategy](https://gazebosim.org/docs/latest/releases/#deprecation-strategy)

## GUI plugin and layout migration

### Qt 6 GUI migration (10.0.0)

Build GUI plugins for Gazebo Sim 10 against Qt 6. [Pull request #2832](https://github.com/gazebosim/gz-sim/pull/2832)

### QML bindings to C++ plugin objects (jetty-migration)

In `gz-gui10` plugin QML, prefix the exposed C++ object name with `_` in method calls and property bindings. For a plugin that exposed `MyClass`, change `MyClass.FunctionFoo()` to `_MyClass.FunctionFoo()`.

```qml
import QtQuick.Controls

Button {
    onClicked: _MyClass.FunctionFoo()
}
```

### Nullable GUI application pointer (jetty-migration)

Check whether `gz::gui::App()` returned `nullptr` before dereferencing the application pointer.

### GUI event loop (qt6-plugin-migration)

Let Gazebo GUI run the Qt event loop and avoid calling `QCoreApplication::processEvents()` manually in Qt 6 plugins. [Qt 6 plugin migration](https://github.com/gazebosim/gz-gui/blob/gz-gui10_10.0.0/tutorials/09_migration_qt6.md#qt-app-and-event-loop)

### Scene3D GUI plugin replacement (gz-sim10-migration)

When migrating a Gazebo Sim 6 GUI layout, use `MinimalScene` for rendering and `GzSceneManager` to synchronize scene entities. Restore the other Scene3D controls through the companion plugins `EntityContextMenuPlugin`, `InteractiveViewControl`, `CameraTracking`, `MarkerManager`, `SelectEntities`, `Spawn`, and `VisualizationCapabilities`. [Gazebo Sim 6 to 7 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-6x-to-70) · [Example SDF](https://github.com/gazebosim/gz-sim/blob/ff1c82b41e548dfdc8076374f9500db2df2c35a1/examples/worlds/minimal_scene.sdf#L29-L128)

## Building and packaging

### Unversioned package names (10.0.0)

Gazebo Sim 10 drops the major-version suffix from its package names. [Pull request #2726](https://github.com/gazebosim/gz-sim/pull/2726) · [Pull request #2843](https://github.com/gazebosim/gz-sim/pull/2843)

### Jetty dependency versions (10.1.0)

When building Gazebo Sim from source, use the Jetty version of each dependency. The build uses explicit versions to find Jetty packages. [Pull request #3256](https://github.com/gazebosim/gz-sim/pull/3256)

### Bazel builds and dependency modules

(9.2.0) Bazel support in 9.2.0 covers only the core `gz-sim` library. [Pull request #2933](https://github.com/gazebosim/gz-sim/pull/2933)

(9.3.0) Bazel can build Gazebo Sim systems in addition to the core library. [Pull request #2966](https://github.com/gazebosim/gz-sim/pull/2966)

(10.0.0) Gazebo Sim’s Bazel module uses the Jetty release branches for its Gazebo dependencies. [Pull request #3041](https://github.com/gazebosim/gz-sim/pull/3041)

(jetty-highlights) Declare Gazebo dependencies in `MODULE.bazel` using Bzlmod. The Bazel Central Registry carries Ionic and Jetty library releases and dependencies including DARTSim, Bullet, FreeImage, and Assimp.

(10.5.0) Gazebo Sim source builds with Bazel now default to Bazel 9.1.1. [Pull request #3802](https://github.com/gazebosim/gz-sim/pull/3802)

### Protocol Buffers v30 compatibility (10.0.0)

Gazebo Sim supports building against Protocol Buffers v30. [Pull request #3032](https://github.com/gazebosim/gz-sim/pull/3032) · [Pull request #2869](https://github.com/gazebosim/gz-sim/pull/2869)

### Vendored backward files (9.2.0)

Gazebo Sim dropped the vendored `backward` files from its installation. [Pull request #2838](https://github.com/gazebosim/gz-sim/pull/2838)

### Blender SDF exporter compatibility (10.5.0)

The `sdf_exporter.py` script supports newer Blender releases for exporting SDF. [Pull request #2678](https://github.com/gazebosim/gz-sim/pull/2678)

## GUI tools and platform behavior

### Component Inspector pose plots (9.2.0)

The Component Inspector can plot individual pose attributes again. [Pull request #2835](https://github.com/gazebosim/gz-sim/pull/2835)

### Wayland detection on WSLg (10.5.0)

Gazebo Sim also checks `WAYLAND_DISPLAY` when deciding whether to force X rendering. It detects WSLg sessions with `WAYLAND_DISPLAY=wayland-0` and an empty `XDG_SESSION_TYPE`. [Pull request #3665](https://github.com/gazebosim/gz-sim/pull/3665)

### Quick Start dialog on Windows (10.1.0)

The Quick Start dialog is disabled on Windows. [Pull request #3108](https://github.com/gazebosim/gz-sim/pull/3108)

## Release selection and library compatibility

### Release support dates (gazebo-releases)

Jetty LTS reaches end of life in May 2031, Harmonic LTS in May 2029, Fortress LTS in May 2027, and Ionic in December 2026. The release listed as M is planned for March 2027, with end of life in December 2028. [Gazebo release list](https://gazebosim.org/docs/latest/releases/#release-list)

### Rotary rolling release (gazebo-releases)

Rotary is an experimental rolling distribution built nightly from the `main` branch of every Gazebo library. It tracks development independently of the dated codenames and library major versions, with no scheduled end-of-life date. [Rolling releases](https://gazebosim.org/docs/latest/releases/#rolling-releases) · [Gazebo release list](https://gazebosim.org/docs/latest/releases/#release-list)

### Library API and ABI compatibility (gazebo-releases)

Each Gazebo codename keeps the major version of each library fixed, and incompatible API or ABI changes require a new library major version. Within a major version, a binary built against one minor release can run against a newer minor release. [Gazebo library versions](https://gazebosim.org/docs/latest/releases/#library-versions)

### Library prerelease version separator (gazebo-releases)

Gazebo library versions use `~` before the prerelease suffix. [Gazebo library versions](https://gazebosim.org/docs/latest/releases/#library-versions)

### Platform support across libraries (gazebo-releases)

Platform support applies to a release’s full library set and is defined for each operating-system and architecture combination. Officially supported combinations receive regular CI testing and binary packages, while best-effort combinations may receive CI coverage or packages. [Gazebo supported platforms](https://gazebosim.org/docs/latest/releases/#supported-platforms)
