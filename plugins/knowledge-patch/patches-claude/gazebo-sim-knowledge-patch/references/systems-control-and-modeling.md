# Systems, Control, and Modeling

## Velocity and joint control

### Velocity command lifetime

(gz-sim10-migration) Starting in Gazebo Sim 9, Physics deletes `*VelocityCmd` components after each time step. Reapply the command on every step that needs velocity control, including when the target velocity stays constant. [Gazebo Sim 8 to 9 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-8x-to-90)

### Optional braking in force mode

(9.3.0) The `JointController` system can disable active braking in force mode, allowing the joint to coast. [Pull request #2971](https://github.com/gazebosim/gz-sim/pull/2971)

### Nested joints in JointController

(10.0.0) A `JointController` can target a joint inside a nested model. [Pull request #2979](https://github.com/gazebosim/gz-sim/pull/2979)

### Runtime joint position PID tuning

(9.3.0) The `JointPositionController` system supports changing its PID parameters while the simulation is running. [Pull request #2944](https://github.com/gazebosim/gz-sim/pull/2944)

### Joint State Publisher update rate

(10.5.0) The `JointStatePublisher` system exposes an update-rate parameter for controlling how often it publishes joint states. [Pull request #3498](https://github.com/gazebosim/gz-sim/pull/3498)

## Vehicle and pose control

### Drive-to-pose system

(9.2.0) Use the `DriveToPoseController` system plugin to drive a model to a target pose. [Pull request #2679](https://github.com/gazebosim/gz-sim/pull/2679)

### Mecanum drive

(10.0.0) The `MecanumDrive` system controls mecanum-wheel vehicles and provides odometry and transform output. [Pull request #2297](https://github.com/gazebosim/gz-sim/pull/2297)

### Wheel slip maps and friction colors

(10.0.0) Use the `LookupWheelSlip` system to configure wheel slip from a slip map. The system resolves the map file through `common::findFile`. [Pull request #3003](https://github.com/gazebosim/gz-sim/pull/3003) · [Pull request #3087](https://github.com/gazebosim/gz-sim/pull/3087)

(jetty-highlights) `LookupWheelSlip` accepts an 8-bit RGB lookup image. Assign friction values to the colors used for different surface patches. [Pull request #3003](https://github.com/gazebosim/gz-sim/pull/3003)

### PosePublisher skips empty updates

(10.1.0) `PosePublisher` suppresses messages when it has no poses to publish. Subscribers should expect no message for an empty update. [Pull request #3262](https://github.com/gazebosim/gz-sim/pull/3262)

## Aerodynamics and battery modeling

### Advanced LiftDrag aerodynamic moments

(10.5.0) The Advanced LiftDrag system uses a corrected moment calculation. Models tuned against earlier results can produce different aerodynamic moments after upgrading. [Pull request #3817](https://github.com/gazebosim/gz-sim/pull/3817)

### Reversible airfoils

(9.3.0) The `LiftDrag` system can model reversible airfoils, which can operate with airflow from either direction along the chord. [Pull request #2970](https://github.com/gazebosim/gz-sim/pull/2970)

### LiftDrag with no entity specified

(9.2.0) Adding the `LiftDrag` plugin without specifying an entity no longer crashes the simulator. [Pull request #2913](https://github.com/gazebosim/gz-sim/pull/2913)

### Battery current sign

(9.1.0) The battery plugin exposes a parameter for adjusting the sign of its current to match the simulation's sign convention. [Pull request #2696](https://github.com/gazebosim/gz-sim/pull/2696)

## Mapping, entity semantics, and model export

### Occupancy-grid export and scan topics

(10.0.0) Use the occupancy-grid system to export a map of occupied space from a simulated world. [Pull request #2958](https://github.com/gazebosim/gz-sim/pull/2958)

(jetty-highlights) In a world configured with the occupancy-grid system, subscribe to `/scan_image` for the map image and publish a Boolean to `/start_exploration` to start the scan. [Pull request #2958](https://github.com/gazebosim/gz-sim/pull/2958)

```sh
gz topic -t /start_exploration -m gz.msgs.Boolean -p 'data: true'
```

### Entity categories and tags

(10.0.0) Use the `EntitySemantics` system to assign categories and tags to simulation entities. [Pull request #3005](https://github.com/gazebosim/gz-sim/pull/3005)

### Blender SDF exporter compatibility

(10.5.0) The `sdf_exporter.py` script supports newer Blender releases for exporting SDF. [Pull request #2678](https://github.com/gazebosim/gz-sim/pull/2678)
