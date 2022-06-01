### Flashing the device
- Download JetPack 4.6.1 Board Support Package https://connecttech.com/product/orbitty-carrier-for-nvidia-jetson-tx2-tx1/
- Follow https://connecttech.com/resource-center/kdb373/ then https://connecttech.com/resource-center/kdb374/
- Here is the manual https://connecttech.com/ftp/pdf/CTIM-ASG003_Manual.pdf  It is useful for putting the system into force recovery mode
- If the docker image is too large for the device storage. Try moving docker to the sd card. https://forums.docker.com/t/how-do-i-change-the-docker-image-installation-directory/1169  

### Remove unnecessary packages
```sudo apt-get -y purge chromium-browser thunderbird libreoffice* cuda-samples-10-2```


### Add a Configuration for SFTP (Pycharm)
Under Pycharm > Settings > Build, Execution, Deployment, add a SSH connecction
- Make sure the root path is /home/soccer or the user in the tx2
- Under Mappings, make sure
  - local path is /home/user name/catkin_ws/src/soccerbot
  - Deployment path /catkin_ws/src/soccerbot
  - Leave web path blank

Now you can right click a file or directory > Deployment > Upload to device

### Install docker and docker-compose and docker nvidia tools on the device
- see https://github.com/utra-robosoccer/soccerbot/wiki/Setup-(Docker)
- for docker-compose you need to use ```sudo -H pip install docker-compose```
- if docker-compose is stubborn try this ```sudo curl -L "https://github.com/docker/compose/releases/download/v2.1.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose```


### Pull and Run the ARM image
```
docker-compose -f docker-compose.robot.yaml pull
docker-compose -f docker-compose.robot.yaml up
```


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

