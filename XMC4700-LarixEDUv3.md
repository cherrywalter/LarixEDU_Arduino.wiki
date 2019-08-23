## General
The LarixEDU V3 is a Microcontrollerboard based on the [Infineon XMC4700](https://www.infineon.com/cms/en/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/32-bit-xmc4000-industrial-microcontroller-arm-cortex-m4/xmc4700/), developed in cooperation with [MCI Innsbruck](https://www.mci.edu/de/).
Its main purpose is to act as an educational multicopter flightcontroller for universities and schools.
It should make the complex world of flightcontroller programming and using a lot easier to understand and teach.
For this reason the needed periphery for a educational flightcontrollerboard is already on board:
* Internal Measurement Unit ([ICM-20948](https://www.invensense.com/products/motion-tracking/9-axis/icm-20948/))
* Digital barometric air pressure and temperature sensor ([DPS310](https://www.infineon.com/cms/de/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps310/))
* 4 PWM outputs for electronic speed controllers (ESC) 
* 4in1 ESC connector (6 or 4 Pin)
* microSD card connector
* CAN interface
* 2x Connector for [Raspberry Pi](https://www.raspberrypi.org/) with up to 9W power output to supply even a [Raspberry Pi B3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
* 2x USB connector (1x debug, 1x for USB periphery)
* 4 pin DAC/ADC
* 4 pin RC connector
* 10 pin debug pinout
* solder pads to set power for [Raspberry Pi](https://www.raspberrypi.org/) continuous or switched

## Microcontroller Board
For a more detailed library help/description please have a look at the library pages, listet on the sideboard.

| Peripheral | Aviable in Arduino | Library Available | Part in Schematic |
|------------|-------------------|--------------------|----------------|
| ICM-20948  | yes | [External Library](https://github.com/dtornqvist/icm-20948-arduino-library) |U6 |
| DPS310 | yes | [Infineon DPS310 Arduino Library](https://github.com/Infineon/DPS310-Pressure-Sensor) | U7 |
| PWM outputs | yes | [Arduino analogWrite()](https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite/)| P2.2-P2.5 |
| 4 in 1 ESC (4 pin) | no | no | P11 (ESC 4in1) |
| 4 in 1 ESC (6 pin) | no | no | P10 (ESC 4in1)|
| microSD card connector | yes | [Arduino Standard SD Library](https://www.arduino.cc/en/Reference/SD) | X1 (MicroSD) |
| CAN Interface| no | no | U4 |
| Raspberry Pi connector | no | no | P16 (RPI1) |
| debug USB | used for programming Larix EDU V3| no | DEBUG |
| USB | no | no | USB |
| 4 pin DAC/ADC | no | no | P12 (DAC/ADC) |
| 4 pin RC connector | no | no | P7 (RC) |
| 10 pin debug output | no | no | P3 (debug) |
| solder pads for Raspberry Pi power | yes | not needed | J2 |

<p float="middle">
  <img src="https://raw.githubusercontent.com/wiki/cherrywalter/LarixEDU_Arduino/pictures/EDU_V3_Pictures/EDUV3_TOP.jpg" width="350" />
  <img src="https://raw.githubusercontent.com/wiki/cherrywalter/LarixEDU_Arduino/pictures/EDU_V3_Pictures/EDUV3_BOT.JPG" width="350" /> 
</p>
 
*Larix EDU V3 top- and bottomside rendering*

## Tipps and Tricks
* The jumper J2 is needed to supply the Raspberry Pi with power. Also the connector as it is just works when to of the jumper pins are connected. There are two ways to use the Jumper:
  * connect pin 1 and 2 for continuous supply of the Raspberry Pi connector
  * connect pin 2 and 3 to switch on the supply Raspberry Pi connector with setting Pin 15 in the Arduino IDE on "HIGH"
* To use interrupt functions in the Arduino IDE use "attachInterrupt(digitalPinToInterrupt(p), InterruptServiceRoutine,pinStateChange). Also the pin muste be filled in the ArduinoConfig.h to be assigned as an digital pin which is capable to be an interrupt pin.