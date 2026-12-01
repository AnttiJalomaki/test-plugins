# Server, Runtime, and APIs

## Startup, shutdown, and plugin loading

### Graceful SIGTERM shutdown

(9.1.0) Gazebo Sim handles `SIGTERM` as a graceful shutdown request, so a process supervisor can use it for an orderly stop. [Pull request #2747](https://github.com/gazebosim/gz-sim/pull/2747)

### Running-server detection

(9.2.0) Gazebo Sim checks for an already-running server at startup. [Pull request #2828](https://github.com/gazebosim/gz-sim/pull/2828)

### Invalid SDF at server startup

(10.1.1) Gazebo Sim 10.1.1 fixes a regression in how the server handles an invalid SDF file supplied at startup. [Pull request #3290](https://github.com/gazebosim/gz-sim/pull/3290)

### Static system plugin loading

(9.2.0) The simulator can load system plugins registered in a static plugin registry. [Pull request #2950](https://github.com/gazebosim/gz-sim/pull/2950)

## Command-line applications

### `gz` command loading

(jetty-highlights) The `gz` command dispatcher replaces its Ruby-based CLI loader with direct launches of standalone applications. [Documentation change #611](https://github.com/gazebosim/docs/pull/611/files#:~:text=https%3A//github.com/gazebosim/gz%2Dsim/pull/2849)

### Standalone simulation executable

(10.0.0) Gazebo Sim provides a standalone executable for the `gz sim` command. [Pull request #2932](https://github.com/gazebosim/gz-sim/pull/2932) · [Pull request #2849](https://github.com/gazebosim/gz-sim/pull/2849) · [Pull request #2990](https://github.com/gazebosim/gz-sim/pull/2990)

### Standalone model command

(9.2.0) Model inspection through `gz model` is available as a standalone executable. [Pull request #2724](https://github.com/gazebosim/gz-sim/pull/2724)

### Relocatable simulation executable

(10.1.0) `gz-sim-main` can run from a relocated Gazebo Sim installation. [Pull request #3105](https://github.com/gazebosim/gz-sim/pull/3105)

## System execution and entity management

### Physics and UserCommands execution order

(gz-sim10-migration) Starting in Gazebo Sim 9, `Physics::Update` and `UserCommands::PreUpdate` run before default-priority systems in their respective phases. Use the priority constants in `gz/sim/System.hh` when a custom system needs a specific order. [Gazebo Sim 8 to 9 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-8x-to-90)

### User command service results

(10.0.0) A `UserCommands` service response reports the outcome of executing the command, so clients can detect a command that fails during execution. [Pull request #2999](https://github.com/gazebosim/gz-sim/pull/2999) · [Pull request #2996](https://github.com/gazebosim/gz-sim/pull/2996)

### Clearing entity-component change tracking

(10.0.0) Callers can explicitly clear the `EntityComponentManager`’s tracking of additions and removals through its public API. [Pull request #3002](https://github.com/gazebosim/gz-sim/pull/3002)

### Entity creation on network secondaries

(10.1.0) Distributed simulations support entity creation on network secondaries. [Pull request #3160](https://github.com/gazebosim/gz-sim/pull/3160)

## Reset and test fixtures

### Public simulation reset API

(10.0.0) Applications can request a simulation reset through a public API. [Pull request #2648](https://github.com/gazebosim/gz-sim/pull/2648)

### Reset callbacks in test fixtures

(10.0.0) `TestFixture` supports `ISystemReset`, so fixture-based tests can exercise system reset callbacks. [Pull request #2647](https://github.com/gazebosim/gz-sim/pull/2647)

### Python system and test-fixture GIL handling

(9.2.0) Gazebo Sim corrects how it releases Python’s global interpreter lock (GIL) for Python systems and `TestFixture`. [Pull request #2618](https://github.com/gazebosim/gz-sim/pull/2618)
