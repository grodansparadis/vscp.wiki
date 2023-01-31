# FAQ - Frequently Asked Questions

## Raspberry Pi

  - **Q**: Systemd enabled service vscpd.service not starting on boot up but able to start manually
  - **A**: Make sure that system-options/network-at-noot is set to "yes" using the raspi-config tool. 

## MQTT
  - **Q**: The vscp daemon is disconnected periodically from the MQTT broker.
  - **A**: You may have two MQTT clients using the same clientID. That’s not allowed and MQTT will immediately disconnect one of the clients,