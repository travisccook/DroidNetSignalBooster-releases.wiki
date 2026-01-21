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
   - `droidnet-vX.X-pi-zero-w.img.gz` for Pi Zero W
   - `droidnet-vX.X-pi-zero-2.img.gz` for Pi Zero 2 W
   - `droidnet-vX.X-pi-3.img.gz` for Pi 3
   - `droidnet-vX.X-pi-4.img.gz` for Pi 4

## Step 2: Flash the Image

See [[Installation]] for detailed flashing instructions.

## Step 3: First Boot

1. Insert the SD card into your Pi
2. Connect power
3. Wait for the device to boot (1-2 minutes)
4. The Pi will create a WiFi access point

## Step 4: Connect to the Device

1. Look for WiFi network: `DroidNet-XXXX`
2. Connect using password: `droidnet`
3. Open browser to: `http://192.168.4.1`

## Step 5: Configure WiFi (Optional)

To connect your device to your home/shop WiFi:

1. Go to **Config** tab
2. Click **Scan Networks**
3. Select your network and enter password
4. Click **Switch to Client Mode**

Your device will now be accessible at `http://droidnet.local`

## Next Steps

- [[Web Interface]] - Learn the UI
- [[Network Modes]] - Understand AP vs Client mode
- [[Serial Monitor]] - Connect to your Arduino/ESP32
