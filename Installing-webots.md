## Installing webots for simulation
```
cd ~/catkin_ws/src/soccerbot/external/
git clone --recurse-submodules --branch bez https://github.com/utra-robosoccer/webots.git
cd webots
sudo scripts/install/linux_compilation_dependencies.sh
```
#### Setting Up .bashrc
- Open .bashrc by gedit ~/.bashrc
- Copy text below and paste at the bottom of the file
- Save
- In terminal source ~/.bashrc
```
export WEBOTS_HOME=~/catkin_ws/src/soccerbot/external/webots                                 # Defines the path to Webots home.
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$WEBOTS_HOME/lib/controller
[[ -f /usr/lib/x86_64-linux-gnu/libtcmalloc_minimal.so.4 ]] && export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libtcmalloc_minimal.so.4
export PYTHONPATH=$PYTHONPATH:$WEBOTS_HOME/lib/controller/python38:$( cd "$( dirname "$0" )" >/dev/null 2>&1 && pwd )
export ROS_PACKAGE_PATH=${ROS_PACKAGE_PATH}:~/catkin_ws/src/soccer_ws/external/darknet_ros/darknet_ros
```
#### Increase Webots Server timeout
- open webots source file by gedit ~/webots/src/controller/c/robot.c
- on lines 1009 and 1038, change the number from 10 to 60. This will increase the webots server timeout to 60s
- if you are doign this after webots was first installed, you'll need to rebuild webots using the steps below

#### Building Webots
- Type htop to find how many cores you have at the top of the terminal
- ctrc+c in terminal to get out htop
- type make -j
- Once compiled, type ./webots to launch it.


https://askubuntu.com/questions/1301914/dpkg-deb-error-paste-subprocess-was-killed-by-signal-broken-pipe-nodejs