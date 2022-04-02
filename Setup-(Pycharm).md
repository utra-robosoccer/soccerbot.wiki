### Pycharm Professional
- Get the Jetbrains student membership (https://www.jetbrains.com/student/)
- Use Jetbrains installer (https://www.jetbrains.com/toolbox/app/) and install Pycharm Professional
- Change the theme to the white theme
- Add shell run from IDE (This process might need to be redone everytime Jetbrain updates your Clion so come back to this step
```bash
gedit ~/.local/share/applications/jetbrains-pycharm.desktop
# Add the bash -i -c to the beginning of this line (rest of the line remain the same)
Exec=bash -i -c "/home/<Insert Username>/.local/share/JetBrains/Toolbox/apps/CLion/ch-0/192.7142.39/bin/clion.sh" %f
```
- Open Pycharm, go to File > Open and open the repository name (soccerbot)
- Change the Intepreter to python 3.8. Go to Setting > Project Interpreter > Add > System Intepreter and choose /usr/bin/python3.8
- Click on the gear > show all > Select python 3.8 > Show paths for the selected interpreter (5th button from the left) > Add the Intepreter Paths (Replace $USER with your computer user)
```bash
/opt/ros/noetic/lib/python3/dist-packages
/home/$USER/catkin_ws/devel/lib/python3/dist-packages
/home/$USER/catkin_ws/src/soccerbot/external/webots/lib/controller/python38
```
- In every ROS package, right click the src folder and Mark Directory As > Sources root
- Run in the repo
```bash
pip install -r requirements.txt --find-links https://download.pytorch.org/whl/cu113/torch_stable.html
```
- Install the *.launch file plugins. Look up duckietown/hatchery from the third party repositories in Preferences/Plugins
- Debugging
  - Run > Attach to Process > Select the Process you want to attach to, you might want to rosnode info <node> to identify it's PID. Add a breakpoint