# Raspberry Pi node pi6

| GUID | Description (hardware name) |
| ---- | --------------------------- |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:DE:02:40:00:00` | Machine heartbeats |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:DE:02:40:00:01` | CPU temperature |
| `FF:FF:FF:FF:FF:FF:FF:FE:B8:27:EB:DE:02:40:00:02` | GPU temperature |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:00:00:00` | VSCP daemon heart beats |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:01:00:00` | VSCP daemon [level I logger driver](https://github.com/grodansparadis/vscpl1drv-logger) | 
| `25:00:00:00:00:00:00:00:00:00:00:00:08:02:00:00` | VSCP daemon [level I can4vscp driver](https://github.com/grodansparadis/vscpl1drv-can4vscp) | 
| `25:00:00:00:00:00:00:00:00:00:00:00:08:03:00:00` | VSCP daemon [level I socketcan driver](https://github.com/grodansparadis/vscpl1drv-socketcan) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:04:00:00` | VSCP daemon [level I can232 driver](https://github.com/grodansparadis/vscpl1drv-can232) | 
| `25:00:00:00:00:00:00:00:00:00:00:00:08:05:00:00` | VSCP daemon [level II logger driver](https://github.com/grodansparadis/vscpl2drv-logger) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:06:00:00` | VSCP daemon [level II lmsensors driver](https://github.com/grodansparadis/vscpl2drv-lmsensors) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:07:00:00` | VSCP daemon [level II socketcan driver](https://github.com/grodansparadis/vscpl2drv-socketcan) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:08:00:00` | VSCP daemon [level II mqtt driver](https://github.com/grodansparadis/vscpl2drv-mqtt) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:09:00:00` | VSCP daemon [level II tcp/ip link driver](https://github.com/grodansparadis/vscpl2drv-tcpiplink) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0A:00:00` | VSCP daemon [level II raw ethernet driver](https://github.com/grodansparadis/vscpl2drv-raweth) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0B:00:00` | VSCP daemon [level II sim driver](https://github.com/grodansparadis/vscpl2drv-sim) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0C:00:00` | VSCP daemon [level II 1-wire driver](https://github.com/grodansparadis/vscpl2drv-wire1) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:00` | VSCP daemon [level II energy-p1 driver](https://github.com/grodansparadis/vscpl2drv-energy-p1) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:00` | **Power meter energy out**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:01` | **Power meter energy in**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:02` | **Power meter reactive energy out**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:03` | **Power meter reactive energy in**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:04` | **Active effect out**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:05` | **Active effect in**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:06` | **Reactive effect out**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:07` | **Reactive effect in**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:08` | **Active effect out L1**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:09` | **Active effect out L2**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0A` | **Active effect out L3**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0B` | **Active effect in L1**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0C` | **Active effect in L2**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0D` | **Active effect in L3**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0E` | **Reactive effect out L1**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:0F` | **Reactive effect out L2**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:10` | **Reactive effect out L3**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:11` | **Reactive effect in L1**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:12` | **Reactive effect in L2**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:13` | **Reactive effect in L3**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:14` | **Voltage L1**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:15` | **Voltage L2**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:16` | **Voltage L3**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:17` | **Current L1**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:18` | **Current L2**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |
| `25:00:00:00:00:00:00:00:00:00:00:00:08:0D:00:19` | **Current L3**. See [config file](https://github.com/grodansparadis/vscpl2drv-energy-p1/blob/main/resources/linux/energyp1.json) |

