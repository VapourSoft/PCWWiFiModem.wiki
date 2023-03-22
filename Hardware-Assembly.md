
> **Never connect or disconnect the PCW WiFi Modem with the power on!**
> Hot pluggable devices were not a thing in 1985.

<img src="https://user-images.githubusercontent.com/7388351/174829402-e5ef6559-9daf-4006-9145-2cd301b8c88e.jpg" width="50%" height="50%" />

## Essential

**Ensure correct orientation of the PCW expansion connector to avoid damage to PCW or WiFi Modem:**

**Centronics connector PCB version**: the connector should be orientated and mounted on the back of the PCB (opposite side to the ICs) so that when the WiFi Modem is plugged in the text on the PCB is the right way up (see photo)

**Edge connector PCB version**: the connector should be mounted on the back of the PCB (opposite side to the ICs).  You must always plug the WiFi Modem in so that the text on the PCB is the right way up - you should add an "Intercontact Key Plug" to the edge socket connector in line with the PCW's edge connector gap to ensure it can only be plugged in this way.

**Ensure that Components are oriented correctly**:  
* For the ICs - pay attention to the circular notch on the PCB IC outlines which you should align with your sockets, but most importantly with the ICs themselves.  Note that the **Z80 Dart is mounted inverted** in relation to the other ICs.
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
  <br>(If this does not appear then something is wrong.  It's recommended to ensure the PCW's connector contacts are clean (they can pick up a lot of gunk over the years), re-check all soldering and ensure all chips are seated correctly etc)
* Ensure you select 9600 baud on PCW to match the default modem baud
* Assuming you are using the firmware in this project, using the <a href="https://github.com/VapourSoft/PCWWiFiModem/wiki/Command-Reference">AT Commands</a>:

   * If using baud rates 9,600 or 19,200 then you should enable hardware flow control on the PCW and Modem and boot with CP/M version 1.7 or above to avoid possible character loss at these speeds.
   * After the initial setup (Wifi details etc), remember to save your modem settings with _AT&W_ (<a href="https://github.com/VapourSoft/PCWWiFiModem/wiki/Command-Reference">AT Commands</a>) if you want them to be restored after a reset or power off.


