## General
One of the big benefits of the Larix EDU V3 is the internal SD card reader for data logging or -transfer. The Larix EDU V3 is compatible to the [Arduino Standard SD Library](https://www.arduino.cc/en/Reference/SD) so there is just one minor change necessary to access the SD card.

Simply use `SD.begin(28)` instead of `SD.begin()` in your program, since SD chip select pin at the Larix EDU V3 is pin 28 in the [Arduino IDE](https://www.arduino.cc/en/main/software).


## Pin Numbering/Assignment
The following pins correspond to the SD card reader:

|Arduino pin number/label | XMC 4700 pin | function |
|------------|--------------|----------|
| 28 | P4.1 | SD SS |
| 29 | P3.5 | SD MOSI |
| 30 | P4.0 | SD MISO |
| 31 | P3.6 | SD SCK |
| 32 | P1.6 | SD_DAT_1 |
| 33 | P1.7 | SD_DAT_2 |

## Use
Since the Arduino standard SD library can be used please use [this link](https://www.arduino.cc/en/Reference/SD) for a detailed description about how to use this library. 

## Examples

### SD card read/write example
``` cpp
#include <SPI.h>
#include <SD.h>

File myFile;

void setup() {
  // Open serial communications and wait for port to open:
  Serial.begin(9600);
  pinMode(LED1,OUTPUT);
  pinMode(LED2,OUTPUT);
  while (!Serial) {
    ; // wait for serial port to connect. Needed for native USB port only
  }

  Serial.print("Initializing SD card...");

  if (!SD.begin(28)) {
    Serial.println("initialization failed!");
    digitalWrite(LED1,HIGH);
    while (1);
  }
  Serial.println("initialization done.");

  // open the file. note that only one file can be open at a time,
  // so you have to close this one before opening another.
  myFile = SD.open("test.txt", FILE_WRITE);

  // if the file opened okay, write to it:
  if (myFile) {
    Serial.print("Writing to test.txt...");
    myFile.println("testing 1, 2, 3");
    // close the file:
    myFile.close();
    Serial.println("done.");
  } else {
    // if the file didn't open, print an error:
    Serial.println("error opening test.txt");
  }

  // re-open the file for reading:
  myFile = SD.open("test.txt");
  if (myFile) {
    Serial.println("test.txt:");
    // read from the file until there's nothing else in it:
    while (myFile.available()) {
      Serial.write(myFile.read());
    }
    // close the file:
    myFile.close();
  } else {
    // if the file didn't open, print an error:
    Serial.println("error opening test.txt");
  }
}

void loop() {
  // nothing happens after setup
}
```

[SD card read/write example download](https://github.com/cherrywalter/LarixEDU_Arduino/raw/master/ExampleProjects/SDCard_ReadWrite/SDCard_ReadWrite.ino)