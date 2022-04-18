# Hardware Information
The hardware we use includes:

[**Raspberry Pi Model 4B**](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) as platform. 

A very fast embedded system.

[**Philips Hue White Filament Regular A60 LED**](https://www.philips-hue.com/en-au/p/hue-white-filament-1-pack-a60-b22-filament-standard/8719514279117) as controlled device.

Full-wireless controlled light bulb.

[**MLX90640 Thermal Camera**](https://shop.pimoroni.com/products/mlx90640-thermal-camera-breakout) as input device.

32*24 pixels thermal camera, samples at 0.5 - 64 Hz.

# Software Prerequisite
[**Raspberry Pi OS**](https://www.raspberrypi.com/software/) for the whole application, simple Hue communication functions can be also compiled and run on Ubuntu (Tested on Ubuntu 20.04).

[**cURL**](https://curl.se/) for the HTTPS methods.

**I2C** Protocol for camera data transmission.

[**Qt**](https://www.qt.io/) for sensor UI.

[**cmake**](https://cmake.org/) for build, test and package.

# Work Flow
Pi has very fast processing speed as an embedded system, which our MLX90640 camera is connected with via I2C bus. The camera, in default mode, works at 4Hz sampling rate. We use event driven methods for the camera driver, after mlx90640->start(), everything initializes, and will start the mlx90640->run() loop, once the data of a full frame is collected in run(), the Qt callBack mywidget->hasValue(float*) will be triggered.

In Qt event hasValue(float*), 

