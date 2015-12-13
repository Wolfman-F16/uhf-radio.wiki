# Introduction #
The UHF Quickstart does not tell, how to get the firmware on the microcontrollers. So here is a guide on loading the firmware using an USB AVR ISP programmer.
In this guide the USB-AVR-ISP stick from www.ehajo.de is used. Other devices like www.fischl.de/usbasp work just as well.


# Details #
## Prerequisites ##
The following hardware is needed:
  * USB-AVR-ISP programmer
  * 10pol flat wire cable with the following wiring schema: TODO ![http://www.engelhardonline.de/images/viperpits.org/programmer.interface.png](http://www.engelhardonline.de/images/viperpits.org/programmer.interface.png)

The following software is needed:
  * AVRDude (contained in the installation of WinAVR)
  * usbtinyISP driver

This site links to both http://www.ladyada.net/make/usbtinyisp/download.html

## Setup ##
As a precaution, do not power the boards using the USB power. Usually, there is a jumper that disconnects the USB power, when removed.
  1. Remove the jumper
  1. Connect the USB programmer to the board.
  1. Apply power to the board
  1. Connect the USB programmer to the PC.

Note: _If your programmer does not have the option to use external power, disconnect the 7-seg. LEDs on the UHF Indication Board before uploading the firmware._

## Confirm it works ##
Open a command box and check the connection:
  1. Open the command line by typing **cmd** in the windows start menu Run... dialog
  1. Connect the **UHF Control Board**
  1. type _avrdude -c usbtiny -p m16_

It should say something like 100%, if it says error could not connect and something like RC -1, you have to check the cable.

## Loading the Firmware ##
Use the batch files to upload the firmware.
  1. Copy all **.hex** files, **.eep** files and **.bat** files into a single directory
  1. Open the command line by typing **cmd** in the windows start menu Run... dialog
  1. Type **avrprogIndication.bat** when having the **UHF Indication Board** connected
  1. Type **avrprogControl.bat** when having the **UHF Control Board** connected

Note: the .bat files will be added soon(tm).