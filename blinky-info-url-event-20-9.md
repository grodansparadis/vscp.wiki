# Heartbeat event

Go back to [[Blinky-Documentation]]

Sent every minute by a Blinky Level I node. A Level II node sends the [Level II node heartbeat](blinky-info-url-event-1026-2) instead.

| Data byte | Content |
| :---: | --- |
| 0 | User specified. |
| 1 | Zone of the node ([register 0](blinky-info-url-register-0)). |
| 2 | Subzone of the node ([register 1](blinky-info-url-register-1)). |

See [CLASS1.INFORMATION, Type=9 (0x09) - Node Heartbeat](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type9) in the VSCP specification.
