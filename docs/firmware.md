# Firmware Documentation

## Overview

OTGWMCU manages firmware for two microcontrollers:
1. **ESP8266**: The main WiFi-enabled controller running this project
2. **PIC16F88/PIC16F1847**: The OpenTherm Gateway microcontroller

## ESP8266 Firmware

### Version

Current version: **0.13** (defined in `version.h`)

### Memory Layout

```
Flash Memory (4MB)
┌──────────────────────────┐ 0x000000
│                          │
│      Bootloader          │
│                          │
├──────────────────────────┤ 0x001000
│                          │
│      Application         │
│      (Sketch)            │
│      ~1MB max            │
│                          │
├──────────────────────────┤ 0x300000
│                          │
│      LittleFS            │
│      Filesystem          │
│      1MB                 │
│                          │
├──────────────────────────┤ 0x3FB000
│    EEPROM Emulation      │
├──────────────────────────┤ 0x3FC000
│    RF Calibration        │
├──────────────────────────┤ 0x3FE000
│    WiFi Config           │
└──────────────────────────┘ 0x400000
```

### OTA Updates

**Over-The-Air Update Process**:

1. **Trigger**: Long press OTA button (D6) for 2+ seconds
2. **URL**: Configured in `/otaurl.txt` or default `OTA_URL`
3. **Process**:
   ```
   ┌──────────────┐
   │ Check OTA    │
   │ server       │
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐     No
   │ New version  │─────────► Done
   │ available?   │
   └──────┬───────┘
          │ Yes
          ▼
   ┌──────────────┐
   │ Download     │
   │ firmware     │
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ Download     │
   │ filesystem   │
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ Flash and    │
   │ reboot       │
   └──────────────┘
   ```

**OTA Configuration**:
```cpp
#define OTA_URL "http://otgw.tclcode.com/ota"

// Files fetched:
// - otgwmcu.ino.bin (sketch)
// - otgwmcu.fs.bin (filesystem)
// - version.json (version info)
```

### Web-Based Update

Via `/upgrade.html`:
1. Select firmware binary file
2. Upload via browser
3. Device flashes and reboots

## PIC Firmware

### Supported Microcontrollers

| MCU | Program Memory | Data Memory | Features |
|-----|---------------|-------------|----------|
| PIC16F88 | 4K words | 256 bytes | Original OTGW |
| PIC16F1847 | 8K words | 256 bytes | Enhanced OTGW |

### Firmware Types

Located in `/data/pic16f88/` and `/data/pic16f1847/`:

| File | Purpose | Description |
|------|---------|-------------|
| `gateway.hex` | Main firmware | Full OpenTherm Gateway functionality |
| `diagnose.hex` | Diagnostics | Hardware testing and diagnostics |
| `interface.hex` | Interface mode | Simple serial interface |

### Version Files

Each firmware has a corresponding `.ver` file containing the version string:
```
gateway.ver: "6.6"
diagnose.ver: "1.0"
interface.ver: "1.0"
```

### Firmware Upgrade (Serial Bootloader)

**Process** (via OTGWSerial library):

```
┌─────────────────────────────────────────────────────────────────┐
│                    PIC Firmware Upgrade                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. RESET       - Reset PIC and enter bootloader                │
│       │                                                          │
│       ▼                                                          │
│  2. VERSION     - Check PIC type and bootloader version         │
│       │                                                          │
│       ▼                                                          │
│  3. DUMP        - Save EEPROM settings (preserve user config)   │
│       │                                                          │
│       ▼                                                          │
│  4. PREP        - Erase flash memory                            │
│       │                                                          │
│       ▼                                                          │
│  5. CODE        - Program flash memory (code regions)           │
│       │                                                          │
│       ▼                                                          │
│  6. DATA        - Program EEPROM (configuration)                │
│       │                                                          │
│       ▼                                                          │
│  7. RESTORE     - Restore saved EEPROM settings                 │
│       │                                                          │
│       ▼                                                          │
│  8. DONE        - Exit bootloader, start new firmware           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Bootloader Protocol**:

```cpp
// Enter bootloader mode
Serial.write(0x00);  // Autobaud
delay(10);
Serial.write("MCHP");  // Magic key

// Read device ID
cmd[0] = 0x05;  // Read program memory
cmd[1] = 0x06;  // Address high
cmd[2] = 0x00;  // Address low
Serial.write(cmd, 3);

// Program memory
cmd[0] = 0x02;  // Write program memory
cmd[1] = addrH;
cmd[2] = addrL;
cmd[3..N] = data;
Serial.write(cmd, len);
```

## ICSP Programming

### Overview

In-Circuit Serial Programming (ICSP) allows programming blank PIC16F1847 chips directly, without requiring a pre-installed bootloader.

### Hardware Connections

```
NodeMCU/ESP8266              PIC16F1847
┌───────────────┐           ┌───────────────┐
│               │           │               │
│  D7 (GPIO13)  ├───────────┤ ICSPDAT (RB7) │
│               │           │               │
│  D6 (GPIO12)  ├───────────┤ ICSPCLK (RB6) │
│               │           │               │
│  D5 (GPIO14)  ├───────────┤ MCLR          │
│               │           │               │
│      GND      ├───────────┤ VSS           │
│               │           │               │
│      3.3V     ├───────────┤ VDD           │
│               │           │               │
└───────────────┘           └───────────────┘
```

### Programming Sequence

```
┌──────────────────────────────────────────────────────────────┐
│                    ICSP Programming Flow                      │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  1. Enter LVP Mode                                           │
│     - Hold MCLR low                                          │
│     - Send 32-bit key: 0x4D434850 ("MCHP")                  │
│       │                                                       │
│       ▼                                                       │
│  2. Bulk Erase                                               │
│     - Command 0x09                                           │
│     - Wait 5ms                                               │
│       │                                                       │
│       ▼                                                       │
│  3. Program Memory                                           │
│     - Load data with command 0x02                            │
│     - Increment address with 0x06                            │
│     - Begin programming with 0x08                            │
│     - Wait 2.5ms per word                                    │
│       │                                                       │
│       ▼                                                       │
│  4. Program Configuration                                    │
│     - Load config command 0x00                               │
│     - Program config words                                   │
│       │                                                       │
│       ▼                                                       │
│  5. Verify                                                   │
│     - Read back all memory                                   │
│     - Compare with source                                    │
│       │                                                       │
│       ▼                                                       │
│  6. Exit LVP Mode                                            │
│     - Release MCLR                                           │
│     - PIC starts execution                                   │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### ICSP Commands

| Command | Code | Description |
|---------|------|-------------|
| Load Configuration | 0x00 | Sets address to 0x8000, loads config |
| Load Program Memory | 0x02 | Loads data into program buffer |
| Load Data Memory | 0x03 | Loads data into EEPROM buffer |
| Read Program Memory | 0x04 | Reads current program location |
| Read Data Memory | 0x05 | Reads current EEPROM location |
| Increment Address | 0x06 | Moves to next address |
| Reset Address | 0x16 | Resets address to 0 |
| Begin Programming | 0x08 | Programs loaded data |
| Bulk Erase Program | 0x09 | Erases program memory |
| Bulk Erase Data | 0x0B | Erases EEPROM |

### Timing Requirements

```cpp
// Clock timing
#define TCLK_US     5       // Clock period (5µs = 200kHz)
#define TSET_US     1       // Data setup time
#define THLD_US     1       // Data hold time

// Programming timing
#define TPROG_MS    2.5     // Internal programming time
#define TERASE_MS   5.0     // Bulk erase time
#define TDLY_US     1       // General delay

// Entry timing
#define TENTH_US    250     // Entry hold time
#define TPINT_US    100     // Post-entry delay
```

### Implementation (icsp.cpp)

```cpp
// Send command
void icspCommand(byte cmd) {
    for (int i = 0; i < 6; i++) {
        digitalWrite(ICSPCLK, HIGH);
        digitalWrite(ICSPDAT, (cmd >> i) & 1);
        delayMicroseconds(TCLK_US);
        digitalWrite(ICSPCLK, LOW);
        delayMicroseconds(TCLK_US);
    }
}

// Read 14-bit data
unsigned int icspRead() {
    unsigned int data = 0;
    pinMode(ICSPDAT, INPUT);

    // Start bit
    digitalWrite(ICSPCLK, HIGH);
    delayMicroseconds(TCLK_US);
    digitalWrite(ICSPCLK, LOW);
    delayMicroseconds(TCLK_US);

    // 14 data bits
    for (int i = 0; i < 14; i++) {
        digitalWrite(ICSPCLK, HIGH);
        delayMicroseconds(TCLK_US);
        if (digitalRead(ICSPDAT)) data |= (1 << i);
        digitalWrite(ICSPCLK, LOW);
        delayMicroseconds(TCLK_US);
    }

    // Stop bit
    digitalWrite(ICSPCLK, HIGH);
    delayMicroseconds(TCLK_US);
    digitalWrite(ICSPCLK, LOW);

    pinMode(ICSPDAT, OUTPUT);
    return data;
}
```

## Intel HEX Format

### Overview

Firmware files use Intel HEX format (`.hex` files).

### Record Format

```
:LLAAAATT[DD...]CC

: = Start code
LL = Byte count
AAAA = Address (16-bit)
TT = Record type
DD = Data bytes
CC = Checksum
```

### Record Types

| Type | Name | Description |
|------|------|-------------|
| 00 | Data | Contains data and address |
| 01 | EOF | End of file |
| 02 | Extended Segment | Sets segment base |
| 04 | Extended Linear | Sets high address bits |

### Example

```
:020000040000FA        ; Extended address = 0x0000
:10000000840119288A00040088018039880100280B
:10001000080003280A006D308D008C0107309F00FC
:1000200064000510A0018316051064000511A1018D
:00000001FF             ; End of file
```

### Parsing (OTGWSerial)

```cpp
bool parseHexLine(const char* line, HexRecord* rec) {
    if (line[0] != ':') return false;

    rec->byteCount = hexByte(line + 1);
    rec->address = hexWord(line + 3);
    rec->type = hexByte(line + 7);

    // Parse data bytes
    for (int i = 0; i < rec->byteCount; i++) {
        rec->data[i] = hexByte(line + 9 + i*2);
    }

    // Verify checksum
    rec->checksum = hexByte(line + 9 + rec->byteCount*2);
    return verifyChecksum(rec);
}
```

## Error Codes

### OTGWError Enumeration

```cpp
enum OTGWError {
    OTGW_ERROR_NONE = 0,      // Success
    OTGW_ERROR_MEMORY,        // Not enough memory
    OTGW_ERROR_OPEN,          // Could not open file
    OTGW_ERROR_FORMAT,        // Invalid hex format
    OTGW_ERROR_SIZE,          // Wrong data size
    OTGW_ERROR_CHECKSUM,      // Bad checksum
    OTGW_ERROR_INPROG,        // Upgrade in progress
    OTGW_ERROR_MAGIC,         // Hex file magic mismatch
    OTGW_ERROR_RESET,         // PIC reset failed
    OTGW_ERROR_RETRIES,       // Too many retries
    OTGW_ERROR_MISMATCHES,    // Too many verification errors
    OTGW_ERROR_PICTYPE        // Wrong PIC detected
};
```

### ICSP Result Enumeration

```cpp
enum ICSPResult {
    ICSP_OK = 0,
    ICSP_BUSY,
    ICSP_FILE_ERROR,
    ICSP_VERIFY_ERROR,
    ICSP_DONE
};
```

## LED Indicators

During firmware operations:

| Pattern | Meaning |
|---------|---------|
| Slow blink (500ms) | Normal operation |
| Fast blink (100ms) | Firmware upgrade in progress |
| Solid ON | Programming complete |
| Triple blink | Error occurred |

## Best Practices

### Before Upgrading

1. **Backup**: Current settings are automatically saved
2. **Power**: Ensure stable power supply
3. **Connection**: Verify WiFi connectivity for OTA
4. **Version**: Check current vs. available version

### Recovery

If upgrade fails:
1. **Serial bootloader**: Still accessible for re-programming
2. **ICSP**: Can reprogram completely blank PIC
3. **Web upload**: Upload firmware via browser
4. **Factory reset**: Hold button during boot

### Compatibility

- PIC16F88 firmware won't work on PIC16F1847 (and vice versa)
- Check `magicpic88` vs `magicpic1847` values in hex files
- Version files must match firmware files
