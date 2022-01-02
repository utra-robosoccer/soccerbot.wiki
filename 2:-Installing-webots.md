## Webots Repository - For simulation software
[![License](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)
[![Travis build](https://travis-ci.org/utra-robosoccer/soccerbot.svg?branch=master)](https://travis-ci.org/utra-robosoccer/soccerbot)
[![Total alerts](https://img.shields.io/lgtm/alerts/g/utra-robosoccer/soccerbot.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/utra-robosoccer/soccerbot/alerts/)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/utra-robosoccer-soccerbot/badge.svg)](https://scan.coverity.com/projects/utra-robosoccer-soccerbot)

Welcome to the Webots repository, to start working on the robot, follow the instructions to install webots

#### Installing webots for simulation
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
export WEBOTS_HOME=~/catkin_ws/src/soccerbot/external/webots    
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$WEBOTS_HOME/lib/controller
[[ -f /usr/lib/x86_64-linux-gnu/libtcmalloc_minimal.so.4 ]] && export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libtcmalloc_minimal.so.4
export PYTHONPATH=$PYTHONPATH:$WEBOTS_HOME/lib/controller/python38:$( cd "$( dirname "$0" )" >/dev/null 2>&1 && pwd )

```
#### Increase Webots Server timeout (Optional)
- open webots source file by gedit  ~/catkin_ws/src/soccerbot/external/webots/src/controller/c/robot.c
- on lines 1009 and 1038, change the number from 10 to 60. This will increase the webots server timeout to 60s
- if you are doing this after webots was first installed, you'll need to rebuild webots using the steps below

#### Building Webots
- Type htop to find how many cores you have at the top of the terminal
- ctrc+c in terminal to get out htop
- Go into the directory where you cloned webots earlier, make sure you are inside the webots folder
```
cd webots
git pull --recurse-submodules
sudo ./scripts/install/linux_compilation_dependencies.sh
git clean -xfd
make clean
#run make with the numbers of cores. eg make -j12
make -j
```

#### Building GameController etc
```
apt-get install ant
cd ~/catkin_ws/src/soccerbot/external/GameController
ant

cd ~/catkin_ws/src/soccerbot/external/webots/projects/samples/contests/robocup/controllers/referee
pip3 install -r requirements.txt

apt-get install protobuf-compiler libprotobuf-dev libjpeg9-dev
cd  ~/catkin_ws/src/soccerbot/external/webots/projects/samples/contests/robocup
make

If having problems with the set above try https://askubuntu.com/questions/1062171/dpkg-deb-error-paste-subprocess-was-killed-by-signal-broken-pipe

```