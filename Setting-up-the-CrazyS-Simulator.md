The installation steps depend on the ROS version. Pick the branch from the table in [[Software Specifications]] and follow the matching instructions:

* **ROS 2 Jazzy, Ubuntu 24.04**: see [[CrazyS on ROS 2 Jazzy and Gazebo Harmonic]] or the [README of the `dev/ros2-jazzy` branch](https://github.com/gsilano/CrazyS/tree/dev/ros2-jazzy#readme).
* **ROS Noetic, Melodic or Kinetic**: see the installation sections of the [README on `master`](https://github.com/gsilano/CrazyS/tree/master#readme). They list the apt packages, the branch of CrazyS and the branch of `gsilano/mav_comm` to use for each Ubuntu version.
* **Arch Linux with ROS Melodic**: see [[CrazyS on Arch Linux with ROS Melodic and Gazebo 10]].

The ROS 1 steps are always the same:

1. install ROS (`desktop-full`) and the extra packages listed in the README;
2. create a catkin workspace and clone the right branches of CrazyS and `gsilano/mav_comm` into `src`;
3. build with `catkin build` (from `python-catkin-tools`, or `python3-catkin-tools` on Noetic);
4. source `devel/setup.bash`, for example from your `.bashrc`.

`mav_comm` must come from the `gsilano` fork, not from `ethz-asl`: CrazyS uses messages (such as `DroneState`) that exist only in the fork.

To check the installation, launch the hovering example:

```console
$ roslaunch rotors_gazebo crazyflie2_hovering_example.launch
```

The old instructions for Ubuntu 14.04 and ROS Indigo have been removed, as that setup is no longer supported.
