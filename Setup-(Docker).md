### Setup instructions
###### Install docker (https://docs.docker.com/engine/install/ubuntu/)
```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update sudo apt-get install ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

###### Install docker-compose (https://docs.docker.com/compose/install/)
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
sudo groupadd docker
sudo usermod -aG docker $USER
# Log in and log back out
```


###### Install docker-compose NVIDIA tools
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

- Note: To run just simulator run docker-compose up simulator
- Note: You never need to build the images a second time as all the code is mounted
- Note: To run the full game run docker-compose -f docker-compose.full.yaml up

### Tips and tricks
To avoid opening the same rviz every time run the command
```bash
sudo rm /opt/ros/noetic/share/rviz/default.rviz
sudo ln -s /home/$USER/catkin_ws/src/soccerbot/soccerbot/rviz/soccerbot.rviz /opt/ros/noetic/share/rviz/default.rviz
```
Basic docker commands
```bash
docker system prune # Clean everything

docker ps # list all of the docker containers that are running
docker image ls # list all of the docker images that are built
docker rm $(docker ps -aq) # Remove all not running docker containers
docker stop $(docker ps -aq) # Stop all not running docker containers
docker system prune --all # Delete all docker images
docker exec -it <docker image id> bash # SSH into a docker image to see whats going on inside it

docker-compose build # Build all docker images
docker-compose pull # Takes images from dockerhub
docker-compose push # Push all docker
docker-compose up # Start the containers specified in this file
```

### Submitting Docker (See Page 4)
http://humanoid.robocup.org/wp-content/uploads/v-hsc_server_specification_v1.03.pdf
```
Registry - 047817357099.dkr.ecr.us-east-2.amazonaws.com/hl-vs-utra
User name - utra
Console login link - https://047817357099.signin.aws.amazon.com/console
```

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

aws configure
aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin 047817357099.dkr.ecr.us-east-2.amazonaws.com/hl-vs-utra
docker tag utrarobosoccer/soccerbot 047817357099.dkr.ecr.us-east-2.amazonaws.com/hl-vs-utra
docker push 047817357099.dkr.ecr.us-east-2.amazonaws.com/hl-vs-utra
```