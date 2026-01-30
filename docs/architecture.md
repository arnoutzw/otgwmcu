# System Architecture

## Overview

OTGWMCU is built on the ESP8266 Arduino framework and implements a multi-layered architecture that bridges hardware communication with network services.

## System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         ESP8266 (NodeMCU)                        │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                      Application Layer                       ││
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐ ││
│  │  │   Web   │  │  Proxy  │  │  Debug  │  │   OT Monitor    │ ││
│  │  │ Server  │  │ Server  │  │ Server  │  │   (otmon.cpp)   │ ││
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────────┬────────┘ ││
│  └───────┼────────────┼───────────┼─────────────────┼──────────┘│
│          │            │           │                 │            │
│  ┌───────┴────────────┴───────────┴─────────────────┴──────────┐│
│  │                    Communication Layer                       ││
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  ││
│  │  │  WebSocket  │  │    TCP      │  │   Serial (UART)     │  ││
│  │  │   Handler   │  │  Handlers   │  │   OTGWSerial Lib    │  ││
│  │  └─────────────┘  └─────────────┘  └──────────┬──────────┘  ││
│  └───────────────────────────────────────────────┼──────────────┘│
│                                                  │                │
│  ┌───────────────────────────────────────────────┼──────────────┐│
│  │                    Hardware Layer             │              ││
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌────┴────┐         ││
│  │  │  GPIO   │  │   I2C   │  │  ICSP   │  │  UART   │         ││
│  │  │ (LEDs,  │  │(Watchdog│  │ (PIC    │  │  (PIC   │         ││
│  │  │ Buttons)│  │ ATtiny) │  │ Flash)  │  │  Comm)  │         ││
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘         ││
│  └──────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
    ┌──────────┐        ┌──────────┐        ┌──────────┐
    │ ATtiny85 │        │   PIC    │        │ Network  │
    │ Watchdog │        │ Gateway  │        │ Clients  │
    └──────────┘        └──────────┘        └──────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │ OpenTherm Bus    │
                    │ (Thermostat ↔    │
                    │  Boiler)         │
                    └──────────────────┘
```

## Component Layers

### Application Layer

| Component | File(s) | Purpose |
|-----------|---------|---------|
| Web Server | web.cpp, webserver.cpp | HTTP endpoints, file serving, WebSocket management |
| Proxy Server | proxy.cpp | Serial-to-TCP bridge for remote OTGW access |
| Debug Server | debug.cpp | TCP-based debug logging |
| OT Monitor | otmon.cpp | OpenTherm message parsing and JSON conversion |

### Communication Layer

| Component | Files | Purpose |
|-----------|-------|---------|
| WebSocket Handler | webserver.cpp | RFC 6455 WebSocket protocol implementation |
| TCP Handlers | proxy.cpp, debug.cpp | Multi-client TCP connection management |
| OTGWSerial Library | libraries/OTGWSerial/* | PIC communication and firmware upgrade protocol |

### Hardware Layer

| Component | Files | Purpose |
|-----------|-------|---------|
| GPIO Control | otgwmcu.h, otgwmcu.ino | LED control, button handling |
| I2C Interface | otgwmcu.ino | ATtiny85 watchdog communication |
| ICSP Programming | icsp.cpp, icsp.h | PIC microcontroller flashing |
| UART | OTGWSerial.cpp | Serial communication with PIC gateway |

## State Machines

### Main Operation Mode

```
                    ┌─────────────────┐
                    │      Boot       │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  WiFi Connect   │◄─────────────────┐
                    │  (WiFiManager)  │                  │
                    └────────┬────────┘                  │
                             │                           │
                             ▼                           │
              ┌──────────────────────────────┐           │
              │        OPER_NORMAL           │           │
              │  (Main operational loop)     │           │
              └──────────────┬───────────────┘           │
                             │                           │
            ┌────────────────┼────────────────┐          │
            │                │                │          │
            ▼                ▼                ▼          │
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐   │
    │  OTA Button  │ │ Reset Button │ │   Normal     │   │
    │  (2+ sec)    │ │  (2+ sec)    │ │  Operation   │   │
    └──────┬───────┘ └──────┬───────┘ └──────────────┘   │
           │                │                            │
           ▼                ▼                            │
    ┌──────────────┐ ┌──────────────┐                    │
    │  OTA Update  │ │  OPER_FLASH  │                    │
    │  (download)  │ │  (PIC flash) │                    │
    └──────┬───────┘ └──────┬───────┘                    │
           │                │                            │
           └────────────────┴────────────────────────────┘
                        (Reboot)
```

### ICSP Programming State Machine

```
┌─────────┐
│  IDLE   │◄─────────────────────────────────────────┐
└────┬────┘                                          │
     │ startFlash()                                  │
     ▼                                               │
┌─────────────┐    Error                             │
│ PROG_PROG   │─────────────────────────────────────►│
│ (Program    │                                      │
│  Memory)    │                                      │
└─────┬───────┘                                      │
      │ Complete                                     │
      ▼                                              │
┌─────────────┐    Error                             │
│ PROG_CONF   │─────────────────────────────────────►│
│ (Config     │                                      │
│  Words)     │                                      │
└─────┬───────┘                                      │
      │ Complete                                     │
      ▼                                              │
┌─────────────┐    Error                             │
│ PROG_DATA   │─────────────────────────────────────►│
│ (Data       │                                      │
│  Memory)    │                                      │
└─────┬───────┘                                      │
      │ Complete                                     │
      ▼                                              │
┌─────────────┐    Error                             │
│ VERIFY_PROG │─────────────────────────────────────►│
│ (Verify     │                                      │
│  Program)   │                                      │
└─────┬───────┘                                      │
      │ Complete                                     │
      ▼                                              │
┌─────────────┐    Error                             │
│ VERIFY_DATA │─────────────────────────────────────►│
│ (Verify     │                                      │
│  Data)      │                                      │
└─────┬───────┘                                      │
      │ Success                                      │
      ▼                                              │
┌─────────────┐                                      │
│  COMPLETE   │──────────────────────────────────────┘
└─────────────┘
```

### Firmware Upgrade State Machine (OTGWSerial)

```
┌───────────────────────────────────────────────────────────────┐
│                     Firmware Upgrade States                    │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐ │
│  │ IDLE    │────►│ RESET   │────►│ VERSION │────►│ DUMP    │ │
│  │         │     │ PIC     │     │ CHECK   │     │ EEPROM  │ │
│  └─────────┘     └─────────┘     └─────────┘     └─────────┘ │
│                                                       │       │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐         │       │
│  │ DONE    │◄────│ DATA    │◄────│ CODE    │◄────────┘       │
│  │         │     │ (EEPROM)│     │ (Flash) │                 │
│  └─────────┘     └─────────┘     └─────────┘                 │
│       │                                                       │
│       ▼                                                       │
│  ┌─────────┐                                                  │
│  │ RESTORE │ (Restore EEPROM settings)                       │
│  └─────────┘                                                  │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

## Design Patterns

### 1. Event-Driven Architecture

The main loop processes events from multiple sources:

```cpp
void loop() {
    // Watchdog management
    clearwdt();

    // Button event handling
    handleButtons();

    // Network event handling
    proxyEvent();   // Serial ↔ TCP
    debugEvent();   // Debug logging
    webEvent();     // HTTP + WebSocket

    // ICSP step processing (when flashing)
    if (operatingmode == OPER_FLASH) {
        icspStep();
    }
}
```

### 2. Callback Pattern

Used extensively for asynchronous operations:

```cpp
// Progress callback during firmware upgrade
typedef void (*OTGWProgressCallback)(int phase, int pct);

// Completion callback
typedef void (*OTGWFinishedCallback)(OTGWError result);

// Firmware report callback
typedef void (*OTGWReportCallback)(const char* version, int ptype);
```

### 3. Resource Pooling

Fixed-size pools for network connections:

```cpp
// WebSocket clients (max 8)
struct wsClient {
    WiFiClient client;
    char path[16];
    bool connected;
} wsClients[8];

// Proxy clients (max 2)
WiFiClient proxyClients[2];

// Debug client (single)
WiFiClient debugClient;
```

### 4. Observer Pattern (WebSocket Broadcasting)

Status changes are broadcast to all connected WebSocket clients:

```cpp
void wsock_send(const char *path, const char *msg) {
    for (int i = 0; i < MAX_WS_CLIENTS; i++) {
        if (wsClients[i].connected &&
            strcmp(wsClients[i].path, path) == 0) {
            sendWebSocketFrame(wsClients[i].client, msg);
        }
    }
}
```

## Memory Management

### Flash Memory Layout (4MB)

```
┌──────────────────────────────────────┐ 0x000000
│                                      │
│           Sketch/Firmware            │
│              (~1MB max)              │
│                                      │
├──────────────────────────────────────┤ 0x300000
│                                      │
│         LittleFS Filesystem          │
│              (1MB)                   │
│                                      │
│   - HTML/CSS/JS files                │
│   - Firmware images (.hex)           │
│   - Version files (.ver)             │
│   - OTA URL configuration            │
│                                      │
└──────────────────────────────────────┘ 0x400000
```

### RAM Allocation

- **Total Available**: ~80KB
- **Typical Usage**: ~50% during normal operation
- **Critical Operations**: Firmware upgrades carefully manage buffers

## Hardware Abstraction

### Pin Definitions (otgwmcu.h)

```cpp
// I2C (ATtiny85 Watchdog)
#define SCL       D1  // GPIO5
#define SDA       D2  // GPIO4

// Control
#define BUTTON    D3  // GPIO0  - Reset button
#define PICRST    D5  // GPIO14 - PIC reset line
#define OTABUTTON D6  // GPIO12 - OTA update button

// Status LEDs
#define LED1      D4  // GPIO2  - Main status LED
#define LED2      D0  // GPIO16 - PIC activity LED

// ICSP Programming
#define ICSPDAT   D7  // GPIO13 - Data line
#define ICSPCLK   D6  // GPIO12 - Clock line
#define PICMCLR   D5  // GPIO14 - MCLR/Reset
```

## Error Handling

### Error Categories

1. **Communication Errors**: Serial timeouts, network disconnections
2. **File System Errors**: Missing files, corrupt data
3. **Programming Errors**: ICSP failures, verification mismatches
4. **Protocol Errors**: Invalid messages, checksum failures

### Error Recovery Strategies

- **Retry Logic**: Automatic retries with configurable limits
- **Graceful Degradation**: Continue operation when non-critical errors occur
- **LED Feedback**: Visual indicators for error states
- **WebSocket Notifications**: Real-time error reporting to clients
