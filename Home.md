# use turtlebot3 with SLAM approach to create and save map
# a description
 

We use turtlebot to simulate the movement of the reboot These are the steps to install it

# steps
1. First go to this website https:/ /turtlebot3.robotis.com/

2. Then click on Quick Start Guide

3. Chose ros (noetic) from the top of the page

4. Write these code in terminal

# Install Dependent ROS Packages 

$ sudo apt-get install ros-noetic-joy ros-noetic-teleop-twist-joy \ ros-noetic-teleop-twist-keyboard ros-noetic-laser-proc \ ros-noetic-rgbd-launch ros-noetic-rosserial-arduino \ ros-noetic-rosserial-python ros-noetic-rosserial-client \ ros-noetic-rosserial-msgs ros-noetic-amcl ros-noetic-map-server \ ros-noetic-move-base ros-noetic-urdf ros-noetic-xacro \ ros-noetic-compressed-image-transport ros-noetic-rqt* ros-noetic-rviz \ ros-noetic-gmapping ros-noetic-navigation ros-noetic-interactive-markers

# Install TurtleBot3 Packages

Install TurtleBot3 via Debian Packages.

$ sudo apt install ros-noetic-dynamixel-sdk $ sudo apt install ros-noetic-turtlebot3-msgs $ sudo apt install ros-noetic-turtlebot3

# Network Configuration

1. Connect PC to a WiFi device and find the assigned IP address with the command below.
2. $ ifconfig
3. my ip address was 127.0.0.1
4. Open the file and update the ROS IP settings with the command below.
5. $ nano ~/.bashrc
6. Press Ctrl+END or Alt+/ to move the cursor to the end of line. Modify the address of localhost in the ROS_MASTER_URI and ROS_HOSTNAME with the IP address acquired from the above terminal window .
7.Source the bashrc with below command.
8. $ source ~/.bashrc
# Navigation

# Run Navigation Nodes
If roscore is not running on the Remote PC, run roscore.

Skip this step if roscore is already running.

$ roscore

If the Bringup is not running on the TurtleBot3 SBC, launch the Bringup.Skip this step if you have launched bringup previously.

Open a new terminal from Remote PC with( Ctrl + Alt + T) and connect to Raspberry Pi with its IP address.The default password is turtlebot.

Please use the proper keyword among burger, waffle, waffle_pi for the TURTLEBOT3_MODEL parameter.

$ ssh ubuntu@{IP_ADDRESS_OF_RASPBERRY_PI}

$ export TURTLEBOT3_MODEL=${TB3_MODEL}

$ roslaunch turtlebot3_bringup turtlebot3_robot.launch

# Launch the Navigation.

Please use the proper keyword among burger, waffle, waffle_pi for the TURTLEBOT3_MODEL parameter.

$ export TURTLEBOT3_MODEL=burger

$ roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/map.yaml
![image](https://user-images.githubusercontent.com/109149730/182677551-28899ba2-560b-4fe6-86dc-b2fafb8cfe0e.png)

# Simulation

This Gazebo Simulation uses ROS Gazebo package, therefore, proper Gazebo version for ROS1 Noetic has to be installed before running this instruction.

# Install Simulation Package
$ cd ~/catkin_ws/src/

$ git clone -b noetic-devel https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git

$ cd ~/catkin_ws && catkin_make

# Launch Simulation World
Empty World

$ export TURTLEBOT3_MODEL=burger

$ roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
![image](https://user-images.githubusercontent.com/109149730/182680187-dc8c7534-92f8-484b-b05b-d7bd2a6676fb.png)




