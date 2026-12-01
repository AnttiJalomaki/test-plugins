# Clients, Interfaces, and Launch

Unless attributed to Lyrical, the items below come from `kilted-kaiju`.

## Subordinate-node behavior

Generic clients created from an `rclcpp` subordinate node now use its
sub-namespace. Parameter access through that node uses the parent node's
`rclcpp::node_interfaces::NodeParametersInterface`.

## Generic annotations in rclpy

Annotate service clients with request and response types, action clients with
goal, result, and feedback types, and futures with their result type.

```python
client: Client[GetParameters.Request, GetParameters.Response] = node.create_client(
    GetParameters, '/get_parameters'
)
action: ActionClient[Fibonacci.Goal, Fibonacci.Result, Fibonacci.Feedback] = ActionClient(
    node, Fibonacci, 'fibonacci'
)
future: Future[bool] = Future()
```

## Experimental Python EventsExecutor

`rclpy` offers an experimental `EventsExecutor` based on the event-driven C++ executor.

## Callback Group Events Executor

Lyrical adds `rclcpp::executors::EventsCBGExecutor`, an event-driven C++ executor
with support for multiple threads and multiple ROS time sources
(`2026-12-ros-2-documentation`). Add your node to the executor before spinning it.

```cpp
#include <rclcpp/rclcpp.hpp>

int main(int argc, char ** argv)
{
  rclcpp::init(argc, argv);
  auto node = std::make_shared<rclcpp::Node>("example");
  rclcpp::executors::EventsCBGExecutor executor;
  executor.add_node(node);
  executor.spin();
  rclcpp::shutdown();
}
```

For composable nodes, select the executor with `--executor-type events-cbg`
on `component_container`.

```sh
ros2 run rclcpp_components component_container --executor-type events-cbg
```

Pass the same option through `args` in an XML launch file.

```xml
<launch>
  <node_container pkg="rclcpp_components" exec="component_container"
                  name="my_node_container" namespace="" args="--executor-type events-cbg" />
</launch>
```

## Range validation for numeric array parameters

In Lyrical, `rclcpp` applies parameter descriptor range constraints to each
element of integer and double array parameters (`2026-12-ros-2-documentation`).
The following declaration accepts only even integers from 2 through 10 in
`my_integer_array`.

```cpp
rcl_interfaces::msg::ParameterDescriptor descriptor;
descriptor.integer_range.resize(1);
auto & range = descriptor.integer_range.at(0);
range.from_value = 2;
range.to_value = 10;
range.step = 2;
node->declare_parameter("my_integer_array", std::vector<int64_t>{2, 4, 6, 8, 10}, descriptor);
```

## Navigation goal arrays

Use `nav_msgs/msg/Goals` to represent an array of navigation goals in a single message.

## Rust interface generation

`rosidl_rust` is included in the default interface code generators.

## NV12 image encoding

The common image encodings include NV12, allowing images from
hardware-accelerated decoders to carry that encoding directly.

## Compound launch path components

In `PathJoinSubstitution`, nest a list to concatenate strings and substitutions
into one path component. With `model` set to `my_model`, this resolves to
`robot_description/urdf/my_model.xacro`.

```python
PathJoinSubstitution([
    'robot_description', 'urdf', [LaunchConfiguration('model'), '.xacro'],
])
```
