# node-red

## Tips

### Add localtime to event in flow

VSCP event have dane and time set in UTC to be universally usable. To get local time you have to convert this UTC time to a local time. But don't despair it is easy.

Add a function node in the flow from the MQTT broker with the following content

```javascript
var utcDate = msg.payload.vscpDateTime;
msg.payload.localtime = new Date(utcDate);
return msg;
```

you will now have the localtime in **msg.payload.localtime** and can 