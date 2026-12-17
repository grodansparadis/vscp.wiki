# Blinky

The Blinky demo is the simplest of the VSCP hardware + firmware demos that are available. The blinky demo have 

  - Implementation on different hardware platforms with different transports.
  - Level I and Level II.
  - [Registers](https://grodansparadis.github.io/vscp-doc-spec/#/./vscp_register_abstraction_model).
  - An [MDF](https://grodansparadis.github.io/vscp-doc-spec/#/./vscp_module_description_file) (Module Description File).
  - A [DM](https://grodansparadis.github.io/vscp-doc-spec/#/./vscp_decision_matrix) (Decision Matrix).

The setup is **VERY** simple and all the hardware that can meet the following can implement the Blinky demo

  - Have a LED.
  - Have a button that can send events when pressed.
  - Have a counter that is updated at a millisecond interval.

Functionality like registers, events and decision matrix functionality is built around these hardware functionality.

## What a Blinky device do

  - You can communicate with the device using one or several of the VSCP supported transports.
  - The device will send heartbeats to show it is available.
  - The device has registers that make it possible to control.
  - The device has a decision matrix so dynamic control can be setup.
  - The device has a button that can send events.
  - The device have a LED that can be controlled, blink, on, off.
  - The device have a counter that can be read and written.

This may not seem to be much but the functionality is intentionally kept low to make implements understandable.

[[Blinky Documentation]]

## Try Blinky without hardware

The [VSCP Simulator](https://github.com/grodansparadis/vscp-simulator) (vscpsim) can run a full Blinky node on your computer. It is the same node as the hardware demos, with the same [[Blinky Documentation]] and [MDF](https://eurosource.se/blinky0.json): registers, decision matrix, button events, LED, millisecond counter and heartbeats. Use it to learn VSCP, to try [VSCP Works](https://github.com/grodansparadis/vscp-works-qt) or a decision matrix, or to test your own software against a Blinky before you have a board.

Start it with the `blinky` simulation, connected to a VSCP daemon or any other VSCP Link Protocol server:

```bash
vscpsim -m blinky -i tcpip -s localhost -u admin -P secret
```

The simulator also connects over UDP, multicast, MQTT, websockets, socketcan (Linux) or a CANAL (Level I) driver, so the Blinky can sit on a CAN bus too. A sample configuration file is [debug/blinky.json](https://github.com/grodansparadis/vscp-simulator/blob/main/debug/blinky.json) (`vscpsim -f blinky.json`).

The **Blinky** tab shows the LED and has the button:

  - Press the button to send TURN-ON and START, release it to send TURN-OFF and STOP.
  - Read and write the registers from VSCP Works or any other tool, for example the blink interval in registers 4-5.
  - Set up the decision matrix (registers 0x60-0x7F) so events from other nodes turn the LED on or off, start or stop the blinking or clear the counter.
  - Run it as a Level I or a Level II node (`-l 0` or `-l 1`).

The registers that are saved on a real Blinky (zone, control, interval, button data, decision matrix) are saved by the simulator too, one file per GUID, so the node keeps its setup between runs. Writing 0x55 and then 0xAA to register 0xA2 restores the defaults.

See [Simulation: blinky](https://grodansparadis.github.io/vscp-simulator/#/configure?id=blinky) in the simulator manual for all options. The simulator is available for Linux, Windows, macOS and Raspberry Pi from the [releases](https://github.com/grodansparadis/vscp-simulator/releases).

## List of available Blinky projects

  * [vscp-demo-link-stm32f401-wiz-ip20-blinky](https://github.com/grodansparadis/vscp-demo-link-stm32f401-wiz-ip20-blinky) - Implementation on [STM32F401 Nucleo](https://se.farnell.com/stmicroelectronics/nucleo-f401re/nucleo-board-mcu/dp/2394223?CMP=KNC-GSE-GEN-Shopping-Pmax-High-ROAS&mckv=_dc|pcrid||&gad_source=1&gad_campaignid=23853651531&gclid=Cj0KCQjwxvjRBhC2ARIsAI7KJa3xY3YCRYPUBh9vB5rB7Xwov7GXOBHrF6ROPNUCvptbzUycRiiX-LIaAi26EALw_wcB) board using [Wiznet-ip20](https://wiznet.io/products/serial-to-ethernet-modules/wiz-ip20) Ethernet/tcp/ip. Demos the VSCP Link Protocol (TCP/IP server and client), UDP, multicast and MQTT, chosen when building.
  * [vscp-demo-esp32-wifi-blinky](https://github.com/grodansparadis/vscp-demo-esp32-wifi-blinky) - Implementation on an ESP32 (ESP-IDF) with Wi-Fi. The VSCP Link Protocol (TCP/IP server, several clients), UDP, multicast and MQTT at the same time.
  * [vscp-demo-w55rp20-evb-pico-blinky](https://github.com/grodansparadis/vscp-demo-w55rp20-evb-pico-blinky) - Implementation on the [WIZnet W55RP20-EVB-Pico](https://docs.wiznet.io/Product/Chip/MCU/W55RP20/w55rp20-evb-pico) (RP2040 with a W5500 Ethernet controller, Pico SDK). The VSCP Link Protocol (TCP/IP server, three clients), UDP, multicast and MQTT at the same time. The BOOTSEL button is the Blinky button.
  * [vscp-demo-olimex-stm32-P107-blinky](https://github.com/grodansparadis/vscp-demo-olimex-stm32-P107-blinky) - Implementation on the [Olimex STM32-P107](https://www.olimex.com/Products/ARM/ST/STM32-P107/) (STM32F107 with Ethernet, lwIP). The VSCP Link Protocol (TCP/IP server, three clients), UDP, multicast and MQTT, selected in vscp-projdefs.h. Registers saved in a 24LC256 EEPROM.
  * [vscp-demo-nxp-frdm-k64-eth-blinky](https://github.com/grodansparadis/vscp-demo-nxp-frdm-k64-eth-blinky) - Implementation on the [NXP FRDM-K64F](https://www.nxp.com/design/design-center/development-boards-and-designs/FRDM-K64F) (Kinetis K64 with Ethernet, lwIP, MCUXpresso SDK). The VSCP Link Protocol (TCP/IP server, three clients), UDP, multicast and MQTT, selected in vscp-projdefs.h. Registers saved in the program flash, SW2 is the Blinky button.
  * [vscp-demo-can4vscp-stm32f103](https://github.com/grodansparadis/vscp-demo-can4vscp-stm32f103-blinky) Blinky demo using CAN.
  * [vscp-simulator](https://github.com/grodansparadis/vscp-simulator) - Blinky with no hardware: a simulated Blinky node on Linux, Windows, macOS or Raspberry Pi (`vscpsim -m blinky`). Any transport the simulator supports. See [Try Blinky without hardware](#try-blinky-without-hardware).

