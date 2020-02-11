**How do I clean changes in my branch? Why are there changes in the branch?**  
Complete step (clean my branch)
https://github.com/utra-robosoccer/soccer_ws/wiki/Git-Tutorial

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