# Connections

## Connection Types

* No telnet ( ATNET0  / dial prefix: - )
  * Data is sent between the server and the PCW without any modification

* Real telnet ( ATNET1 / dial prefix: = )
  * Telnet protocol commands are both sent and interpreted.  A null byte is added to outgoing CRs and stripped from incoming CRs

* Fake telnet ( ATNET2 / dial prefix: + )
  * Telnet protocol commands are both sent and interpreted.  

If during a connection you see double echoing of your keystrokes or echoing when you don't expect it, it is likely that you are using Real or Fake telnet connection with a server that does not support the telnet protocol.  In this case, try connecting with "No telnet"

***

## View Data / Prestel

You will need terminal software which supports ViewData ( <a href=" https://github.com/VapourSoft/PCWWiFiModem/wiki/Links-to-useful-software">see here</a> ) and must connect with the No telnet ( ATNET0  / dial prefix: - ) for these sites.  Some examples ...

`ATDT-nx.nxtel.org:23280`

![image](https://user-images.githubusercontent.com/7388351/193588802-2670c9a3-cb10-4ca8-8112-7915798cc305.png)


`ATDT-glasstty.com:6502`

![image](https://user-images.githubusercontent.com/7388351/193589668-0133fcef-b15f-4c96-8b4a-fd9332d00823.png)

**_Tip: if a page requires you to press "ENTER" but nothing happens, try # instead._**

***


## Remote login to PCW 
_How to log into your PCW using telnet from any machine_

**Modem Setup**<br>
Ensure connection to WiFi then issue the following modem commands...
* `AT$SP=23` Listen for connections on port 23 
* `ATS0=3`   Auto answer after 3 'Rings' (any number higher than 0 will enable autoanswer)

**PCW Setup**<br>
In CP/M on the PCW run `DEVICE CON:=SIO` - this allows the computer to be controlled from the serial port. 

**Connect**<br>
`telnet pcwmodem.local` or `telnet PCW_IP_Address`<br>
You can find the PCW's IP Address using the `ATI` modem command

**Disconnect**<br>
To redirect control back to the PCW hardware you would need to type from the **remote** terminal `DEVICE CON:=CRT` 


***

## Redirecting the printer
It is possible to redirect the printer to the serial port. So provided you can establish a prior connection with the appropriate software on the remote machine, you may be able to print wirelessly.  

**CP/M**
`DEVICE LST:=SIO` Redirects the printer to the serial port.

**Locoscript**
You will need LocoScript 2 or later and will need to install an appropriate printer driver which supports serial connections.

***

## File transfers
There are many ways to transfer files between your PCW and other machines using the modem.  If you have a linux based machine, you could install kermit software on it and enable telnet.  Using PCW comms software (which supports kermit), dial your linux machine's IP address (telnet default port is 23) and login.  Now you can issue 'kermit send' and 'kermit receive' commands in the terminal, and then select the appropriate action in your comms software to carry out the transfer.  Please note there are security implications of enabling and using a telnet server!


***

## Internet time service
It is possible to set the PCW's data and time from the internet <a href="https://github.com/VapourSoft/PCWWiFiModem/wiki/NIST-Internet-Time-Service-(ITS)">see here</a>

***

* _Viewdata screens above captured using VDU terminal and Joyce Emulator connected to D1 mini running the current PCWWiFiModem firmware_