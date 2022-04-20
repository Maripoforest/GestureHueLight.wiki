# Hardware Information
The hardware we use includes:

[**Raspberry Pi Model 4B**](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) as platform. 

A very fast embedded system.

[**Philips Hue White Filament Regular A60 LED**](https://www.philips-hue.com/en-au/p/hue-white-filament-1-pack-a60-b22-filament-standard/8719514279117) as controlled device.

Full-wireless controlled light bulb.

[**MLX90640 Thermal Camera**](https://shop.pimoroni.com/products/mlx90640-thermal-camera-breakout) as input device.

32*24 pixels thermal camera, samples at 0.5 - 64 Hz. Camera connection:
<p align="left">
<img src="https://github.com/Maripoforest/GestureHueLight/blob/20-license-haiyang/hardware.svg" width="500" height="500">

**Camera Box**

This is the simulation of the camera part, which can fix the camera on the plane to reduce the wrong judgment caused by hardware movement.
The PCB is fixed on the bottom plate, then the pins are soldered on the PCB, the DuPont wire is connected, and the other end is connected to the Raspberry Pi.
<p align="left">
<img src="https://user-images.githubusercontent.com/54718648/164205056-f7d400b7-a6ca-442f-baf2-93ae15d35e4f.png" width="200" height="200">
<img src="https://user-images.githubusercontent.com/54718648/164205138-be7ddbe1-34d0-41db-a206-33604e547bdb.png" width="200" height="200">
<img src="https://user-images.githubusercontent.com/54718648/164205187-21d6f371-1c66-4fa3-a5e6-1915ffc2aab6.png" width="200" height="200"'>
<img src="https://user-images.githubusercontent.com/54718648/164205249-45065df7-499d-4b8f-a1c3-53e1a37304a9.png" width="200" height="200">

# Software Prerequisite
[**Raspberry Pi OS**](https://www.raspberrypi.com/software/) for the whole application, simple Hue communication functions can be also compiled and run on Ubuntu (Tested on Ubuntu 20.04).

[**cURL**](https://curl.se/) for the HTTPS methods.

**I2C** Protocol for camera data transmission.

[**Qt**](https://www.qt.io/) for sensor UI.

[**cmake**](https://cmake.org/) for build, test and package.

# Work Flow
Pi has very fast processing speed as an embedded system, which our MLX90640 camera is connected with via I2C bus. The camera, in default mode, works at 4Hz sampling rate. We use event driven methods for the camera driver, after mlx90640->start(), everything initializes, and will start the mlx90640->run() loop, once the data of a full frame is collected in run(), the Qt callBack mywidget->hasValue(float*) will be triggered.

In Qt event hasValue(float*), the object in the MLX90640 camera will be checked if it is a human part object by detecting if the temperature is between 30-40 Celsius degrees, than we do some pixel math and position calculation of the object to see if it is a controlling signal, note that no machine learning is used during the gesture recognition. 

If a controlling signal is confirmed, then a new thread of Hue json HTTP command will be allocated to control the Hue bulb wirelessly.

