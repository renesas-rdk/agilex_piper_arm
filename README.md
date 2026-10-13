# agilex_piper_arm

ROS 2 Jazzy packages for the AgileX Piper 6-DOF arm and gripper, controlled over CAN through ros2_control.

## Packages

| Package | Description |
|---|---|
| [agilex_piper_controller](agilex_piper_controller/README.md) | C++ CAN driver for the Piper protocol, ported from piper_sdk |
| [agilex_piper_ros2_control](agilex_piper_ros2_control/README.md) | ros2_control hardware interface and GPIO interfaces (enable, motion mode, Cartesian pose, status) |
| [agilex_piper_arm_description](agilex_piper_arm_description/README.md) | URDF, meshes, and RViz and Foxglove display launch files |
| [agilex_piper_arm_bringup](agilex_piper_arm_bringup/README.md) | Launch files, controller configurations, and test scripts |
| [agilex_piper_utils](agilex_piper_utils/README.md) | Gripper action adapter and pose conversion nodes |

## Supported firmware

Tested with arm firmware S-V1.9-1.

## Build

```bash
colcon build --packages-up-to agilex_piper_arm_bringup
```

## Launch

The hardware interface brings the CAN interface up with `sudo ip link`. Run `sudo -v` before launching.

```bash
# Joint position control
ros2 launch agilex_piper_arm_bringup agilex_piper_joint_position_control.launch.py

# Joint trajectory control
ros2 launch agilex_piper_arm_bringup agilex_piper_joint_trajectory_control.launch.py

# Native Cartesian control (arm firmware MOVE P)
ros2 launch agilex_piper_arm_bringup agilex_piper_native_cartesian_control.launch.py
```

Common launch arguments are `can_interface` (default `can2`), `end_effector` (default `gripper`), `speed` (default `50`), and `use_mock_hardware` (joint launches only). See [agilex_piper_arm_bringup](agilex_piper_arm_bringup/README.md) for all launch modes and arguments.

## Safety

- Support the arm before you stop a launch or disable the motors. The arm drops when the motors are disabled.

## License

Apache-2.0
