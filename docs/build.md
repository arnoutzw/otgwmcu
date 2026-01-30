# Build Guide

## Overview

OTGWMCU is built using Arduino-CLI with the ESP8266 platform. This guide covers compilation, flashing, and the CI/CD pipeline.

## Prerequisites

### Software Requirements

| Tool | Version | Purpose |
|------|---------|---------|
| arduino-cli | Latest | Compilation |
| Python 3 | 3.6+ | ESP tool and scripts |
| esptool.py | 3.0+ | Flash programming |
| make | Any | Build automation |

### Hardware Requirements

- NodeMCU or Wemos D1 Mini (ESP8266)
- USB cable (micro-USB for most boards)
- Serial port access (usually /dev/ttyUSB0 on Linux)

## Quick Start

```bash
# Clone repository
git clone <repository-url>
cd otgwmcu

# Install tools (first time only)
make install-tools

# Build firmware
make binaries

# Build filesystem
make filesystem

# Flash everything
make install
```

## Makefile Targets

### Build Targets

| Target | Description |
|--------|-------------|
| `binaries` | Compile the Arduino sketch |
| `filesystem` | Create LittleFS filesystem image |
| `publish` | Create distribution binaries |
| `all` | Build both binaries and filesystem |

### Flash Targets

| Target | Description |
|--------|-------------|
| `upload` | Flash sketch only |
| `upload-fs` | Flash filesystem only |
| `install` | Flash both sketch and filesystem |

### Utility Targets

| Target | Description |
|--------|-------------|
| `clean` | Remove build artifacts |
| `monitor` | Open serial monitor |
| `debug` | Build with DEBUG flag |

## Configuration

### Board Settings

```makefile
# Board configuration
BOARD = esp8266:esp8266:d1_mini
FLASH_SIZE = 4M1M  # 4MB flash, 1MB filesystem

# Compiler flags
CFLAGS = -DNO_GLOBAL_HTTPUPDATE

# Serial port
PORT = /dev/ttyUSB0
BAUD = 460800
```

### Memory Layout

```
4MB Flash Configuration (4M1M):
┌───────────────┬────────────────┐
│ Section       │ Size           │
├───────────────┼────────────────┤
│ Sketch        │ ~3MB (max)     │
│ OTA space     │ Shared         │
│ Filesystem    │ 1MB            │
│ EEPROM        │ 4KB            │
│ RF cal        │ 4KB            │
│ WiFi config   │ 4KB            │
└───────────────┴────────────────┘
```

## Build Process

### Step 1: Configure Arduino-CLI

```bash
# Create configuration
arduino-cli config init --dest-file arduino-cli.yaml

# Add ESP8266 board URL
arduino-cli config add board_manager.additional_urls \
  https://arduino.esp8266.com/stable/package_esp8266com_index.json

# Install ESP8266 platform
arduino-cli core install esp8266:esp8266

# Install required libraries
arduino-cli lib install "WiFiManager@2.0.3-alpha"
```

### Step 2: Compile Sketch

```bash
# Standard build
arduino-cli compile \
  --fqbn esp8266:esp8266:d1_mini:eesz=4M1M \
  --build-property compiler.cpp.extra_flags="-DNO_GLOBAL_HTTPUPDATE" \
  --output-dir build \
  otgwmcu.ino

# Debug build
arduino-cli compile \
  --fqbn esp8266:esp8266:d1_mini:eesz=4M1M \
  --build-property compiler.cpp.extra_flags="-DNO_GLOBAL_HTTPUPDATE -DDEBUG" \
  --output-dir build \
  otgwmcu.ino
```

### Step 3: Build Filesystem

```bash
# Using mklittlefs (included with ESP8266 tools)
mklittlefs -c data -b 8192 -p 256 -s 1024000 otgwmcu.fs.bin
```

### Step 4: Flash to Device

```bash
# Flash sketch
esptool.py --port /dev/ttyUSB0 --baud 460800 \
  write_flash 0x0 build/otgwmcu.ino.bin

# Flash filesystem
esptool.py --port /dev/ttyUSB0 --baud 460800 \
  write_flash 0x300000 otgwmcu.fs.bin

# Or flash both
esptool.py --port /dev/ttyUSB0 --baud 460800 \
  write_flash 0x0 build/otgwmcu.ino.bin 0x300000 otgwmcu.fs.bin
```

## Directory Structure

```
otgwmcu/
├── otgwmcu.ino          # Main sketch
├── *.cpp, *.h           # Source files
├── Makefile             # Build automation
├── arduino-cli.yaml     # CLI configuration
├── data/                # Filesystem contents
│   ├── *.html          # Web pages
│   ├── *.css           # Stylesheets
│   ├── *.js            # JavaScript
│   ├── *.png           # Images
│   ├── pic16f88/       # PIC16F88 firmware
│   └── pic16f1847/     # PIC16F1847 firmware
├── libraries/
│   └── OTGWSerial/     # Custom library
└── build/              # Build output (generated)
    ├── otgwmcu.ino.bin
    └── otgwmcu.ino.elf
```

## Libraries

### Required Libraries

| Library | Version | Installation |
|---------|---------|--------------|
| WiFiManager | 2.0.3-alpha | `arduino-cli lib install "WiFiManager@2.0.3-alpha"` |

### Built-in Libraries (ESP8266 Core)

- ESP8266WiFi
- ESP8266WebServer
- ESP8266HTTPClient
- ESP8266HTTPUpdateServer
- LittleFS
- Wire
- Ticker
- Hash

### Custom Libraries

The `OTGWSerial` library is included in the `libraries/` directory and is automatically found by Arduino-CLI.

## Compiler Flags

| Flag | Purpose |
|------|---------|
| `-DNO_GLOBAL_HTTPUPDATE` | Disable global HTTPUpdate object |
| `-DDEBUG` | Enable debug logging |

## CI/CD Pipeline

### GitHub Actions Workflow

Located at `.github/workflows/build.yaml`:

```yaml
name: Build OTGWMCU

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout
      uses: actions/checkout@v2

    - name: Install build tools
      run: |
        sudo apt-get update
        sudo apt-get install -y build-essential python3

    - name: Install Arduino CLI
      run: |
        curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh
        sudo mv bin/arduino-cli /usr/local/bin/

    - name: Configure Arduino CLI
      run: |
        arduino-cli config init
        arduino-cli config add board_manager.additional_urls \
          https://arduino.esp8266.com/stable/package_esp8266com_index.json
        arduino-cli core install esp8266:esp8266
        arduino-cli lib install "WiFiManager@2.0.3-alpha"

    - name: Compile
      run: |
        arduino-cli compile \
          --fqbn esp8266:esp8266:d1_mini:eesz=4M1M \
          --build-property compiler.cpp.extra_flags="-DNO_GLOBAL_HTTPUPDATE" \
          --output-dir dist \
          otgwmcu.ino

    - name: Extract version
      run: |
        VERSION=$(grep VERSION version.h | cut -d'"' -f2)
        echo "VERSION=$VERSION" >> $GITHUB_ENV

    - name: Build filesystem
      run: |
        # Download mklittlefs
        wget https://github.com/earlephilhower/mklittlefs/releases/download/3.0.0/x86_64-linux-gnu-mklittlefs
        chmod +x x86_64-linux-gnu-mklittlefs
        ./x86_64-linux-gnu-mklittlefs -c data -b 8192 -p 256 -s 1024000 dist/otgwmcu.fs.bin

    - name: Upload artifacts
      uses: actions/upload-artifact@v2
      with:
        name: otgwmcu-${{ env.VERSION }}
        path: dist/
```

### Build Artifacts

The CI pipeline produces:

| File | Description |
|------|-------------|
| `otgwmcu.ino.bin` | Compiled sketch binary |
| `otgwmcu.fs.bin` | LittleFS filesystem image |
| `otgwmcu.ino.elf` | ELF file (for debugging) |

## Troubleshooting

### Common Build Errors

**Error: Board not found**
```bash
# Install the ESP8266 platform
arduino-cli core install esp8266:esp8266
```

**Error: Library not found**
```bash
# Install missing libraries
arduino-cli lib install "WiFiManager@2.0.3-alpha"
```

**Error: Port access denied**
```bash
# Add user to dialout group (Linux)
sudo usermod -a -G dialout $USER
# Log out and back in
```

**Error: esptool.py not found**
```bash
# Install esptool
pip install esptool
```

### Flash Errors

**Error: Failed to connect**
- Check USB cable connection
- Try holding FLASH button while uploading
- Check serial port permissions

**Error: Chip not responding**
- Ensure correct baud rate (460800)
- Try lower baud rate if connection is unstable
- Reset the board and try again

### Size Issues

**Sketch too large**
- Remove unused features
- Optimize string usage
- Use PROGMEM for constants

**Filesystem too large**
- Remove unused files from data/
- Compress images
- Minify HTML/CSS/JS

## Development Tips

### Serial Monitor

```bash
# Using arduino-cli
arduino-cli monitor -p /dev/ttyUSB0 -c baudrate=115200

# Using screen
screen /dev/ttyUSB0 115200

# Using minicom
minicom -D /dev/ttyUSB0 -b 115200
```

### Debug Build

```bash
# Build with debug output
make debug

# Or manually
arduino-cli compile \
  --fqbn esp8266:esp8266:d1_mini:eesz=4M1M \
  --build-property compiler.cpp.extra_flags="-DNO_GLOBAL_HTTPUPDATE -DDEBUG" \
  otgwmcu.ino
```

### Clean Build

```bash
# Remove all build artifacts
make clean

# Or manually
rm -rf build/
rm -f *.bin
```

## Version Management

Version is defined in `version.h`:

```cpp
#define VERSION "0.13"
```

To release a new version:

1. Update `version.h`
2. Update changelog (if maintained)
3. Commit and tag:
   ```bash
   git commit -am "Release version X.Y"
   git tag -a vX.Y -m "Version X.Y"
   git push && git push --tags
   ```

## Distribution

### Creating Release Package

```bash
# Build everything
make publish

# Package for distribution
mkdir release-$(VERSION)
cp dist/otgwmcu.ino.bin release-$(VERSION)/
cp dist/otgwmcu.fs.bin release-$(VERSION)/
zip -r otgwmcu-$(VERSION).zip release-$(VERSION)/
```

### OTA Server Setup

For OTA updates, host these files:
- `otgwmcu.ino.bin` - Sketch binary
- `otgwmcu.fs.bin` - Filesystem image
- `version.json` - Version information

Example `version.json`:
```json
{
    "version": "0.13",
    "sketch_url": "http://example.com/ota/otgwmcu.ino.bin",
    "fs_url": "http://example.com/ota/otgwmcu.fs.bin"
}
```
