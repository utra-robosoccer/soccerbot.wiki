## Remove Arm64 in dpkg list on CUDA developer computer
```
sudo dpkg --force-architecture --remove-architecture arm64
sudo rm -rf /var/lib/apt/lists
sudo apt update
```

## Clion Setup
https://github.com/ethz-asl/programming_guidelines/wiki/CLion