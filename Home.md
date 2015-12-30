# UHF Radio Firmware #
See [[here|Project Details]] for project details.

## Installation Instructions ##
### AVR ISP Programmer ###
1. download the files under /bin
1. use an AVR ISP programmer to upload files to control board

`avrdude -c m16 -p usbtiny -U flash:uhf.cp.rev.hex -U eeprom:w:uhf.crp.rev.eep -Ulfuse:v:0xCE:m -Uhfuse:v:0xD1:m`
 
#### Programming cable ####
The flat wire cable to connect a avr isp programmer to the Control Board has to be modified.
[[USB AVR ISP Programmer Guide|USB AVR ISP Programmer Guide]]

See board file for pin layout, until the manual is updated.

### USB Bootloader ###
1. download the .hex file under /bin (Note: you cannot upload the eeprom file using the USB bootloader)
1. select ADF on the UHF Radio and power-up the UHF Radio 
1. get avrusbboot.exe from usbBootloaderCommander repository found in /bin 

`avrusbboot.exe uhf.cp.rev.hex`

## Details ##

### USB Port ###
First of a warning about using the USB port.

The **USB port does not provide enough power** for the Control and Indication Board, especially when the Indication Board is set to full brightness and the test button is pressed.

So, as a precaution, connect your Control Board to a **powered USB hub** and set the Indication Board to medium brightness.

The best solution is to apply external 5V power to the Indication Board and break the 1st wire (red marker) on the flat wire cable connecting the boards.

#### USB HID Keyboard ####

The squelch switch can be used to disable sending key strokes. If you are not connecting the Control Board to the PC, then leave this switch at ON.

The keystrokes sent to the PC are reacting to mode switch, MPG switch and channel rotary switch, as well as frequency knobs.
