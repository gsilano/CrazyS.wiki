# Gazebo
## Installation
Each CrazyS branch uses the Gazebo version that comes with its ROS distribution, so in most cases there is nothing to install by hand:

| ROS | Gazebo | How it is installed |
|---|---|---|
| Kinetic (`master`) | 7 | with `ros-kinetic-desktop-full` |
| Kinetic (`dev/gazebo9`) | 9 | from `packages.osrfoundation.org`, with `ros-kinetic-gazebo9-ros-pkgs` |
| Melodic | 9 | with `ros-melodic-desktop-full` |
| Noetic | 11 | with `ros-noetic-desktop-full` |
| ROS 2 Jazzy | Harmonic | with `ros-jazzy-ros-gz` |

To use a different Gazebo classic version with ROS 1, follow the official guides on installing [Gazebo classic](https://classic.gazebosim.org/tutorials?tut=install_ubuntu&cat=install) and its [ROS wrappers](https://classic.gazebosim.org/tutorials?tut=ros_wrapper_versions&cat=connect_ros). Gazebo 9 on Kinetic, used by `dev/gazebo9`, is installed this way.

The checks below apply to the ROS 1 branches. For ROS 2 see [[CrazyS on ROS 2 Jazzy and Gazebo Harmonic]].

## Check if installation succeeded

In the first terminal start the roscore:

    roscore

Second terminal launch both gazebo server and client with:

    rosrun gazebo_ros gazebo

You should see the graphical interface pop-up after a while.

In a third terminal you can check if gazebo is publishing any ROS related topics:

    rostopic list

You should see something like this:

    user@machine: rostopic list
    /clock
    /gazebo/link_states
    /gazebo/model_states
    /gazebo/parameter_descriptions
    /gazebo/parameter_updates
    /gazebo/set_link_state
    /gazebo/set_model_state
    /rosout
    /rosout_agg