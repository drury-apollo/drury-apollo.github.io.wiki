## Unreal Engine

The first thing that we needed to do was to capture images so that we could process them.

Repository: https://github.com/drury-apollo/unreal-scene

In order to use this, install Unreal Engine, clone this repository, and run the code. There are more instructions in the README of the repository.

## Physical Cameras

We chose to switch to a physical camera rig to more easily have realistic lighting and materials within the shots produced. This rig involved five raspberry pi cameras that would take images simultaneously.

These cameras are mounted on a fully 3d printed frame. Files for the mounting hardware: https://www.tinkercad.com/things/1pthrph8PLP-cameraclip https://www.tinkercad.com/things/fmsng73f2aj-sizzling-elzing

You can used the 3DU repository for simultaneous image capturing (you may need to ask for permission to get access to this): https://github.com/MCS-Drury/3DU

However, for stationary objects you can also capture images asynchronously which is much easier to set up. 
1. To do this you can fallow the instruction here to ssh into the raspberry pi using these instructions:
https://www.raspberrypi.org/documentation/remote-access/ssh/
2. Set up a raspberry pi for taking pictures: 
https://www.raspberrypi.org/documentation/configuration/camera.md
3. And take pictures using this command:
https://www.raspberrypi.org/documentation/usage/camera/raspicam/raspistill.md
