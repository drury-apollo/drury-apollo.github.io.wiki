The next order of business was to create a web viewer to immersively view 2D images from different perspectives. The Multiplane Image (MPI) Viewer is a simple web viewer to showcase the effectiveness of immersive light field algorithms on objects with various textures and details. 

The Viewer Includes:

- Image Navigation for viewing different scenes
- Layers at the bottom of the screen representing the transparent depth layers of each scene
- Movement and Image Control with static and dynamic grid options
- Option to see depth map
- Amount of time it originally took to render the scene

You can see the viewer in action here: https://drury-apollo.github.io/

Hover your mouse over the viewer to see how the scene would look from different perspectives.

Complex and Simple viewer from people that wrote the original paper: https://github.com/augmentedperception/deepviewvideo

Single View MPI Example: https://single-view-mpi.github.io/

Viewer Example: https://single-view-mpi.github.io/view.html?i=7

## Analysis of Viewer Effectiveness
Rather than the goal of making the most effective viewer, our focus was more on looking at how modern MPI implementations work with different types of objects and textures. This allows us to push these technologies to their limits and see where they need to be improved. Here is what we found:

### Solid Objects
We found that these types of objects worked the best, and while there were some occasional hiccups, this caused no serious issues.

### Reflections/Transparent Surfaces
This works occasionally. An issue that we ran into is that reflections can end up appearing past the edge of the reflective surface. 

### Semi-Transparent Surfaces
This usually caused problems. The semi-transparent nature of these surfaces caused them to not always get placed in the correct depth layer.

### Farther objects
This usually caused problems. The viewer would erroneously assign some farther locations as outside the depth range so they were not accounted for when changing perspectives.  

## Images for Viewer

Considered using Facebook360, but realized that the output for that code is a video. Instead of having a video, it would be better to have multiple layers for the image so that we can stack those image layers to create a “moving” image.
