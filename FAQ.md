# FAQ - Frequently Asked Questions

## MQTT
### The vscp daemon is disconnected periodically from the MQTT broker.
You may have two MQTT clients using the same clientID. That’s not allowed and MQTT will immediately disconnect one of the clients,