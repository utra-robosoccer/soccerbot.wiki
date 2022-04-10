### Set Instructions
#### Make sure you have cloned the source Code
https://github.com/utra-robosoccer/soccerbot/wiki/Setup-(Local)

#### Install docker (https://docs.docker.com/engine/install/ubuntu/)
```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update sudo apt-get install ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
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

#### Install docker-compose NVIDIA tools
```bash
# Make sure you have nvidia drivers (nvidia-smi), if not https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-20-04-focal-fossa-linux
curl -s -L https://nvidia.github.io/nvidia-container-runtime/gpgkey | sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-container-runtime/$distribution/nvidia-container-runtime.list | sudo tee /etc/apt/sources.list.d/nvidia-container-runtime.list
sudo apt-get update
sudo apt-get install -y nvidia-container-runtime nvidia-container-toolkit mesa-utils
sudo systemctl restart docker
echo "xhost +local:docker" >> ~/.bashrc && source ~/.bashrc
```

### Running Instructions
```bash
docker-compose pull # Use docker-compose build if you want to build locally
docker-compose up
# docker-compose -f docker-compose.full.yaml up # To run a full game also comment out the ports in friendly in docker-compose.yaml
```

### Notes
- To run just simulator run docker-compose up simulator
- You never need to build the images a second time as all the code is mounted
- To run the full game run docker-compose -f docker-compose.full.yaml up
- To avoid opening rviz everytime, run the following
```bash
sudo rm /opt/ros/noetic/share/rviz/default.rviz
sudo ln -s /home/$USER/catkin_ws/src/soccerbot/soccerbot/rviz/soccerbot.rviz /opt/ros/noetic/share/rviz/default.rviz
```