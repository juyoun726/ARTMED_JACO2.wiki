## Table of Contents 
- [Description](#description)
- [Prerequisites](#prerequisites)
- [Preparation](#preparation)
- [Test](#test)
  - [Pioneer LX with two JACO2 arms](#pioneer-lx-with-two-jaco2-arms)
***

## Description
ROS packages to integrate a robot torso on Pioneer LX mobile platform with two JACO2 arms

<img src="https://github.com/juyoun726/ARTMED_JACO2/blob/master/wiki_images/pioneer-lx-jaco2.jpeg" width="160">

## Prerequisites
- Ubuntu 16.04
- ROS Kinetic
- Kinova ROS 
  - ROS packages for Jaco2 and Mico robotic arms [[link](https://github.com/Kinovarobotics/kinova-ros)]

  ```
  cd catkin_ws/src
  git clone https://github.com/Kinovarobotics/kinova-ros.git
  ```
  <img src="https://github.com/juyoun726/ARTMED_JACO2/blob/master/wiki_images/jaco2.jpeg" width="160">
  
- AMR Robots 
  - ROS configuration for AMR robots including Pioneer LX mobile platform [[link](https://github.com/MobileRobots/amr-ros-config)][[ROS wiki](http://wiki.ros.org/Robots/AMR_Pioneer_Compatible)]

  ```
  cd catkin/src
  git clone https://github.com/MobileRobots/amr-ros-config.git
  ```
  <img src="https://github.com/juyoun726/ARTMED_JACO2/blob/master/wiki_images/amr-pioneerlx-200h.jpg" width="160">
  
- FLIR PTU ROS driver [[link](https://github.com/ros-drivers/flir_ptu)]
  ```
  cd catkin_ws/src
  git clone https://github.com/ros-drivers/flir_ptu.git
  ```

- Dependencies
  ```
  sudo apt-get install ros-kinetic-serial
  sudo apt-get install ros-kinetic-joint-state-publisher-gui
  ```

## Preparation

```
cd catkin_ws/src
git clone https://github.com/juyoun726/art-med_robots_ros.git
cd ..
catkin_make
```

## Test

### Pioneer LX with two JACO2 arms

- Move joints using a joint states controller gui in RViz
  ```
  cd catkin_ws/src/art-med_robots_ros/launch
  roslaunch pioneer-lx-jaco2-joint-state-gui.launch
  ```
  <img src="https://github.com/juyoun726/ARTMED_JACO2/blob/master/wiki_images/pioneer-lx-jaco2-joint-states-gui.png" width="640">
