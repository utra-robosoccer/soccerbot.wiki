related issue: https://github.com/utra-robosoccer/soccerbot/issues/218
all of this could probably be dockerized!

Step 1:
- download this fork locally and add utility to Fusion360 https://github.com/SpaceMaster85/fusion2urdf
- this utility will generate URDF and stl files from your Fusion model
- best practice: 
  - keep components that are rigidly attached in separate assembly file, then in main assembly file use the subassemblies. The main assembly will have mostly rotational joints, the utility will only pick up the rotational joints while others will be ignored, which is good because we want less joints in our final urdf
  - add hand markers (small rectangular prisms) at the end of the hand
  - make sure bez is facing x direction
  - origin should be in the middle of torso, y axis going through the arms
  - the order of links matters! run pybullet pytest to see in what order pybullet is reading the links. That's what the control code expects. If it's not done in fusion, then the links have to be manually moved around in the URDF file
- You need to generate project in Meters (m) and Millimeters (mm). m is needed for the urdf files, Take the smaller files needed for stl files

Step 2:
- the generated collision mesh are complex
- to simplify we can use this script: https://github.com/bit-bots/simplify_urdf_collision
- the collision will be approximated to a box which will run much faster in simulation
- the script will output URDF file with modified bounding boxes
- `python3 simplify_urdf_collision/src/simplify_urdf_collision/simplify.py -r soccerbot/bez2_description/urdf/bez2.urdf soccerbot/bez2_description/urdf/bez2_simple.urdf`

Step 3:
- simpify STL files so that simulation can render robot faster
- use open3d for that: http://www.open3d.org/docs/release/getting_started.html
- can also use this: https://github.com/MyMiniFactory/Fast-Quadric-Mesh-Simplification

Step 4:
- generate proto model
- use: https://github.com/cyberbotics/urdf2webots
- command `python3 -m urdf2webots.importer --input=bez2_description/urdf/bez2_simple.urdf --output=bez2_description/urdf/Bez2.proto`

Step 5:
- After running automation script some manual steps still need to be done in proto file (we should write scripts for this)
- add pressure sensor on the feet
- add imu sensor
- add camera sensor
- add motor parameters (torque, speed)
- add jersey colors and numbers based on the team we are playing
- specify joint limits (is this optional?)