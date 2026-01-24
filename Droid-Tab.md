# Droid Tab

The Droid tab provides a unified interface for managing multiple DroidNet Signal Boosters installed in a single droid.

> **Beta Feature**: This tab is in beta. Device switching behavior is being actively refined.

<!-- screenshot:droid-overview - Grid view showing multiple Signal Booster devices with status indicators -->

## Overview

When building droids with multiple components (body, dome, utility arms), you may have several Signal Boosters working together. The Droid tab lets you:

- View all discovered Signal Boosters on your network
- See status at a glance for each device
- Switch between devices without leaving the interface
- Maintain your current tab context when switching

## Device Discovery

The Droid tab automatically discovers Signal Boosters on your network using mDNS. Discovered devices appear in a grid layout showing:

| Information | Description |
|-------------|-------------|
| **Hostname** | Device name (e.g., `c2-body`, `c2-dome`) |
| **Status** | Online/Offline indicator |
| **Version** | Installed firmware version |
| **Network Mode** | AP mode or Client mode |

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

### Fleet Management

For managing multiple droids at events:

1. Ensure all devices are on the same network
2. The Droid tab discovers all Signal Boosters automatically
3. Quickly check status and switch between devices

## Tips

- Give each device a meaningful hostname (e.g., `c2-body`, `r2-dome`)
- Keep devices on the same network for discovery to work
- The claiming device for `droidnet.local` may change; use specific hostnames for predictable access
- Device discovery requires a few seconds; wait for the grid to populate

## Related Pages

- [[Config-Tab]] - Set device hostname and network settings
- [[Network-Modes]] - Understand AP vs Client mode
- [[Getting-Started]] - Initial device setup
