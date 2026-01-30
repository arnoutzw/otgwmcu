# Web Interface Documentation

## Overview

The OTGWMCU web interface provides a browser-based control panel for monitoring and managing the OpenTherm Gateway. It consists of HTML pages styled with CSS and enhanced with JavaScript for real-time updates via WebSockets.

## Pages

### index.html - Main Status Page

**Purpose**: Primary dashboard showing system status and real-time heating information.

**Features**:
- Connection status indicator (online/offline)
- Central heating (CH) mode status with icon
- Domestic hot water (DHW) mode status with icon
- Flame status indicator
- Current temperatures display
- Error counters
- Navigation to other pages

**Key Elements**:
```html
<div id="online">      <!-- Connection status icon -->
<div id="chmode">      <!-- Central heating mode -->
<div id="dhwmode">     <!-- DHW mode -->
<div id="flame">       <!-- Flame indicator -->
<span id="roomtemp">   <!-- Room temperature -->
<span id="setpoint">   <!-- Target setpoint -->
<span id="chtemp">     <!-- CH water temperature -->
```

### phone.html - Mobile Control Interface

**Purpose**: Touch-optimized interface for controlling heating from a smartphone.

**Features**:
- Large touch-friendly buttons
- Temperature adjustment (warmer/colder)
- Current setpoint display
- Room temperature display
- Simplified interface for quick adjustments

**Layout**:
```
┌─────────────────────────────┐
│      Room: 20.5°C           │
│      Target: 21.0°C         │
├─────────────────────────────┤
│   ┌─────────┐ ┌─────────┐   │
│   │         │ │         │   │
│   │ WARMER  │ │ COLDER  │   │
│   │   ▲     │ │   ▼     │   │
│   └─────────┘ └─────────┘   │
├─────────────────────────────┤
│         [Status]            │
└─────────────────────────────┘
```

### firmware.html - Firmware Management

**Purpose**: Manage PIC microcontroller firmware files.

**Features**:
- List available firmware files
- Download firmware from device
- Delete firmware files
- Upload new firmware
- Version information display
- Firmware upgrade initiation

**Firmware Types**:
- `gateway.hex` - Main gateway firmware
- `diagnose.hex` - Diagnostic firmware
- `interface.hex` - Interface firmware

### upload.html - File Upload

**Purpose**: Upload firmware files to the device filesystem.

**Features**:
- File selection
- Upload progress display
- File type validation
- Success/error feedback

### upgrade.html - MCU Upgrade

**Purpose**: Update the ESP8266 firmware and filesystem.

**Features**:
- Sketch (firmware) upload
- Filesystem (LittleFS) upload
- Progress tracking
- Version comparison

### flash.html - PIC Flashing

**Purpose**: Program blank PIC16F1847 microcontrollers via ICSP.

**Features**:
- Step-by-step flashing process
- Progress indicator
- Error reporting
- Verification status

### otlog.html - OpenTherm Log

**Purpose**: Real-time log of OpenTherm messages.

**Features**:
- Live message streaming
- Message decoding
- Scrollback buffer (32MB limit)
- Auto-scroll control
- Clear log function

**Message Format**:
```
T12345678  →  Thermostat request (raw hex)
B12345678  →  Boiler response (raw hex)
R12345678  →  Gateway to thermostat
A12345678  →  Gateway to boiler
```

### about.html - About Page

**Purpose**: System information and credits.

**Features**:
- Firmware version
- Hardware information
- Attribution and credits
- Links to documentation

## CSS Styling (otgwmcu.css)

### Color Scheme

```css
/* Primary Colors */
--primary-green: #509e0e;      /* Main accent color */
--background: #f5f5f5;         /* Page background */
--text-dark: #333333;          /* Primary text */
--border-color: #cccccc;       /* Borders */

/* Status Colors */
--status-on: #4CAF50;          /* Active/enabled */
--status-off: #9E9E9E;         /* Inactive/disabled */
--error-red: #F44336;          /* Errors */
--warning-orange: #FF9800;     /* Warnings */
```

### Layout

The interface uses a grid-based layout:

```css
.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
    padding: 20px;
}

.card {
    background: white;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    padding: 20px;
}
```

### Responsive Design

Media queries for different screen sizes:

```css
/* Tablet */
@media (max-width: 768px) {
    .container { grid-template-columns: 1fr; }
}

/* Phone */
@media (max-width: 480px) {
    .nav { flex-direction: column; }
    .card { padding: 10px; }
}
```

## JavaScript Modules

### status.js - Real-time Status Updates

**Purpose**: Maintains WebSocket connection for live status updates.

**Key Functions**:

```javascript
// WebSocket connection management
function connectWebSocket() {
    ws = new WebSocket('ws://' + location.host + '/status.ws');
    ws.onmessage = handleStatusMessage;
    ws.onclose = reconnectWebSocket;
}

// Message handling
function handleStatusMessage(event) {
    var data = JSON.parse(event.data);
    // Update DOM elements based on received data
    updateTemperatures(data);
    updateFlags(data);
    updateErrors(data);
}

// DOM updates
function updateTemperatures(data) {
    if (data.msgid24) setElement('roomtemp', data.msgid24);
    if (data.msgid25) setElement('chtemp', data.msgid25);
    if (data.msgid16) setElement('setpoint', data.msgid16);
}
```

**Message Format**:
```json
{
    "msgid24": "20.50",       // Room temperature
    "msgid25": "45.00",       // CH water temperature
    "msgid16": "21.00",       // Room setpoint
    "msgid0HB0": 1,           // CH enable flag
    "msgid0LB0": 1            // Flame status
}
```

### upgrade.js - Firmware Upgrade Handler

**Purpose**: Manages firmware upload and upgrade process.

**Key Functions**:

```javascript
// File upload with progress
function uploadFile(file, endpoint) {
    var xhr = new XMLHttpRequest();
    xhr.upload.onprogress = function(e) {
        var pct = (e.loaded / e.total) * 100;
        updateProgress(pct);
    };
    xhr.open('POST', endpoint);
    xhr.send(file);
}

// Version comparison
function compareVersions(current, available) {
    // Parse and compare version strings
}

// Build firmware table
function buildFirmwareTable(files) {
    // Generate HTML table from file list
}
```

### otlog.js - Message Log Handler

**Purpose**: Displays real-time OpenTherm message log.

**Key Functions**:

```javascript
// WebSocket for log messages
function connectLogSocket() {
    ws = new WebSocket('ws://' + location.host + '/otlog.ws');
    ws.onmessage = appendLogMessage;
}

// Log management
function appendLogMessage(event) {
    var log = document.getElementById('log');
    log.innerHTML += event.data + '\n';

    // Limit scrollback
    if (log.innerHTML.length > MAX_LOG_SIZE) {
        trimLog();
    }

    // Auto-scroll if enabled
    if (autoScroll) {
        log.scrollTop = log.scrollHeight;
    }
}

// Clear log
function clearLog() {
    document.getElementById('log').innerHTML = '';
}
```

### about.js - Version Information

**Purpose**: Fetches and displays version information.

**Key Functions**:

```javascript
// Fetch OTA version info
function fetchVersionInfo() {
    fetch('/otainfo.json')
        .then(response => response.json())
        .then(data => {
            updateVersionDisplay(data);
        });
}
```

## Icons and Images

Located in `/data/`:

| File | Purpose | Used On |
|------|---------|---------|
| `favicon.png` | Browser tab icon | All pages |
| `flame-on.png` | Flame active | index.html |
| `flame-off.png` | Flame inactive | index.html |
| `chmode-on.png` | CH enabled | index.html |
| `chmode-off.png` | CH disabled | index.html |
| `dhwmode-on.png` | DHW enabled | index.html |
| `dhwmode-off.png` | DHW disabled | index.html |
| `online.png` | Connected | index.html |
| `offline.png` | Disconnected | index.html |
| `warmer.png` | Increase temp | phone.html |
| `colder.png` | Decrease temp | phone.html |
| `add.png` | Add/upload | firmware.html |
| `delete.png` | Delete file | firmware.html |
| `refresh.png` | Refresh list | firmware.html |
| `download.png` | Download file | firmware.html |

## Navigation Structure

```
┌─────────────────────────────────────────┐
│              Navigation Bar              │
├────────┬────────┬────────┬─────────────┤
│  Home  │Firmware│  Log   │    About    │
│(index) │        │(otlog) │             │
└────────┴────────┴────────┴─────────────┘
         │
         ├── upload.html (from Firmware)
         ├── upgrade.html (from Firmware)
         ├── flash.html (from Firmware)
         └── phone.html (linked from Home)
```

## Form Submissions

### Command Form (index.html, phone.html)

```html
<form action="/command.cgi" method="GET">
    <input type="hidden" name="cmd" value="TT=21.0">
    <button type="submit">Set Temperature</button>
</form>
```

### Upload Form (upload.html)

```html
<form action="/upload.html" method="POST"
      enctype="multipart/form-data">
    <input type="file" name="file" accept=".hex,.ver">
    <button type="submit">Upload</button>
</form>
```

### Upgrade Form (upgrade.html)

```html
<form action="/update.html" method="POST"
      enctype="multipart/form-data">
    <input type="file" name="firmware" accept=".bin">
    <button type="submit">Update Firmware</button>
</form>
```

## Error Handling

### Connection Loss

```javascript
ws.onclose = function() {
    setStatusOffline();
    setTimeout(reconnectWebSocket, 5000);  // Retry in 5 seconds
};

ws.onerror = function(error) {
    console.error('WebSocket error:', error);
    showErrorMessage('Connection error');
};
```

### Upload Errors

```javascript
xhr.onerror = function() {
    showError('Upload failed');
};

xhr.onload = function() {
    if (xhr.status !== 200) {
        showError('Server error: ' + xhr.statusText);
    }
};
```

## Browser Compatibility

The web interface is designed to work with:
- Chrome/Chromium 60+
- Firefox 55+
- Safari 11+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome for Android)

**Note**: Internet Explorer is not supported due to WebSocket and modern JavaScript requirements.
