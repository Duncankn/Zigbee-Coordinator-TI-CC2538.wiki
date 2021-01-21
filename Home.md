Welcome to the Zigbee-Coordinator-TI-CC2538 wiki!

A Zigbee coordinator with TI CC2538-CC2592 Zigbee module which is working with Home Assistant System

I am currently having a project applying Home Assistant with Raspberry Pi as an automation lighting system. There are Zigbee dimmers and Zigbee motion sensors installed in a corridor. The target is that the lights are brightened to 80% when there are people detected; then if there are no people were detected for 1 minute, the lights were dimmed down to 30% in order to save energy.

Due to the environment, the raspberry pi is intalled on the metal grid ceiling. It is not a good environemnt for the Zigbee network, so the Zigbee coordinator cannot be in USB stick form which plugged in the USB port of the Raspberry Pi. Instead, I have take the reference from @egony/MODKAM-STICK-V3 (https://github.com/egony/MODKAM-STICK-V3), and make another Zigbee Coordinator board which is same size as the Raspberry Pi Zero and it will be connected to Raspberry Pi with a micro USB cable.

The Circuit is same as Modkam stick V3 shown below.
![](https://raw.githubusercontent.com/Duncankn/Zigbee-Coordinator-TI-CC2538/main/images/Schmetic%20diagram.PNG)

There are the 3D rendering of the PCB broad.
![](https://raw.githubusercontent.com/Duncankn/Zigbee-Coordinator-TI-CC2538/main/images/PCB3D.PNG) 
![](https://raw.githubusercontent.com/Duncankn/Zigbee-Coordinator-TI-CC2538/main/images/PCB3D_rear.PNG)

This Zigbee coordinator is flashed the firmware through Raspberry Pi, there is another [tutorial for firmware flashing](https://github.com/Duncankn/Zigbee-Coordinator-TI-CC2538/wiki/Firmware-flashing-using-OpenOCD-and-UART).
