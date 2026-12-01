# GUI, Transport, and ROS

## GUI plugin migration

### Qt 6 GUI migration

(10.0.0) Build GUI plugins for Gazebo Sim 10 against Qt 6. [Pull request #2832](https://github.com/gazebosim/gz-sim/pull/2832)

### QML bindings to C++ plugin objects

(jetty-migration) In `gz-gui10` plugin QML, prefix the exposed C++ object name with `_` in method calls and property bindings. For a plugin that exposed `MyClass`, change `MyClass.FunctionFoo()` to `_MyClass.FunctionFoo()`. Qt 6 plugin migration

```qml
import QtQuick.Controls

Button {
    onClicked: _MyClass.FunctionFoo()
}
```

### Nullable GUI application pointer

(jetty-migration) Check whether `gz::gui::App()` returned `nullptr` before dereferencing the application pointer. Qt 6 plugin migration

### GUI event loop

(qt6-plugin-migration) Let Gazebo GUI run the Qt event loop and avoid calling `QCoreApplication::processEvents()` manually in Qt 6 plugins. [Qt 6 plugin migration](https://github.com/gazebosim/gz-gui/blob/gz-gui10_10.0.0/tutorials/09_migration_qt6.md#qt-app-and-event-loop)

### Scene3D GUI plugin replacement

(gz-sim10-migration) When migrating a Gazebo Sim 6 GUI layout, use `MinimalScene` for rendering and `GzSceneManager` to synchronize scene entities. Restore the other Scene3D controls through the companion plugins `EntityContextMenuPlugin`, `InteractiveViewControl`, `CameraTracking`, `MarkerManager`, `SelectEntities`, `Spawn`, and `VisualizationCapabilities`. [Gazebo Sim 6 to 7 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-6x-to-70) · [Example SDF](https://github.com/gazebosim/gz-sim/blob/ff1c82b41e548dfdc8076374f9500db2df2c35a1/examples/worlds/minimal_scene.sdf#L29-L128)

## Visualization and inspection

### Frustum visualization

(9.1.0) Use Visualize Frustum to display a frustum in the simulation view. [Pull request #2707](https://github.com/gazebosim/gz-sim/pull/2707)

### Component Inspector pose plots

(9.2.0) The Component Inspector can plot individual pose attributes again. [Pull request #2835](https://github.com/gazebosim/gz-sim/pull/2835)

### Global illumination debug visualization

(10.1.0) Disabling global illumination while a debug visualization is active updates the GUI to reflect that global illumination is disabled. [Pull request #3062](https://github.com/gazebosim/gz-sim/pull/3062)

### Contact visualization marker arrays

(10.5.0) Contact visualization now groups contact markers into marker arrays. [Pull request #3737](https://github.com/gazebosim/gz-sim/pull/3737)

### Server-side light visuals

(9.2.0) The simulation server stops creating visual representations of lights. [Pull request #2888](https://github.com/gazebosim/gz-sim/pull/2888)

## Platform-specific GUI behavior

### Wayland detection on WSLg

(10.5.0) Gazebo Sim also checks `WAYLAND_DISPLAY` when deciding whether to force X rendering. It detects WSLg sessions with `WAYLAND_DISPLAY=wayland-0` and an empty `XDG_SESSION_TYPE`. [Pull request #3665](https://github.com/gazebosim/gz-sim/pull/3665)

### Quick Start dialog on Windows

(10.1.0) The Quick Start dialog is disabled on Windows. [Pull request #3108](https://github.com/gazebosim/gz-sim/pull/3108)

## Transport and ROS integration

### Zenoh transport selection

(jetty-highlights) Set `GZ_TRANSPORT_IMPLEMENTATION=zenoh` in the environment before launching Gazebo to select the Zenoh transport implementation. [Gazebo Transport issue #559](https://github.com/gazebosim/gz-transport/issues/559)

### ROS standard simulation interface

(jetty-highlights) Jetty supports the ROS `simulation_interfaces` API through `ros_gz`, so ROS clients can use the same simulation interface across compatible simulators. [Pull request #790](https://github.com/gazebosim/ros_gz/pull/790)

## WebSocket integration

### WebSocket server

(10.0.0) The WebSocket server moved from `gz-launch` to Gazebo Sim. [Pull request #2792](https://github.com/gazebosim/gz-sim/pull/2792)

### Top-level enums in WebSocket schemas

(10.1.0) The WebSocket server includes top-level enums in its Protobuf definitions, so clients can resolve fields that reference those enums. [Pull request #3130](https://github.com/gazebosim/gz-sim/pull/3130)
