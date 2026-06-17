# Web Interface Overview

The DroidNet Signal Booster web interface gives you access to all device features through
a browser. No app installation is needed. Open the interface at `http://192.168.4.1` (AP
mode) or `http://[name].local` (Client mode).

<!-- screenshot:home-hero-overview - Full app showing header device selector and nav tab bar with the 2.0 tab set -->
![DroidNet Signal Booster web interface showing the header and all navigation tabs](images/home-hero-overview.png)

## Header

The header is visible on every page and contains:

- **DroidNet** brand title
- **Device selector** — a dropdown showing all Signal Boosters discovered on the network
  via mDNS. Use the **refresh button** (↻) next to it to trigger an immediate re-scan.
  Selecting a device reloads the interface connected to that device. This is how you
  switch between multiple devices — not by clicking device cards on the Droid tab.
- **Victron SoC readout** — battery percentage from a configured Victron Smart Shunt,
  shown when Victron monitoring is enabled (see [[Victron-Tab]]).
- **Update badge** — an amber "Update" badge appears when a newer version is available.
  Clicking it jumps to the System Update section in the Config tab.
- **Connected / Network mode badges** — show the live connection state and whether the
  device is in AP mode or Client mode.
- **Logs** — opens the debug log viewer (`/logs`) in a new tab.
- **Console** — opens the emergency system console (`/console`) in a new tab.
- **Tab Settings gear** (⚙) — opens the Tab Settings modal (see below).

### Warning Banners

Two banners can appear beneath the header when attention is needed:

- **Temporary AP Mode** — appears when the device fell back to AP mode because it could
  not connect to any saved WiFi networks. Buttons: *Make AP Mode Permanent* and
  *Retry WiFi Connection*. See [[Network-Modes]] for details.
- **WCB Always-On Attention Needed** — appears when a background WCB listener cannot
  bind to its configured device. Click *Open WCB Settings* to review the affected entry.
  See [[WCB-Tab]] for details.

## Navigation Tabs

Tabs are shown across the top of the page. Some tabs are always visible; others appear
only when their optional feature is enabled in the Config tab or when the required
hardware is detected.

| Tab | When visible | Description |
|-----|-------------|-------------|
| **Dashboard** | Always | System health, services, network, USB devices |
| **Droid** | Always | Manage all Signal Boosters in your droid |
| **HCR** | When HCR feature is available on the device | HCR Vocalizer management |
| **USB Devices** | Always | Detected USB hardware, device naming, VirtualHere |
| **Firmware** | Always | Flash Arduino and ESP32 firmware |
| **Serial** | Always | Serial monitor and command input |
| **Config** | Always | All device, network, and system settings |
| **Victron** | Enabled in Config | Battery telemetry via Victron Smart Shunt |
| **WCB** | Enabled in Config | Wireless Communication Board tools |
| **WCB Wizard** | Always | Guided WCB configuration and firmware update |
| **Comlink** | Enabled in Config | Remote command monitor for R2 builds |
| **Display** | Supported Pi model (auto-detected) | HDMI video and image playback |
| **Maestro** | Enabled in Config | Pololu Maestro servo control and animation editor |

> **Note:** Cantina Studio is a separate full-screen editor for music-synced servo
> animation. It opens at `/studio` from the Maestro tab. See [[Cantina-Studio]] for
> details.

## Tab Settings

Click the **⚙ gear button** in the header to open the Tab Settings modal.

<!-- screenshot:tab-settings-modal - Tab Settings modal showing Theme toggle, Preserve tab on device switch, and draggable tab list -->
![Tab Settings modal with theme toggle, preserve tab toggle, and draggable tab list with visibility checkboxes](images/tab-settings-modal.png)

The modal contains:

- **Theme** — toggle between Light and Dark mode. The choice is saved in your browser.
- **Preserve tab on device switch** — when enabled (default: on), switching to a
  different device in the header selector keeps you on the same tab you are currently
  viewing. When disabled, switching always goes to the Dashboard.
- **Tab list** — drag tabs by their handle to reorder them. Use the checkbox next to each
  tab name to show or hide it in the navigation bar.
- **Reset to Default** — restores the default tab order and visibility.
- **Save Changes** — applies your reorder and visibility choices.

## Dark Mode

Toggle dark mode via the **Theme** switch in the Tab Settings modal (gear icon in the
header). The theme preference is stored in your browser and remembered between sessions.

<!-- screenshot:web-interface-dark-mode - Dashboard displayed in dark mode with system health metrics visible -->
![DroidNet web interface in dark mode showing the Dashboard with system health bars](images/web-interface-dark-mode.png)

## Dashboard

The Dashboard gives a live overview of the device.

- **System Health** — CPU usage, memory, disk, and temperature bars with color-coded
  thresholds. Click any metric row to expand a **Top Processes** panel showing which
  processes are consuming the most CPU or memory. Hover over a metric bar to see a
  **Last 5 min** sparkline chart; click the sparkline to open a larger chart modal.
- **Uptime** — how long the device has been running.
- **Network Status** — current mode, SSID, IP address, signal strength (dBm and
  5-bar visual), and latency.
- **USB Devices** — detected boards with vendor, product, and baud-rate info. Click the
  pencil icon (✏) to rename a device inline.
- **Service Status** — live status dots for all 12 system services:
  Web Server, VirtualHere, Comlink, Network Controller, Access Point, DNS/DHCP, Monitor,
  mDNS (Avahi), RF Unblock, Bluetooth, Victron BLE, and Display (HDMI).

See [[Dashboard-Tab]] for full documentation.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Send the current serial command |
| `↑ / ↓` | Navigate serial command history (up to 50 commands) |

> **Note:** There is no Ctrl+L shortcut. Use the **Clear** button in the Serial tab
> toolbar to clear the output.

## Mobile Support

The interface is responsive and works on mobile devices. Tap tabs to navigate; scroll
long output areas normally. Full functionality is available on phones and tablets.

## Logs and Console

- **Logs** (`/logs`) — collapsible sections for web, network, and update logs with
  an *Export All Logs* / copy-to-clipboard action.
- **Console** (`/console`) — an emergency system console for advanced troubleshooting.

Both open in a new browser tab from the links in the header.

## Related Pages

- [[Home]] — feature overview and quick-start navigation
- [[Dashboard-Tab]] — System Health, services, and network details
- [[Config-Tab]] — network, device, and feature settings
- [[Droid-Tab]] — managing multiple Signal Boosters in your droid
- [[Network-Modes]] — AP mode, Client mode, and Tailscale remote access
- [[Cantina-Studio]] — music-synced servo animation editor
