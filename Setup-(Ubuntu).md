### Get Ubuntu (a Linux Distribution)
You will need **Ubuntu 20.04**. You can either either
- Dual Boot your PC to Ubuntu (Possible)
- Remember to have a USB stick of at least 8-16 GB

Robot Software is quite CPU/GPU heavy and you need a lot of system resources to run them. If you are using dual boot, ensure your computer meets the following requirements
- **MACS ARE NOT SUPPORTED. Only PC with Nvidia GPU are supported**
- **Make sure its Ubuntu 20.04 LTS and not 18.04.5 LTS and not 22.04 LTS** 
- **Make sure the Ubuntu storage size is at least 200GB.**
- At least an 8 core machine with 16 GB RAM is needed
- GPU must be Nvidia based and capable of running CUDA (https://developer.nvidia.com/cuda-gpus#compute)
  - External Nvidia GPU might be an option (https://www.amazon.com/external-gpu/s?k=external+gpu)

#### For Dual Boot
- https://ubuntu.com/tutorials/create-a-usb-stick-on-windows
- https://ubuntu.com/tutorials/create-a-usb-stick-on-macos
- External Nvidia GPU for Mac https://support.apple.com/en-us/HT208544 
- Ubuntu image to download https://releases.ubuntu.com/20.04/

### WSL
- https://learn.microsoft.com/en-us/windows/wsl/install
- Enable virtualization for CPU in bios
- wsl --install -d Ubuntu-20.04
- wsl --set-default Ubuntu-20.04
- For setting up your .bashrc https://unix.stackexchange.com/questions/604670/bashrc-syntax-error-near-unexpected-token
- Reboot

#### Verify that your system will work
- Check that nvidia drivers are installed using ```nvidia-smi```, 
- If you haven't installed it, go to Software & Updates >> Additional Drivers and install the recommended NVIDIA driver
- Additional instructions here if that doesn't work https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-20-04-focal-fossa-linux


