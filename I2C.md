## General
The Larix EDU V3 has an I2C bus connecting the [XMC4700](https://www.infineon.com/cms/en/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/32-bit-xmc4000-industrial-microcontroller-arm-cortex-m4/xmc4700/), [DPS422](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps422/?redirId=112427), [IMU (ICM20948)](https://www.invensense.com/products/motion-tracking/9-axis/icm-20948/) and the [Raspberry Pi pin out](https://www.raspberrypi.org/documentation/usage/gpio/). It is possible to use the I2C bus with the [wire library](https://www.arduino.cc/en/Reference/Wire), known as one of the Arduino standard libraries, but it has been adapted for the [Infineon XMC Family](https://www.infineon.com/cms/de/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/). With this library it is also possible to include sensors over the RPI_SDA and RPI_SCL pins into the I2C bus.

## Pin Numbering/Assignment
| Arduino pin number/label | XMC 4700 pin | function |
|------------|--------------|----------|
| 20 | P5.0 | RPI_SDA/DPS310_SDA/IMU_SDA |
| 21 | P5.2 | RPI_SCL/DPS310_CL/IMU_SCL |


## Installation
The adapted wire library for the XMC family is installed simultaneously with the XMC boards during the [installation of the Infineon's XMC Microcontroller with Larix EDU V3 expansion - Package](https://github.com/cherrywalter/LarixEDU_Arduino/wiki/Implementation-in-Arduino-IDE).

## Use
Since the adapted XMC wire library is working like Arduino standard SD library (same syntax) please use [this link](https://www.arduino.cc/en/Reference/Wire) for a detailed description about how to use this library.