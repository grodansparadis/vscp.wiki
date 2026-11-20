# Turn-OFF event

Go back to [[Blinky-Documentation]]

Sent when the button is released, if bit 6 (enable button) and bit 3 (Turn-ON/OFF events) are set in the [control register](blinky-info-url-register-3).

| Data byte | Content |
| :---: | --- |
| 0 | [Register 10](blinky-info-url-register-10). Preferably an index. |
| 1 | Button zone ([register 11](blinky-info-url-register-11)). |
| 2 | Button subzone ([register 12](blinky-info-url-register-12)). |

See [CLASS1.CONTROL, Type=6 (0x06) - TurnOff](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control?id=type6) in the VSCP specification.
