## General
One of the big benefits of the Larix EDU V3 is the internal SD card reader for data logging or -transfer. The Larix EDU V3 is compatible to the [Arduino Standard SD Library](https://www.arduino.cc/en/Reference/SD) so there is just one minor change necessary to access the SD card.

Simply use `SD.begin(28)` instead of `SD.begin()` in your program, since SD chip select pin at the Larix EDU V3 is pin 28 in the [Arduino IDE](https://www.arduino.cc/en/main/software).


## Pin Numbering/Assignment
|Arduino pin number/label | XMC 4700 pin | function |
|------------|--------------|----------|
| 28 | P4.1 | SD SS |
| 29 | P3.5 | SD MOSI |
| 30 | P4.0 | SD MISO |
| 31 | P3.6 | SD SCK |
| 32 | P1.6 | SD_DAT_1 |
| 33 | P1.7 | SD_DAT_2 |
| 34 | P1.10 | SD_CD |

## Use
Since the Arduino standard SD library can be used please use [this link](https://www.arduino.cc/en/Reference/SD) for a detailed description about how to use this library. 

## Examples
All in the arduino installation included SD-Card examples are tested and known to work.

**Important:** The chip select pin a the Larix EDU V3 is pin 28 in the Arduino IDE. You might have to change this if you test any of the examples.