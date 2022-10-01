## Notable Changes from RetroWifiModem project

1. Some fixes to telnet command handling.  Telnet commands were being split across packets, preventing negotiation from working correctly.
2. Slight change to the handling of some telnet commands to facilitate better compatibility with some telnet servers
3. Changes to CTS/RTS handling for compatibility with the PCW hardware
4. Changes to available baud rates - notably a hack for the 19200 baud setting - the PCW WiFi modem timer does not generate the exact timing for this rate, so the ESP8266 baud rate has been changed to accommodate this.
5. Change to allow flow control to be enabled or disabled during a session without needing to save the settings and reset the modem.
6. Original hardware files have been replaced with the schematic and BOM for the PCW WiFi modem
7. New local echo mode based on telnet negotiation.  This is required for many MUDs.

