To be able to connect to the TX2 without connecting the keyboard, mouse and monitor we need to setup the remote access on the Jetson TX2.

The common step is to fix the resolution of the screen when no monitor is attached to the TX2 to avoid the default resolution of 640x480.

Source: https://devtalk.nvidia.com/default/topic/995621/jetson-tx1/jetson-tx1-desktop-sharing-resolution-problem-without-real-monitor/

Edit the file /etc/X11/xorg.conf by adding the following section to it:
```
Section "Screen"

   Identifier    "Default Screen"

   Monitor        "Configured Monitor"

   Device        "Default Device"

   SubSection "Display"

       Depth    24

       Virtual 1920 1080

   EndSubSection

EndSection
```


Method 1: Using VINO
--------------------------------------------------------------

Ubuntu 16.04 has a VNC server running in the background called VINO.
To set it up, follow these steps mentioned in this link:
https://websiteforstudents.com/access-ubuntu-18-04-lts-beta-desktop-via-vnc-from-windows-machines/

Note that since the type of encryption that VINO uses has limited support, we need to disable the encryption so that we can access it using popular VNC viewers such as:
Real VNC:
https://www.realvnc.com/en/connect/download/viewer/

and etc...

Deleting the .compiz and .config stuff in the home directory through terminal (try Ctrl + Alt + F1) if no docker nor dash shows up?

Method 2: Using x11vnc (Recommended)
--------------------------------------------------------------
Run the bash script that can be found in the link below:

http://c-nergy.be/blog/?p=8984