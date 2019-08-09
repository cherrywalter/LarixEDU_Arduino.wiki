## General

The [DPS422](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps422/?redirId=112427) is a miniaturized digital barometric air pressure and temperature sensor with high accuracy and low current consumption developed by [Infineon Technologies AG](https://www.infineon.com/). It is capable of I2C or SPI to connect it to an microcontroller. Further details can be found in the Datasheet under [this Infineon webpage](https://www.infineon.com/dgdl/Infineon-DPS422-DS-v01_03-EN.pdf?fileId=5546d46264fee02f01650249502c1ddf). On the Larix EDU V3 it is connected via an I2C bus with the XMC4700. To access the sensor we use the [Arduino library published on an Infineon GitHub](https://github.com/Infineon/DPS422-Library-Arduino).



## Pin Numbering/Assignment
The following pins correspond to the DPS422:

| Arduino pin number/label | XMC 4700 pin | function |
|------------|--------------|----------|
| 20 | P5.0 | DSP422_SDA |
| 21 | P5.2 | DSP422_SCL |
| 35 | P2.6 | DPS422_INT |

The pin 35 can be used as interrrupt pin but has yet not been tested.

## Installation
To install it simply download the library (as .zip) from the [Infineon GitHub for the DPS422 Arduino implementation](https://github.com/Infineon/DPS422-Library-Arduino) or use [this download link](https://github.com/Infineon/DPS422-Library-Arduino/archive/master.zip).

After this add the library clicking Sketch->Include Library->Add .ZIP Library...  in your Arduino IDE and selecting the downloaded .zip library file. After this a short Message "Library added to your libraries. Check 'include library' menu" appears at the left corner above the black output area in your Arduino IDE.

## Use
The library is located in ` C:\Users\%CurrentUser%\AppData\Local\Arduino15\packages\Infineon\hardware\arm\0.1.0\libraries\Wire `. The folder` C:\Users\%CurrentUser%\AppData\Local\Arduino15\packages\Infineon\hardware\arm\0.1.0\libraries\Wire\src\utility ` contains all relevant settings regarding the pins of the XMC4700, which are used for I2C. If you want to use more than one I2C connection you can also use Wire1 as object for the connection. But since just one I2C bus is connected to the XMC4700 it is not necessary.



## Examples