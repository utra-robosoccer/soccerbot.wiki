## IDE Setup - For writing software
[![License](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)
[![Travis build](https://travis-ci.org/utra-robosoccer/soccerbot.svg?branch=master)](https://travis-ci.org/utra-robosoccer/soccerbot)
[![Total alerts](https://img.shields.io/lgtm/alerts/g/utra-robosoccer/soccerbot.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/utra-robosoccer/soccerbot/alerts/)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/utra-robosoccer-soccerbot/badge.svg)](https://scan.coverity.com/projects/utra-robosoccer-soccerbot)

Welcome to the IDE Setup, to start working on the robot, follow the instructions to install CLion and Pycharm
#### Setting up your IDE (CLion)
- Get the Jetbrains student membership (https://www.jetbrains.com/student/)
- Download Jetbrains installer (https://www.jetbrains.com/toolbox/app/) and install CLion

##### CLion
- Open Jetbrains installer and install CLion
- Open CLion, set the default CMakelists to ~/catkin_ws/src/soccerbot/CMakelists.txt and click open as project
- Install the *.launch file plugins. Look up duckietown/hatchery from the third party repositories in Preferences/Plugins
- Add the python3.7 intepretor to CLion to get Clion code hinting. In Settings/Build,Execution,Deployment/Python Intepretor, Click the gear and add the "System Intepreter" /usr/bin/python3.7
- Debugging
  - Follow the steps here to setup your debugging https://www.jetbrains.com/help/clion/attaching-to-local-process.html
  - ```cd catkin_ws && catkin config --cmake-args -DCMAKE_BUILD_TYPE=Debug # For Debug builds (you might need to rebuild```
  - Run > Attach to Process > Select the Process you want to attach to, you might want to rosnode info <node> to identify it's PID. Add a breakpoint

##### Pycharm Professional
- Open Jetbains installer and install Pycharm
- Add shell run from IDE (This process might need to be redone everytime Jetbrain updates your Clion so come back to this step
```bash
gedit ~/.local/share/applications/jetbrains-pycharm.desktop
# Add the bash -i -c to the beginning of this line (rest of the line remain the same)
Exec=bash -i -c "/home/<Insert Username>/.local/share/JetBrains/Toolbox/apps/CLion/ch-0/192.7142.39/bin/clion.sh" %f
```
- Open Pycharm, go to File > Open and open the repository name (soccerbot)
- Change the Intepreter to python 3.8. Go to Project Interpreter > Add > System Intepreter and choose /usr/bin/python3.8
- Click on the gear > show all > Select python 3.8 > Show paths for the selected intepreter > Add the Intepreter Path ```/opt/ros/noetic/lib/python3/dist-packages``` 
- Install the *.launch file plugins. Look up duckietown/hatchery from the third party repositories in Preferences/Plugins
- Debugging
  - Run > Attach to Process > Select the Process you want to attach to, you might want to rosnode info <node> to identify it's PID. Add a breakpoint

##### Clion & Pycharm plugins
- Open Clion or Pycharm, go to File > Settings > Plugins > marketplace and search for Hatchery and install
- You can go to https://plugins.jetbrains.com/plugin/10290-hatchery and install from there


#### Setting up your IDE (Pycharm)
- Get the Jetbrains student membership (https://www.jetbrains.com/student/)
- Use Jetbrains installer (https://www.jetbrains.com/toolbox/app/) and install CLion and Pycharm Professional
- Add shell run from IDE (This process might need to be redone everytime Jetbrain updates your Clion so come back to this step
```bash
gedit ~/.local/share/applications/jetbrains-pycharm.desktop
Change the Exec line to this 
Exec=bash -i -c "/home/<Insert Username>/.local/share/JetBrains/Toolbox/apps/CLion/ch-0/192.7142.39/bin/clion.sh" %f
```
- Install the *.launch file plugins. Look up duckietown/hatchery from the third party repositories in Preferences/Plugins
- Debugging
  - Simply go to Attach to Process and lookup the node. You can find the node by identifying the PID using rosnode info