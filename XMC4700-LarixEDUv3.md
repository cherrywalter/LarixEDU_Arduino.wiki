## General
The LarixEDU V3 is a Microcontrollerboard based on the [Infineon XMC4700](https://www.infineon.com/cms/en/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/32-bit-xmc4000-industrial-microcontroller-arm-cortex-m4/xmc4700/), developed in cooperation with [MCI Innsbruck](https://www.mci.edu/de/).
Its main purpose is to act as an educational multicopter flightcontroller for universities and schools.
It should make the complex world of flightcontroller programming and using a lot easier to understand and teach.
For this reason the needed periphery for a educational flightcontrollerboard is already on board:
* Internal Measurement Unit (IMU)

* Digital barometric air pressure and temperature sensor ([DPS422](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps422/))
* 4 PWM outputs for Electronic Speed Controllers (ESC) 
* 4in1 ESC connector (6 Pin) (4 pin connector can be soldered on the lower surface)
* 2x Connector for [Raspberry Pi](https://www.raspberrypi.org/) with up to 9W power output to supply even a [Raspberry Pi B3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
* Solder pads to set power for [Raspberry Pi](https://www.raspberrypi.org/) continuous or switched
* SD Card Connector
* CAN interface

## Microcontroller Board
| Peripheral | Library available | Part in scematic|
|------------|-------------------|-----------------|
| CAN interface| No | U4 |
| IMU | No | U6 |
<img src="https://raw.githubusercontent.com/wiki/cherrywalter/LarixEDU_Arduino/pictures/EDUV3.jpg" width="600"> 
