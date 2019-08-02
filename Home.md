# Welcome
Welcome to the LarixEDU_Arduino wiki! You'll find information about the currently supported board [LarixEDU V3a](https://github.com/cherrywalter/LarixEDU_Arduino/wiki/XMC4700-LarixEDUv3).
Please have a look on the sidebar to find the related information. This git is a adaption of the [Infineon XMC-for-Arduino Git](https://github.com/Infineon/XMC-for-Arduino) for our LarixEDU V3a Board.

## Current Status
* Basic features comparable to Arduino implemented
* Additional underlying features implemented
  - RTC library
  - DMA library (beta, in development)
  - Device Control Library
* internal SD Card reader can be used
	
## LarixEDU V3
The LarixEDU V3 is a Microcontrollerboard developed in cooperation with [MCI Innsbruck](https://www.mci.edu/de/).
Its main purpose is to act as an educational multicopter flightcontroller for universities and schools.
It should make the complex world of flightcontroller programming and using a lot easier to understand and teach.
For this reason the needed periphery for a educational flightcontrollerboard is already on board:
* Internal Measurement Unit (IMU)
* CAN interface
* Digital barometric air pressure and temperature sensor ([DPS422](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/absolute-pressure-sensors-map-bap/dps422/))
* 4 PWM outputs for Electronic speed controllers (ESC)
* 4in1 ESC connector
* 
* Connector for [Raspberry Pi](https://www.raspberrypi.org/) with up to 9W power output to supply even a [Raspberry Pi B3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) 

## The XMC Microcontroller Family
Infineon has designed the XMC microcontrollers for real-time critical applications with an industry-standard core. The microcontroller family based on ARM® Cortex®-M cores is dedicated to applications in the segments of power conversion, factory and building automation, transportation and home appliances. 
Find out more on the respective homepage of the XMC family:

[https://www.infineon.com/XMC](https://www.infineon.com/XMC)

### XMC4000 Key Features
* ARM® Cortex®-M4 with floating point unit (FPU), single-cycle DSP MAC, 80-144MHz CPU frequency
* Up to 2MB embedded Flash with 22ns access time and error correction unit
* Up to 352kB embedded RAM
* EtherCAT ® node
* 12-channel DMA (XMC4500), 8-channel DMA (XMC4400, XMC4200, XMC4100)
* Comprehensive set of timers, Delta sigma Demodulator, Position Interface, PWM with emergency shutdown and ADC trigger, Quadrature Encoder Interface
* 4-channel high-resolution, PWM (150ps) (XMC4400, XMC4200, XMC4100)
* Up to 4x 12-bit ADC achieving 4 Mega samples per second (interleaved mode
* 2x 12-bit DAC
* Up to 6 multi-functional serial interface modules configurable to SPI, I2C, I2S, UART
Up to 6xCAN
* External bus interface supporting SDRAM, SRAM, NOR-/NAND-Flash and memory-mapped IO devices (e.g. LCD)
* SD/MMC interface
* Touch interface and LED Matrix
* Battery-backed real-time clock with calendar function and time-based or external wake-up capabilities
* Extended temperature range up to 125°C ambient temperature
