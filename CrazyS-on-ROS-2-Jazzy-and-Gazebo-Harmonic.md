The `dev/ros2-jazzy` branch is the port of CrazyS to ROS 2 Jazzy and Gazebo Sim (Harmonic) on Ubuntu 24.04. Packages use the `8.x.x` versions. This page is a short guide; the branch [README](https://github.com/gsilano/CrazyS/tree/dev/ros2-jazzy#readme) has the full list of examples and topics.

## Install

```console
$ sudo apt install ros-jazzy-ros-gz ros-jazzy-actuator-msgs ros-jazzy-xacro ros-jazzy-joy \
    python3-colcon-common-extensions python3-rosdep
$ mkdir -p ~/crazys_ws/src && cd ~/crazys_ws/src
$ git clone -b dev/ros2-jazzy https://github.com/gsilano/CrazyS.git
$ cd ~/crazys_ws
$ rosdep install --from-paths src --ignore-src -y
$ colcon build
$ source install/setup.bash
```

`mav_comm` is not needed anymore: `DroneState` and `RollPitchYawrateThrustCrazyflie` are now in `rotors_comm`.

## First flight

```console
$ ros2 launch rotors_gazebo crazyflie2_lee_geometric_controller.launch.py trajectory:=semicircle
```

Add `gui:=false` to run Gazebo without the window. The other launch files (hovering, Internal Model Controller, swarms, joystick, drone without controller) are listed in the README.

## What changed from ROS 1

The Gazebo classic plugins of RotorS are gone. Gazebo Sim already has the RotorS motor model (`MulticopterMotorModel`), together with the odometry, IMU and joint state systems, and `ros_gz_bridge` moves the data to ROS 2. With the same motor speeds the drone behaves as in the ROS 1 simulator.

| ROS 1 | ROS 2 |
|---|---|
| `roslaunch rotors_gazebo <name>.launch` | `ros2 launch rotors_gazebo <name>.launch.py` |
| `mav_msgs/Actuators` on `command/motor_speed` | `actuator_msgs/Actuators` (speeds in the `velocity` field) |
| `mav_msgs/DroneState` | `rotors_comm/DroneState` |
| gains in `rotors_gazebo/resource` | gains in `rotors_gazebo/config`, as ROS 2 parameter files |
| `rotors_description/urdf/*.gazebo` | `rotors_description/urdf/crazyflie2.urdf.xacro` |
| CSV logs written by the controllers | `ros2 bag record` |

Only the Crazyflie has been ported. The other RotorS vehicles, the fixed-wing models, the VI sensor, the octomap example, `rotors_evaluation`, `rqt_rotors` and the Mellinger controller (a draft that never worked in ROS 1) are not on this branch.

## Known limits

The firmware position controller (`crazyflie2_hovering_example`) behaves as in ROS 1. It holds the hover well, also in long flights: after take-off the altitude overshoots by 10-15 cm and settles within about 40 s. It does not track lateral waypoints well, though: its attitude loop is too slow, so the drone overshoots the target and its yaw drifts. For trajectories use the Lee controller or the Internal Model Controller.

The port was checked in simulation only, against the ROS 1 version. If you fly it on a real Crazyflie or find a difference with ROS 1, please open an [issue](https://github.com/gsilano/CrazyS/issues).
