# Note: the page is being updated. Further information will be inserted day by day

# CrazyS and Matlab

This wiki section explains how to to use the MathWorks Robotics System Toolbox (RST) to build-up a Software-in-the-loop (SITL) architecture in which control loops (defined in earlier designing phase), implemented through Simulink schemes, running interfaced with Gazebo in charge of simulating the detailed aircraft physical model. 

## Motivations

The SITL infrastructure allows in a few steps to compare the simulation results (that come from the interaction between Simulink and Gazebo) with the outcomes of the implemented model in Matlab/Simulink (both the model and the control are carried out only in Matlab). In this way, implementation details like controller discretization, concurrency, timing issues (the sensors' frequency response may be different from the design phase due to the scenario more close to reality), can be isolated by looking at the Matlab/Simulink results and, furthermore, their effects can be investigated by considering the Gazebo simulations.

Therefore, the RST allows in an easy way to test and verify the behavior of the flight control system, by comparing and evaluating different control strategies, making possible to come back to the design phase before implementing the corresponding ROS code. Such procedure saves time in the development of the possible non-working code.

The entire process has been tested with the 2017b release of Matlab, but it is compatible with any Matlab release successive to 2015a. The code (available here) is specific for CrazyS, but it can be easily and quickly customized to work with any aircraft in the simulation framework.

## Robotics System Toolbox

As described [here](https://it.mathworks.com/products/robotics.html), the MathWorks Robotics System Toolbox™ provides algorithms and hardware connectivity for developing autonomous robotics applications for aerial and ground vehicles, manipulators, and humanoid robots.

The system toolbox provides an interface between MATLAB® and Simulink® and the Robot Operating System (ROS) that enables you to test and verify applications on ROS-enabled robots and robot simulators such as Gazebo. It includes examples showing how to work with virtual robots in Gazebo and with actual ROS-enabled robots.

Robotics System Toolbox supports C++ code generation, enabling you to generate a ROS node from a Simulink model and automatically deploy it to a ROS network. Support for Simulink external mode lets you view signals and change parameters while your deployed model is running.

Although RST is available from the 2015a release of Matlab, it does not support all types of ROS messages, such as ```mav msgs/Actuators``` (employed in RotorS, and, thus, in CrazyS, to send the propellers angular velocities to the Gazebo physics engine). The issue can be partially overcome by installing a suitable add-ons ```roboticsAddons```, hosted on the
MathWorks add-ons explore [72], and by creating the custom messages starting from the properly ROS package [73].

## Sending Commands through Matlab

## Example Controller

[Here](https://github.com/gsilano/CrazyS/wiki/files/RoboticsSystemToolboxExampleFile.rar) is an example of a file showing how to use the toolbox to control the speed of the aircraft's propellers.
