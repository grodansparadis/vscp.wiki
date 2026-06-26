# Blinky Dokumentation

[ToC]

For a Blinky implementation using the VSCP link protocol, the number of simultaneous connections may vary. Some limited devices can have only one simultaneous connection, meaning that higher level software like VSCP Works needs to poll the device, which gives a less then optimal user experience. For new implementations, two or more simultaneous connections give the best result.
 
All information given here is available in the MDF and the device, as all other VSCP devices, itself holds information about its functionality and can present this to a user that needs it at any time.

## MDF
The MDF is available [here](https://eusosource.se/blinky0.json) on JSON format and [here](https://eusosource.se/blinky0.xml) on XML format. The MDF is loaded automatically if you use the configuration functionality of [VSCP Works](https://github.com/grodansparadis/vscp-works-qt)

## Registers

| Page | Offset | Description |
| :----: | :------: | ----------- |
| 0 | 0 | **Zone** for module. Identifier for a device or a group of similar devices. |
| 0 | 1 | **Subzone** for module. Identifier for a device or a group of similar devices. |
| 0 | 2 | **[Status](#status-bits)**. Device status bits that show current status for the LED and the button. see [[]] |
| 0 | 3 | **[Control](#control-bits)**.  A bit that control the behavior of the module components. | 

### Status Bits

| Bit | Description |
| :---: | ----------- |
| 7 | Not used |
| 6 | Not used |
| 7 | Not used |
| 8 | Not used |
| 3 | Not used |
| 4 | Not used |
| 1 | Holds the state of the LED. 1 if the LED is lit, 0 if the LED is not lit. |
| 0 | Holds the state of the button. 1 if down, 0 if up. |

### Control Bits

| Bit | Description |
| :---: | ----------- |
| 7 | Not used |
| 6 | Not used |
| 7 | Not used |
| 8 | Not used |
| 3 | Not used |
| 4 | Not used |
| 1 |  |
| 0 |  |
