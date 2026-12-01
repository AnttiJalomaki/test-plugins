# Rosbag2 and Actions

## Action introspection

In Kilted (`kilted-kaiju`), use `ros2 action echo /fibonacci` to inspect the
`/fibonacci` action. Rosbag2 can record and replay action data using the generic
action-client support added to `rclcpp`.

## Multiple-bag playback

In Kilted (`kilted-kaiju`), repeat `-i` or `--input` to play several bags together:

```sh
ros2 bag play -i bag1 -i bag2
```

## Playback by publication timestamp

In Kilted (`kilted-kaiju`), use publication order with:

```sh
ros2 bag play bag1 --message-order sent
```

The default `received` orders playback by reception timestamp.

## Snapshot output files

In Kilted (`kilted-kaiju`), each snapshot trigger writes a new bag file.
Code that collects snapshots should expect a separate file for each trigger.

## Sorting bag contents

In Kilted (`kilted-kaiju`), `ros2 bag info --sort` can sort topics, services,
and actions by name, type, or recorded message count.

## Per-topic bag size

In Kilted (`kilted-kaiju`), combine the size contribution option with verbose
output to see how much each topic contributes to the bag size:

```sh
ros2 bag info -v --size-contribution bag1
```

## Rosbag2 log level

In Kilted (`kilted-kaiju`), `ros2 bag play` and `ros2 bag record` accept
`--log-level`, for example:

```sh
ros2 bag play bag1 --log-level debug
```
