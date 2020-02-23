Our robots are configured to be connected to our Robosoccer router. You can easily ssh into them to launch files or configure the robot.

### first connect to Robosoccer router
go to your internet settings and look for Robosoccer network. Ask your lead for the password.

### finding IP address
use following command to find the ip addresses of hosts connected on Robosoccer network
```
nmap -sP 192.168.0.*
```

### ssh into desired computer
from the above output you will get computer name and it's ip address. You can ssh into it by typing following command
```
ssh <computer_name>@<ip_address>
```
example:
```
ssh robot1@192.168.0.120
```
You will be prompted to enter computers password. Ask your lead for credentials.