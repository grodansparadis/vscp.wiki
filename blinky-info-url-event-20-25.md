# Start event

Go back to [[Blinky-Documentation]]

Sent when the button is pressed, if bit 6 (enable button) and bit 2 (START event) are set in the [control register](blinky-info-url-register-3).

| Data byte | Content |
| :---: | --- |
| 0 | Reserved. Always 0. |
| 1 | Button zone ([register 11](blinky-info-url-register-11)). |
| 2 | Button subzone ([register 12](blinky-info-url-register-12)). |

See [CLASS1.INFORMATION, Type=25 (0x19) - Start](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type25) in the VSCP specification.
