

1. <a href="https://github.com/VapourSoft/PCWWiFiModem/wiki/Hardware-Assembly">Build </a> the hardware
1. <a href="https://github.com/VapourSoft/PCWWiFiModem/wiki/Flashing-the-firmware">Flash </a> the firmware
1. Ensure the PCW is OFF then plug the modem into the PCW (take care to ensure correct orientation if using the edge connector without an intercontact key)
1. Switch ON the PCW, boot CP/M, and check the hardware is detected:<br>
 ![image](https://user-images.githubusercontent.com/7388351/194957088-c5ca3e49-f87d-4b81-b2b3-c6bbbb552bf0.png)
1. Stay in CP/M and switch to your Locoscript disk.  Type mail232 at the prompt which will load a basic comms program. Once loaded type `ATI` and press ENTER.  You should see information about your newly built modem!

1. Here are the commands you need to set up the modem to connect to your WiFi network automatically:

`AT$SSID=your WiFi network name` to set the WiFi network the modem will connect to when it powers up.

`AT$PASS=your WiFi network password` to set the password for the network.

`ATC1` to connect to the network.

`AT&W` will save your network settings

Once you've done that, the modem will automatically connect to your WiFi network on power-up and will be ready to "dial up" a connection with ATDT. See: https://github.com/VapourSoft/PCWWiFiModem/wiki/Command-Reference


1. Page 31 of the <a href="https://www.habisoft.com/pcwwiki/lib/exe/fetch.php?media=hardware:manual_cps8256_english.pdf">CPS8256 Manual</a> further describes the use of Mail232

