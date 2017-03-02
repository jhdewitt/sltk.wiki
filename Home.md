Welcome to the sltk wiki!

This wiki is intended to serve as a reference for sltk operation and general structured light theory.

# Structured Light Basics

A primary goal of structured light scanning is to calculate the dense correspondence between camera pixels and output pixels. By displaying black and white patterns to signal 0 and 1 at each pixel, a flat panel display or projector can simply "speak in binary" the coordinates to the camera. Multiple patterns are shown to signal each bit of the per-pixel address code (e.g. output pixel x address equals decimal 10 -> binary 1010 so white-black-white-black is displayed at that output device pixel to get the x address). The process of decoding images of displayed black-white patterns is executed as a simple rule for all camera pixels (was pixel bright or not).

Binary gray code structured light scanning involves displaying, capturing, and parsing sequences of black and white patterns. Uses include camera lens calibration and 3D point cloud reconstruction. By displaying specific patterns (on a display or projector) and capturing images of them, it is possible to calculate the correspondence between camera pixels and outut device pixels. More details available at https://en.wikipedia.org/wiki/Correspondence_problem https://en.wikipedia.org/wiki/Structured_Light_3D_Scanner

A very common thing encountered when dealing with stereo cameras and 3D is the correspondence problem. If you've got two cameras pointed at something, how can you figure out which pixel in the left camera corresponds to which pixel in the right camera? A common approach is to identify matching patterns between the images from each camera. With that goal in mind, structured light is the idea of switching from input-only (two cameras in stereo) to output-input (e.g. projector and camera in stereo). In the case of two cameras, the goal is to identify pairs of rays from each camera that intersect in real life (e.g. left camera pixel (30,68) corresponds with right camera pixel (65,44)). With a projector and a camera, it's possible to use the projector to "speak in binary" each ray's address to the camera in successive patterns, and solve the correspondence problem.

WIP