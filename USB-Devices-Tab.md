# USB Devices Tab

The USB Devices tab shows all USB devices connected to your DroidNet Signal Booster,
lets you assign custom names to them, and provides controls for the VirtualHere USB
network-sharing server.

<!-- screenshot:usb-devices - USB Devices tab showing two identical CH340 boards with disambiguation suffixes, plus VirtualHere status card -->
![USB Devices tab showing connected devices including two identical boards with port-based disambiguation suffixes](images/usb-devices.png)

## Device List

Each connected device shows:

| Field | Description |
|-------|-------------|
| **Name** | Custom name or auto-detected name (click ✏️ to rename) |
| **Vendor** | USB vendor name (e.g., "Silicon Labs") |
| **Product** | USB product name (e.g., "CP210x USB to UART Bridge") |
| **Port** | USB bus path (e.g., `/dev/bus/usb/001/002`) |
| **Serial** | Device serial number, if the hardware has one |
| **USB Port** | Physical USB port location (e.g., `1-1.2`), shown when no serial number is available |

## Identical-Board Disambiguation

When you plug in two or more boards of the same model — for example, two WCBs or two
Arduino Nanos — DroidNet automatically appends a suffix to each so they appear with
distinct names in every dropdown:

- **`CH340 (port 1-1.3)`** and **`CH340 (port 1-1.4)`** — two CH340 boards on different
  physical ports
- **`Arduino Uno (SN A1B2C3)`** — a board that has a burned-in serial number

This means the Firmware and Serial tabs always target the correct board, even when the
boards are otherwise indistinguishable.

> **Note:** Because disambiguation by port is based on the physical USB socket, the suffix
> changes if you move the board to a different port. Plug the same board back into the same
> socket and the name reappears automatically.

## Device Naming

You can assign custom names to make devices easier to identify across tabs.

### How to Rename a Device

1. Click the pencil icon (✏️) next to the device name.
2. Type a descriptive name in the dialog box.
3. Click **OK** to save.

The updated name immediately appears in the Serial and Firmware tab dropdowns.

### Persistence Indicator

After renaming, a note beneath the device tells you how the name is stored:

| Indicator | Meaning |
|-----------|---------|
| ✓ Name will persist by serial number | The device has a unique hardware serial number. The name follows the device regardless of which USB port you use. |
| ✓ Name will persist for this physical USB port | No serial number is available; the name is tied to the physical USB socket. Moving the device to a different port means re-naming it. |
| *(no indicator)* | Neither a serial number nor a port path was captured; the name may not survive a device reboot or USB re-enumeration. |

Most boards, including CH340 and CP210x adapters, use port-based identity. Boards with
genuine manufacturer serial numbers (some FTDI devices, some Arduino Leonardos/Micros) use
serial-number identity.

## Detecting Devices

1. Connect your Arduino, ESP32, or other USB device.
2. Wait a few seconds for detection.
3. Click **Refresh** if the device does not appear immediately.

## How Auto-Detection Works

DroidNet classifies devices by USB vendor ID when the device is first seen:

| Vendor / VID | Detected as |
|--------------|-------------|
| Arduino LLC (2341) | `arduino` — specific model name resolved where known |
| CH340 / CH341 (1a86) | `arduino` |
| FTDI (0403) | `arduino` |
| Silicon Labs CP210x (10c4) | `arduino` |
| Prolific PL2303 (067b) | `arduino` |
| Product name contains "serial", "uart", or "usb-to-serial" | `serial` |
| Anything else | `unknown` |

The type label (`arduino` / `serial` / `unknown`) determines which tabs can use the device.
Richer board identification (distinguishing an ESP32-S3 from an ESP32-PICO, for example)
happens in the Firmware tab during board detection — not in this list.

> **Note:** The table above reflects what the USB Devices tab classifies at connection time.
> It does **not** mean every board in that vendor family is supported for every operation;
> for example, ESP32-S2/S3/C3 boards that enumerate via native USB may appear here under a
> different VID.

## USB Hubs

If you connect a USB hub, it appears in a separate **USB Hubs** section showing:

- Hub name
- Port path

Hubs themselves are not flashable or monitorable; they just provide context for the port
paths shown on device rows.

## VirtualHere USB Server

VirtualHere is a USB network-sharing server built into DroidNet. When running, it makes the
Signal Booster's USB devices available to any computer on the same network as if those
devices were plugged in locally — useful for flashing firmware from Arduino IDE on your main
computer without moving the USB cable.

<!-- screenshot:usb-virtualhere - VirtualHere USB Server card showing Running status, Build Type, Version, Port 7575, Connected Clients, and Stop VirtualHere button -->
![VirtualHere USB Server card showing status Running with Stop VirtualHere button](images/usb-virtualhere.png)

### VirtualHere Status Card

The card shows:

| Field | Description |
|-------|-------------|
| **Status** | Running or Stopped |
| **Build Type** | ARM variant selected for your Pi model |
| **Version** | Server version number (populated when running) |
| **Port** | Listening port — always 7575 |
| **Connected Clients** | Number of VirtualHere clients currently connected |
| **Shared Devices** | Number of USB devices being shared |

### Starting and Stopping VirtualHere

- Click **Start VirtualHere** to start the server. DroidNet detects the correct ARM binary
  for your Pi model automatically.
- Click **Stop VirtualHere** to stop the server. This disconnects any clients using shared
  devices.

### Using Shared Devices from Another Computer

1. Install the [VirtualHere USB client](https://www.virtualhere.com/usb_client_software)
   on your computer.
2. Connect the client to your Signal Booster's IP address.
3. The USB devices appear as if locally connected — use them with Arduino IDE, esptool, or
   any other tool.

> **Note:** VirtualHere client software is a third-party application and is not part of
> DroidNet Signal Booster. It is available for Windows, macOS, and Linux.

## Working with Devices

### Serial Monitor

To communicate with a USB device, go to [[Serial-Tab]] and select it from the device
dropdown. The dropdown uses the same custom names you set here.

### Flash Firmware

To upload firmware, go to [[Firmware-Tab]] and select the device from the Target Device
dropdown. For WCB boards, use the WCB Wizard tab instead of the generic Firmware tab.

### Multiple Devices

You can connect multiple devices simultaneously:

- Each device gets its own serial port.
- Identical boards are disambiguated by port suffix (see above) so you always target the
  right one.
- You can flash one device while monitoring another in a separate browser tab.

## Device Not Showing?

1. Try a different USB cable — use a data cable, not a charge-only cable.
2. Try a different USB port on the Signal Booster.
3. Use a powered USB hub for power-hungry devices.
4. Click **Refresh** to rescan.
5. Verify the device works when plugged directly into your computer.

See [[Troubleshooting]] for further guidance.

## Related Pages

- [[Serial-Tab]] — Communicate with USB devices over serial
- [[Firmware-Tab]] — Flash firmware to connected devices
- [[Dashboard-Tab]] — Quick overview of connected USB devices
- [[Troubleshooting]] — Help when devices are not detected
