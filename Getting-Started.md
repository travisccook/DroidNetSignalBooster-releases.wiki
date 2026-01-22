# Getting Started

This guide walks you through setting up DroidNet Signal Booster for the first time.

## Prerequisites

- Raspberry Pi (Zero W, Zero 2 W, Pi 3, or Pi 4)
- MicroSD card (8GB minimum, 16GB+ recommended)
- Power supply for your Pi
- Computer with SD card reader

## Step 1: Download the Image

1. Go to [Releases](https://github.com/travisccook/DroidNetSignalBooster-releases/releases)
2. Download the image for your Pi model:
   - `droidnet-lite-zero-w-vYYYYMMDD.img` for Pi Zero W
   - `droidnet-lite-zero2-w-vYYYYMMDD.img` for Pi Zero 2 W
   - `droidnet-lite-pi3-vYYYYMMDD.img` for Pi 3
   - `droidnet-lite-pi4-vYYYYMMDD.img` for Pi 4
   - (YYYYMMDD is the release date, e.g., `v20250115`)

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
| Supported Pi Models | Zero W, Zero 2 W, Pi 3, Pi 4 |
