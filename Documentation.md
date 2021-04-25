

# Immersive Light Field

## Table of Contents
* [Description](#description)

* [Components](#components)

* [Image Capturing](#image-capturing)

     * [Unreal Engine](#unreal-engine)

     * [Physical Cameras](#physical-cameras)

* [Image Processing](#image-processing)

     * [Facebook360](#facebook360)

     * [Fyusion Local Light Field Fusion](#fyusion-local-light-field-fusion)

     * [Stereo Magnification](#stereo-magnification)

* [Web Viewer](#web-viewer)

* [Images for Viewer](#images-for-viewer)

* [Resources](#resources)


## Description
For this project, we have created an immersive light field using two input images. We are able to look around in a scene from synthetic viewing angles created by stacking transparent layers. While we captured several scenes with various textures and details, we had a particular interest in observing the behavior of reflective and transparent surfaces.

## Components
There are two main components to this project - image capturing and image processing. Our final image capturing setup involves five raspberry pi cameras that capture images simultaneously. The image processing involved a variety of components, repositories, and trial and error that will be touched more upon later.

TODO: expand upon this

More UI based components include the web viewer for the images and the project overview webpage.

Project Overview: https://sarahlester.xyz/project.html

## Image Capturing

### Unreal Engine

The first thing that we needed to do was to capture images so that we could process them.

Repository: https://github.com/drury-apollo/unreal-scene

In order to use this, install Unreal Engine, clone this repository, and run the code. There are more instructions in the README of the repository.

### Physical Cameras

We chose to switch to a physical camera rig to more easily have realistic lighting and materials within the shots produced. This rig involved five raspberry pi cameras that would take images simultaneously.

These cameras are mounted on a fully 3d printed frame. Files for the mounting hardware: https://www.tinkercad.com/things/1pthrph8PLP-cameraclip https://www.tinkercad.com/things/fmsng73f2aj-sizzling-elzing

We used the 3DU repository for simultaneous image capturing (you may need to ask for permission to get access to this): https://github.com/MCS-Drury/3DU

## Image Processing

### Facebook360

This is the main academic paper that we based our research on: https://storage.googleapis.com/immersive-lf-video-siggraph2020/ImmersiveLightFieldVideoWithALayeredMeshRepresentation.pdf

It goes more in-depth into how they went about creating a camera rig and using those images captured to create a layered-mesh representation of the images.

In order the estimate the depth of objects within a scene, we first used this Facebook360 repository: https://facebook.github.io/facebook360_dep/

TODO: Information about setup?

### Fyusion Local Light Field Fusion

This has a tensorflow implementation to create new view synthesis using sparse input images.

Link to repository: https://bmild.github.io/llff/

TODO: more information about this

### Stereo Magnification
Link to repository: https://github.com/google/stereo-magnification

TODO: more information

## Web Viewer

The next order of business was to create a web viewer for the images.

Complex and Simple viewer from people that wrote the original paper: https://github.com/augmentedperception/deepviewvideo

Single View MPI: https://single-view-mpi.github.io/

Viewer Example: https://single-view-mpi.github.io/view.html?i=7

TODO: More in-depth

## Images for Viewer

Considered using Facebook360, but realized that the output for that code is a video. Instead of having a video, it would be better to have multiple layers for the image so that we can stack those image layers to create a “moving” image.

TODO: More in-depth

## Resources 

[Project Overview Website](https://sarahlester.xyz/project.html)

[Unreal Camera Capturing](https://github.com/drury-apollo/unreal-scene)

[3DU](https://github.com/MCS-Drury/3DU)

[Original Paper](https://storage.googleapis.com/immersive-lf-video-siggraph2020/ImmersiveLightFieldVideoWithALayeredMeshRepresentation.pdf)

[Facebook360](https://facebook.github.io/facebook360_dep/)

[Fyusion/LLFF](https://bmild.github.io/llff/)

[Stereo Magnification](https://github.com/google/stereo-magnification)

[Viewer Example Code](https://github.com/augmentedperception/deepviewvideo)

[Single View MPI Viewer Overview](https://single-view-mpi.github.io/)

[Live Viewer Link](https://drury-apollo.github.io/)

[Our Viewer Repository](https://github.com/drury-apollo/MPI_Viewer)
