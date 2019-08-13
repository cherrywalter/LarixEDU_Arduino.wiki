## General

The [DPS310](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps310/?redirId=112427) is a miniaturized digital barometric air pressure and temperature sensor with high accuracy and low current consumption developed by [Infineon Technologies AG](https://www.infineon.com/). It is capable of I2C or SPI to connect it to an microcontroller. Further details can be found in the Datasheet under [this Infineon webpage](https://www.infineon.com/dgdl/Infineon-DPS310-DS-v01_00-EN.pdf?fileId=5546d462576f34750157750826c42242). On the Larix EDU V3 it is connected via an I2C bus with the XMC4700.


## Pin Numbering/Assignment
The following pins correspond to the DPS310:

| Arduino pin number/label | XMC 4700 pin | function |
|------------|--------------|----------|
| 20 | P5.0 | DPS310_SDA |
| 21 | P5.2 | DPS310_SCL |
| 35 | P2.6 | DPS310_INT |

The pin 35 can be used as interrrupt pin but has yet not been tested.

## Installation
To install it simply download the library (as .zip) from the [Infineon GitHub for the DPS310 Arduino implementation](https://github.com/Infineon/DPS310-Pressure-Sensor) or use [this download link](https://github.com/Infineon/DPS310-Pressure-Sensor/archive/dps310.zip).

After this add the libraryby selecting Sketch->Include Library->Add .ZIP Library...  in your Arduino IDE and selecting the downloaded .zip library file. After this a short Message "Library added to your libraries. Check 'include library' menu" appears at the left corner above the black output area in your Arduino IDE.

## Use
The library is located in ` C:\Users\%CurrentUser%\AppData\Local\Arduino15\packages\Infineon\hardware\arm\0.1.0\libraries\Wire `. The folder` C:\Users\%CurrentUser%\AppData\Local\Arduino15\packages\Infineon\hardware\arm\0.1.0\libraries\Wire\src\utility ` contains all relevant settings regarding the pins of the XMC4700, which are used for I2C. If you want to use more than one I2C connection you can also use Wire1 as object for the connection. But since just one I2C bus is connected to the XMC4700 it is not necessary.



## Examples
There are several examples included in the library. They can be accessed after the library is installed.
The following examples are known to work "out of the box":
* i2c_command
* i2c_background
*

**Important:** Only the I2C examples will work since the sensor is not connected via SPI.