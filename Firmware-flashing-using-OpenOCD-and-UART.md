This Tutorial is reference from @hwhw/cc2538-and-openocd.md (https://gist.github.com/hwhw/fc43892785aa84913d03495c97b0f25a).

There are 2 steps to complete the firmware flashing.
1. We can access the internal flash of CC2538 by using OpenOCD through JTAG and erase the flash CCA and clear the flags.
2. After clear the flash and set the flags, CC2538 could be in bootloader mode after reset. Then, we can use CC2538-bsl (https://github.com/JelmerT/cc2538-bsl) to flash a full firmware image via UART port.

### Prerequisites
* In order to flash the CC2538 using OpenOCD, you need
* Install OpenOCD (http://openocd.org/) on the Raspberry Pi
* Connect the JTAG port of CC2538 Zigbee coordinator to Raspberry Pi
* some telnet client to interact with OpenOCDs CLI.
* https://github.com/JelmerT/cc2538-bsl for flashing after we used OpenOCD to prepare bootloader mode (not needed when using forked OpenOCD with CC2538 flash loader)

### Wiring up JTAG port between Zigbee coordinator port to Raspberry Pi.
There are the JTAG port and UART port available on the rear side of Zigbee coordinator
![](https://raw.githubusercontent.com/Duncankn/Zigbee-Coordinator-TI-CC2538/main/images/PCB3D_rear.PNG)


When using OpenOCD in combination with a Raspberry Pi, you need to check the according OpenOCD interface configuration. By default, you'll find this in /usr/share/openocd/interface/raspberrypi2-native.cfg (for RPi >=2). The RPi pins used for JTAG communication are specified there:

    JTAG TCK - GPIO 11 - Pin 23
    JTAG TMS - GPIO 25 - Pin 22
    JTAG TDI - GPIO 10 - Pin 19
    JTAG TDO - GPIO 9 - Pin 21
![](https://raw.githubusercontent.com/Duncankn/Zigbee-Coordinator-TI-CC2538/main/images/GPIO-Pinout-Diagram-2.png)

So that, the connection should be:
|Zigbee Coordinator Pin Name |Raspberry Pi GPIO|Raspberry Pi Pin No.|
|----------------------------|-----------------|-------------------:|
|3.3V                        |3.3V             |Pin 17|
|TCK                         |GPIO11           |Pin 23|
|TMS                         |GPIO25           |Pin 22|
|TDO                         |GPIO9            |Pin 21|
|TDI                         |GPIO10           |Pin 19|
|GND                         |Ground           |Pin 20|
