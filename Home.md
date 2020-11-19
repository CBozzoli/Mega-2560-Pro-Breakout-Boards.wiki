# SacAstromech Mega 2560 Pro Breakout Board
## Acknowledgments
This breakout board is based on the fantastic [Flthy BreakOut board](https://oshpark.com/shared_projects/EGLjaD6I) for the Pro Mini by Ryan Sondgeroth (flthymcnsty) and the amazing [HP OLED display](https://astromech.net/forums/showthread.php?35515-How-to-Holo-projector-with-OLED-display) by Mimir Reynisson (skelmir).

## Overview
These breakout boards are for use with the [Robotdyn Mega 2560 Pro (Embed)](https://robotdyn.com/mega-2560-pro-embed-ch340g-atmega2560-16au.html) and [Mega 2560 Pro Mini](https://robotdyn.com/mega-2560-pro-mini-atmega2560-16au.html) microcontrollers.  The primary difference between the two microcontrollers is that the Embed version has an embedded CH340G USB controller to make programming easier.  The Pro Mini version needs an FTDI breakout in order to be programmed, however the pinout on the board does not match most standard FTDI pinouts.  To make programming easier, I have added a standard FTDI header on the breakout boards for the Pro Mini.  The pin connections for the FTDI header are as follows:

* VCC - VCC
* GND - GND
* RX - TXD
* TX - RXD
* DTR - 100nf capacitor - RST
* CTS is not connected

You will notice that a 100nf capacitor is needed between the DTR on the FTDI and RST on the Mega 2560.  There is place for this capacitor on the breakout board.  It is a ceramic disk capacitor, so it does not have any polarity and can be inserted in any orientation.

## Versions
There are currently 4 versions of the Mega 2560 Pro Breakout Board.  Two are generic and two are specific to the [HP OLED display by skelmir](https://astromech.net/forums/showthread.php?35515-How-to-Holo-projector-with-OLED-display).

### OLED v1.1 for Mega 2560 Pro (Embed)
The OLED v1.1 board breaks out the following pins:
* Arduino Digital pins 2-9 with +5v and GND
* Hardware Serial 1-3 with +5v and GND
* 3x I2C headers with +5v and GND
* Dedicated header for the [Adafruit 16 Channel I2C Servo Driver](https://www.adafruit.com/product/815)
* Dedicated header for the [OLED display](https://www.adafruit.com/product/684) 

![](https://i.imgur.com/z1k5U9e.jpg).

### OLED v1.2 for Mega 2560 Pro Mini
The OLED v1.2 board breaks out the following pins:
* Arduino Digital pins 2-9 with +5v and GND
* Hardware Serial 1-3 with +5v and GND
* 3x I2C headers with +5v and GND
* Dedicated header for the [Adafruit 16 Channel I2C Servo Driver](https://www.adafruit.com/product/815)
* Dedicated header for the [OLED display](https://www.adafruit.com/product/684) 
* FTDI header

![](https://i.imgur.com/355vain.jpg)

### Generic v1.1 for Mega 2560 Pro (Embed)
The Generic v1.1 board breaks out the following pins:
* Arduino Digital pins 2-13, 22-27 with +5v and GND
* Even Numbered Arduino Digital Pins 32-48 with +5v and GND
* Even Numbered Arduino Analog Pins 0-14 with +5v and GND
* Hardware Serial 1-3 with +5v and GND
* 3x I2C headers with +5v and GND
* SPI Header

![](https://i.imgur.com/eArOmrl.jpg)

### Generic v1.2 for Mega 2560 Pro Mini
The Generic v1.2 board breaks out the following pins:
* Arduino Digital pins 2-13, 22-27 with +5v and GND
* Even Numbered Arduino Digital Pins 32-48 with +5v and GND
* Even Numbered Arduino Analog Pins 0-14 with +5v and GND
* Hardware Serial 1-3 with +5v and GND
* 3x I2C headers with +5v and GND
* SPI Header
* FTDI Header

![](https://i.imgur.com/CkQ9Glg.jpg)