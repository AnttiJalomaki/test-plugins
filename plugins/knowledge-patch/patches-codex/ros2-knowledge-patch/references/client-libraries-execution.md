# Client Libraries and Execution

## Generic annotations in rclpy

In Kilted (`kilted-kaiju`), annotate service clients with request and response
types, action clients with goal, result, and feedback types, and futures with
their result type.

```python
client: Client[GetParameters.Request, GetParameters.Response] = node.create_client(
    GetParameters, '/get_parameters'
)
action: ActionClient[Fibonacci.Goal, Fibonacci.Result, Fibonacci.Feedback] = ActionClient(
    node, Fibonacci, 'fibonacci'
)
future: Future[bool] = Future()
```

## Subordinate-node behavior

In Kilted (`kilted-kaiju`), generic clients created from an `rclcpp` subordinate
node now use its sub-namespace. Parameter access through that node uses the
parent node's `rclcpp::node_interfaces::NodeParametersInterface`.

## Experimental Python EventsExecutor

In Kilted (`kilted-kaiju`), `rclpy` offers an experimental `EventsExecutor`
based on the event-driven C++ executor.

## Callback Group Events Executor

Lyrical adds `rclcpp::executors::EventsCBGExecutor`, an event-driven C++
executor with support for multiple threads and multiple ROS time sources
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
