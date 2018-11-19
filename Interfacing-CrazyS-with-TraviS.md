In this wiki section is illustrated the employed solution to link the continuous integration (CI) open-source platform [TravisCI](https://travis-ci.org/) with the CrazyS repository. Moreover, it is described the corresponding advantages that a CI system may give when developing a ROS component like CrazyS.

In the Listing below is reported the script used to configure the CrazyS repository with TravisCI. The code is based on an existing [open-source project](https://github.com/felixduvallet/ros-travis-integration) and has been customized to make it compatible with the Kinetic Kame distro of ROS. 

 ```
matrix:
  include:
    - os: linux
      dist: trusty
      sudo: required
      env: ROS_DISTRO=indigo
    - os: linux
      dist: xenial
      sudo: required
      env: ROS_DISTRO=kinetic
language:
  - generic
cache:
  - apt
env:
  global:
     - ROS_CI_DESKTOP="‘lsb_release -cs‘"
     - CI_SOURCE_PATH=$(pwd)
     - ROSINSTALL_FILE=$CI_SOURCE_PATH/dependencies.
   rosinstall
     - CATKIN_OPTIONS=$CI_SOURCE_PATH/catkin.options
     - ROS_PARALLEL_JOBS=’-j8 -l6’
     - PYTHONPATH=$PYTHONPATH:/usr/lib/python2.7/distpackages:/usr/local/lib/python2.7/dist-packages
   before_install:
     - sudo sh -c ’echo "deb http://packages.ros.org/ros/ubuntu $ROS_CI_DESKTOP main" > /etc/apt/sources.list.d/ros-latest.list’
     - wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
     - if [[ "$ROS_DISTRO" == "kinetic" ]]; then sudo rm /var/lib/dpkg/lock; fi
     - if [[ "$ROS_DISTRO" == "kinetic" ]]; then sudo dpkg --configure -a; fi
     - sudo apt-get update
     - sudo apt-get install ros-$ROS_DISTRO-desktop-full ros-$ROS_DISTRO-joy ros-$ROS_DISTRO-octomap-ros python
     - wstool python-catkin-tools
     - sudo apt-get install protobuf-compiler libgoogleglog-dev
     - sudo rosdep init
     - rosdep update
     - source /opt/ros/$ROS_DISTRO/setup.bash
   install:
     - mkdir -p ~/catkin_ws/src
     - cd ~/catkin_ws/src
     - catkin_init_workspace
     - catkin init
     - git clone https://github.com/gsilano/CrazyS.git
     - git clone https://github.com/gsilano/mav_comm.git
     - rosdep update
     - cd ~/catkin_ws
     - rosdep install --from-paths src -i
     - catkin build
     - echo "source ~/catkin_ws/devel/setup.bash" >> ~/.
    bashrc
     - source ~/.bashrc
 ```