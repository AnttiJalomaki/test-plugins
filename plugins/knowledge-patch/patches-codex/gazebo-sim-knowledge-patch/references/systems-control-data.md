# Systems, Control, and Data

## Vehicle and joint control

### Drive-to-pose system (9.2.0)

Use the `DriveToPoseController` system plugin to drive a model to a target pose. [Pull request #2679](https://github.com/gazebosim/gz-sim/pull/2679)

### Mecanum drive (10.0.0)

The `MecanumDrive` system controls mecanum-wheel vehicles and provides odometry and transform output. [Pull request #2297](https://github.com/gazebosim/gz-sim/pull/2297)

### Wheel slip maps

(10.0.0) Use the `LookupWheelSlip` system to configure wheel slip from a slip map. The system resolves the map file through `common::findFile`. [Pull request #3003](https://github.com/gazebosim/gz-sim/pull/3003) · [Pull request #3087](https://github.com/gazebosim/gz-sim/pull/3087)

(jetty-highlights) `LookupWheelSlip` accepts an 8-bit RGB lookup image. Assign friction values to the colors used for different surface patches. [Pull request #3003](https://github.com/gazebosim/gz-sim/pull/3003)

### Optional braking in force mode (9.3.0)

The `JointController` system can disable active braking in force mode, allowing the joint to coast. [Pull request #2971](https://github.com/gazebosim/gz-sim/pull/2971)

### Nested joints in JointController (10.0.0)

A `JointController` can target a joint inside a nested model. [Pull request #2979](https://github.com/gazebosim/gz-sim/pull/2979)

### Runtime joint position PID tuning (9.3.0)

The `JointPositionController` system supports changing its PID parameters while the simulation is running. [Pull request #2944](https://github.com/gazebosim/gz-sim/pull/2944)

### Joint State Publisher update rate (10.5.0)

The `JointStatePublisher` system exposes an update-rate parameter for controlling how often it publishes joint states. [Pull request #3498](https://github.com/gazebosim/gz-sim/pull/3498)

## Sensors and pose publication

### Link sensor accessors (9.1.0)

The C++ `gz::sim::Link` API in `Link.hh` provides accessors for the sensors attached to a link. [Pull request #2693](https://github.com/gazebosim/gz-sim/pull/2693)

### Logical camera nested-model detection (9.2.0)

The `LogicalCamera` plugin detects models nested inside other models. [Pull request #2788](https://github.com/gazebosim/gz-sim/pull/2788)

### IMU response to gravity changes (10.1.0)

IMU measurements reflect changes to world gravity made during a simulation. [Pull request #3254](https://github.com/gazebosim/gz-sim/pull/3254)

### PosePublisher skips empty updates (10.1.0)

`PosePublisher` suppresses messages when it has no poses to publish. Subscribers should expect no message for an empty update. [Pull request #3262](https://github.com/gazebosim/gz-sim/pull/3262)

## Maps and entity semantics

### Occupancy-grid export and scan topics

(10.0.0) Use the occupancy-grid system to export a map of occupied space from a simulated world. [Pull request #2958](https://github.com/gazebosim/gz-sim/pull/2958)

(jetty-highlights) In a world configured with the occupancy-grid system, subscribe to `/scan_image` for the map image and publish a Boolean to `/start_exploration` to start the scan. [Pull request #2958](https://github.com/gazebosim/gz-sim/pull/2958)

```sh
gz topic -t /start_exploration -m gz.msgs.Boolean -p 'data: true'
```

### Entity categories and tags (10.0.0)

Use the `EntitySemantics` system to assign categories and tags to simulation entities. [Pull request #3005](https://github.com/gazebosim/gz-sim/pull/3005)

## Battery and particle emitter controls

### Battery current sign (9.1.0)

The battery plugin exposes a parameter for adjusting the sign of its current to match the simulation's sign convention. [Pull request #2696](https://github.com/gazebosim/gz-sim/pull/2696)

### Particle emitter control topic (10.1.0)

Set `<topic>` on a link’s `<particle_emitter>` to specify the topic used to control the emitter. [Pull request #3259](https://github.com/gazebosim/gz-sim/pull/3259)

```xml
<particle_emitter name="smoke" type="point">
  <topic>/smoke/emitter</topic>
</particle_emitter>
```
