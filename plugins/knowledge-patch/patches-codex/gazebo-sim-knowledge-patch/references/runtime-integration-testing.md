# Runtime, Integration, and Testing

## Simulation steps and custom systems

### Velocity command lifetime (gz-sim10-migration)

Starting in Gazebo Sim 9, Physics deletes `*VelocityCmd` components after each time step. Reapply the command on every step that needs velocity control, including when the target velocity stays constant. [Gazebo Sim 8 to 9 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-8x-to-90)

### Physics and UserCommands execution order (gz-sim10-migration)

Starting in Gazebo Sim 9, `Physics::Update` and `UserCommands::PreUpdate` run before default-priority systems in their respective phases. Use the priority constants in `gz/sim/System.hh` when a custom system needs a specific order. [Gazebo Sim 8 to 9 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-8x-to-90)

### ForceTorque readings in Update (gz-sim10-migration)

Starting in Gazebo Sim 9, `ForceTorque` writes directly to the entity component manager during `Update` when the sensor entity has a `WrenchMeasured` component. It uses `gz::sim::systems::kPostPhysicsSensorPriority`, so a default-priority `Update` callback can read the current step’s wrench after Physics and ForceTorque have run. [Gazebo Sim 8 to 9 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-8x-to-90)

### Clearing entity-component change tracking (10.0.0)

Callers can explicitly clear the `EntityComponentManager`’s tracking of additions and removals through its public API. [Pull request #3002](https://github.com/gazebosim/gz-sim/pull/3002)

### Static system plugin loading (9.2.0)

The simulator can load system plugins registered in a static plugin registry. [Pull request #2950](https://github.com/gazebosim/gz-sim/pull/2950)

### Statically registered physics engines (10.0.0)

The Physics system can load physics-engine plugins from a static plugin registry. [Pull request #2991](https://github.com/gazebosim/gz-sim/pull/2991)

## Reset and Python testing

### Public simulation reset API (10.0.0)

Applications can request a simulation reset through a public API. [Pull request #2648](https://github.com/gazebosim/gz-sim/pull/2648)

### Reset callbacks in test fixtures (10.0.0)

`TestFixture` supports `ISystemReset`, so fixture-based tests can exercise system reset callbacks. [Pull request #2647](https://github.com/gazebosim/gz-sim/pull/2647)

### Python system and test-fixture GIL handling (9.2.0)

Gazebo Sim corrects how it releases Python’s global interpreter lock (GIL) for Python systems and `TestFixture`. [Pull request #2618](https://github.com/gazebosim/gz-sim/pull/2618)

## Server startup, shutdown, and commands

### Graceful SIGTERM shutdown (9.1.0)

Gazebo Sim handles `SIGTERM` as a graceful shutdown request, so a process supervisor can use it for an orderly stop. [Pull request #2747](https://github.com/gazebosim/gz-sim/pull/2747)

### Running-server detection (9.2.0)

Gazebo Sim checks for an already-running server at startup. [Pull request #2828](https://github.com/gazebosim/gz-sim/pull/2828)

### Invalid SDF at server startup (10.1.1)

Gazebo Sim 10.1.1 fixes a regression in how the server handles an invalid SDF file supplied at startup. [Pull request #3290](https://github.com/gazebosim/gz-sim/pull/3290)

### User command service results (10.0.0)

A `UserCommands` service response reports the outcome of executing the command, so clients can detect a command that fails during execution. [Pull request #2999](https://github.com/gazebosim/gz-sim/pull/2999) · [Pull request #2996](https://github.com/gazebosim/gz-sim/pull/2996)

### Entity creation on network secondaries (10.1.0)

Distributed simulations support entity creation on network secondaries. [Pull request #3160](https://github.com/gazebosim/gz-sim/pull/3160)

## Transport and client integration

### Zenoh transport selection (jetty-highlights)

Set `GZ_TRANSPORT_IMPLEMENTATION=zenoh` in the environment before launching Gazebo to select the Zenoh transport implementation. [Gazebo Transport issue #559](https://github.com/gazebosim/gz-transport/issues/559)

### ROS standard simulation interface (jetty-highlights)

Jetty supports the ROS `simulation_interfaces` API through `ros_gz`, so ROS clients can use the same simulation interface across compatible simulators. [Pull request #790](https://github.com/gazebosim/ros_gz/pull/790)

### WebSocket server and schemas

(10.0.0) The WebSocket server moved from `gz-launch` to Gazebo Sim. [Pull request #2792](https://github.com/gazebosim/gz-sim/pull/2792)

(10.1.0) The WebSocket server includes top-level enums in its Protobuf definitions, so clients can resolve fields that reference those enums. [Pull request #3130](https://github.com/gazebosim/gz-sim/pull/3130)

### Step state in world statistics (gz-sim10-migration)

When porting Gazebo Sim 6 subscribers to the `stats` topic, switch from the header’s `step` entry to the `stepping` field on `WorldStatistics`. [Gazebo Sim 6 to 7 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-6x-to-70)

## Command executables

### Standalone simulation executable (10.0.0)

Gazebo Sim provides a standalone executable for the `gz sim` command. [Pull request #2932](https://github.com/gazebosim/gz-sim/pull/2932) · [Pull request #2849](https://github.com/gazebosim/gz-sim/pull/2849) · [Pull request #2990](https://github.com/gazebosim/gz-sim/pull/2990)

### Standalone model command (9.2.0)

Model inspection through `gz model` is available as a standalone executable. [Pull request #2724](https://github.com/gazebosim/gz-sim/pull/2724)

### `gz` command loading (jetty-highlights)

The `gz` command dispatcher replaces its Ruby-based CLI loader with direct launches of standalone applications. [Documentation change #611](https://github.com/gazebosim/docs/pull/611/files#:~:text=https%3A//github.com/gazebosim/gz%2Dsim/pull/2849)

### Relocatable simulation executable (10.1.0)

`gz-sim-main` can run from a relocated Gazebo Sim installation. [Pull request #3105](https://github.com/gazebosim/gz-sim/pull/3105)
