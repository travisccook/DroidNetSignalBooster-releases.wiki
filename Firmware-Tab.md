# Firmware Tab

The Firmware tab allows you to upload and flash firmware to Arduino and ESP32 microcontroller boards.

> **Flashing a WCB?** Use the [[WCB-Wizard]] tab instead. The WCB Wizard handles hardware-version selection and the offline firmware store automatically. The Firmware tab is for Arduinos and generic ESP32 boards.

<!-- screenshot:firmware-overview - Firmware tab showing device dropdown, file selector, board type, and flash button -->
![Firmware flashing interface with device selection and board type options](images/firmware-overview.png)

## Overview

Use this tab to:

- Flash `.hex` files to Arduino boards (Uno, Nano, Mega, Leonardo, Micro)
- Flash `.bin` files to ESP32 boards (ESP32, ESP32-S2, ESP32-S3, ESP32-C3)
- Auto-detect board types
- Analyze ESP32 binary files before flashing

## Flash Configuration

### Target Device

Select the USB device to flash from the dropdown. The list shows all connected devices with their port paths and detected board types. When multiple identical boards are connected at the same time, each entry includes a port-based suffix (for example, `CH340 (port 1-1.3)`) to tell them apart — see [[USB-Devices-Tab]] for details.

### Firmware File

Click **Choose File** to select your firmware:

- **Arduino**: `.hex` files (compiled sketches)
- **ESP32**: `.bin` files (compiled binaries)

### Board Type

Choose how to identify the board:

| Option | Description |
|--------|-------------|
| **Auto-detect** | Automatically identify the board (recommended) |
| **Arduino Uno** | ATmega328P boards |
| **Arduino Nano** | ATmega328P (CH340 or FT232) |
| **Arduino Mega** | ATmega2560 boards |
| **Arduino Leonardo** | ATmega32U4 boards |
| **Arduino Micro** | ATmega32U4 boards |
| **ESP32** | Standard ESP32 |
| **ESP32-S2** | ESP32-S2 variant |
| **ESP32-S3** | ESP32-S3 variant |
| **ESP32-C3** | ESP32-C3 RISC-V variant |

## Flashing Firmware

1. Connect your board via USB
2. Select the device from the dropdown
3. Choose your firmware file
4. Select board type (or use Auto-detect)
5. Click **Flash Firmware**
6. Wait for the process to complete

The progress bar shows flashing status, and detailed output appears in the console below.

## Detect Board Only

Click **Detect Board Only** to identify a connected board without flashing. Useful for:

- Verifying board detection before flashing
- Checking communication with the board
- Troubleshooting connection issues

## ESP32 Binary Analysis

When you select an ESP32 `.bin` file, the system analyzes it and displays:

- **Binary Type** - Application, bootloader, or partition table
- **Flash Address** - Where the binary should be written
- **Partition Info** - Partition table details (if detected)

### Warning Alerts

If the analysis detects potential issues, a warning is shown. You must check the confirmation checkbox before flashing:

- Unusual flash addresses
- Missing partition information
- Binary type mismatches
- Merged binaries (single file containing bootloader + app) may show different warnings than separate binaries

## ESP32 Advanced Options

For complex ESP32 projects requiring multiple binary files:

### Bootloader

Upload a custom bootloader binary if your project requires one different from the default.

### Partition Table

Upload a custom partition table (`.bin`) for non-standard partition layouts.

### OTA Data

Upload OTA data binary for over-the-air update configurations.

## Flash Console Output

The console shows detailed output during flashing:

- Device detection results
- Flash progress percentage
- Verification status
- Error messages if something fails

Use **Copy** to copy the log for troubleshooting, and **Clear** to reset the console.

## Troubleshooting

### Board Not Detected

- Try a different USB cable (some cables are charge-only)
- Try a different USB port
- Use a powered USB hub for power-hungry boards
- Ensure the board is powered on

### Flash Fails

- The serial connection auto-disconnects when flashing starts
- Check that the correct board type is selected
- For ESP32, ensure the board is in bootloader mode (hold BOOT button while pressing RESET)
- Check the console output for specific error messages

### Wrong Firmware Uploaded

- Arduino boards can be re-flashed immediately
- ESP32 boards may need bootloader mode to recover
- If board becomes unresponsive, try holding BOOT while connecting USB

### Garbled Output After Flash

- Baud rate mismatch - check your firmware's Serial.begin() rate
- Use [[Serial-Tab]] to test different baud rates

## Related Pages

- [[WCB-Wizard]] - Guided WCB board configuration and flashing
- [[USB-Devices-Tab]] - View connected devices
- [[Serial-Tab]] - Test communication after flashing
- [[Troubleshooting]] - General troubleshooting
