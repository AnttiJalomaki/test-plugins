# Interfaces and Launch

## Dynamic typesupport drops float128

In Kilted (`kilted-kaiju`), `rosidl_dynamic_typesupport` removes `float128`
support. Update dynamic type descriptions that use it.

## Navigation goal arrays

In Kilted (`kilted-kaiju`), use `nav_msgs/msg/Goals` to represent an array of
navigation goals in a single message.

## Rust interface generation

In Kilted (`kilted-kaiju`), `rosidl_rust` is included in the default interface
code generators.

## NV12 image encoding

In Kilted (`kilted-kaiju`), the common image encodings include NV12, allowing
images from hardware-accelerated decoders to carry that encoding directly.

## Compound launch path components

In Kilted (`kilted-kaiju`), nest a list in `PathJoinSubstitution` to concatenate
strings and substitutions into one path component. With `model` set to
`my_model`, this resolves to `robot_description/urdf/my_model.xacro`.

```python
PathJoinSubstitution([
    'robot_description', 'urdf', [LaunchConfiguration('model'), '.xacro'],
])
```
