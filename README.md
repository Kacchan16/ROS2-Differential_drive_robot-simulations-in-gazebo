# Differential Drive Robot Simulations in Gazebo (ROS2 Humble)

A ROS2 Humble workspace for simulating a differential drive robot in Gazebo (Ignition Fortress). The robot accepts velocity commands defined in a YAML file and executes them in a continuous loop.

## Repository Structure

```
ros2_ws/src/
├── drive_robot/                 # Custom Python package - velocity command publisher
│   ├── config/
│   │   └── commands.yaml        # Velocity commands (linear & angular)
│   ├── drive_robot/
│   │   ├── command_motion.py    # Cyclic command publisher node
│   │   └── command_move.py      # Simple command publisher node
│   └── launch/
│       └── robot_motion.launch.py
├── diff_drive_controller/       # Custom diff_drive_controller (patched for Humble)
│   ├── src/
│   │   └── diff_drive_controller.cpp
│   ├── include/
│   └── test/
├── gz_ros2_control/             # [Git Submodule] Gazebo-ROS2 control integration
│   ├── gz_ros2_control/         # Hardware plugin for Gazebo
│   ├── gz_ros2_control_demos/   # Demo launch files, URDFs, configs
│   └── ...
└── README.md
```

## Prerequisites

- **OS:** Ubuntu 22.04
- **ROS2:** Humble Hawksbill
- **Simulator:** Ignition Fortress (via `ros-humble-gz-ros2-control`)

## Installation

### 1. Install ROS2 Humble

Follow the official documentation:
https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html

Source the setup:

```bash
source /opt/ros/humble/setup.bash
```

### 2. Install Required System Packages

```bash
sudo apt install ros-humble-xacro \
    ros-humble-ros2-control \
    ros-humble-ros2-controllers \
    ros-humble-gz-ros2-control \
    ros-humble-gz-ros2-control-demos \
    ros-humble-ros-gz-bridge \
    ros-humble-ros-gz-sim \
    ros-humble-diff-drive-controller \
    ros-humble-robot-state-publisher \
    ros-humble-controller-manager
```

### 3. Clone the Repository

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone --recurse-submodules -b humble git@github.com:Kacchan16/ROS2-Differential_drive_robot-simulations-in-gazebo.git .
```

If you already cloned without `--recurse-submodules`, initialize the submodule:

```bash
cd ~/ros2_ws/src
git submodule update --init --recursive
```

### 4. Build the Workspace

```bash
cd ~/ros2_ws
colcon build --packages-select drive_robot gz_ros2_control_demos
source install/setup.bash
```

## Usage

Open **two terminals**. In each, source the workspace:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
```

### Terminal 1 - Launch the Gazebo simulation

```bash
ros2 launch gz_ros2_control_demos diff_drive_example.launch.py
```

This spawns the differential drive robot in Gazebo with the `diff_drive_base_controller` active.

### Terminal 2 - Send velocity commands

```bash
ros2 launch drive_robot robot_motion.launch.py
```

The robot will continuously cycle through the velocity commands defined in `config/commands.yaml` every 2 seconds. Press **Ctrl+C** to stop.

## Configuring Commands

Edit `drive_robot/config/commands.yaml` to define your own motion sequence:

```yaml
commands:
  - linear:
      x: 0.8
      y: 0.0
      z: 0.0
    angular:
      x: 0.0
      y: 0.0
      z: 0.0
  - linear:
      x: 0.5
      y: 0.0
      z: 0.0
    angular:
      x: 0.0
      y: 0.0
      z: 0.5
```

Each entry is a `geometry_msgs/Twist` message. The node publishes them in order, looping back to the first command after the last one.

After editing, rebuild the package:

```bash
colcon build --packages-select drive_robot
source install/setup.bash
```

## Packages

| Package | Type | Description |
|---|---|---|
| `drive_robot` | ament_python | Custom node that publishes cyclic velocity commands from a YAML file |
| `diff_drive_controller` | ament_cmake | Differential drive controller (patched from ros2_controllers for Humble compatibility) |
| `gz_ros2_control` | submodule | [ros-controls/gz_ros2_control](https://github.com/ros-controls/gz_ros2_control) - Gazebo hardware plugin for ros2_control |

## Troubleshooting

- **`node_` is private error when building `diff_drive_controller`:** This controller was ported from Galactic. All `node_->` calls have been updated to `get_node()->` for Humble compatibility.
- **`package 'ros_gz_bridge' not found`:** Install it with `sudo apt install ros-humble-ros-gz-bridge`.
- **Controller fails to activate ("Unable to obtain joint state handle"):** Make sure `ros-humble-gz-ros2-control` is installed from apt and there is no stale `install/gz_ros2_control/` directory in the workspace overriding it.
- **"Parameter file path is not a file" warning:** Rebuild `drive_robot` with `colcon build --packages-select drive_robot` to install the config files properly.
