## Table of Contents 
- [Description](#description)
- [Prerequisites](#prerequisites)
- [Preparation](#preparation)
- [Test](#test)
***

## Description
ROS packages to integrate a robot torso on Pioneer LX mobile platform with two JACO2 arms

<img src="https://github.com/juyoun726/ARTMED_JACO2/blob/master/wiki_images/pioneer-lx-jaco2.jpeg" width="160">

## Prerequisites
- Ubuntu 16.04
- ROS Kinetic

- MoveIt 
  - Combine Gazebo, ROS Control, and MoveIt for a powerful robotics development platform [[link](http://wiki.ros.org/moveit)][[setup](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/setup_assistant/setup_assistant_tutorial.html)]

  ```
  sudo apt-get install ros-kinetic-moveit*
  sudo apt-get install ros-kinetic-franka-description
  sudo apt-get install ros-kinetic-trac-ik
  ```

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

- Biotac driver [[Biotac driver](https://github.com/kth-ros-pkg/biotac_driver)][[ref](#biotac-driver)]
  ```
  cd catkin_ws/src/
  git clone -b indigo https://github.com/kth-ros-pkg/biotac_driver.git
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
  
- Controlling the FLIR PTU unit
  ```
  roslaunch art_med_robots_gazebo robot_sensors_gazebo.launch
  rostopic pub -1 /robot/ptu_pan_position_controller/command std_msgs/Float64 "data: 5.0"
  rostopic pub -1 /robot/ptu_tilt_position_controller/command std_msgs/Float64 "data: -0.8"
  ```
  <img src="https://github.com/juyoun726/art-med_robots_ros/blob/master/images/pan.png" width="320">
  <img src="https://github.com/juyoun726/art-med_robots_ros/blob/master/images/tilt.png" width="320">

- MoveIt: Planning in Rviz
  ```
  roslaunch art_med_robots_moveit demo.launch
  ```
  Select Planning tab and Select Goal State as home
  
  Click Update
  
  Click Plan and Execute
  
  <img src="https://github.com/juyoun726/art-med_robots_ros/blob/master/images/moveit_rviz.png" width="640">




***

***

## Biotac driver

Installing 
---------------------------------------------

### Cheetah USB rules ###
In order to be able to read the Biotac data via the Cheetah SPI-USB board you first have to copy the udev rules

1. Download the Cheetah SPI board drivers tp-usb-drivers-v2.10.zip from http://www.totalphase.com/products/cheetah_spi/
 
2. Unzip the folder
    unzip tp-usb-drivers-v2.10.zip

3. Copy the udev rules
    sudo cp tp-usb-drivers-v2.10/linux/99-totalphase.rules /etc/udev/rules.d/

### ROS package installation ###

After copying the Cheetah udev rules you can download and compile the ROS package. Also make sure you have a working catkin workspace (look at the ROS tutorials).

Download the package to the catkin workspace:

    cd ~/catkin_ws/src/
    git clone -b <ros_distro> https://github.com/kth-ros-pkg/biotac_driver.git

Where `<ros-distro>` can be the **groovy** or **hydro** branch.

Otherwise you can use ROS's **wstool**:

    cd ~/catkin_ws/src/
    wstool init
    wstool set biotac_driver --git https://github.com/kth-ros-pkg/biotac_driver.git -v <ros_distro>
    wstool update biotac_driver

Then compile the workspace:

    cd ~/catkin_ws && catkin_make

Electrical connections
---------------------------------------------

(Try for this order, but it doesn't really matter)
1. Plug the biotac sensors into the Multi-BioTac board

2. Plug the +5V nano-USB cable into the MBTB and your computer's USB

3. Plug the Cheetah's 10 pin ribbon cable into the MBTB

4. Plug the Cheetah's USB into your computer's USB port


Running the ROS nodes 
---------------------------------------------

1. To start reading the sensors
    rosrun biotac_sensors biotac_pub

2. Check to make sure your sensors are working:
    rostopic echo biotac_pub

3. Then to log some data in JSON form:
    rosrun biotac_logger biotac_json_logger.py _filename:=trial_001.json
