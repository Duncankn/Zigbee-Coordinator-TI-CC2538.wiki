On previous article, I have introduced my new Zigbee coordinator with CC2538 module which is working on Home Assistant on my projects. and in this article, I am going to note it down the steps for flashing a brand new PCBA from factory.

There are 2 steps to complete the firmware flashing.
1. We can access the internal flash of CC2538 by using OpenOCD through JTAG and erase the flash CCA and clear the flags.
2. After clear the flash and set the flags, CC2538 could be in bootloader mode after reset. Then, we can use CC2538-bsl (https://github.com/JelmerT/cc2538-bsl) to flash a full firmware image via UART port.

## Prerequisites
* In order to flash the CC2538 using OpenOCD, you need
* Install OpenOCD (http://openocd.org/) on the Raspberry Pi
* Connect the JTAG port of CC2538 Zigbee coordinator to Raspberry Pi
* some telnet client to interact with OpenOCDs CLI.
* https://github.com/JelmerT/cc2538-bsl for flashing after we used OpenOCD to prepare bootloader mode (not needed when using forked OpenOCD with CC2538 flash loader)

## Wiring up JTAG port between Zigbee coordinator port to Raspberry Pi.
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
|3.3V                        |3.3V             |Pin 17              |
|TCK                         |GPIO11           |Pin 23              |
|TMS                         |GPIO25           |Pin 22              |
|TDO                         |GPIO9            |Pin 21              |
|TDI                         |GPIO10           |Pin 19              |
|GND                         |Ground           |Pin 20              |

##  Install and Run OpenOCD
On Raspberry Pi, you can simply install the latest OpenOCD by:
```
sudo apt-get install openocd
```
and then run the command
```
openocd -f /usr/share/openocd/scripts/interface/raspberrypi2-native.cfg -f /usr/share/openocd/scripts/target/cc2538.cfg
```
It should output success status of the connection with CC2538 without errors and warnings.
If there are any issue, please check the power and the connection of the JTAG GPIO.

## Use the OpenOCD CLI
If you run OpenOCD successfully, you should use telnet to enter OpenOCD CLI.
Open another terminal and type
```
telnet localhost 4444
```
### Erase flash CCA
After entering OpenOCD CLI, you can erase flash CCA by:
Set erase address:
```
mww 0x400D300C 0x7F800
```
Issue erase command and set flags to unlock
```
mww 0x400D3008 0x0205
```
If you want to check the CCA contents, please type:
```
mdb 0x0027F800 2048
```

## Enter the bootloader mode and flashing via UART
### wiring up an UART
First make the connection as the table below:
|Zigbee Coordinator Pin Name |Raspberry Pi GPIO|Raspberry Pi Pin No.|
|----------------------------|-----------------|-------------------:|
|3.3V                        |3.3V             |Pin 1               |
|TX                          |GPIO15(RxD)      |Pin 10              |
|RX                          |GPIO14(TxD)      |Pin 8               |
|GND                         |Ground           |Pin 6               |

For this case, I am using Raspberry Pi 4, and I need to activate the UART port by entering Raspberry Pi configuration
```
sudo raspi-config
```
Then, select Interface Options, then select P6 Serial Port.
There are 2 questions for serial port setup
1. Would you like a login shell to be accessible over serial?
select ```No```
2. Would you like the serial port hardware to be enabled?
select ```Yes```

Then, select finish to exit the configuration and reboot the Raspberry Pi

### Using CC2538-bsl (https://github.com/JelmerT/cc2538-bsl)
This script uses the pyserial package to communicate with the serial port and chip (https://pypi.org/project/pyserial/). You can install it by running 
```
pip3 install pyserial
```

If you want to be able to program your device from an Intel Hex file, you will need to install the IntelHex package: https://pypi.python.org/pypi/IntelHex 
```
pip3 install intelhex
```

The script will try to auto-detect whether your firmware is a raw binary or an Intel Hex by using python-magic: (https://pypi.python.org/pypi/python-magic). You can install it by running 
```
pip3 install python-magic
``` 
Please bear in mind that installation of python-magic may have additional dependencies, depending on your OS: (https://github.com/ahupp/python-magic#dependencies).

If python-magic is not installed, the script will try to auto-detect the firmware type by looking at the filename extension, but this is sub-optimal. If the extension is .hex, .ihx or .ihex, the script will assume that the firmware is an Intel Hex file. In all other cases, the firmware will be treated as raw binary.

Then, download the script by
```
cd ~
git clone https://github.com/JelmerT/cc2538-bsl.git
```
Then, enter the directory of cc2538-bsl
```
cd cc2538-bsl
```
To flash the firmware to Zigbee coordinator, please do the following procedure.
1. Disconnect 3.3V wire
2. Press and hold ```SW1```(reset button) + ```SW2``` (flash button)
3. reconnect 3.3V wire
4. release ```SW1```
5. then, release ```SW2```
now, the broad should enter the bootloader mode.

Finally, flash the firmware by
```
sudo python3 cc2538-bsl.py -e -w -v -p /dev/ttyS0 ~/zigbee-firmware/ti/coordinator/cc2538_cc2592/JH_2538_2592_ZNP_USB_20201010.hex
```
The flashing is completed!

You can find more info on the different options by executing ```python3 cc2538-bsl.py -h```

Reference
This Tutorial is reference from @hwhw/cc2538-and-openocd.md (https://gist.github.com/hwhw/fc43892785aa84913d03495c97b0f25a).