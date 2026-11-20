# Capabilities

Go back to [[Blinky-Documentation]]

Sent every minute by a Blinky Level II node. Tells what the node can do and how to reach it.

| Data byte | Content |
| :---: | --- |
| 0-7 | Capability code (64 bits, MSB first). The node has a decision matrix and a VSCP link protocol (TCP/IP) interface. |
| 8-23 | GUID of the node. |
| 24-39 | IP address of the node. |
| 40-103 | Name of the node. |

See [CLASS2.PROTOCOL, Type=20 (0x14) - High end server/service capabilities](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.protocol?id=type20) in the VSCP specification.
