The TOFE Low Speed IO board has an onboard PIC processor used to provide the following functionality;

 * CDC-ACM serial UART interface to the FPGA
 * CDC-ACM serial UART interface to command line interface for the PIC
 * Emulation of a 24 series EEPROM for TOFE ID Detection

Access to the following features via both the USB command line interface and the I2C interface (FPGA).

 * Access to the ADC data for 6 channel ADC for compatibility with Analog pins on Arduino
 * Two LEDs
 * Controlling the USB serial number

# Firmware

The firmware can be found on the [firmware directory in the "firmware" branch](https://github.com/timvideos/HDMI2USB-TOFE-LowSpeedIO/tree/firmware/firmware). At some point this branch will be merged into the main repo.

See README for more information.

## USB Interface

The PIC on the TOFE board will appear as *two* serial ports. 

 * /dev/ttyACM? is connected to a command line interface for the PIC.
 * /dev/ttyACM? is connected to the TX/RX pins on the FPGA.

### Firmware Upgrade

The PIC has the Microchip USB HID bootloader on it. This allows upgrading the PIC firmware via the USB port.

## FPGA Interface

The TOFE I2C pins can be used to communicate with the PIC from the FPGAs.

The following functionality is available;



