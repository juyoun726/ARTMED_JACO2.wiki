## Table of Contents 
- [Prerequisites](#prerequisites)
  - [Ubuntu 16.04](#ubuntu-1604)
  - [ROS Kinetic](#ros-kinetic)
  - [Gazebo](#gazebo)
  - [Kinova ROS](#kinova-ros)
- [Test JACO2 in Gazebo](#test-jaco2-in-gazebo)
  - [Test the stand-alone Gazebo](#Test-the-standalone-Gazebo)
  - [Test Gazebo with ROS](#test-gazebo-with-ros)
  - [Test JACO2 in Gazebo](#test-jaco2-in-gazebo)
  - [Move JACO2 in Gazebo using a position controller](#move-jaco2-in-gazebo-using-a-position-controller)
***

## Prerequisites

### Ubuntu 16.04 
- Install Ubuntu 16.04 amd64 [[link](http://releases.ubuntu.com/16.04.6/?_ga=2.171156640.1887618445.1593719373-1694181072.1593719373)]

### ROS Kinetic 
- ROS (Robot Operating System) provides libraries and tools to help software developers create robot applications. [[link](http://wiki.ros.org/)] 
- Go through the ROS tutorials [[link](http://wiki.ros.org/ROS/Tutorials)]
- Install ROS Kinetic [[link](http://wiki.ros.org/kinetic/Installation/Ubuntu)]
  ```
  sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
  sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
  sudo apt-get update
  sudo apt-get install ros-kinetic-desktop-full
  apt-cache search ros-kinetic
  
  echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
  source ~/.bashrc
  
  sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
  sudo apt install python-rosdep
  sudo rosdep init
  rosdep update
  ```
- Create a ROS workspace [[link](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)]
  ```
  mkdir -p ~/catkin_ws/src
  cd ~/catkin_ws/
  catkin_make
  ```

### Gazebo
- Gazebo is an open-source 3D robotics simulator. [[link](http://gazebosim.org/)]
- Gazebo 7 is already included in ROS Kinetic Desktop-Full Installation.
- Install dependencies
  ```
  sudo apt-get install ros-kinetic-gazebo-ros* 
  sudo apt-get install ros-kinetic-gazebo-ros-control
  sudo apt-get install ros-kinetic-ros-controllers*
  sudo apt-get install ros-kinetic-trac-ik-kinematics-plugin
  ```

### Kinova ROS
- ROS packages for Jaco2 and Mico robotic arms [[link](https://github.com/Kinovarobotics/kinova-ros)]
- The kinova-ros stack provides a ROS interface for the Kinova Robotics JACO, JACO2 and MICO robotic manipulator arms.
- Checkout kinova-ros in the created catkin workspace
  ```
  cd ~/catkin_ws/src
  git clone https://github.com/Kinovarobotics/kinova-ros
  ```

***
## Test JACO2 in Gazebo

### Test the stand-alone Gazebo [[link](http://gazebosim.org/tutorials?tut=ros_installing&cat=connect_ros)]
- Launch Gazebo
  ```
  gazebo
  ```
- You should see the GUI open with an empty world. Also, test adding a model by clicking on the "Insert" tab on the left and selecting a model to add (then clicking on the simulation to select where to place the model).
- If not, uninstall Gazebo and ROS, then reinstall ROS Desktop-Full.
  
### Test Gazebo with ROS [[link](http://gazebosim.org/tutorials?tut=ros_installing&cat=connect_ros)]
- Launch Gazebo rosnode
  ```
  roscore & 
  rosrun gazebo_ros gazebo
  ```
- The Gazebo GUI should appear with nothing inside the viewing window.

### Test JACO2 in Gazebo [[link](https://github.com/Kinovarobotics/kinova-ros#how-to-use-the-stack)]
- Launch Gazebo and load JACO2
  ```
  roslaunch kinova_gazebo robot_launch.launch kinova_robotType:=j2n6s300
  ```
- **kinova_robotType** specifies which robot type is used. For better supporting wider range of robot configurations,  *robot type* is defined by a `char[8]`, in the format of: `[{j|m|r|c}{1|2}{s|n}{4|6|7}{s|a}{2|3}{0}{0}]`. 
  - *Robot category* `{j|m|r|c}` refers to *jaco*, *mico*, *roco* and *customized*
  - *version* is `{1|2}` for now
  - *wrist type* `{s|n}` can be spherical or *non-spherical*
  - *Degree of Freedom* is possible to be `{4|6|7}`
  - *robot mode* `{s|a}` can be in *service* or *assistive*
  - *robot hand* `{2|3}` may equipped with *2 fingers* or *3 fingers* gripper. 
  - The last two positions are *undefined* and *reserved* for further features.
- **eg**: `j2n6s300` (default value) refers to *jaco v2 6DOF service 3 fingers*. Please be aware that not all options are valided for different robot types.

  [[https://github.com/juyoun726/ARTMED_JACO2/blob/master/wiki_images/gazebo_with_jaco2.png|alt=gazebo_with_jaco2]]

- To show the robot's state in RViz,
  - Change Global Options > Fixed Frame to world
  - Click Add, and select rviz > RobotModel

  [[https://github.com/juyoun726/ARTMED_JACO2/blob/master/wiki_images/gazebo_with_jaco2_rviz.png|alt=gazebo_with_jaco2_rviz]]

### Move JACO2 in Gazebo using a position controller
- ros_control [[link](http://wiki.ros.org/ros_control)]: A set of packages that include controller interfaces, controller managers, transmissions and hardware_interfaces.
- Kinova ROS supports joint position control, joint velocity control, and torque control based on ros_control.
- Launch Gazebo with JACO2 setting *use_trajectory_controller = false* to control the joint by joint
  ```
  roslaunch kinova_gazebo robot_launch.launch kinova_robotType:=j2n6s300 use_trajectory_controller:=false
  ```
- Check available *rostopic list* for joint position control
  ```
  rostopic list
  ```
- Publish rostopic to control a joint (use *tab* for convenience)
  ```
  rostopic pub /j2n6s300/joint_4_position_controller/command std_msgs/Float64 "data: 1.5"
  ```

  [[https://github.com/juyoun726/ARTMED_JACO2/blob/master/wiki_images/move_jaco2_gazebo.png|alt=move_jaco2_gazebo]]
