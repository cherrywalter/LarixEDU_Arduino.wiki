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
The library is located in ` C:\Users\%CurrentUser%\AppData\Local\Arduino15\packages\Infineon\hardware\arm\0.1.0\libraries\Wire `. The folder` C:\Users\%CurrentUser%\AppData\Local\Arduino15\packages\Infineon\hardware\arm\0.1.0\libraries\Wire\src\utility ` contains all relevant settings regarding the pins of the XMC4700, which are used for I2C. If you want to use more than one I2C connection you can also use Wire1 as object for the connection.



## Examples
There are several examples included in the library. They can be accessed after the library is installed.
The following examples are known to work "out of the box":
* i2c_command
* i2c_background

**Important:** Only the I2C examples will work since the sensor is not connected via SPI.

The example for interrupt does currently not work. The following example is a working version which uses the interrupt function of the DPS310

<details>
  <summary>DPS310 interrupt example (click to expand code) </summary>
  <p>

``` cpp
#include <Dps310.h>

// Dps310 Opject
Dps310 Dps310PressureSensor = Dps310();

void fifoFull();

//FIFO can store 32 values 
//If you measure Temperature and Pressure, there will be 
//16 temperature values and 16 pressure values

uint8_t pressureCount = 32;
float pressure[32];

uint8_t temperatureCount = 32;
float temperature[32];

volatile int measurements_available = 0;

int16_t ret;

void setup() 
{
  Serial.begin(9600);
  while (!Serial);
  delay(100);

  //Call begin to initialize Dps310PressureSensor
  //The parameter 0x76 is the bus address. The default address is 0x77 and does not need to be given.
  //Dps310PressureSensor.begin(Wire, 0x76);
  //Use the commented line below instead to use the default I2C address.
  Dps310PressureSensor.begin(Wire);

  /*
   * Interrupt Sources:
   * NO_INTR = 0,
   * PRS_INTR = 1,
   * TEMP_INTR = 2,
   * BOTH_INTR = 3,
   * FIFO_FULL_INTR = 4,
   */
  ret = Dps310PressureSensor.setInterruptSources(4, 0);
  if(ret == 0)
  {
    Serial.println("Interrupt Source Set");
  }

   //clear interrupt flag by reading
  ret = Dps310PressureSensor.getIntStatusFifoFull();
  if(ret == 0)
  {
      Serial.println("FIFO Flag cleared ");
  }

   //initialization of Interrupt for Controller unit
  //SDO pin of Dps310 has to be connected with interrupt pin
  int16_t interruptPin = 35;
  pinMode(interruptPin, INPUT);
  attachInterrupt(digitalPinToInterrupt(interruptPin), fifoFull, FALLING);

  //temperature measure rate (value from 0 to 7)
  //2^temp_mr temperature measurement results per second
  int16_t temp_mr = 2;
  //temperature oversampling rate (value from 0 to 7)
  //2^temp_osr internal temperature measurements per result
  //A higher value increases precision
  int16_t temp_osr = 2;
  //pressure measure rate (value from 0 to 7)
  //2^prs_mr pressure measurement results per second
  int16_t prs_mr = 2;
  //pressure oversampling rate (value from 0 to 7)
  //2^prs_osr internal pressure measurements per result
  //A higher value increases precision
  int16_t prs_osr = 2;
  //startMeasureBothCont enables background mode
  //temperature and pressure ar measured automatically
  //High precision and hgh measure rates at the same time are not available.
  //Consult Datasheet (or trial and error) for more information
   ret = Dps310PressureSensor.startMeasureBothCont(temp_mr, temp_osr, prs_mr, prs_osr);

  //Use one of the commented lines below instead to measure only temperature or pressure
  //For example if you want to use an other interrupt source
  //int16_t ret = Dps310PressureSensor.startMeasureTempCont(temp_mr, temp_osr);
  //int16_t ret = Dps310PressureSensor.startMeasurePressureCont(prs_mr, prs_osr);

  if (ret != 0)
  {
    Serial.print("Init FAILED! ret = ");
    Serial.println(ret);
  }
  else
  {
    Serial.println("Init complete!");
  }
  
}

void loop() 
{
  Serial.println("loop running");
  Serial.println("");

  //ISR was called
  if(measurements_available == 1)
  {
    Serial.println("Start Reading Measurements");
    Serial.println();

    Serial.print(temperatureCount);
    Serial.println(" temperature values found: ");

    for (int16_t i = 0; i < temperatureCount; i++)
    {
      Serial.print(temperature[i]);
      Serial.println(" degrees of Celsius");
    }

    Serial.println();
    Serial.print(pressureCount);
    Serial.println(" pressure values found: ");

    for (int16_t i = 0; i < pressureCount; i++)
    {
      Serial.print(pressure[i]);
      Serial.println(" Pascal");
    } 

    Serial.println();
    //Clear Flag
    measurements_available = 0;
  }
  delay(200);
}

void fifoFull()
{
  //This function writes the results of continuous measurements to the arrays given as parameters
  //The parameters temperatureCount and pressureCount should hold the sizes of the arrays temperature and pressure when the function is called
  //After the end of the function, temperatureCount and pressureCount hold the numbers of values written to the arrays
  //Note: The Dps310 cannot save more than 32 results. When its result buffer is full, it won't save any new measurement results
  Dps310PressureSensor.getContResults(temperature, temperatureCount, pressure, pressureCount);

  //clear interrupt flag by reading
  Dps310PressureSensor.getIntStatusFifoFull();

  measurements_available = 1;
}
```
</details>  

[Download .ino](https://raw.githubusercontent.com/cherrywalter/LarixEDU_Arduino/master/ExampleProjects/DPS310_interrupt/DPS310_interrupt.ino)