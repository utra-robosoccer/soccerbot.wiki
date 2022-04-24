##### Using ROS on two or more devices on the same network

On the hosting device, make sure bashrc contains the following
```bash
source /opt/ros/noetic/setup.bash
source ~/catkin_ws/devel/setup.bash
export ROS_IP=X.X.X.X
export ROS_MASTER_URI=http://$ROS_IP:11311
```

On the connecting device(s), make sure bashrc contains the following
```bash
source /opt/ros/noetic/setup.bash
source ~/catkin_ws/devel/setup.bash
export ROS_IP=X.X.X.X
export ROS_MASTER_URI=http://$HOSTING_DEVICE_IP:11311
```
Now run roscore on the hosting device, and then run whatever launch files you like on both devices

