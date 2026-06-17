# Droid Tab

The Droid tab gives you a single view of every DroidNet Signal Booster in your droid — whether you are checking health, pushing software updates, or flashing firmware to USB devices across multiple Pis at once.

<!-- screenshot:droid-overview - Droid tab table showing multiple Signal Boosters with online/offline rows, This badge, CPU bars, version checkmarks, and Update All button -->
![Droid tab showing all Signal Booster devices in a single aligned table](images/droid-overview.png)

## Overview

When a droid uses more than one Signal Booster — for example a body controller and a dome controller — the Droid tab lets you:

- See the health, Pi model, network mode, CPU load, uptime, and USB device count of every device at a glance
- Check for and install software updates across all devices in one click
- Flash firmware to matching USB devices spread across multiple Pis simultaneously

> **Note:** The Droid tab shows devices discovered on your local network via mDNS. All devices must be in client mode and on the same network for discovery to work reliably. Devices in AP mode will not appear. See [[Network-Modes]] for how to connect multiple devices to the same WiFi network.

## Switching Between Devices

Device switching happens in the **header device-selector dropdown**, which is present on every page — not inside the Droid tab itself.

The dropdown is populated automatically by live mDNS discovery. To switch to a different Signal Booster:

1. Click the device name in the header (top-left area below the "DroidNet" title).
2. Select the target device from the dropdown list.
3. The browser navigates to that device's web interface.

You can also reach any device directly by its hostname in client mode (for example, `http://c2-body.local` or `http://c2-dome.local`).

### Preserve Tab on Device Switch

When you switch devices via the header dropdown, DroidNet can keep you on the same tab you were already viewing. This setting is controlled by the gear icon in the header — open **Tab Settings** and look for **Preserve tab on device switch** (default: on).

- When on: switching from the Serial tab on one device opens the Serial tab on the new device automatically.
- When off: every device switch lands on the Dashboard.

## Device Table

The Devices card shows all discovered Signal Boosters in a single aligned table. Each row represents one device.

### Online Device Columns

| Column | What you see |
|--------|-------------|
| **Device** | Hostname, an online/offline indicator dot, a **This** badge if it is the device you are currently connected to, and an AP or Client mode badge |
| **Model** | Pi model (e.g., Pi 4, Zero 2, Pi 3) |
| **Version** | Installed version number; a green checkmark means up to date; an up-arrow button means an update is available — click it to update that one device |
| **CPU** | A visual bar plus percentage showing current CPU load |
| **Uptime** | How long the device has been running |
| **USB** | Count of USB devices attached to that Pi |
| **Features** | Active-service badges: Comlink, VH (VirtualHere), Maestro, WCB, Victron |
| **Actions** | (Empty for online devices; used for offline device remove button) |

### Offline Device Rows

A device that was previously seen but is no longer reachable shows a simplified row:

- Hostname with an offline indicator dot
- Last-seen time ("2h ago") or "Never connected" if it was added but never reached
- A **Remove** (trash icon) button to delete it from the known-devices list

### Online Device Count

A badge in the card header always shows how many devices are currently online (for example, **2**).

## Software Updates

### Checking for Updates

Click **Check for Updates** in the card header. DroidNet queries each online device and compares its installed version against the public release manifest. The result updates the Version column for every device:

- Green checkmark — device is up to date
- Up-arrow button — an update is available; the button is also a per-device update trigger

> **Note:** If a device cannot be reached during the check, its previously-known update flag is preserved rather than cleared. Being offline during a check does not hide an already-known update.

The release data comes from the public GitHub releases manifest for DroidNet Signal Booster.

### Updating a Single Device

Click the up-arrow button in that device's Version column. A progress bar appears inline below the device row, showing the current operation (for example, "Downloading", "Extracting", "Installing"). If the device reboots as part of the update, DroidNet waits for it to come back up.

If an update fails, a **Retry** button appears in place of the progress bar. Other devices continue their updates independently.

### Updating All Devices at Once

When one or more devices have updates available, an **Update All** button appears in the card header. Clicking it:

1. Starts updates on all outdated online devices. Updates are staggered slightly to avoid network congestion — they run in parallel, not sequentially.
2. Displays an aggregate progress bar in the card header showing how many devices have finished (for example, "Updating 1/2").
3. Shows a per-device progress bar inline under each affected row.
4. Shows a **Cancel** button in the aggregate progress area. Clicking Cancel stops any pending updates; devices already in progress finish their current stage.
5. When all devices finish, shows a completion summary message ("All 2 devices updated successfully", or a count of successes and failures if some failed).

After Update All completes, the **Update All** button disappears and the Version column shows checkmarks for all successfully updated devices.

<!-- screenshot:droid-multi-flash - Multi-Device Firmware Flash card showing grouped USB targets with ESP32 badge, device count, per-Pi checkboxes, and Flash Selected button -->
![Multi-Device Firmware Flash card with a grouped ESP32 target and per-Pi location checkboxes](images/droid-multi-flash.png)

## Multi-Device Firmware Flash

The Multi-Device Firmware Flash card lets you flash the same firmware file to matching USB devices connected to multiple Pis in a single operation.

### How It Works

1. **Select a firmware file** — use the file picker (accepts `.bin` and `.hex` files). DroidNet inspects the file to detect the board type automatically:
   - `.hex` files → Arduino
   - `.bin` files with the ESP32 magic byte (0xE9) → ESP32
   - Intel HEX format (files starting with `:`) → Arduino

2. **Review compatible targets** — after file selection, DroidNet scans the USB devices reported by every online Pi and groups compatible targets by device name. Each group shows:
   - The group name (raw USB device name, e.g., "CP2102 USB to UART Bridge")
   - A board-type badge (ESP32 or Arduino)
   - A device count ("2 devices")
   - A per-Pi checkbox with hostname and port (e.g., `c2-body — /dev/ttyUSB0`)

3. **Select locations** — check the boxes for the Pi/port combinations you want to flash.

4. **Click Flash Selected** — flashing starts on all selected targets in parallel. Each target shows individual progress and elapsed time. If a target fails, a **Retry** button appears for that target without affecting the others.

> **Note:** Multi-device flash is for USB-connected devices only. WCBs reached over the wireless relay cannot be flashed from this card.

## Tips

- Give each Signal Booster a unique hostname in Config > Device Settings before adding them to a droid — this makes the Device column meaningful and avoids mDNS collision-rename surprises. See [[Config-Tab]].
- The **This** badge in the Device column shows which Signal Booster you are currently connected to. This helps you orient yourself when all devices are at the same version.
- Devices in AP mode will not appear in the discovery table. If a device is missing, check that it is in client mode and on the same network. See [[Network-Modes]].
- The **VH** badge indicates VirtualHere is running on that device. If you need USB device sharing, you can confirm it is active at a glance without navigating to that device.

## Related Pages

- [[Config-Tab]] — Set device hostname, network mode, and feature toggles
- [[Network-Modes]] — Connect multiple devices to the same WiFi network
- [[Getting-Started]] — First-time device setup
- [[Updating]] — How the software update system works
- [[USB-Devices-Tab]] — USB device management and VirtualHere on individual devices
