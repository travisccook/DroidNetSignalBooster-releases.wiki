# USB Devices Tab

The USB Devices tab lists everything plugged into your Signal Booster's USB ports, lets you give each device a name that sticks, and runs the VirtualHere server that shares those devices with other computers on your network.

## What it does

The tab has three cards:

- **Connected Devices:** each device, with its details and a pencil button to rename it.
- **USB Hubs:** appears only when a hub is plugged in.
- **VirtualHere USB Server:** status of the sharing server, with a Start or Stop button.

<!-- screenshot:usb-devices - USB Devices tab showing two identical boards with port suffixes in their names, the status pills and the VirtualHere card -->

![USB Devices tab showing connected devices, including two identical boards with port-based suffixes](images/usb-devices.png)

The names you set here are used on the Serial and Firmware tabs. They also show on the Dashboard's USB card and on the Droid tab's flash card.

## Connected Devices

The card header has a count ("3 devices") and a **Refresh** button, which rescans the USB ports and reloads the VirtualHere card. The list also refreshes by itself about once a minute.

Each device is a card with:

| Part                     | What it shows                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**                 | The name you gave it, or the one DroidNet works out from the vendor and product (for example "QinHeng Electronics CH340 serial converter"). Vendor and product are split at the vendor's real name wherever the Booster knows it, so a two-word vendor is not cut in half. A pencil button renames it.                                                                                                                 |
| **Status**               | **available** normally, or **In use remotely** (see below)                                                                                                                                                                                                                                                                                                                                                             |
| **Port**                 | The device's USB bus path, for example `/dev/bus/usb/001/002`                                                                                                                                                                                                                                                                                                                                                          |
| **Vendor**               | The USB vendor name, for example "Silicon Labs"                                                                                                                                                                                                                                                                                                                                                                        |
| **Product**              | The USB product name, for example "CP210x USB to UART Bridge"                                                                                                                                                                                                                                                                                                                                                          |
| **Serial**               | The device's own serial number, if its hardware has one. Without one, the card shows a **USB Port** line with the physical port, marked "(Physical port)". If the device has neither, it says "No serial number or USB port info (name may not survive unplugging)". A device the Booster can list but cannot identify has no rename button and says "No serial number or USB port info (this device can't be named)". |
| **Name will persist...** | How your name is remembered. See Naming a device below.                                                                                                                                                                                                                                                                                                                                                                |

### In use remotely

When a computer running the VirtualHere client has taken a device over the network, its status reads **In use remotely**. Hover over it for the explanation. The device cannot be flashed or monitored on the Booster until the other computer lets go of it. Firmware lists also mark it "(in use remotely)".

### Telling identical boards apart

Every automatic name ends with the device's position on the Pi, so identical boards, for example two Arduino Nanos, always show up as different entries in every list:

- **`(port 1-1.3)`** and **`(port 1-1.4)`** for two boards on different physical USB ports. The suffix is the port's position on the Pi.
- **`(SN A1B2C3)`** for a board that has a serial number but whose port position cannot be read.

The Firmware and Serial tabs therefore always act on the board you chose. Because the suffix describes the physical socket, it changes if you move a board to another port. Plug it back into the original socket and the name returns.

The HCR vocalizer is left out of this list on a Booster that has an HCR set up, because the HCR tab looks after it. See [[HCR-Tab]].

## Naming a device

1. Press the pencil next to the device's name. The name turns into a text box.
2. Type the new name (up to 64 characters).
3. Press **Enter**, or click away, to save. **Esc** cancels. Clearing the box and saving puts the automatic name back.

The new name appears at once on the USB Devices, Serial and Firmware tabs. (The Dashboard's USB Devices card has its own pencil, which opens a small prompt instead of a text box and saves the same name.)

### How the name is remembered

A line under the device says how DroidNet will recognise it again:

| Line                                               | Meaning                                                                                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **✓ Name will persist for this physical USB port** | The name belongs to the USB socket. If you move the device to another port, name it again. Any device whose port position can be read is remembered this way, which is almost every device. |
| **✓ Name will persist by serial number**           | The name follows the device's own serial number. DroidNet uses this when a port position is not available.                                                            |
| _(no line)_                                        | Neither could be read, so the name may not survive a restart or a re-plug.                                                                                            |

## How devices are recognised

DroidNet sorts each device by its USB vendor when it first sees it:

| Vendor                                                                                           | Treated as                                                |
| ------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| Arduino LLC, CH340/CH341 (1a86), FTDI (0403), Silicon Labs CP210x (10c4), Prolific PL2303 (067b) | **arduino**: a board the Firmware and Serial tabs can use |
| Raspberry Pi RP2040/RP2350 (2e8a), for example the CHiRP                                         | **serial**: the Serial tab can use it                     |
| Anything with "arduino" in its product name                                                      | **arduino**                                               |
| Product name containing "serial", "uart" or "usb-to-serial"                                      | **serial**                                                |
| Anything else                                                                                    | **unknown**                                               |

The **Firmware** tab lists the arduino devices. The **Serial** tab lists the arduino and serial devices that have a serial port. Telling an ESP32-S3 from an ESP32-PICO happens later, in the Firmware tab, when you detect the board.

## USB Hubs

If you plug in a USB hub, a **USB Hubs** card appears listing each hub by name and port. Hubs cannot be flashed or monitored; the card is there so you can see them. Any device whose name contains "hub" is listed here rather than under Connected Devices.

## VirtualHere USB Server

VirtualHere shares the Booster's USB devices over your network, so a computer running the VirtualHere client can use them as if they were plugged into it. It is useful for flashing a board from the Arduino IDE on your main computer without moving the cable.

<!-- screenshot:usb-virtualhere - VirtualHere USB Server card showing Running status, Build Type, Version, Port 7575, Connected Clients, Shared Devices and the Stop VirtualHere button -->

![VirtualHere USB Server card showing status Running with a Stop VirtualHere button](images/usb-virtualhere.png)

The card shows:

| Field                 | Description                                                      |
| --------------------- | ---------------------------------------------------------------- |
| **Status**            | Running or Stopped                                               |
| **Build Type**        | Which VirtualHere program build is installed, chosen for your Pi |
| **Version**           | The server version, once it is running                           |
| **Port**              | 7575, shown while it is running |
| **Connected Clients** | How many computers are connected; shown while it is running and not zero |
| **Shared Devices**    | How many USB devices it is sharing; shown while it is running and not zero |

Press **Start VirtualHere** to start the server, or **Stop VirtualHere** to stop it. Stopping disconnects any computer using shared devices. The card updates a couple of seconds after you press the button.

If the page cannot get the VirtualHere status from the Booster, the card says **Couldn't read VirtualHere status** with a **Retry** button.

VirtualHere will not start while the HCR is in File Access maintenance: it stays off until the HCR is back in HCR mode. See [[HCR-Tab]].

### Using shared devices from your computer

1. Install the [VirtualHere USB client](https://www.virtualhere.com/usb_client_software) on your computer.
2. Connect the client to your Signal Booster's address.
3. The devices appear as if plugged in locally. Use them with the Arduino IDE, esptool or any other tool.

The VirtualHere client is third-party software, not part of DroidNet. It is available for Windows, macOS and Linux.

## Working with devices

- **Serial monitor:** pick the device in the [[Serial-Tab]] list. It uses the names you set here.
- **Flash firmware:** pick it in the [[Firmware-Tab]] Target Device list. A board that is a WCB is flashed from the [[WCB-Wizard]] instead.
- **Several at once:** each device gets its own serial port, so you can flash one while monitoring another.

## Device not showing?

1. Try a different USB cable. Use a data cable, not a charge-only one.
2. Try a different USB port on the Booster.
3. Use a powered USB hub for power-hungry devices.
4. Press **Refresh**.
5. Check the device works when plugged straight into your computer.

See [[Troubleshooting]] for more.

## Related pages

- [[Serial-Tab]]: talk to a device over serial
- [[Firmware-Tab]]: flash firmware to a device
- [[Dashboard-Tab]]: a quick view of connected devices
- [[Droid-Tab]]: flash matching boards on several Boosters at once
- [[Troubleshooting]]: help when a device is not detected
