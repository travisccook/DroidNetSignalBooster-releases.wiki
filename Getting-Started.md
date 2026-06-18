# Getting Started

This guide walks you through setting up DroidNet Signal Booster for the first time.

## Are you setting up a new device or updating an existing one?

**New device (fresh SD card):** Follow the steps below — you need to flash an image to your SD card first.

**Existing device (already running DroidNet):** No image download needed. Open the web interface, go to **Config → System → Check for Updates**, and the device updates itself. See [[Updating]] for details.

---

## Prerequisites

- Raspberry Pi (Pi Zero 2 W, Pi 3, or Pi 4)
- MicroSD card (8 GB minimum, 16 GB+ recommended)
- Power supply for your Pi
- Computer with SD card reader
- SD card flashing software (see [[Installation]])

### Supported Hardware

| Pi Model | Notes |
|----------|-------|
| **Pi Zero 2 W** | Recommended — compact, good performance |
| **Pi 3 / 3B / 3B+** | Recommended — full performance |
| **Pi 4** | Recommended — maximum performance |

> **Note:** The original Pi Zero W is not supported in DroidNet 2.0. The last Pi Zero W image was v1.4.0. If you are still running a Pi Zero W, stay on v1.x or upgrade your hardware to a Pi Zero 2 W.

---

## Step 1: Download the Image

> **Tip:** Images are only published on the major `v2.0.60` release. Later releases (v2.0.61, v2.0.62, …) are update packages only — do not look for `.img.zip` files on those releases.

1. Go to the [v2.0.60 release](https://github.com/travisccook/DroidNetSignalBooster-releases/releases/tag/v2.0.60) on GitHub.
2. Download the `.img.zip` file for your Pi model:

   | Pi Model | File |
   |----------|------|
   | Pi Zero 2 W | `droidnet-lite-zero2-w-v2.0.60.img.zip` |
   | Pi 3 / 3B / 3B+ | `droidnet-lite-pi3-v2.0.60.img.zip` |
   | Pi 4 | `droidnet-lite-pi4-v2.0.60.img.zip` |

---

## Step 2: Flash the Image

See [[Installation]] for detailed instructions using Raspberry Pi Imager, balenaEtcher, or the command line.

---

## Step 3: First Boot

1. Insert the flashed SD card into your Pi.
2. Connect power.
3. Wait for the device to boot — **first boot takes approximately 2–3 minutes** while the system expands the root partition and configures itself.
4. The Pi creates a Wi-Fi access point automatically.

---

## Step 4: Connect to the Device

1. On your computer or phone, open the Wi-Fi settings and look for a network named **DroidNet-XXXX**.
   - The **XXXX** is derived from your Pi's MAC address and is unique to each device (for example, `DroidNet-A1B2`).
2. Connect using the password: **droidnet123**
3. Open a browser and go to: `http://192.168.4.1`

You should see the DroidNet Signal Booster web interface.

<!-- screenshot:dashboard-overview - Dashboard tab showing system health, services, and network status -->
![DroidNet dashboard showing system health metrics and service status](images/dashboard-overview.png)

---

## Step 5: Configure Wi-Fi (Optional)

To connect the device to your home or workshop Wi-Fi so you can reach it without joining its own AP:

1. Go to the **Config** tab.
2. Click **Scan** under the **Wi-Fi Networks** card.
3. Wait for the **Available Networks** list to populate.
4. Select your network from the list.
5. Enter your Wi-Fi password and click **Connect**.

The device connects to your network and restarts in Client Mode. It will then be reachable at `http://droidnet.local` (or by its DHCP IP address from your router).

<!-- screenshot:config-wifi-flow - Wi-Fi Networks card showing Remembered and Available Networks sections -->
![Wi-Fi Networks card with Remembered Networks and Available Networks lists](images/config-wifi-flow.png)

> **Note:** If the device cannot reach the remembered network within the connection timeout (default 60 s, configurable in **Config → Network Behavior**), it automatically falls back to AP mode at `192.168.4.1`. See [[Network-Modes]] for a full explanation of AP mode and Client mode.

---

## Step 6: Enable Optional Features

Some features are off by default. Enable them in **Config → Feature Management**:

<!-- screenshot:config-feature-management - Feature Management card with WCB, Comlink, Maestro, and Victron toggles -->
![Feature Management section with four optional feature toggles](images/config-feature-management.png)

| Feature | What it does |
|---------|-------------|
| **WCB Management** | Wireless Communication Board monitoring and control |
| **Comlink Remote Control** | Receive R2-style commands over UDP from a mobile app |
| **Maestro Servo Controller** | Pololu Maestro servo board control and animation |
| **Victron Smart Shunt** | Battery monitoring via Bluetooth |

Enabling a feature shows its tab in the navigation bar. Disabling it hides the tab.

> **Note:** The Display tab does not have a toggle here. It appears automatically when the Pi detects an HDMI display is connected.

---

## What's Next?

### Core Features

- [[Dashboard-Tab]] — System health, services, uptime, and USB devices at a glance
- [[USB-Devices-Tab]] — View, rename, and manage connected Arduino and ESP32 boards
- [[Firmware-Tab]] — Flash firmware to your boards
- [[Serial-Tab]] — Monitor and send serial commands
- [[Droid-Tab]] — Manage multiple Signal Boosters in a single droid
- [[Config-Tab]] — Network, device, and system settings

### Optional Features

Enable in **Config → Feature Management**:

- [[WCB-Tab]] — Wireless Communication Board control and stored commands
- [[Comlink-Tab]] — UDP remote command receiver
- [[Maestro-Tab]] — Pololu Maestro servo board and Cantina Studio
- [[Victron-Tab]] — Battery monitoring via Bluetooth

### New in 2.0

- **Cantina Studio** — Music-synced dome panel animation editor. Launch it from the **Maestro** tab by clicking the **Studio** button, or go directly to `/studio` on the device. See [[Cantina-Studio]] for a full walkthrough.

<!-- screenshot:studio-overview - Cantina Studio editor showing waveform, beats, and animation timeline -->
![Cantina Studio editor with waveform visualization and animation timeline](images/studio-overview.png)

- **Remote Access (Tailscale)** — Reach your device securely over the internet without port forwarding. Set it up in **Config → Remote Access (Tailscale)**. Requires Client Mode with a working internet connection. See [[Remote Access]].

<!-- screenshot:config-remote-access-tailscale - Remote Access Tailscale card in disconnected state showing Connect button -->
![Remote Access Tailscale card showing disconnected state with Connect button](images/config-remote-access-tailscale.png)

### Learn More

- [[Network-Modes]] — AP mode vs Client mode, fallback behaviour, and hostname collision
- [[Updating]] — Keep your device up to date
- [[Troubleshooting]] — Common issues and solutions

---

## Quick Reference

| Item | Value |
|------|-------|
| Default Wi-Fi Name | DroidNet-XXXX (XXXX = last 4 MAC chars) |
| Default Wi-Fi Password | droidnet123 |
| AP Mode URL | http://192.168.4.1 |
| Client Mode URL | http://droidnet.local |
| SSH access | `root` / `droidnet` |
| Supported Pi Models | Pi Zero 2 W, Pi 3, Pi 4 |
| Image format | `.img.zip` |
| Image filenames | `droidnet-lite-zero2-w-v2.0.60.img.zip` / `-pi3-` / `-pi4-` |

> **Security reminder:** The default AP password (`droidnet123`) is the same on every new device. Change it in **Config → Access Point Settings** before deploying in a shared space.

---

## Join the Community

Have questions? Want to share your build?

**[Join the Bluegrass Droidworks Discord](https://discord.gg/SV9N6MX7xR)**

The Discord is the best place to get help, share feedback, show off your droid builds, and collaborate on new features.

---

## Related Pages

- [[Installation]] — Detailed flashing instructions
- [[Network-Modes]] — AP mode, Client mode, and Tailscale remote access
- [[Config-Tab]] — All device and network settings
- [[Updating]] — Software updates
- [[Troubleshooting]] — Common issues
- [[Cantina-Studio]] — Music-synced dome animation editor
- [[Remote Access]] — Secure remote access setup
