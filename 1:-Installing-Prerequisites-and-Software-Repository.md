## Soccerbot Repository - For software running on the robot
[![License](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)
[![Travis build](https://travis-ci.org/utra-robosoccer/soccerbot.svg?branch=master)](https://travis-ci.org/utra-robosoccer/soccerbot)
[![Total alerts](https://img.shields.io/lgtm/alerts/g/utra-robosoccer/soccerbot.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/utra-robosoccer/soccerbot/alerts/)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/utra-robosoccer-soccerbot/badge.svg)](https://scan.coverity.com/projects/utra-robosoccer-soccerbot)

Welcome to the software repository, to start working on the robot, follow the instructions to install ros

### Setting up your Environment
First you need Ubuntu **20.04** Either obtain it using a Virtual Machine or Dual Boot your PC to Ubuntu and Windows  

The recommendation is to Dual Boot or have an entire computer dedicated to Ubuntu **20.04 LTS** because Robot Software is quite CPU/GPU heavy and you need a lot of system resources to run them.

**Make sure its Ubuntu 20.04 LTS and not 18.04.5 LTS** 

**Make sure the Ubuntu storage size is at least 50GB.**


For Dual Boot
- https://opensource.com/article/18/5/dual-boot-linux  

For Virtual Machine
- VM Emulator https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html
- Ubuntu Desktop https://ubuntu.com/download/desktop
- Make sure when you setup the Virtual Machine, move the .iso into the virtual machine files and also enable more CPU for the virtual machine. 50% of your CPU is good

Configuring Virtual Machine Hardware
- After setting up a virtual machine on VMware, you can head to "Edit virtual machine settings" under the power button for your virtual machine. You can use the settings to dedicate certain resources such as RAM, storage, and video memory but the values will depend on your hardware.
- First for memory dedicate all of your system's RAM so that it can be used by the VM while it is running. This amount will be indicated by the blue bar on the slider labeled "maximum recommended memory".
- For processors, dedicate 50% or more of your CPU (ideally all). The values for the cores will depend on your CPU. For example, an i7-10750H should be set to 6 processors and 2 cores per processor.
- Finally, head on to display and use the maximum amount available for graphics memory. Finally, check the box for "Accelerate 3D Graphics" and save your settings (IMPORTANT).



Next, install ROS Noetic (for Ubuntu 20.04)
http://wiki.ros.org/ROS/Installation

Next, install these Debian packages
```
sudo apt-get install git git-lfs python3-catkin-tools net-tools vim htop meshlab python3-catkin-lint python3-pip
```

[Install Nvidia CUDA Toolkit following the instructions here](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=debnetwork)  
(This is only for people with NVidia enabled GPUs for simulation and not on VM)
```
Operating System - Linux  
Architecture - x86  
Distribution - Ubuntu  
Version - 20.04  
Installer type - deb [network]  
```

On Nvidia CUDA involved computers. Follow the instructions carefully here to install CUDA
https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=debnetwork
### Setting up the Code
Follow the instructions to install the codebase
#### Initialization of the code
```bash
# Setting up catkin workspace
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src

# Cloning github repository
git clone --recurse-submodules https://github.com/utra-robosoccer/soccerbot #  To clone the repository
cd soccerbot # To get into the local repository and perform git lfs commands
git checkout branch_name  # TO create a new branch, use git checkout -b initials_branchname
git lfs pull
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Debug # For Debug builds
```
#### Updating submodules and dependencies
```bash

# Updating Submodules
cd ~/catkin_ws/src/soccerbot
git submodule update --recursive --init

# Updating Dependencies
cd ~/catkin_ws/src/soccerbot/
sudo rosdep init # Only need to do this once
rosdep update
rosdep install --from-paths src --ignore-src -r -y --rosdistro noetic # To install all dependencies (use correct ROS distro version), add --os ubuntu:xenial if your linux is based on it but has different distro name and version. Ubuntu 16.04 uses kinetic instead of melodic. For Jetson TX2 use kinetic.
pip3 install -r requirements.txt
```