
# General documents

  * [VSCP Specification](https://grodansparadis.github.io/vscp-doc-spec/)
  * [CANAL - CAN Abstraction Layer](https://grodansparadis.github.io/vscp-doc-canal)

# Installing VSCP software

  * [VSCP apt repository](https://github.com/grodansparadis/vscp/wiki/VSCP-apt-repository): all released VSCP Debian packages for Debian, Raspberry Pi OS and Ubuntu, from https://apt.vscp.org ([manual](https://grodansparadis.github.io/vscp-apt-repo/))

# Software

  * [VSCP works+](https://grodansparadis.github.io/vscp-works-qt/#/)
  * [vscp-cli](https://grodansparadis.github.io/vscp-cli/#/)
  * [VSCP Simulator](https://grodansparadis.github.io/vscp-simulator/#/)

# Daemon software

  * [The VSCP MQTT Daemon](https://grodansparadis.github.io/vscp-mqtt-daemon/#/)
  * [The VSCP tcp/ip Daemon](https://grodansparadis.github.io/vscp-tcpip-daemon/#/)

# Development tools

  * [The VSCP common code](https://grodansparadis.github.io/vscp/#/)
  * [The VSCP Firmware API](https://grodansparadis.github.io/vscp-doc-firmware/)
  * [The VSCP Helper library](https://grodansparadis.github.io/vscp-helper-lib/#/)

# Development resources

## C/C++
  * [Frimware (API/Tools)](https://grodansparadis.github.io/vscp-doc-firmware/)
  * [VSCP Helper library](https://docs.vscp.org/#vscphelper)
  * [sockettcp](https://grodansparadis.github.io/sockettcp/#/)
  * [VSCP events](https://vscp.org/events/)

## Python
  * [pyvscp](https://grodansparadis.github.io/pyvscp)
  * [pyvscphelper](https://grodansparadis.github.io/pyvscphelper)
  * [pyvscpclasses](https://grodansparadis.github.io/pyvscpclasses)
  * [pyvscptypes](https://grodansparadis.github.io/pyvscptypes)
  * [vscp-python-sensor-bme680](https://github.com/grodansparadis/vscp-python-sensor-bme680)
  * [VSCP events](https://vscp.org/events/)

## node.js
  * [node-vscp](https://www.npmjs.com/package/node-vscp)
  * [node-vscp-class](https://www.npmjs.com/package/node-vscp-class)
  * [node-vscp-type](https://www.npmjs.com/package/node-vscp-type)
  * [node-vscp-tcp](https://www.npmjs.com/package/node-vscp-tcp)
  * [node-canal](https://www.npmjs.com/package/node-canal)
  * [VSCP events](https://vscp.org/events/)

## node-red
  * [node-red-contrib-socketcan](https://www.npmjs.com/package/node-red-contrib-socketcan)
  * [node-red-contrib-vscp](https://www.npmjs.com/package/node-red-contrib-socketcan)
  * [node-red-contrib-canal](https://www.npmjs.com/package/node-red-contrib-canal)
  * [node-red-contrib-vscp-tcp](https://www.npmjs.com/package/node-red-contrib-vscp-tcp)
  * [VSCP events](https://vscp.org/events/)

## General Javascript
  * [VSCP Javascript library](https://grodansparadis.github.io/vscp-js/#/)
  * [VSCP events](https://vscp.org/events/)

## Arduino
  * [VscpTcpClient](https://grodansparadis.github.io/arduino-vscptcpclient) 	
  * [vscp-arduino](https://github.com/BlueAndi/vscp-arduino) 	

# Drivers

## Level 1
      
| Driver (repository) | Documentation link | Description |
| ------ | ------------------ | ----------- |
| [vscpl1drv-socketcan](https://github.com/grodansparadis/vscpl1drv-socketcan) | [docs](https://grodansparadis.github.io/vscpl1drv-socketcan) | Linux SocketCAN interfaces |
| [vscpl1drv-can232](https://github.com/grodansparadis/vscpl1drv-can232) | [docs](https://grodansparadis.github.io/vscpl1drv-can232) | Lawicel CAN232 and other slcan serial adapters |
| [vscpl1drv-logger](https://github.com/grodansparadis/vscpl1drv-logger) | [docs](https://grodansparadis.github.io/vscpl1drv-logger) | Logs the frames sent to it to a file |
| [vscpl1drv-can4vscp](https://github.com/grodansparadis/vscpl1drv-can4vscp) | [docs](https://grodansparadis.github.io/vscpl1drv-can4vscp) | CAN4VSCP serial devices (Frankfurt RS-232 and others) |
| [vscpl1drv-peak](https://github.com/grodansparadis/vscpl1drv-peak) | [docs](https://grodansparadis.github.io/vscpl1drv-peak) | PEAK-System CAN interfaces (PCAN-Basic), CAN FD. Windows, Linux, macOS |
| [vscpl1drv-vector](https://github.com/grodansparadis/vscpl1drv-vector) | [docs](https://grodansparadis.github.io/vscpl1drv-vector) | Vector Informatik CAN interfaces (XL Driver Library), CAN FD. Windows |
| [vscpl1drv-systeccan](https://github.com/grodansparadis/vscpl1drv-systeccan) | [docs](https://grodansparadis.github.io/vscpl1drv-systeccan) | SYS TEC USB-CANmodul interfaces. Windows |
| [vscpl1drv-tinycan](https://github.com/grodansparadis/vscpl1drv-tinycan) | [docs](https://grodansparadis.github.io/vscpl1drv-tinycan) | Tiny-CAN interfaces (MHS Elektronik). Windows, Linux |
| [vscpl1drv-virtualcan](https://github.com/grodansparadis/vscpl1drv-virtualcan) | [docs](https://grodansparadis.github.io/vscpl1drv-virtualcan) | The Qt virtual CAN bus (shared with Qt CAN bus programs), CAN FD. Windows, Linux, macOS |
| [vscpl1drv-template](https://github.com/grodansparadis/vscpl1drv-template) | [docs](https://grodansparadis.github.io/vscpl1drv-template) | Template for new Level I drivers (a loopback driver) |
| [vscpl1drv-xap](https://github.com/grodansparadis/vscpl1drv-xap) | | XAP support (deprecated) |
| [vscpl1drv-zanthic](https://github.com/grodansparadis/vscpl1drv-zanthic) | [docs](https://grodansparadis.github.io/vscpl1drv-zanthic) | Zanthic CAN-4-USB adapter interface |
| [vscpl1drv-vectorxl](https://github.com/grodansparadis/vscpl1drv-vectorxl) | | Vector XL CAN adapter interface (archived, use vscpl1drv-vector) |
| [vscpl1drv-usb2can](https://github.com/grodansparadis/vscpl1drv-usb2can) | [docs](https://grodansparadis.github.io/vscpl1drv-usb2can) | 8devices USB2CAN adapter interface |
| [vscpl1drv-tellstick](https://github.com/grodansparadis/vscpl1drv-tellstick) | | Tellstick API interface (deprecated) |
| [vscpl1drv-syslog](https://github.com/grodansparadis/vscpl1drv-syslog) | [docs](https://grodansparadis.github.io/vscpl1drv-syslog) | Turns syslog messages (isdn4linux calls) into VSCP events |
| [vscpl1drv-serial](https://github.com/grodansparadis/vscpl1drv-serial) | | General serial line interface |
| [vscpl1drv-rs485](https://github.com/grodansparadis/vscpl1drv-rs485) | [docs](https://grodansparadis.github.io/vscpl1drv-rs485) | RS-485 master bus driver |
| [vscpl1drv-proximity](https://github.com/grodansparadis/vscpl1drv-proximity) | [docs](https://grodansparadis.github.io/vscpl1drv-proximity) | Bluetooth proximity (unfinished experiment, not a working driver) |
| [vscpl1drv-lincan](https://github.com/grodansparadis/vscpl1drv-lincan) | | Lincan adapter support |
| [vscpl1drv-ixxatvc2](https://github.com/grodansparadis/vscpl1drv-ixxatvc2) | [docs](https://grodansparadis.github.io/vscpl1drv-ixxatvc2) | IXXAT CAN adapters through the IXXAT VCI 2 driver |
| [vscpl1drv-css](https://github.com/grodansparadis/vscpl1drv-css) | | CCS CAN adapter support |
| [vscpl1drv-apox](https://github.com/grodansparadis/vscpl1drv-apox) | | Apox CAN adapter support |
| [vscpl1drv-lirc](https://github.com/grodansparadis/vscpl1drv-lirc) | | Lirc support |

## Level 2
      
| Driver (repository) | Documentation link | Description | 
| ------ | ------------------ | ----------- | 
| [vscpl2drv-tcpiplink](https://github.com/grodansparadis/vscpl2drv-tcpiplink) | [docs](https://grodansparadis.github.io/vscpl2drv-tcpiplink) | VSCP tcp/ip link support | 
| [vscpl2drv-tcpipsrv](https://github.com/grodansparadis/vscpl2drv-tcpipsrv) 	| [docs](https://grodansparadis.github.io/vscpl2drv-tcpipsrv) | VSCP tcp/ip link server support | 
| [vscpl2drv-websocksrv](https://github.com/grodansparadis/vscpl2drv-websocksrv) | [docs](https://grodansparadis.github.io/vscpl2drv-websocksrv) | 	Support for websocket(ws1/ws2) interface | 
| [vscpl2drv-websrv](https://github.com/grodansparadis/vscpl2drv-websrv) 	| [docs](https://grodansparadis.github.io/vscpl2drv-websrv) | Support for web interface | 
| [vscpl2drv-automation](https://github.com/grodansparadis/vscpl2drv-automation) | [docs](https://grodansparadis.github.io/vscpl2drv-automation) | 	VSCP automation support | 
| [vscpl2drv-logger](https://github.com/grodansparadis/vscpl2drv-logger) 	| [docs](https://grodansparadis.github.io/vscpl2drv-logger) | VSCP logging support | 
| [vscpl2drv-sim](https://github.com/grodansparadis/vscpl2drv-sim) 	| [docs](https://grodansparadis.github.io/vscpl2drv-sim) | VSCP simulation support | 
| [vscpl2drv-raweth](https://github.com/grodansparadis/vscpl2drv-raweth) 	| [docs](https://grodansparadis.github.io/vscpl2drv-raweth) | VSCP raw ethernet support | 
| [vscpl2drv-socketcan](https://github.com/grodansparadis/vscpl2drv-socketcan) 	| [docs](https://grodansparadis.github.io/vscpl2drv-socketcan) | VSCP socketcan support | 
| [vscpl2drv-lmsensors](https://github.com/grodansparadis/vscpl2drv-lmsensors) 	| [docs](https://grodansparadis.github.io/vscpl2drv-lmsensors) | VSCP file sensor (like lm-sensors) support | 
| [vscpl2drv-table](https://github.com/grodansparadis/vscpl2drv-table) 	| [docs](https://grodansparadis.github.io/vscpl2drv-table) | VSCP measurement value database functionality | 
| [vscpl2drv-mqtt](https://github.com/grodansparadis/vscpl2drv-mqtt) 	| [docs](https://grodansparadis.github.io/vscpl2drv-mqtt) | VSCP MQTT | 
| [vscpl2drv-dm](https://github.com/grodansparadis/vscpl2drv-dm) 	| [docs](https://grodansparadis.github.io/vscpl2drv-dm) | VSCP decision matrix support | 
| [vscpl2drv-variable](https://github.com/grodansparadis/vscpl2drv-variable) 	| [docs](https://grodansparadis.github.io/vscpl2drv-variable) | VSCP remote variable support | 
| [vscpl2drv-udp](https://github.com/grodansparadis/vscpl2drv-udp) 	| [docs](https://grodansparadis.github.io/vscpl2drv-udp) | VSCP UDP support | 
| [vscpl2drv-parallel](https://github.com/grodansparadis/vscpl2drv-parallel) 	| [docs](https://grodansparadis.github.io/vscpl2drv-parallel) | VSCP parallel port support | 
| [vscpl2drv-btdetect](https://github.com/grodansparadis/vscpl2drv-btdetect) 	| [docs](https://grodansparadis.github.io/vscpl2drv-btdetect) | VSCP Bluetooth detect support | 
| [vscpl2drv-1wire](https://github.com/grodansparadis/vscpl2drv-1wire) 	| [docs](https://grodansparadis.github.io/vscpl2drv-1wire) | VSCP 1-wire support | 
| [vscpl2drv-rpimax6675](https://github.com/grodansparadis/vscpl2drv-rpimax6675) | [docs](https://grodansparadis.github.io/vscpl2drv-rpimax6675) | 	VSCP max-6675 interfacing support for Raspberry Pi | 
| [vscpl2drv-rpilcd](https://github.com/grodansparadis/vscpl2drv-rpilcd) 	| [docs](https://grodansparadis.github.io/vscpl2drv-rpilcd) | VSCP LCD interfacing support for Raspberry Pi | 
| [vscpl2drv-rpigpio](https://github.com/grodansparadis/vscpl2drv-rpigpio) | [docs](https://grodansparadis.github.io/vscpl2drv-rpigpio) | 	VSCP GPIO interfacing support for Raspberry Pi | 
| [vscpl2drv-energy-p1](https://github.com/grodansparadis/vscpl2drv-energy-p1) | [docs](https://grodansparadis.github.io/vscpl2drv-energy-p1) | Interface to power meter P1 interface (HANPORT) | 
| [vscpl2drv-rs485](https://github.com/grodansparadis/vscpl2drv-rs485) | [docs](https://grodansparadis.github.io/vscpl2drv-rs485) | RS-485 master bus driver |
| [vscpl2drv-db](https://github.com/grodansparadis/vscpl2drv-db) | [docs](https://grodansparadis.github.io/vscpl2drv-db) | Saves selected VSCP events in a database: SQLite, PostgreSQL, MariaDB/MySQL or Microsoft SQL Server (through ODBC) |
| [vscpl2drv-alarm](https://github.com/grodansparadis/vscpl2drv-alarm) | [docs](https://grodansparadis.github.io/vscpl2drv-alarm) | A VSCP Level II driver that raises alarms from VSCP events |


# Reference hardware and firmware
  * [Paris - Relay Module ](http://grodansparadis.github.io/can4vscp-paris/)
  * [Kelvin NTC10KA](http://grodansparadis.github.io/can4vscp-kelvin-ntc10k/#/)
  * [Kelvin 1-Wire](http://grodansparadis.github.io/can4vscp-kelvin-1wire/#/)
  * [Frankfurt RS-232](http://grodansparadis.github.io/can4vscp-frankfurt-rs232/#/)
  * [Odessa](http://grodansparadis.github.io/can4vscp-odessa/#/)
  * [Beijing](http://grodansparadis.github.io/can4vscp-beijing/#/)
  * [Accra](http://grodansparadis.github.io/can4vscp-accra/#/)
  * [Vilnius](http://grodansparadis.github.io/can4vscp-vilnius/#/)
  * [San Fransisco](http://grodansparadis.github.iocan4vscp-sanfrancisco-barometer/#/)
  * [CAN4VSCP Power Injector](http://grodansparadis.github.io/can4vscp-power-injector/#/)
  * [A bare metal port of VSCP firmware to Kinetis](https://github.com/gallowaa/can4vscp_frdm_bm)
  * [MQX RTOS port of VSCP firmware to Kinetis](https://github.com/gallowaa/can4vscp_frdm_rtos)
  * [vscp-smart-han-port-interface](https://grodansparadis.github.io/vscp-smart-han-port-interface/#/)

# Misc. scripts
  * [vscp-python-sensor-bme680](https://github.com/grodansparadis/vscp-python-sensor-bme680) 	Python interface script for the BME-680 sensor.
  * [pyvscp-p1-power-meter](https://pypi.org/project/pyvscp-p1-power-meter/) Support for HANPORT/P1 power meter interface
  * [vscp-python-sensorpuck](https://github.com/grodansparadis/vscp-python-sensorpuck) Interface to Silicom Labs Sensorpuck (Live demo included)


# Third party documentation
  * [vscp-framework](https://github.com/BlueAndi/vscp-framework)
  * [vscp-arduino](https://github.com/BlueAndi/vscp-arduino)
  * [uvscpd](https://github.com/mzanders/uvscpd)
  * [VSCP SWALI framework](https://github.com/mzanders/swali)
  * [VSCP4HASS - VSCP communication for Home Assistant](https://github.com/mzanders/vscp4hass)

# Auto generated files 
  * [Latest](https://vscp.org/events/) - Auto generated files for VSCP class/type definitions as headers, databases, etc is always downloadable and up to date with the specification at [https://vscp.org/events/erated files](https://vscp.org/events/)](https://vscp.org/events/)](https://vscp.org/events/)
