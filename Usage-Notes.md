# Connections

## Baud rates

Higher baud rates can result in lost characters on the screen in CP/M Plus 1.4 and earlier.  Please ensure you boot CP/M Plus 1.7 or later if you are using 9,600 / 19,200 baud. 

Enabling Hardware Flow Control on the PCW side (in SETSIO, MAIL232 etc) and on the modem using the command AT&K1 is recommended for higher baud rates to protect against the PCW's receive buffer overflowing and resulting data loss.

Note:
If you enable hardware flow control on the modem, then you must also enable it on the PCW otherwise you won't be able to communicate with it at all.


## Connection Types

* No telnet ( ATNET0  / dial prefix: - )
  * Data is sent between the server and the PCW without any modification

* Real telnet ( ATNET1 / dial prefix: = )
  * Telnet protocol commands are both sent and interpreted.  A null byte is added to outgoing CRs and stripped from incoming CRs

* Fake telnet ( ATNET2 / dial prefix: + )
  * Telnet protocol commands are both sent and interpreted.  

If during a connection you see double echoing of your keystrokes or echoing when you don't expect it, it is likely that you are using Real or Fake telnet connection with a server that does not support the telnet protocol.  In this case, try connecting with "No telnet"

## View Data / Prestel

You will need terminal software which supports ViewData and need to connect with the No telnet ( ATNET0  / dial prefix: - ) for these sites.  Some examples ...

`ATDT-nx.nxtel.org:23280`

![image](https://user-images.githubusercontent.com/7388351/193588802-2670c9a3-cb10-4ca8-8112-7915798cc305.png)


`ATDT-glasstty.com:6502`

![image](https://user-images.githubusercontent.com/7388351/193589668-0133fcef-b15f-4c96-8b4a-fd9332d00823.png)



Here are some links to the ViewData VDU terminal software:
* http://gaby.de/ftp/pub/cpm/znode51/pcwworld/c101/user_0/vdu.com
* http://gaby.de/ftp/pub/cpm/znode51/pcwworld/c101/user_0/vdu.ovl
* http://gaby.de/ftp/pub/cpm/znode51/pcwworld/c101/user_0/vdu.doc

_Tip: if a page requires you to press "ENTER" but nothing happens, try # instead._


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


## Redirecting the printer
It is possible to redirect the printer to the serial port. So provided you can establish a prior connection with the appropriate software on the remote machine, you may be able to print wirelessly.  

**CP/M**
`DEVICE LST:=SIO` Redirects the printer to the serial port.

**Locoscript**
You will need LocoScript 2 or later and will need to install an appropriate printer driver which supports serial connections.

## File transfers
There are many ways to transfer files between your PCW and other machines using the modem.  If you have a linux based machine, one easy way is to enable telnet connections and install kermit on it.  You can then use PCW comms software (which supports kermit) to dial your linux machine's IP address and login.  Through your new remote linux terminal, you can issue 'kermit send' and 'kermit receive' commands.  Please note there are security implications of enabling and using a telnet server!

# Software
Some links to software that may come in useful.  These links are not checked or maintained:

<a href="https://www.habisoft.com/pcwwiki/lib/exe/fetch.php?media=hardware:mskermit.zip">MSKERMIT</a> (v3.0 of 1990) For PC<br>
<a href="https://www.habisoft.com/pcwwiki/lib/exe/fetch.php?media=hardware:kermpcw.zip">KERMPCW</a> (Kermit-80 v4.08 patched version for use with PCW with SIO)<br>
<a href="https://www.kermitproject.org/ck90.html">C-Kermit</a> Kermit for use with Linux and many other computers including 8-bit<br>
<a href="https://1drv.ms/u/s!Ag_OGVG92dmohKslmovsSUYEmEXqow?e=BfjVBq">CPM 1.07</a> PCW boot disk image use for faster baud rates<br>
<a href="https://1drv.ms/u/s!Ag_OGVG92dmohI1YUV5iZUg-BT3J9Q?e=9yXBiF">QTERM</a> for PCW disk image - Good comms software<br>
<a href="https://1drv.ms/u/s!Ag_OGVG92dmohMMlexac5OaM_pFMjA?e=w0GGXe">ST</a> set PCW time from the internet see: <a href="https://github.com/VapourSoft/PCWWiFiModem/wiki/NIST-Internet-Time-Service-(ITS)">NIST Internet Time Service</a>




# Clearing NVRAM/EEPROM
Pressing the reset button on the D1 Mini will reboot the modem, loading the saved settings from EEPROM.
The saved settings can be reset to default through the modem command `AT&F`, but if the saved settings prevent you from communicating with the modem then you may need to clear the NVRAM/EEPROM (re-flashing the firmware does not necessarily do this).  One way to clear the EEPROM is to compile and run this on the D1 mini ...

```
#include <EEPROM.h>

void setup() {

    EEPROM.begin(512);

    // write a 0 to all 512 bytes of the EEPROM

    for (int i = 0; i < 512; i++) {

        EEPROM.write(i, 0);

    }

    EEPROM.end();
}
```

***

* _Viewdata screens above captured using VDU terminal and Joyce Emulator connected to D1 mini running the current PCWWiFiModem firmware_