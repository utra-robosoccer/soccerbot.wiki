## Remove Arm64 in dpkg list on CUDA developer computer
```
sudo dpkg --force-architecture --remove-architecture arm64
sudo rm -rf /var/lib/apt/lists
sudo apt update
```

## Clion Setup
https://robotics.stackexchange.com/questions/12851/how-to-setup-clion-for-ros
