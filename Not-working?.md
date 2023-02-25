## You do not see the "SIO/Centronics" mentioned in the CP/M boot message
This is possibly a soldering problem or chip seating issue. 
1. Check for dry solder joints, and bridging.
1. Check all ICs are oriented and seated in their sockets correctly.

## Modem responds to commands with rubbish/garbage/garbled characters
It is likely the PCWs serial port settings are different from that of the modem.  For example, the baud rate settings may be different.
The default modem setting is 9600 baud, 8 data bits, No Parity, and 1 stop bit with no flow control / handshaking - but if you altered the modem settings and used the command to save them into NVRAM then those settings will persist through resets and power offs.

The SETSIO command can be used to change the serial communication settings on the PCW.

## Modem will not respond at all
It could be due to the previous issue, but a mismatch between the PCW and the modem's handshaking settings specifically may cause no data to flow at all. For example, if you set the modem to expect hardware handshaking, then the modem will not send any data to the PCW unless it sees that it's CTS is active (clear to send the data).  So in this particular case, you should make sure the PCW also has handshaking enabled e.g. `SETSIO hs=on` or through an equivalent setting in your comms software.



