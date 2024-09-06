### XRDP
#### For both computers
1. Run `sudo apt install xrdp -y`
2. Confirm with `sudo systemctl status xrdp` if not running then `sudo systemctl start xrdp`
3. Open firewall `sudo ufw allow 3389`

#### For main pc
1. Install remina `sudo apt install remmina` 

![img.png](assets/img2.png)

2. Input the other device ip enter username and password

![img.png](assets/img.png)

3. Add a quick connect. Input ip, username, password, and select client res

![img.png](assets/img3.png)
