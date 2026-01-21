# Devices Tab

The Devices tab shows all USB devices connected to your DroidNet Signal Booster.

## Device List

Each connected device shows:

- **Port**: USB port path (e.g., `/dev/ttyUSB0`)
- **Type**: Detected board type (Arduino, ESP32, etc.)
- **Status**: Connection state
- **Actions**: Available operations

## Detecting Devices

1. Connect your Arduino or ESP32 via USB
2. Wait a few seconds for detection
3. Click **Refresh Devices** if it doesn't appear
4. The device should show in the list

## Device Types

DroidNet automatically detects:

| Board | USB Identifier |
|-------|---------------|
| Arduino Uno | CH340, ATmega |
| Arduino Mega | ATmega2560 |
| Arduino Nano | CH340, FT232 |
| ESP32 | CP210x, CH340 |
| ESP8266 | CH340, CP210x |

## Device Actions

### Open Serial Monitor

Click **Connect** to open the [[Serial Tab]] for this device.

### Flash Firmware

Click **Flash** to upload new firmware. See [[Firmware Flashing]].

### Detect Board Type

Click **Detect** to identify the board if auto-detection failed.

## Multiple Devices

You can connect multiple devices simultaneously:

- Each device gets its own serial port
- Switch between devices in the Serial tab
- Flash one device while monitoring another

## Device Not Showing?

1. Try a different USB cable (data cables, not charge-only)
2. Try a different USB port
3. Use a powered USB hub for power-hungry devices
4. Check if the device works on your computer first

See [[Troubleshooting]] for more help.
