**How do I clean changes in my branch? Why are there changes in the branch?**  
Complete step (clean my branch)
https://github.com/utra-robosoccer/soccer_ws/wiki/Git-Tutorial

**The code does not build**  
Make sure update from the latest (see git tutorial) update from master. Make sure all the rosdeps are installed and submodules are updated (see README.md). When you run git status it should say repository is clean (if submodules are different then there might be changes in them and you have to clean changes on your branch (see above) in the submodule and the main repository separately.

**sudo apt-get install package does not exist**  
Either you are missing a package list or your sudo apt-get update is not working.

**sudo apt-get update does not work and shows errors**  
Identify the package list and go to /etc/apt/sources.list.d/ and delete the *.list that is causing the problem and rerun again

**My IDE autocomplete is not working**  
Please make sure you completed the README.md setup tutorial for CLion or Pycharm. Jetbrains installer always rewrites the .desktop links when it does an autoupdate so you need to fix it everytime that happens. You might also need to restart your computer

**My IDE debugging is not working**  
Make sure your IDE autocomplete works (see above) and you followed all the README.md instructions. You might need to catkin clean and rebuild if you previously built in not Debug mode

**My python/bash script/node is not working**  
Make sure the file is executable

**Transformations are not working**  
Make sure the tf buffers and readers objects are not created and deleted everytime you look for a transformation

**Visualize the robot data while robot is running**  
ssh into the robot. Edit the .bashrc. Add this line to the file.  
```
export ROS_IP=<ip address of robot>
```
On developers computer add these line to the .bashrc  
```
export ROS_IP=<ip address of robot>
export ROS_MASTER_URI=http://<ip address of robot>:11311
#Note you need to remove this if you want to resume development on your computer
```
Launch the robot application on the robot.  
Open Rviz by running ```rosrun soccerbot gui.launch```    