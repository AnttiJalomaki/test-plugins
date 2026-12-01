# Rosbag and Actions

These items come from `kilted-kaiju`.

## Action introspection and recording

Use `ros2 action echo /fibonacci` to inspect the `/fibonacci` action. Rosbag2
can record and replay action data using the generic action-client support
added to `rclcpp`.

## Multiple-bag playback

Repeat `-i` or `--input` to play several bags together:

```sh
ros2 bag play -i bag1 -i bag2
```

## Playback by publication timestamp

Use the following command to play messages in publication order:

```sh
ros2 bag play bag1 --message-order sent
```

The default `received` orders playback by reception timestamp.

## Snapshot output files

Each snapshot trigger writes a new bag file. Code that collects snapshots
should expect a separate file for each trigger.

## Sorting bag contents

`ros2 bag info --sort` can sort topics, services, and actions by name, type,
or recorded message count.

## Per-topic bag size

Combine the size contribution option with verbose output to see how much each
topic contributes to the bag size:

```sh
ros2 bag info -v --size-contribution bag1
```

## Rosbag2 log level

`ros2 bag play` and `ros2 bag record` accept `--log-level`, for example:

```sh
ros2 bag play bag1 --log-level debug
```
