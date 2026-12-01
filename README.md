# Robotic Arm 1.0

ROS 2 packages for the robotic arm description, MoveIt configuration, bringup, and C++ MoveIt examples.

## Packages

- `robotic_arm_description` contains the URDF/Xacro model and RViz display configuration.
- `robotic_arm_moveit_config` contains the SRDF, planning configuration, and MoveIt launch files.
- `robotic_arm_bringup` contains the controller configuration and combined launch file.
- `robotic_arm_commander_cpp` contains a C++ MoveIt executable and commander source example.

## Build

From a ROS 2 workspace root, with the required ROS 2 and MoveIt packages installed:

```bash
rosdep install --from-paths src/robotic_arm_1.0 --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

## Launch

```bash
ros2 launch robotic_arm_bringup robotic_arm.launch.xml
```
