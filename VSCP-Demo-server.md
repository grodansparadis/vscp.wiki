# VSCP Demo server

## Available topics

### vscp-daemon

Each VSCP daemon that publish events to the demo server is listed here. The GUID for the server identifies it and **drivers** and **discovery** gives information about running drivers on the daemon and nodes discovered by the daemon respectively. See the [VSCP daemon documentation](https://docs.vscp.org/#vscpd) for more information about this content.

### vscp
Under this topic events from nodes are available. The format for all topics is

```
vscp/guid/vscp-class/vscp-type/node-id/data-byte-0
```






