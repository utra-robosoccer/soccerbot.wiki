### Robot Setup
##### Device Minimum Requirements
- 32 GB SD Card
- 4 Core Processor
- NVidia Graphics Card

##### Flashing the device
- Download JetPack 4.6.1 Board Support Package https://connecttech.com/product/orbitty-carrier-for-nvidia-jetson-tx2-tx1/
- Follow https://connecttech.com/resource-center/kdb373/ then https://connecttech.com/resource-center/kdb374/
- Here is the manual https://connecttech.com/ftp/pdf/CTIM-ASG003_Manual.pdf  It is useful for putting the system into force recovery mode
- If the docker image is too large for the device storage. Try moving docker to the sd card. https://forums.docker.com/t/how-do-i-change-the-docker-image-installation-directory/1169  

##### Fix Internet and Reserve IP and auto connect to wifi
- ```sudo rm -rf /etc/NetworkManager/system-connections/```
- On the TX2 log in and then connect to the UTRA Network
- On the Router Page (http://192.168.0.1/) login and set the IP address of the robot to 192.168.0.101-104, and then click reserve IP. Router Credentials are [here](https://docs.google.com/document/d/1eJVmYDuQD8JyMIl4DCIleO53GXAQwRqBPCAXFO6W6mQ/edit)
- On the Robot, Enable automatic login by going to system settings > User Accounts > Automatic Login

##### Remove unnecessary packages
```bash
sudo apt-get -y purge chromium-browser thunderbird libreoffice* cuda-samples-10-2

# See disk size remaining
df -h
```

##### Install necessary packages
```
sudo apt-get install apt-utils python3-pip
pip3 install --upgrade setuptools
sudo apt-get install -y curl
```

##### Setup auto ssh on personal computer, this will make it so you don't need to enter the password every time
```
ssh-copy-id robot1@robot1_ip
```

##### Setup VNC on the robot
- Proven way (Try this only):
```bash
# One time only:
sudo apt install x11vnc

# Every time:
x11vnc -forever -xkb -auth guess -display :0 -localhost -nopw
# Or add as an alias:
echo "alias vnc='x11vnc -forever -xkb -auth guess -display :0 -localhost -nopw'" >> .bashrc
source .bashrc

# Then every time:
vnc # starts the vnc server, needs to be run every

# On your PC connect to <tx2_ip>:5900 in VNC viewer
```
- (Deprecated) From (https://github.com/utra-robosoccer/soccerbot/wiki/Setup-%28Real-Robot%29/_edit)
```bash
# On the robot
sudo apt install xfce4 xfce4-goodies
sudo apt install tightvncserver

# Enter credentials here
vncpasswd

# VNC Settings
cat > ~/.vnc/xstartup <<'_EOF'
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
_EOF

chmod +x ~/.vnc/xstartup

# Enable VNCserver as a system process (Need sudo su, and Ctrl-C)
cat > /etc/systemd/system/vncserver@.service <<'_EOF'
[Unit]
Description=Start TightVNC server at startup
After=syslog.target network.target

[Service]
Type=forking
User=robot1
Group=robot1
WorkingDirectory=/home/robot1

PIDFile=/home/robot1/.vnc/%H:%i.pid
ExecStartPre=-/usr/bin/vncserver -kill :%i > /dev/null 2>&1
ExecStart=/usr/bin/vncserver -depth 24 -geometry 1280x800 -localhost :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
_EOF

sudo systemctl daemon-reload
sudo systemctl enable vncserver@1.service
sudo systemctl start vncserver@1
sudo systemctl status vncserver@1

# On your personal computer
ssh robot1@192.168.0.101 -C -L 5901:localhost:5901 # Port forwarding
sudo apt-get install xtightvncviewer
vncviewer 0.0.0.0:5901
```


##### Add a Configuration for SFTP (Pycharm)
Under Pycharm > Settings > Build, Execution, Deployment, add a SSH connecction
- Make sure the root path is /home/soccer or the user in the tx2
- Under Mappings, make sure
  - local path is /home/user name/catkin_ws/src/soccerbot
  - Deployment path /catkin_ws/src/soccerbot
  - Leave web path blank

Now you can right click a file or directory > Deployment > Upload to device

##### Setting up source code on the robot

Setup your ssh-keys
```bash
ssh-keygen # Then keep entering, don't set a password
cd ~/.ssh &&  cat id_rsa.pub # Get contents of public key
# on github > Settings > SSH and GPG Keys > New SSH Key, paste the key
```

Create a catkin workspace, download the meta repo without recursing to its submodules:
```bash
mkdir -p ~/catkin_ws/src && cd ~/catkin_ws
catkin init
cd src
git clone git@github.com:utra-robosoccer/soccerbot.git
git submodule update external/navigation
git-lfs pull

```
Getting dockerignored files
```bash
# You need to retrieve the following files and place them on disk https://github.com/utra-robosoccer/soccerbot/blob/master/.dockerignore#L5-L6, Either use the pycharm deployment method

curl https://raw.githubusercontent.com/utra-robosoccer/webots/2258dc7609eed41174ac48c9d2f194f3ba4a3226/projects/samples/contests/robocup/controllers/player/messages.proto --create-dirs --output ~/catkin_ws/src/soccerbot/external/webots/projects/samples/contests/robocup/controllers/player/messages.proto
curl https://raw.githubusercontent.com/RoboCup-Humanoid-TC/GameController/56c21be785fdfe8bcd9cb32be71dccd414fc87d3/protocols/python/gamestate.py --create-dirs --output ~/catkin_ws/src/soccerbot/external/GameController/protocols/python/gamestate.py
```


##### Install docker and docker-compose and docker nvidia tools on the device
###### Install docker (https://docs.docker.com/engine/install/ubuntu/)
```bash
curl -sSL https://get.docker.com/ | sh
```
#### Install docker-compose (https://docs.docker.com/compose/install/)
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
sudo groupadd docker
sudo usermod -aG docker $USER
echo "export COMPOSE_DOCKER_CLI_BUILD=1" >> ~/.bashrc
echo "export DOCKER_BUILDKIT=1" >> ~/.bashrc

# Log in and log back out
```


###### Install docker-compose using pip install method (https://docs.docker.com/compose/install/)
```bash
sudo python3 -m pip install docker-compose
```

##### Run docker on sd card (https://help.firewalla.com/hc/en-us/community/posts/4491452568851-Moving-docker-to-SD-card-on-Firewalla-Purple)
- Find sd card device name ```cd /dev``` then ```ls```
- Run the following commands
```bash
# Preparing sd card
sudo parted -s /dev/mmcblk2 mklabel gpt
sudo parted -s /dev/mmcblk2 mkpart primary ext4 2 100%
sudo parted -s /dev/mmcblk2 align-check optimal 1
sudo mkfs.ext4 /dev/mmcblk2p1

# Mounting sd card
sudo mount /dev/mmcblk2p1 /mnt -o defaults
sudo mkdir /mnt/docker

# Stopping docker
sudo systemctl stop docker
sudo rsync -aP /var/lib/docker/ /mnt/docker

# create script folder
mkdir ~/stuff
```

- Create the script by pasting the below in the .sh
- ```vim ~/stuff/sdcard_docker.sh```
```bash
#!/bin/bash

sudo mount /dev/mmcblk2p1 /mnt -o defaults
sudo bash -c 'cat << UPDATECONFIG > /etc/docker/daemon.json
{
"data-root": "/mnt/docker"
}
UPDATECONFIG'
sudo systemctl restart docker
```
- Run ```chmod 774 ~/stuff/sdcard_docker.sh```

##### Create automatic launch (https://askubuntu.com/questions/814/how-to-run-scripts-on-start-up)
- Run ```cd /etc/systemd/system/``` then ```sudo vim temp.service```
- Paste the following code 
```
[Unit]
Description=Hello world

[Service]
RemainAfterExit=yes
User=root
ExecStart=/home/robot1/stuff/sdcard_docker.sh

[Install]
WantedBy=default.target
```
- Then run  
```
sudo systemctl daemon-reload
sudo systemctl enable temp.service
```

##### Pull and Run the ARM image
```bash
docker-compose -f docker-compose.robot.yaml pull
docker-compose -f docker-compose.robot.yaml up
```
- The source code is mounted in the docker image, if you need to make some changes, you just simply edit the files and then do ```docker-compose -f docker-compose.robot.yaml down``` and ```docker-compose -f docker-compose.robot.yaml up```
- The only times you need to rebuild the image are when you introduce new dependencies or modify C code, for this do ```docker-compose -f docker-compose.robot.yaml build``` for a rebuild

### Testing
##### Calibration
Make sure all of the zero positions are right angle. Modify offsets in [motor_mapping.yaml](https://github.com/utra-robosoccer/soccerbot/blob/8cd412be36f46e261b7c56b11d9d3f73e8195450/bez1_description/config/motor_mapping.yaml)
##### Testing Walking Trajectories
Make sure your computer and the robot are connected to the same network, then use your personal computer as the ROS_MASTER_URI. You can find the IP address using ```ifconfig```

- On your personal computer (or a dedicated server computer)
```bash
export ROS_MASTER_URI=http://<your computer ip>:11311
export ROS_IP=<your computer ip>
```
- On your person computer edit ```/etc/hosts``` and add ```<robot1_ipaddress> <robot1_hostname>``` as an a line
- On the robot add this to the bashrc
```bash
export ROS_MASTER_URI=http://<your computer ip>:11311
```
- Verify creating a publisher and subscriber on robot and your computer using ```rostopic pub```, ```rostopic echo``` and verify that the nodes can connect to each other using ```rosnode info <subscriber/publisher> node
- On the robot, set the environmental variable is docker-compose.robot.yaml TEST_WALKING to true and start the docker container ```docker-compose -f docker-compose.robot.yaml up```
- On Pycharm, run test_walking.py, and in Debug/Run Configurations, add the environmental variable ```ROS_MASTER_URI=http://<your computer ip>:11311``` and ```export ROS_IP=<your computer ip>```

On your computer, go into walking_tests.py, and then execute a test by clicking the play button

##### Robot Walking tuning process
- Set the simulation speed to be very slow so you can actually see the walking more carefully (For the real robot, have someone hold a slow-motion camera to see the effects of the parameters)
- The robot needs to land in the ready position without a problem
  - Set the initial torso_height (How high the torso will be while spawning)
  - Set the hip_height (How high the torso is while walking)
- Set body_step_size to an arbitrarily small number (but not 0 because it will crash) so that it will walk in place.
  - Tune foot separation, step speed, step height so that after a long period of time of walking, the robot will land on each foot nicely and will be synchronized.
- Increase body_step_size little by little so that it will start to inch forward
  - Tune torso x position so that the torso is centered during the entire walk
  - Adjust PID feedback for the arm so that it rebalances itself if leaning too forward and backwards.

> #### Bez-3-specific steps
> 1. Make PC fixed IP within the `192.168.0.0/24` block (e.g. `192.168.0.100` as is currently expected) on the D-Link network switch
> 2. Connect Jetson Nano to a monitor and 5V 3.1A phone charger, ensure it is at a fixed IP in the `192.168.0.0/24` block (e.g. `192.168.0.102` as is currently expected)
> 3. SSH into the robot, once successful disconnect from monitor
> 4. On the PC in PyCharm, extend the `TEST_TIMEOUT` (in seconds) to something huge like `1E6` to let the tests run indefinitely
> 5. Run walking test, on the robot check for `rostopic echo /robot1/joint_command` messages
> 6. While running walking test, on either master or robot listen for `/imu_raw`, see if the robot IMU is being published.
> 7. Connect 12V power supply (one that looks like this https://i.ebayimg.com/00/s/NTAwWDUwMA==/z/BYUAAOxygPtSsRa3/$_3.JPG?set_id=2 and is rated to 12V or the PC PSU if that jack is not being used for Bez1) to DC barrel jack connected to servo wires (and connected directly to XH-60 battery connector), **NOT the Jetson barrel jack**.
> 8. On the robot, test leg servo responses using `python ~/dev/ncs/tester.py /dev/ttyUSB*`: expect packets to come back looking like `[False, [(False, 0, b'\x00\x00\x00\xcf'), (False, 1, b'\x01\x00\x00\xa4'), ...]]`, check that there are 12 responses per packet
>   - Note: In the late-June 2022 incarnation of the robot there is no servo 4, it is expected that its packet is missing.
> 9. On the robot, `setserial /dev/ttyUSB* low_latency`
> 10. On the robot, in `~/catkin_ws/src/soccerbot` run `docker-compose -f docker-compose.robot.yaml up`
> 11. Run the walking test on the main PC with the robot suspended above the ground, expect leg motors to move