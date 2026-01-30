# Source Code Documentation

## Overview

This document provides detailed documentation of all source code files in the OTGWMCU project.

## File Summary

| File | Lines | Purpose |
|------|-------|---------|
| otgwmcu.ino | ~300 | Main Arduino sketch |
| otgwmcu.h | ~30 | Hardware definitions |
| version.h | 1 | Version number |
| web.cpp | ~500 | Web server handlers |
| web.h | ~10 | Web function declarations |
| webserver.cpp | ~300 | WebSocket implementation |
| webserver.h | ~60 | WebSocket class definitions |
| proxy.cpp | ~100 | TCP proxy server |
| proxy.h | ~5 | Proxy declarations |
| otmon.cpp | ~300 | OpenTherm message parsing |
| otmon.h | ~10 | OT monitor declarations |
| debug.cpp | ~50 | Debug logging |
| debug.h | ~10 | Debug declarations |
| icsp.cpp | ~350 | ICSP programming |
| icsp.h | ~20 | ICSP declarations |
| data.h | ~400 | OpenTherm message definitions |
| OTGWSerial.cpp | ~1200 | Serial library implementation |
| OTGWSerial.h | ~300 | Serial library header |

## Core Files

### otgwmcu.ino

**Purpose**: Main Arduino sketch containing setup() and loop() functions.

**Key Functions**:

```cpp
// Arduino entry points
void setup();                    // Initialize hardware and services
void loop();                     // Main processing loop

// Firmware upgrade
void fwreport(const char*, int); // Firmware version callback
void startOTA();                 // Initiate OTA update
void doFlash();                  // Start ICSP flashing

// Watchdog management
void clearwdt();                 // Clear hardware watchdog
void enablewdt(bool);            // Enable/disable watchdog
void dumpattiny();               // Read ATtiny85 status

// Button handling
void handleButtons();            // Process button presses
```

**Global Variables**:

```cpp
OTGWSerial otgw;                 // Serial communication object
int operatingmode;               // Current operation mode
unsigned long lastClr;           // Last watchdog clear time
Ticker ticker;                   // LED blink timer
```

**Operation Modes**:

```cpp
#define OPER_NORMAL 0            // Normal operation
#define OPER_FLASH  1            // ICSP flashing mode
```

**Setup Sequence**:

1. Mount LittleFS filesystem
2. Initialize GPIO pins
3. Setup I2C for watchdog
4. Disable watchdog during WiFi setup
5. Configure NTP
6. Start WiFiManager
7. Enable watchdog
8. Initialize proxy, debug, web interfaces
9. Register firmware callbacks

**Main Loop**:

1. Clear watchdog every 5 seconds
2. Check button states
3. Process proxy events
4. Process debug events
5. Process web events
6. Execute ICSP steps (if in flash mode)

---

### otgwmcu.h

**Purpose**: Hardware pin definitions and external declarations.

**Contents**:

```cpp
// I2C pins
#define SCL D1                   // GPIO5
#define SDA D2                   // GPIO4

// Control pins
#define BUTTON D3                // GPIO0 - Reset button
#define PICRST D5                // GPIO14 - PIC reset
#define OTABUTTON D6             // GPIO12 - OTA button

// LED pins
#define LED1 D4                  // GPIO2 - Main LED
#define LED2 D0                  // GPIO16 - PIC LED

// External declarations
extern OTGWSerial otgw;
extern void wsock_send(const char*, const char*);
```

---

### version.h

**Purpose**: Single version number definition.

**Contents**:

```cpp
#define VERSION "0.13"
```

---

## Web Server Files

### web.cpp

**Purpose**: HTTP request handlers and web server management.

**Key Functions**:

```cpp
// Setup
void webSetup();                 // Initialize web server

// Event loop
void webEvent();                 // Process HTTP/WebSocket events

// HTTP handlers
void handleRoot();               // Serve index.html
void handleNotFound();           // 404 handler
void handleFileList();           // Generate filelist.js
void handleCommand();            // Process OTGW commands
void handleDebug();              // System debug info
void handleUpload();             // File upload handler
void handleUpdate();             // Firmware update handler
void handleOTA();                // OTA update trigger
void handleDownload();           // PIC firmware download
void handleFlash();              // ICSP flash trigger
void handleDelete();             // File deletion
```

**File Serving**:

```cpp
// Serve static files from LittleFS
bool handleFileRead(String path) {
    if (path.endsWith("/")) path += "index.html";

    String contentType = getContentType(path);

    if (LittleFS.exists(path)) {
        File file = LittleFS.open(path, "r");
        server.streamFile(file, contentType);
        file.close();
        return true;
    }
    return false;
}

// Content type mapping
String getContentType(String filename) {
    if (filename.endsWith(".html")) return "text/html";
    if (filename.endsWith(".css"))  return "text/css";
    if (filename.endsWith(".js"))   return "application/javascript";
    if (filename.endsWith(".png"))  return "image/png";
    if (filename.endsWith(".json")) return "application/json";
    return "text/plain";
}
```

**Command Processing**:

```cpp
void handleCommand() {
    if (server.hasArg("cmd")) {
        String cmd = server.arg("cmd");
        otgw.write(cmd.c_str());
        otgw.write("\r\n");
        server.send(200, "text/plain", "OK");
    } else {
        server.send(400, "text/plain", "Missing cmd parameter");
    }
}
```

---

### webserver.cpp

**Purpose**: WebSocket protocol implementation (RFC 6455).

**Classes**:

```cpp
class WebSocketServer {
public:
    void begin();                // Start WebSocket server
    void loop();                 // Process connections
    void broadcast(const char* path, const char* msg);
    void close(int client);      // Close connection

private:
    void handleHandshake(WiFiClient& client);
    void handleFrame(int clientNum);
    void sendFrame(WiFiClient& client, const char* data);
    String calculateAccept(String key);
};
```

**Handshake Processing**:

```cpp
void handleHandshake(WiFiClient& client) {
    String request = client.readStringUntil('\r');

    // Extract WebSocket key
    String key = extractHeader(request, "Sec-WebSocket-Key");

    // Calculate accept value
    String accept = calculateAccept(key);

    // Send response
    client.print("HTTP/1.1 101 Switching Protocols\r\n");
    client.print("Upgrade: websocket\r\n");
    client.print("Connection: Upgrade\r\n");
    client.print("Sec-WebSocket-Accept: ");
    client.print(accept);
    client.print("\r\n\r\n");
}

String calculateAccept(String key) {
    key += "258EAFA5-E914-47DA-95CA-C5AB0DC85B11";
    uint8_t hash[20];
    sha1(key, hash);
    return base64_encode(hash, 20);
}
```

**Frame Handling**:

```cpp
void sendFrame(WiFiClient& client, const char* data) {
    size_t len = strlen(data);

    // FIN + TEXT opcode
    client.write(0x81);

    // Length encoding
    if (len < 126) {
        client.write((uint8_t)len);
    } else if (len < 65536) {
        client.write(126);
        client.write((uint8_t)(len >> 8));
        client.write((uint8_t)(len & 0xFF));
    }

    // Payload
    client.write(data, len);
}
```

**Global Function**:

```cpp
// Broadcast to all clients on a path
void wsock_send(const char* path, const char* msg) {
    for (int i = 0; i < MAX_WS_CLIENTS; i++) {
        if (wsClients[i].connected &&
            strcmp(wsClients[i].path, path) == 0) {
            sendFrame(wsClients[i].client, msg);
        }
    }
}
```

---

### web.h

**Purpose**: Web server function declarations.

```cpp
void webSetup();
void webEvent();
```

---

### webserver.h

**Purpose**: WebSocket class and server wrapper definitions.

```cpp
#define MAX_WS_CLIENTS 8

struct wsClient {
    WiFiClient client;
    char path[16];
    bool connected;
    unsigned long lastPing;
};

extern wsClient wsClients[MAX_WS_CLIENTS];

void wsock_send(const char* path, const char* msg);
void wsock_setup();
void wsock_loop();
```

---

## Network Files

### proxy.cpp

**Purpose**: Serial-to-TCP proxy for remote OTGW access.

**Key Functions**:

```cpp
void proxySetup();               // Initialize proxy server
void proxyEvent();               // Process proxy connections

// Internal
void acceptClient();             // Accept new connection
void forwardSerial();            // Serial → TCP
void forwardTCP();               // TCP → Serial
```

**Implementation**:

```cpp
#define PROXY_PORT 25238
#define MAX_PROXY_CLIENTS 2

WiFiServer proxyServer(PROXY_PORT);
WiFiClient proxyClients[MAX_PROXY_CLIENTS];

void proxySetup() {
    proxyServer.begin();
}

void proxyEvent() {
    // Accept new clients
    WiFiClient newClient = proxyServer.available();
    if (newClient) {
        for (int i = 0; i < MAX_PROXY_CLIENTS; i++) {
            if (!proxyClients[i].connected()) {
                proxyClients[i] = newClient;
                break;
            }
        }
    }

    // Forward Serial → TCP
    while (Serial.available()) {
        char c = Serial.read();
        // Parse for OT monitor
        otmonChar(c);
        // Forward to clients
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

---

### proxy.h

**Purpose**: Proxy function declarations.

```cpp
void proxySetup();
void proxyEvent();
```

---

### debug.cpp

**Purpose**: TCP debug logging server.

**Key Functions**:

```cpp
void debugSetup();               // Initialize debug server
void debugEvent();               // Process debug connections
void debugPrint(const char*);    // Send debug message
void debugPrintf(const char*, ...); // Formatted debug
```

**Implementation**:

```cpp
#define DEBUG_PORT 45256

WiFiServer debugServer(DEBUG_PORT);
WiFiClient debugClient;

void debugSetup() {
    debugServer.begin();
}

void debugPrint(const char* msg) {
    if (debugClient.connected()) {
        debugClient.print(msg);
    }
}
```

---

### debug.h

**Purpose**: Debug function declarations.

```cpp
void debugSetup();
void debugEvent();
void debugPrint(const char*);
void debugPrintf(const char*, ...);
```

---

## OpenTherm Files

### otmon.cpp

**Purpose**: OpenTherm message parsing and JSON formatting.

**Key Functions**:

```cpp
void otmonSetup();               // Initialize monitor
void otmonChar(char c);          // Process serial character
void parseMessage(const char*);  // Parse OT message
void formatJSON(otmessage*, char*); // Format as JSON
```

**Message Structure**:

```cpp
typedef union {
    unsigned raw;
    struct {
        unsigned int value: 16;   // Data value
        unsigned int dataid: 8;   // Message ID
        unsigned int spare: 4;    // Reserved
        unsigned int msgtype: 3;  // Message type
        unsigned int parity: 1;   // Parity bit
    } frame;
} otmessage;
```

**Parsing Logic**:

```cpp
void otmonChar(char c) {
    static char buffer[16];
    static int pos = 0;

    if (c == '\r' || c == '\n') {
        if (pos > 0) {
            buffer[pos] = '\0';
            parseMessage(buffer);
            pos = 0;
        }
    } else if (pos < sizeof(buffer) - 1) {
        buffer[pos++] = c;
    }
}

void parseMessage(const char* msg) {
    // Check prefix (T, B, R, A)
    char prefix = msg[0];
    if (prefix != 'T' && prefix != 'B' &&
        prefix != 'R' && prefix != 'A') {
        return;
    }

    // Parse hex value
    otmessage m;
    m.raw = strtoul(msg + 1, NULL, 16);

    // Format and broadcast
    char json[64];
    formatJSON(&m, json);

    wsock_send("/status.ws", json);
    wsock_send("/otlog.ws", msg);
}
```

**JSON Formatting**:

```cpp
void formatJSON(otmessage* m, char* json) {
    int id = m->frame.dataid;
    int val = m->frame.value;

    switch (msgFormats[id]) {
        case FORMAT_F88:
            // Fixed point 8.8
            sprintf(json, "{\"msgid%d\":\"%.2f\"}",
                    id, (float)val / 256.0);
            break;

        case FORMAT_FLAG8:
            // 8-bit flags (send each bit)
            for (int i = 0; i < 8; i++) {
                sprintf(json, "{\"msgid%dHB%d\":%d}",
                        id, i, (val >> (8 + i)) & 1);
                wsock_send("/status.ws", json);
            }
            for (int i = 0; i < 8; i++) {
                sprintf(json, "{\"msgid%dLB%d\":%d}",
                        id, i, (val >> i) & 1);
                wsock_send("/status.ws", json);
            }
            return;

        case FORMAT_U16:
            sprintf(json, "{\"msgid%d\":%u}", id, val);
            break;

        // ... other formats
    }
}
```

---

### otmon.h

**Purpose**: OpenTherm monitor declarations.

```cpp
void otmonSetup();
void otmonChar(char c);
```

---

### data.h

**Purpose**: OpenTherm message definitions and format tables.

**Contents**:

```cpp
// Message type strings
const char* msgTypes[] = {
    "Read-Data",
    "Write-Data",
    "Invalid-Data",
    "Reserved",
    "Read-Ack",
    "Write-Ack",
    "Data-Invalid",
    "Unknown-DataId"
};

// Format types
enum FormatType {
    FORMAT_NONE = 0,
    FORMAT_FLAG8,
    FORMAT_U8,
    FORMAT_S8,
    FORMAT_F88,
    FORMAT_U16,
    FORMAT_S16,
    FORMAT_SPECIAL
};

// Message format lookup table
const FormatType msgFormats[128] = {
    FORMAT_FLAG8,    // 0: Status
    FORMAT_F88,      // 1: Control setpoint
    FORMAT_FLAG8,    // 2: Master config
    FORMAT_FLAG8,    // 3: Slave config
    // ... continues for all 128 IDs
};

// Message names
const char* msgNames[128] = {
    "Status",
    "Control setpoint",
    "Master configuration",
    "Slave configuration",
    // ... continues
};
```

---

## ICSP Files

### icsp.cpp

**Purpose**: In-Circuit Serial Programming for PIC microcontrollers.

**Key Functions**:

```cpp
// Control
ICSPResult startFlash(const char* hexfile);
ICSPResult icspStep();           // Non-blocking step
void cancelFlash();              // Abort flashing

// Low-level
void icspEnter();                // Enter LVP mode
void icspExit();                 // Exit LVP mode
void icspCommand(byte cmd);      // Send 6-bit command
void icspLoadData(word data);    // Load 14-bit data
word icspReadData();             // Read 14-bit data
void icspIncrement();            // Increment address
void icspProgram();              // Execute programming
void icspBulkErase();            // Erase all memory
```

**State Machine**:

```cpp
enum ICSPState {
    ICSP_IDLE,
    ICSP_ENTER,
    ICSP_ERASE,
    ICSP_PROG_PROG,
    ICSP_PROG_CONF,
    ICSP_PROG_DATA,
    ICSP_VERIFY_PROG,
    ICSP_VERIFY_DATA,
    ICSP_EXIT,
    ICSP_DONE
};

ICSPState icspState = ICSP_IDLE;
```

**Programming Sequence**:

```cpp
ICSPResult icspStep() {
    switch (icspState) {
        case ICSP_ENTER:
            icspEnter();
            icspState = ICSP_ERASE;
            break;

        case ICSP_ERASE:
            icspBulkErase();
            icspState = ICSP_PROG_PROG;
            break;

        case ICSP_PROG_PROG:
            if (programNextWord()) {
                icspState = ICSP_PROG_CONF;
            }
            break;

        case ICSP_PROG_CONF:
            if (programConfig()) {
                icspState = ICSP_PROG_DATA;
            }
            break;

        case ICSP_PROG_DATA:
            if (programData()) {
                icspState = ICSP_VERIFY_PROG;
            }
            break;

        case ICSP_VERIFY_PROG:
            if (verifyProgram()) {
                icspState = ICSP_VERIFY_DATA;
            }
            break;

        case ICSP_VERIFY_DATA:
            if (verifyData()) {
                icspState = ICSP_EXIT;
            }
            break;

        case ICSP_EXIT:
            icspExit();
            icspState = ICSP_DONE;
            break;

        case ICSP_DONE:
            return ICSP_DONE;
    }

    return ICSP_BUSY;
}
```

**Bit-Banging**:

```cpp
void icspCommand(byte cmd) {
    for (int i = 0; i < 6; i++) {
        digitalWrite(ICSPCLK, HIGH);
        digitalWrite(ICSPDAT, (cmd >> i) & 1);
        delayMicroseconds(1);
        digitalWrite(ICSPCLK, LOW);
        delayMicroseconds(1);
    }
    delayMicroseconds(1);
}

void icspLoadData(word data) {
    icspCommand(0x02);  // Load program memory

    // Start bit
    digitalWrite(ICSPCLK, HIGH);
    digitalWrite(ICSPDAT, LOW);
    delayMicroseconds(1);
    digitalWrite(ICSPCLK, LOW);
    delayMicroseconds(1);

    // 14 data bits (LSB first)
    for (int i = 0; i < 14; i++) {
        digitalWrite(ICSPCLK, HIGH);
        digitalWrite(ICSPDAT, (data >> i) & 1);
        delayMicroseconds(1);
        digitalWrite(ICSPCLK, LOW);
        delayMicroseconds(1);
    }

    // Stop bit
    digitalWrite(ICSPCLK, HIGH);
    digitalWrite(ICSPDAT, LOW);
    delayMicroseconds(1);
    digitalWrite(ICSPCLK, LOW);
    delayMicroseconds(1);
}
```

---

### icsp.h

**Purpose**: ICSP declarations and result codes.

```cpp
enum ICSPResult {
    ICSP_OK = 0,
    ICSP_BUSY,
    ICSP_FILE_ERROR,
    ICSP_VERIFY_ERROR,
    ICSP_DONE
};

ICSPResult startFlash(const char* hexfile);
ICSPResult icspStep();
void cancelFlash();
```

---

## OTGWSerial Library

### OTGWSerial.h

**Purpose**: Serial communication library for PIC gateway.

**Class Definition**:

```cpp
class OTGWSerial : public Stream {
public:
    OTGWSerial();

    // Stream interface
    void begin(int rxpin, int txpin);
    int available();
    int read();
    int peek();
    size_t write(uint8_t);
    size_t write(const char*);
    void flush();

    // Firmware upgrade
    OTGWError startUpgrade(const char* hexfile);
    bool upgradeStep();
    void cancelUpgrade();
    int upgradeProgress();

    // Callbacks
    void setProgressCallback(OTGWProgressCallback cb);
    void setFinishedCallback(OTGWFinishedCallback cb);
    void setReportCallback(OTGWReportCallback cb);

    // Status
    bool upgrading();
    const char* getPICType();

private:
    // Internal state
    int _rxpin, _txpin;
    int _upgradeState;
    int _upgradePhase;
    int _upgradeProgress;
    OTGWError _lastError;

    // Hex file handling
    File _hexFile;
    HexRecord _currentRecord;

    // Callbacks
    OTGWProgressCallback _progressCb;
    OTGWFinishedCallback _finishedCb;
    OTGWReportCallback _reportCb;

    // Internal methods
    bool parseHexLine(const char* line);
    void sendBootloaderCmd(byte cmd, word addr = 0);
    bool waitAck(unsigned long timeout = 100);
    void resetPIC();
};
```

**Callback Types**:

```cpp
typedef void (*OTGWProgressCallback)(int phase, int percent);
typedef void (*OTGWFinishedCallback)(OTGWError result);
typedef void (*OTGWReportCallback)(const char* version, int pictype);
```

**Error Codes**:

```cpp
enum OTGWError {
    OTGW_ERROR_NONE = 0,
    OTGW_ERROR_MEMORY,
    OTGW_ERROR_OPEN,
    OTGW_ERROR_FORMAT,
    OTGW_ERROR_SIZE,
    OTGW_ERROR_CHECKSUM,
    OTGW_ERROR_INPROG,
    OTGW_ERROR_MAGIC,
    OTGW_ERROR_RESET,
    OTGW_ERROR_RETRIES,
    OTGW_ERROR_MISMATCHES,
    OTGW_ERROR_PICTYPE
};
```

---

### OTGWSerial.cpp

**Purpose**: Implementation of OTGWSerial library.

**Upgrade State Machine**:

```cpp
enum UpgradeState {
    UPG_IDLE,
    UPG_RESET,
    UPG_VERSION,
    UPG_DUMP,
    UPG_PREP,
    UPG_CODE,
    UPG_DATA,
    UPG_RESTORE,
    UPG_DONE
};
```

**Key Implementation**:

```cpp
OTGWError OTGWSerial::startUpgrade(const char* hexfile) {
    // Check if upgrade already in progress
    if (_upgradeState != UPG_IDLE) {
        return OTGW_ERROR_INPROG;
    }

    // Open hex file
    _hexFile = LittleFS.open(hexfile, "r");
    if (!_hexFile) {
        return OTGW_ERROR_OPEN;
    }

    // Validate hex file
    if (!validateHexFile()) {
        _hexFile.close();
        return OTGW_ERROR_FORMAT;
    }

    // Start upgrade
    _upgradeState = UPG_RESET;
    _upgradeProgress = 0;

    return OTGW_ERROR_NONE;
}

bool OTGWSerial::upgradeStep() {
    switch (_upgradeState) {
        case UPG_RESET:
            resetPIC();
            _upgradeState = UPG_VERSION;
            break;

        case UPG_VERSION:
            // Send MCHP key and get version
            Serial.write(0x00);  // Autobaud
            delay(10);
            Serial.print("MCHP");
            if (waitAck()) {
                _upgradeState = UPG_DUMP;
            }
            break;

        case UPG_DUMP:
            // Read EEPROM settings
            if (dumpEEPROM()) {
                _upgradeState = UPG_PREP;
            }
            break;

        case UPG_PREP:
            // Erase flash
            sendBootloaderCmd(CMD_ERASE);
            if (waitAck()) {
                _upgradeState = UPG_CODE;
            }
            break;

        case UPG_CODE:
            // Program code
            if (programNextBlock()) {
                _upgradeState = UPG_DATA;
            }
            updateProgress();
            break;

        case UPG_DATA:
            // Program EEPROM
            if (programData()) {
                _upgradeState = UPG_RESTORE;
            }
            break;

        case UPG_RESTORE:
            // Restore saved settings
            restoreEEPROM();
            _upgradeState = UPG_DONE;
            break;

        case UPG_DONE:
            _hexFile.close();
            if (_finishedCb) {
                _finishedCb(OTGW_ERROR_NONE);
            }
            _upgradeState = UPG_IDLE;
            return false;
    }

    return true;
}
```

**Hex File Parsing**:

```cpp
bool OTGWSerial::parseHexLine(const char* line) {
    if (line[0] != ':') return false;

    // Parse byte count
    _currentRecord.byteCount = hexByte(line + 1);

    // Parse address
    _currentRecord.address = hexWord(line + 3);

    // Parse record type
    _currentRecord.type = hexByte(line + 7);

    // Parse data
    for (int i = 0; i < _currentRecord.byteCount; i++) {
        _currentRecord.data[i] = hexByte(line + 9 + i * 2);
    }

    // Verify checksum
    byte checksum = hexByte(line + 9 + _currentRecord.byteCount * 2);
    byte calculated = calculateChecksum(&_currentRecord);

    return checksum == calculated;
}

byte hexByte(const char* s) {
    return (hexDigit(s[0]) << 4) | hexDigit(s[1]);
}

word hexWord(const char* s) {
    return (hexByte(s) << 8) | hexByte(s + 2);
}

byte hexDigit(char c) {
    if (c >= '0' && c <= '9') return c - '0';
    if (c >= 'A' && c <= 'F') return c - 'A' + 10;
    if (c >= 'a' && c <= 'f') return c - 'a' + 10;
    return 0;
}
```

---

## Data Files (data/)

### HTML Files

| File | Purpose |
|------|---------|
| index.html | Main status dashboard |
| phone.html | Mobile control interface |
| firmware.html | Firmware management |
| upload.html | File upload form |
| upgrade.html | MCU upgrade form |
| flash.html | PIC flashing interface |
| otlog.html | OpenTherm message log |
| about.html | About/credits page |

### CSS Files

| File | Purpose |
|------|---------|
| otgwmcu.css | Main stylesheet |

### JavaScript Files

| File | Purpose |
|------|---------|
| status.js | Real-time status WebSocket |
| upgrade.js | Firmware upload handler |
| otlog.js | Message log WebSocket |
| about.js | Version info fetcher |

### Image Files

| File | Purpose |
|------|---------|
| favicon.png | Browser favicon |
| flame-on.png / flame-off.png | Flame status icons |
| chmode-on.png / chmode-off.png | CH mode icons |
| dhwmode-on.png / dhwmode-off.png | DHW mode icons |
| online.png / offline.png | Connection icons |
| warmer.png / colder.png | Temperature control buttons |
| add.png / delete.png / refresh.png / download.png | Action icons |

### Firmware Files

**PIC16F88** (`data/pic16f88/`):
- gateway.hex, gateway.ver
- diagnose.hex, diagnose.ver
- interface.hex, interface.ver

**PIC16F1847** (`data/pic16f1847/`):
- gateway.hex, gateway.ver
- diagnose.hex, diagnose.ver
- interface.hex, interface.ver

---

## Code Conventions

### Naming

- Functions: `camelCase`
- Constants: `UPPER_CASE`
- Classes: `PascalCase`
- Variables: `camelCase` or `_prefixed` for private

### File Organization

1. Includes
2. Defines/Constants
3. Type definitions
4. Global variables
5. Function declarations
6. Function implementations

### Error Handling

- Functions return error codes when possible
- Callbacks used for async operations
- LED indicators for user feedback

### Memory Management

- Avoid dynamic allocation in loops
- Use fixed-size buffers
- Check available heap before large operations
