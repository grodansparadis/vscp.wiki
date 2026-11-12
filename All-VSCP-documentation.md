
## General documents

### VSCP Specification
  * Latest: https://grodansparadis.github.io/vscp-doc-spec/

### CANAL - CAN Abstraction Layer
  * Latest: [CANAL - CAN Abstraction Layer](https://grodansparadis.github.io/vscp-doc-canal)

## Software

### VSCP works+
  * Latest: https://grodansparadis.github.io/vscp-works-qt/#/
  
### VSCP Simulator
  * Latest: https://grodansparadis.github.io/vscp-simulator/#/  

## Daemon software

### The VSCP MQTT Daemon
  * Latest: The VSCP MQTT Daemon

### The VSCP tcp/ip Daemon
  * Latest: https://grodansparadis.github.io/vscp-tcpip-daemon/#/

## Development

### The VSCP common code
  * Latest:  https://grodansparadis.github.io/vscp/#/

### The VSCP Firmware API
  * Latest: https://grodansparadis.github.io/vscp-doc-firmware/

### The VSCP Helper library
  * Latest: https://grodansparadis.github.io/vscp-helper-lib/#/

### Development resources

#### C/C++
  * [Frimware (API/Tools)](https://grodansparadis.github.io/vscp-doc-firmware/)
  * [VSCP Helper library](https://docs.vscp.org/#vscphelper)
  * [sockettcp](https://grodansparadis.github.io/sockettcp/#/)
  * [VSCP events](https://vscp.org/events/)

#### Python
  * [pyvscp](https://grodansparadis.github.io/pyvscp)
  * [pyvscphelper](https://grodansparadis.github.io/pyvscphelper)
  * [pyvscpclasses](https://grodansparadis.github.io/pyvscpclasses)
  * [pyvscptypes](https://grodansparadis.github.io/pyvscptypes)
  * [vscp-python-sensor-bme680](https://github.com/grodansparadis/vscp-python-sensor-bme680)
  * [VSCP events](https://vscp.org/events/)

#### node.js
  * [node-vscp](https://www.npmjs.com/package/node-vscp)
  * [node-vscp-class](https://www.npmjs.com/package/node-vscp-class)
  * [node-vscp-type](https://www.npmjs.com/package/node-vscp-type)
  * [node-vscp-tcp](https://www.npmjs.com/package/node-vscp-tcp)
  * [node-canal](https://www.npmjs.com/package/node-canal)
  * [VSCP events](https://vscp.org/events/)

#### node-red
  * [node-red-contrib-socketcan](https://www.npmjs.com/package/node-red-contrib-socketcan)
  * [node-red-contrib-vscp](https://www.npmjs.com/package/node-red-contrib-socketcan)
  * [node-red-contrib-canal](https://www.npmjs.com/package/node-red-contrib-canal)
  * [node-red-contrib-vscp-tcp](https://www.npmjs.com/package/node-red-contrib-vscp-tcp)
  * [VSCP events](https://vscp.org/events/)

#### General Javascript
  * [VSCP Javascript library](https://grodansparadis.github.io/vscp-js/#/)
  * [VSCP events](https://vscp.org/events/)



### Drivers

#### Level 1
      
| Driver | Description |
| ------ | ----------- |
| [vscpl1drv-socketcan](https://github.com/grodansparadis/vscpl1drv-socketcan) 	| Socketcan interface
| [vscpl1drv-can232](https://github.com/grodansparadis/vscpl1drv-can232) 	| CAN232 (slcan) interface
| [vscpl1drv-logger](https://github.com/grodansparadis/vscpl1drv-logger) 	| Logging
| [vscpl1drv-can4vscp](https://github.com/grodansparadis/vscpl1drv-can4vscp) 	| CAN4VSCP interface
| [vscpl1drv-xap](https://github.com/grodansparadis/vscpl1drv-xap) 	| XAP support (deprecated)
| [vscpl1drv-zanthic](https://github.com/grodansparadis/vscpl1drv-zanthic) 	| Zanthic CAN adapter interface
| [vscpl1drv-vectorxl](https://github.com/grodansparadis/vscpl1drv-vectorxl) 	| Vector XL CAN adapter interface
| [vscpl1drv-vector](https://github.com/grodansparadis/vscpl1drv-vector) 	| Vector CAN adapter interface
| [vscpl1drv-usb2can](https://github.com/grodansparadis/vscpl1drv-usb2can) 	| USB2CAN adapter interface
| [vscpl1drv-tellstick](https://github.com/grodansparadis/vscpl1drv-tellstick) 	| Tellstick API interface (deprecated)
| [vscpl1drv-syslog](https://github.com/grodansparadis/vscpl1drv-syslog) 	| Syslog interface
| [vscpl1drv-serial](https://github.com/grodansparadis/vscpl1drv-serial) 	| General serial line interface
| [vscpl1drv-rs485](https://github.com/grodansparadis/vscpl1drv-rs485) 	| RS-485 interface
| [vscpl1drv-proximity](https://github.com/grodansparadis/vscpl1drv-proximity) 	| Proximity
| [vscpl1drv-peak](https://github.com/grodansparadis/vscpl1drv-peak) 	| PEAK CAN adapter support
| [vscpl1drv-lincan](https://github.com/grodansparadis/vscpl1drv-lincan) 	| Lincan adapter support
| [vscpl1drv-ixxatvc2](https://github.com/grodansparadis/vscpl1drv-ixxatvc2) 	| IXXAT VC2 CAN adapter support
| [vscpl1drv-css](https://github.com/grodansparadis/vscpl1drv-css) 	| CCS CAN adapter support
| [vscpl1drv-apox](https://github.com/grodansparadis/vscpl1drv-apox) 	| Apox CAN adapter support
| [vscpl1drv-lirc](https://github.com/grodansparadis/vscpl1drv-lirc) 	| Lirc support

#### Level 2
      
| Driver | Description | 
| ------ | ----------- | 
| [vscpl2drv-tcpiplink](https://github.com/grodansparadis/vscpl2drv-tcpiplink) 	| VSCP tcp/ip link support | 
| [vscpl2drv-tcpipsrv](https://github.com/grodansparadis/vscpl2drv-tcpipsrv) 	| VSCP tcp/ip link server support | 
| [vscpl2drv-websocksrv](https://github.com/grodansparadis/vscpl2drv-websocksrv) | 	Support for websocket(ws1/ws2) interface | 
| [vscpl2drv-websrv](https://github.com/grodansparadis/vscpl2drv-websrv) 	| Support for web interface | 
| [vscpl2drv-automation](https://github.com/grodansparadis/vscpl2drv-automation) | 	VSCP automation support | 
| [vscpl2drv-logger](https://github.com/grodansparadis/vscpl2drv-logger) 	| VSCP logging support | 
| [vscpl2drv-sim](https://github.com/grodansparadis/vscpl2drv-sim) 	| VSCP simulation support | 
| [vscpl2drv-raweth](https://github.com/grodansparadis/vscpl2drv-raweth) 	| VSCP raw ethernet support | 
| [vscpl2drv-socketcan](https://github.com/grodansparadis/vscpl2drv-socketcan) 	| VSCP socketcan support | 
| [vscpl2drv-lmsensors](https://github.com/grodansparadis/vscpl2drv-lmsensors) 	| VSCP file sensor (like lm-sensors) support | 
| [vscpl2drv-table](https://github.com/grodansparadis/vscpl2drv-table) 	| VSCP measurement value database functionality | 
| [vscpl2drv-mqtt](https://github.com/grodansparadis/vscpl2drv-mqtt) 	| VSCP MQTT | 
| [vscpl2drv-dm](https://github.com/grodansparadis/vscpl2drv-dm) 	| VSCP decision matrix support | 
| [vscpl2drv-variable](https://github.com/grodansparadis/vscpl2drv-variable) 	| VSCP remote variable support | 
| [vscpl2drv-udp](https://github.com/grodansparadis/vscpl2drv-udp) 	| VSCP UDP support | 
| [vscpl2drv-parallel](https://github.com/grodansparadis/vscpl2drv-parallel) 	| VSCP parallel port support | 
| [vscpl2drv-btdetect](https://github.com/grodansparadis/vscpl2drv-btdetect) 	| VSCP bluetooth detect support | 
| [vscpl2drv-1wire](https://github.com/grodansparadis/vscpl2drv-1wire) 	| VSCP 1-wire support | 
| [vscpl2drv-rpimax6675](https://github.com/grodansparadis/vscpl2drv-rpimax6675) | 	VSCP max-6675 interfacing support for Raspberry Pi | 
[vscpl2drv-rpilcd](https://github.com/grodansparadis/vscpl2drv-rpilcd) 	| VSCP LCD interfacing support for Raspberry Pi | 
[vscpl2drv-rpigpio](https://github.com/grodansparadis/vscpl2drv-rpigpio) | 	VSCP GPIO interfacing support for Raspberry Pi | 
[vscpl2drv-energy-p1](https://github.com/grodansparadis/vscpl2drv-energy-p1) | 	Interface to power meter P1 interface (HANPORT) | 




  