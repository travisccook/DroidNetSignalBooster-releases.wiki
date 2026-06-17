# DroidNet Signal Booster

Welcome to the DroidNet Signal Booster documentation for version 2.0.

> **Join the Community!** Connect with other builders on the [Bluegrass Droidworks Discord](https://discord.gg/SV9N6MX7xR) to share feedback, get help, collaborate on features, and help shape the future of DroidNet.
>
> **Note:** This wiki is maintained with the help of AI documentation agents. While we strive for accuracy, please verify critical information. Found an error? Let us know on [Discord](https://discord.gg/SV9N6MX7xR)!

<!-- screenshot:home-hero-overview - Full app showing header device selector, nav tab bar with the 2.0 tab set, and Dashboard active -->
![DroidNet Signal Booster 2.0 web interface showing the full tab row and header device selector](images/home-hero-overview.png)

---

## New Device or Existing Device?

**First time setting up a Signal Booster?**
Start with [[Getting Started]] — it walks you through flashing the image, first boot, and connecting to the web interface.

**Already running a Signal Booster and updating to 2.0?**
Go to [[Updating]] — existing devices update through the normal web interface update flow. No re-flashing is required.

---

## Guides

- [[Getting Started]] - First-time setup: flash, boot, and connect
- [[Installation]] - Detailed image flashing instructions
- [[Network Modes]] - AP mode, Client mode, and remote access
- [[Updating]] - Keeping your device current
- [[Troubleshooting]] - Common issues and solutions

---

## Web Interface

The web interface is a browser-based app served directly from your Signal Booster. Open it at `http://192.168.4.1` (AP mode) or `http://droidnet.local` (Client mode).

The **header** shows the current device name with a dropdown to switch between multiple Signal Boosters discovered on your network, a Refresh button, network-mode and connection-status badges, a battery SoC readout (if Victron is configured), an update notification badge, and a gear icon for **Tab Settings** (theme, tab order, and tab visibility).

To customise which tabs are shown and in what order, click the gear icon in the header to open **Tab Settings**.

### Core Tabs

These tabs are always visible:

| Tab | Purpose |
|-----|---------|
| [[Dashboard-Tab\|Dashboard]] | System health, services, network status, and connected USB devices |
| [[Droid-Tab\|Droid]] | Manage all Signal Boosters in your droid from one screen |
| [[USB-Devices-Tab\|USB Devices]] | View and rename connected USB devices; VirtualHere USB sharing |
| [[Firmware-Tab\|Firmware]] | Flash firmware to Arduino and ESP32 boards |
| [[Serial-Tab\|Serial]] | Serial monitor and command interface |
| [[Config-Tab\|Config]] | Network settings, remote access, device identity, and system updates |
| [[WCB-Wizard\|WCB Wizard]] | Configure and flash Wireless Communication Boards |

### Optional Feature Tabs

Enable these in **Config → Feature Management**:

| Tab | Toggle | Purpose |
|-----|--------|---------|
| [[WCB-Tab\|WCB]] | WCB Management | WCB device monitoring, stored commands, and backup/restore |
| [[Comlink-Tab\|Comlink]] | Comlink Remote Control | UDP remote command system (mobile app integration) |
| [[Maestro-Tab\|Maestro]] | Maestro Servo Controller | Pololu Maestro servo board control and animation editor |
| [[Victron-Tab\|Victron]] | Victron Smart Shunt | Battery monitoring via Bluetooth |

<!-- screenshot:config-feature-management - Feature Management card showing WCB, Comlink, Maestro, and Victron toggles with a mix of on/off -->
![Feature Management section showing the four optional feature toggles](images/config-feature-management.png)

### Hardware-Conditional Tab

| Tab | Condition |
|-----|-----------|
| [[Display-Tab\|Display]] | Appears automatically on Pi Zero 2 W, Pi 3, and Pi 4. No toggle required. |
| HCR | Appears when HCR Vocalizer hardware tools are installed on the device. |

---

## New in 2.0

### Cantina Studio

Cantina Studio is a music-synced animation editor for dome panel servos. Upload an audio track, detect beats automatically, and generate or record frame-by-frame animations tied to the music — then push them directly to a connected Pololu Maestro.

Open Cantina Studio from the **Maestro** tab by clicking the **Studio** button, or navigate directly to `/studio` on your device.

<!-- screenshot:studio-overview - Cantina Studio editor with audio loaded, beats detected, and animation sparklines populated -->
![Cantina Studio editor showing waveform, beat detection, and generated animation sparklines](images/studio-overview.png)

See [[Cantina-Studio]] for a full guide.

### Remote Access (Tailscale)

Connect to your Signal Booster securely over the internet — no port forwarding required. Once set up, you can reach the device from anywhere using a stable `100.x.y.z` Tailscale IP and a persistent device name.

Configure it in **Config → Remote Access (Tailscale)**. The device must be in Client Mode with a working internet connection.

See [[Remote-Access]] for a setup walkthrough.

### WCB Wizard

The **WCB Wizard** tab provides a guided interface for configuring and flashing Wireless Communication Boards. It includes hardware-version selection, an offline firmware store, app-only firmware update (preserves bootloader), and a Factory Reset option. Always select the correct hardware version before flashing.

See [[WCB-Wizard]] for details including the brick-safety guidance.

### Multi-Device Header Selector

The header device dropdown lets you switch between any Signal Booster discovered on your network via live mDNS — without leaving the current tab. Click the Refresh button next to the dropdown to re-scan.

---

## Quick Reference

### Default Credentials

| Setting | Value |
|---------|-------|
| WiFi Network | `DroidNet-XXXX` (XXXX is derived from the device MAC address) |
| WiFi Password | `droidnet123` |
| AP Mode URL | `http://192.168.4.1` |
| Client Mode URL | `http://droidnet.local` |
| SSH Username | `root` |
| SSH Password | `droidnet` |

> **Note:** The default WiFi password is the same on every new device. Change it in **Config → Access Point Settings** before deploying in a shared space.

### Supported Hardware

DroidNet 2.0 supports the following Raspberry Pi models:

| Model | Image file |
|-------|-----------|
| Pi Zero 2 W | `droidnet-lite-zero2-w-v2.0.0.img.zip` |
| Pi 3 Model B/B+ | `droidnet-lite-pi3-v2.0.0.img.zip` |
| Pi 4 Model B | `droidnet-lite-pi4-v2.0.0.img.zip` |

> **Note:** The original Pi Zero W is not supported in version 2.0. The last supported version for Pi Zero W was v1.4.0. If you have a Pi Zero W, stay on v1.x or upgrade to a Pi Zero 2 W.

Fresh-install images are published with major version releases. Minor and patch releases are delivered as update packages through the web interface — no re-flashing required.

---

## Getting Help

- **[Join the Discord](https://discord.gg/SV9N6MX7xR)** - Get help from the community
- Check [[Troubleshooting]] for common issues
- View device logs: Header → **Logs**
- Report issues: [GitHub Issues](https://github.com/travisccook/DroidNetSignalBooster-releases/issues)

---

## Related Pages

- [[Getting Started]] — New device setup from scratch
- [[Network Modes]] — AP mode, Client mode, and Tailscale remote access
- [[Config-Tab]] — All device settings including Feature Management
- [[Cantina-Studio]] — Music-synced animation editor
- [[Remote-Access]] — Secure remote access via Tailscale
- [[WCB-Wizard]] — WCB board configuration and flashing
- [[Droid-Tab]] — Managing multiple Signal Boosters in one droid
- [[Updating]] — Software update process
