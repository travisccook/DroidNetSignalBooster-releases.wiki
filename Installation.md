# Installation

> **⚠️ Pi Zero W Users**: While images are available for the original Pi Zero W, we recommend the **Pi Zero 2 W** for significantly better performance. The Pi Zero W has limited support due to its single-core processor. See [[Getting Started]] for hardware recommendations.

## Flashing the Image

### Using Raspberry Pi Imager (Recommended)

1. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
2. Click **Choose OS** → **Use custom** → Select the downloaded `.img.gz` file
3. Click **Choose Storage** → Select your SD card
4. Click **Write**

### Using balenaEtcher

1. Download [balenaEtcher](https://www.balena.io/etcher/)
2. Click **Flash from file** → Select the `.img.gz` file
3. Click **Select target** → Choose your SD card
4. Click **Flash!**

### Using Command Line (macOS/Linux)

```bash
# Find your SD card device (be careful!)
diskutil list  # macOS
lsblk          # Linux

# Unmount the SD card
diskutil unmountDisk /dev/diskN  # macOS
sudo umount /dev/sdX*            # Linux

# Flash the image
gunzip -c droidnet-lite-zero-w-vX.X.img.gz | sudo dd of=/dev/diskN bs=4M status=progress

# Eject safely
diskutil eject /dev/diskN  # macOS
sync                       # Linux
```

## First Boot

The first boot takes longer than normal as the system:
- Expands the filesystem
- Generates unique identifiers
- Configures services

**Wait 2-3 minutes** before attempting to connect.

## Verifying Installation

1. Connect to the `DroidNet-XXXX` WiFi network
2. Open `http://192.168.4.1` in your browser
3. You should see the DroidNet dashboard

## Troubleshooting

- **No WiFi network appears**: Wait 3 minutes, check power LED
- **Can't connect to WiFi**: Try password `droidnet123`
- **Web page won't load**: Clear browser cache, try incognito mode

See [[Troubleshooting]] for more help.
