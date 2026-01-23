# USB Devices Tab

The USB Devices tab shows all USB devices connected to your DroidNet Signal Booster and provides VirtualHere sharing controls.

<!-- screenshot:usb-devices - USB Devices tab showing connected devices with vendor, product, and port info -->
![USB Devices tab showing connected Arduino and ESP32 devices with availability status](images/usb-devices.png)

## Device List

Each connected device shows:

| Field | Description |
|-------|-------------|
| **Name** | Custom name or auto-detected name (click ✏️ to rename) |
| **Vendor** | USB vendor name (e.g., "Silicon Labs") |
| **Product** | USB product name (e.g., "CP2102") |
| **Port** | USB bus path (e.g., `/dev/bus/usb/001/002`) |
| **Serial** or **USB Port** | Device serial number if available, otherwise physical USB port location |

## Device Naming

You can assign custom names to devices for easier identification:

1. Click the edit icon (✏️) next to the device name
2. Enter a descriptive name in the dialog
3. Names are saved based on:
   - **Serial number** (most reliable - persists across ports)
   - **USB port path** (if no serial number)

A persistence indicator shows how reliably the name will be remembered.

## Detecting Devices

1. Connect your Arduino or ESP32 via USB
2. Wait a few seconds for detection
3. Click **Refresh** if it doesn't appear
4. The device should show in the list

## Supported Board Types

DroidNet automatically detects:

| Board | USB Identifier |
|-------|---------------|
| Arduino Uno | CH340, ATmega |
| Arduino Nano | CH340, FT232 |
| Arduino Mega | ATmega2560 |
| Arduino Leonardo | ATmega32U4 |
| Arduino Micro | ATmega32U4 |
| ESP32 | CP210x, CH340 |
| ESP32-S2 | Native USB |
| ESP32-S3 | Native USB |
| ESP32-C3 | Native USB |
| Arduino Pro | ATmega328P (3.3V/5V) |
| ESP32-PICO | Integrated module |
| WCB | Wireless Communication Board |

## USB Hubs

If you connect a USB hub, it appears in a separate "USB Hubs" section showing:

- Hub name
- Port path

## VirtualHere USB Sharing

VirtualHere allows you to share USB devices over the network so they appear as if locally connected to a remote computer.

### Enabling VirtualHere

Toggle VirtualHere sharing on/off using the switch in the VirtualHere card.

### Sharing Devices

When VirtualHere is enabled:

- Devices can be used by VirtualHere clients on your network
- A "VH Shared" badge appears on shared devices
- Locked devices show "locked" status and cannot be used locally

### Using Shared Devices

1. Install VirtualHere client on your computer
2. Connect to the DroidNet device
3. Use the USB device as if it were plugged into your computer
4. Great for Arduino IDE programming from your main computer

## Working with Devices

### Serial Monitor

To communicate with a device, go to [[Serial-Tab]] and select the device from the dropdown.

### Flash Firmware

To upload firmware, go to [[Firmware-Tab]] and select the device from the dropdown.

### Multiple Devices

You can connect multiple devices simultaneously:

- Each device gets its own serial port
- Switch between devices in Serial/Firmware tabs
- Flash one device while monitoring another (in separate tabs)

## Device Not Showing?

1. Try a different USB cable (data cables, not charge-only)
2. Try a different USB port
3. Use a powered USB hub for power-hungry devices
4. Check if the device works on your computer first
5. Click **Refresh** to rescan

See [[Troubleshooting]] for more help.

## Related Pages

- [[Serial-Tab]] - Serial communication
- [[Firmware-Tab]] - Flash firmware
- [[Dashboard-Tab]] - Quick device overview
