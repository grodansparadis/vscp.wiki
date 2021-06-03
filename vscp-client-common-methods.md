# VSCP client base class

## Files
 - Header file: [vscp_clinet_base.h](https://github.com/grodansparadis/vscp/blob/development/src/vscp/common/vscp_client_base.h)
 - Implementation file: [vscp_clinet_base.cpp](https://github.com/grodansparadis/vscp/blob/development/src/vscp/common/vscp_client_base.cpp)

## Common methods

The following methods are common to all VSCP client objects/classes.

---

```c++
int connect(void)
```
Connect to remote server

---

```c++ 
int disconnect(void)
```
Disconnect from remote server.

---

```c++ 
bool isConnected(void)
```
Check if connected.

---

```c++ 
int send(vscpEvent &ev)
```
Send event to remote server.

---

```c++ 
int send(vscpEventEx &ex)
```
Send event ex to remote server.

---

```c++ 
int receive(vscpEvent &ev)
```
Receive one event if one is available.

---

```c++ 
int receive(vscpEventEx &ex)
```
Receive one event ex if one is available.

---

```c++ 
int setfilter(vscpEventFilter &filter)
```
Set filter for incoming traffic.

---

```c++ 
int getcount(uint16_t *pcount)
```
Get number of events waiting to be received.

---

```c++ 
int clear(void)
```
Clear the input queue

---

```c++ 
int getversion(uint8_t *pmajor, uint8_t *pminor, uint8_t *prelease, uint8_t *pbuild)
```
Get interface version.

---

```c++ 
int getwcyd(uint64_t &wcyd)
```
Get WCYD (What Can You Do) from remote host.

---

```c++ 
int setCallback(LPFNDLL_EV_CALLBACK evcallback, void *pData=nullptr);
```
Set callback that will receive incoming events.

---

```c++ 
int setCallback(LPFNDLL_EX_CALLBACK m_excallback, void *pData=nullptr)
```
Set callback that will receive incoming events (ex)

---

```c++ 
void setConnectionTimeout(uint32_t timeout)
```
Set connection timeout in milliseconds.

---

```c++ 
Get connection timeout
```
Get connection timeout in milliseconds.

---

```c++ 
void setResponseTimeout(uint32_t timeout)
```
Set response time in milliseconds.

---

```c++ 
uint32_t getResponseTimeout(void)
```
Get response time in milliseconds.

---

```c++ 
bool isEvCallback(void)
```
Check if an event callback is defined.

---

```c++ 
bool isExCallback(void)
```
Check if an event ex callback is defined.

---

```c++ 
std::string getConfigAsJson(void)
```
Get current configuration on JSON format.

---

```c++ 
bool initFromJson(const std::string& config)
```
Set configuration from JSON.

---

```c++ 
connType getType(void)
```
Get connection type. The connetion types are define in the vscp_client_base.h header file as

```h
enum class connType {
        NONE=0, 
        LOCAL, 
        TCPIP, 
        CANAL, 
        SOCKETCAN, 
        WS1, 
        WS2, 
        MQTT, 
        UDP, 
        MULTICAST, 
        REST, 
        RS232, 
        RS485, 
        RAWCAN, 
        RAWMQTT
    };
```

---

```c++ 
void setName(const std::string& name)
```
Set name for communication object

---

```c++ 
std::string getName(void)
```
Get current name for communication object.
