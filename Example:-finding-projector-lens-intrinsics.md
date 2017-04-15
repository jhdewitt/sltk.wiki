This document is intended to serve as reference for how to calibrate a projector lens. The motivation of this process is to be able to map each 2D projector pixel in the image plane to a 3D vector in a projector-centered coordinate system. In this example, the desired data is the following intrinsic calibration parameters:

* 3x3 projector matrix
* 5x1 projector distortion coefficients
* 2x1 projector pixel resolution

These pieces of data together can relate projector pixels with the 3D real world light rays that they come out as. The projector is effectively an "inverted camera", and OpenCV's pinhole camera calibration model is used.

### Setup ###

A flat chess pattern is needed as a calibration object. The expected setup is a camera and a projector mounted in a stereo configuration. The camera and projector should be pointed such that their fields of view cover the chess pattern entirely, as well as overlap with one another.

### Programs used ###

* chess_gen
* sldisp
* guppy_cap
* slcrunch
* slcalibrate

### Procedure ###

1. Run sldisp, drag output window to projector display and press 'f' to enable fullscreen. Adjust focus as needed.
2. Run guppy_cap and confirm camera/projector framing. Try to maximize overlap of projector and camera fields of view. Adjust focus as needed.
3. Press return in guppy_cap to start capture sequence.
4. Reposition calibration pattern.
5. Repeat steps 3-4 until you've collected enough viewpoints of the calibration pattern. 10 or more is probably good.
6. Convert the image sequences of the chess calibration object into camera-chess-projector point correspondence data using slcrunch.
7. Create a list of correspondence files to use for calibration with list_create.
8. Pass list of correspondence data to slcalibrate to calculate calibration data. Note RMS output.
9. Save calibration_XXXX.yaml to desired destination.