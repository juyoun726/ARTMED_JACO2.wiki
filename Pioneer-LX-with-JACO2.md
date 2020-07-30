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
  
- (option) FLIR PTU ROS driver [[link](https://github.com/ros-drivers/flir_ptu)]
  ```
  cd catkin_ws/src
  git clone https://github.com/ros-drivers/flir_ptu.git
  ```

- Dependencies
  ```
  sudo apt-get install ros-kinetic-serial
  sudo apt-get install ros-kinetic-joint-state-publisher-gui
  ```

- Install Gazebo 9 with ROS Kinetic
  ```
  sudo apt-get remove ros-kinetic-gazebo* gazebo*
  sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
  wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
  sudo apt-get update
  sudo apt-get install gazebo9 gazebo9-* ros-kinetic-gazebo9-*
  sudo apt dist-upgrade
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

- Move joints using a joint states controller GUI in RViz
  ```
  roslaunch art_med_robots_description robot_rviz.launch
  ```
  <img src="https://github.com/juyoun726/art-med_robots_ros/blob/master/images/robot_rviz.png" width="640">
  
- Launch the robot in Gazebo world
  ```
  roslaunch art_med_robots_gazebo robot_world.launch
  ```
  <img src="https://github.com/juyoun726/art-med_robots_ros/blob/master/images/robot_world.png" width="640">
  
- Launch ROS control for the robot in Gazebo world
  Launch Gazebo and ROS Control in order
  ```
  roslaunch art_med_robots_gazebo robot_world.launch
  roslaunch art_med_robots_control robot_control.launch
  ```
  Or launch with a combined ROS launch file
  ```
  roslaunch art_med_robots_gazebo robot_gazebo.launch
  ```
 
- Try moving one joint
  ```
  rostopic pub -1 /robot/left_joint_2_position_controller/command std_msgs/Float64 "data: 2.0"
  ```
  <img src="https://github.com/juyoun726/art-med_robots_ros/blob/master/images/robot_gazebo.png" width="640">
  

