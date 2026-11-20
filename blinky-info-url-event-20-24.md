# Stop event

Go back to [[Blinky-Documentation]]

Sent when the button is released, if bit 6 (enable button) and bit 1 (STOP event) are set in the [control register](blinky-info-url-register-3).

| Data byte | Content |
| :---: | --- |
| 0 | Reserved. Always 0. |
| 1 | Button zone ([register 11](blinky-info-url-register-11)). |
| 2 | Button subzone ([register 12](blinky-info-url-register-12)). |

See [CLASS1.INFORMATION, Type=24 (0x18) - Stop](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type24) in the VSCP specification.
