# NIST Internet Time Service (ITS)
## Setting the computer's date and time from the internet

The modem supports the `ATRD` at command which retrieves the current date and time from an atomic clock at NIST see: https://www.nist.gov/pml/time-and-frequency-division/time-distribution/internet-time-service-its

With the `st` program (see link to download below) you can leverage this to set the PCW's system clock on boot, or on demand.

Before running the `st` program, the correct serial communication parameters need to be set using SETSIO so that it can communicate with the modem.  It will not work if the modem is not in command mode, e.g. it is already connected to a remote computer.

## Setting the date and time automatically
By copying the `st` program to your CP/M boot disk, and adding commands to a PROFILE.SUB file, the PCWs clock can be set correctly on every boot.

e.g: PROFILE.SUB<br>
`setsio 9600 hs=off` <-- ensure that baud is 9600 and handshaking is off<br>
`st ` <-- run the command to retrieve the date and time from the internet and set the PCW clock

You will of course need to use the SETSIO parameters that match your modem's current/saved configuration.

## Timezones
By default, the time is set to UTC.  You can add a positive or negative timezone offset in hours on the st command line:
e.g.<br>
`st 8` <-- set time to UTC+08:00<br>
`st -8` <-- set time to UTC-08:00<br>

## Y2K
In 1985 the year 2000 seemed a long way off.  Luckily there are now Y2K-compliant versions of CP/M programs you can download:

You will need DATE.COM, DIR.COM and SHOW.COM from here: http://www.cpm.z80.de/download/cpm3bin.zip for Y2K compatibility
and INITDIR.COM from here: https://drive.google.com/open?id=1EJOk6i24IxBluL8gx61bsn-a5Gl5MGnY if you want to initialize a disk drive's directory for timestamps.

This info comes from <a href="https://www.cpcwiki.eu/index.php/URTC-8_Universal_RTC_for_Z80_computers">URTC-8 Universal RTC for Z80 computers</a> which is a cool project i recommend checking out!

## Download st program
You can download the st program from <a href="https://1drv.ms/u/s!Ag_OGVG92dmohMMlexac5OaM_pFMjA?e=w0GGXe">here</a>




