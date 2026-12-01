# Platform, Middleware, and Migration

These items come from `kilted-kaiju`.

## CMake dependency linking

Replace the deprecated `ament_target_dependencies()` macro with
`target_link_libraries()` and exported CMake targets. Use the plain signature
if the target already uses it, including when `ament_add_gtest()` calls it
internally.

```cmake
find_package(rclcpp REQUIRED)
target_link_libraries(my_node PUBLIC rclcpp::rclcpp)
```

## Fast DDS dependency rename

Update references to the `fastrtps` dependency package to `fastdds`. The RMW
implementation names stay the same, and deployments that load XML profiles
need to check the renamed environment variables.

## Connext Micro deprecation

`rmw_connextddsmicro` stops receiving updates in Kilted and is scheduled for
removal in a future release.

## Dynamic typesupport

`rosidl_dynamic_typesupport` removes `float128` support. Update dynamic type
descriptions that use it.

## Windows dependencies

Kilted's Windows installation uses Pixi/Conda and pip for dependencies.
Dependencies are installed per workspace, so each workspace has its own
environment.

## Zenoh middleware support

`rmw_zenoh_cpp` is Tier 1 in Kilted, subject to the support tier of the platform
it runs on. `rmw_fastrtps_cpp` remains the default RMW.

## Connext DDS dependency

Kilted's `rmw_connextdds` targets Connext DDS 7.3.0.

## RMW-isolated test fixtures

`rmw_test_fixture` defines the API for configuring communication isolation for
tests. An RMW provider supplies the implementation, which
`rmw_test_fixture_implementation` discovers, loads, and invokes.

## DDS topic instances

Kilted supports DDS topic instances, so a DDS topic can carry separate updates
for several objects of the same kind.
