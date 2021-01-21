This Tutorial is reference from @hwhw/cc2538-and-openocd.md (https://gist.github.com/hwhw/fc43892785aa84913d03495c97b0f25a).

There are 2 steps to complete the firmware flashing.
1. We can access the internal flash of CC2538 by using OpenOCD through JTAG and erase the flash CCA and clear the flags.
2. After clear the flash and set the flags, CC2538 could be in bootloader mode after reset. Then, we can use CC2538-bsl (https://github.com/JelmerT/cc2538-bsl) to flash a full firmware image via UART port.

### Prerequisites
* In order to flash the CC2538 using OpenOCD, you need
* Install OpenOCD (https://openocd.org/) on the Raspberry Pi
* Connect the JTAG port of CC2538 Zigbee coordinator to Raspberry Pi
* some telnet client to interact with OpenOCDs CLI.
* https://github.com/JelmerT/cc2538-bsl for flashing after we used OpenOCD to prepare bootloader mode (not needed when using forked OpenOCD with CC2538 flash loader)

