## OpenGL Hardware Acceleration Guide to Virtual Machines

#### MAKE SURE 3D ACCELERATION IS ENABLED

Gazebo - Main Problem - Needs a downgraded version of OpenGL(~2.1) to run.
Webots - Needs OpenGL version 3.2 or greater to run.
rviz - Needs modification to environment OpenGL variables to run.

#### How to check OpenGL version:
Type into terminal: glxinfo | grep "OpenGL version"

#### To set up Rviz environmental variables (ONE TIME ONLY)
Type into terminal:
echo "export LIBGL_ALWAYS_INDIRECT=" >> ~/.bashrc
echo "export LIBGL_ALWAYS_SOFTWARE=" >> ~/.bashrc

#### To set up Webots (ONE TIME ONLY)
Type into terminal:
echo "export SVGA_VGPU10=1" >> ~/.bashrc

#### If you want to run Gazebo, everytime you launch it you need to type this command into the same terminal it is launched from:
export SVGA_VGPU10=0

This should downgrade your OpenGL version to ~2.1 so that Gazebo does not crash after launching


Virtual Machines live on (hopefully) :)