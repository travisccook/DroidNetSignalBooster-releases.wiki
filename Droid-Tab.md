# Droid Tab

The Droid tab provides a unified interface for managing multiple DroidNet Signal Boosters installed in a single droid.

<!-- screenshot:droid-overview - Grid view showing multiple Signal Booster devices with status indicators and feature badges -->

## Overview

When building droids with multiple components (body, dome, utility arms), you may have several Signal Boosters working together. The Droid tab lets you:

- View all discovered Signal Boosters on your network
- See status and active features at a glance for each device
- Check for and install software updates across all devices
- Flash firmware to multiple devices with real-time progress
- Switch between devices without leaving the interface

## Device Discovery

The Droid tab automatically discovers Signal Boosters on your network using mDNS. Discovered devices appear in a grid layout showing:

| Information | Description |
|-------------|-------------|
| **Device Name** | Device name as configured (e.g., `c2-body`, `c2-dome`) |
| **Status** | Online/Offline indicator |
| **Version** | Installed software version with update status |
| **Feature Badges** | Active services (Victron, Comlink, VirtualHere, Maestro, WCB) |

### Update Status Indicators

Each device card shows its update status:

- **Green checkmark** - Device is up to date
- **Update available** - Newer version is available for download

## Software Updates

### Check for Updates

Click **Check for Updates** to query all discovered devices and see which need updating. The system compares each device's version against the latest release.

### Update All

When updates are available, click **Update All** to update all outdated devices simultaneously. Each device shows:

- **Progress bar** - Visual indication of update progress
- **Status text** - Current operation (downloading, extracting, installing)
- **Elapsed time** - How long the update has been running

### Error Handling

If an update fails:

- Clear error message explains what went wrong
- **Retry** button lets you attempt the update again
- Other devices continue updating independently

## Multi-Device Firmware Flashing

Flash firmware to Arduino or ESP32 devices connected to multiple Signal Boosters:

1. Select target devices in the Droid tab
2. Choose firmware file and settings
3. Watch real-time progress for each device

Each device shows individual progress bars and status during the flash operation.

## Switching Between Devices

To switch to a different Signal Booster:

1. Open the **Droid** tab
2. Click on the device card you want to access
3. The browser navigates to that device's web interface

### Preserve Active Tab

Enable **Preserve active tab** to maintain your current tab when switching devices:

- If you're on the WCB tab and switch devices, you'll land on the WCB tab of the new device
- Useful when configuring the same feature across multiple devices
- Disable to always start at the Dashboard

## Universal Access

All Signal Boosters in client mode are reachable at `droidnet.local`. When you access this address:

1. One device "claims" the `droidnet.local` alias
2. Accessing `droidnet.local` connects you to the claiming device
3. Use the Droid tab to switch to other devices by their specific hostnames

You can also access devices directly by their hostnames:

- `http://c2-body.local`
- `http://c2-dome.local`
- `http://droidnet.local` (universal alias)

## Use Cases

### Multi-Component Droid Setup

For droids with separate Signal Boosters for body and dome:

1. Configure each Signal Booster with a unique hostname in [[Config-Tab]]
2. Connect all devices to the same WiFi network (client mode)
3. Use the Droid tab to manage all components from one interface

### Event Preparation

Before heading to an event:

1. Open the Droid tab to see all your Signal Boosters
2. Click **Check for Updates** to ensure everything is current
3. Use **Update All** to bring any outdated devices up to date
4. Verify all devices show green checkmarks

## Tips

- Give each device a meaningful hostname (e.g., `c2-body`, `r2-dome`)
- Keep devices on the same network for discovery to work
- The claiming device for `droidnet.local` may change; use specific hostnames for predictable access
- Device discovery requires a few seconds; wait for the grid to populate
- Feature badges help you quickly identify which services are running on each device

## Related Pages

- [[Config-Tab]] - Set device hostname and network settings
- [[Network-Modes]] - Understand AP vs Client mode and multi-device strategy
- [[Getting-Started]] - Initial device setup
- [[Updating]] - Manual update process for individual devices
