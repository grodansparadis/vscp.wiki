# Blinky Documentation

Blinky is a really simple standard VSCP demo firmware that demonstrates most aspects of the VSCP framework. The functionality is just a LED that can be controlled (blink, be on, be off) and a button that can send events (messages). Nothing more. But it is built to demonstrate VSCP functionality and VSCP registers are available, an MDF (module description file) is there, remote variables are in place and it has a decision matrix. With all its limited functionality, it is still a full-fledged VSCP device that can be used to experiment with to understand VSCP or be used as a starting point for your own VSCP project. 

For a specific Blinky implementation using the VSCP link protocol, the number of simultaneous connections may vary. Some limited devices can have only one simultaneous connection, meaning that higher-level software like VSCP Works needs to poll the device, which gives a less than optimal user experience. For new implementations, two or more simultaneous connections give the best result.
 
All the information given here in the full documentation is also available in the MDF of the device. Like all other VSCP devices, the device itself holds information about the functionality of the device and can present this to a user that needs it at any time.

Every device can be seen as a black box. When you get the black box in your hands you know nothing about its functionality. Normally you need a manual to get this information. When using VSCP all the information you need to find at this stage is what communication method the device uses. 

No hardware? The [VSCP Simulator](https://github.com/grodansparadis/vscp-simulator) runs a Blinky node as described here (`vscpsim -m blinky`), see [[Blinky]].

## MDF
  - The MDF is available [here](https://eurosource.se/blinky0.json) in JSON format and [here](https://eurosource.se/blinky0.xml) on XML format. 
  - The MDF is loaded automatically if you use the configuration functionality of [VSCP Works](https://github.com/grodansparadis/vscp-works-qt)

## Registers

| Page | Offset | Description |
| :----: | :------: | ----------- |
| 0 | 0 | **Zone** for module. Identifier of a device or a group of similar devices. Values written here are persistent and will be preserved after a reboot. |
| 0 | 1 | **Subzone** for module. Identifier of a device or a group of similar devices. Values written here are persistent and will be preserved after a reboot. |
| 0 | 2 | **[Status](#status-bits)**. Device status bits that show current status for the LED and the button. see [[]] |
| 0 | 3 | **[Control](#control-bits)**.  A bit that controls the behavior of the module components. Values written here are persistent and will be preserved after a reboot. | 
| 0 | 4 | MSB of LED blink interval in milliseconds. Values written here are persistent and will be preserved after a reboot. Default value is 0x01, 500 ms blink. |
| 0 | 5 | LSB of LED blink interval in milliseconds. Values written here are persistent and will be preserved after a reboot. Default value is 0xf4, 500 ms blink. |
| 0 | 6 | Byte 0 (MSB) of milliseconds counter. |
| 0 | 7 | Byte 1 of milliseconds counter |
| 0 | 8 | Byte 2 of milliseconds counter |
| 0 | 9 | Byte 3 (LSB) of milliseconds counter |
| 0 | 10 | Content of byte 0 when the button is pressed and [Turn-on events](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control?id=type5) are sent. Values written here are persistent and will be preserved after a reboot. |
| 0 | 11 | Button zone. Content of byte 1 when the button is pressed and [Turn-on events](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control?id=type5) are sent. Values written here are persistent and will be preserved after a reboot. |
| 0 | 12 | Button zone. Content of byte 2 when the button is pressed and [Turn-on events](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control?id=type5) are sent. Values written here are persistent and will be preserved after a reboot. |
| 0 | 0x60-0x7F | Decision matrix. Four Level I rows of eight bytes (origin, flags, class mask, class filter, type mask, type filter, action, action parameter). Values written here are persistent and will be preserved after a reboot. |

Set blink interval to zero to stop blinking (or use the control register).

The millisecond counter is updated every millisecond if enabled in the control register.

Write any value to any of the millisecond counter registers to set the millisecond counter value to zero.

### Status Bits

| Bit | Description |
| :---: | ----------- |
| 7-2 | Not used |
| 1 | Holds the state of the LED. 1 if the LED is lit, 0 if the LED is not lit. Write 1/0 to turn the LED on/off (when the LED is enabled in the control register). |
| 0 | Holds the state of the button. 1 if down, 0 if up. Read only. |

### Control Bits

| Bit | Description |
| :---: | ----------- |
| 7 | Enable LED. Control functionality (blinking, decision matrix LED actions) is active if set to one. |
| 6 | Enable Button. Button will perform its functionality if set to one. |
| 5-4 | Not used |
| 3 | Send Turn-ON event when the button is pressed and Turn-OFF event when it is released |
| 2 | Send START event when the button is pressed |
| 1 | Send STOP event when the button is released |
| 0 | Enable millisecond counter |

The default value is 0b11001110 (0xCE): everything enabled except the millisecond counter.

### Alarm Bits

| Bit | Description |
| :---: | ----------- |
| 7 | Counter has reached limit |
| 6 | Reserved |
| 5..0 | Unassigned |

The counter limit alarm is set when the millisecond counter wraps from 0xFFFFFFFF to zero.

## Events

| Event | When |
| ----- | ---- |
| [CLASS1.INFORMATION ON](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type3) / [OFF](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type4) | The LED was turned on/off by a decision matrix action or a status register write (not for each blink). Data: index 0, zone, subzone. |
| [CLASS1.CONTROL TURN-ON](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control?id=type5) / [TURN-OFF](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.control?id=type6) | The button was pressed/released (control bit 3). Data: registers 10-12. |
| [CLASS1.INFORMATION START](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type25) / [STOP](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type24) | The button was pressed (control bit 2) / released (control bit 1). Data: 0, button zone, button subzone. |
| Heartbeat | Every minute: [CLASS1.INFORMATION HEARTBEAT](https://grodansparadis.github.io/vscp-doc-spec/#/./class1.information?id=type9) on a Level I device, [CLASS2.INFORMATION node heartbeat](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.information?id=type2) and [CLASS2.PROTOCOL capabilities](https://grodansparadis.github.io/vscp-doc-spec/#/./class2.protocol?id=type20) on a Level II device. |

Decision matrix actions: 0 no operation, 1 LED off/on/toggle (parameter 0/1/2), 2 LED on, 3 LED off, 4 toggle LED, 5 start blinking with the interval in registers 4-5, 6 stop blinking, 7 clear the millisecond counter. On, off and toggle stop blinking.

## Writable standard registers

All VSCP devices have [standard registers](https://grodansparadis.github.io/vscp-doc-spec/#/./vscp_register_abstraction_model?id=register_abstraction_model) as part of the register abstracting model. GUID, URL for the MDF and other information can be obtained from this area. Most registers here are read only, but a few can be written.

The standard registers start at offset 0x80 for a level I device. For level II devices which use 32-bit address registers, they are at an offset of 0xFFFFFF80. 

| Offset | Description |
| :------: | ----------- |
| 0x80 |  Alarm status. Read the register to reset all bits. Not used in the Blinky demo. |
| 0x84-0x88 | Five user registers. Can be set by the user for things like a coded location of the device or similar. Values written here are persistent and will be preserved after a reboot. |
| 0x91 | Node id. This is the LSB byte of the GUID of the device. Values written here are persistent and will be preserved after a reboot. |

## Remote variables

Remote variables are a way to present a register space in a higher level way for higher level devices. It presents information in a form that user are used to. The following remote variables are defined for the Bliny device

| Type | Description |
| :------: | ----------- |
| uint16_t | LED blink interval in milliseconds |
| uint32_t | Millisecond counter value |

## Blinky inf URL's (English)

The MDF of a Blinky points to pages defined below for information about a specific MDF item. This inf can be available in different languages just at the descriptions but currently only English inf is available.

  - [[blinky-info-url-register-0]]
  - [[blinky-info-url-register-1]]
  - [[blinky-info-url-register-2]]
  - [[blinky-info-url-register-3]]
  - [[blinky-info-url-register-4]]
  - [[blinky-info-url-register-4]]
  - [[blinky-info-url-register-6]]
  - [[blinky-info-url-register-6]]
  - [[blinky-info-url-register-6]]
  - [[blinky-info-url-register-6]]
  - [[blinky-info-url-register-10]]
  - [[blinky-info-url-register-11]]
  - [[blinky-info-url-register-12]]
  - [[blinky-info-url-remotevar-interval]]
  - [[blinky-info-url-remotevar-counter]]  
  - [[blinky-info-url-alarm7]]
  - [[blinky-info-url-alarm6]]
  - [[blinky-info-url-event-20-9]]
  - [[blinky-info-url-event-1026-2]]
  - [[blinky-info-url-event-1024-20]]
  - [[blinky-info-url-dmatrix]]
  - [[blinky-info-url-dmatrix-action-0]] NOOP
  - [[blinky-info-url-dmatrix-action-1]] Turn on/off LED
  - [[blinky-info-url-dmatrix-action-1-arg-0]] Control
  - [[blinky-info-url-dmatrix-action-1-arg-0-value-0]] Control = Off
  - [[blinky-info-url-dmatrix-action-1-arg-0-value-1]] Control = On
  - [[blinky-info-url-dmatrix-action-1-arg-0-value-2]] Control = Toggle
  - [[blinky-info-url-dmatrix-action-1-arg-2]] Turn ON LED
  - [[blinky-info-url-dmatrix-action-1-arg-3]] Turn OFF LED
  - [[blinky-info-url-dmatrix-action-1-arg-4]] Toggle LED
  - [[blinky-info-url-dmatrix-action-1-arg-5]] Start Blink
  - [[blinky-info-url-dmatrix-action-1-arg-6]] Sop Blink




