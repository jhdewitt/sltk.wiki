This document is intended as a reference on how to calibrate a camera lens using programs in sltk.

Lens calibration involves displaying sequences of black and white patterns on e.g. an LCD monitor, capturing images of each displayed pattern with the camera, and processing each sequence of captured images into camera-display correspondence data. Ideally, a secondary monitor can be used to display structured light patterns so that the camera live view may be observed on the main monitor.

If everything goes well, the intermediate output will be data saying "monitor pixel (102,600) was seen at camera pixel (231,402)" for many pairs of points, which will be passed to slcalibrate to calculate camera calibration (camera matrix, distortion,..). The monitor is the calibration object, and the pixel pitch is the distance from feature to feature.

Programs used for camera calibration:

1. sldisp
2. guppy_cap
3. slcrunch
4. slcalibrate

Procedure:

1. Launch sldisp, drag window to output display, and press 'f' to enable fullscreen output.
2. Launch guppy_cap, use live camera view to focus camera on flatscreen monitor. Try to fill as much of the camera's field of view with the display as possible.
3. Press the return key in guppy_cap to initiate a capture sequence.
4. Reposition the monitor relative to the camera, ideally avoiding adjustments to focus.
5. Repeat steps 3-4 until enough views have been captured (in practice, 4-5 with large variation in angle provide good results)
6. Run slcrunch on each sequence file list (cap_XX/list.yaml) to get correspondence output files (slscan_XXXX.yaml).
7. Run list_creator to generate a list (chesslist.yaml) of correspondence files to be used for calibration.
8. Run slcalibrate using the list of correspondence data (chesslist.yaml).
9. Save calibration_XXXX.yaml to desired location.

Notes:

When running slcrunch for camera calibration, it's best to use the -st <subsample_type> and -sf <subsample_factor> options to subsample the correspondence data. Calibration can take extremely long with no subsampling. Example arguments: "-st point -sf 32" or "-st grid -sf 64". The below images show visualizations (-vis option) of some correspondence data using grid subsampling:
![img-00](https://dl.dropboxusercontent.com/u/2709615/sltk/slscan_0000_x.png)
![img-01](https://dl.dropboxusercontent.com/u/2709615/sltk/slscan_0001_x.png)
![img-02](https://dl.dropboxusercontent.com/u/2709615/sltk/slscan_0002_x.png)
![img-03](https://dl.dropboxusercontent.com/u/2709615/sltk/slscan_0003_x.png)
![img-04](https://dl.dropboxusercontent.com/u/2709615/sltk/slscan_0004_x.png)

Below are examples of captured images of the highest frequency x and y (respectively) patterns shown on a monitor. Note that at full zoom, each monitor pixel is observed by multiple camera pixels.
![img-sl-00](https://dl.dropboxusercontent.com/u/2709615/sltk/img_0020.jpg)
![img-sl-01](https://dl.dropboxusercontent.com/u/2709615/sltk/img_0042.jpg)