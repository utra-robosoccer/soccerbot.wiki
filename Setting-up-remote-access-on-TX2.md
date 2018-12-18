To be able to connect to the TX2 without connecting the keyboard, mouse and monitor we need to setup the remote access on the Jetson TX2.

Ubuntu 16.04 has a VNC server running in the background called VINO.
To set it up, follow these steps:

... [Pics]


gsettings ... vino ... disable
Note that since the type of encryption that VINO uses has limited support, we need to disable the encryption so that we can access it using popular VNC viewers such as:
Real VNC
https://www.realvnc.com/en/connect/download/viewer/
Tight VNC

and etc...




Setting the default resolution:

https://devtalk.nvidia.com/default/topic/995621/jetson-tx1/jetson-tx1-desktop-sharing-resolution-problem-without-real-monitor/

File: /etc/X11/xorg.conf 

Section "Screen"
   Identifier    "Default Screen"
   Monitor        "Configured Monitor"
   Device        "Default Device"
   SubSection "Display"
       Depth    24
       Virtual 1920 1080
   EndSubSection
EndSection


Deleting the compiz stuff if no docker nor dash shows up?
--------------------------------------------------------------
Method 2 - Using x11vnc

http://c-nergy.be/blog/?p=8984