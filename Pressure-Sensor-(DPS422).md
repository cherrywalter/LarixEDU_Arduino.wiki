## General

The [DPS422](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps422/?redirId=112427) is a miniaturized digital barometric air pressure and temperature sensor with high accuracy and low current consumption developed by [Infineon Technologies AG](https://www.infineon.com/). It is capable of I2C or SPI to connect it to an microcontroller. On the Larix EDU V3 it is connected via an I2C bus with the XMC4700. To access the sensor we use the [Arduino library published on an Infineon GitHub](https://github.com/Infineon/DPS422-Library-Arduino).

The Datasheet can be found under this webpage https://www.infineon.com/dgdl/Infineon-DPS422-DS-v01_03-EN.pdf?fileId=5546d46264fee02f01650249502c1ddf or downloaded with this link

[DPS422 Arduino Library](https://www.infineon.com/dgdl/Infineon-DPS422-DS-v01_03-EN.pdf?fileId=5546d46264fee02f01650249502c1ddf)

## Pin connections

## Installation
To install it simply download the library (as .zip) from the [Infineon GitHub](https://github.com/Infineon/DPS422-Library-Arduino) or use this link

[Download DPS422 Arduino Library](https://github.com/Infineon/DPS422-Library-Arduino/archive/master.zip)

After this add the library clicking Sketch->Include Library->Add .ZIP Library...  in your Arduino IDE and selecting the downloaded .zip library file. After this a short Message "Library added to your libraries. Check 'include library' menu" appears at the left corner above the black output area in your Arduino IDE.

