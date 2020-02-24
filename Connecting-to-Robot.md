Our robots are configured to be connected to our Robosoccer router. You can easily ssh into them to launch files or configure the robot.

### Find your own IP address
```
ifconfig
```

### Connecting to the Robosoccer Router
go to your internet settings and look for Robosoccer network. Ask your lead for the password.

Use the following command to find the IP addresses of hosts connected on Robosoccer network
```
nmap -sP 192.168.0.*
```

### Ssh into the desired computer
From the above output you will get computer name and it's ip address. You can ssh into it by typing following command
```
ssh <computer_name>@<ip_address>
```
example:
```
ssh robot1@192.168.0.120
```
You will be prompted to enter the computers password. Ask your lead for credentials.

### Setup CLion Autodeployment on the remote robots
- Navigate to File > Settings > Build, Execution, Deployment > Toolchains
- Add a new remote host, call it Robot1, and enter the ssh credentials as above
- Navigate to File > Settings > Build, Execution, Deployment > CMake
- Create a new Cmake configuration
  - select Automatically reload CMake Project on editing
  - Name (DebugRobot), Build type (Debug), Toolchain (Robot1)
- Navigate to File > Settings > Build, Execution, Deployment > Deployment
  - There should be a SFTP Deployment setting for Robot1, if not, create it
  - Go to Mappings and change the LocalPath to the soccer_ws folder on your own computer
  - Change the Deployment path to the soccer_ws folder on the robot computer
  - Ignore googletest
  - Click Apply
- Navigate to File > Settings > Build, Execution, Deployment > Deployment > Options
  - Set Upload changed files automatically to the default server to Always
- For the first robot, right click the soccer_ws folder and Deployment > Upload to and upload all files to the robot
- Go to the Cmake bar on the bottom > DebugRobot, and click the reload button
- Now edit a file in the source code. As soon as you press Ctrl-S, the File transfer will show an Upload to Robot notification

### Visualize the robot data while the robot is running
ssh into the robot. Edit the .bashrc. Add this line to the file.  
```
export ROS_IP=<ip address of robot on robosoccer network>
```
On developers computer add these line to the .bashrc
```
export ROS_IP=<ip address of developer computer on robosoccer network>
export ROS_MASTER_URI=http://<ip address of robot on robosoccer network>:11311
#Note you need to remove this if you want to resume development on your computer
```
Launch the robot application on the robot.  
Open Rviz by running ```rosrun soccerbot gui.launch```    