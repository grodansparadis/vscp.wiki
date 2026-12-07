# VSCP Demo GUID's

## Why?
I (Åke, maintainer of VSCP) has decided to put most of the data generated in our house/office out  to the VSCP demo MQTT broker. Why? you may ask. The reason is to make real time VSCP data available to experiment with, without having a local hardware setup available. I will also try to describe the setups but this may take some time.

## Where
The sensor data is published to the _demo.vscp.org_ broker and also to the _test.mosquitto.org_ broker. Connect info is here [[VSCP Demo server]]

## Servers and sensor nodes

### Lynx server 

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:00:00:xx:xx` | [Lynx](lynx) VSCP Dameon |
| `FF:FF:FF:FF:FF:FF:FF:FE:00:1F:29:35:61:6C:xx:xx` | [Lynx](lynx) Machine |
| `FF:FF:FF:FF:FF:FF:FF:FE:00:1F:29:35:61:6C:00:00` | [Lynx](lynx) Heartbeat |

---

### Wolf server

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:01:00:xx:xx` | [Wolf](wolf) |

---

### Beaglebone black 1

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:02:00:xx:xx` | [Beaglebone1](beaglebone1) |

---

### Raspberry Pi 1

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:03:00:xx:xx` | [Pi1 Daemon](pi1) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:40:59:96:xx:xx` | [Pi1 machine](pi1) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:40:59:96:00:00` | [Pi1 heartbeat](pi1) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:40:59:96:00:01` | [Pi1 CPU temperature](pi1) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:40:59:96:00:02` | [Pi1 GPU temperature](pi1) |
| `FF:FF:FF:FF:FF:FF:FF:FF:61:00:08:01:92:AF:A8:10` | Digitemp DS2489 onewire reading - Green House South |
| `FF:FF:FF:FF:FF:FF:FF:FF:3C:00:08:01:92:9D:3D:10` | Digitemp DS2490 onewire reading - Office |

---

### Raspberry Pi 2

| GUID | Sensorindex | Description |
| :----: | :---------: |--------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:00:xx:xx` | -- | [Pi2 VSCP Daemon](pi2) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:C9:69:7A:xx:xx` | -- | [Pi2 machine](pi2) |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:01:xx:xx` | -- | Pi2 - [CAN4VSCP driver](https://github.com/grodansparadis/vscpl1drv-can4vscp) interface (Temperatures) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:C9:69:7A:00:00` | 0 | Pi2 Heartbeat |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:C9:69:7A:00:01` | 0 | Pi2 CPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:C9:69:7A:00:02` | 0 | Pi2 GPU temperature |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:1:00:02` | 0 | Temperature Office |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:1:00:02` | 1 | Temperature Air south |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:1:00:02` | 2 | Temperature programmers desk |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:1:00:02` | 3 | Temperature lab desk |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:1:00:02` | 4 | Temperature Compost 1 |
| `25:00:00:00:00:00:00:00:00:00:00:00:04:1:00:02` | 5 | Temperature Compost 2 |

---

### Raspberry Pi 3

| GUID | Sensor index | Description |
| :----: | :-----------: |--------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:xx:xx` | - | [Pi3 machine](pi3) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:00` | 0 | Pi3 Heartbeat |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:01` | 0 | Pi3 CPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:02` | 0 | Pi3 GPU temperature |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:xx:xx` | - | [Pi3 VSCP Daemon](pi3) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:xx:xx` | - | [CAN4VSCP driver](https://github.com/grodansparadis/vscpl1drv-can4vscp) and devices on CAN4VSCP bus. |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:00:01` | 0 | Fist Rate Wind Speed (raw data) - [Accra counter module](https://www.grodansparadis.com/accra/accra.html) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:00:01` | 1 | Sparc Fun Windspeed (raw data) - [Accra counter module](https://www.grodansparadis.com/accra/accra.html) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:00:01` | 2 | Rain sensor (raw data) - [Accra counter module](https://www.grodansparadis.com/accra/accra.html) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:00:02` | 0 | Temperature Garage Upper - [Kelvin NTC10K module](https://www.grodansparadis.com/kelvinntc10k/kelvin_ntc10ka.html) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:00:02` | 4 | Temperature Garage Lower - [Kelvin NTC10K module](https://www.grodansparadis.com/kelvinntc10k/kelvin_ntc10ka.html) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:00:03` | 0 | Sparc Fun wind direction (raw data) - [Vilnius A/D module](https://www.grodansparadis.com/vilnius/vilnius.html) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:00:03` | 1 | First Rate Wind direction (raw data) - [Vilnius A/D module](https://www.grodansparadis.com/accra/accra.html) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:01:00:03` | 2 | First Rate Wind speed (raw data) - [Vilnius A/D module](https://www.grodansparadis.com/accra/accra.html) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:03` | 0 | Temperature in garage from BME680 (C) - [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6 ](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type6)|	
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:03` | 1 | Humidity in garage from BME680 (%) - [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_HUMIDITY=35 ](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type35)|
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:03` | 2 | Raw pressure in garage from BME680 (Pa) -  [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_PRESSURE=12 ](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type12) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:03` | 3 | Sea level pressure in garage from BME680 (Pa) - [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_RESISTANCE=12 ](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type12)|
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:03` | 4 | Gas concentration in garage from BME680 (Ohm) - [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ELECTRICAL_RESISTANCE=18 ](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type18) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:03` | 5 | Altitude (calculated) in garage from BME680 (m) - [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ALTITUDE=51 ](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type51) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:03` | 6 | Dew point in garage from BME680 (C) - [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_DEWPOINT=49 ](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type49) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:04` | 0 | upper temperature (Garage). NTC sensor |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:AF:06:38:00:04` | 4 | Mounting box temperature (Garage). 1-wire sensor (DS18B20) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:01` | 0 | Wind Speed Sparc Fun sensor (Count) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:01` | 1 | Windspeed daily Max (Sparc Fun) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:01` | 2 | Windspeed daily Min (Sparc Fun) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:01` | 3 | Windspeed daily Average (Sparc Fun |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:02` | 0 | Wind Speed Firstrate (Analog) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:02` | 1 | Windspeed 24h Max (Firstrate analog) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:03` | 2 | Windspeed 24h Min (Firstrate analog) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:03` | 3 | Windspeed 24h average (Firstrate analog) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:03` | 0 | Wind Speed Firstrate (Count) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:03` | 1 | Windspeed 24h Max (Firstrate cnt) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:03` | 2 |  Windspeed 24h Min (Firstrate cnt) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:03` | 3 |  Windspeed 24h average (Firstrate cnt) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:04` | 0 |  Wind Direction Sparc Fun (Analog) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:05` | 0 |  Wind Direction Firstrate (Analog) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:06` | 0 |  Rain sensor Sparc Fun (Count) |
| `25:00:00:00:00:00:00:00:00:00:00:00:05:00:01:07` | 0 |  Rain sensor ESP32 (Count) |

### Modules

### Events


#### Events


---

### Raspberry Pi 4

| GUID | Description |
| ---- | --------------------------- |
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
| `25:00:00:00:00:00:00:00:00:00:00:00:06:02:00:08` | BME680 sensor |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:01:xx:xx` | Pi4 - [CAN4VSCP driver](https://github.com/grodansparadis/vscpl1drv-can4vscp) interface (Kitchen) |
| `25:00:00:00:00:00:00:00:00:00:00:00:06:02:xx:xx` | Pi4 - Level I logger interface |


---

### Raspberry Pi 5

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:07:00:xx:xx` | [Pi5 VSCP Daemon](pi5) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:CF:3A:15:xx:xx` | [Pi5 machine](pi5)  |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:CF:3A:15:00:00` | [Pi5](pi5) heartbeat |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:CF:3A:15:00:01` | [Pi5](pi5) CPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:CF:3A:15:00:02` | [Pi5](pi5) GPU temperature |


#### Modules

| nodeid | Module |
| ---- | --------------------------- |
| 1 | Beijing IO Controller |
| 2 | Vilnius A/D module |
| 3 | Kelvin NTC10K (furnace) |
| 4 | Paris Relay controller (water, exterior lamp) |
| 5 | Accra Counter module (water) |
| 6 | Kelvin NTC10K (water) |

#### Events 

#### Temperatures CLASS1.MEASUREMENT, TYPE=Temperature (10/6)

**GUID:** FF:FF:FF:FF:FF:FF:FF:F5:01:00:00:00:00:00:00:06

Reading from Kelvin NTC10K module

| Sensor index | Description |
| ----- | ----------- |
| 1 | Currently not used. |
| 2 | Currently not used. |
| 3 | Currently not used. |
| 4 | Currently not used. |
| 5 | Currently not used. |



##### Turn off - [CLASS1.CONTROL](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control) 0x001E, 30, Type: [TURNOFF](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control?id=type6) 0x0006, 6

Event is sent from a Kelvin NTC10K when the boiler core temp is above the set max value. It is sent every second as long as this condition holds. Nodes that acknowledge this event (here a Paris relay node) respond with a Class: [CLASS1.INFORMATION](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information) 0x0014, 20,  Type: [ON](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type5) 0x0005, 5, event.

**GUID:** FF:FF:FF:FF:FF:FF:FF:F5:01:00:00:00:00:00:00:06

##### Turn on - [CLASS1.CONTROL](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control) 0x001E, 30, Type: [TURNON](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control?id=type5) 0x0005, 5

Event is sent from a Kelvin NTC10K when the boiler core temp is below the set hysteresis value. It is sent every second as long as this condition holds. Nodes that acknowledge this event (here a Paris relay node) respond with a Class: [CLASS1.INFORMATION](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information) 0x0014, 20,  Type: [ON](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type3) 0x0003, 3, event.

**GUID:** FF:FF:FF:FF:FF:FF:FF:F5:01:00:00:00:00:00:00:06

##### Count - [CLASS1.MEASUREMENT](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement) 0x000A, 10
Type: [COUNT](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type1) 0x0001, 1

**GUID:** FF:FF:FF:FF:FF:FF:FF:F5:01:00:00:00:00:00:00:05

Warm water usage counter value. One count for every ten liters.

---

### Raspberry Pi 6

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:00:xx:xx` | [Pi6 VSCP Daemon](pi6) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:8B:57:15:xx:xx` | [Pi6 machine](pi6)  |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:8B:57:15:00:00` | [Pi6](pi6) heartbeat |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:8B:57:15:00:01` | [Pi6](pi6) CPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:8B:57:15:00:02` | [Pi6](pi6) GPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:8B:57:15:00:03` | Pi6 Air temperature 1-wire (C) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:8B:57:15:00:04` | Pi6 Illuminance west (lux) |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:8B:57:15:00:05` | Reserved |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:8B:57:15:00:06` | Pi6 UV Index (0-15) |

#### Electricity

Readings from the electricity meter's P1/HAN port, read by the [energy-p1 driver](https://github.com/grodansparadis/vscpl2drv-energy-p1). The driver has GUID `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:00`, and the last byte of each event's GUID is the `guid-lsb` of the reading, which equals its sensor index.

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:xx:xx` | Pi6 - [energy-p1 driver](https://github.com/grodansparadis/vscpl2drv-energy-p1) (electricity meter) |

##### Events

An event is sent each time the meter reports a new value. The value is sent as a string, in the unit given in the last column.

| GUID | Sensor index | OBIS code | Description | Class/Type | Unit |
| ---- | :----------: | :-------: | ----------- | ---------- | :--: |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:00` | 0 | `1-0:1.8.0` | Active energy out (total) | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ENERGY=13](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type13) | kWh |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:01` | 1 | `1-0:2.8.0` | Active energy in (total) | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ENERGY=13](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type13) | kWh |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:02` | 2 | `1-0:3.8.0` | Reactive energy out (total) | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_ENERGY=65](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type65) | kvarh |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:03` | 3 | `1-0:4.8.0` | Reactive energy in (total) | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_ENERGY=65](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type65) | kvarh |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:04` | 4 | `1-0:1.7.0` | Active power out | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type14) | W |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:05` | 5 | `1-0:2.7.0` | Active power in | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type14) | W |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:06` | 6 | `1-0:3.7.0` | Reactive power out | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_POWER=64](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type64) | var |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:07` | 7 | `1-0:4.7.0` | Reactive power in | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_POWER=64](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type64) | var |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:08` | 8 | `1-0:21.7.0` | Active power out L1 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type14) | W |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:09` | 9 | `1-0:41.7.0` | Active power out L2 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type14) | W |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0A` | 10 | `1-0:61.7.0` | Active power out L3 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type14) | W |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0B` | 11 | `1-0:22.7.0` | Active power in L1 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type14) | W |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0C` | 12 | `1-0:42.7.0` | Active power in L2 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type14) | W |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0D` | 13 | `1-0:62.7.0` | Active power in L3 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type14) | W |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0E` | 14 | `1-0:23.7.0` | Reactive power out L1 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_POWER=64](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type64) | var |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0F` | 15 | `1-0:43.7.0` | Reactive power out L2 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_POWER=64](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type64) | var |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:10` | 16 | `1-0:63.7.0` | Reactive power out L3 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_POWER=64](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type64) | var |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:11` | 17 | `1-0:24.7.0` | Reactive power in L1 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_POWER=64](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type64) | var |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:12` | 18 | `1-0:44.7.0` | Reactive power in L2 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_POWER=64](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type64) | var |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:13` | 19 | `1-0:64.7.0` | Reactive power in L3 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_REACTIVE_POWER=64](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type64) | var |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:14` | 20 | `1-0:32.7.0` | Voltage L1 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ELECTRICAL_POTENTIAL=16](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type16) | V |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:15` | 21 | `1-0:52.7.0` | Voltage L2 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ELECTRICAL_POTENTIAL=16](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type16) | V |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:16` | 22 | `1-0:72.7.0` | Voltage L3 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ELECTRICAL_POTENTIAL=16](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type16) | V |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:17` | 23 | `1-0:31.7.0` | Current L1 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ELECTRIC_CURRENT=5](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type5) | A |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:18` | 24 | `1-0:51.7.0` | Current L2 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ELECTRIC_CURRENT=5](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type5) | A |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:19` | 25 | `1-0:71.7.0` | Current L3 | [CLASS2.MEASUREMENT_STR=1040, VSCP_TYPE_MEASUREMENT_ELECTRIC_CURRENT=5](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.measurement_str?id=type5) | A |

#### Modules

#### Events

---

### Raspberry Pi 7

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:09:00:xx:xx` | [Pi7 VSCP Daemon](pi7) |

---

### Raspberry Pi 8

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:0A:00:xx:xx` | [Pi8 VSCP Daemon](pi8) |

---

### Raspberry Pi 9

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:0B:00:xx:xx` | [Pi9 VSCP Daemon](pi9) |

---

### Raspberry Pi 10

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:0C:00:xx:xx` | [Pi10 VSCP Daemon](pi10) |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:E3:27:1D:75:C3:xx:xx` | [Pi10 machine](pi10) |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:E3:27:1D:75:C3:00:00` | [Pi10](pi10) Heartbeat |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:E3:27:1D:75:C3:00:01` | [Pi10](pi10) CPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:E3:27:1D:75:C3:00:02` | [Pi10](pi10) GPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:E3:27:1D:75:C3:00:03` | [Pi10](pi10) Ground temperature (1-wire). This sensor is located about 0.3 meters under the ground. |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:E3:27:1D:75:C3:00:04` | [Pi10](pi10) Air temperature (1-wire). This sensor is located in the free air about 1 meter above the  ground sensor. |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:E3:27:1D:75:C3:00:05` | [Pi10](pi10) Illuminance East (lux) |

---

### Raspberry Pi 11

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:0D:00:xx:xx` | [Pi11 VSCP Daemon](pi11) |
| `25:00:00:00:00:00:00:00:00:00:00:00:0D:00:00:00` | [Pi11 VSCP Daemon](pi11) Heartbeat |
| `25:00:00:00:00:00:00:00:00:00:00:00:0D:00:00:01` | [Pi11 VSCP Daemon](pi11) CPU Temperature |
| `25:00:00:00:00:00:00:00:00:00:00:00:0D:00:00:02` | [Pi11 VSCP Daemon](pi11) GPU Temperature |

#### CLASS1.INFORMATION, TYPE=ON (20,3) and CLASS1.INFORMATION, TYPE=OFF (20,4)

**GUID:** 25:00:00:00:00:00:00:00:00:00:00:00:0D:02:00:01

PIR and door sensors value change

| Index | Description |
| ----- | ----------- |
| 0 | Office door sensor |
| 1 | Cellar door upper sensor|
| 2 | Front door sensor |
| 3 | Unused |
| 4 | PIR Upper Cellar door |
| 5 | PIR Main entrance |
| 6 | Unused |
| 7 | PIR Office door |

#### CLASS1.DATA, TYPE=I/O (15,1)

**GUID:* 25:00:00:00:00:00:00:00:00:00:00:00:0D:02:00:01

PIR and door sensors status (every second)

CLASS1.DATA, Type=1, I/O
vscpData[0] - Datacoding
vscpData[1] - Output states
vscpData[2] - Input states

| Bit | Description |
| ----- | ----------- |
| 0 | Office door sensor |
| 1 | Cellar door upper sensor|
| 2 | Front door sensor |
| 3 | Unused |
| 4 | PIR Upper Cellar door |
| 5 | PIR Main entrance |
| 6 | Unused |
| 7 | PIR Office door |

#### Temperatures CLASS2.MEASUREMENT, TYPE=Temperature (1040/6)

**GUID:** 25:00:00:00:00:00:00:00:00:00:00:00:0D:00:00:02

From 1-Wire sensor on Raspberry Pi

| Sensor index | Description |
| ----- | ----------- |
| 6 | Temperature in degrees Celsius main entrance |
| 0 | Temperature in degrees Celsius office entrance |

---

### Raspberry Pi 12

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:0E:00:xx:xx` | [Pi12 VSCP Daemon](pi12) |
| `FF:FF:FF:FF:FF:FF:FF:FE:E4:5F:01:41:A5:F8:xx:xx` | [Pi12 machine](pi12) |
| `FF:FF:FF:FF:FF:FF:FF:FE:E4:5F:01:41:A5:F8:00:00` | [Pi12](pi12) Heartbeat |
| `FF:FF:FF:FF:FF:FF:FF:FE:E4:5F:01:41:A5:F8:00:01` | [Pi12](pi12) CPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:E4:5F:01:41:A5:F8:00:02` | [Pi12](pi12) GPU temperature |

---

### Rock1 - Rock 4C+

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:0F:00:xx:xx` | [rock1 VSCP Daemon](rock1) |
| `FF:FF:FF:FF:FF:FF:FF:FE:2E:F2:AB:AE:22:B0:xx:xx` | [rock1 machine](rock1) |
| `FF:FF:FF:FF:FF:FF:FF:FE:2E:F2:AB:AE:22:B0:00:00` | [rock1] Heartbeat |
| `FF:FF:FF:FF:FF:FF:FF:FE:2E:F2:AB:AE:22:B0:00:01` | [rock1] CPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:2E:F2:AB:AE:22:B0:00:02` | [rock1] GPU temperature |

---


### Misc

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:0F:00:xx:xx` | Reserved |
| `25:00:00:00:00:00:00:00:00:00:00:00:10:00:xx:xx` | Reserved |
| `25:00:00:00:00:00:00:00:00:00:00:00:11:00:xx:xx` | Reserved |

---

### vscp1

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:20:00:xx:xx` | vscp1 server VSCP Daemon |

---

### vscp2

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:21:00:xx:xx` | vscp2 server VSCP Daemon |

---

### vscp3

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:22:00:xx:xx` | vscp3 server VSCP Daemon |

---

### Tasmota based device in main bedroom

| GUID | Description |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:01:94:07:2F:6A:xx:xx` | Tasmota in Bedroom |

----

### Tasmota based device in cold cellar

| GUID | Description |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:01:94:07:31:D0:xx:xx` | Tasmota in cold cellar |

---

### Tasmota based device in cold cellar

| GUID | Description |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:60:01:94:07:2F:6A:xx:xx` | Tasmota in garage |

---

### ESP8266 base device in postbox

| GUID | Description |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:5C:CF:7F:07:76:03:xx:xx` | Postbox ESP8266 |

#### Events

| Class/Type | Sensorindex | Description |
| --------- | :-------: | ----------- |
| [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6 ](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6) | 0 | Temperature (C) |
| [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_ELECTRICAL_POTENTIAL=15](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type15) | 0 | Battery voltage (V) |
| [CLASS1.DATA=15, VSCP_TYPE_DATA_SIGNAL_QUALITY=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type5) | 0 | Signal strength (dBm) |

---

## Soft services

| GUID | Description |
| ---- | --------------------------- |
| `25:00:00:00:00:00:00:00:00:00:00:00:31:00:00:01` | SMHI Weather forecasts |
| `25:00:00:00:00:00:00:00:00:00:00:00:31:00:00:02` | YR Weather forecasts |
| `25:00:00:00:00:00:00:00:00:00:00:00:33:00:00:03` | NOAA Weather forecasts |

---

### Thermia Atlas 18 heatpump

| GUID | Description |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:01`  | **VP Calculated Set Point**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=1 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:02`  | **VP Out**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=1 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:03`  | **VP Return**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=1 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:04`  | **VP Diff**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=1 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:05`  | **Brine In**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=1 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:06`  | **Brine Out**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=1 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:07`  | **Brine Diff**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=0 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:08`  | **Outdoor temperature**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=0 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:09`  | **Comfort setting**<br> [CLASS1.MEASUREMENT=10, VSCP_TYPE_MEASUREMENT_TEMPERATURE=6](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type6)<br>unit=1 (C), sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:0A`  | **Immersion heater** 0,3,6,9 <br> [CLASS1.MEASUREMENT=10,VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type14)<br> unit=0, (kW), Sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:0B`  | **Compressor Speed** (rpm), <br> [CLASS1.MEASUREMENT=10,VSCP_TYPE_MEASUREMENT_FREQUENCY=9](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type9)<br> unit=3, rpm , Sensor index=0 |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:0C`  | **Compressor Speed** %<br> [CLASS1.DATA=15, VSCP_TYPE_DATA_PARTS_PER_X=8](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type8) |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:0D`  | **Brine pump speed** %<br> [CLASS1.DATA=15, VSCP_TYPE_DATA_PARTS_PER_X=8](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type8) |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:0E`  | **Circulation pump speed** % <br> [CLASS1.DATA=15, VSCP_TYPE_DATA_PARTS_PER_X=8](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type8) |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:0F`  | **Immersion heater state** (0,2) <br> [CLASS1.DATA=15, VSCP_TYPE_DATA_STATE=9](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type9) |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:10`  | **PID-P** <br> [CLASS1.DATA=15, VSCP_TYPE_DATA_PID_P=11](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type9) |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:11`  | **PID-I** <br> [CLASS1.DATA=15, VSCP_TYPE_DATA_PID_I=12](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type9) |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:12`  | **PID-D** <br> [CLASS1.DATA=15, VSCP_TYPE_DATA_PID_D=13](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type9) |
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:15`  | **Power consumed** (kW) <br> [CLASS1.MEASUREMENT=10,VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type14)<br> unit=0, (kW), Sensor index=0|
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:16`  | **Power out** (kW) <br> [CLASS1.MEASUREMENT=10,VSCP_TYPE_MEASUREMENT_POWER=14](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.measurement?id=type14)<br> unit=0, (kW), Sensor index=0|
| `FF:FF:FF:FF:FF:FF:FF:FE:98:F0:7B:03:47:61:00:17`  | **COP** <br>[CLASS1.DATA=15, VSCP_TYPE_DATA_PARTS_PER_X=8](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.data?id=type8) Divide by 100 to get COP |


---

