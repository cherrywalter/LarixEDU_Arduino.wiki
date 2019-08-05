## General
The LarixEDU V3 is a Microcontrollerboard based on the [Infineon XMC4700](https://www.infineon.com/cms/en/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/32-bit-xmc4000-industrial-microcontroller-arm-cortex-m4/xmc4700/), developed in cooperation with [MCI Innsbruck](https://www.mci.edu/de/).
Its main purpose is to act as an educational multicopter flightcontroller for universities and schools.
It should make the complex world of flightcontroller programming and using a lot easier to understand and teach.
For this reason the needed periphery for a educational flightcontrollerboard is already on board:
* Internal Measurement Unit (IMU)
* Digital barometric air pressure and temperature sensor ([DPS422](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps422/))
* 4 PWM outputs for Electronic speed controllers (ESC) 
* 4in1 ESC connector (6 Pin) (4 pin connector can be soldered on the lower surface)
* SD Card Connector
* CAN interface
* 2x Connector for [Raspberry Pi](https://www.raspberrypi.org/) with up to 9W power output to supply even a [Raspberry Pi B3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
* 2x Usb connector (1x Debug, 1x for USB Periphery)
* Solder pads to set power for [Raspberry Pi](https://www.raspberrypi.org/) continuous or switched
* Remote control 4 Pin connector can be soldered on top side
* 4 Pin ADC/DAC can be soldered on lower side
* 6 Pin ADC/DAC or RC pinout
* 10 pin Debug pinout

## Microcontroller Board
| Peripheral | Library available | Aviable in Arduino | Part in schematic|
|------------|-------------------|--------------------|----------------|
| IMU | No | No |U6 |
| DPS422 | No | No | U7 |
| PWM Outputs | No | No | P2.2-P2.5 |
| CAN Interface| No | No | U4 |
| Micro SD-Card Connector | Arduino Standard Library | Yes | X1 |

<p float="left">
  <img src="https://raw.githubusercontent.com/wiki/cherrywalter/LarixEDU_Arduino/pictures/EDU_V3_Pictures/EDUV3_TOP.jpg" width="350" />
  <img src="https://raw.githubusercontent.com/wiki/cherrywalter/LarixEDU_Arduino/pictures/EDU_V3_Pictures/EDUV3_BOT.JPG" width="350" /> 
</p>
 
*Larix EDU V3 topside rendering*