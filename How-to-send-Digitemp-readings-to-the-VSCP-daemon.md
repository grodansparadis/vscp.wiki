# How to send Digitemp 1-wire readings to the VSCP daemon

[Digitemp](https://www.digitemp.com/) by _Brian C. Lane_ has been a popular tool to read 1-wire temperature sensors like the [DS18B20](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf) for many years now and it is still around. Digitemp does not use the 1-wire support available in the Linux Kernel but instead use USB och serial adapters.

The software is available mainly for Linux but also an unsupported Windows version is available. We describe the Debian distribution Linux version in this document. 

To make use of the software you must must have a 1-wire adapter. The [ds9097u](https://se.farnell.com/maxim-integrated-products/ds9097u-s09/1-tr-dig-com-port-adapter-rs232/dp/2518750?CMP=KNC-GSE-GEN-KWL-No-Audience-08-Oct-20&mckv=KnoEGS95_dc|pcrid|471667924705|&gclid=CjwKCAjwgviIBhBkEiwA10D2jwj6E1txli638X-zcDXSsnemoTXQUZWvjw_xTaQsfQVkSYvGUb9eLBoCAxcQAvD_BwE) is the only option today if you want to buy a ready made adapter. There has been a USB adapter, DS2490, also but I am not sure if it still is on the market. I personally use this adapter. Search the Internet for information on how to build your own. There is some info [here](https://www.edaboard.com/threads/1-wire-to-rs232-serial-interface.259862/).  There is a USB version [here].(https://www.electrokit.com/produkt/1-wire-till-usb-adapter/?gclid=CjwKCAjwgviIBhBkEiwA10D2j3wrlciM6Q3K5gX_Hc6PtsHrfO9utOm0NKUirb4n3r4eFAk9eSR5eBoC-NkQAvD_BwE))

Install digitemp with

```
sudo apt install digitemp
```

Digitemp actually is three executables

 * digitemp_DS2490  - Interfaces DS2490 USB adapter.
 * digitemp_DS9097  - Interfaces passive serial port adapter.
 * digitemp_DS9097U - Interface DS2480B based DS9097U adapter.

The man page for them all is [here](https://manpages.debian.org/stretch/digitemp/digitemp_DS9097.1.en.html).

## Initialize

The first thing you have to do is to find the sensors on the 1-wire bus. You do this with

```
digitemp_DS9097 -i -s /dev/ttyS0
```

Replace _/dev/ttyS0_ with your own serial  device of course. This command will create a configuration file _.digitemprc_ that will look something like this

```bash
TTY USB
READ_TIME 1000
LOG_TYPE 1
LOG_FORMAT "%b %d %H:%M:%S Sensor %s C: %.2C F: %.2F"
CNT_FORMAT "%b %d %H:%M:%S Sensor %s #%n %C"
HUM_FORMAT "%b %d %H:%M:%S Sensor %s C: %.2C F: %.2F H: %h%%"
SENSORS 2
ROM 0 0x10 0xA8 0xAF 0x92 0x01 0x08 0x00 0x61 
ROM 1 0x10 0x3D 0x9D 0x92 0x01 0x08 0x00 0x3C
```

For this _howto_ to work you need to change the **LOG_FORMAT** line to

```bash
LOG_FORMAT "%R %.2C"
```

Last in the file you see the eight byte 1-wire sensor addresses (ROM x).  VSCP has the ability to create a VSCP GUID from this address (described [here](https://grodansparadis.github.io/vscp-doc-spec/#/./vscp_globally_unique_identifiers?id=predefined-vscp-guid39s)). In the digitemp configuration file the addresses are stored least significant byte first and VSCP store everything most significant byte first,  so the the above address should be reversed to be fitted in a VSCP 1-wire GUID, but no other changes are needed in the configuration file for this. It is handle by the script and no change to the Digitemp configuration needs to be done for this. But a good thing to remember.

## The sendvalues script

We use a Python script called **sendvalues** ([sendvalues.py here](https://github.com/grodansparadis/vscp-samples/blob/master/samples/python/sendvalues.py)) to send the temperature values to the VSCP daemon (server). The script needs the hostname for the server where the VSCP daemon is installed, and username and password for a user that have access to the tcp/ip interface.

> **note** If your VSCP Daemon has a version greater or equal to 15.0.0 you need to install the tcp/ip server driver ([vscpl2drv-tcpipsrv](https://github.com/grodansparadis/vscpl2drv-tcpipsrv))to get a tcp/ip interface. This was built into the server in earlier versions.

The sendvalues script expect digitemp data on standard input and we want to use cron to send temperature readings on regular intervals so construct a cron-file with the following content

```bash
* * * * * root cd /root;digitemp_DS2490 -a -q | ./sendvalues.py 192.168.1.7 admin secret
```

> Replace the digitemp executable with the one you use and change _/root_ to the folder where you have your sendvalues script.

And then we copy the file to _/etc/cron.d_. This is all we need to do. Temperature readings for the connected 1-wire sensors will now be sent every minute to the VSCP daemon for further processing.

## Fahrenheit reporting

If you want temperature readings reported in Fahrenheit instead of Celsius you should replace the 

```
LOG_FORMAT "%R %.2C"
```

with

```
LOG_FORMAT "%R %.2F"
```

and also change [line 85](https://github.com/grodansparadis/vscp-samples/blob/97fdb67ad653bb155d5711fee4e0e717a24a3b30/samples/python/sendvalues.py#L85) of the sendvalues script to

to 

```
 datacoding = 0x40 | (2<<3) | 0 
```

This could me made a configurable option in the script as well of course. This is left to the reader as an _exercise_ (I always wanted to write that! : ).


