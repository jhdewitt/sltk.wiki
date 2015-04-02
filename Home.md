Welcome to the sltk wiki!

This wiki is intended to serve as a reference for sltk operation and general structured light theory.

A very common thing encountered when dealing with stereo cameras and 3D is the correspondence problem. If you've got two cameras pointed at something, how can you figure out which pixel in the left camera corresponds to which pixel in the right camera? A common approach is to identify matching patterns between the images from each camera. With that goal in mind, structured light is the idea of switching from input-only (two cameras in stereo) to output-input (e.g. projector and camera in stereo). In the case of two cameras, the goal is to identify pairs of rays from each camera that intersect in real life (e.g. left camera pixel (30,68) corresponds with right camera pixel (65,44)). With a projector and a camera, it's possible to use the projector to "speak in binary" each ray's address to the camera in successive patterns, and solve the correspondence problem.

WIP