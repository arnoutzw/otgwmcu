# Communication Protocols

## Overview

OTGWMCU implements multiple communication protocols to bridge the PIC-based OpenTherm Gateway with network clients.

## Protocol Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐│
│  │   HTTP      │ │  WebSocket  │ │   OpenTherm Protocol    ││
│  │  (Web UI)   │ │ (Real-time) │ │   (Heating Control)     ││
│  └─────────────┘ └─────────────┘ └─────────────────────────┘│
├─────────────────────────────────────────────────────────────┤
│                    Transport Layer                           │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐│
│  │   TCP/IP    │ │   TCP/IP    │ │      Serial (UART)      ││
│  │  Port 80    │ │ Port 25238  │ │    460800 baud          ││
│  └─────────────┘ └─────────────┘ └─────────────────────────┘│
├─────────────────────────────────────────────────────────────┤
│                     Link Layer                               │
│  ┌─────────────────────────────┐ ┌─────────────────────────┐│
│  │        WiFi (802.11)        │ │   Hardware Serial       ││
│  └─────────────────────────────┘ └─────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

## Serial Communication

### UART Configuration

```cpp
// Hardware serial settings
Baud Rate: 9600 (default OTGW)
Data Bits: 8
Parity: None
Stop Bits: 1
Flow Control: None
```

### PIC Communication Protocol

The ESP8266 communicates with the PIC microcontroller via serial UART.

**Message Format from PIC**:
```
<prefix><message>\r\n

Prefixes:
  T  - Thermostat to Boiler message
  B  - Boiler to Thermostat message
  R  - Gateway modified message to thermostat
  A  - Gateway modified message to boiler
  E  - Error message
  O  - Override message
```

**Command Format to PIC**:
```
<command>=<value>\r\n

Examples:
  TT=21.0    - Set target temperature to 21.0°C
  CH=1       - Enable central heating
  CH=0       - Disable central heating
  PS=1       - Print summary
  PR=A       - Print about info
```

### OTGWSerial Library

The custom OTGWSerial library handles:

1. **Command sending**: Write commands to PIC
2. **Response parsing**: Parse PIC responses
3. **Firmware upgrade**: Bootloader protocol
4. **Version detection**: Identify PIC type and firmware

**Key Methods**:
```cpp
class OTGWSerial {
    void begin(int rxpin, int txpin);
    int available();
    int read();
    int write(const char* cmd);

    // Firmware upgrade
    OTGWError startUpgrade(const char* hexfile);
    bool upgradeStep();
    void cancelUpgrade();

    // Callbacks
    void setProgressCallback(OTGWProgressCallback cb);
    void setFinishedCallback(OTGWFinishedCallback cb);
    void setReportCallback(OTGWReportCallback cb);
};
```

## TCP Proxy (Port 25238)

### Purpose

Provides telnet-style remote access to the OTGW serial interface.

### Protocol

Raw TCP socket that bridges serial data:

```
┌─────────┐          ┌─────────────┐          ┌─────────┐
│  TCP    │◄────────►│   ESP8266   │◄────────►│   PIC   │
│ Client  │   TCP    │   (Proxy)   │  Serial  │ Gateway │
└─────────┘          └─────────────┘          └─────────┘
```

### Connection Details

- **Port**: 25238
- **Max Clients**: 2 simultaneous connections
- **Protocol**: Raw TCP (no framing)
- **Bidirectional**: Data flows both ways

### Implementation (proxy.cpp)

```cpp
#define PROXY_PORT 25238
#define MAX_PROXY_CLIENTS 2

WiFiServer proxyServer(PROXY_PORT);
WiFiClient proxyClients[MAX_PROXY_CLIENTS];

void proxySetup() {
    proxyServer.begin();
}

void proxyEvent() {
    // Accept new connections
    WiFiClient newClient = proxyServer.available();
    if (newClient) {
        addProxyClient(newClient);
    }

    // Forward Serial → TCP
    while (Serial.available()) {
        char c = Serial.read();
        for (int i = 0; i < MAX_PROXY_CLIENTS; i++) {
            if (proxyClients[i].connected()) {
                proxyClients[i].write(c);
            }
        }
    }

    // Forward TCP → Serial
    for (int i = 0; i < MAX_PROXY_CLIENTS; i++) {
        while (proxyClients[i].available()) {
            Serial.write(proxyClients[i].read());
        }
    }
}
```

### Usage Example

```bash
# Connect via telnet
telnet <device-ip> 25238

# Send commands
PS=1    # Print summary
PR=A    # Print about
TT=21   # Set temperature
```

## Debug Port (Port 45256)

### Purpose

TCP port for debug logging and monitoring.

### Connection Details

- **Port**: 45256
- **Max Clients**: 1
- **Direction**: Server → Client only
- **Content**: Debug messages, upgrade progress

### Message Types

```
[DEBUG] System startup complete
[UPGRADE] Progress: 45%
[ERROR] File not found: gateway.hex
[ICSP] Programming address 0x0100
```

## WebSocket Protocol

### Endpoints

| Endpoint | Purpose | Direction |
|----------|---------|-----------|
| `/status.ws` | Real-time status updates | Server → Client |
| `/otlog.ws` | OpenTherm message log | Server → Client |
| `/download.ws` | Firmware upgrade progress | Server → Client |

### Handshake (RFC 6455)

```
Client Request:
GET /status.ws HTTP/1.1
Host: <device-ip>
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: <base64-key>
Sec-WebSocket-Version: 13

Server Response:
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: <calculated-accept>
```

### Frame Format

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|     Extended payload length continued, if payload len == 127  |
+ - - - - - - - - - - - - - - - +-------------------------------+
|                               |Masking-key, if MASK set to 1  |
+-------------------------------+-------------------------------+
| Masking-key (continued)       |          Payload Data         |
+-------------------------------- - - - - - - - - - - - - - - - +
:                     Payload Data continued ...                :
+ - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - +
|                     Payload Data continued ...                |
+---------------------------------------------------------------+
```

### Message Formats

**Status Messages** (`/status.ws`):
```json
{"msgid24":"20.50"}           // Room temperature
{"msgid25":"45.00"}           // CH water temperature
{"msgid16":"21.00"}           // Room setpoint
{"msgid17":"65.5"}            // Modulation level
{"msgid0HB0":1}               // CH enable flag
{"msgid0LB0":1}               // Flame status
{"msgid5HB0":0}               // Service request
```

**Log Messages** (`/otlog.ws`):
```
T00000100           // Thermostat message (hex)
B40000100           // Boiler response (hex)
R00000100           // Gateway message
```

**Progress Messages** (`/download.ws`):
```json
{"progress":45}               // Percentage complete
{"status":"Programming..."}   // Status text
{"error":"Verification failed"} // Error message
```

### Implementation (webserver.cpp)

```cpp
#define MAX_WS_CLIENTS 8

struct wsClient {
    WiFiClient client;
    char path[16];
    bool connected;
};

wsClient wsClients[MAX_WS_CLIENTS];

// Send to all clients on a path
void wsock_send(const char *path, const char *msg) {
    for (int i = 0; i < MAX_WS_CLIENTS; i++) {
        if (wsClients[i].connected &&
            strcmp(wsClients[i].path, path) == 0) {
            sendFrame(wsClients[i].client, msg);
        }
    }
}

// WebSocket frame sending
void sendFrame(WiFiClient &client, const char *msg) {
    int len = strlen(msg);

    // FIN + TEXT opcode
    client.write(0x81);

    // Length
    if (len < 126) {
        client.write(len);
    } else {
        client.write(126);
        client.write(len >> 8);
        client.write(len & 0xFF);
    }

    // Payload
    client.write(msg, len);
}
```

## OpenTherm Protocol

### Message Structure

```
Bit:  31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
     +--+--------+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
     |P |MSG TYPE| SPARE |           DATA-ID           |                 DATA-VALUE                      |
     +--+--------+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+

P = Parity bit
MSG TYPE = Message type (3 bits)
SPARE = Reserved (4 bits)
DATA-ID = Message identifier (8 bits)
DATA-VALUE = 16-bit data value
```

### Message Types

| Code | Type | Description |
|------|------|-------------|
| 0 | Read-Data | Master reads from slave |
| 1 | Write-Data | Master writes to slave |
| 2 | Invalid-Data | Master indicates invalid |
| 3 | Reserved | - |
| 4 | Read-Ack | Slave acknowledges read |
| 5 | Write-Ack | Slave acknowledges write |
| 6 | Data-Invalid | Slave indicates invalid |
| 7 | Unknown-DataId | Slave doesn't know ID |

### Key Message IDs

**Status and Control (0-15)**:
| ID | Name | Data Format |
|----|------|-------------|
| 0 | Status | Flag8 / Flag8 |
| 1 | Control Setpoint | f8.8 |
| 2 | Master Config | Flag8 / u8 |
| 3 | Slave Config | Flag8 / u8 |
| 5 | App Specific Flags | Flag8 / Flag8 |
| 9 | Remote Override | f8.8 |

**Temperatures (16-31)**:
| ID | Name | Data Format |
|----|------|-------------|
| 16 | Room Setpoint | f8.8 |
| 17 | Modulation Level | f8.8 |
| 18 | CH Water Pressure | f8.8 |
| 24 | Room Temperature | f8.8 |
| 25 | Boiler Water Temp | f8.8 |
| 26 | DHW Temperature | f8.8 |
| 27 | Outside Temp | f8.8 |
| 28 | Return Water Temp | f8.8 |

### Data Formats

**f8.8 (Fixed Point)**:
```
Value = (HB * 256 + LB) / 256.0

Example: 0x1580 = (0x15 * 256 + 0x80) / 256 = 21.5°C
```

**Flag8**:
```
8-bit bitmap, each bit is a flag

Status (ID 0) High Byte:
  Bit 0: CH enable
  Bit 1: DHW enable
  Bit 2: Cooling enable
  Bit 3: OTC active
  Bit 4: CH2 enable
  Bit 5: Summer/winter mode
  Bit 6: DHW blocking

Status (ID 0) Low Byte:
  Bit 0: Fault indication
  Bit 1: CH mode
  Bit 2: DHW mode
  Bit 3: Flame status
  Bit 4: Cooling status
  Bit 5: CH2 mode
  Bit 6: Diagnostic
```

### Parsing Implementation (otmon.cpp)

```cpp
typedef union {
    unsigned raw;
    struct {
        unsigned int value: 16;
        unsigned int dataid: 8;
        unsigned int spare: 4;
        unsigned int msgtype: 3;
        unsigned int parity: 1;
    } frame;
} otmessage;

// Parse message and format JSON
void parseOTMessage(const char* msg, char* json) {
    otmessage m;
    m.raw = strtoul(msg + 1, NULL, 16);

    int id = m.frame.dataid;
    int val = m.frame.value;

    // Format based on message ID
    switch (messageFormats[id]) {
        case FORMAT_F88:
            sprintf(json, "{\"msgid%d\":\"%.2f\"}",
                    id, val / 256.0);
            break;
        case FORMAT_FLAG8:
            formatFlags(json, id, val);
            break;
        // ... other formats
    }
}
```

## I2C Communication

### ATtiny85 Watchdog

**Address**: 0x26

**Commands**:
| Register | Function |
|----------|----------|
| 0x00 | Clear watchdog |
| 0x01 | Enable watchdog |
| 0x02 | Disable watchdog |
| 0x03-0x15 | Status registers |

**Implementation**:
```cpp
void clearwdt() {
    Wire.beginTransmission(0x26);
    Wire.write(0x00);
    Wire.endTransmission();
}

void enablewdt(bool enable) {
    Wire.beginTransmission(0x26);
    Wire.write(enable ? 0x01 : 0x02);
    Wire.endTransmission();
}

void dumpattiny() {
    Wire.requestFrom(0x26, 19);
    while (Wire.available()) {
        byte b = Wire.read();
        // Process status byte
    }
}
```

## ICSP Protocol

### Low-Voltage Programming

Used for programming blank PIC16F1847 microcontrollers.

**Pin Connections**:
```
ESP8266          PIC16F1847
--------         ----------
GPIO13 (D7) ───► ICSPDAT
GPIO12 (D6) ───► ICSPCLK
GPIO14 (D5) ───► MCLR
```

**Timing**:
- Clock frequency: ~100kHz
- Setup time: 100ns
- Hold time: 100ns
- Programming delay: 2.5ms

**Command Set**:
| Command | Code | Description |
|---------|------|-------------|
| Load Config | 0x00 | Load configuration word |
| Load Program | 0x02 | Load program memory |
| Load Data | 0x03 | Load data memory |
| Read Program | 0x04 | Read program memory |
| Read Data | 0x05 | Read data memory |
| Increment | 0x06 | Increment address |
| Begin Program | 0x08 | Start programming |
| Bulk Erase | 0x09 | Erase all memory |

See [firmware.md](firmware.md) for detailed ICSP programming information.
