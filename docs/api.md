# API Reference

## Overview

OTGWMCU provides HTTP endpoints for web interface functionality and WebSocket endpoints for real-time communication.

## HTTP Endpoints

### Static Files

| Path | Method | Description |
|------|--------|-------------|
| `/` | GET | Main status page (index.html) |
| `/index.html` | GET | Main status page |
| `/phone.html` | GET | Mobile control interface |
| `/firmware.html` | GET | Firmware management page |
| `/upload.html` | GET | File upload page |
| `/upgrade.html` | GET | MCU upgrade page |
| `/flash.html` | GET | PIC flashing page |
| `/otlog.html` | GET | OpenTherm log viewer |
| `/about.html` | GET | About page |
| `/otgwmcu.css` | GET | Stylesheet |
| `/*.js` | GET | JavaScript files |
| `/*.png` | GET | Image files |

### Dynamic Endpoints

#### GET /filelist.js

Returns a JavaScript file containing firmware file listings.

**Response**:
```javascript
var files88 = [
    {name: "gateway.hex", size: 12345, version: "4.3"},
    {name: "diagnose.hex", size: 8765, version: "1.0"}
];
var files1847 = [
    {name: "gateway.hex", size: 15678, version: "6.6"},
    {name: "diagnose.hex", size: 9876, version: "1.0"}
];
```

#### GET /command.cgi

Send commands to the OTGW.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `cmd` | string | Command to send to OTGW |

**Examples**:
```
GET /command.cgi?cmd=TT=21.0    # Set target temperature
GET /command.cgi?cmd=CH=1       # Enable central heating
GET /command.cgi?cmd=PS=1       # Print summary
```

**Response**:
```
HTTP/1.1 200 OK
Content-Type: text/plain

OK
```

#### GET /debug.html

Returns system debug information.

**Response**:
```html
<html>
<body>
<pre>
Free Heap: 32456
Chip ID: 0x12345678
Flash Size: 4194304
Sketch Size: 456789
Free Sketch Space: 1234567
SDK Version: 2.2.2
...
</pre>
</body>
</html>
```

#### GET /otainfo.json

Returns OTA version information.

**Response**:
```json
{
    "current": "0.13",
    "available": "0.14",
    "url": "http://otgw.tclcode.com/ota"
}
```

#### POST /upload.html

Upload a file to the device filesystem.

**Request**:
```
POST /upload.html HTTP/1.1
Content-Type: multipart/form-data; boundary=----FormBoundary

------FormBoundary
Content-Disposition: form-data; name="file"; filename="gateway.hex"
Content-Type: application/octet-stream

[file contents]
------FormBoundary--
```

**Response**:
```html
<html>
<body>
Upload successful
</body>
</html>
```

#### POST /update.html

Upload and flash ESP8266 firmware.

**Request**:
```
POST /update.html HTTP/1.1
Content-Type: multipart/form-data; boundary=----FormBoundary

------FormBoundary
Content-Disposition: form-data; name="firmware"; filename="otgwmcu.ino.bin"
Content-Type: application/octet-stream

[firmware binary]
------FormBoundary--
```

**Response**: Device reboots after successful update.

#### GET /ota.html

Trigger OTA update from server.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `url` | string | (Optional) OTA server URL |

**Response**:
```
HTTP/1.1 200 OK

Starting OTA update...
```

#### GET /download.html

Initiate PIC firmware download/upgrade.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `file` | string | Firmware filename |
| `pic` | string | PIC type (88 or 1847) |

**Example**:
```
GET /download.html?file=gateway.hex&pic=1847
```

#### GET /flash.html

Initiate ICSP flashing of blank PIC.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `start` | string | Set to "1" to begin |

#### DELETE /delete

Delete a file from the filesystem.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `file` | string | Filename to delete |
| `dir` | string | Directory (pic16f88 or pic16f1847) |

**Example**:
```
DELETE /delete?file=gateway.hex&dir=pic16f1847
```

## WebSocket Endpoints

### /status.ws

Real-time status updates for heating system monitoring.

**Connection**:
```javascript
ws = new WebSocket('ws://' + location.host + '/status.ws');
```

**Message Format** (Server → Client):

Messages are JSON objects with OpenTherm data:

```json
// Temperature values (f8.8 format, converted to string)
{"msgid24": "20.50"}     // Room temperature
{"msgid25": "45.00"}     // CH water temperature
{"msgid16": "21.00"}     // Room setpoint
{"msgid17": "65.5"}      // Relative modulation level
{"msgid26": "55.00"}     // DHW temperature
{"msgid27": "-5.00"}     // Outside temperature
{"msgid28": "35.00"}     // Return water temperature
{"msgid18": "1.5"}       // CH water pressure

// Flag values (individual bits from flag bytes)
{"msgid0HB0": 1}         // CH enable
{"msgid0HB1": 1}         // DHW enable
{"msgid0HB2": 0}         // Cooling enable
{"msgid0HB3": 0}         // OTC active
{"msgid0LB0": 0}         // Fault indication
{"msgid0LB1": 1}         // CH mode active
{"msgid0LB2": 1}         // DHW mode active
{"msgid0LB3": 1}         // Flame status

// Integer values
{"msgid116": 256}        // Burner starts
{"msgid117": 1234}       // CH pump starts
{"msgid120": 5678}       // Burner operation hours
```

**Message ID Reference**:

| ID | Name | Format | Description |
|----|------|--------|-------------|
| 0 | Status | Flag8/Flag8 | Master/slave status flags |
| 1 | Control setpoint | f8.8 | CH water setpoint |
| 5 | App-specific flags | Flag8/Flag8 | Application flags |
| 9 | Remote override | f8.8 | Remote room setpoint |
| 16 | Room setpoint | f8.8 | Current room setpoint |
| 17 | Modulation level | f8.8 | Current modulation % |
| 18 | CH pressure | f8.8 | Water pressure (bar) |
| 24 | Room temperature | f8.8 | Current room temp |
| 25 | Boiler water temp | f8.8 | CH water temp |
| 26 | DHW temperature | f8.8 | Hot water temp |
| 27 | Outside temp | f8.8 | Outdoor temp |
| 28 | Return water temp | f8.8 | Return temp |

### /otlog.ws

Real-time OpenTherm message log stream.

**Connection**:
```javascript
ws = new WebSocket('ws://' + location.host + '/otlog.ws');
```

**Message Format** (Server → Client):

Raw OpenTherm messages as text lines:

```
T00000100    // Thermostat → Boiler request
B40000100    // Boiler → Thermostat response
R00000100    // Gateway → Thermostat (modified)
A40000100    // Gateway → Boiler (modified)
```

**Message Prefixes**:

| Prefix | Meaning |
|--------|---------|
| T | Thermostat request (original) |
| B | Boiler response (original) |
| R | Gateway to thermostat (may be modified) |
| A | Gateway to boiler (may be modified) |
| E | Error message |
| O | Override information |

### /download.ws

Firmware upgrade progress notifications.

**Connection**:
```javascript
ws = new WebSocket('ws://' + location.host + '/download.ws');
```

**Message Format** (Server → Client):

```json
// Progress updates
{"progress": 0}          // Starting
{"progress": 25}         // 25% complete
{"progress": 100}        // Complete

// Status messages
{"status": "Erasing..."}
{"status": "Programming..."}
{"status": "Verifying..."}

// Completion
{"done": true}
{"done": false, "error": "Verification failed"}

// Detailed progress
{"phase": "code", "address": "0x0100", "progress": 45}
```

## OTGW Commands

Commands sent via `/command.cgi` or the telnet proxy (port 25238).

### Temperature Commands

| Command | Description | Example |
|---------|-------------|---------|
| `TT=<temp>` | Temporary target temperature | `TT=21.5` |
| `TC=<temp>` | Constant target temperature | `TC=20.0` |
| `OT=<temp>` | Outside temperature | `OT=-5.0` |

### Mode Commands

| Command | Description | Example |
|---------|-------------|---------|
| `CH=<0/1>` | Central heating enable | `CH=1` |
| `HW=<0/1>` | Hot water enable | `HW=1` |
| `CS=<temp>` | Control setpoint | `CS=60` |

### Information Commands

| Command | Description | Response |
|---------|-------------|----------|
| `PS=1` | Print summary | Status summary |
| `PR=A` | Print about | Version info |
| `PR=B` | Print build | Build info |
| `PR=G` | Print GPIO | GPIO status |
| `PR=M` | Print mode | Current mode |
| `PR=O` | Print overrides | Override status |
| `PR=P` | Print parameters | Parameter list |
| `PR=R` | Print report | Full report |
| `PR=S` | Print settings | Settings |
| `PR=T` | Print tweaks | Tweak values |
| `PR=W` | Print watchdog | Watchdog status |

### Configuration Commands

| Command | Description | Example |
|---------|-------------|---------|
| `GW=<0/1>` | Gateway mode | `GW=1` |
| `IT=<0/1>` | Ignore transitions | `IT=1` |
| `VS=<0-255>` | Voltage reference | `VS=128` |

## Error Responses

### HTTP Errors

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad request (missing parameters) |
| 404 | File not found |
| 500 | Internal server error |
| 503 | Service unavailable (upgrade in progress) |

### WebSocket Errors

Connection may close with standard WebSocket close codes:
- 1000: Normal closure
- 1001: Going away (server shutdown)
- 1006: Abnormal closure (connection lost)

## Rate Limits

- **HTTP requests**: No explicit limit, but ESP8266 has limited resources
- **WebSocket messages**: Messages are sent as events occur (typically 1-10/second)
- **Command rate**: Recommended max 1 command/second to avoid serial buffer overflow

## Authentication

Currently, there is no authentication. The web interface is intended for use on a trusted local network only.

## CORS

No CORS headers are set. The interface is designed for same-origin access only.

## Examples

### JavaScript: Connect to Status WebSocket

```javascript
function connectStatus() {
    const ws = new WebSocket('ws://' + location.host + '/status.ws');

    ws.onopen = function() {
        console.log('Connected to status');
    };

    ws.onmessage = function(event) {
        const data = JSON.parse(event.data);

        // Update temperature displays
        if (data.msgid24) {
            document.getElementById('roomtemp').textContent = data.msgid24 + '°C';
        }
        if (data.msgid25) {
            document.getElementById('chtemp').textContent = data.msgid25 + '°C';
        }

        // Update flame status
        if (data.msgid0LB3 !== undefined) {
            document.getElementById('flame').src =
                data.msgid0LB3 ? 'flame-on.png' : 'flame-off.png';
        }
    };

    ws.onclose = function() {
        // Reconnect after 5 seconds
        setTimeout(connectStatus, 5000);
    };
}
```

### JavaScript: Send Command

```javascript
function sendCommand(cmd) {
    fetch('/command.cgi?cmd=' + encodeURIComponent(cmd))
        .then(response => response.text())
        .then(result => {
            console.log('Command result:', result);
        })
        .catch(error => {
            console.error('Command failed:', error);
        });
}

// Examples
sendCommand('TT=21.0');  // Set temperature to 21°C
sendCommand('CH=1');     // Enable central heating
sendCommand('PS=1');     // Print summary
```

### cURL: Upload Firmware

```bash
curl -X POST \
  -F "file=@gateway.hex" \
  http://192.168.1.100/upload.html
```

### cURL: Send Command

```bash
curl "http://192.168.1.100/command.cgi?cmd=TT=21.0"
```

### Python: Monitor Status

```python
import websocket
import json

def on_message(ws, message):
    data = json.loads(message)
    for key, value in data.items():
        print(f"{key}: {value}")

def on_error(ws, error):
    print(f"Error: {error}")

def on_close(ws, close_status_code, close_msg):
    print("Connection closed")

def on_open(ws):
    print("Connected")

ws = websocket.WebSocketApp(
    "ws://192.168.1.100/status.ws",
    on_message=on_message,
    on_error=on_error,
    on_close=on_close,
    on_open=on_open
)

ws.run_forever()
```

### Telnet: Direct OTGW Access

```bash
telnet 192.168.1.100 25238

# Commands
PS=1        # Print summary
TT=21.0     # Set temperature
PR=A        # Print about info
```
