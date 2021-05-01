## Overview
For this project, we have created an immersive light field using two input images. We are able to look around in a scene from synthetic viewing angles created by stacking transparent layers. While we captured several scenes with various textures and details, we had a particular interest in observing the behavior of reflective and transparent surfaces.

This is the main academic paper we were provided to base our research on: https://storage.googleapis.com/immersive-lf-video-siggraph2020/ImmersiveLightFieldVideoWithALayeredMeshRepresentation.pdf

## Components
There are two main components to this project - image capturing and image processing. Our final image capturing setup involves five raspberry pi cameras that capture images simultaneously. The image processing involved a variety of components, repositories, and trial and error that will be touched more upon later.

More UI based components include the web viewer for the images and the project overview webpage.

Project Overview: https://sarahlester.xyz/project.html

## Pipeline
There were four main steps to our process. 
1. Gather images
2. View interpolation - Interpolate 32 new images with alpha channels
3. Upload to MPI Viewer - Combine 32 images for an immersive viewing experience
4. Analyze scenes - Analysis of the efficacy of modern MPI implementations on various scenes