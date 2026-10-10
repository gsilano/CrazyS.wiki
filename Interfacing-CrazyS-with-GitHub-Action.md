CrazyS uses [GitHub Actions](https://docs.github.com/en/actions) to check that every release branch still builds. The workflow is `.github/workflows/build.yml` on the `master` branch.

## What it does

A single workflow builds the four release branches, each one inside a Docker container with the right Ubuntu version:

| Job | Container | ROS | Gazebo | Branch | mav_comm branch |
|---|---|---|---|---|---|
| Kinetic + Gazebo 7 | `ubuntu:16.04` | Kinetic | 7 | `master` | `crazys` |
| Kinetic + Gazebo 9 | `ubuntu:16.04` | Kinetic | 9 | `dev/gazebo9` | `med18_gazebo9` |
| Melodic + Gazebo 9 | `ubuntu:18.04` | Melodic | 9 | `dev/ros-melodic` | `med18_gazebo9` |
| Noetic + Gazebo 11 | `ubuntu:20.04` | Noetic | 11 | `dev/ros-noetic` | `med18_gazebo9` |

Every job installs ROS and the dependencies with apt, clones the branch and `gsilano/mav_comm`, and runs `catkin build`.

The workflow runs on every push to `master`, every Monday (to notice when a dependency breaks the build) and by hand from the Actions tab ("Run workflow").

## Why containers

GitHub has retired the `ubuntu-16.04`, `ubuntu-18.04` and `ubuntu-20.04` runners, so the old workflows (one per distro, running directly on the runner) stopped working. Running the build in a container on `ubuntu-latest` keeps the original Ubuntu versions available.

Kinetic and Melodic are end-of-life and their packages have been removed from `packages.ros.org`. The workflow installs them from the final snapshot on `snapshots.ros.org`. The Gazebo 9 packages for Kinetic come from `packages.osrfoundation.org`.

## Notes

* The workflow file exists only on `master`. Pushes to the `dev/*` branches do not start a build: run the workflow by hand, or wait for the weekly run.
* The containers do not run the simulation, they only compile the code.
* The older TravisCI setup is described in [[Interfacing CrazyS with TravisCI]] and is kept only for reference.
