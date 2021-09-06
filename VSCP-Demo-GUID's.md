# VSCP Demo GUID's

## Why?
I (Åke, maintainer of VSCP) has decided to put most of the data generated in our house/office out  to the VSCP demo MQTT broker. Why? you may ask. The reason is to make real time VSCP data available to experiment with, without having a local hardware setup available. I will also try to describe the setups but this may take some time.

## Servers and sensor nodes

| GUID | Description (hardware name) |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:00:00:xx:xx` | [Lynx](lynx) |
| `25:00:00:00:00:00:00:00:00:00:00:00:01:00:xx:xx` | [Wolf](wolf) |
| `25:00:00:00:00:00:00:00:00:00:00:00:02:00:xx:xx` | [Beaglebone1](beaglebone1) |
| `25:00:00:00:00:00:00:00:00:00:00:00:03:00:xx:xx` | [Pi1 Daemon](pi1) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:40:59:96:xx:xx` | [Pi1 machine](pi1) 
| `25:00:00:00:00:00:00:00:00:00:00:00:04:00:xx:xx` | [Pi2 VSCP Daemon](pi2) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:C9:69:7A:xx:xx` | [Pi2 machine](pi2) |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:00:xx:xx` | Pi2 - [CAN4VSCP driver](https://github.com/grodansparadis/vscpl1drv-can4vscp) interface (Temperatures) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:xx:xx` | [Pi3 VSCP Daemon](pi3) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:xx:xx` | [Pi3 machine](pi3) |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:00:xx:xx` | [Pi4 VSCP Daemon](pi4) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:0a:11:62:xx:xx` | [Pi4 machine](pi4) This is the Raspberry Pi itself. Heartbeats on similar use this GUID. Address is based on IP address |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:00:00:00` | |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:01:00:00` | GUID for Level I [CAN4VSCP driver](https://github.com/grodansparadis/vscpl1drv-can4vscp). |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:01:00:01` | GUID for node [Kelvin NTC10K](https://github.com/grodansparadis/can4vscp_kelvin_ntc10k) module inside fridge with nickname=1.<br><br>There is three temperature sensors.<br>Sensorindex=0 for the on board temperature sensor.<br>Sensorindex=1 for the fridge temperature sensor.<br>Sensorindex=2 for the compressor temperature sensor.<br> Sensorindex=4 for kitchen temperature sensor. |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:01:00:02` | GUID for node with nickname=2. [Paris relay module](https://github.com/grodansparadis/can4vscp_paris) controlling relays for workshop lights. |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:01:00:03` | GUID for node with nickname=3. [Paris relay module](https://github.com/grodansparadis/can4vscp_paris) controlling relay in the fridge. |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:01:00:04` | GUID for node with nickname=4. [Beijing I/O module](https://github.com/grodansparadis/can4vscp_beijing) in refrigerator. Controls compressor and light on refrigerator. |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:01:00:05` | GUID for node with nickname=5, [Kelvin NTC10K](https://github.com/grodansparadis/can4vscp_kelvin_ntc10k) in refrigerator.<br> There is three temperature sensors.<br>Sensorindex=0 for on board sensor.<br>Sensorindex=1 for upper cabin.<br>Sensorindex=2 for lower cabin. |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:0A:11:62:00:00` | Heartbeat from Pi4 |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:0A:11:62:00:01` | CPU temperature of Pi4 |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:0A:11:62:00:02` | GPU Temperature of Pi4 |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:01:xx:xx` | Pi4 - [CAN4VSCP driver](https://github.com/grodansparadis/vscpl1drv-can4vscp) interface (Kitchen) |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:02:xx:xx` | Pi4 - Level I logger interface |
| `25:00:00:00:00:00:00:00:00:00:00:00:07:00:xx:xx` | [Pi5 VSCP Daemon](pi5) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:00:xx:xx` | [Pi6 VSCP Daemon](pi6) |
| `25:00:00:00:00:00:00:00:00:00:00:00:09:00:xx:xx` | [Pi7 VSCP Daemon](pi7) |
| `25:00:00:00:00:00:00:00:00:00:00:00:0A:00:xx:xx` | [Pi8 VSCP Daemon](pi8) |
| `25:00:00:00:00:00:00:00:00:00:00:00:0B:00:xx:xx` | [Pi9 VSCP Daemon](pi9) |
| `25:00:00:00:00:00:00:00:00:00:00:00:0C:00:xx:xx` | [Pi10 VSCP Daemon](pi10) |
| `25:00:00:00:00:00:00:00:00:00:00:00:0D:00:xx:xx` | [Pi11 VSCP Daemon](pi11) |
| `25:00:00:00:00:00:00:00:00:00:00:00:0E:00:xx:xx` | [Pi12 VSCP Daemon](pi12) |
| `25:00:00:00:00:00:00:00:00:00:00:00:0F:00:xx:xx` | Reserved |
| `25:00:00:00:00:00:00:00:00:00:00:00:10:00:xx:xx` | Reserved |
| `25:00:00:00:00:00:00:00:00:00:00:00:11:00:xx:xx` | Reserved |
| `25:00:00:00:00:00:00:00:00:00:00:00:20:00:xx:xx` | vscp1 server VSCP Daemon |
| `25:00:00:00:00:00:00:00:00:00:00:00:21:00:xx:xx` | vscp2 server VSCP Daemon |
| `25:00:00:00:00:00:00:00:00:00:00:00:22:00:xx:xx` | vscp3 server VSCP Daemon |

## Tasmota based device in main bedroom

| GUID | Description (hardware name) |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:01:94:07:2F:6A:xx:xx` | Tasmota in Bedroom |

## Tasmota based device in cold cellar
| GUID | Description (hardware name) |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:01:94:07:31:D0:xx:xx` | Tasmota in cold cellar |

## Tasmota based device in cold cellar
| GUID | Description (hardware name) |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:01:94:07:2F:6A:xx:xx` | Tasmota in garage |

## ESP8266 base device in postbox
| GUID | Description (hardware name) |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:5C:CF:7F:07:76:03:xx:xx` | Postbox ESP8266 |

## Soft services

| GUID | Description (hardware name) |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:31:00:00:01` | SMHI Weather forecasts |
| `25:00:00:00:00:00:00:00:00:00:00:00:31:00:00:02` | YR Weather forecasts |
| `25:00:00:00:00:00:00:00:00:00:00:00:33:00:00:03` | NOA Weather forecasts |

## Sensor puck

| GUID | Description (hardware name) |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:00` | Readings from a Silicon Labs Bluetooth Sensorpuck. RSSI, Humidity, Temperature, Ambient light, UV index and Battery voltage in our server room. Note that this GUID is fully transparently based on the Bluetooth id of the Sensor puck.
Software is here https://github.com/grodansparadis/vscp-python-sensorpuck |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:01` | Temperature |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:02` | Humidity  |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:03` | Light intensity |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:04` | UV Index |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:05` | Battery voltage |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:06` | Dew point  |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:07` | Reserved |
| `FF:FF:FF:FF:FF:FF:FF:F7:D4:81:CA:E1:4A:AA:00:08` | RSSI |