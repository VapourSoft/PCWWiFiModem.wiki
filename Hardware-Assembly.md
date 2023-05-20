
> **Never connect or disconnect the PCW WiFi Modem with the power on!**
> Hot pluggable devices were not a thing in 1985.

<img src="https://user-images.githubusercontent.com/7388351/174829402-e5ef6559-9daf-4006-9145-2cd301b8c88e.jpg" width="50%" height="50%" />

# Getting ready

You will need to: 

* obtain a ready made PCB, or make one using the schematic: https://github.com/VapourSoft/PCWWiFiModem/blob/master/schematic/PCWWiFiModem.svg
* source the parts from the BOM https://github.com/VapourSoft/PCWWiFiModem/blob/master/schematic/PCWWiFiModem_BOM_1_1.csv

# Assembly

## Essential

**Correctly position and orient the PCW expansion connector**

the connector must be mounted on the back of the PCB (opposite side to the rest of of the components)

**Centronics connector PCB version**: The connector is not symmetrical so you must orient and solder it so that when the WiFi Modem is plugged into the computer the PCB is the right way up as shown in the photo above.

**Edge connector PCB version**: There is no specific orientation for the edge connector.  But without a "Intercontact Key Plug" there is nothing to prevent you plugging the board in upside down (which will likely damage both it and the computer).  You must be careful to always plug the WiFi Modem in so that the PCB is the right way up (see image above), but it is recommended to obtain and fit a "Intercontact Key Plug" to the edge socket in line with the gap in the PCW's edge connector to ensure it can only be plugged in the correct way.

**Ensure that Components are oriented correctly**:  
* For the ICs - pay attention to the circular notch on the PCB IC outlines which you should align with your sockets, but most importantly with the ICs themselves.  Note that the **Z80 Dart/SIO is mounted inverted** in relation to the other ICs.
* For D1 Mini and Logic Converter refer to the annotations printed on PCB



## Suggested order of assembly

1. Solder Capacitors & Resistor
2. Solder IC Sockets
3. Solder Sparkfun Logic Converter
4. Solder WeMos D1 Mini Sockets
5. Solder Connector (Edge / CN50)
6. Install ICs
7. Flash WeMos D1 Mini with Firmware
8. Install WeMos D1 Mini 


## Tips
* Use sockets for ICs and D1 Mini
* Check solder for bridging or dry joints before plugging in
* After connecting the modem and booting into CP/M you should see SIO/Centronics add-on appear on the screen.
![image](https://user-images.githubusercontent.com/7388351/194954756-9340f0ca-5111-4852-921a-1c2a6123a2a1.png)
  <br>(If this does not appear then something isnt quite right, please see: https://github.com/VapourSoft/PCWWiFiModem/wiki/Troubleshooting )

