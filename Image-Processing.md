## Facebook360

This is the main academic paper that we based our research on: https://storage.googleapis.com/immersive-lf-video-siggraph2020/ImmersiveLightFieldVideoWithALayeredMeshRepresentation.pdf

It goes more in-depth into how they went about creating a camera rig and using those images captured to create a layered-mesh representation of the images.

In order the estimate the depth of objects within a scene, we first used this Facebook360 repository: https://facebook.github.io/facebook360_dep/

TODO: Information about setup?

## Fyusion Local Light Field Fusion

This has a tensorflow implementation to create new view synthesis using sparse input images. 

Link to repository: https://bmild.github.io/llff/


## Stereo Magnification

This is the main repository that we ended up using to process the images. We ran this within Google Colab code blocks.

Demo: https://www.youtube.com/watch?v=f5iEyC1VCX8

Link to repository: https://github.com/google/stereo-magnification