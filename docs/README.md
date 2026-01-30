# OTGWMCU Documentation

## Overview

**OTGWMCU** (OpenTherm Gateway Microcontroller Unit) is firmware for the NodeMCU/Wemos D1 Mini microcontroller used in the Nodo Shop WiFi version of the OpenTherm Gateway (OTGW).

**Current Version:** 0.13
**License:** MIT License

## What is OTGW?

The OpenTherm Gateway is a device that sits between a thermostat and a boiler that communicate using the OpenTherm protocol. It allows monitoring and modification of the communication between them, enabling advanced heating control scenarios.

## Key Features

- **Serial to Network Proxy**: Remote access to OTGW via TCP (port 25238)
- **Web-based Control Interface**: Monitor and control your heating system
- **Real-time Monitoring**: WebSocket-based live updates of temperatures, status, and messages
- **Firmware Management**: Upload, manage, and upgrade PIC microcontroller firmware
- **Over-the-Air Updates**: Update the ESP8266 firmware remotely
- **PIC Flashing**: Program blank PIC16F1847 microcontrollers via ICSP
- **Mobile-Friendly Interface**: Dedicated phone control page for heating adjustments

## Hardware Requirements

- NodeMCU or Wemos D1 Mini (ESP8266)
- OpenTherm Gateway with PIC16F88 or PIC16F1847 microcontroller
- Optional: ATtiny85 watchdog (for hardware watchdog functionality)

## Documentation Index

| Document | Description |
|----------|-------------|
| [Architecture](architecture.md) | System architecture, state machines, and design patterns |
| [Web Interface](web-interface.md) | HTML pages, CSS styling, and JavaScript functionality |
| [Communication](communication.md) | Network protocols, serial communication, and data formats |
| [Firmware](firmware.md) | PIC firmware, ICSP programming, and upgrade procedures |
| [API Reference](api.md) | HTTP endpoints, WebSocket protocols, and JSON formats |
| [Build Guide](build.md) | Compilation, flashing, and CI/CD pipeline |
| [Source Code](source-code.md) | Detailed documentation of all source files |

## Quick Start

1. **Build the firmware**:
   ```bash
   make binaries
   make filesystem
   ```

2. **Flash to device**:
   ```bash
   make install
   ```

3. **Connect to WiFi**:
   - On first boot, connect to the "OTGW-MCU" WiFi network
   - Configure your WiFi credentials via the captive portal

4. **Access the web interface**:
   - Navigate to the device IP address in your browser
   - Default ports: HTTP (80), Telnet proxy (25238), Debug (45256)

## Project Structure

```
otgwmcu/
├── .github/workflows/    # CI/CD pipeline
├── data/                 # Web interface files
│   ├── pic16f88/        # PIC16F88 firmware binaries
│   ├── pic16f1847/      # PIC16F1847 firmware binaries
│   ├── *.html           # Web pages
│   ├── *.css            # Stylesheets
│   ├── *.js             # Client-side scripts
│   └── *.png            # Icons and images
├── libraries/
│   └── OTGWSerial/      # Custom serial library
├── docs/                 # This documentation
├── *.cpp, *.h           # Source code
├── otgwmcu.ino          # Main Arduino sketch
└── Makefile             # Build configuration
```

## Network Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 80 | HTTP/WebSocket | Web interface and real-time updates |
| 25238 | TCP | Serial-to-network proxy (telnet) |
| 45256 | TCP | Debug logging |

## Contributing

Contributions are welcome! Please ensure your changes:
- Follow the existing code style
- Include appropriate comments
- Test on actual hardware when possible
- Update documentation as needed

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Acknowledgments

- OpenTherm Gateway project by Schelte Bron
- ESP8266 Arduino core developers
- WiFiManager library authors
