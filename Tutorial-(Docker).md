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