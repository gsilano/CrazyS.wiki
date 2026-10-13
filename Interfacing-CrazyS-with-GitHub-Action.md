CrazyS uses [GitHub Actions](https://docs.github.com/en/actions) to check that each release branch still builds. Every branch has its own workflow, so when a build turns red you know which version broke and with which commit.

## The workflows

| Branch | Workflow file (on that branch) | Container | ROS | Gazebo | mav_comm branch |
|---|---|---|---|---|---|
| `master` | `build-kinetic-gazebo7.yml` | `ubuntu:16.04` | Kinetic | 7 | `crazys` |
| `dev/gazebo9` | `build-kinetic-gazebo9.yml` | `ubuntu:16.04` | Kinetic | 9 | `med18_gazebo9` |
| `dev/ros-melodic` | `build-melodic.yml` | `ubuntu:18.04` | Melodic | 9 | `med18_gazebo9` |
| `dev/ros-noetic` | `build-noetic.yml` | `ubuntu:20.04` | Noetic | 11 | `med18_gazebo9` |
| `dev/ros2-jazzy` | `build-jazzy.yml` | `ros:jazzy-ros-base` | ROS 2 Jazzy | Harmonic | not needed |

Each workflow runs:

* on every push to its branch;
* on every pull request that targets its branch, so a contribution is built before it is merged;
* by hand, from the Actions tab ("Run workflow").

The ROS 1 workflows install ROS and the dependencies with apt, fetch the branch and `gsilano/mav_comm`, and run `catkin build`. The ROS 2 workflow runs `colcon build` and then `colcon test`, which also runs the unit tests of the controllers.

The READMEs of `master` and `dev/ros2-jazzy` show a badge for each branch.

## Weekly check

A branch that nobody touches can still break: an apt package changes, a snapshot disappears, a Docker image is updated. For this reason there is also `weekly.yml`, which runs every Monday at 03:00 UTC and calls the five workflows above, each one on its own branch. It can be started by hand from the Actions tab as well.

GitHub runs scheduled workflows only on the default branch of the repository, so `weekly.yml` is kept on both `master` and `dev/ros2-jazzy`: the check keeps running whichever of the two is the default. It does not duplicate the build steps: it calls each branch's workflow through `workflow_call` and passes the branch to build in the `ref` input.

## Why containers

GitHub has retired the `ubuntu-16.04`, `ubuntu-18.04` and `ubuntu-20.04` runners. Running the build in a container on `ubuntu-latest` keeps the original Ubuntu versions available.

Kinetic and Melodic are end-of-life and their packages have been removed from `packages.ros.org`. The workflows install them from the final snapshot on `snapshots.ros.org`. The Gazebo 9 packages for Kinetic come from `packages.osrfoundation.org`.

`actions/checkout` needs Node 20, which does not run in the Ubuntu 16.04 and 18.04 containers, so the workflows fetch the code with plain `git`.

## Changing a workflow

* Edit the workflow on the branch it builds. A change on `dev/ros-noetic` only affects the Noetic build.
* If a new release branch is added, give it its own workflow (copy the closest one), add a job to `weekly.yml` (on both `master` and `dev/ros2-jazzy`) and a badge to the READMEs of both branches.
* The containers only compile the code (and, for ROS 2, run the unit tests). They do not run the simulation.

The older TravisCI setup is described in [[Interfacing CrazyS with TravisCI]] and is kept only for reference.
