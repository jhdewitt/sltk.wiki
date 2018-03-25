Structured light scanning might seem daunting at first, but worry not!

The cost of parts have dropped significantly in recent years, and they are generally straightforward to source.

### Essential structured light scanning hardware:
* camera
* digital projector
* computer
* flatscreen display `optional`
* mounting hardware
* turntable `optional`
* flat board
* printer

### This project has been used with the following hardware:
* Raspberry Pi camera 8MP [[adafruit link]](https://www.adafruit.com/product/3099)
* Sony MP-CL1 laser projector [[amazon link]](https://www.amazon.com/dp/B01LXRSGSV/)
* Raspberry Pi 3b+ computer [[adafruit link]](https://www.adafruit.com/product/3775)
* some 1080p LCD TV (calibration step only)
* camera mount rail [[amazon link]](https://www.amazon.com/dp/B000KNNRHA/)
* 2x pedco ball socket [[amazon link]](https://www.amazon.com/gp/product/B004HK0RXY/)
* RAM-PRO 10-inch turntable lazy susan [[amazon link]](https://www.amazon.com/dp/B0195KSR6Y/)
* some small glass rectangle from home depot (~8"x10")
* some HP black/white laser printer

The specific parts mentioned above are not strictly necessary; camera, projector, computer all have wiggle room.

### Notes on part selection

The `camera` input is handled by software called mjpeg-streamer. This software is compatible with raspberry pi camera as well as other types of cameras. For development, mjpeg-streamer was only tested with raspberry pi type camera. More resolution = more output points.

The laser `projector` above is ideal for scanning use because it has very deep depth of field. There's no focus knob because the laser image is sharp over a large distance range. This property ensures the structured light patterns appear crisp on the object/environment. Any DLP/LCD projector should work just fine, but be warned of challenges associated with depth of field. More resolution, more depth of field = more output points.

Raspberry pi B+ `computer` or equivalent model is ideal for scanning use because it is very small, widely available, cheap, and has a very strong support community online for bumps in the road.


# Assembly

# Camera-projector unit
Priority number one is **ensuring that your camera and projector are absolutely as rigid as possible with respect to each other**.

Whatever hardware you use, if the camera or projector slip, the output results will suffer.

Place camera and projector side by side such that they will point at the same object. Their fields of view should have significant overlap.

# Calibration object

The lenses in whatever camera/projector combination you use will likely have imperfections. To mitigate this, it's necessary to take some pictures of a known object in order to characterize what the optics are doing. OpenCV calls for bog-standard flat chessboard patterns; printing this pattern on paper and mounting it on a rigid flat surface will suffice.

# Software setup

`extremely WIP`
OS is assumed to be raspbian on raspi.
Need to install:
opencv
liblo
SDL ...