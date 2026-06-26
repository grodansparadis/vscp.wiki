# Blinky

The Blinky demo is the simplest of the VSCP hardware + firmware demos that are available. The blinky demo have 

  - Implementation on different hardware platforms with different transports.
  - Level I and Level II.
  - Registers.
  - An MDF (Module Description File).
  - A DM (Decision Matrix).

The setup is VERY simple and all the hardware that can meet the following can implement the Blinky demo

  - Have a LED.
  - Have a button that can send events when pressed.
  - Have a counter that is updated at a millisecond interval.

Functionality like registers, events and decision matrix functionality is built around these hardware functionality.

[[Blinky Documentation]]

## List of available Blinky projects

  * [vscp-demo-link-stm32f401-wiz-ip20-blinky](https://github.com/grodansparadis/vscp-demo-link-stm32f401-wiz-ip20-blinky) - Implementation on [STM32F401 Nucleo](https://se.farnell.com/stmicroelectronics/nucleo-f401re/nucleo-board-mcu/dp/2394223?CMP=KNC-GSE-GEN-Shopping-Pmax-High-ROAS&mckv=_dc|pcrid||&gad_source=1&gad_campaignid=23853651531&gclid=Cj0KCQjwxvjRBhC2ARIsAI7KJa3xY3YCRYPUBh9vB5rB7Xwov7GXOBHrF6ROPNUCvptbzUycRiiX-LIaAi26EALw_wcB) board using [Wiznet-ip20](https://wiznet.io/products/serial-to-ethernet-modules/wiz-ip20) Ethernet/tcp/ip. Demos the VSCP Link Protocol (tcp/ip), USP, Multicast and MQTT.

