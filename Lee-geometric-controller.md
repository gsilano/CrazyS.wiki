This page describes the Lee geometric controller available in CrazyS since releases 4.1.0, 5.1.0, 6.1.0 and 7.1.0. The controller implements the tracking law on SE(3) by [T. Lee, M. Leok and N. H. McClamroch](https://doi.org/10.1109/CDC.2010.5717652) and was developed and tuned for the Crazyflie by Stefano Grossi in his MSc thesis (University of Modena and Reggio Emilia, 2021, supervisor Lorenzo Sabattini, co-supervisors Beatrice Capelli and Federico Pratissoli).

## Running the examples

```console
$ roslaunch rotors_gazebo crazyflie2_lee_geometric_controller.launch
$ roslaunch rotors_gazebo crazyflie2_lee_geometric_controller.launch trajectory:=semicircle_polynomial
$ roslaunch rotors_gazebo crazyflie2_swarm_lee_geometric_controller.launch
```

Launch file arguments:

| Argument | Default | Meaning |
|---|---|---|
| `trajectory` | `hovering` | name of a file in `rotors_gazebo/resource/trajectories` |
| `forster_parameters` | `true` | use the propeller coefficients identified by J. Forster (ETH Zurich, 2015) |
| `gui` | `true` | start the Gazebo client |

Available trajectories, all taken from the thesis:

| Name | Description |
|---|---|
| `hovering` | take off to 1 m in 2 s |
| `linear` | take off, then move to (1, 1, 1) m in 3 s |
| `linear_polynomial` | same path, cubic timing law (zero velocity at the ends) |
| `semicircle` | take off, go to (1, 0, 1) m, then half a circle of radius 1 m in 5 s |
| `semicircle_polynomial` | same path, cubic timing law |
| `swarm_crazyflie2_<i>` | the three trajectories of the swarm example |

## Nodes and topics

`lee_geometric_controller_node` (package `rotors_control`)

* subscribes to `drone_state` (`mav_msgs/DroneState`), the reference: position and orientation (only the yaw is used);
* subscribes to `odometry` (`nav_msgs/Odometry`), the drone state;
* publishes `command/motor_speed` (`mav_msgs/Actuators`), the four propeller speeds, at 100 Hz.

`piecewise_trajectory_generator` (package `rotors_gazebo`)

* publishes the reference on `drone_state` at 100 Hz;
* reads the trajectory from the parameter server (see below);
* unpauses Gazebo and starts from the drone position read from `odometry`.

## Writing a new trajectory

A trajectory is a YAML file with a list of segments. Each segment starts where the previous one ended.

```yaml
sampling_time: 0.01     # publishing period [s]
start_time: 3.0         # simulation time at which the trajectory starts [s]
yaw: 0.0                # desired yaw [rad]
segments:
  - {type: line, goal: [0.0, 0.0, 1.0], duration: 2.0, profile: linear}
  - {type: hold, duration: 4.0}
  - {type: line, goal: [1.0, 0.0, 1.0], duration: 2.0, profile: cubic}
  - {type: arc, center: [0.0, 0.0], angle: 3.14159265, duration: 5.0, profile: cubic}
```

* `line`: straight line to `goal` [m];
* `arc`: horizontal arc around `center` [m] at constant altitude, `angle` [rad] positive counter-clockwise;
* `hold`: stay still for `duration` seconds;
* `profile: linear` means constant speed (velocity steps at the ends), `profile: cubic` means a third order polynomial with zero velocity at both ends.

Save the file in `rotors_gazebo/resource/trajectories` and pass its name to the `trajectory` argument.

## Parameters

`rotors_gazebo/resource/crazyflie2_lee_geometric_controller.yaml` holds the sampling time, mass, inertia, arm length, the time constants of the dirty derivatives and the four gains. The motor coefficients are loaded from `crazyflie2_forster_motor_parameters.yaml` or `crazyflie2_motor_parameters.yaml`, according to `forster_parameters`. They must match the simulated model.

| Gain | Value | Origin |
|---|---|---|
| `kx` | 0.108 | 4.0 * mass |
| `kv` | 0.0972 | 3.6 * mass |
| `kR` | 0.005873 | 8.81 / 1500 |
| `kOmega` | 0.001693 | 2.54 / 1500 |

The values of the paper were scaled by the mass (position and velocity gains) and by the ratio between the inertia of the X-4 Flyer and of the Crazyflie (attitude gains), then tuned in simulation.

## Implementation notes

* The paper uses a z-down inertial frame. The code is written directly in the ROS/Gazebo frames (world ENU, body FLU), so odometry and reference are used as they are.
* Velocity, acceleration, jerk and snap of the reference, and the derivatives of the drone velocity, are computed with dirty derivatives `s / (tau s + 1)` discretized with Tustin (`tau` = 0.05 s for the first derivatives, 0.10 s for the higher ones). Each filter uses the time between its samples, read from the message time stamps. The control law runs every Ts = 10 ms of simulation time: the node counts the time stamps of the odometry (1 kHz) and computes a new command every tenth message. A ROS timer would be simpler, but when the computer is loaded it drifts with respect to the simulation time, and the fourth order derivatives of the reference amplify that error.
* The allocation matrix comes from the rotor layout of `crazyflie2.xacro`. When a motor saturates, all four speeds are shifted by the same amount so that the moments are preserved.
* The controller has no integral action. With the default CrazyS propeller model (`forster_parameters:=false`) the rotor drag coefficient is about 75 times larger than Forster's, and the drone lags behind the reference. Use the Forster coefficients, as in the thesis.

## Results in Gazebo

With the Forster coefficients (ROS Noetic, Gazebo 11):

| Trajectory | Max position error | Final error |
|---|---|---|
| hovering | 7 cm (altitude overshoot) | 1 mm |
| linear, linear_polynomial | 10 cm | 1 mm |
| semicircle, semicircle_polynomial | 11 cm | 1 mm |
| swarm (three drones) | 9 cm | 1 mm |

## History

The first integration attempt ([#86](https://github.com/gsilano/CrazyS/pull/86)) did not fly. The comment that closes the pull request lists the reasons: wrong sign of gravity after removing the axis flip of the original node, dirty derivatives never updated, wrong indices in the velocity rotation, a wrong derivative of the desired body axes, the heading taken from the raw quaternion, a yaw row of the mixer without the thrust coefficient, and the control law running at the odometry rate.

Stefano Grossi's original code (including a MATLAB version of the controller used with Gazebo in the loop) is available at [sgrossi/estensione_crazys](https://github.com/sgrossi/estensione_crazys); see also [[Interfacing CrazyS through MATLAB]].
