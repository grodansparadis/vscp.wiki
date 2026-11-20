# Level II node heartbeat

Go back to [[Blinky-Documentation]]

Sent every minute by a Blinky Level II node (ESP32 and STM32 demos).

| Data byte | Content |
| :---: | --- |
| 0-63 | The name of the node (the device name). |

See [CLASS2.INFORMATION, Type=2 (0x02) - Level II Node Heartbeat](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.information?id=type2) in the VSCP specification.
