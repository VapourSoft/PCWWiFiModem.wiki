## You do not see "SIO/Centronics" mentioned in the CP/M boot message

![image](https://user-images.githubusercontent.com/7388351/221329160-e0c17268-0f40-4714-be47-2b3a346dbbe0.png)

This will be caused by a physical connection or IC issue (the D1 Mini / Logic converter can be discounted for this issue)

1. Ensure the PCW's motherboard connector contacts are completely clean using an appropriate contact cleaner

1. Ensure all of the ICs are oriented and seated in their sockets correctly

1. Double check all solder joints - look for dry solder joints / bridging etc

1. Try alternate ICs in case you any are defective


## Port Error uploading firmware to D1 Mini with CH340 Serial port on Windows
`serial.serialutil.SerialException: Cannot configure port, something went wrong. Original message: PermissionError(13, 'A device attached to the system is not functioning.', None, 31)`
`*** [upload] Error 1`

Please check your Windows CH340 has not been automatically 'upgraded'.  It's been reported that the Windows CH340 driver version 3.8 breaks the communication with D1 Mini. The 3.4 version here works: https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/windows-710 as does 3.5 version linked to here: https://forum.arduino.cc/t/serial-serialutil-serialexception-cannot-configure-port-something-went-wrong-original-message-permissionerror-13-a-device-attached-to-the-system/1123035/8


## Modem responds with garbled characters

**If this is sporadic see _Lost characters/data_ instead**

It is likely that the PCW's serial port settings are different from those of the modem. For example, the baud rate settings may be different.

The default modem setting is 9600 baud, 8 data bits, No Parity, and 1 stop bit with no flow control / handshaking - but if you alter the modem settings and use the `AT&W` command to save them into NVRAM then those settings will persist through resets and power offs.

Use the SETSIO command or your comms software to change the serial communication settings to match those of the modem.

## Modem will not respond at all

If you have not been able to get anything back from the modem at all then check the firmware was flashed correctly - you could unplug the D1 mini from the PCB and connect it to another computer using a USB cable.  Then with a serial terminal program on the computer change the com port settings ( to 9600 baud, 8 data bits, No Parity, and 1 stop bit with no flow control / handshaking) and you can try typing AT commands to verify if the firmware is working.

If it previously worked then in addition to a mismatch in baud rate settings, a mismatch between the PCW and the modem's hardware handshaking settings can prevent communication. For example, if you set the modem to use hardware handshaking (`AT&K1`), then the modem will not send any data to the PCW if it is not also in handshaking mode. If this is the case, you should enable handshaking on the PCW e.g. `SETSIO hs=on` or through an equivalent setting in your comms software.

## Modem occasionally does not respond after power on

Sometimes the modem may not respond after powering on the PCW. If this happens, press the reset button on the D1 mini. The issue is caused by the Z80 Dart/SIO occasionally leaving the CTS line floating high on power on, which prevents the D1 mini from booting. A permanently solution is to add a 10k resistor between HV1 and GND...

<img src="https://user-images.githubusercontent.com/7388351/227794182-b36580ea-fed2-453c-8ecc-ad9fc32590b9.jpg" width="15%" height="15%" />

## Lost characters/data

Higher baud rates can result in lost characters on the screen in CP/M Plus 1.4 and earlier. Please ensure you boot CP/M Plus 1.7 or later if you are using 9,600 / 19,200 baud. 

Enabling Hardware Handshaking on the PCW side (e.g. using `SETSIO hs=on` or your comms software) and on the modem using the command `AT&K1` is usually necessary for higher baud rates to protect against loss of data if the PCW cant keep up.

Note:

As mentioned above - if you enable hardware flow control on the modem, then you must also enable it on the PCW otherwise you won't be able to communicate with the modem at all.

## Clear NVRAM/EEPROM

Pressing the reset button on the D1 Mini will reboot the modem, loading the saved settings from EEPROM. These saved settings can be reset to default through the modem command `AT&F`, 

However, if you suspect the current saved settings are preventing the PCW from communicating with the modem, and all else fails, then you can clear the the D1 mini's NVRAM settings (re-flashing the firmware does not necessarily do this). At present this needs to be done by compiling and flashing this small program on the D1 mini ...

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

You will then of course need to reflash the modem firmware.

Luckily this procedure is only needed in rare circumstances, but a future version of the firmware will make clearing the NVRAM/EEPROM more straightforward.

