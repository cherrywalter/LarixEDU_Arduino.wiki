## General
The LarixEDU V3 is a Microcontrollerboard based on the [Infineon XMC4700](https://www.infineon.com/cms/en/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/32-bit-xmc4000-industrial-microcontroller-arm-cortex-m4/xmc4700/), developed in cooperation with [MCI Innsbruck](https://www.mci.edu/de/).
Its main purpose is to act as an educational multicopter flightcontroller for universities and schools.
It should make the complex world of flightcontroller programming and using a lot easier to understand and teach.
For this reason the needed periphery for a educational flightcontrollerboard is already on board:
* Internal Measurement Unit ([ICM-20948](https://www.invensense.com/products/motion-tracking/9-axis/icm-20948/))
* Digital barometric air pressure and temperature sensor ([DPS422](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps422/))
* 4 PWM outputs for electronic speed controllers (ESC) 
* 4in1 ESC connector (6 or 4 Pin)
* SD card connector
* CAN interface
* 2x Connector for [Raspberry Pi](https://www.raspberrypi.org/) with up to 9W power output to supply even a [Raspberry Pi B3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
* 2x USB connector (1x debug, 1x for USB periphery)
* Solder pads to set power for [Raspberry Pi](https://www.raspberrypi.org/) continuous or switched
* Remote control 4 Pin connector can be soldered on top side
* 6 or 4 pin ADC/DAC or RC pinout
* 10 pin debug pinout

## Microcontroller Board
| Peripheral | Aviable in Arduino | Library Available | Part in Schematic |
|------------|-------------------|--------------------|----------------|
| ICM-20948  | No | No |U6 |
| DPS422 | No | No | U7 |
| PWM Outputs | No | No | P2.2-P2.5 |
| CAN Interface| No | No | U4 |
| Micro SD-Card Connector | Yes | Arduino Standard Library | X1 |
| Raspberry Pi connector | No | No | P16 (RPI1) |
| debug USB | used for 

<p float="middle">
  <img src="https://raw.githubusercontent.com/wiki/cherrywalter/LarixEDU_Arduino/pictures/EDU_V3_Pictures/EDUV3_TOP.jpg" width="350" />
  <img src="https://raw.githubusercontent.com/wiki/cherrywalter/LarixEDU_Arduino/pictures/EDU_V3_Pictures/EDUV3_BOT.JPG" width="350" /> 
</p>
 
*Larix EDU V3 top- and bottomside rendering*