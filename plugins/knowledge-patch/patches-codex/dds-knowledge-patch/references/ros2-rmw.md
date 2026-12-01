# ROS 2 RMW Behavior

Source batch: `dds-ros2-rmw`.

## Discovery-dependent QoS and implementation defaults

Where supported, `BEST_AVAILABLE` selects QoS policy values based on discovered
endpoints. `SYSTEM_DEFAULT` delegates policy values to the active RMW, so set
explicit values when behavior needs to stay consistent across implementations.

## Optional RMW capabilities

Check RMW support for unique network flow requirements and content filtering,
and handle unsupported results. When switching implementations, verify support
for loaned messages and shared-memory delivery on the new backend.
