### Install ROS and related Software
Look at [Setup (ROS)](./Setup-(ROS))

#### Install CUDA, CUDNN
- (If your computer has an Nvidia GPU, otherwise it is highly recommended to get a computer with an Nvidia GPU)
```bash
export OS=ubuntu2004
export ARCHITECTURE=x86_64 # sbsa for ARM
wget https://developer.download.nvidia.com/compute/cuda/repos/$OS/$ARCHITECTURE/cuda-$OS.pin
sudo mv cuda-$OS.pin /etc/apt/preferences.d/cuda-repository-pin-600
sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/${OS}/$ARCHITECTURE/3bf863cc.pub
sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/${OS}/$ARCHITECTURE/ /"
sudo apt-get update
sudo apt-get -y install cuda libcudnn9-cuda-12 libcudnn9-dev-cuda-12 libnccl2 libnccl-dev
```
- References: DONT INSTALL THROUGH THIS
- CUDA Ref: https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=20.04&target_type=deb_network
- CUDNN Ref: https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html#installlinux


#### Building Webots and Game Controller
```bash
# Building webots
cd ~/catkin_ws/src/soccerbot/external/webots
git submodule sync
git submodule update --init --recursive
git-lfs pull
git submodule foreach git-lfs pull
sudo scripts/install/linux_compilation_dependencies.sh
git clean -xfd
make clean
export WEBOTS_HOME=$HOME/catkin_ws/src/soccerbot/external/webots
make -j$(nproc)

# try ./webots to test if the installation is done correctly

# Building the controllers
cd ~/catkin_ws/src/soccerbot/external/hlvs_webots
pip3 install -r controllers/referee/requirements.txt
sudo apt-get install protobuf-compiler libprotobuf-dev
export WEBOTS_HOME=$HOME/catkin_ws/src/soccerbot/external/webots
make

# Building GameController
sudo apt-get install ant
cd ~/catkin_ws/src/soccerbot/external/GameController
ant
```

Fixing ros logging in pytests
```bash
mkdir -p /home/$USER/.ros/config && cd /home/$USER/.ros/config
ln -s /opt/ros/noetic/etc/ros/python_logging.conf
```

### Building and Running

```bash
# Running the build (can be done from anywhere in the workspace
catkin build soccerbot
```

Setting the correct environmental variables
```
echo "source /home/$USER/catkin_ws/devel/setup.bash" >> ~/.bashrc
```

Running the software locally (for docker see https://github.com/utra-robosoccer/soccerbot/wiki/Setup-(Docker))
```bash
source ~/.bashrc
roslaunch soccerbot soccerbot_multi.launch
```

### Other Instructions

- Sometimes you need to `source ~/.bashrc` in a terminal to get it to work
- To exit gazebo quicker run

```bash
# For noetic
sudo gedit /opt/ros/noetic/lib/python3/dist-packages/roslaunch/nodeprocess.py
```

change these 2 lines

```bash
_TIMEOUT_SIGINT  = 1.0 #seconds
_TIMEOUT_SIGTERM = 1.0 #seconds
```