use turtlebot3 with SLAM approach to create and save map
a description# 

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
