# Physics, Sensors, and Environment

## Geometry queries and inertia

### Physics ray intersections

(9.1.0) The Physics system supports ray intersection queries against simulated geometry. [Pull request #2514](https://github.com/gazebosim/gz-sim/pull/2514)

### Collision-derived link bounds

(9.2.0) Gazebo Sim can return a link’s axis-aligned bounding box (AABB) computed from its collision geometry. [Pull request #2787](https://github.com/gazebosim/gz-sim/pull/2787)

### Mass-based automatic inertia

(jetty-highlights) Set `<mass>` inside `<inertial auto="true">` on a link with collision geometry. Gazebo uses the supplied mass to compute density and inertial properties. [Pull request #1513](https://github.com/gazebosim/sdformat/pull/1513)

```xml
<inertial auto="true">
  <mass>2.0</mass>
</inertial>
```

### Mesh inertia from SDF strings

(9.2.0) Loading a simulation from an SDF string now registers the mesh inertia calculator, enabling automatic inertia calculation for meshes loaded this way. [Pull request #2754](https://github.com/gazebosim/gz-sim/pull/2754)

### Mesh inertia optimization parameters

(9.2.0) The mesh inertia calculator accepts mesh optimization parameters for automatic inertia calculation. [Pull request #2770](https://github.com/gazebosim/gz-sim/pull/2770)

### Automatically computed inertia in debug logs

(9.1.0) Use the debug log to inspect the inertial values computed automatically for a model. [Pull request #2749](https://github.com/gazebosim/gz-sim/pull/2749)

## Physics configuration and commands

### Partial physics-parameter updates

(10.5.0) A physics update message changes only the parameters it contains. Omitted parameters retain their current values. [Pull request #3686](https://github.com/gazebosim/gz-sim/pull/3686)

### Fixed-constraint enforcement

(10.0.0) The Physics system has a parameter for enabling fixed-constraint enforcement. [Pull request #2984](https://github.com/gazebosim/gz-sim/pull/2984)

### Statically registered physics engines

(10.0.0) The Physics system can load physics-engine plugins from a static plugin registry. [Pull request #2991](https://github.com/gazebosim/gz-sim/pull/2991)

### Forces in the link inertial frame

(10.0.0) Use `Link::AddForceInInertialFrame` to apply a force expressed in the link’s inertial frame. [Pull request #2816](https://github.com/gazebosim/gz-sim/pull/2816)

### Collision-filter command components

(10.5.0) Custom systems can request collision-filter changes through `components::CollideBitmaskCmd` for the collide mask and `components::CategoryBitmaskCmd` for the category mask. [Pull request #3672](https://github.com/gazebosim/gz-sim/pull/3672)

### Per-link kinematic control

(2026-11-gazebo-sim-release-notes) Gazebo Sim adds a component that systems can use to turn kinematic behavior on or off for an individual link. [Pull request #4176](https://github.com/gazebosim/gz-sim/pull/4176)

### Quaternion sign flips and angular velocity

(10.5.0) Sign flips between equivalent quaternion orientations no longer produce spurious angular-velocity spikes. [Pull request #3834](https://github.com/gazebosim/gz-sim/pull/3834)

## Detachable joints

### Detachable-joint cleanup

(9.1.0) Removing a model also removes its detachable joints. [Pull request #2686](https://github.com/gazebosim/gz-sim/pull/2686)

### Fixed-constraint enforcement for detachable joints

(10.5.0) Use `components::DetachableJointEnforceFixedConstraint` to request fixed-constraint enforcement for a detachable joint. [Pull request #3644](https://github.com/gazebosim/gz-sim/pull/3644)

## Sensors and runtime gravity

### Link sensor accessors

(9.1.0) The C++ `gz::sim::Link` API in `Link.hh` provides accessors for the sensors attached to a link. [Pull request #2693](https://github.com/gazebosim/gz-sim/pull/2693)

### Logical camera nested-model detection

(9.2.0) The `LogicalCamera` plugin detects models nested inside other models. [Pull request #2788](https://github.com/gazebosim/gz-sim/pull/2788)

### ForceTorque readings in Update

(gz-sim10-migration) Starting in Gazebo Sim 9, `ForceTorque` writes directly to the entity component manager during `Update` when the sensor entity has a `WrenchMeasured` component. It uses `gz::sim::systems::kPostPhysicsSensorPriority`, so a default-priority `Update` callback can read the current step’s wrench after Physics and ForceTorque have run. [Gazebo Sim 8 to 9 migration](https://github.com/gazebosim/gz-sim/blob/gz-sim10_10.1.1/Migration.md#gazebo-sim-8x-to-90)

### Runtime gravity updates

(10.1.0) Use the gravity set command to change world gravity while a simulation is running. The GUI also supports gravity updates. [Pull request #3192](https://github.com/gazebosim/gz-sim/pull/3192) · [Pull request #3198](https://github.com/gazebosim/gz-sim/pull/3198)

### IMU response to gravity changes

(10.1.0) IMU measurements reflect changes to world gravity made during a simulation. [Pull request #3254](https://github.com/gazebosim/gz-sim/pull/3254)

### Rendering sensors without global illumination

(2026-11-gazebo-sim-release-notes) When the rendering engine lacks voxel cone tracing (VCT), the Sensors system continues running with global illumination disabled. [Pull request #4204](https://github.com/gazebosim/gz-sim/pull/4204)

## Wind, particles, and static environments

### Wind-aware airspeed

(9.3.0) The simulator uses the wind triangle to calculate airspeed as the magnitude of ground-relative velocity minus wind velocity. [Pull request #2844](https://github.com/gazebosim/gz-sim/pull/2844)

### Wind information topics

(9.2.0) Gazebo Sim publishes wind information to both Gazebo Transport and ROS topics. [Pull request #2767](https://github.com/gazebosim/gz-sim/pull/2767)

### Particle emitter control topic

(10.1.0) Set `<topic>` on a link’s `<particle_emitter>` to specify the topic used to control the emitter. [Pull request #3259](https://github.com/gazebosim/gz-sim/pull/3259)

```xml
<particle_emitter name="smoke" type="point">
  <topic>/smoke/emitter</topic>
</particle_emitter>
```

### Particle scatter ratio

(2026-11-gazebo-sim-release-notes) The rendering scene now applies the configured particle scatter ratio. [Pull request #4201](https://github.com/gazebosim/gz-sim/pull/4201)

### Static environment visualization

(10.1.0) Use `EnvironmentPreload` to visualize static environments. [Pull request #3138](https://github.com/gazebosim/gz-sim/pull/3138)
