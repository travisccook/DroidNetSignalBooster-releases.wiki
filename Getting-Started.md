# Getting Started

This guide walks you through setting up DroidNet Signal Booster for the first time.

## Prerequisites

- Raspberry Pi (Zero 2 W, Pi 3, or Pi 4 recommended)
- MicroSD card (8GB minimum, 16GB+ recommended)
- Power supply for your Pi
- Computer with SD card reader

### Hardware Recommendations

| Pi Model | Support Level |
|----------|---------------|
| **Pi Zero 2 W** | ✅ Recommended - Best size/performance balance |
| **Pi 3** | ✅ Recommended - Full performance |
| **Pi 4** | ✅ Recommended - Maximum performance |
| Pi Zero W | ⚠️ Limited support |

> **⚠️ Pi Zero W Notice**: While images are provided for the original Pi Zero W, we do not recommend it for new installations due to its single-core processor and limited RAM. Users may experience slower interface response, longer flash times, and some restricted features. The **Pi Zero 2 W** offers significantly better performance in the same form factor.

## Step 1: Download the Image

1. Go to [Releases](https://github.com/travisccook/DroidNetSignalBooster-releases/releases)
2. Download the image for your Pi model:
   - `droidnet-lite-zero2-w-vX.X.img` for Pi Zero 2 W (recommended)
   - `droidnet-lite-pi3-vX.X.img` for Pi 3
   - `droidnet-lite-pi4-vX.X.img` for Pi 4
   - `droidnet-lite-zero-w-vX.X.img` for Pi Zero W (limited support)

## Step 2: Flash the Image

See [[Installation]] for detailed flashing instructions using Raspberry Pi Imager, balenaEtcher, or command line.

## Step 3: First Boot

1. Insert the SD card into your Pi
2. Connect power
3. Wait for the device to boot (1-2 minutes for first boot)
4. The Pi will create a WiFi access point automatically

## Step 4: Connect to the Device

1. On your computer or phone, look for WiFi network: **DroidNet-XXXX**
   - The **XXXX** is the last 4 characters of your Pi's MAC address (unique to each device)
   - Example: `DroidNet-A1B2`
2. Connect using password: **droidnet123**
3. Open a web browser and go to: `http://192.168.4.1`

You should now see the DroidNet Signal Booster web interface.

## Step 5: Configure WiFi (Optional)

To connect your device to your home or shop WiFi network:

1. Go to the **Config** tab
2. Click **Scan Networks**
3. Select your network from the list
4. Enter your WiFi password
5. Click **Connect**
6. Click **Switch to Client Mode**

Your device will disconnect from AP mode and connect to your WiFi. It will then be accessible at `http://droidnet.local` (or by its IP address from your router).

## What's Next?

Now that you're connected, explore the features:

### Core Features

- [[USB-Devices-Tab]] - View connected Arduino/ESP32 devices
- [[Firmware-Tab]] - Flash firmware to your boards
- [[Serial-Tab]] - Monitor and send serial commands
- [[Config-Tab]] - Configure network and system settings

### Optional Features

Enable these in Config → Feature Management:

- [[WCB-Tab]] - Wireless Communication Board control
- [[Comlink-Tab]] - UDP remote command system
- [[Display-Tab]] - HDMI video/image display
- [[Maestro-Tab]] - Servo controller interface
- [[Victron-Tab]] - Battery monitoring

### Learn More

- [[Network-Modes]] - Understand AP vs Client mode
- [[Updating]] - Keep your device up to date
- [[Troubleshooting]] - Common issues and solutions

## Quick Reference

| Item | Value |
|------|-------|
| Default WiFi Name | DroidNet-XXXX (XXXX = last 4 MAC chars) |
| Default WiFi Password | droidnet123 |
| AP Mode URL | http://192.168.4.1 |
| Client Mode URL | http://droidnet.local |
| Supported Pi Models | Zero 2 W, Pi 3, Pi 4 (Zero W limited) |

## Join the Community

Have questions? Want to share your build? Looking to collaborate on new features?

**[Join the Bluegrass Droidworks Discord](https://discord.gg/SV9N6MX7xR)**

The Discord is the best place to:
- Get help from experienced builders
- Share feedback and feature ideas
- Show off your droid builds
- Collaborate on DroidNet development
