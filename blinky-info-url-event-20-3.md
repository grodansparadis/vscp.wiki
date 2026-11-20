# ON event

Go back to [[Blinky-Documentation]]

Sent when the LED is turned on by the decision matrix or by a write to the [status register](blinky-info-url-register-2). Not sent for each blink.

| Data byte | Content |
| :---: | --- |
| 0 | Index. Always 0 (the node has one LED). |
| 1 | Zone of the node ([register 0](blinky-info-url-register-0)). |
| 2 | Subzone of the node ([register 1](blinky-info-url-register-1)). |

See [CLASS1.INFORMATION, Type=3 (0x03) - On](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type3) in the VSCP specification.
